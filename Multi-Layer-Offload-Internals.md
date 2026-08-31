# Multi-Layer Offload Internals

How loop rolling and the `FINNLoop` node are implemented. For when and how to *use* MLO, see
[Multi-Layer Offload](Multi-Layer-Offload).

MLO is also the reason the compiler has subgraph machinery at all, so this page is worth reading
even if you never build an MLO design — see [Why subgraphs are everywhere](#why-subgraphs-are-everywhere).

## Block identification

Loop rolling reads the PyTorch export metadata attached to each node:

* `pkg.torch.onnx.name_scopes` — e.g. `['', 'layers.0']`
* `pkg.torch.onnx.class_hierarchy` — e.g. `['MyModel', 'EncoderLayer']`

`loop_body_hierarchy` is matched against the name scopes. `LoopExtraction` builds a
`PytorchHierarchyNode` tree from the metadata and selects the nodes belonging to the requested
hierarchy.

Nodes carrying no metadata are patched up by copying `name_scopes`/`class_hierarchy` from a
predecessor, or failing that a successor. The code notes this selection could be more robust; it is
what makes an unexpected node occasionally land inside the body.

When the model has no metadata at all,
[`SetLoopBoundary`](../blob/main/src/finn/transformation/fpgadataflow/set_loop_boundary.py)
synthesizes it over a node or tensor range — exactly one of `node_range` / `tensor_range` must be
given. `step_loop_rolling` hardcodes the fake hierarchy as `['', 'layers.0']` for this path.

## The two transformations

Both live in
[`loop_rolling.py`](../blob/main/src/finn/transformation/fpgadataflow/loop_rolling.py) and operate on
the `onnxscript` IR rather than on `ModelWrapper` directly.

**`LoopExtraction(hierarchy_list)`** collects the matching nodes into a `SubGraphView`, serializes it
to `loop-body-template.onnx`, wraps it in a `LoopBodyTemplate`, and rewrites every occurrence of the
pattern in the main graph into a call to a shared ONNX function via `onnxscript.rewriter`.

**`LoopRolling(template)`** replaces the repeated function calls with a single `FINNLoop` node. It
raises if loop-body initializers at the same index differ in shape across instances.

`step_loop_rolling` runs both and moves `loop-body-template.onnx` into the output directory.

## The `FINNLoop` node

[`FINNLoop`](../blob/main/src/finn/custom_op/fpgadataflow/rtl/finn_loop.py) subclasses `RTLBackend`
and `HWCustomOp`, and holds the loop body as an ONNX **graph attribute**.

| Attribute | Type | Meaning |
|---|---|---|
| `body` | `g` | The loop body subgraph |
| `iteration` | `i` | Iterations per inference |
| `inputDataType` / `outputDataType` | `s` | FINN datatypes at the loop boundary |
| `iteration_context_path` | `s` | If set, dumps each iteration's execution context (cppsim only) |

It overrides `get_nodeattr`/`set_nodeattr` so that `body` round-trips as a **`ModelWrapper`** rather
than a raw `GraphProto`:

```python
node_inst = getCustomOp(finnloop_node)
loop_model = node_inst.get_nodeattr("body")   # ModelWrapper
```

## `LoopBodyInputType` and `adapt_for_loop_body`

Loop-body inputs are classified as `ACTIVATION`, `CONSTANT`, `PARAMETER`, `ITERATOR`, `CONDITION` or
`UNDEFINED`. Layers that must behave differently inside a loop override

```python
def adapt_for_loop_body(self, input_types: list[LoopBodyInputType]) -> None
```

declared on [`HWCustomOp`](../blob/main/src/finn/custom_op/fpgadataflow/hwcustomop.py). The base
implementation does nothing, which is why an unsupported layer misbehaves silently rather than
erroring — a layer that needs adaptation but does not implement this is the usual cause.

## `mlo_max_iter`

Loop rolling sets `mlo_max_iter` (declared on `HWCustomOp`, default `0`) on the consumers of loop
inputs, recording the iteration count. It is the flag that distinguishes "inside a rolled loop" from
"ordinary layer":

| Consumer | Uses it for |
|---|---|
| [`insert_fifo.py`](../blob/main/src/finn/transformation/fpgadataflow/insert_fifo.py) | Treating non-primary inputs of loop-body nodes differently |
| [`create_stitched_ip.py`](../blob/main/src/finn/transformation/fpgadataflow/create_stitched_ip.py) | Deciding what to stitch |
| `hwcustomop.py` weight streaming | Sizing the per-iteration parameter set |
| `simulation_build.py` | Strips it from generated parameters |

A non-zero value means "this node runs N times per inference with different parameters".

## Why subgraphs are everywhere

A rolled model is not a flat graph — the real work lives inside a `FINNLoop`'s `body`. This is the
reason for machinery that otherwise looks unmotivated:

* `ModelWrapper.transform(..., apply_to_subgraphs=True)` and `transform_subgraphs`, with pre- or
  post-order traversal.
* `GiveUniqueNodeNamesRecursive` alongside `GiveUniqueNodeNames`. Names inside a body are prefixed
  with the enclosing node, which is why folding and FIFO config keys are hierarchical for MLO models.
* [`step_generate_hardware`](../blob/main/src/finn/builder/build_dataflow_steps.py) **calls itself
  recursively** for every `FINNLoop`: it generates code and IP for the body, stitches the body into
  its own IP with `CreateStitchedIP`, writes the result back into the `body` attribute, and only then
  processes the parent graph.

When writing a transformation that must reach loop bodies, apply it with `apply_to_subgraphs=True`;
`step_minimize_bit_width` and `step_apply_folding_config` are the reference examples.

## Simulation

[`util/mlo_sim.py`](../blob/main/src/finn/util/mlo_sim.py) provides the MLO-aware simulation helpers,
including the RTL-simulation pre-hook that `verify_mlo` installs. Verification of a rolled model goes
through `stitched_ip_rtlsim` with that hook rather than the ordinary path — and because a pre-hook is
in use, `verify_save_full_context` is skipped.

To debug divergence, set `iteration_context_path` on the `FINNLoop` node to dump the full tensor
context of every iteration under cppsim, then compare iteration `k` against a reference.

## Known gaps

* `step_generate_estimate_reports` cannot estimate network performance for MLO models and logs so.
* Layer support is limited to those exercised by
  [`test_fpgadataflow_finnloop.py`](../blob/main/tests/fpgadataflow/test_fpgadataflow_finnloop.py).
* `loop_body_range` and its metadata faking are explicitly temporary, pending a way to preserve node
  metadata through export.

## See also

* [Multi-Layer Offload](Multi-Layer-Offload) — the user-facing guide
* [Custom Operations](Custom-Operations) — `HWCustomOp`, and where `adapt_for_loop_body` fits
* [FIFO Sizing Internals](FIFO-Sizing-Internals) — recursion and `mlo_max_iter` handling
* [Simulation Internals](Simulation-Internals)
