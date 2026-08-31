# Folding

**Folding** is how you trade FPGA resources for throughput in FINN+. The parallelization
parameters — conventionally called **PE** and **SIMD** — control how much compute each layer gets,
and therefore how many clock cycles it needs per sample. Getting them right is the single most
impactful design decision in a FINN+ build.

This page explains what the parameters mean, how to inspect their effect, and how the compiler
sets them automatically.

## FINN-style dataflow architectures

A FINN+ accelerator does not time-share one compute engine across layers. Every layer is
instantiated as its own hardware block, and all blocks run concurrently on different samples in a
pipeline:

![Dataflow architecture](img/finn-dataflow.png)

In practice each layer becomes either a call into an optimized Vitis HLS building block from
[finn-hlslib](https://github.com/Xilinx/finn-hlslib), or an RTL module from
[finn-rtllib](../blob/main/finn-rtllib) — see [Custom Operations](Custom-Operations#the-three-domain-structure).

Because each layer has its own hardware, each layer's parallelism can be set independently:

![Folding](img/finn-folding.png)

**The consequence that governs everything else: in a pipeline, throughput is set by the slowest
stage.** Spending resources on any layer other than the bottleneck buys you nothing. The goal of
folding is a *balanced* pipeline — all layers taking roughly the same number of cycles per sample —
not a fast one.

## PE and SIMD

For the MVAU (`MatrixVectorActivation`, the dense/fully-connected and convolution compute engine),
the two parameters split the weight matrix in two directions:

![MVAU folding](img/finn-folding-mvau.png)

With `MW` input features and `MH` output features:

* **SIMD** — parallelism along the input dimension. Constraint: `MW % SIMD == 0`
* **PE** — parallelism along the output dimension. Constraint: `MH % PE == 0`

Total folding, and hence the cycle count per sample, is:

```
total folding = (MH / PE) x (MW / SIMD)
```

Both are `1` by default, i.e. maximally folded and minimally parallel. That is the state a network
is in right after `step_convert_to_hw` and `step_specialize_layers`.

Other layer types have their own parameters and constraints — a `ConvolutionInputGenerator` has
only `SIMD`, a `LabelSelect` only `PE`, and so on. The full per-layer table is in
[Implementation Details](Internals#constraints-to-folding-factors-per-layer). Folding factors
**cannot be chosen freely**: violating a divisibility constraint will fail the build, and the
achievable values are further limited by the layer's implementation style.

## Reading and setting the parameters

Every layer node has a Python wrapper providing `get_nodeattr()` / `set_nodeattr()`. Get it from
the model (see [Custom Operations](Custom-Operations#registration-and-lookup)):

```python
from qonnx.core.modelwrapper import ModelWrapper
from qonnx.transformation.general import GiveUniqueNodeNames

model = ModelWrapper("step_specialize_layers.onnx")
model = model.transform(GiveUniqueNodeNames())

mvau0 = model.get_nodes_by_op_type("MVAU_hls")[0]
mvau0_inst = model.get_customop_wrapper(mvau0)

print(mvau0_inst.get_nodeattr("PE"), mvau0_inst.get_nodeattr("SIMD"))
mvau0_inst.set_nodeattr("PE", 2)
mvau0_inst.set_nodeattr("SIMD", 5)
```

> [!IMPORTANT]
> Run `GiveUniqueNodeNames` (or `GiveUniqueNodeNamesRecursive` for models with subgraphs) first.
> The analysis passes below key their results by node name, and unnamed nodes silently disappear
> from the reports.

Opening the model in [Netron](https://netron.app) and clicking a layer shows the same attributes,
which is often the quickest way to sanity-check a configuration.

## Measuring the effect

Two [analysis passes](Analysis-Passes) tell you everything you need for design-space exploration,
and neither requires synthesis:

```python
from functools import partial
from finn.analysis.fpgadataflow.exp_cycles_per_layer import exp_cycles_per_layer
from finn.analysis.fpgadataflow.res_estimation import res_estimation

cycles_dict = model.analysis(exp_cycles_per_layer)
res_dict = model.analysis(partial(res_estimation, fpgapart="xc7z020clg400-1"))
```

* `exp_cycles_per_layer` → `{layer name : expected cycles per sample}`. Underneath it calls
  each layer's `get_exp_cycles()`; for the MVAU that is exactly
  `(MH/PE) * (MW/SIMD) * prod(numInputVectors)`.
* `res_estimation` → `{layer name : {LUT, BRAM_18K, URAM, DSP, BRAM_efficiency, URAM_efficiency, ...}}`.

The efficiency entries are worth understanding: they are *parameter storage actually needed*
divided by *allocated BRAM/URAM storage*. A `BRAM_efficiency` of `0.83` means the layer's weights
occupy 83% of the block RAMs it reserves. An unused memory type reports an efficiency of `1` by
default, so `URAM_efficiency: 1` on a design with no URAM is not a signal.

`res_estimation_complete` gives the same numbers once per value of the resource-related switches
(`resType`, `ram_style`, …), which is how you compare "this layer in DSPs" against "this layer in
LUTs" before committing.

### A concrete example

Taking the cybersecurity MLP with all layers at `PE = SIMD = 1`, `exp_cycles_per_layer` reports
the first MVAU at **38400 cycles** while every later layer is far cheaper. The first layer *is*
the throughput of the network, no matter how fast the rest is.

Setting `PE = 2, SIMD = 5` on that layer reduces its total folding from `600 x 64` to
`120 x 32` — a 10x reduction, bringing it to ~3840 cycles. The bottleneck moves elsewhere and the
network reaches roughly **4096 cycles** per inference once the pipeline is full: an order of
magnitude better, bought with about a **45% increase in LUTs for that one layer**.

That ratio is the whole story of folding. Unfolding the bottleneck is nearly free in relative
terms; unfolding everything else is pure waste.

## DataWidthConverters

Folding factors do not only affect cycles and resources — they change the **shape of the data
streams between layers**, and this is where surprises come from.

The folded shapes are derived from the parallelization parameters. For an MVAU:

* folded input shape: `(1, MW/SIMD, SIMD)`
* folded output shape: `(1, MH/PE, PE)`

and the stream widths follow directly:

* `get_instream_width()` = input bit width × `SIMD`
* `get_outstream_width()` = output bit width × `PE`

For two layers to connect, **the producer's output stream width must equal the consumer's input
stream width**. When they don't match, FINN+ inserts a `StreamingDataWidthConverter` (DWC).

In the example above this is exactly what happens: raising `PE` on the first MVAU changes its
output stream width from `2` to `4` bits, while the next layer still expects `2`. The compiler
resolves it automatically, but you can do it by hand to inspect the result:

```python
from finn.transformation.fpgadataflow.insert_dwc import InsertDWC
from finn.transformation.fpgadataflow.specialize_layers import SpecializeLayers

model = model.transform(InsertDWC())
model = model.transform(SpecializeLayers("xc7z020clg400-1"))
model = model.transform(GiveUniqueNodeNames())
```

`InsertDWC` adds abstract `StreamingDataWidthConverter` nodes; `SpecializeLayers` turns them into
`StreamingDataWidthConverter_hls` or `_rtl`. In the default build flow this happens inside
[`step_set_fifo_depths`](../blob/main/src/finn/builder/build_dataflow_steps.py) (reached via
`step_generate_hardware`), where DWCs and FIFOs are inserted together before FIFO sizing —
so DWCs do **not** appear in the estimate reports produced by `step_generate_estimate_reports`.
Insert them manually as above if you want their cost included in your exploration.

A DWC is a hardware block like any other: it costs resources and adds latency. On a small MLP the
cost is negligible, but a folding configuration that produces mismatches at many layer boundaries
can add up. Re-run `res_estimation` after inserting DWCs to see the real total, and prefer
folding factors that keep neighboring stream widths compatible where you have the freedom.

## Letting the compiler do it

Hand-tuning is worth understanding, but in a normal build you do not do it by hand. Two config
fields drive folding, and the build **requires at least one of them** to be set:

### `target_fps` — automatic

[`step_target_fps_parallelization`](../blob/main/src/finn/builder/build_dataflow_steps.py) converts
`target_fps` and `synth_clk_period_ns` into a target cycles-per-frame budget and runs the
[`SetFolding`](../blob/main/src/finn/transformation/fpgadataflow/set_folding.py) transformation to
meet it.

`SetFolding` walks the graph and increases each layer's parallelism until it meets the target,
respecting the per-layer constraints. Its notable behaviors:

* **MVAU**: first increases `SIMD` while the weight stream width per PE stays ≤ `mvau_wwidth_max`
  (default `36`), then increases `PE`.
* **VVAU / Pool**: the producing `ConvolutionInputGenerator`'s `SIMD` is tied to the consumer's
  `PE`; `PE` must be fully unfolded before `SIMD` is increased.
* **Two-pass relaxation** (`folding_two_pass_relaxation`, default on): if the first pass cannot
  hit the target — usually because one layer is constrained — it re-runs against the *achievable*
  target, so the rest of the pipeline is balanced against the real bottleneck instead of
  over-provisioned against an impossible one.

The resulting configuration is written to `<output_dir>/report/auto_folding_config.json`.

> [!TIP]
> `SetFolding` is deliberately simple, and its own docstring says so: it is often possible to
> hand-tune its output for better results. **The recommended workflow is to run an
> estimates-only build with `target_fps`, take `auto_folding_config.json` as a starting point, and
> refine it.**

### `folding_config_file` — manual

[`step_apply_folding_config`](../blob/main/src/finn/builder/build_dataflow_steps.py) applies a JSON
file via the [`ApplyConfig`](../blob/main/src/finn/transformation/general.py) transformation. It is
keyed by node name:

```json
{
  "Defaults": {},
  "Thresholding_hls_0": {
    "PE": 1,
    "ram_style": "distributed"
  },
  "ConvolutionInputGenerator_rtl_0": {
    "SIMD": 3,
    "ram_style": "distributed"
  },
  "MVAU_hls_0": {
    "PE": 8,
    "SIMD": 3,
    "ram_style": "auto"
  }
}
```

This is not restricted to PE and SIMD — the same file sets any node attribute the automatic step
also emits: `ram_style`, `ram_style_thresholds`, `ram_style_mask`, `resType`, `mac_resource`,
`mem_mode`, `impl_style`, `depth`, `runtime_writeable_weights`, `depth_trigger_uram`,
`depth_trigger_bram`, and the MLO parameters `EmbFold` / `SeqFold`.

The `"Defaults"` section is not a flat dict of values — each entry is
`"attribute": [value, [op_types]]`, so a default applies only to the listed op types (or to every
node with the literal `"all"`), and a per-node entry always overrides it:

```json
"Defaults": {
  "ram_style": ["distributed", ["Thresholding_hls"]],
  "resType": ["lut", "all"]
}
```

For models with subgraphs, `ApplyConfig` recurses into them and prefixes the key with the
enclosing node and graph-attribute names, joined by `_`.

Because node names are the keys, they must be stable: the step runs
`GiveUniqueNodeNamesRecursive` first, and your config has to match the names in the model at that
point in the flow. `ApplyConfig` never fails on a name mismatch — it logs two warnings instead,
and they are the first thing to check when a config appears to have no effect:

* `No HW configuration for nodes: ...` — nodes in the model that your file does not mention
  (often fine, e.g. DWCs and FIFOs)
* `Unused HW configurations: ...` — entries in your file that matched no node. **This one almost
  always means the node names in your config are stale.**

If both `target_fps` and `folding_config_file` are given, the file wins — `step_apply_folding_config`
runs after `step_target_fps_parallelization`.

See [DataflowBuildConfig Documentation](DataflowBuildConfig-Documentation) for the full set of
related options.

## Finding the bottleneck quickly

`dataflow_performance` collapses the per-layer cycle numbers into the three figures you usually
want:

```python
from finn.analysis.fpgadataflow.dataflow_performance import dataflow_performance

model.analysis(dataflow_performance)
# {'critical_path_cycles': ..., 'max_cycles': ..., 'max_cycles_node_name': 'MVAU_hls_0'}
```

`max_cycles_node_name` is the layer to unfold next. Note that this pass reads the
`cycles_estimate` node attribute rather than recomputing it, so `AnnotateCycles` must have run
first; the latency figure is deliberately pessimistic (it sums cycles along the critical path with
no overlap between executions).

In a normal build the same information lands in `<output_dir>/report/estimate_layer_cycles.json`
and `estimate_layer_resources.json`, written by `step_generate_estimate_reports`.

## Practical guidance

* **Iterate on estimates, not on synthesis.** An estimates-only build takes seconds; a full build
  takes hours. Do all folding exploration on the analysis passes and only synthesize a
  configuration you already believe in.
* **Unfold the bottleneck, then re-measure.** After every change the bottleneck moves. Fix one
  layer at a time and re-run `exp_cycles_per_layer`.
* **Balance, don't maximize.** A layer that is 10x faster than the slowest layer costs resources
  and buys nothing.
* **Watch memory efficiency, not just totals.** A low `BRAM_efficiency` means a layer is reserving
  block RAMs it barely uses — often fixable through `ram_style` rather than through folding.
* **Check for DWCs after retuning.** Stream-width mismatches introduced by an aggressive folding
  change are easy to miss in the cycle numbers.
* **Estimates are estimates.** The analytical models are good enough to rank configurations, but
  the authoritative numbers come from `post_synth_res` after synthesis.

## See also

* [Analysis Passes](Analysis-Passes) — `exp_cycles_per_layer`, `res_estimation`, `dataflow_performance`
* [Custom Operations](Custom-Operations#class-hierarchy) — where `get_exp_cycles()` and the
  resource models live, and what to implement when adding a foldable layer
* [Implementation Details](Internals#constraints-to-folding-factors-per-layer) — the full
  per-layer constraint table, `mem_mode`, and RTL SWG folding implications
* [DataflowBuildConfig Documentation](DataflowBuildConfig-Documentation) — `target_fps`,
  `folding_config_file`, `mvau_wwidth_max`, `folding_two_pass_relaxation`
* [Building an Accelerator](Building-an-Accelerator)
