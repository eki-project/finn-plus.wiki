# Writing Custom Transformations and Steps

FINN+ compiles a network by repeatedly rewriting an ONNX graph. Those rewrites come in two
granularities:

* **Transformations** — the unit of graph rewriting. A transformation takes a `ModelWrapper`
  and returns a modified `ModelWrapper`. This is where the actual compiler logic lives.
* **Build steps** — the unit of the *build flow*. A step takes a `ModelWrapper` plus the
  `DataflowBuildConfig` and returns a `ModelWrapper`. A step typically just chains a handful
  of transformations together and writes reports.

If you are adding compiler functionality you will almost always write a transformation, and
sometimes also a step to expose it in the build flow.

---

# Part 1: Transformations

## The contract

Transformations inherit from
[`qonnx.transformation.base.Transformation`](https://github.com/fastmachinelearning/qonnx/blob/main/src/qonnx/transformation/base.py)
and implement a single abstract method:

```python
from qonnx.transformation.base import Transformation

class MyTransformation(Transformation):
    def apply(self, model: ModelWrapper) -> tuple[ModelWrapper, bool]:
        ...
        return (model, model_was_changed)
```

* **Input:** a `ModelWrapper`.
* **Output:** a tuple of `(transformed_model, model_was_changed)`.

The second element is the part that trips people up, so it is worth being precise about.

## `model_was_changed` and the fixed-point loop

Transformations are applied through
[`ModelWrapper.transform()`](https://github.com/fastmachinelearning/qonnx/blob/main/src/qonnx/core/modelwrapper.py),
whose core is a loop:

```python
model_was_changed = True
while model_was_changed:
    (transformed_model, model_was_changed) = transformation.apply(transformed_model)
```

`apply()` is therefore called **repeatedly until it reports `False`**. This exists so that
transformations which can only fix one thing per pass (a very common pattern — mutating a
list while iterating over it is fragile) can simply return `True` after each single change
and be re-run until the graph reaches a fixed point.

> [!WARNING]
> Your transformation **must** return `model_was_changed = False` at some point, or
> `transform()` loops forever. This is by far the most common bug when writing a new
> transformation.

Two valid styles:

1. **One-shot.** Your transformation is idempotent and handles everything in a single pass —
   just always return `False`, even if you changed the model. This is what the example below does.
2. **Iterative.** Return `True` after each individual rewrite, `False` when a full sweep found
   nothing left to do.

If you cannot guarantee a fixed point is reached, say so in the class docstring, return
`False`, and let the caller re-apply the transformation manually.

## What `transform()` does around your `apply()`

Besides the loop, `transform()` performs a few things you should be aware of:

| Parameter | Default | Effect |
|---|---|---|
| `make_deepcopy` | `True` | Deep-copies the model first, so `apply()` may mutate freely. Set to `False` to save memory/time on large models — but then the caller's model is modified in place. |
| `cleanup` | `True` | Runs the standard cleanup transformations after the fixed-point loop. |
| `apply_to_subgraphs` | `False` | Also applies the transformation to subgraphs (e.g. loop bodies). |
| `use_preorder_traversal` | `True` | Whether subgraphs are visited before or after the parent graph. |

`transform()` also checks the model's `fix_float64` flag and converts double values to float
if set, so that downstream code can assume float32 storage.

## Example: `ConvertSubToAdd`

A small but complete transformation — replace every `Sub` node that has an initialized
second input with an `Add` node and a negated constant:

```python
from qonnx.transformation.base import Transformation

class ConvertSubToAdd(Transformation):
    """Replace Sub nodes with constant second input by Add nodes with negated constant.

    Preconditions: none.
    Result: the graph contains no Sub nodes with an initialized second input.
    """

    def apply(self, model):
        graph = model.graph
        for n in graph.node:
            if n.op_type == "Sub":
                A = model.get_initializer(n.input[1])
                if A is not None:
                    n.op_type = "Add"
                    model.set_initializer(n.input[1], -A)
        # one-shot: a second pass would find nothing left to do
        return (model, False)
```

Applied with:

```python
model = model.transform(ConvertSubToAdd())
```

> [!TIP]
> Many FINN+ transformations read the global settings object, which the `finn` CLI normally sets
> up. When experimenting in a standalone script, initialize it yourself first,
> otherwise you get an error about missing settings:
> ```python
> from finn.util.settings import initialize_dummy_settings
> initialize_dummy_settings()
> ```

Points worth generalizing from this:

* Get at the raw protobuf with `model.graph`; `op_type` is a plain writable string field.
* `get_initializer()` returns `None` when the input is a runtime tensor rather than a constant —
  always guard on this before assuming an operand is known at compile time.
* Constants are read and written through `ModelWrapper` (`get_initializer` / `set_initializer`),
  not through the protobuf directly.
* **Input order matters.** FINN+ assumes a specific operand order for many node types. Keep this
  in mind especially when creating custom op nodes — see [Custom Operations](Custom-Operations).

For anything more involved than a single-node rewrite, the helpers on `ModelWrapper`
(`find_producer`, `find_consumer`, `find_direct_predecessors`, `get_nodes_by_op_type`,
`get_tensor_shape`, `get_tensor_datatype`, `make_new_valueinfo_name`, …) are what you want;
see [Implementation Details](Internals#modelwrapper).

## Parallel transformations: `NodeLocalTransformation`

Some work is per-node and completely independent between nodes — generating C++ for a layer,
compiling it, running HLS synthesis. For these, subclass
[`NodeLocalTransformation`](https://github.com/fastmachinelearning/qonnx/blob/main/src/qonnx/transformation/base.py)
instead, which parallelizes across nodes with a `multiprocessing.Pool`:

```python
from qonnx.transformation.base import NodeLocalTransformation

class MyNodeLocalTransform(NodeLocalTransformation):
    def applyNodeLocal(self, node) -> tuple[NodeProto, bool]:
        modified = False
        if node.op_type == "MyOp":
            ...
            modified = True
        return (node, modified)
```

The base class handles `apply()` for you: it pops all nodes off the graph, maps
`applyNodeLocal` over them (in parallel), and reattaches the returned nodes in the original
order. `run_again` is the OR of all returned flags, so the same infinite-loop warning applies.

Important constraints:

* **You only get the node.** There is no access to the full graph or to tensors from inside
  `applyNodeLocal`. A read-only deep copy of the model is available as `self.ref_input_model`,
  but any modification to it is discarded.
* **Everything must be picklable.** Nodes and results are shipped to worker processes.
* **Degree of parallelism** is set with the `num_workers` constructor argument:

  | `num_workers` | Meaning |
  |---|---|
  | `None` (default) | Use the `NUM_DEFAULT_WORKERS` environment variable |
  | `0` | Use all available CPU cores |
  | `1` | Run serially in-process — **use this when debugging**, breakpoints do not survive `mp.Pool` |
  | `n > 1` | Use `n` worker processes |

`NUM_DEFAULT_WORKERS` is part of the FINN+ environment configuration; see
[Settings](Settings) and the [Development Guide](Development-Guide#environment-setup).

A real example is
[`CompileCppSim`](../blob/main/src/finn/transformation/fpgadataflow/compile_cppsim.py),
which compiles the generated C++ for every HLS node in the graph.

## FINN+ conventions for transformations

These follow from the [Development Guide](Development-Guide) but are worth repeating here
because transformations are where they matter most:

* **Document preconditions and postconditions in the class docstring.** Transformations are
  order-dependent; a large class of bugs is "B requires A to have run first, and it didn't".
  State what must hold before, and what will hold after. Where feasible, *check* the
  precondition in code as well.
* **Do not use bare `assert`.** Raise the appropriate
  [`FINNError`](../blob/main/src/finn/util/exception.py) subclass instead — `FINNUserError` for
  problems the user can fix (bad model, bad config), `FINNInternalError` for conditions that
  should never occur. `FINNUserError` prints a one-line summary and exits;
  `FINNInternalError` prints a full stack trace.
* **Log, don't print.** `from finn.util.logging import log`, then `log.info` for what the
  compiler is doing, `log.warning` for decisions the user should know about, `log.debug` for
  developer detail.
* **Type-annotate** the `apply` signature and helpers.
* **Test it.** A unit test on a small hand-built graph, plus an end-to-end test if the
  transformation is part of a flow.

---

# Part 2: Build Steps

## The contract

A build step is a plain function:

```python
def step_my_thing(model: ModelWrapper, cfg: DataflowBuildConfig) -> ModelWrapper:
    model = model.transform(MyTransformation())
    return model
```

Steps are what the user lists in the `steps` field of their build configuration. The default
sequence is `default_build_dataflow_steps` in
[`build_dataflow_config.py`](../blob/main/src/finn/builder/build_dataflow_config.py); shorter
presets (`estimate_only_dataflow_steps`, `hw_codegen_dataflow_steps`) exist for
estimate-only and codegen-only builds.

## Registering a built-in step

Steps that ship with FINN+ live in
[`build_dataflow_steps.py`](../blob/main/src/finn/builder/build_dataflow_steps.py) and are
registered with a decorator:

```python
from finn.builder.build_dataflow_steps import register_build_dataflow_step

@register_build_dataflow_step()
def step_my_thing(model: ModelWrapper, cfg: DataflowBuildConfig) -> ModelWrapper:
    """One-line description — this shows up in the docs."""
    ...
    return model
```

The decorator adds the function to `build_dataflow_step_lookup` under its own name (or under
an explicit `step_name` argument), which is how a string in the user's `steps` list is
resolved to a callable. Registering a duplicate name raises `ValueError`.

## Writing a step outside the FINN+ tree

You do **not** need to modify FINN+ to add a step to your own build.
[`resolve_build_steps`](../blob/main/src/finn/builder/build_dataflow.py) accepts three forms in
the `steps` list:

1. A **registered step name**, e.g. `"step_tidy_up"`.
2. A **dotted import path** to any callable, e.g. `"mypackage.mysteps.my_custom_step"` —
   FINN+ imports the module and uses the attribute.
3. A **callable object** passed directly (when constructing the config in Python).

So a mixed step list is perfectly normal:

```python
steps = [
    "step_qonnx_to_finn",
    "mypackage.mysteps.add_preproc",
    "step_tidy_up",
    "step_streamline",
    ...
]
```

> [!TIP]
> If a dotted path fails to resolve, FINN+ raises `FINNConfigurationError`. Note that this also
> happens when your module raises during import — check your own module's imports before
> assuming the path is wrong.

[`src/finn/builder/custom_step_library`](../blob/main/src/finn/builder/custom_step_library)
collects ready-made steps for recurring situations (preprocessing/postprocessing insertion,
network-specific streamlining for MobileNet/ResNet/1D convolutions, transformer models). Both
as things to reuse and as templates for your own, they are the best starting point —
`general.py` in particular is short enough to read in one sitting.

## What a step gets from `cfg`

The `DataflowBuildConfig` gives a step access to everything the user configured, plus a set of
`_resolve_*` helpers that turn user-facing settings into concrete values:

* `cfg._resolve_fpga_part()` — FPGA part string, whether it came from `fpga_part` or `board`
* `cfg._resolve_cycles_per_frame()` — target cycles derived from `target_fps` and the clock period
* `cfg.output_dir`, `cfg.verbose`, `cfg.generate_outputs`, …

See the [DataflowBuildConfig documentation](DataflowBuildConfig-Documentation) for the full list.

## Step behavior worth knowing

* **Steps run in order**, and the model returned by one is fed to the next. `start_step` and
  `stop_step` in the config slice the list, which is how you resume a build from an
  intermediate model.
* **Intermediate models** are saved per-step under `<output_dir>/intermediate_models/` when
  enabled, named after the step. This is the single most useful debugging artifact — open the
  model from the step before the failure in Netron and compare.
* **Reports** are written under `<output_dir>/report/`, generally by running
  [analysis passes](Analysis-Passes).
* **Exception snapshots**: unless disabled via `enable_exception_snapshots`, steps are wrapped
  so that a crash dumps the config and build log for postmortem analysis.
* **Skipping gracefully.** Steps that depend on optional configuration should log and return the
  model unchanged rather than fail — compare `step_apply_folding_config`, which logs
  "No folding config json provided" and returns when `folding_config_file` is unset.

## Checklist for a new step

- [ ] Signature is `(model: ModelWrapper, cfg: DataflowBuildConfig) -> ModelWrapper`
- [ ] Registered with `@register_build_dataflow_step()` if it belongs in FINN+ itself
- [ ] Docstring explains what it does and which config fields it reads
- [ ] Degrades gracefully when its optional config is absent
- [ ] Added to the right default step list if it should run by default
- [ ] New config fields documented in `build_dataflow_config.py` in the existing style

## See also

* [Analysis Passes](Analysis-Passes)
* [Custom Operations](Custom-Operations)
* [Building an Accelerator](Building-an-Accelerator) and
  [DataflowBuildConfig Documentation](DataflowBuildConfig-Documentation)
* [Development Guide](Development-Guide)
* [Implementation Details](Internals)
