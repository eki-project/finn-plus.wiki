# Folding Internals

How folding is implemented in the compiler. For what folding *is* and how to configure it, see
[Folding](Folding).

## Where folding lives in the flow

| Step | Does |
|---|---|
| `step_specialize_layers` | Leaves every layer at `PE = SIMD = 1` |
| `step_target_fps_parallelization` | Runs `SetFolding` if `target_fps` is set; dumps `auto_folding_config.json` |
| `step_apply_folding_config` | Applies `folding_config_file` via `ApplyConfig`, overriding the above |
| `step_generate_estimate_reports` | Runs the estimation analysis passes |
| `step_set_fifo_depths` | Inserts DWCs (and FIFOs) — after all folding decisions |

Both folding steps run `GiveUniqueNodeNamesRecursive` first, because everything downstream is keyed
by node name.

## Reading and setting parameters programmatically

Folding parameters are ordinary node attributes on the layer's `HWCustomOp` wrapper:

```python
from qonnx.core.modelwrapper import ModelWrapper
from qonnx.transformation.general import GiveUniqueNodeNames

model = ModelWrapper("step_specialize_layers.onnx")
model = model.transform(GiveUniqueNodeNames())

mvau0 = model.get_nodes_by_op_type("MVAU_hls")[0]
inst = model.get_customop_wrapper(mvau0)

print(inst.get_nodeattr("PE"), inst.get_nodeattr("SIMD"))
inst.set_nodeattr("PE", 2)
inst.set_nodeattr("SIMD", 5)
```

