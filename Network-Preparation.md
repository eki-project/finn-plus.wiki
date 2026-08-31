# Network Preparation Internals

![image](img/nw-prep.png)

The transformation-level view of everything between [Brevitas export](Brevitas-Export) and a model
ready for [hardware generation](Hardware-Build-Internals). For the conceptual overview aimed at
users, see [How a Build Works](End-to-End-Flow).

Everything here is built from [analysis passes](Analysis-Passes) and
[transformations](Writing-your-own-FINN-transformations-and-steps) operating on a
[`ModelWrapper`](Internals#modelwrapper).

## Tidy-up

Applied repeatedly throughout the flow to postprocess one transformation and prepare for the next.
These live in QONNX:

* `qonnx.transformation.general.GiveReadableTensorNames`, `GiveUniqueNodeNames`
* `qonnx.transformation.infer_datatypes.InferDataTypes`, `infer_shapes.InferShapes`
* `qonnx.transformation.fold_constants.FoldConstants`

`step_tidy_up` additionally runs `RemoveStaticGraphInputs`, and uses
`GiveUniqueNodeNamesRecursive` so subgraphs ([MLO](Multi-Layer-Offload-Internals)) are covered.

Because so much downstream code is keyed by node name, running these in the right places is not
cosmetic — analysis passes silently drop unnamed nodes.

## QONNX to FINN-ONNX

`step_qonnx_to_finn` counts `Quant`, `BipolarQuant`, `BinaryQuant` and `Trunc` nodes and returns
immediately if there are none — so an already-converted model passes through untouched. Otherwise it
runs QONNX's `cleanup_model` and then `ConvertQONNXtoFINN`, parameterized by a filter function.

The default filter, `default_filter_function_generator(max_multithreshold_bit_width=8)` in
[`quant_act_to_multithreshold.py`](../blob/main/src/finn/transformation/qonnx/quant_act_to_multithreshold.py),
declines to convert `Quant` nodes above the bit-width limit and logs a warning rather than failing.
Its docstring offers itself as a template for custom policies. Supporting transformations —
`fold_quant_weights`, `qonnx_activation_handlers`, `infer_quant_avg_pool_2d` — live alongside it in
[`finn.transformation.qonnx`](../blob/main/src/finn/transformation/qonnx).

## Streamlining

Eliminates floating-point operations by moving scale/shift parameters around, collapsing adjacent
ones, and absorbing them into `MultiThreshold` nodes. The theoretical background is
[Umuroglu & Jahre, *Streamlined Deployment for Quantized Neural Networks*](https://arxiv.org/pdf/1709.04060.pdf).

[`finn.transformation.streamline`](../blob/main/src/finn/transformation/streamline) is the largest
subsystem in the compiler — `reorder.py` alone is the biggest module in the tree — organized by
transformation family:

| Module | Contains |
|---|---|
| `reorder.py` | The `Move*` family — pushing scales/shifts past other operations |
| `absorb.py` | The `Absorb*` family — folding them into thresholds and weights |
| `collapse_repeated.py` | Merging adjacent same-type operations |
| `round_thresholds.py`, `sign_to_thres.py`, `remove.py` | Smaller cleanups |
| `streamline_plus.py` | `StreamlinePlus()` |

`StreamlinePlus()` is FINN+'s enhanced streamlining: a `ComposedTransformation` that applies a
carefully ordered set of `Move*`/`Absorb*` passes **exhaustively**, re-running until the graph stops
changing, rather than in a single fixed sequence. Ordering matters — the composition begins with
`MoveMulPastFork()` specifically so that scalar multiplication is pushed forward on skip connections
before `MoveAddPastMul` runs.

Streamlining is topology-sensitive and cannot be applied to all networks; this is where an unusual
model most often fails to compile.

## Convert to HW layers

Standard and QONNX nodes are matched to **abstract hardware layers** — placeholders that do not yet
correspond to any particular implementation.

The [`convert_to_hw`](../blob/main/src/finn/transformation/fpgadataflow/convert_to_hw) package
contains one `Convert*ToHW` module per operator type. The result is a mixture of HW and non-HW
layers; anything left unconverted is reported by the `unsupported_layers`
[analysis pass](Analysis-Passes).

Adding a new layer type means adding a module here — see
[Custom Operations](Custom-Operations#adding-a-new-hardware-layer-the-shape-of-the-work).

## Dataflow partitioning

`CreateDataflowPartition` splits the graph: the HW-layer portion moves into a child graph wrapped in
a `StreamingDataflowPartition` node, and the parent graph retains the non-HW layers.

This is why verification after this point needs `need_parent=True` and `save_intermediate_models` —
it must execute parent and child together. See
[Simulation Internals](Simulation-Internals#need_parent).

## Specialize layers

[`SpecializeLayers`](../blob/main/src/finn/transformation/fpgadataflow/specialize_layers.py)
rewrites each abstract layer into its `_hls` or `_rtl` variant. `_determine_impl_style` consults the
node's `preferred_impl_style` attribute (`""`, `"hls"`, `"rtl"`), the target FPGA part, and what the
layer actually supports — the preference is honoured where possible and otherwise falls back to a
sensible default.

The naming convention is load-bearing: variants are found by appending `_hls`/`_rtl` to the abstract
op type. See [Custom Operations](Custom-Operations#the-three-domain-structure).

## Folding

Layers arrive from specialization at `PE = SIMD = 1`. `step_target_fps_parallelization` and
`step_apply_folding_config` set the real values — see [Folding Internals](Folding-Internals).

At this point the model can be verified with cppsim, which exercises the generated C++ per layer;
see [Simulation Internals](Simulation-Internals#cppsim).

The result is a network of HLS/RTL layers with the desired folding, ready for
[Hardware Build Internals](Hardware-Build-Internals).

## See also

* [How a Build Works](End-to-End-Flow) — the same flow, conceptually, for users
* [Hardware Build Internals](Hardware-Build-Internals) — what happens next
* [Writing Custom Transformations and Steps](Writing-your-own-FINN-transformations-and-steps)
* [Implementation Details](Internals)
