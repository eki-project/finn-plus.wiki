# Analysis Passes

An **analysis pass** inspects a model and reports something about it. It is the read-only
counterpart to a [transformation pass](Writing-your-own-FINN-transformations-and-steps):
where a transformation rewrites the graph, an analysis pass only looks at it and returns
a dictionary of named properties.

Analysis passes are the mechanism behind almost every report FINN+ produces — cycle
estimates, resource estimates, op counts and the FIFO/partitioning reports are all
analysis passes whose output is dumped to JSON.

## The contract

An analysis pass is just a **plain Python function**. There is no base class to inherit from.

```python
def my_analysis(model: ModelWrapper) -> dict:
    ...
    return result_dict
```

* **Input:** a [`ModelWrapper`](https://github.com/fastmachinelearning/qonnx/blob/main/src/qonnx/core/modelwrapper.py).
* **Output:** a `dict` of named properties.
* **Must not modify the model.** Nothing enforces this, but the rest of the compiler assumes it.
  If you find yourself needing to change the graph, you want a transformation instead.

Run it through [`ModelWrapper.analysis()`](https://github.com/fastmachinelearning/qonnx/blob/main/src/qonnx/core/modelwrapper.py),
which does nothing more than call your function with the model:

```python
result = model.analysis(my_analysis)
```

> [!TIP]
> Keep the returned dictionary **JSON-serializable** (plain `int`, `float`, `str`, `list`, `dict`).
> Analysis results are routinely written to report files with `json.dump`, and NumPy scalars
> such as `np.int64` will make that fail. Cast explicitly — see how
> [`exp_cycles_per_layer`](../blob/main/src/finn/analysis/fpgadataflow/exp_cycles_per_layer.py)
> wraps its result in `int(...)`.

## A minimal example

Counting how many nodes of each op type occur in a graph:

```python
def count_equal_nodes(model):
    """Count the number of nodes per op_type. Returns {op_type : count}."""
    count_dict = {}
    for node in model.graph.node:
        if node.op_type in count_dict:
            count_dict[node.op_type] += 1
        else:
            count_dict[node.op_type] = 1
    return count_dict


print(model.analysis(count_equal_nodes))
# {'Mul': 1, 'Add': 3, 'MatMul': 4, 'MultiThreshold': 4, ...}
```

That is the whole pattern: iterate over `model.graph.node`, collect what you need, return a dict.

## Passing extra arguments

`ModelWrapper.analysis()` calls your function with exactly one argument, so passes that need
configuration are bound with `functools.partial` at the call site. This is how the FPGA part
is handed to the resource estimator:

```python
from functools import partial
from finn.analysis.fpgadataflow.res_estimation import res_estimation

res_dict = model.analysis(partial(res_estimation, fpgapart="xc7z020clg400-1"))
```

## Subgraphs

`analysis()` takes an optional `apply_to_subgraphs` flag. If you set it to `True`, your function
**must** accept an `apply_to_subgraphs` parameter itself — `ModelWrapper` asserts this via
`inspect.signature` — and is responsible for descending into the subgraphs. Most passes in
FINN+ do not support this and simply operate on the top-level graph.

## Preconditions

Analysis passes usually key their results by node name. Node names are only guaranteed to be
unique and non-empty after `GiveUniqueNodeNames` (or
[`GiveUniqueNodeNamesRecursive`](../blob/main/src/finn/transformation/qonnx/give_unique_node_names_recursive.py)
for models containing subgraphs) has been run. Passes that need it say so in their docstring:

> *Ensure that all nodes have unique names (by calling the GiveUniqueNodeNames transformation)
> prior to calling this analysis pass to ensure all nodes are visible in the results.*

Document the preconditions of your own pass the same way. Some passes have stronger
requirements — `dataflow_performance` for instance needs `cycles_estimate` node attributes,
which are written by the `AnnotateCycles` transformation.

## What already exists

Before writing a new pass, check [`src/finn/analysis`](../blob/main/src/finn/analysis) —
there is a good chance something close already exists.

| Pass | Module | Returns |
|---|---|---|
| `exp_cycles_per_layer` | [`fpgadataflow.exp_cycles_per_layer`](../blob/main/src/finn/analysis/fpgadataflow/exp_cycles_per_layer.py) | `{node name : expected cycles per sample}` for all HLS/RTL nodes |
| `res_estimation` | [`fpgadataflow.res_estimation`](../blob/main/src/finn/analysis/fpgadataflow/res_estimation.py) | `{node name : {LUT, BRAM_18K, URAM, DSP, ...}}`, analytical estimates |
| `res_estimation_complete` | [`fpgadataflow.res_estimation`](../blob/main/src/finn/analysis/fpgadataflow/res_estimation.py) | Same, but one entry per resource-related switch (`resType`, `ram_style`, …) so you can compare alternatives |
| `dataflow_performance` | [`fpgadataflow.dataflow_performance`](../blob/main/src/finn/analysis/fpgadataflow/dataflow_performance.py) | `max_cycles`, `max_cycles_node_name`, `critical_path_cycles` — i.e. the bottleneck layer |
| `op_and_param_counts` | [`fpgadataflow.op_and_param_counts`](../blob/main/src/finn/analysis/fpgadataflow/op_and_param_counts.py) | MAC/parameter counts per layer; `aggregate_dict_keys` sums such dicts |
| `hls_synth_res_estimation` | [`fpgadataflow.hls_synth_res_estimation`](../blob/main/src/finn/analysis/fpgadataflow/hls_synth_res_estimation.py) | Resources read back from Vitis HLS synthesis reports |
| `post_synth_res` | [`fpgadataflow.post_synth_res`](../blob/main/src/finn/analysis/fpgadataflow/post_synth_res.py) | Resources read back from the Vivado post-synthesis report |
| `floorplan_params` | [`fpgadataflow.floorplan_params`](../blob/main/src/finn/analysis/fpgadataflow/floorplan_params.py) | Per-node SLR / memory port / partition assignment |
| `unsupported_layers` | [`fpgadataflow.unsupported_layers`](../blob/main/src/finn/analysis/fpgadataflow/unsupported_layers.py) | Nodes that could not be mapped to hardware layers |
| `verify_nodes` | [`verify_custom_nodes`](../blob/main/src/finn/analysis/verify_custom_nodes.py) | Per-node result of each custom op's `verify_node()` |

Note the split between *estimation* passes (analytical, cheap, available before synthesis) and
*report-reading* passes (`hls_synth_res_estimation`, `post_synth_res`), which parse tool output
and therefore only work after the corresponding build step has run.

## Where analysis passes are used in the build flow

[`step_generate_estimate_reports`](../blob/main/src/finn/builder/build_dataflow_steps.py)
is the clearest example — it runs several analysis passes and writes each result into
`<output_dir>/report/`:

| Report file | Analysis pass |
|---|---|
| `op_and_param_counts.json` | `op_and_param_counts` |
| `estimate_layer_cycles.json` | `exp_cycles_per_layer` |
| `estimate_layer_resources.json` | `res_estimation` (plus an aggregated `total` entry) |
| `estimate_layer_config_alternatives.json` | `res_estimation_complete` |

If you add a new analysis pass whose output is useful to users, wiring it into an existing
build step this way is usually the right place to expose it.

## Checklist for a new analysis pass

- [ ] Function takes a single `ModelWrapper` (extra config via `partial`), returns a `dict`
- [ ] Does not mutate the model
- [ ] Result is JSON-serializable
- [ ] Docstring states what it returns and which preconditions apply
- [ ] Type-annotated signature (see the [Development Guide](Development-Guide#typing))
- [ ] Unit test in `tests/` on a small hand-built graph

## See also

* [Writing Custom Transformations and Steps](Writing-your-own-FINN-transformations-and-steps)
* [Custom Operations](Custom-Operations) — `HWCustomOp` provides the `get_exp_cycles()` and
  `node_res_estimation()` methods that the estimation passes call
* [Folding](Folding) — uses `exp_cycles_per_layer` and `res_estimation` to drive design-space exploration
* [Implementation Details](Internals)