Prefer `ModelWrapper.get_customop_wrapper()` over the bare `getCustomOp()`; it respects the model's
declared opset. See [Custom Operations](Custom-Operations#registration-and-lookup).

## The estimation passes

Two [analysis passes](Analysis-Passes) drive all design-space exploration, and neither needs
synthesis:

```python
from functools import partial
from finn.analysis.fpgadataflow.exp_cycles_per_layer import exp_cycles_per_layer
from finn.analysis.fpgadataflow.res_estimation import res_estimation

cycles = model.analysis(exp_cycles_per_layer)
res    = model.analysis(partial(res_estimation, fpgapart="xc7z020clg400-1"))
```

`exp_cycles_per_layer` calls each layer's `get_exp_cycles()`. For the MVAU
([`matrixvectoractivation.py`](../blob/main/src/finn/custom_op/fpgadataflow/matrixvectoractivation.py)):

```python
exp_cycles = (mh / pe) * (mw / simd) * np.prod(num_inp_vec) / mmv
```

`res_estimation` calls `node_res_estimation(fpgapart)`, which aggregates the per-layer
`lut_estimation()`, `bram_estimation()`, `uram_estimation()` and `dsp_estimation()` models declared
on [`HWCustomOp`](../blob/main/src/finn/custom_op/fpgadataflow/hwcustomop.py).
`res_estimation_complete` sweeps the resource-related switches and returns one entry per
alternative.

`dataflow_performance` collapses the per-layer numbers to `max_cycles`, `max_cycles_node_name` and
`critical_path_cycles`. It reads the `cycles_estimate` node attribute rather than recomputing, so
`AnnotateCycles` must have run first, and its latency figure is deliberately pessimistic — it sums
cycles along the critical path with no overlap between executions.

> [!IMPORTANT]
> These passes key their results by node name. Without `GiveUniqueNodeNames` (or
> `GiveUniqueNodeNamesRecursive` for models containing subgraphs), unnamed nodes silently vanish
> from the results rather than erroring.

## Folded shapes and stream widths

The link between folding and the generated hardware interface is the *folded shape*. For an MVAU:

| | Shape |
|---|---|
| Folded input | `(1, MW/SIMD, SIMD)` |
| Folded output | `(1, MH/PE, PE)` |

and the stream widths follow directly:

* `get_instream_width()` = input bit width × `SIMD`
* `get_outstream_width()` = output bit width × `PE`

These are declared on `HWCustomOp` and implemented per layer. Any new foldable layer must implement
them consistently, or DWC insertion and IP stitching will disagree about interface widths.

## DataWidthConverter insertion

Two layers connect only if the producer's output stream width equals the consumer's input stream
width. `InsertDWC` walks the graph and inserts a `StreamingDataWidthConverter` wherever they differ;
`SpecializeLayers` then turns each into an `_hls` or `_rtl` variant.

```python
from finn.transformation.fpgadataflow.insert_dwc import InsertDWC
from finn.transformation.fpgadataflow.specialize_layers import SpecializeLayers

model = model.transform(InsertDWC())
model = model.transform(SpecializeLayers("xc7z020clg400-1"))
model = model.transform(GiveUniqueNodeNames())
```

In the default flow this happens inside
[`step_set_fifo_depths`](../blob/main/src/finn/builder/build_dataflow_steps.py), reached via
`step_generate_hardware` — DWCs and FIFOs are inserted together, before FIFO sizing. Consequently
**DWCs are absent from the estimate reports**, which are generated earlier. Insert them manually as
above if you want their cost reflected in an exploration.

## The `SetFolding` algorithm

[`SetFolding`](../blob/main/src/finn/transformation/fpgadataflow/set_folding.py) takes a
`target_cycles_per_frame` (derived by `cfg._resolve_cycles_per_frame()` from `target_fps` and
`synth_clk_period_ns`) and raises parallelism until the target is met.

Its per-layer behaviour:

* **MVAU** — increase `SIMD` first, while the weight stream width per PE stays ≤ `mvau_wwidth_max`
  (default 36); then increase `PE`. The initializer warns if `mvau_wwidth_max` exceeds
  `MAX_ALLOWED_AP_INT_W`, which would break HLS components.
* **VVAU / Pool** — the producing `ConvolutionInputGenerator`'s `SIMD` is tied to the consumer's
  `PE`, and `PE` must be fully unfolded before `SIMD` is raised, because of ConvInpGen limitations
  around the depthwise data layout.
* **Two-pass relaxation** (`two_pass_relaxation`, default on) — if the first pass cannot reach the
  target, run again against the achievable target so the pipeline balances against the real
  bottleneck.

Each node's `cycles_estimate` attribute is set to its estimated cycle count on the way out.

The class docstring states plainly that the algorithm is simple and hand-tuning often beats it —
which is why the recommended workflow is to treat `auto_folding_config.json` as a starting point.

## `ApplyConfig`

[`ApplyConfig`](../blob/main/src/finn/transformation/general.py) applies the folding config file.
Beyond the format described in [Folding](Folding#folding_config_file--set-it-yourself):

* Config lookup is by node name, with subgraph recursion prefixing the enclosing node and
  graph-attribute names joined by `_`.
* Nodes that are not custom ops are skipped silently (the `getCustomOp` call is wrapped in a bare
  `except`), so a typo in an op name will not raise.
* Two warnings are emitted at the end — missing configurations and unused configurations. The latter
  is the reliable signal that config keys are stale.
* It returns `model_was_changed = False` immediately: one pass is enough.

## Adding a foldable layer

When adding a new hardware layer with parallelism parameters:

1. Declare the parameters in `get_nodeattr_types()`.
2. Implement `get_folded_input_shape()` / `get_folded_output_shape()` and
   `get_instream_width()` / `get_outstream_width()` consistently with them.
3. Implement `get_exp_cycles()` so the estimation passes can see the layer.
4. Implement the resource models (`lut_estimation()` and friends).
5. Teach `SetFolding` how to unfold the layer, including any inter-node coupling.
6. Document the constraint in [Folding Constraints](Folding-Constraints).

## See also

* [Folding](Folding) — the user-facing guide
* [Analysis Passes](Analysis-Passes) — the estimation passes in general
* [Custom Operations](Custom-Operations#class-hierarchy) — where the cost models live
* [FIFO Sizing Internals](FIFO-Sizing-Internals) — the step that inserts DWCs
* [Implementation Details](Internals) — `mem_mode`, RTL SWG folding implications
