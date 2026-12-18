This page contains the complete API reference for all modules in the `finn.transformation` package.

## Table of Contents

- [finn.transformation](#finntransformation)
- [finn.transformation.fpgadataflow](#finntransformationfpgadataflow)
- [finn.transformation.fpgadataflow.absorb\_into\_requant](#finntransformationfpgadataflowabsorb_into_requant)
- [finn.transformation.fpgadataflow.annotate\_cycles](#finntransformationfpgadataflowannotate_cycles)
- [finn.transformation.fpgadataflow.annotate\_resources](#finntransformationfpgadataflowannotate_resources)
- [finn.transformation.fpgadataflow.assign\_ddr\_weight\_offsets](#finntransformationfpgadataflowassign_ddr_weight_offsets)
- [finn.transformation.fpgadataflow.attention](#finntransformationfpgadataflowattention)
- [finn.transformation.fpgadataflow.attention\_heads](#finntransformationfpgadataflowattention_heads)
- [finn.transformation.fpgadataflow.build\_xo](#finntransformationfpgadataflowbuild_xo)
- [finn.transformation.fpgadataflow.cleanup](#finntransformationfpgadataflowcleanup)
- [finn.transformation.fpgadataflow.compile\_cppsim](#finntransformationfpgadataflowcompile_cppsim)
- [finn.transformation.fpgadataflow.convert\_to\_hw](#finntransformationfpgadataflowconvert_to_hw)
- [finn.transformation.fpgadataflow.convert\_to\_hw.binary\_matrix\_vector\_activation](#finntransformationfpgadataflowconvert_to_hwbinary_matrix_vector_activation)
- [finn.transformation.fpgadataflow.convert\_to\_hw.concat](#finntransformationfpgadataflowconvert_to_hwconcat)
- [finn.transformation.fpgadataflow.convert\_to\_hw.conv\_inp\_gen](#finntransformationfpgadataflowconvert_to_hwconv_inp_gen)
- [finn.transformation.fpgadataflow.convert\_to\_hw.crop](#finntransformationfpgadataflowconvert_to_hwcrop)
- [finn.transformation.fpgadataflow.convert\_to\_hw.duplicate\_streams](#finntransformationfpgadataflowconvert_to_hwduplicate_streams)
- [finn.transformation.fpgadataflow.convert\_to\_hw.elementwise\_binary\_operation](#finntransformationfpgadataflowconvert_to_hwelementwise_binary_operation)
- [finn.transformation.fpgadataflow.convert\_to\_hw.fm\_padding](#finntransformationfpgadataflowconvert_to_hwfm_padding)
- [finn.transformation.fpgadataflow.convert\_to\_hw.global\_acc\_pool](#finntransformationfpgadataflowconvert_to_hwglobal_acc_pool)
- [finn.transformation.fpgadataflow.convert\_to\_hw.hw\_softmax](#finntransformationfpgadataflowconvert_to_hwhw_softmax)
- [finn.transformation.fpgadataflow.convert\_to\_hw.label\_select](#finntransformationfpgadataflowconvert_to_hwlabel_select)
- [finn.transformation.fpgadataflow.convert\_to\_hw.layer\_norm](#finntransformationfpgadataflowconvert_to_hwlayer_norm)
- [finn.transformation.fpgadataflow.convert\_to\_hw.lookup](#finntransformationfpgadataflowconvert_to_hwlookup)
- [finn.transformation.fpgadataflow.convert\_to\_hw.pad1d](#finntransformationfpgadataflowconvert_to_hwpad1d)
- [finn.transformation.fpgadataflow.convert\_to\_hw.pool](#finntransformationfpgadataflowconvert_to_hwpool)
- [finn.transformation.fpgadataflow.convert\_to\_hw.pool\_from\_reduce](#finntransformationfpgadataflowconvert_to_hwpool_from_reduce)
- [finn.transformation.fpgadataflow.convert\_to\_hw.pwpolyf](#finntransformationfpgadataflowconvert_to_hwpwpolyf)
- [finn.transformation.fpgadataflow.convert\_to\_hw.quantized\_matrix\_vector\_activation](#finntransformationfpgadataflowconvert_to_hwquantized_matrix_vector_activation)
- [finn.transformation.fpgadataflow.convert\_to\_hw.relu\_as\_elementwise\_max](#finntransformationfpgadataflowconvert_to_hwrelu_as_elementwise_max)
- [finn.transformation.fpgadataflow.convert\_to\_hw.requant](#finntransformationfpgadataflowconvert_to_hwrequant)
- [finn.transformation.fpgadataflow.convert\_to\_hw.reshape](#finntransformationfpgadataflowconvert_to_hwreshape)
- [finn.transformation.fpgadataflow.convert\_to\_hw.select\_token](#finntransformationfpgadataflowconvert_to_hwselect_token)
- [finn.transformation.fpgadataflow.convert\_to\_hw.shuffle](#finntransformationfpgadataflowconvert_to_hwshuffle)
- [finn.transformation.fpgadataflow.convert\_to\_hw.split](#finntransformationfpgadataflowconvert_to_hwsplit)
- [finn.transformation.fpgadataflow.convert\_to\_hw.squeeze](#finntransformationfpgadataflowconvert_to_hwsqueeze)
- [finn.transformation.fpgadataflow.convert\_to\_hw.thresholding](#finntransformationfpgadataflowconvert_to_hwthresholding)
- [finn.transformation.fpgadataflow.convert\_to\_hw.unsqueeze](#finntransformationfpgadataflowconvert_to_hwunsqueeze)
- [finn.transformation.fpgadataflow.convert\_to\_hw.upsample](#finntransformationfpgadataflowconvert_to_hwupsample)
- [finn.transformation.fpgadataflow.convert\_to\_hw.vector\_vector\_activation](#finntransformationfpgadataflowconvert_to_hwvector_vector_activation)
- [finn.transformation.fpgadataflow.convert\_to\_hw.where](#finntransformationfpgadataflowconvert_to_hwwhere)
- [finn.transformation.fpgadataflow.create\_dataflow\_partition](#finntransformationfpgadataflowcreate_dataflow_partition)
- [finn.transformation.fpgadataflow.create\_stitched\_ip](#finntransformationfpgadataflowcreate_stitched_ip)
- [finn.transformation.fpgadataflow.externalize\_params](#finntransformationfpgadataflowexternalize_params)
- [finn.transformation.fpgadataflow.floorplan](#finntransformationfpgadataflowfloorplan)
- [finn.transformation.fpgadataflow.hlssynth\_ip](#finntransformationfpgadataflowhlssynth_ip)
- [finn.transformation.fpgadataflow.infer\_pixel\_padding\_deconv](#finntransformationfpgadataflowinfer_pixel_padding_deconv)
- [finn.transformation.fpgadataflow.insert\_dwc](#finntransformationfpgadataflowinsert_dwc)
- [finn.transformation.fpgadataflow.insert\_fifo](#finntransformationfpgadataflowinsert_fifo)
- [finn.transformation.fpgadataflow.insert\_hook](#finntransformationfpgadataflowinsert_hook)
- [finn.transformation.fpgadataflow.insert\_iodma](#finntransformationfpgadataflowinsert_iodma)
- [finn.transformation.fpgadataflow.insert\_tlastmarker](#finntransformationfpgadataflowinsert_tlastmarker)
- [finn.transformation.fpgadataflow.instrumentation](#finntransformationfpgadataflowinstrumentation)
- [finn.transformation.fpgadataflow.loop\_rolling](#finntransformationfpgadataflowloop_rolling)
- [finn.transformation.fpgadataflow.make\_driver](#finntransformationfpgadataflowmake_driver)
- [finn.transformation.fpgadataflow.make\_zynq\_proj](#finntransformationfpgadataflowmake_zynq_proj)
- [finn.transformation.fpgadataflow.minimize\_accumulator\_width](#finntransformationfpgadataflowminimize_accumulator_width)
- [finn.transformation.fpgadataflow.minimize\_weight\_bit\_width](#finntransformationfpgadataflowminimize_weight_bit_width)
- [finn.transformation.fpgadataflow.multifpga](#finntransformationfpgadataflowmultifpga)
- [finn.transformation.fpgadataflow.multifpga.aurora](#finntransformationfpgadataflowmultifpgaaurora)
- [finn.transformation.fpgadataflow.multifpga.aurora.link\_config\_transform](#finntransformationfpgadataflowmultifpgaauroralink_config_transform)
- [finn.transformation.fpgadataflow.multifpga.aurora.metadata](#finntransformationfpgadataflowmultifpgaaurorametadata)
- [finn.transformation.fpgadataflow.multifpga.aurora.partitioner](#finntransformationfpgadataflowmultifpgaaurorapartitioner)
- [finn.transformation.fpgadataflow.multifpga.aurora.prepare\_aurora](#finntransformationfpgadataflowmultifpgaauroraprepare_aurora)
- [finn.transformation.fpgadataflow.multifpga.communication\_kernels](#finntransformationfpgadataflowmultifpgacommunication_kernels)
- [finn.transformation.fpgadataflow.multifpga.create\_multi\_sdp](#finntransformationfpgadataflowmultifpgacreate_multi_sdp)
- [finn.transformation.fpgadataflow.multifpga.create\_network\_metadata](#finntransformationfpgadataflowmultifpgacreate_network_metadata)
- [finn.transformation.fpgadataflow.multifpga.graph](#finntransformationfpgadataflowmultifpgagraph)
- [finn.transformation.fpgadataflow.multifpga.metadata](#finntransformationfpgadataflowmultifpgametadata)
- [finn.transformation.fpgadataflow.multifpga.partition\_model](#finntransformationfpgadataflowmultifpgapartition_model)
- [finn.transformation.fpgadataflow.multifpga.partitioner](#finntransformationfpgadataflowmultifpgapartitioner)
- [finn.transformation.fpgadataflow.prepare\_cppsim](#finntransformationfpgadataflowprepare_cppsim)
- [finn.transformation.fpgadataflow.prepare\_ip](#finntransformationfpgadataflowprepare_ip)
- [finn.transformation.fpgadataflow.prepare\_rtlsim](#finntransformationfpgadataflowprepare_rtlsim)
- [finn.transformation.fpgadataflow.raise\_scalar\_to\_rank1](#finntransformationfpgadataflowraise_scalar_to_rank1)
- [finn.transformation.fpgadataflow.replace\_verilog\_relpaths](#finntransformationfpgadataflowreplace_verilog_relpaths)
- [finn.transformation.fpgadataflow.set\_exec\_mode](#finntransformationfpgadataflowset_exec_mode)
- [finn.transformation.fpgadataflow.set\_fifo\_depths](#finntransformationfpgadataflowset_fifo_depths)
- [finn.transformation.fpgadataflow.set\_folding](#finntransformationfpgadataflowset_folding)
- [finn.transformation.fpgadataflow.set\_loop\_boundary](#finntransformationfpgadataflowset_loop_boundary)
- [finn.transformation.fpgadataflow.simulation](#finntransformationfpgadataflowsimulation)
- [finn.transformation.fpgadataflow.simulation\_build](#finntransformationfpgadataflowsimulation_build)
- [finn.transformation.fpgadataflow.simulation\_connected](#finntransformationfpgadataflowsimulation_connected)
- [finn.transformation.fpgadataflow.simulation\_isolated](#finntransformationfpgadataflowsimulation_isolated)
- [finn.transformation.fpgadataflow.specialize\_layers](#finntransformationfpgadataflowspecialize_layers)
- [finn.transformation.fpgadataflow.stream\_slices](#finntransformationfpgadataflowstream_slices)
- [finn.transformation.fpgadataflow.synth\_ooc](#finntransformationfpgadataflowsynth_ooc)
- [finn.transformation.fpgadataflow.templates](#finntransformationfpgadataflowtemplates)
- [finn.transformation.fpgadataflow.transpose\_decomposition](#finntransformationfpgadataflowtranspose_decomposition)
- [finn.transformation.fpgadataflow.vitis\_build](#finntransformationfpgadataflowvitis_build)
- [finn.transformation.fpgadataflow.vitis\_linking\_configuration](#finntransformationfpgadataflowvitis_linking_configuration)
- [finn.transformation.fpgadataflow.vivado\_power\_estimation](#finntransformationfpgadataflowvivado_power_estimation)
- [finn.transformation.general](#finntransformationgeneral)
- [finn.transformation.move\_reshape](#finntransformationmove_reshape)
- [finn.transformation.multi\_dnn.multi\_dnn\_config](#finntransformationmulti_dnnmulti_dnn_config)
- [finn.transformation.multi\_dnn.multi\_dnn\_pr](#finntransformationmulti_dnnmulti_dnn_pr)
- [finn.transformation.multi\_dnn.multi\_dnn\_selectable](#finntransformationmulti_dnnmulti_dnn_selectable)
- [finn.transformation.multi\_dnn.multi\_dnn\_steps](#finntransformationmulti_dnnmulti_dnn_steps)
- [finn.transformation.multi\_dnn.multi\_dnn\_wrapper](#finntransformationmulti_dnnmulti_dnn_wrapper)
- [finn.transformation.multi\_dnn.multi\_dnn\_wrapper\_transformations](#finntransformationmulti_dnnmulti_dnn_wrapper_transformations)
- [finn.transformation.multi\_dnn.nodecontainer\_transformations](#finntransformationmulti_dnnnodecontainer_transformations)
- [finn.transformation.qonnx](#finntransformationqonnx)
- [finn.transformation.qonnx.convert\_qonnx\_to\_finn](#finntransformationqonnxconvert_qonnx_to_finn)
- [finn.transformation.qonnx.fold\_quant\_weights](#finntransformationqonnxfold_quant_weights)
- [finn.transformation.qonnx.give\_unique\_node\_names\_recursive](#finntransformationqonnxgive_unique_node_names_recursive)
- [finn.transformation.qonnx.infer\_quant\_avg\_pool\_2d](#finntransformationqonnxinfer_quant_avg_pool_2d)
- [finn.transformation.qonnx.qonnx\_activation\_handlers](#finntransformationqonnxqonnx_activation_handlers)
- [finn.transformation.qonnx.quant\_act\_to\_multithreshold](#finntransformationqonnxquant_act_to_multithreshold)
- [finn.transformation.squeeze](#finntransformationsqueeze)
- [finn.transformation.streamline](#finntransformationstreamline)
- [finn.transformation.streamline.absorb](#finntransformationstreamlineabsorb)
- [finn.transformation.streamline.collapse\_repeated](#finntransformationstreamlinecollapse_repeated)
- [finn.transformation.streamline.extract\_multithreshold\_scale\_bias](#finntransformationstreamlineextract_multithreshold_scale_bias)
- [finn.transformation.streamline.extract\_norm\_scale\_bias](#finntransformationstreamlineextract_norm_scale_bias)
- [finn.transformation.streamline.remove](#finntransformationstreamlineremove)
- [finn.transformation.streamline.reorder](#finntransformationstreamlinereorder)
- [finn.transformation.streamline.round\_thresholds](#finntransformationstreamlineround_thresholds)
- [finn.transformation.streamline.sign\_to\_thres](#finntransformationstreamlinesign_to_thres)
- [finn.transformation.streamline.streamline\_plus](#finntransformationstreamlinestreamline_plus)
- [finn.transformation.util](#finntransformationutil)

---

## finn.transformation

FINN transformations that operate on ModelWrapper instances.

<a id="finn.transformation.streamline"></a>

---

## finn.transformation.fpgadataflow

Transformations lowering, specializing, and preparing dataflow graphs for FPGA build.

<a id="finn.transformation.fpgadataflow.create_stitched_ip"></a>

---

## finn.transformation.fpgadataflow.absorb\_into\_requant

Transformation absorbing elementwise scale and bias operations into Requant nodes.

<a id="finn.transformation.fpgadataflow.absorb_into_requant.AbsorbElementwiseOpsIntoRequant"></a>

## AbsorbElementwiseOpsIntoRequant Objects

```python
class AbsorbElementwiseOpsIntoRequant(Transformation)
```

Absorb preceding ElementwiseMul and/or ElementwiseAdd into Requant.

Detects patterns where ElementwiseMul and/or ElementwiseAdd operations
(with const operand) precede a Requant node and absorbs them into the
Requant's scale and bias parameters.

Requant computes: clip(round(x * scale + bias), min, max)

Supported patterns:
- ElementwiseMul -> Requant: absorbed into scale
- ElementwiseAdd -> Requant: absorbed into bias
- ElementwiseMul -> ElementwiseAdd -> Requant: scale and bias

This transformation is run at the end of step_convert_to_hw after all HW
layers have been inferred.

The absorbed operations are removed from the graph and their constant
parameters are folded into the Requant's scale/bias initializers.

<a id="finn.transformation.fpgadataflow.absorb_into_requant.AbsorbElementwiseOpsIntoRequant.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Fold preceding constant ElementwiseMul/Add nodes into each Requant's scale and bias.

<a id="finn.transformation.fpgadataflow.templates"></a>

---

## finn.transformation.fpgadataflow.annotate\_cycles

Annotate the estimate of clock cycles per sample taken by each fpgadataflow node as an attribute
on the node.

<a id="finn.transformation.fpgadataflow.annotate_cycles.AnnotateCycles"></a>

## AnnotateCycles Objects

```python
class AnnotateCycles(Transformation)
```

Annotate the estimate of clock cycles per sample taken by each fpgadataflow
node as an attribute on the node.

<a id="finn.transformation.fpgadataflow.annotate_cycles.AnnotateCycles.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Constucts the AnnotateCycles transformation.

<a id="finn.transformation.fpgadataflow.annotate_cycles.AnnotateCycles.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, Literal[False]]
```

Annotate the estimate of clock cycles per sample taken for each layer.

<a id="finn.transformation.fpgadataflow.vivado_power_estimation"></a>

---

## finn.transformation.fpgadataflow.annotate\_resources

Module for annotate resources.

<a id="finn.transformation.fpgadataflow.annotate_resources.AnnotateResources"></a>

## AnnotateResources Objects

```python
class AnnotateResources(Transformation)
```

Annotate the amount of FPGA resources taken by each fpgadataflow
node as an attribute on the node, depending on the mode parameter:
* 'estimate' -- use the analytical estimation model
* 'hls' -- use results from the HLS synthesis report
* 'synth' -- use post-synthesis (Vivado or Vitis) report.

No annotations can be provided unless the relevant transformation for the
chosen mode (e.g. HLSSynthIP for hls) was previously run.

<a id="finn.transformation.fpgadataflow.annotate_resources.AnnotateResources.__init__"></a>

#### \_\_init\_\_

```python
def __init__(mode: str,
             fpgapart: str,
             override_res_dict: dict[str, Any] | None = None) -> None
```

Initialize instance.

<a id="finn.transformation.fpgadataflow.annotate_resources.AnnotateResources.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, Literal[False]]
```

Apply transformation.

<a id="finn.transformation.fpgadataflow.absorb_into_requant"></a>

---

## finn.transformation.fpgadataflow.assign\_ddr\_weight\_offsets

Transformation assigning DDR address offsets to MLO loops and their weights.

<a id="finn.transformation.fpgadataflow.assign_ddr_weight_offsets.AssignMemoryOffset"></a>

## AssignMemoryOffset Objects

```python
class AssignMemoryOffset(Transformation)
```

Assign non-overlapping DDR address offsets to FINNLoop frames and MVAU_rtl weights.

<a id="finn.transformation.fpgadataflow.assign_ddr_weight_offsets.AssignMemoryOffset.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Walk the model and assign address offsets; the graph is never marked as modified.

<a id="finn.transformation.fpgadataflow.create_dataflow_partition"></a>

---

## finn.transformation.fpgadataflow.attention

Transformations for converting scaled dot-product attention patterns to FINN hardware layers.

This module provides transformations to detect and convert multi-node ONNX patterns
representing scaled dot-product attention into single FINN custom hardware operations,
enabling efficient FPGA implementation of transformer attention mechanisms.

<a id="finn.transformation.fpgadataflow.attention.InferScaledDotProductAttention"></a>

## InferScaledDotProductAttention Objects

```python
class InferScaledDotProductAttention(Transformation)
```

Convert the operator pattern corresponding to scaled dot-product attention to
the hardware custom operator node.

<a id="finn.transformation.fpgadataflow.attention.InferScaledDotProductAttention.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the transform to a whole model graph.

<a id="finn.transformation.fpgadataflow.attention.AbsorbMultiThresholdIntoScaledDotProductAttention"></a>

## AbsorbMultiThresholdIntoScaledDotProductAttention Objects

```python
class AbsorbMultiThresholdIntoScaledDotProductAttention(Transformation)
```

Absorb a MultiThreshold into ScaledDotProductAttention if there is not
already an activation included.

<a id="finn.transformation.fpgadataflow.attention.AbsorbMultiThresholdIntoScaledDotProductAttention.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the transform to a whole model graph.

<a id="finn.transformation.fpgadataflow.build_xo"></a>

---

## finn.transformation.fpgadataflow.attention\_heads

Transformations for multi-head attention patterns in FPGA dataflow.

<a id="finn.transformation.fpgadataflow.attention_heads.InferMultiHeads"></a>

## InferMultiHeads Objects

```python
class InferMultiHeads(Transformation)
```

Infer multi-head attention patterns and convert to custom operators.

Converts Reshape and Transpose patterns to SplitMultiHeads and
MergeMultiHeads hardware custom operators.

<a id="finn.transformation.fpgadataflow.attention_heads.InferMultiHeads.apply"></a>

#### apply

```python
def apply(model: ModelWrapper)
```

Apply the transformation to infer multi-head patterns in the model graph.

<a id="finn.transformation.fpgadataflow.attention_heads.MoveSplitMultiHeadsPastMultiThreshold"></a>

## MoveSplitMultiHeadsPastMultiThreshold Objects

```python
class MoveSplitMultiHeadsPastMultiThreshold(Transformation)
```

Move SplitMultiHeads operation past MultiThreshold operation.

Required as a precondition for unrolling attention heads.

<a id="finn.transformation.fpgadataflow.attention_heads.MoveSplitMultiHeadsPastMultiThreshold.apply"></a>

#### apply

```python
def apply(model: ModelWrapper)
```

Apply the transformation to move SplitMultiHeads past MultiThreshold.

<a id="finn.transformation.fpgadataflow.attention_heads.MoveMergeMultiHeadsPastMultiThreshold"></a>

## MoveMergeMultiHeadsPastMultiThreshold Objects

```python
class MoveMergeMultiHeadsPastMultiThreshold(Transformation)
```

Move MergeMultiHeads operation past MultiThreshold operation.

Avoids merging excessively large streams and potentially allows absorbing
thresholds into the attention operator.

<a id="finn.transformation.fpgadataflow.attention_heads.MoveMergeMultiHeadsPastMultiThreshold.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the transformation to move MergeMultiHeads past MultiThreshold.

<a id="finn.transformation.fpgadataflow.attention_heads.is_multi_head_attention"></a>

#### is\_multi\_head\_attention

```python
def is_multi_head_attention(node: NodeProto, model: ModelWrapper) -> bool
```

Detect if a node is part of a multi-head attention pattern.

Returns True if the node is a ScaledDotProductAttention with proper
SplitMultiHeads and MergeMultiHeads operations.

<a id="finn.transformation.fpgadataflow.attention_heads.UnrollMultiHeadAttention"></a>

## UnrollMultiHeadAttention Objects

```python
class UnrollMultiHeadAttention(Transformation)
```

Unroll multiple attention heads for parallel implementation.

Transforms the ONNX graph to implement attention heads in parallel.

<a id="finn.transformation.fpgadataflow.attention_heads.UnrollMultiHeadAttention.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the transformation to unroll multi-head attention.

<a id="finn.transformation.fpgadataflow.attention_heads.InferSplitIntoSplitMultiHeads"></a>

## InferSplitIntoSplitMultiHeads Objects

```python
class InferSplitIntoSplitMultiHeads(Transformation)
```

Infer multi-head split layers from ONNX Split nodes operating on the last axis.

<a id="finn.transformation.fpgadataflow.attention_heads.InferSplitIntoSplitMultiHeads.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Replace eligible Split nodes with SplitMultiHeads HW nodes.

<a id="finn.transformation.fpgadataflow.replace_verilog_relpaths"></a>

---

## finn.transformation.fpgadataflow.build\_xo

Build XO files for FINN IP core(s).

<a id="finn.transformation.fpgadataflow.build_xo.CreateVitisXO"></a>

## CreateVitisXO Objects

```python
class CreateVitisXO(Transformation)
```

Create a Vitis object file from a stitched FINN IP.

Outcome if successful: sets the vitis_xo attribute in the ONNX
ModelProto's metadata_props field with the name of the object file as value.
The object file can be found under the ip subdirectory.

<a id="finn.transformation.fpgadataflow.build_xo.CreateVitisXO.__init__"></a>

#### \_\_init\_\_

```python
def __init__(ip_name: str = "finn_design") -> None
```

Initialize CreateVitisXO transformation.

<a id="finn.transformation.fpgadataflow.build_xo.CreateVitisXO.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply CreateVitisXO transformation to create Vitis object file.

<a id="finn.transformation.fpgadataflow.build_xo.BuildAllXOs"></a>

## BuildAllXOs Objects

```python
class BuildAllXOs(Transformation)
```

Build all XOs from SDPs in the graph using `CreateVitisXO`. Assigns IODMAs to nodes without
successors or predecessors.

<a id="finn.transformation.fpgadataflow.build_xo.BuildAllXOs.__init__"></a>

#### \_\_init\_\_

```python
def __init__(fpga_part: str,
             synth_clk_period_ns: float,
             reset_pipeline_stages: int = 0,
             stream_register_slices: bool = False,
             synth_options: str = "") -> None
```

Build all XOs; see `CreateStitchedIP` for the three kernel options.

<a id="finn.transformation.fpgadataflow.build_xo.BuildAllXOs.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Build all XOs.

<a id="finn.transformation.fpgadataflow.minimize_accumulator_width"></a>

---

## finn.transformation.fpgadataflow.cleanup

Transformation removing generated files and projects of fpgadataflow nodes.

<a id="finn.transformation.fpgadataflow.cleanup.CleanUp"></a>

## CleanUp Objects

```python
class CleanUp(Transformation)
```

Remove any generated files for fpgadataflow nodes.

<a id="finn.transformation.fpgadataflow.cleanup.CleanUp.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Initialize instance.

<a id="finn.transformation.fpgadataflow.cleanup.CleanUp.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Delete the PYNQ and IP stitching projects and each node's generated code directories.

<a id="finn.transformation.fpgadataflow.attention"></a>

---

## finn.transformation.fpgadataflow.compile\_cppsim

For every node: compile C++ code in node attribute "code_gen_dir_cppsim"
and save path to executables in node attribute "executable_path".
All nodes in the graph must have the fpgadataflow backend attribute.

<a id="finn.transformation.fpgadataflow.compile_cppsim.CompileCppSim"></a>

## CompileCppSim Objects

```python
class CompileCppSim(NodeLocalTransformation)
```

For every node: compile C++ code in node attribute "code_gen_dir_cppsim"
and save path to executables in node attribute "executable_path".
All nodes in the graph must have the fpgadataflow backend attribute.

To use these executables, exec_mode must be set to "cppsim" (using transformation
SetExecMode) and the model has to be executed using execute_onnx() from
finn.core.onnx_exec

* num_workers (int or None) number of parallel workers, see documentation in
  NodeLocalTransformation for more details.

<a id="finn.transformation.fpgadataflow.compile_cppsim.CompileCppSim.__init__"></a>

#### \_\_init\_\_

```python
def __init__(num_workers: int | None = None) -> None
```

Initialize the transformation.

<a id="finn.transformation.fpgadataflow.compile_cppsim.CompileCppSim.applyNodeLocal"></a>

#### applyNodeLocal

```python
def applyNodeLocal(node: NodeProto) -> tuple[NodeProto, bool]
```

Compile C++ code for a single node.

<a id="finn.transformation.fpgadataflow.insert_tlastmarker"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw

Transformations converting abstract FINN-ONNX nodes into HWCustomOp layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.elementwise_binary_operation"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.binary\_matrix\_vector\_activation

Convert XnorPopcountMatMul layers to MVAU HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.binary_matrix_vector_activation.InferBinaryMatrixVectorActivation"></a>

## InferBinaryMatrixVectorActivation Objects

```python
class InferBinaryMatrixVectorActivation(Transformation)
```

Convert XnorPopcountMatMul layers to MatrixVectorActivation layers.

Any immediately following MultiThreshold layers will also be absorbed into the MVAU.

<a id="finn.transformation.fpgadataflow.convert_to_hw.binary_matrix_vector_activation.InferBinaryMatrixVectorActivation.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Initialize the transformation.

<a id="finn.transformation.fpgadataflow.convert_to_hw.binary_matrix_vector_activation.InferBinaryMatrixVectorActivation.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation to convert XnorPopcountMatMul to MVAU nodes.

This transformation identifies XnorPopcountMatMul operations and converts them
to FINN's custom MVAU (Matrix Vector Activation Unit) nodes, potentially
absorbing following MultiThreshold layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.where"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.concat

Convert Concat nodes operating on the last axis into StreamingConcat HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.concat.InferConcatLayer"></a>

## InferConcatLayer Objects

```python
class InferConcatLayer(Transformation)
```

Convert suitable Concat nodes (operating on last/-1 axis) into StreamingConcat HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.concat.InferConcatLayer.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation to convert Concat operations to StreamingConcat hardware layers.

This transformation identifies Concat operations operating on the last axis
and converts them to FINN's custom StreamingConcat nodes.

<a id="finn.transformation.fpgadataflow.convert_to_hw.pool_from_reduce"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.conv\_inp\_gen

Convert Im2Col layers to ConvolutionInputGenerator HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.conv_inp_gen.InferConvInpGen"></a>

## InferConvInpGen Objects

```python
class InferConvInpGen(Transformation)
```

Convert Im2Col layers to ConvolutionInputGenerator layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.conv_inp_gen.InferConvInpGen.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Initialize the transformation.

<a id="finn.transformation.fpgadataflow.convert_to_hw.conv_inp_gen.InferConvInpGen.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the transformation to infer ConvolutionInputGenerator layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.label_select"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.crop

Convert Gather layers describing a crop into Crop HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.crop.elements_are_consecutive"></a>

#### elements\_are\_consecutive

```python
def elements_are_consecutive(indices: "np.ndarray") -> bool
```

Are elements consecutive (max diff. 1 between all adjacent elements)?.

<a id="finn.transformation.fpgadataflow.convert_to_hw.crop.InferCrop"></a>

## InferCrop Objects

```python
class InferCrop(Transformation)
```

Find gather layers that can be converted into a Crop layer
and replace them with a Crop layer.

<a id="finn.transformation.fpgadataflow.convert_to_hw.crop.InferCrop.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Find gather layers that can be converted into a Crop layer
and replace them with a Crop layer.

<a id="finn.transformation.fpgadataflow.convert_to_hw.crop.InferCrop.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the transformation.

<a id="finn.transformation.fpgadataflow.convert_to_hw"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.duplicate\_streams

Insert DuplicateStreams HW layers for tensors with fanout >= 2.

<a id="finn.transformation.fpgadataflow.convert_to_hw.duplicate_streams.InferDuplicateStreamsLayer"></a>

## InferDuplicateStreamsLayer Objects

```python
class InferDuplicateStreamsLayer(Transformation)
```

Insert a DuplicateStreams HW layer for any tensor with fanout >= 2.

<a id="finn.transformation.fpgadataflow.convert_to_hw.duplicate_streams.InferDuplicateStreamsLayer.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the transformation to insert DuplicateStreams HW layers where needed.

<a id="finn.transformation.fpgadataflow.convert_to_hw.layer_norm"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.elementwise\_binary\_operation

Convert supported elementwise binary operations to FINN custom HW ops.

<a id="finn.transformation.fpgadataflow.convert_to_hw.elementwise_binary_operation.lift_to_rank1"></a>

#### lift\_to\_rank1

```python
def lift_to_rank1(name: str, model: ModelWrapper) -> None
```

Lift scalar to rank-1 tensor.

Converts scalar tensors (shape []) to rank-1 tensors with a single element (shape [1]).

<a id="finn.transformation.fpgadataflow.convert_to_hw.elementwise_binary_operation.InferElementwiseBinaryOperation"></a>

## InferElementwiseBinaryOperation Objects

```python
class InferElementwiseBinaryOperation(Transformation)
```

Convert supported elementwise binary operations to their FINN custom operation.

<a id="finn.transformation.fpgadataflow.convert_to_hw.elementwise_binary_operation.InferElementwiseBinaryOperation.reject_output_dequant"></a>

#### reject\_output\_dequant

```python
@staticmethod
def reject_output_dequant(model: ModelWrapper, node: NodeProto) -> bool
```

Filter function to filter out the last elementwise Mul operation.

Typically filters output de-quantization operations which should happen off-chip.

<a id="finn.transformation.fpgadataflow.convert_to_hw.elementwise_binary_operation.InferElementwiseBinaryOperation.__init__"></a>

#### \_\_init\_\_

```python
def __init__(_filter: "Callable[..., bool] | None" = None) -> None
```

Initialize the transformation method with an optional filter function.

<a id="finn.transformation.fpgadataflow.convert_to_hw.elementwise_binary_operation.InferElementwiseBinaryOperation.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the transform to convert elementwise binary operations to FINN custom ops.

<a id="finn.transformation.fpgadataflow.convert_to_hw.shuffle"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.fm\_padding

Convert standalone ONNX Pad layers to FMPadding HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.fm_padding.InferFMPadding"></a>

## InferFMPadding Objects

```python
class InferFMPadding(Transformation)
```

Convert Pad layers to FMPadding layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.fm_padding.InferFMPadding.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the transformation to the entire model graph.

<a id="finn.transformation.fpgadataflow.convert_to_hw.select_token"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.global\_acc\_pool

Convert GlobalAveragePool nodes to GlobalAccPool HW layers plus a scalar Mul.

<a id="finn.transformation.fpgadataflow.convert_to_hw.global_acc_pool.InferGlobalAccPoolLayer"></a>

## InferGlobalAccPoolLayer Objects

```python
class InferGlobalAccPoolLayer(Transformation)
```

Convert any GlobalAveragePool into a GlobalAccPool HW layer and a scalar Mul.

<a id="finn.transformation.fpgadataflow.convert_to_hw.global_acc_pool.InferGlobalAccPoolLayer.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation to infer GlobalAccPool hardware layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.pwpolyf"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.hw\_softmax

Convert Softmax nodes to HWSoftmax HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.hw_softmax.InferHWSoftmax"></a>

## InferHWSoftmax Objects

```python
class InferHWSoftmax(Transformation)
```

Infers a regular softmax node without merging the multithreshold
and setting the softmax to perform the quantisation.

<a id="finn.transformation.fpgadataflow.convert_to_hw.hw_softmax.InferHWSoftmax.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Infers a regular softmax node without merging the multithreshold
and setting the softmax to perform the quantisation.

<a id="finn.transformation.fpgadataflow.convert_to_hw.hw_softmax.InferHWSoftmax.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, Literal[False]]
```

Apply the transformation.

<a id="finn.transformation.fpgadataflow.convert_to_hw.unsqueeze"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.label\_select

Convert TopK nodes to LabelSelect HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.label_select.InferLabelSelectLayer"></a>

## InferLabelSelectLayer Objects

```python
class InferLabelSelectLayer(Transformation)
```

Convert any TopK into a LabelSelect HW layer.

<a id="finn.transformation.fpgadataflow.convert_to_hw.label_select.InferLabelSelectLayer.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation to convert TopK nodes to LabelSelect hardware layers.

This transformation identifies TopK operations and converts them to FINN's
custom LabelSelect nodes for hardware acceleration.

<a id="finn.transformation.fpgadataflow.set_exec_mode"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.layer\_norm

Convert LayerNormalization nodes to LayerNorm HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.layer_norm.InferLayerNorm"></a>

## InferLayerNorm Objects

```python
class InferLayerNorm(Transformation)
```

Convert LayerNorm into HW, only norming over channel dim.
This transform is adapted from Brainsmith InferLayerNorm.

<a id="finn.transformation.fpgadataflow.convert_to_hw.layer_norm.InferLayerNorm.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, Literal[False]]
```

Apply the transformation.

<a id="finn.transformation.fpgadataflow.convert_to_hw.requant"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.lookup

Convert Gather nodes with a constant first operand into Lookup HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.lookup.InferLookupLayer"></a>

## InferLookupLayer Objects

```python
class InferLookupLayer(Transformation)
```

Convert Gather nodes with constant op0 into Lookup HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.lookup.InferLookupLayer.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation to convert Gather operations to Lookup hardware layers.

This transformation identifies Gather operations with constant first operand
and converts them to FINN's custom Lookup nodes for hardware acceleration.

<a id="finn.transformation.fpgadataflow.convert_to_hw.global_acc_pool"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.pad1d

Convert Concat-based 1D padding / CLS token insertion into Pad1D HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.pad1d.InferPad1DLayer"></a>

## InferPad1DLayer Objects

```python
class InferPad1DLayer(Transformation)
```

Convert 1D Concat padding patterns into Pad1D.

This covers class-token insertion as ``Concat([cls_token, tokens], axis=1)``
as well as constant left/right 1D padding around one streamed tensor.

<a id="finn.transformation.fpgadataflow.convert_to_hw.pad1d.InferPad1DLayer.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Replace Concat nodes that pad one streamed tensor with constants by Pad1D nodes.

<a id="finn.transformation.fpgadataflow.convert_to_hw.duplicate_streams"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.pool

Replace Pool layers with Im2col + Pool HW layer combinations when kernel_shape > strides.

<a id="finn.transformation.fpgadataflow.convert_to_hw.pool.InferPool"></a>

## InferPool Objects

```python
class InferPool(Transformation)
```

If kernel_shape > strides, replace Pool layer with Im2col + pool combination.

When kernel_shape > strides, replaces Pool layer with Im2col followed by
pool (with kernel_shape == strides), plus Transpose layers to keep the
original data layout.

<a id="finn.transformation.fpgadataflow.convert_to_hw.pool.InferPool.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation to convert Pool operations with kernel_shape > strides.

<a id="finn.transformation.fpgadataflow.convert_to_hw.lookup"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.pool\_from\_reduce

Infer Pool HW layers from lowered pooling, i.e., Im2Col+Reduce.

<a id="finn.transformation.fpgadataflow.convert_to_hw.pool_from_reduce.InferPoolFromReduce"></a>

## InferPoolFromReduce Objects

```python
class InferPoolFromReduce(Transformation)
```

Infer pooling hardware from lowered pooling, i.e., Im2Col+Reduce.

<a id="finn.transformation.fpgadataflow.convert_to_hw.pool_from_reduce.InferPoolFromReduce.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, Literal[False]]
```

Apply transformation to convert lowered pooling to hardware.

<a id="finn.transformation.fpgadataflow.convert_to_hw.pool"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.pwpolyf

Convert activation functions (GELU, SiLU, Sigmoid, Tanh, Erf-GELU) into PWPolyF HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.pwpolyf.InferPWPolyFLayer"></a>

## InferPWPolyFLayer Objects

```python
class InferPWPolyFLayer(Transformation)
```

Convert activations to piecewise polynomial HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.pwpolyf.InferPWPolyFLayer.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Initialize instance.

<a id="finn.transformation.fpgadataflow.convert_to_hw.pwpolyf.InferPWPolyFLayer.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Replace PWPolyFunction ops and matched activation patterns by PWPolyF nodes.

<a id="finn.transformation.fpgadataflow.convert_to_hw.thresholding"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.quantized\_matrix\_vector\_activation

Convert MatMul layers with quantized inputs and weights to MVAU HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.quantized_matrix_vector_activation.InferQuantizedMatrixVectorActivation"></a>

## InferQuantizedMatrixVectorActivation Objects

```python
class InferQuantizedMatrixVectorActivation(Transformation)
```

Convert MatMul layers with quantized inputs and weights to
MatrixVectorActivation layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.quantized_matrix_vector_activation.InferQuantizedMatrixVectorActivation.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation to convert MatMul to MVAU nodes.

<a id="finn.transformation.fpgadataflow.convert_to_hw.upsample"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.relu\_as\_elementwise\_max

Convert ReLU into ElementwiseMaximum(in, 0) HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.relu_as_elementwise_max.InferReLUAsElementwiseMax"></a>

## InferReLUAsElementwiseMax Objects

```python
class InferReLUAsElementwiseMax(Transformation)
```

Converts ReLU into ElementwiseMaximum(in, 0).

<a id="finn.transformation.fpgadataflow.convert_to_hw.relu_as_elementwise_max.InferReLUAsElementwiseMax.reject_unsupported_dtypes"></a>

#### reject\_unsupported\_dtypes

```python
@staticmethod
def reject_unsupported_dtypes(model: ModelWrapper, node: NodeProto) -> bool
```

Filter function to filter out any operation involving any floating-point tensor.

<a id="finn.transformation.fpgadataflow.convert_to_hw.relu_as_elementwise_max.InferReLUAsElementwiseMax.__init__"></a>

#### \_\_init\_\_

```python
def __init__(
        _filter: "Callable[..., bool] | None" = reject_unsupported_dtypes
) -> None
```

Initialize the transformation method with an optional filter function.

<a id="finn.transformation.fpgadataflow.convert_to_hw.relu_as_elementwise_max.InferReLUAsElementwiseMax.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the transformation.

<a id="finn.transformation.fpgadataflow.convert_to_hw.pad1d"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.requant

Convert MultiThreshold or Quant nodes to Requant HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.requant.InferRequantLayer"></a>

## InferRequantLayer Objects

```python
class InferRequantLayer(Transformation)
```

Convert MultiThreshold or Quant nodes to Requant.

For MultiThreshold nodes where all channels have uniform (equal-step) thresholds,
the comparison-based threshold lookup can be replaced with a simpler
requantization operation:

    output = clip(round(input * scale + bias), min, max)

where:
    scale = 1.0 / step_size
    bias = 0.5 - first_threshold / step_size

For Quant nodes with scale=1 and zeropt=0 (after ExtractQuantScaleZeroPt),
the operation simplifies to:

    output = clip(round(input), min, max)

which is Requant with scale=1 and bias=0.

This transformation is optional and provides an alternative implementation
to InferThresholdingLayer. The Requant node can then be specialized to
either HLS or RTL backend.

<a id="finn.transformation.fpgadataflow.convert_to_hw.requant.InferRequantLayer.__init__"></a>

#### \_\_init\_\_

```python
def __init__(bitwidth_threshold: int | None = None) -> None
```

Initialize instance.

**Arguments**:

- `bitwidth_threshold` - If set, only convert MultiThreshold nodes with output
  bitwidth >= bitwidth_threshold. If None, convert all nodes with uniform
  thresholds. This allows using Thresholding for low-bitwidth outputs (more
  efficient) and Requant for high-bitwidth outputs. Quant nodes are always
  converted.

<a id="finn.transformation.fpgadataflow.convert_to_hw.requant.InferRequantLayer.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation.

<a id="finn.transformation.fpgadataflow.convert_to_hw.conv_inp_gen"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.reshape

Convert the ONNX Reshape operator to the corresponding FINN HW custom operation.

<a id="finn.transformation.fpgadataflow.convert_to_hw.reshape.InferReshape"></a>

## InferReshape Objects

```python
class InferReshape(Transformation)
```

Converts ONNX Reshape operator to the corresponding HWCustomOp.

<a id="finn.transformation.fpgadataflow.convert_to_hw.reshape.InferReshape.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the transform to convert Reshape operations hardware.

<a id="finn.transformation.fpgadataflow.convert_to_hw.concat"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.select\_token

Convert scalar Gather (token selection) nodes into SelectToken HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.select_token.InferSelectTokenLayer"></a>

## InferSelectTokenLayer Objects

```python
class InferSelectTokenLayer(Transformation)
```

Convert a scalar Gather on the token axis into SelectToken.

<a id="finn.transformation.fpgadataflow.convert_to_hw.select_token.InferSelectTokenLayer.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Replace scalar Gather nodes on the token axis by SelectToken nodes.

<a id="finn.transformation.fpgadataflow.convert_to_hw.binary_matrix_vector_activation"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.shuffle

Convert Transpose (optionally with surrounding Reshape) layers into Shuffle HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.shuffle.skip_first_node_transpose"></a>

#### skip\_first\_node\_transpose

```python
def skip_first_node_transpose(model: ModelWrapper, node: NodeProto) -> bool
```

Default filter for InferShuffle: skip Transpose if it's the first node in the graph.
This is useful for image classification networks where the first transpose converts
NCHW to NHWC layout for data preprocessing.

<a id="finn.transformation.fpgadataflow.convert_to_hw.shuffle.InferShuffle"></a>

## InferShuffle Objects

```python
class InferShuffle(Transformation)
```

Find transpose layers with (optionally) reshape layers around them
and convert them into a shuffle operator.

<a id="finn.transformation.fpgadataflow.convert_to_hw.shuffle.InferShuffle.__init__"></a>

#### \_\_init\_\_

```python
def __init__(
    _filter:
    "Callable[[ModelWrapper, NodeProto], bool]" = skip_first_node_transpose
) -> None
```

Initialize instance.

<a id="finn.transformation.fpgadataflow.convert_to_hw.shuffle.InferShuffle.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the transformation.

<a id="finn.transformation.fpgadataflow.convert_to_hw.fm_padding"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.split

Convert Split nodes operating on the last axis into StreamingSplit HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.split.InferSplitLayer"></a>

## InferSplitLayer Objects

```python
class InferSplitLayer(Transformation)
```

Convert suitable Split nodes (operating on last/-1 axis) into StreamingSplit HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.split.InferSplitLayer.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation to convert Split operations to StreamingSplit hardware layers.

This transformation identifies Split operations operating on the last axis
and converts them to FINN's custom StreamingSplit nodes.

<a id="finn.transformation.fpgadataflow.convert_to_hw.reshape"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.squeeze

Convert the ONNX Squeeze operation to the corresponding FINN HW custom operation.

<a id="finn.transformation.fpgadataflow.convert_to_hw.squeeze.InferSqueeze"></a>

## InferSqueeze Objects

```python
class InferSqueeze(Transformation)
```

Converts the Squeeze operation to the corresponding FINN custom operation.

<a id="finn.transformation.fpgadataflow.convert_to_hw.squeeze.InferSqueeze.apply"></a>

#### apply

```python
def apply(model: ModelWrapper)
```

Apply the transform to convert Squeeze operations to FINN custom ops.

<a id="finn.transformation.fpgadataflow.convert_to_hw.relu_as_elementwise_max"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.thresholding

Convert MultiThreshold layers to standalone Thresholding HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.thresholding.InferThresholdingLayer"></a>

## InferThresholdingLayer Objects

```python
class InferThresholdingLayer(Transformation)
```

Convert any MultiThreshold into a standalone thresholding layer.

<a id="finn.transformation.fpgadataflow.convert_to_hw.thresholding.InferThresholdingLayer.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Initialize the transformation.

<a id="finn.transformation.fpgadataflow.convert_to_hw.thresholding.InferThresholdingLayer.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the transformation to infer standalone thresholding layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.squeeze"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.unsqueeze

Convert the ONNX Unsqueeze operation to the corresponding FINN HW custom operation.

<a id="finn.transformation.fpgadataflow.convert_to_hw.unsqueeze.InferUnsqueeze"></a>

## InferUnsqueeze Objects

```python
class InferUnsqueeze(Transformation)
```

Convert the Unsqueeze operation to the corresponding FINN custom operation.

<a id="finn.transformation.fpgadataflow.convert_to_hw.unsqueeze.InferUnsqueeze.apply"></a>

#### apply

```python
def apply(model: ModelWrapper)
```

Apply the transform to convert Unsqueeze operations to FINN custom ops.

<a id="finn.transformation.fpgadataflow.convert_to_hw.split"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.upsample

Convert Upsample and Resize nodes to UpsampleNearestNeighbour HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.upsample.InferUpsample"></a>

## InferUpsample Objects

```python
class InferUpsample(Transformation)
```

Convert Upsample and Resize nodes to UpsampleNearestNeighbour nodes.

<a id="finn.transformation.fpgadataflow.convert_to_hw.upsample.InferUpsample.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the transformation to infer UpsampleNearestNeighbour nodes.

<a id="finn.transformation.fpgadataflow.convert_to_hw.hw_softmax"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.vector\_vector\_activation

Convert MatMul layers belonging to depthwise convolutions to VVAU HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.vector_vector_activation.InferVectorVectorActivation"></a>

## InferVectorVectorActivation Objects

```python
class InferVectorVectorActivation(Transformation)
```

Convert MatMul layers to VectorVectorActivation layers for depthwise convolutions.

Converts MatMul layers with quantized inputs and weights to VectorVectorActivation
layers, if the sparsity annotation of the weight matrix indicates that the MatMul
layer belongs to a depthwise convolution. Any immediately following MultiThreshold
layers will also be absorbed into the VVAU.

<a id="finn.transformation.fpgadataflow.convert_to_hw.vector_vector_activation.InferVectorVectorActivation.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Initialize the transformation.

<a id="finn.transformation.fpgadataflow.convert_to_hw.vector_vector_activation.InferVectorVectorActivation.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation to convert MatMul to VVAU nodes for depthwise convolutions.

<a id="finn.transformation.fpgadataflow.convert_to_hw.crop"></a>

---

## finn.transformation.fpgadataflow.convert\_to\_hw.where

Convert Where nodes into HWWhere HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw.where.InferWhereLayer"></a>

## InferWhereLayer Objects

```python
class InferWhereLayer(Transformation)
```

Convert ONNX Where(condition, X, Y) into a streaming HWWhere layer.

<a id="finn.transformation.fpgadataflow.convert_to_hw.where.InferWhereLayer.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Replace supported Where nodes by HWWhere nodes.

<a id="finn.transformation.fpgadataflow.convert_to_hw.quantized_matrix_vector_activation"></a>

---

## finn.transformation.fpgadataflow.create\_dataflow\_partition

Module for create dataflow partition.

<a id="finn.transformation.fpgadataflow.create_dataflow_partition.CreateDataflowPartition"></a>

## CreateDataflowPartition Objects

```python
class CreateDataflowPartition(Transformation)
```

Split a graph into two graphs; one which contains non-FINN-dataflow nodes
and a StreamingDataflowPartition node, and another which only contains
FINN dataflow nodes. The StreamingDataflowPartition has a model attribute
that indicates the filename for the second graph that only contains
dataflow nodes. No action is taken if there are no dataflow nodes.

<a id="finn.transformation.fpgadataflow.create_dataflow_partition.CreateDataflowPartition.__init__"></a>

#### \_\_init\_\_

```python
def __init__(partition_model_dir: str | None = None) -> None
```

Initialize instance.

<a id="finn.transformation.fpgadataflow.create_dataflow_partition.CreateDataflowPartition.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, Literal[False]]
```

Apply transformation.

<a id="finn.transformation.fpgadataflow.set_loop_boundary"></a>

---

## finn.transformation.fpgadataflow.create\_stitched\_ip

Create stitched IP from FINN dataflow graph.

This module provides transformations to create a Vivado IP Block Design project
from generated IPs in a FINN dataflow graph.

<a id="finn.transformation.fpgadataflow.create_stitched_ip.is_external_input"></a>

#### is\_external\_input

```python
def is_external_input(model: ModelWrapper, node: "NodeProto", i: int) -> bool
```

Check if input i of node should be made external.

Returns True only if input is unconnected and has no initializer.
Exception: second input of FC layers when mem_mode is external.

<a id="finn.transformation.fpgadataflow.create_stitched_ip.is_external_output"></a>

#### is\_external\_output

```python
def is_external_output(model: ModelWrapper, node: "NodeProto", i: int) -> bool
```

Check if output i of node should be made external.

Returns True only if output is unconnected.

<a id="finn.transformation.fpgadataflow.create_stitched_ip.RESET_PIPE_VLNV"></a>

#### RESET\_PIPE\_VLNV

The packaged finn-rtllib reset stage (`finn-rtllib/reset_pipe`).

<a id="finn.transformation.fpgadataflow.create_stitched_ip.RESET_TREE_CELL"></a>

#### RESET\_TREE\_CELL

The kernel-level reset stage every node's own stage is fed from.

<a id="finn.transformation.fpgadataflow.create_stitched_ip.RESET_TREE_FANOUT"></a>

#### RESET\_TREE\_FANOUT

Loads per replica of the kernel-level stage. Fed straight from the platform's
reset register, the 118 per-node stages of one SLR made a single net that
spread over the whole SLR and routed in 9.8 ns (0.25 ns of slack at 100 MHz);
below the opt_design replication threshold, it was never split.
Synthesis replicates the tree stage per this many loads. Fan-out alone is not
enough, though: a replica's 16 loads lie anywhere in the SLR, it settles at
their centroid, and its farthest net still routed in 9.3 ns (0.42 ns of slack,
same day). Distance is bounded by the per-node stages instead: the placer
spreads a node's two registers along the way from the replica to the node
(`DataflowBuildConfig.reset_pipeline_stages`).

<a id="finn.transformation.fpgadataflow.create_stitched_ip.STITCH_LIBRARY_REPOS_PROP"></a>

#### STITCH\_LIBRARY\_REPOS\_PROP

Metadata property listing the finn-rtllib IP repositories the stitched block
design takes cores from besides the nodes' own (memstream, reset_pipe,
axi_info). The packaged stitched IP regenerates these cores as its children,
so every project that instantiates it needs the same repositories; without
reset_pipe, every Zynq link failed with "Cannot upgrade to invalid target ''"
on the partitions' ap_rst_n_tree.

<a id="finn.transformation.fpgadataflow.create_stitched_ip.reset_cell_name"></a>

#### reset\_cell\_name

```python
def reset_cell_name(node_name: str) -> str
```

Name of the reset_pipe cell that feeds a node's reset in the stitched design.

<a id="finn.transformation.fpgadataflow.create_stitched_ip.stitched_ip_library_repos"></a>

#### stitched\_ip\_library\_repos

```python
def stitched_ip_library_repos(model: ModelWrapper) -> list[str]
```

finn-rtllib IP repositories a project needs to instantiate the model's stitched IP.

<a id="finn.transformation.fpgadataflow.create_stitched_ip.kernel_xdc_export_tcl"></a>

#### kernel\_xdc\_export\_tcl

```python
def kernel_xdc_export_tcl(block_name: str) -> list[str]
```

Tcl that writes the synthesized kernel's constraints relative to its block design.

The packaged kernel is a DCP-based IP: at link time Vivado replaces the kernel
cell's contents with the checkpoint, whose top holds the block design as
``<block>_i``. The IP integrator scopes an IP's constraint file to a cell
``inst`` below the IP cell by default, which such a kernel does not have, so
every FINN kernel XDC was dropped with ``Designutils 20-1275`` (on every Alveo
link). The file is therefore written
relative to ``<block>_i`` and packaged scoped to that cell
(:func:`kernel_xdc_package_tcl`), the combination that applied in the link.

<a id="finn.transformation.fpgadataflow.create_stitched_ip.kernel_xdc_package_tcl"></a>

#### kernel\_xdc\_package\_tcl

```python
def kernel_xdc_package_tcl(block_name: str) -> list[str]
```

Tcl that adds the kernel's XDC to the packaged IP, scoped to its block design cell.

See :func:`kernel_xdc_export_tcl` for why the file is scoped to ``<block>_i``.

<a id="finn.transformation.fpgadataflow.create_stitched_ip.CreateStitchedIP"></a>

## CreateStitchedIP Objects

```python
class CreateStitchedIP(Transformation)
```

Create a Vivado IP Block Design project from all the generated IPs of a
graph. All nodes in the graph must have the fpgadataflow backend attribute,
and the PrepareIP transformation must have been previously run on
the graph. The resulting block design is also packaged as IP. The
transformation gets the fpgapart as a string.

Outcome if successful: sets the vivado_stitch_proj attribute in the ONNX
ModelProto's metadata_props field, with the created project dir as the
value. A make_project.tcl script is also placed under the same folder,
which is called to instantiate the per-layer IPs and stitch them together.
The packaged block design IP can be found under the ip subdirectory.

<a id="finn.transformation.fpgadataflow.create_stitched_ip.CreateStitchedIP.__init__"></a>

#### \_\_init\_\_

```python
def __init__(fpgapart: str,
             clk_ns: float,
             ip_name: str = "finn_design",
             run_synth: bool = False,
             run_pnr: bool = False,
             signature: list | None = None,
             nodecontainer: bool = False,
             functional_simulation: bool = False,
             synth_jobs: int | None = None,
             reset_pipeline_stages: int = 0,
             stream_register_slices: bool = False,
             synth_options: str = "") -> None
```

Initialize CreateStitchedIP transformation.

**Arguments**:

- `fpgapart` - FPGA part identifier
- `clk_ns` - Clock period in nanoseconds
- `ip_name` - Name for the IP design
- `run_synth` - Synthesize the stitched design (out-of-context) and package the IP
  with the resulting DCP/stub instead of sources (required for Vitis)
- `run_pnr` - Additionally run place & route on the synthesized design and write
  out-of-context utilization/timing/power reports (implies run_synth)
- `signature` - Optional signature list [customer, application, version]
- `nodecontainer` - Whether the stitched design is a NodeContainer body, in which
  case the AXI stream interfaces keep their original names instead of being
  renamed to the m_axis_<n>/s_axis_<n> scheme
- `functional_simulation` - Whether to generate functional simulation wrapper
- `synth_jobs` - Number of Vivado synthesis jobs (``launch_runs -jobs``) for the
  functional-simulation and OOC synthesis runs; defaults to the FINN worker
  count. The per-node projects of the FIFO-sizing simulation pass a small value,
  since their handful of runs would otherwise all synthesize at once and multiply
  the memory footprint of every parallel node build.
- `reset_pipeline_stages` - Register ``ap_rst_n`` this many times in front of
  every node (a `reset_pipe` cell named ``<node>_rst`` per node, from
  finn-rtllib, left unconstrained so the placer strings its registers
  out between the tree stage and the node), behind one kernel-level
  stage (`RESET_TREE_CELL`) that synthesis replicates per
  `RESET_TREE_FANOUT` loads; 0 keeps the direct connection. See
  `DataflowBuildConfig.reset_pipeline_stages`.
- `stream_register_slices` - Put an auto-pipelined AXI-stream register slice
  (``<node>_in<i>_slice``) in front of every node input another node
  drives, FIFOs excepted; see `finn.transformation.fpgadataflow.stream_slices`
  and `DataflowBuildConfig.stream_register_slices`.
- `synth_options` - Extra ``synth_design`` options for the kernel's out-of-context
  synthesis (Vitis only), e.g. ``-retiming``; see
  `vitis_linking_configuration.kernel_synth_options`.

<a id="finn.transformation.fpgadataflow.create_stitched_ip.CreateStitchedIP.library_repos"></a>

#### library\_repos

```python
def library_repos() -> list[str]
```

finn-rtllib IP repositories the block design takes cores from.

Recorded on the model as `STITCH_LIBRARY_REPOS_PROP` for the projects that
instantiate the packaged stitched IP (see `stitched_ip_library_repos`).

<a id="finn.transformation.fpgadataflow.create_stitched_ip.CreateStitchedIP.is_double_pumped"></a>

#### is\_double\_pumped

```python
def is_double_pumped(node: "NodeProto") -> bool
```

Check if node uses double-pumped compute or memory.

<a id="finn.transformation.fpgadataflow.create_stitched_ip.CreateStitchedIP.connect_clk_rst"></a>

#### connect\_clk\_rst

```python
def connect_clk_rst(node: "NodeProto") -> None
```

Connect clock and reset signals for a node.

<a id="finn.transformation.fpgadataflow.create_stitched_ip.CreateStitchedIP.insert_register_slice"></a>

#### insert\_register\_slice

```python
def insert_register_slice(node: "NodeProto", i: int, src: str,
                          dst: str) -> None
```

Put an auto-pipelined AXI-stream register slice between two stream pins.

The slice is clocked with the kernel clock and reset like the node it feeds
(from the node's reset_pipe cell when there is a reset pipeline, so the two
leave reset together), and takes its data width from the stream it is
connected to.

<a id="finn.transformation.fpgadataflow.create_stitched_ip.CreateStitchedIP.connect_axi"></a>

#### connect\_axi

```python
def connect_axi(node: "NodeProto", model: "ModelWrapper") -> None
```

Connect AXI-Lite and AXI-MM interfaces for a node.

<a id="finn.transformation.fpgadataflow.create_stitched_ip.CreateStitchedIP.connect_m_axis_external"></a>

#### connect\_m\_axis\_external

```python
def connect_m_axis_external(node: "NodeProto", idx: int | None = None) -> None
```

Make AXI Stream master interface(s) external.

<a id="finn.transformation.fpgadataflow.create_stitched_ip.CreateStitchedIP.connect_s_axis_external"></a>

#### connect\_s\_axis\_external

```python
def connect_s_axis_external(node: "NodeProto", idx: int | None = None) -> None
```

Make AXI Stream slave interface(s) external.

<a id="finn.transformation.fpgadataflow.create_stitched_ip.CreateStitchedIP.connect_ap_none_external"></a>

#### connect\_ap\_none\_external

```python
def connect_ap_none_external(node: "NodeProto") -> None
```

Make ap_none interfaces external.

<a id="finn.transformation.fpgadataflow.create_stitched_ip.CreateStitchedIP.connect_base_address"></a>

#### connect\_base\_address

```python
def connect_base_address(node: "NodeProto") -> None
```

Expose a single shared base_address port for all nodes that have one (MLO DDR).

<a id="finn.transformation.fpgadataflow.create_stitched_ip.CreateStitchedIP.insert_sim_ctrl"></a>

#### insert\_sim\_ctrl

```python
def insert_sim_ctrl() -> None
```

Add the sim_ctrl module which exposes a sim_finish port to flush simulation-only
logic (e.g. FIFO gauge logs) before the simulation is closed.

<a id="finn.transformation.fpgadataflow.create_stitched_ip.CreateStitchedIP.insert_signature"></a>

#### insert\_signature

```python
def insert_signature(checksum_count: int) -> None
```

Insert AXI info signature component into the design.

<a id="finn.transformation.fpgadataflow.create_stitched_ip.CreateStitchedIP.apply"></a>

#### apply

```python
def apply(model: "ModelWrapper") -> tuple[ModelWrapper, Literal[False]]
```

Apply the CreateStitchedIP transformation to the model.

<a id="finn.transformation.fpgadataflow.assign_ddr_weight_offsets"></a>

---

## finn.transformation.fpgadataflow.externalize\_params

Transformation for externalizing weight parameters via IODMA inputs.

<a id="finn.transformation.fpgadataflow.externalize_params.ExternalizeParams"></a>

## ExternalizeParams Objects

```python
class ExternalizeParams(Transformation)
```

Create top-level graph inputs for IODMAs serving layers where weights are
marked as external using mem_mode="external".

<a id="finn.transformation.fpgadataflow.externalize_params.ExternalizeParams.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Initialize the transformation.

<a id="finn.transformation.fpgadataflow.externalize_params.ExternalizeParams.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the transformation to externalize DMA-fed weights.

<a id="finn.transformation.fpgadataflow"></a>

---

## finn.transformation.fpgadataflow.floorplan

Floorplanning transformation for dataflow graphs.

<a id="finn.transformation.fpgadataflow.floorplan.Floorplan"></a>

## Floorplan Objects

```python
class Floorplan(Transformation)
```

Perform Floorplanning of the dataflow design.


floorplan: path to a JSON containing a dictionary with SLR assignments
           for each node in the ONNX graph. Must be parse-able by
           the ApplyConfig transform.

The transform applies the properties in the supplied JSON then:
-Separates DMAs into their own partitions IDs,
-If not explicitly assigned, assigns DWCs to SLRs to minimize SLLs required
-If not explicitly assigned, assigns FIFOs to the SLR of the upstream node

<a id="finn.transformation.fpgadataflow.floorplan.Floorplan.__init__"></a>

#### \_\_init\_\_

```python
def __init__(floorplan: str | None = None) -> None
```

Initialize the transform with an optional floorplan file.

<a id="finn.transformation.fpgadataflow.floorplan.Floorplan.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply floorplanning and partition assignment to the model.

<a id="finn.transformation.fpgadataflow.synth_ooc"></a>

---

## finn.transformation.fpgadataflow.hlssynth\_ip

HLSSynthIP transformation.

<a id="finn.transformation.fpgadataflow.hlssynth_ip.HLSSynthIP"></a>

## HLSSynthIP Objects

```python
class HLSSynthIP(NodeLocalTransformation)
```

For each HLS node: generate IP block from code in folder
that is referenced in node attribute "code_gen_dir_ipgen"
and save path of generated project in node attribute "ipgen_path".
All nodes in the graph must have the fpgadataflow backend attribute.
Any nodes that already have a ipgen_path attribute pointing to a valid path
will be skipped.

This transformation calls Vitis HLS for synthesis, so it will run for
some time (minutes to hours depending on configuration).

* num_workers (int or None) number of parallel workers, see documentation in
  NodeLocalTransformation for more details.

<a id="finn.transformation.fpgadataflow.hlssynth_ip.HLSSynthIP.__init__"></a>

#### \_\_init\_\_

```python
def __init__(fpgapart: str | None = None,
             num_workers: int | None = None) -> None
```

Initialize the transformation with the given FPGA part and number of workers.

<a id="finn.transformation.fpgadataflow.hlssynth_ip.HLSSynthIP.applyNodeLocal"></a>

#### applyNodeLocal

```python
def applyNodeLocal(node: "NodeProto") -> tuple[NodeProto, Literal[False]]
```

Apply the transformation to a single node.
See documentation in NodeLocalTransformation for more details.

<a id="finn.transformation.fpgadataflow.prepare_ip"></a>

---

## finn.transformation.fpgadataflow.infer\_pixel\_padding\_deconv

Infer pixel-padding lowering for ConvTranspose nodes.

<a id="finn.transformation.fpgadataflow.infer_pixel_padding_deconv.InferPixelPaddingDeconv"></a>

## InferPixelPaddingDeconv Objects

```python
class InferPixelPaddingDeconv(Transformation)
```

Lowering and conversion of ConvTranspose (NCHW) nodes to
InputDilation + Im2Col + MatMul (NHWC) surrounded by Transpose nodes
note: this transformation produces a mix of hw layers and non hw layers
to implement this on an FPGA the Im2Col and MatMul nodes need to be converted to hw layers
after applying this transformation and the resulting transpose nodes need to be streamlined.
See deconv test case under tests/fpgadataflow for an example.

<a id="finn.transformation.fpgadataflow.infer_pixel_padding_deconv.InferPixelPaddingDeconv.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply ConvTranspose lowering into pixel padding and matmul.

<a id="finn.transformation.move_reshape"></a>

---

## finn.transformation.fpgadataflow.insert\_dwc

Insert StreamingDataWidthConverter nodes between mismatched layers.

<a id="finn.transformation.fpgadataflow.insert_dwc.InsertDWC"></a>

## InsertDWC Objects

```python
class InsertDWC(Transformation)
```

Add data width converters between layers where necessary.

<a id="finn.transformation.fpgadataflow.insert_dwc.InsertDWC.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Initialize the transformation.

<a id="finn.transformation.fpgadataflow.insert_dwc.InsertDWC.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Insert DWC nodes where stream widths do not match.

<a id="finn.transformation.fpgadataflow.infer_pixel_padding_deconv"></a>

---

## finn.transformation.fpgadataflow.insert\_fifo

Insert FIFO nodes into fpgadataflow graphs.

This transformation derives FIFO depths from adjacent node attributes and
inserts StreamingFIFO nodes where appropriate.

<a id="finn.transformation.fpgadataflow.insert_fifo.InsertFIFO"></a>

## InsertFIFO Objects

```python
class InsertFIFO(Transformation)
```

Inserting FIFOs in the beginning and end of the graph as well as

between fpgadataflow nodes.

Takes the setting for the depth from the surrounding nodes by extracting
node attribute 'outFIFODepths' of the previous and node attribute 'inFIFODepths'
of the subsequent node. max() of these two values sets the FIFO depth.

Constructor arguments:

**Arguments**:

- `ram_style`: the StreamingFIFO.ram_style attribute to be set on
the created FIFOs. The default "auto" lets FINN pick a backing per
depth and width, see StreamingFIFO.resolve_ram_style()
- `create_shallow_fifos`: Normally, shallow-depth (<=2) FIFOs
won't be created since HLS streaming interfaces
    already have a degree of buffering.
    Override with this parameter.


The other node attributes necessary to create a FIFO node are taken from the
node the FIFO node is inserted after: 'folded_shape' and 'dtype'

<a id="finn.transformation.fpgadataflow.insert_fifo.InsertFIFO.__init__"></a>

#### \_\_init\_\_

```python
def __init__(create_shallow_fifos: bool = False,
             ram_style: str = "auto") -> None
```

Initialize InsertFIFO transformation.

<a id="finn.transformation.fpgadataflow.insert_fifo.InsertFIFO.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the transformation to insert FIFOs in the model.

<a id="finn.transformation.fpgadataflow.raise_scalar_to_rank1"></a>

---

## finn.transformation.fpgadataflow.insert\_hook

Insert hook layers into dataflow graphs based on node attributes.

<a id="finn.transformation.fpgadataflow.insert_hook.InsertHook"></a>

## InsertHook Objects

```python
class InsertHook(Transformation)
```

Inserting hook layer after each layer that has the node attribute
'output_hook' specified.

<a id="finn.transformation.fpgadataflow.insert_hook.InsertHook.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Initialize the transformation.

<a id="finn.transformation.fpgadataflow.insert_hook.InsertHook.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Insert supported hook nodes after eligible operators.

<a id="finn.transformation.fpgadataflow.simulation_connected"></a>

---

## finn.transformation.fpgadataflow.insert\_iodma

Insert IODMA nodes at graph boundaries and external weights.

<a id="finn.transformation.fpgadataflow.insert_iodma.InsertIODMA"></a>

## InsertIODMA Objects

```python
class InsertIODMA(Transformation)
```

Insert DMA nodes on inputs and outputs, or as specified by filters in
the constructor.

<a id="finn.transformation.fpgadataflow.insert_iodma.InsertIODMA.__init__"></a>

#### \_\_init\_\_

```python
def __init__(max_intfwidth: int = 32,
             insert_input: bool = True,
             insert_output: bool = True,
             insert_extmemw: bool = True) -> None
```

Initialize the transformation with insertion options.

<a id="finn.transformation.fpgadataflow.insert_iodma.InsertIODMA.get_mem_init"></a>

#### get\_mem\_init

```python
def get_mem_init(weights: np.ndarray, pe: int, simd: int) -> np.ndarray
```

Return a matrix ready for pack_innermost_dim_as_hex_string with
reverse=False (finn.util.data_packing) to return the memory init file
little endian packed.
That is, get_mem_init returns:
elem(pe,simd)
addr = 0: [(pe-1,simd-1),(pe-1,simd-2),...(0,1),(0,0)]
addr = 1: [(pe-1,simd*2-1),.......(0,simd+1),(0,simd)]
.

<a id="finn.transformation.fpgadataflow.insert_iodma.InsertIODMA.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Insert IODMA nodes for inputs, outputs, and external weights.

<a id="finn.transformation.fpgadataflow.annotate_resources"></a>

---

## finn.transformation.fpgadataflow.insert\_tlastmarker

Transformation that inserts TLastMarker_hls nodes at the beginning and/or end of a graph
if they are not already present.

<a id="finn.transformation.fpgadataflow.insert_tlastmarker.InsertTLastMarker"></a>

## InsertTLastMarker Objects

```python
class InsertTLastMarker(Transformation)
```

Ensure that the graph is started/terminated with a TLastMarker_hls node, inserting
one if necessary.
Use constructor args to determine type of TLastMarker to be inserted.
More information available on the TLastMarker documentation.

<a id="finn.transformation.fpgadataflow.insert_tlastmarker.InsertTLastMarker.__init__"></a>

#### \_\_init\_\_

```python
def __init__(both: bool = False,
             external: bool = True,
             dynamic: bool = True) -> None
```

Construct the InsertTLastMarker transformation.

<a id="finn.transformation.fpgadataflow.insert_tlastmarker.InsertTLastMarker.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the InsertTLastMarker transformation to the provided model.

<a id="finn.transformation.fpgadataflow.insert_iodma"></a>

---

## finn.transformation.fpgadataflow.instrumentation

Transformations for generating and simulating instrumentation IP.

<a id="finn.transformation.fpgadataflow.instrumentation.collect_ip_dirs"></a>

#### collect\_ip\_dirs

```python
def collect_ip_dirs(model: ModelWrapper, ipstitch_path: str) -> list[str]
```

Collect list of all IP directories required by the design.

<a id="finn.transformation.fpgadataflow.instrumentation.GenerateInstrumentationIP"></a>

## GenerateInstrumentationIP Objects

```python
class GenerateInstrumentationIP(Transformation)
```

Generate instrumentation IP for performance monitoring.

<a id="finn.transformation.fpgadataflow.instrumentation.GenerateInstrumentationIP.__init__"></a>

#### \_\_init\_\_

```python
def __init__(fpga_part: str,
             clk_period_ns: float,
             avg_n: int = 64,
             output_format: str = "ip",
             steady_state: bool = False) -> None
```

Initialize instrumentation IP generation with FPGA part and clock settings.

``steady_state`` adds the steady-state registers (window min/max, idle cycles, oldest
pending age) used by the live FIFO sizing driver; without it the generated wrapper is
the plain one with the unchanged register map.

<a id="finn.transformation.fpgadataflow.instrumentation.GenerateInstrumentationIP.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Generate instrumentation IP core.

<a id="finn.transformation.fpgadataflow.instrumentation.PrepareInstrumentationSim"></a>

## PrepareInstrumentationSim Objects

```python
class PrepareInstrumentationSim(Transformation)
```

Prepare simulation environment for instrumentation.

<a id="finn.transformation.fpgadataflow.instrumentation.PrepareInstrumentationSim.__init__"></a>

#### \_\_init\_\_

```python
def __init__(fpga_part: str) -> None
```

Initialize instrumentation simulation preparation.

<a id="finn.transformation.fpgadataflow.instrumentation.PrepareInstrumentationSim.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Prepare scripts for simulating instrumentation IP.

<a id="finn.transformation.fpgadataflow.instrumentation.RunInstrumentationSim"></a>

## RunInstrumentationSim Objects

```python
class RunInstrumentationSim(Transformation)
```

Run instrumentation simulation to collect performance data.

<a id="finn.transformation.fpgadataflow.instrumentation.RunInstrumentationSim.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Initialize instrumentation simulation runner.

<a id="finn.transformation.fpgadataflow.instrumentation.RunInstrumentationSim.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Run instrumentation simulation script.

<a id="finn.transformation.fpgadataflow.attention_heads"></a>

---

## finn.transformation.fpgadataflow.loop\_rolling

Loop extraction and rolling utilities for fpgadataflow graphs.

<a id="finn.transformation.fpgadataflow.loop_rolling.get_constant_from_value"></a>

#### get\_constant\_from\_value

```python
def get_constant_from_value(value: ir.Value) -> np.ndarray | None
```

Get the constant value of a tensor.

<a id="finn.transformation.fpgadataflow.loop_rolling.same_values"></a>

#### same\_values

```python
def same_values(inputs: list[ir.Value]) -> bool
```

Check if all inputs have the same constant value.

<a id="finn.transformation.fpgadataflow.loop_rolling.build_loop_replace_pattern"></a>

#### build\_loop\_replace\_pattern

```python
def build_loop_replace_pattern(
        graph: ir.Graph,
        loop_body: "LoopBodyTemplate") -> osh.ReplacementPatternGraph
```

Build a replacement pattern graph for a repeated loop body.

<a id="finn.transformation.fpgadataflow.loop_rolling.LoopExtraction"></a>

## LoopExtraction Objects

```python
class LoopExtraction(Transformation)
```

Extract repeated subgraphs into a loop body template.

<a id="finn.transformation.fpgadataflow.loop_rolling.LoopExtraction.__init__"></a>

#### \_\_init\_\_

```python
def __init__(hierarchy_list: list[list[str]],
             loop_body_template_path: str | Path | None = None) -> None
```

Initialize with a list of module hierarchies to extract and the path the extracted
loop body template is saved to (defaults to a fresh build directory).

<a id="finn.transformation.fpgadataflow.loop_rolling.LoopExtraction.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply loop extraction and replace nodes with function calls.

<a id="finn.transformation.fpgadataflow.loop_rolling.add_finn_datatype_if_needed"></a>

#### add\_finn\_datatype\_if\_needed

```python
def add_finn_datatype_if_needed(tensor: ir.Value) -> None
```

Ensure the tensor metadata includes a FINN datatype.

<a id="finn.transformation.fpgadataflow.loop_rolling.validate_loop_type"></a>

#### validate\_loop\_type

```python
def validate_loop_type(loop_node: ir.Node) -> None
```

Validate that the node is a FINNLoop.

<a id="finn.transformation.fpgadataflow.loop_rolling.validate_loop_attributes"></a>

#### validate\_loop\_attributes

```python
def validate_loop_attributes(loop_node: ir.Node) -> None
```

Validate required attributes on the FINNLoop node.

<a id="finn.transformation.fpgadataflow.loop_rolling.tensor_has_finn_datatype"></a>

#### tensor\_has\_finn\_datatype

```python
def tensor_has_finn_datatype(tensor: ir.Value) -> bool
```

Return True if the tensor metadata includes a FINN datatype.

<a id="finn.transformation.fpgadataflow.loop_rolling.finn_datatypes_match"></a>

#### finn\_datatypes\_match

```python
def finn_datatypes_match(datatype_a: str, datatype_b: str) -> bool
```

Return True when two FINN datatype strings match.

<a id="finn.transformation.fpgadataflow.loop_rolling.tensor_types_match"></a>

#### tensor\_types\_match

```python
def tensor_types_match(value_a: ir.Value, value_b: ir.Value) -> bool
```

Return True when two IR values have the same type.

<a id="finn.transformation.fpgadataflow.loop_rolling.tensor_shapes_match"></a>

#### tensor\_shapes\_match

```python
def tensor_shapes_match(value_a: ir.Value, value_b: ir.Value) -> bool
```

Return True when two IR values have the same shape.

<a id="finn.transformation.fpgadataflow.loop_rolling.validate_loop_io_tensor_pair"></a>

#### validate\_loop\_io\_tensor\_pair

```python
def validate_loop_io_tensor_pair(tensor_a: ir.Value,
                                 tensor_b: ir.Value) -> None
```

Validate type, shape, and FINN datatype alignment for a tensor pair.

<a id="finn.transformation.fpgadataflow.loop_rolling.validate_loop_io_tensors"></a>

#### validate\_loop\_io\_tensors

```python
def validate_loop_io_tensors(loop_node: ir.Node) -> None
```

Validate FINNLoop input/output tensor pairs.

<a id="finn.transformation.fpgadataflow.loop_rolling.validate_loop_node"></a>

#### validate\_loop\_node

```python
def validate_loop_node(loop_node: ir.Node) -> None
```

Validate FINNLoop node structure and metadata.

<a id="finn.transformation.fpgadataflow.loop_rolling.LoopBodyInputType"></a>

## LoopBodyInputType Objects

```python
class LoopBodyInputType(Enum)
```

Enumeration of loop body input kinds.

<a id="finn.transformation.fpgadataflow.loop_rolling.LoopBodyInputType.__str__"></a>

#### \_\_str\_\_

```python
def __str__() -> str
```

Return the enum name as a string.

<a id="finn.transformation.fpgadataflow.loop_rolling.LoopBodyTemplate"></a>

## LoopBodyTemplate Objects

```python
class LoopBodyTemplate()
```

Encapsulate loop body graph patterns and function templates.

<a id="finn.transformation.fpgadataflow.loop_rolling.LoopBodyTemplate.__init__"></a>

#### \_\_init\_\_

```python
def __init__(filename: str | Path) -> None
```

Load a loop body template from disk.

<a id="finn.transformation.fpgadataflow.loop_rolling.LoopBodyTemplate.build_function_match_pattern"></a>

#### build\_function\_match\_pattern

```python
def build_function_match_pattern(
        graph: ir.Graph,
        use_iteration_ext: bool = True
) -> tuple[osh.GraphPattern, list[ir.Node]]
```

Build a pattern that matches inlined loop body instances.

<a id="finn.transformation.fpgadataflow.loop_rolling.LoopBodyTemplate.load"></a>

#### load

```python
def load(filename: str | Path) -> None
```

Load the loop body template from an ONNX file.

<a id="finn.transformation.fpgadataflow.loop_rolling.LoopBodyTemplate.update"></a>

#### update

```python
def update() -> None
```

Refresh the serialized model proto from the IR graph.

<a id="finn.transformation.fpgadataflow.loop_rolling.LoopBodyTemplate.save"></a>

#### save

```python
def save(filename: str | Path) -> None
```

Save the loop body template to an ONNX file.

<a id="finn.transformation.fpgadataflow.loop_rolling.LoopBodyTemplate.set_signature_index"></a>

#### set\_signature\_index

```python
def set_signature_index(index: int, stype: "LoopBodyInputType") -> None
```

Set the input signature type at the given index.

<a id="finn.transformation.fpgadataflow.loop_rolling.LoopBodyTemplate.output_signature"></a>

#### output\_signature

```python
@property
def output_signature() -> list["LoopBodyInputType"]
```

Return the output signature (without iterator/condition inputs).

<a id="finn.transformation.fpgadataflow.loop_rolling.LoopRolling"></a>

## LoopRolling Objects

```python
class LoopRolling(Transformation)
```

Boilerplate Transformation for loop rolling in fpgadataflow.

<a id="finn.transformation.fpgadataflow.loop_rolling.LoopRolling.__init__"></a>

#### \_\_init\_\_

```python
def __init__(loop_body_template: "LoopBodyTemplate") -> None
```

Initialize the transformation with a loop body template.

<a id="finn.transformation.fpgadataflow.loop_rolling.LoopRolling.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply loop rolling to repeated function calls.

<a id="finn.transformation.fpgadataflow.annotate_cycles"></a>

---

## finn.transformation.fpgadataflow.make\_driver

Create C++ and PYNQ drivers for FINN-generated accelerators.

<a id="finn.transformation.fpgadataflow.make_driver.update_bitfile_path_after_copy"></a>

#### update\_bitfile\_path\_after\_copy

```python
def update_bitfile_path_after_copy(device: int, bitfile_path: Path,
                                   json_path: Path) -> None
```

Update the xclbinPath in the JSON configuration to point to the new bitfile location.

**Arguments**:

- `device` _int_ - Device for which to update the path.
- `json_path` _Path_ - Path to the JSON configuration file
- `bitfile_path` _Path_ - New path to the bitfile (.xclbin)

<a id="finn.transformation.fpgadataflow.make_driver.MakeCPPDriver"></a>

## MakeCPPDriver Objects

```python
class MakeCPPDriver(Transformation)
```

Create CPP code to correctly interface the generated
accelerator, including data packing/unpacking. Should be called
after conversion to HLS layers, folding and the creation of
dataflow partitions for correct operation.
platform: has to be "alveo", otherwise an error is thrown
Outcome if successful: sets the cpp_driver_dir attribute in the ONNX
ModelProto's metadata_props field, with the created driver dir as the
value.
runtime writeable weights not yet supported.

<a id="finn.transformation.fpgadataflow.make_driver.MakeCPPDriver.resolve_dt_name"></a>

#### resolve\_dt\_name

```python
@staticmethod
def resolve_dt_name(s: str) -> str
```

Resolve datatype name for C++ driver code generation.

**Arguments**:

- `s` - Datatype string to resolve
  

**Returns**:

  Resolved C++ datatype name
  

**Raises**:

- `FINNInternalError` - If datatype is unknown

<a id="finn.transformation.fpgadataflow.make_driver.MakeCPPDriver.__init__"></a>

#### \_\_init\_\_

```python
def __init__(platform: str, version: str, host_mem: str) -> None
```

Initialize MakeCPPDriver transformation.

**Arguments**:

- `platform` - Target platform (must be "alveo")
- `version` - Version of finn-cpp-driver to use ("latest" or commit hash)
- `host_mem` - Memory type (FpgaMemoryType.HOST_MEM or FpgaMemoryType.DEVICE_MEM)
  

**Raises**:

- `FINNUserError` - If platform is not "alveo"

<a id="finn.transformation.fpgadataflow.make_driver.MakeCPPDriver.format_kernel_name"></a>

#### format\_kernel\_name

```python
def format_kernel_name(kname: str) -> str
```

Format kernel name into Vitis-compatible format.

**Arguments**:

- `kname` - Kernel name string in "name:instance" format.
  

**Returns**:

  Formatted kernel name as "name:{instance}".

<a id="finn.transformation.fpgadataflow.make_driver.MakeCPPDriver.run_command"></a>

#### run\_command

```python
def run_command(command: str,
                cwd: str | Path | None = None,
                debug: bool = False) -> None
```

Execute a shell command with error handling.

**Arguments**:

- `command` - Shell command string to execute.
- `cwd` - Working directory for command execution. Defaults to None (current directory).
- `debug` - If True, print command output for debugging. Defaults to False.
  

**Raises**:

- `subprocess.CalledProcessError` - If the command returns a non-zero exit code.

<a id="finn.transformation.fpgadataflow.make_driver.MakeCPPDriver.configure_cmake"></a>

#### configure\_cmake

```python
def configure_cmake(
        source_dir: Path,
        build_dir: Path,
        cmake_args: str | None = None,
        cmake_executable: str = f"{sys.executable} -m cmake") -> None
```

Configure CMake build system for the C++ driver.

**Arguments**:

- `source_dir` - Directory containing the CMakeLists.txt file.
- `build_dir` - Directory where CMake build files will be generated.
- `cmake_args` - Additional CMake configuration arguments. Defaults to None.
- `cmake_executable` - Command to invoke CMake. Defaults to Python's cmake module.

<a id="finn.transformation.fpgadataflow.make_driver.MakeCPPDriver.build_cmake"></a>

#### build\_cmake

```python
def build_cmake(build_dir: Path,
                cmake_executable: str = "make",
                build_target: str | None = None,
                build_args: list[str] | None = None) -> None
```

Build the configured CMake project.

**Arguments**:

- `build_dir` - Directory containing the configured build files.
- `cmake_executable` - Build tool to use. Defaults to "make".
- `build_target` - Specific target to build. Defaults to None (builds all).
- `build_args` - Additional build arguments. Defaults to None.
  

**Raises**:

- `subprocess.CalledProcessError` - If the build fails.

<a id="finn.transformation.fpgadataflow.make_driver.MakeCPPDriver.check_finn_types"></a>

#### check\_finn\_types

```python
def check_finn_types(bin_dir: Path, expected_input_type: str,
                     expected_output_type: str) -> None
```

Verify that compiled driver's datatypes match expected types.

**Arguments**:

- `bin_dir` - Directory containing the finnhpc executable.
- `expected_input_type` - Expected input datatype string.
- `expected_output_type` - Expected output datatype string.
  

**Raises**:

- `subprocess.CalledProcessError` - If the datatype check command fails.
- `RuntimeError` - If the actual datatypes don't match expected types.

<a id="finn.transformation.fpgadataflow.make_driver.MakeCPPDriver.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the MakeCPPDriver transformation to generate C++ driver code.

**Arguments**:

- `model` - ONNX model wrapper
  

**Returns**:

  Tuple of (modified model, transformation success flag)

<a id="finn.transformation.fpgadataflow.make_driver.FIFO_COST_TABLE_MAX_DEPTH"></a>

#### FIFO\_COST\_TABLE\_MAX\_DEPTH

Largest depth the FIFO cost tables exported for the live FIFO sizing driver cover (the
fitted range of the cost model ends at 262145). The driver extrapolates beyond it.

<a id="finn.transformation.fpgadataflow.make_driver.MakePYNQDriver"></a>

## MakePYNQDriver Objects

```python
class MakePYNQDriver(Transformation)
```

Create PYNQ Python code to correctly interface the generated
accelerator, including data packing/unpacking. Should be called
after conversion to HLS layers, folding and the creation of
dataflow partitions for correct operation.

platform: one of ["zynq-iodma", "alveo"]

Outcome if successful: sets the pynq_driver_dir attribute in the ONNX
ModelProto's metadata_props field, with the created driver dir as the
value. If any layers use runtime-writable parameters, those will be gathered
under the runtime_weights/ subfolder of the pynq_driver_dir.

<a id="finn.transformation.fpgadataflow.make_driver.MakePYNQDriver.__init__"></a>

#### \_\_init\_\_

```python
def __init__(platform: str,
             driver_type: str,
             clk_period_ns: float | None = None,
             validation_datset: str | None = None,
             experiment_info: str | None = None,
             board: str | None = None,
             multidnn_mode: str | None = None,
             fpgapart: str | None = None,
             fifo_cost_max_depth: int = FIFO_COST_TABLE_MAX_DEPTH) -> None
```

Initialize PYNQ driver generation.

**Arguments**:

- `platform` - Target platform, one of ["zynq-iodma", "alveo"].
- `driver_type` - Type/name of the driver to generate
  (e.g. "FINNDMAOverlay", "FINNDMAInstrumentationOverlay").
- `clk_period_ns` - Clock period in nanoseconds used for performance calculations.
- `validation_datset` - Validation dataset path or identifier.
- `experiment_info` - Path to a JSON file containing experiment metadata.
- `board` - Board name recorded in the experiment metadata, if not already present;
  together with ``fpgapart`` it selects the FIFO cost tables of the live FIFO
  sizing driver.
- `multidnn_mode` - Multi-DNN generation mode recorded in the driver settings.
- `fpgapart` - FPGA part the design is built for; selects the Versal variant of the
  FIFO cost model. Looked up from ``board`` when omitted.
- `fifo_cost_max_depth` - Largest depth the exported FIFO cost tables cover.

<a id="finn.transformation.fpgadataflow.make_driver.MakePYNQDriver.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the MakePYNQDriver transformation.

Creates a PYNQ Python driver package for interfacing with the generated
accelerator, including data packing/unpacking and runtime weight handling.

**Arguments**:

- `model` - The ONNX model to generate a driver for.
  

**Returns**:

  Tuple of (modified model, False) indicating transformation applied.

<a id="finn.transformation.fpgadataflow.cleanup"></a>

---

## finn.transformation.fpgadataflow.make\_zynq\_proj

Transformation to create Zynq Vivado projects for FINN dataflow designs.

<a id="finn.transformation.fpgadataflow.make_zynq_proj.collect_ip_dirs"></a>

#### collect\_ip\_dirs

```python
def collect_ip_dirs(model: ModelWrapper,
                    ipstitch_path: str | None) -> list[str]
```

Collect list of all IP directories required by the design.

<a id="finn.transformation.fpgadataflow.make_zynq_proj.MakeZYNQProject"></a>

## MakeZYNQProject Objects

```python
class MakeZYNQProject(Transformation)
```

Create a Vivado overlay project (including the shell infrastructure)
from the already-stitched IP block for this graph.
All nodes in the graph must have the fpgadataflow backend attribute,
and the CreateStitchedIP transformation must have been previously run on
the graph. This is functionally equivalent with MakePYNQProject but does
not use Pynq infrastructure and instead creates a fully custom block design.
However, this transform requires DMAs in the accelerator design.

Outcome if successful: sets the vivado_pynq_proj attribute in the ONNX
ModelProto's metadata_props field, with the created project dir as the
value.

<a id="finn.transformation.fpgadataflow.make_zynq_proj.MakeZYNQProject.__init__"></a>

#### \_\_init\_\_

```python
def __init__(platform: str,
             period_ns: float,
             enable_debug: bool = False,
             enable_finn_switch: bool = False,
             live_fifo_sizing: bool = False,
             reset_pipeline_stages: int = 0) -> None
```

Initialize MakeZYNQProject with the target platform and clock period.

**Arguments**:

- `platform` - Target board name.
- `period_ns` - Target clock period.
- `enable_debug` - Whether to insert debug cores.
- `enable_finn_switch` - Whether to insert the FINN switch.
- `live_fifo_sizing` - Whether this is a live FIFO-sizing build.
- `reset_pipeline_stages` - Reset stages the kernels were stitched with (see
  `CreateStitchedIP`); the DFX wrappers wait for this pipelined reset
  after every partial reconfiguration.

<a id="finn.transformation.fpgadataflow.make_zynq_proj.MakeZYNQProject.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the transformation to create a Zynq project.

<a id="finn.transformation.fpgadataflow.make_zynq_proj.ZynqBuild"></a>

## ZynqBuild Objects

```python
class ZynqBuild(Transformation)
```

Best-effort attempt at building the accelerator for Zynq.
It assumes the model has only fpgadataflow nodes.

<a id="finn.transformation.fpgadataflow.make_zynq_proj.ZynqBuild.__init__"></a>

#### \_\_init\_\_

```python
def __init__(platform: str,
             period_ns: float,
             enable_debug: bool = False,
             enable_instrumentation: bool = False,
             instrumentation_no_dma: bool = False,
             instrumentation_avg_n: int = 64,
             live_fifo_sizing: bool = False,
             partition_model_dir: Path | str | None = None,
             instrumentation_steady_state: bool = False,
             reset_pipeline_stages: int = 0,
             stream_register_slices: bool = False) -> None
```

Initialize ZynqBuild with platform and build settings.

**Arguments**:

- `platform` - Target board name.
- `period_ns` - Target clock period.
- `enable_debug` - Whether to insert debug cores.
- `enable_instrumentation` - Whether to add the instrumentation wrapper.
- `instrumentation_no_dma` - Whether instrumentation runs without DMA.
- `instrumentation_avg_n` - Instrumentation averaging window.
- `live_fifo_sizing` - Whether this is a live FIFO-sizing build.
- `partition_model_dir` - Where to write SDP child models.
- `instrumentation_steady_state` - Generate the steady-state registers of the
  instrumentation wrapper (always on for live FIFO-sizing builds).
- `reset_pipeline_stages` - Reset stages in front of every node, passed on to the
  kernels (see `CreateStitchedIP`).
- `stream_register_slices` - Register slice in front of every node input another
  node drives (`DataflowBuildConfig.stream_register_slices`).

<a id="finn.transformation.fpgadataflow.make_zynq_proj.ZynqBuild.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, Literal[False]]
```

Apply the ZynqBuild transformation to create a complete Zynq accelerator.

<a id="finn.transformation.fpgadataflow.simulation"></a>

---

## finn.transformation.fpgadataflow.minimize\_accumulator\_width

Module for minimize accumulator width.

<a id="finn.transformation.fpgadataflow.minimize_accumulator_width.MinimizeAccumulatorWidth"></a>

## MinimizeAccumulatorWidth Objects

```python
class MinimizeAccumulatorWidth(Transformation)
```

For relevant nodes, call the accumulator width minimization
functions to save on resources. May alter tensor DataType for
certain nodes if they produce an accumulator as result.

Parameters
----------
datatype_only : bool
    If True, force datatype-based minimization (worst-case bounds from
    datatypes) instead of value-based minimization (using actual weight values).

<a id="finn.transformation.fpgadataflow.minimize_accumulator_width.MinimizeAccumulatorWidth.__init__"></a>

#### \_\_init\_\_

```python
def __init__(datatype_only: bool = False) -> None
```

Initialize instance.

<a id="finn.transformation.fpgadataflow.minimize_accumulator_width.MinimizeAccumulatorWidth.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, Literal[False]]
```

Apply transformation.

<a id="finn.transformation.fpgadataflow.multifpga"></a>

---

## finn.transformation.fpgadataflow.minimize\_weight\_bit\_width

Module for minimize weight bit width.

<a id="finn.transformation.fpgadataflow.minimize_weight_bit_width.MinimizeWeightBitWidth"></a>

## MinimizeWeightBitWidth Objects

```python
class MinimizeWeightBitWidth(Transformation)
```

For relevant nodes, call the weight bit width minimization
functions to save on resources. May alter tensor weightDataType
if the node does not have runtime writeable weights.

Parameters
----------
datatype_only : bool
    If True, skip value-based minimization and only use datatype bounds.

<a id="finn.transformation.fpgadataflow.minimize_weight_bit_width.MinimizeWeightBitWidth.__init__"></a>

#### \_\_init\_\_

```python
def __init__(datatype_only: bool = False) -> None
```

Initialize instance.

<a id="finn.transformation.fpgadataflow.minimize_weight_bit_width.MinimizeWeightBitWidth.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, Literal[False]]
```

Apply transformation.

<a id="finn.transformation.fpgadataflow.floorplan"></a>

---

## finn.transformation.fpgadataflow.multifpga

Transformations for partitioning and connecting a model across multiple FPGAs.

<a id="finn.transformation.fpgadataflow.multifpga.communication_kernels"></a>

---

## finn.transformation.fpgadataflow.multifpga.aurora

Aurora-based multi-FPGA link configuration, partitioning and metadata.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.link_config_transform"></a>

---

## finn.transformation.fpgadataflow.multifpga.aurora.link\_config\_transform

Transformation to modify an existing link config to use AuroraFlow cores.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.link_config_transform.AddAuroraToLinkConfig"></a>

## AddAuroraToLinkConfig Objects

```python
class AddAuroraToLinkConfig(Transformation)
```

Iterate over an existing prepared linking configuration, adding AuroraFlow kernels and
connecting them to the existing SDP kernels.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.link_config_transform.AddAuroraToLinkConfig.__init__"></a>

#### \_\_init\_\_

```python
def __init__(board: str, fpga_part: str) -> None
```

Iterate over an existing prepared linking configuration, adding AuroraFlow kernels and
connecting them to the existing SDP kernels.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.link_config_transform.AddAuroraToLinkConfig.package_dummy_kernels"></a>

#### package\_dummy\_kernels

```python
def package_dummy_kernels() -> tuple[Path, Path]
```

Prepare dummy kernels that might be needed when a kernel is in duplex mode
but only needs one connected port. Returns a tuple containing the path to
the RX kernel .xo and the TX kernel .xo.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.link_config_transform.AddAuroraToLinkConfig.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Modify the link config.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.metadata"></a>

---

## finn.transformation.fpgadataflow.multifpga.aurora.metadata

Manage metadata for connecting multiple FPGAs using different technologies and topologies.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.metadata.AuroraNetworkKernelMetadata"></a>

## AuroraNetworkKernelMetadata Objects

```python
@dataclass
class AuroraNetworkKernelMetadata()
```

Keeps track of a single kernel on a device. It stores the path to
the packaged kernel, with which device this kernel communicates, and which kernels on both
devices are responsible for communication in both directions.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.metadata.AuroraNetworkKernelMetadata.aurora_xo"></a>

#### aurora\_xo

Path to the kernel XO file. If it has not been set yet, this is left as None.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.metadata.AuroraNetworkKernelMetadata.partner_device"></a>

#### partner\_device

ID of the partner device.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.metadata.AuroraNetworkKernelMetadata.connecting_kernels"></a>

#### connecting\_kernels

Connections with other devices. One entry for RX, one for TX.
The value can be None, in which case no connection for this direction
was established yet, or it can contain a tuple of the names of the kernels
to which the Aurora kernels are connected.

TX: (SDP0, SDP1) would mean that SDP0 (this device) sends to SDP1 (other device)
RX: (SDP1, SDP0) would mean that SDP0 (other device) sends to SDP1 (this device)

The first element is always the kernel matching the communication direction: For TX it's
the sender, for RX it's the receiver.

A complete connection requires matching pairs of TX and RX data on the two devices.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.metadata.AuroraNetworkMetadata"></a>

## AuroraNetworkMetadata Objects

```python
@dataclass
class AuroraNetworkMetadata(NetworkMetadata, DataClassYAMLMixin)
```

Defines an AuroraFlow based network. On each device is a list of
AuroraNetworkKernelMetadata objects which describe the configuration of
a single AuroraFlow kernel.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.metadata.AuroraNetworkMetadata.from_model"></a>

#### from\_model

```python
@staticmethod
def from_model(model: ModelWrapper) -> AuroraNetworkMetadata
```

Load metadata from the model.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.metadata.AuroraNetworkMetadata.load"></a>

#### load

```python
@staticmethod
def load(p: Path) -> AuroraNetworkMetadata
```

Load from a YAML file.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.metadata.AuroraNetworkMetadata.save"></a>

#### save

```python
def save(p: Path | None = None) -> None
```

Store data at the given path. If none is given, store to the location
where the data was loaded from.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.metadata.AuroraNetworkMetadata.__getitem__"></a>

#### \_\_getitem\_\_

```python
def __getitem__(key: int) -> list[AuroraNetworkKernelMetadata]
```

Get kernels on the given device.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.metadata.AuroraNetworkMetadata.__setitem__"></a>

#### \_\_setitem\_\_

```python
def __setitem__(key: int, value: list[AuroraNetworkKernelMetadata]) -> None
```

Set the specified kernel data.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.metadata.AuroraNetworkMetadata.add_connection"></a>

#### add\_connection

```python
def add_connection(sender_device: int, sender_node: str, receiver_device: int,
                   receiver_node: str) -> None
```

Add a connection to the metadata. This modifies the internal
representation to add kernels on both devices
and store which nodes connect to which other nodes on which devices.
If a kernel has an unused channel, it is
utilized before creating a new kernel.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.metadata.AuroraNetworkMetadata.node_is_sender"></a>

#### node\_is\_sender

```python
def node_is_sender(node: str) -> bool
```

Return whether the given node acts as a sender (TX) on its device.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.metadata.AuroraNetworkMetadata.node_is_receiver"></a>

#### node\_is\_receiver

```python
def node_is_receiver(node: str) -> bool
```

Return whether the given node acts as a receiver (RX) on its device.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.metadata.AuroraNetworkMetadata.get_partner_node"></a>

#### get\_partner\_node

```python
def get_partner_node(node: str, direction: DataDirection) -> str | None
```

Search through all nodes and return the one that acts as a communication partner
in the given direction. If A <-> B, then get_partner_node(A, TX) returns B and
get_partner_node(B, RX) returns A. (get_partner_node(A, RX) would return None,
since A is not a receiving from any node.)

<a id="finn.transformation.fpgadataflow.multifpga.aurora.metadata.AuroraNetworkMetadata.get_unprepared_aurora_kernels"></a>

#### get\_unprepared\_aurora\_kernels

```python
def get_unprepared_aurora_kernels() -> list[tuple[int, int]]
```

Return a list of all device:kernel_index combinations which do not yet have
an associated AuroraFlow kernel XO file. This can be used for the packaging transformations.
This also lists paths pointing to nowhere.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.partitioner"></a>

---

## finn.transformation.fpgadataflow.multifpga.aurora.partitioner

AuroraFlow partitioner for MultiFPGA.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.partitioner.AuroraPartitioner"></a>

## AuroraPartitioner Objects

```python
class AuroraPartitioner(Partitioner)
```

Concrete partitioner implementation for usage with AuroraFlow cores.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.partitioner.AuroraPartitioner.get_successors"></a>

#### get\_successors

```python
def get_successors(node: NodeProto) -> list[NodeProto]
```

Return the list of direct successors.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.partitioner.AuroraPartitioner.run_checks"></a>

#### run\_checks

```python
def run_checks() -> None
```

Run some checks on the model and configuration. This will warn or error,
in case issues are detected.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.partitioner.AuroraPartitioner.__init__"></a>

#### \_\_init\_\_

```python
def __init__(cfg: DataflowBuildConfig, modelwrapper: ModelWrapper) -> None
```

Create the solver model and run some checks to ensure partitioning is possible.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.partitioner.AuroraPartitioner.create_result"></a>

#### create\_result

```python
def create_result() -> dict[str, int]
```

Create a uniform result mapping from the internal model. Refer to baseclass docstring
for more information.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.prepare_aurora"></a>

---

## finn.transformation.fpgadataflow.multifpga.aurora.prepare\_aurora

Prepare and package AuroraFlow kernels.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.prepare_aurora.PrepareAuroraFlow"></a>

## PrepareAuroraFlow Objects

```python
class PrepareAuroraFlow(Transformation)
```

Prepares all AuroraFlow kernel XO files and stores them in the network
metadata of the ModelWrapper.

If the Aurora Version is passed, the given one is used, otherwise we try to figure out
the version that best matches the used Vivado version automatically.

Requires: A metadata creation transformation needs to be run beforehand, so that this transform
knows, which kernels it needs to package.

Afterwards: The models metadata contains only valid paths to AuroraFlow kernel XOs.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.prepare_aurora.PrepareAuroraFlow.__init__"></a>

#### \_\_init\_\_

```python
def __init__(platform: str,
             part: str,
             partitioning_configuration: PartitioningConfiguration,
             aurora_version: str | None = None) -> None
```

Prepare AuroraFlow.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.prepare_aurora.PrepareAuroraFlow.package_single"></a>

#### package\_single

```python
def package_single(args: str, device: int, index: int) -> Path
```

Package a single AuroraFlow kernel. Stored in a subdirectory of the
aurora_storage directory,
which is saved in the metadata prop of the model.
The directory is named 'aurora_device_<device>_index_<index>'.
Inside are the packaged xo files.

>>> from finn.builder.build_dataflow_config import MFCommunicationKernel
>>> p = PartitioningConfiguration(
...     num_fpgas=2, ports_per_device=2, communication_kernel=MFCommunicationKernel.AURORA
... )
>>> t = PrepareAuroraFlow("xilinx_u55c_gen3x16_xdma_3_202210_1", "xcu55c-fsvh2892-2L-e", p)
>>> xo = t.package_single("", device=0, index=0)
>>> xo.exists()
True
>>> xo.name
'aurora_flow_hw_0.xo'
>>> xo.parent.parent.name
'auroraflow_build_dev0_ind0'

<a id="finn.transformation.fpgadataflow.multifpga.aurora.prepare_aurora.PrepareAuroraFlow.package_all_from_metadata"></a>

#### package\_all\_from\_metadata

```python
def package_all_from_metadata(metadata: AuroraNetworkMetadata) -> None
```

Package all AuroraFlow kernels required by the metadata. If a path is missing or
doesn't point to a valid object, it is generated and filled out.

<a id="finn.transformation.fpgadataflow.multifpga.aurora.prepare_aurora.PrepareAuroraFlow.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Package all aurora kernels required by the model in parallel.
Sets the "aurora_storage" metadata prop to the path where the xo files
are stored.

<a id="finn.transformation.fpgadataflow.multifpga.create_multi_sdp"></a>

---

## finn.transformation.fpgadataflow.multifpga.communication\_kernels

Prepare communication kernels for usage (e.g. packaging IP cores).

<a id="finn.transformation.fpgadataflow.multifpga.communication_kernels.PrepareCommunicationKernels"></a>

## PrepareCommunicationKernels Objects

```python
class PrepareCommunicationKernels(Transformation)
```

Prepare the communication kernels for the given type. Raises an error if the communication
kernel is unknown or not implemented. This functions as a router to the correct transform and
prevents the user from having to differentiate it by themselves.

<a id="finn.transformation.fpgadataflow.multifpga.communication_kernels.PrepareCommunicationKernels.__init__"></a>

#### \_\_init\_\_

```python
def __init__(platform: str, fpga_part: str,
             pcfg: PartitioningConfiguration) -> None
```

Prepare all communication kernels.

<a id="finn.transformation.fpgadataflow.multifpga.communication_kernels.PrepareCommunicationKernels.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Prepare all communication kernels.

<a id="finn.transformation.fpgadataflow.multifpga.create_network_metadata"></a>

---

## finn.transformation.fpgadataflow.multifpga.create\_multi\_sdp

Create SDPs for Multi-FPGA usage.

<a id="finn.transformation.fpgadataflow.multifpga.create_multi_sdp.ClusterByNodeattribute"></a>

## ClusterByNodeattribute Objects

```python
class ClusterByNodeattribute(Transformation)
```

Cluster nodes by a "comparing attribute". If two nodes are clustered together, they
have their "partition attribute" set to the same value. Can be run by `transform` until no more
merges happen, then the graph is fully partitioned by the given attribute.

Requirements:
    - An attribute that can be compared on equality (==)
    - A partition attribute of type `int`. Every node will receive a unique partition ID
        upon first call.

<a id="finn.transformation.fpgadataflow.multifpga.create_multi_sdp.ClusterByNodeattribute.__init__"></a>

#### \_\_init\_\_

```python
def __init__(resolve_circular_dependencies: bool,
             compare_attribute: str,
             partition_attribute: str = "partition_id") -> None
```

Cluster by comparison attribute, by setting partition_attribute.
If "`resolve_circular_dependencies` is given, this calls
`ResolveCircularPartitionIDs` implicitly. If you explicitly only want
clustered nodes, set this to False.

<a id="finn.transformation.fpgadataflow.multifpga.create_multi_sdp.ClusterByNodeattribute.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Merge nodes with their neighbors. If atleast one merge happens, return modified=True.

<a id="finn.transformation.fpgadataflow.multifpga.create_multi_sdp.ResolveCircularPartitionIDs"></a>

## ResolveCircularPartitionIDs Objects

```python
class ResolveCircularPartitionIDs(Transformation)
```

Traverse the graph. As soon as a node is seen twice, its partition_id is changed,
and all directly connected successor nodes with the same ID have theirs changed as well.
This might be necessary after ClusterByNodeattribute, since this might create a circular
dependency. For example when given this graph with partition IDs A and B:
-> A - B - A ->
   | --- /

<a id="finn.transformation.fpgadataflow.multifpga.create_multi_sdp.ResolveCircularPartitionIDs.__init__"></a>

#### \_\_init\_\_

```python
def __init__(partition_attribute: str = "partition_id") -> None
```

Resolve circular partition IDs (or another attribute with the given name).

<a id="finn.transformation.fpgadataflow.multifpga.create_multi_sdp.ResolveCircularPartitionIDs.get_id"></a>

#### get\_id

```python
def get_id(node: NodeProto) -> int
```

Return the partition id stored on the given node.

<a id="finn.transformation.fpgadataflow.multifpga.create_multi_sdp.ResolveCircularPartitionIDs.get_successors_with_id"></a>

#### get\_successors\_with\_id

```python
def get_successors_with_id(node: NodeProto, this_id: int,
                           model: ModelWrapper) -> list[NodeProto]
```

Get all direct successors of `node` which share the same partition ID.

<a id="finn.transformation.fpgadataflow.multifpga.create_multi_sdp.ResolveCircularPartitionIDs.traverse_downstream"></a>

#### traverse\_downstream

```python
def traverse_downstream(node: NodeProto,
                        model: ModelWrapper) -> list[NodeProto]
```

Traverse downstream and list all nodes.

<a id="finn.transformation.fpgadataflow.multifpga.create_multi_sdp.ResolveCircularPartitionIDs.get_circular_partition_from_node"></a>

#### get\_circular\_partition\_from\_node

```python
def get_circular_partition_from_node(node: NodeProto,
                                     model: ModelWrapper) -> NodeProto | None
```

From the given node traverse the graph until a node has the same partition ID
as the origin one (unconnected). We do so by iterating all downstream nodes. If:
    - a downstream node has the same ID as the origin node
    - this downstream node has any predecessor that has a different ID but is still
        part of the downstream nodes
then we have detected a loop.

<a id="finn.transformation.fpgadataflow.multifpga.create_multi_sdp.ResolveCircularPartitionIDs.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Remove a circular dependency.

<a id="finn.transformation.fpgadataflow.multifpga.create_multi_sdp.CreateMultiFPGAStreamingDataflowPartition"></a>

## CreateMultiFPGAStreamingDataflowPartition Objects

```python
class CreateMultiFPGAStreamingDataflowPartition(Transformation)
```

Create SDPs for Multi-FPGA models. This is done by clustering all nodes according to their
device ID. The nodes are then packed into SDPs which have the
same device ID as their submodel nodes.

For different, separated sections of the model with the same device ID,
the transformation creates separate partitions. Thus a model with
devices A -> A -> B -> A will have 3 SDPs: 0 (A) -> 1 (B) -> 2 (A).

<a id="finn.transformation.fpgadataflow.multifpga.create_multi_sdp.CreateMultiFPGAStreamingDataflowPartition.__init__"></a>

#### \_\_init\_\_

```python
def __init__(separate_iodmas: bool, dataflow_partition_directory: Path,
             verbosity: MFVerbosity) -> None
```

Create one SDP per all consecutive layers.

**Arguments**:

  ---------
- ``separate_iodmas`` - If true, IODMA nodes (if detected) receive their own partition
  ID / SDP. Their device ID stays unchanged.
  
- ``dataflow_partition_directory`` - Directory in which to store logs and kernel partitions.
  
- ``verbosity`` - How verbose the transform should be.

<a id="finn.transformation.fpgadataflow.multifpga.create_multi_sdp.CreateMultiFPGAStreamingDataflowPartition.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Create a MultiFPGA SDP.

<a id="finn.transformation.fpgadataflow.multifpga.partitioner"></a>

---

## finn.transformation.fpgadataflow.multifpga.create\_network\_metadata

Creation of network metadata from the model. Implementation details are
managed by the NetworkMetadata objects.

<a id="finn.transformation.fpgadataflow.multifpga.create_network_metadata.CreateNetworkMetadata"></a>

## CreateNetworkMetadata Objects

```python
class CreateNetworkMetadata(Transformation)
```

Create the necessary Multi-FPGA metadata from the given graph.

Requirements: All nodes must be StreamingDataflowPartitions with the node attribute `device_id`
    already set.

Result: The metadata property `network_metadata` points to a file containing information
    needed by the communication kernel (which nodes are connected, on which devices, where the
    necessary IP cores per device lie, etc. The exact details differ by the type of
    communication kernel used. The metadata can be loaded automatically and inspected by
    using `NetworkMetadata.from_model(...)`.

<a id="finn.transformation.fpgadataflow.multifpga.create_network_metadata.CreateNetworkMetadata.__init__"></a>

#### \_\_init\_\_

```python
def __init__(communication_kernel: MFCommunicationKernel,
             verbosity: MFVerbosity) -> None
```

Create a metadata object for the given communication kernel.

<a id="finn.transformation.fpgadataflow.multifpga.create_network_metadata.CreateNetworkMetadata.save_metadata"></a>

#### save\_metadata

```python
def save_metadata(model: ModelWrapper, suffix: str = "yaml") -> Path
```

Save the metadata and store the path as a metadata prop (`network_metadata`)
in the modelwrapper instance.

<a id="finn.transformation.fpgadataflow.multifpga.create_network_metadata.CreateNetworkMetadata.create_metadata"></a>

#### create\_metadata

```python
def create_metadata(model: ModelWrapper) -> None
```

Walk the graph. Any time a change in devices between SDP nodes is recognized,
this connection is added to the metadata object.

<a id="finn.transformation.fpgadataflow.multifpga.create_network_metadata.CreateNetworkMetadata.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Create and save the metadata from the given modelwrapper.

<a id="finn.transformation.fpgadataflow.multifpga.partition_model"></a>

---

## finn.transformation.fpgadataflow.multifpga.graph

Graoh utils (mostly networkx based) for Multi-FPGA purposes.

<a id="finn.transformation.fpgadataflow.multifpga.graph.onnx_to_networkx"></a>

#### onnx\_to\_networkx

```python
def onnx_to_networkx(model: ModelWrapper) -> nx.DiGraph
```

Naively build a directed networkx graph from an ONNX graph.

This differs from onnx-passes.utils.networkx.onnx_to_nx in that this function does _not_
consider graph inputs and outputs as nodes, since in this context we only care about
HW-synthesizable nodes which can have a designated device ID.

<a id="finn.transformation.fpgadataflow.multifpga.graph.is_single_in_out_model"></a>

#### is\_single\_in\_out\_model

```python
def is_single_in_out_model(model: ModelWrapper) -> bool
```

Return whether the given model has only one input and one output.

<a id="finn.transformation.fpgadataflow.multifpga.graph.get_inseparable_nodes"></a>

#### get\_inseparable\_nodes

```python
def get_inseparable_nodes(model: ModelWrapper) -> list[list[int]]
```

Return a list of all nodes (indices) that need to stay together during
partitioning.

IMPORTANT:
---------
    This function will currently, when getting nested branches, use the smallest branches possible
    as groups, as can be seen in the doctest (_get_inseparable_nodes_nx). Since however, one side of the nested branch _must_
    belong to the other side of the main branch, both groups share nodes. Because the partitioner ILP
    requires then (e.g.) A and B to be on the same device, and B and C, it effectively groups together A,
    B and C.

<a id="finn.transformation.fpgadataflow.specialize_layers"></a>

---

## finn.transformation.fpgadataflow.multifpga.metadata

Contains the base NetworkMetadata class, as well as creators
for metadatas for various kinds of topologies.

<a id="finn.transformation.fpgadataflow.multifpga.metadata.DataDirection"></a>

## DataDirection Objects

```python
class DataDirection(str, Enum)
```

Data movement direction.

<a id="finn.transformation.fpgadataflow.multifpga.metadata.NetworkMetadata"></a>

## NetworkMetadata Objects

```python
@dataclass
class NetworkMetadata(ABC)
```

Metadata baseclass for storage of Multi-FPGA connections. Defines connections between
devices, as well as which nodes on the devices are responsible for communication.

<a id="finn.transformation.fpgadataflow.multifpga.metadata.NetworkMetadata.from_model"></a>

#### from\_model

```python
@staticmethod
@abstractmethod
def from_model(model: ModelWrapper) -> NetworkMetadata
```

Load the metadata from a modelwrapper.

<a id="finn.transformation.fpgadataflow.multifpga.metadata.NetworkMetadata.__getitem__"></a>

#### \_\_getitem\_\_

```python
@abstractmethod
def __getitem__(key: Any) -> Any
```

Getter base method for internal data.

<a id="finn.transformation.fpgadataflow.multifpga.metadata.NetworkMetadata.__setitem__"></a>

#### \_\_setitem\_\_

```python
@abstractmethod
def __setitem__(key: Any, value: Any) -> Any
```

Setter base method for internal data.

<a id="finn.transformation.fpgadataflow.multifpga.metadata.NetworkMetadata.add_connection"></a>

#### add\_connection

```python
@abstractmethod
def add_connection(sender_device: int, sender_node: str, receiver_device: int,
                   receiver_node: str) -> None
```

Add a connection to the metadata.

<a id="finn.transformation.fpgadataflow.multifpga.metadata.NetworkMetadata.save"></a>

#### save

```python
@abstractmethod
def save(p: Path | None) -> None
```

Save the internal data to the given path. If no path is given,
the metadata is stored at the location it was loaded from before.

<a id="finn.transformation.fpgadataflow.multifpga.metadata.NetworkMetadata.load"></a>

#### load

```python
@staticmethod
@abstractmethod
def load(p: Path) -> NetworkMetadata
```

Load the metadata from the given path.

<a id="finn.transformation.fpgadataflow.multifpga.metadata.NetworkMetadata.node_is_sender"></a>

#### node\_is\_sender

```python
@abstractmethod
def node_is_sender(node: str) -> bool
```

Return whether the given node acts as a sender (TX) on its device.

<a id="finn.transformation.fpgadataflow.multifpga.metadata.NetworkMetadata.node_is_receiver"></a>

#### node\_is\_receiver

```python
@abstractmethod
def node_is_receiver(node: str) -> bool
```

Return whether the given node acts as a receiver (RX) on its device.

<a id="finn.transformation.fpgadataflow.multifpga.metadata.NetworkMetadata.get_partner_node"></a>

#### get\_partner\_node

```python
@abstractmethod
def get_partner_node(node: str, direction: DataDirection) -> str | None
```

Search through all nodes and return the one that acts as a communication partner
in the given direction. If A <-> B, then get_partner_node(A, TX) returns B and
get_partner_node(B, RX) returns A. (get_partner_node(A, RX) would return None,
since A is not a receiving from any node.)

<a id="finn.transformation.fpgadataflow.multifpga.aurora"></a>

---

## finn.transformation.fpgadataflow.multifpga.partition\_model

MultiFPGA partitioning related functionality.

<a id="finn.transformation.fpgadataflow.multifpga.partition_model.ApplyPartitioning"></a>

## ApplyPartitioning Objects

```python
class ApplyPartitioning(Transformation)
```

Apply partitioning from a YAML file to the graph. Can be used to load an existing
configuration. Afterwards every node has their device_id node attribute set.

This expects a YAML file:
```
MVAU_hls_0: 1
FMPadding_rtl_2: 19
...
```

<a id="finn.transformation.fpgadataflow.multifpga.partition_model.ApplyPartitioning.__init__"></a>

#### \_\_init\_\_

```python
def __init__(mapping: dict[str, int] | Path) -> None
```

Load the mapping either directly or from the specified path.

<a id="finn.transformation.fpgadataflow.multifpga.partition_model.ApplyPartitioning.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Assign the device ids to the nodes.

<a id="finn.transformation.fpgadataflow.multifpga.partition_model.PartitionForMultiFPGA"></a>

## PartitionForMultiFPGA Objects

```python
class PartitionForMultiFPGA(Transformation)
```

Receive a model with only FPGADataflow nodes and partition it by assigning it's
device node attribute. Partitioning is done with respect to the chosen strategy.

The resulting IDs are assigned to the nodes
and additionally stored in .../output_dir/partitioning.yaml.

<a id="finn.transformation.fpgadataflow.multifpga.partition_model.PartitionForMultiFPGA.__init__"></a>

#### \_\_init\_\_

```python
def __init__(cfg: DataflowBuildConfig,
             automatic_solution_attempts: int = 3) -> None
```

Partition the model. `automatic_solution_attempts` is ignored,
unless automatic partitioning is enabled.

<a id="finn.transformation.fpgadataflow.multifpga.partition_model.PartitionForMultiFPGA.show_mapping"></a>

#### show\_mapping

```python
def show_mapping(mapping: dict[str, int]) -> None
```

Display mapping either as table or prints, depending on console size.

<a id="finn.transformation.fpgadataflow.multifpga.partition_model.PartitionForMultiFPGA.generate_partitioning_report"></a>

#### generate\_partitioning\_report

```python
def generate_partitioning_report(model: ModelWrapper,
                                 mapping: dict[str, int] | None,
                                 elapsed_seconds: int) -> str
```

Generate a report in which the required resources, the resources available per device,
and much more are listed. Works even if no solution was found.

<a id="finn.transformation.fpgadataflow.multifpga.partition_model.PartitionForMultiFPGA.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Partition the model.

<a id="finn.transformation.fpgadataflow.multifpga.metadata"></a>

---

## finn.transformation.fpgadataflow.multifpga.partitioner

Partitioners for Multi-FPGA usage.

<a id="finn.transformation.fpgadataflow.multifpga.partitioner.MIP_SOLVER_MAX_ATTEMPTS_ENV"></a>

#### MIP\_SOLVER\_MAX\_ATTEMPTS\_ENV

overrides the default below

<a id="finn.transformation.fpgadataflow.multifpga.partitioner.MIP_SOLVER_RETRY_DELAY"></a>

#### MIP\_SOLVER\_RETRY\_DELAY

seconds before the 2nd attempt, doubled after each further one

<a id="finn.transformation.fpgadataflow.multifpga.partitioner.MIP_SOLVER_RETRY_DELAY_MAX"></a>

#### MIP\_SOLVER\_RETRY\_DELAY\_MAX

seconds

<a id="finn.transformation.fpgadataflow.multifpga.partitioner.Partitioner"></a>

## Partitioner Objects

```python
class Partitioner(ABC)
```

Models a linear problem that can be used to solve Multi-FPGA partitioning. The idea to solve
this in general using an LP was first devised by the AMD team for Elastic-DF and implemented as
a prototype in finn-experimental.
(https://github.com/Xilinx/finn-experimental/blob/main/src/finnexperimental/analysis/partitioning.py)

We use a slightly different approach to modelling the problem and the objective function,
however the partitioner from finn-experimental should be relativly easy to swap in
if needed.

<a id="finn.transformation.fpgadataflow.multifpga.partitioner.Partitioner.init_model"></a>

#### init\_model

```python
def init_model(solver: MIPSolver | None) -> mip.Model
```

Initialize the LP model, considering the partitioning configuration.

<a id="finn.transformation.fpgadataflow.multifpga.partitioner.Partitioner.create_model"></a>

#### create\_model

```python
@staticmethod
def create_model(solver_name: str, name: str = "finn_partition") -> mip.Model
```

Create the ``mip.Model`` for the given solver, retrying transient failures.

Creating the model fails transiently for Gurobi when its floating license token server
is out of tokens or unreachable (see the module comment). Such failures are retried with
an exponential backoff and a bit of jitter so that many parallel processes do not all hit
the server again at the same moment. Any other failure, and a transient failure that
persists for all attempts, raises a ``FINNMultiFPGAUserError`` that includes Gurobi's
own reason when it can be determined.

<a id="finn.transformation.fpgadataflow.multifpga.partitioner.Partitioner.__init__"></a>

#### \_\_init\_\_

```python
def __init__(cfg: DataflowBuildConfig) -> None
```

Initialize a new partitioner. This involves creating the mip model.

<a id="finn.transformation.fpgadataflow.multifpga.partitioner.Partitioner.close"></a>

#### close

```python
def close() -> None
```

Release the solver behind this partitioner right away, returning its license token.

python-mip frees the Gurobi model and environment in the solver's ``__del__``, but
``Model`` and its solver reference each other, so that only runs once the cyclic garbage
collector gets around to them. In a long-lived process with a large heap (a pytest worker
of the CI suite) this happens rarely, and every Gurobi environment that is still alive
keeps its floating license token: a running test suite was observed holding several
hundred tokens at once. Safe to call more than once; also happens when the partitioner is
used as a context manager or dropped. Afterwards the mip model must not be used any more,
only the values cached by ``solve()`` (status, objective value, resource use) remain.

<a id="finn.transformation.fpgadataflow.multifpga.partitioner.Partitioner.__enter__"></a>

#### \_\_enter\_\_

```python
def __enter__() -> Self
```

Enter a ``with`` block that releases the solver at its end.

<a id="finn.transformation.fpgadataflow.multifpga.partitioner.Partitioner.__exit__"></a>

#### \_\_exit\_\_

```python
def __exit__(*exc_info: object) -> None
```

Release the solver when the ``with`` block ends.

<a id="finn.transformation.fpgadataflow.multifpga.partitioner.Partitioner.__del__"></a>

#### \_\_del\_\_

```python
def __del__() -> None
```

Release the solver once the partitioner is dropped.

The partitioner is not part of a reference cycle, so this runs as soon as the last
reference is dropped and returns the Gurobi license token right away.

<a id="finn.transformation.fpgadataflow.multifpga.partitioner.Partitioner.create_result"></a>

#### create\_result

```python
@abstractmethod
def create_result() -> dict[str, int]
```

Method that is used to generate a uniform solution type from the internal model.
Any model / solver can implement its constraints and variables differently and overwrite
this method, so that any class inheriting from the base can have a uniform result type.
This type should map node-names to devices.
The method should also error, if it is called before a solution was found.

<a id="finn.transformation.fpgadataflow.multifpga.partitioner.Partitioner.dump_model_definition"></a>

#### dump\_model\_definition

```python
def dump_model_definition(dir_prefix: str = "model_definition") -> Path
```

Write the model definition to a new temporary directory for debugging.

<a id="finn.transformation.fpgadataflow.multifpga.partitioner.Partitioner.solve"></a>

#### solve

```python
def solve(solver_timeout: int) -> dict[str, int] | None
```

Try to optimize the objective function. If no feasible solution is found
return None, otherwise return a mapping of nodes to their device. After trying
to solve, creates a snapshot description of the model in a temp build dir, as well
as a solution in the same dir, if one was found.

<a id="finn.transformation.fpgadataflow.multifpga.partitioner.Partitioner.write_results"></a>

#### write\_results

```python
def write_results(p: Path) -> None
```

Write the partition results as a YAML to the given directory.

<a id="finn.transformation.fpgadataflow.multifpga.partitioner.Partitioner.get_resource_use_relative"></a>

#### get\_resource\_use\_relative

```python
def get_resource_use_relative() -> dict[int, dict[str, Any]] | None
```

Return the resources used by a device. This only works if the optimization goal was
resource usage. If no optimization was done, the dict will contain None's
Actual implementation is left to the subclasses.

<a id="finn.transformation.fpgadataflow.multifpga.graph"></a>

---

## finn.transformation.fpgadataflow.prepare\_cppsim

Module for prepare cppsim.

<a id="finn.transformation.fpgadataflow.prepare_cppsim.PrepareCppSim"></a>

## PrepareCppSim Objects

```python
class PrepareCppSim(Transformation)
```

Call custom implementation to generate code for single custom node
and create folder that contains all the generated files.
All nodes in the graph must have the fpgadataflow backend attribute.

Outcome if succesful: Node attribute "code_gen_dir_cppsim" contains path to folder
that contains generated C++ code that can be used to simulate node using cppsim.
The subsequent transformation is CompileCppSim

<a id="finn.transformation.fpgadataflow.prepare_cppsim.PrepareCppSim.__init__"></a>

#### \_\_init\_\_

```python
def __init__(num_workers: int | None = None) -> None
```

Initialize instance.

<a id="finn.transformation.fpgadataflow.prepare_cppsim.PrepareCppSim.prepare_cpp_sim_node"></a>

#### prepare\_cpp\_sim\_node

```python
def prepare_cpp_sim_node(node: NodeProto) -> tuple[NodeProto, Literal[False]]
```

Prepare CppSim node.

<a id="finn.transformation.fpgadataflow.prepare_cppsim.PrepareCppSim.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation.

<a id="finn.transformation.fpgadataflow.instrumentation"></a>

---

## finn.transformation.fpgadataflow.prepare\_ip

Module which implements the PrepareIP transformation, which generates the code for each node.

<a id="finn.transformation.fpgadataflow.prepare_ip.PrepareIP"></a>

## PrepareIP Objects

```python
class PrepareIP(Transformation)
```

Call custom implementation to generate code for single custom node
and create folder that contains all the generated files.
All nodes in the graph must have the fpgadataflow backend attribute and
transformation gets additional arguments:

* fpgapart (string)

* clk in ns (float)

Any nodes that already have a code_gen_dir_ipgen attribute pointing to a valid path
will be skipped.

Outcome if succesful: Node attribute "code_gen_dir_ipgen" contains path to folder
that contains:

* For HLS layers: generated C++ code that can be used to generate a Vivado IP block.
  The necessary subsequent transformation is HLSSynthIP.

* For RTL layers: filled template verilog files that can be used to instantiate as
  module during IP stitching.

<a id="finn.transformation.fpgadataflow.prepare_ip.PrepareIP.__init__"></a>

#### \_\_init\_\_

```python
def __init__(fpgapart: str, clk: float) -> None
```

Initialize the transformation with the given FPGA part and clock period.

<a id="finn.transformation.fpgadataflow.prepare_ip.PrepareIP.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, Literal[False]]
```

Apply the transformation to the model.

<a id="finn.transformation.fpgadataflow.insert_hook"></a>

---

## finn.transformation.fpgadataflow.prepare\_rtlsim

For a graph with generated RTL sources (after HLSSynthIP), create an
emulation library for each node to prepare for rtlsim
execution and set the rtlsim_so property to the path to the generated
emulation library.

<a id="finn.transformation.fpgadataflow.prepare_rtlsim.PrepareRTLSim"></a>

## PrepareRTLSim Objects

```python
class PrepareRTLSim(NodeLocalTransformation)
```

For a graph with generated RTL sources (after HLSSynthIP), create an
emulation library for each node to prepare for rtlsim
execution and set the rtlsim_so property to the path to the generated
emulation library.

To use these libraries, exec_mode must be set to "rtlsim" (using
SetExecMode) and the model has to be executed using execute_onnx() from
finn.core.onnx_exec

* num_workers (int or None) number of parallel workers, see documentation in
  NodeLocalTransformation for more details.

<a id="finn.transformation.fpgadataflow.prepare_rtlsim.PrepareRTLSim.__init__"></a>

#### \_\_init\_\_

```python
def __init__(behav: bool = False, num_workers: int | None = None) -> None
```

Construct the transformation.

<a id="finn.transformation.fpgadataflow.prepare_rtlsim.PrepareRTLSim.apply"></a>

#### apply

```python
def apply(model: "ModelWrapper") -> tuple[ModelWrapper, bool]
```

Apply the transformation to the model.

<a id="finn.transformation.fpgadataflow.prepare_rtlsim.PrepareRTLSim.applyNodeLocal"></a>

#### applyNodeLocal

```python
def applyNodeLocal(node: NodeProto) -> tuple[NodeProto, Literal[False]]
```

Apply the transformation to a single node.

<a id="finn.transformation.fpgadataflow.vitis_build"></a>

---

## finn.transformation.fpgadataflow.raise\_scalar\_to\_rank1

Module for raise scalar to rank1.

<a id="finn.transformation.fpgadataflow.raise_scalar_to_rank1.RaiseScalarToRank1"></a>

## RaiseScalarToRank1 Objects

```python
class RaiseScalarToRank1(Transformation)
```

Lift all scalar tensors in the model to rank-1 tensors.

Scalars in ONNX are represented with an empty shape. Downstream FINN
transformations often expect tensors to have at least rank 1. This
transformation scans all tensors that have shape information attached and
ensures scalars are reshaped to have shape ``[1]`` while keeping any
initializer data consistent.

<a id="finn.transformation.fpgadataflow.raise_scalar_to_rank1.RaiseScalarToRank1.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Initialize instance.

<a id="finn.transformation.fpgadataflow.raise_scalar_to_rank1.RaiseScalarToRank1.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation.

<a id="finn.transformation.fpgadataflow.minimize_weight_bit_width"></a>

---

## finn.transformation.fpgadataflow.replace\_verilog\_relpaths

Replace relative paths inside generated Verilog with absolute paths.

<a id="finn.transformation.fpgadataflow.replace_verilog_relpaths.ReplaceVerilogRelPaths"></a>

## ReplaceVerilogRelPaths Objects

```python
class ReplaceVerilogRelPaths(Transformation)
```

Convert ./ relative file paths to absolute ones for generated Verilog.

<a id="finn.transformation.fpgadataflow.replace_verilog_relpaths.ReplaceVerilogRelPaths.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Initialize the transformation.

<a id="finn.transformation.fpgadataflow.replace_verilog_relpaths.ReplaceVerilogRelPaths.apply"></a>

#### apply

```python
def apply(model: "ModelWrapper") -> tuple[ModelWrapper, Literal[False]]
```

Replace relative $readmemh paths in Verilog files under IP gen dirs.

<a id="finn.transformation.fpgadataflow.make_driver"></a>

---

## finn.transformation.fpgadataflow.set\_exec\_mode

Set attribute exec_mode in all fpgadataflow nodes to specify which
kind of execution should be used ("cppsim" or "rtlsim").
Note that RTL components do not support cppsim. When cppsim is selected
for RTL components, by default the execution of the HW op parent is
executed.

<a id="finn.transformation.fpgadataflow.set_exec_mode.SetExecMode"></a>

## SetExecMode Objects

```python
class SetExecMode(Transformation)
```

Set attribute exec_mode in all fpgadataflow nodes to specify which
kind of execution should be used ("cppsim" or "rtlsim").
Note that RTL components do not support cppsim. When cppsim is selected
for RTL components, by default the execution of the HW op parent is
executed.

<a id="finn.transformation.fpgadataflow.set_exec_mode.SetExecMode.__init__"></a>

#### \_\_init\_\_

```python
def __init__(mode: str) -> None
```

Construct the transformation.

<a id="finn.transformation.fpgadataflow.set_exec_mode.SetExecMode.apply"></a>

#### apply

```python
def apply(model: "ModelWrapper") -> tuple[ModelWrapper, Literal[False]]
```

Apply the transformation to the model.

<a id="finn.transformation.fpgadataflow.set_folding"></a>

---

## finn.transformation.fpgadataflow.set\_fifo\_depths

Transformations for inserting and setting the size of FIFOs in FINN dataflow graphs.

<a id="finn.transformation.fpgadataflow.set_fifo_depths.ApplyFIFODepthsFromFile"></a>

## ApplyFIFODepthsFromFile Objects

```python
class ApplyFIFODepthsFromFile(Transformation)
```

Apply FIFO depths from a JSON file generated by a previous run of build_dataflow
with auto_fifo_depths enabled.

<a id="finn.transformation.fpgadataflow.set_fifo_depths.ApplyFIFODepthsFromFile.__init__"></a>

#### \_\_init\_\_

```python
def __init__(fifo_config_file: Path) -> None
```

Initialize ApplyFIFODepthsFromFile with the path to the FIFO configuration file.

<a id="finn.transformation.fpgadataflow.set_fifo_depths.ApplyFIFODepthsFromFile.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply FIFO depths from the configuration file to the model.

<a id="finn.transformation.fpgadataflow.set_fifo_depths.ApplySimulatedFIFOSizes"></a>

## ApplySimulatedFIFOSizes Objects

```python
class ApplySimulatedFIFOSizes(Transformation)
```

Apply a FIFO sizing configuration to the model.
If FIFOs already exist the step is skipped.

<a id="finn.transformation.fpgadataflow.set_fifo_depths.ApplySimulatedFIFOSizes.__init__"></a>

#### \_\_init\_\_

```python
def __init__(cfg: DataflowBuildConfig,
             fifo_config: Path | None = None) -> None
```

If given read the config json from the given path.
Otherwise check in the output directory.

<a id="finn.transformation.fpgadataflow.set_fifo_depths.ApplySimulatedFIFOSizes.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply FIFO Simulation Depths to the model.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration"></a>

---

## finn.transformation.fpgadataflow.set\_folding

Automatically sets folding, i.e., parallelism attributes for all FINN operators.

<a id="finn.transformation.fpgadataflow.set_folding.divisors"></a>

#### divisors

```python
def divisors(num: int) -> Generator[int, Any, None]
```

Yield divisors of num.

<a id="finn.transformation.fpgadataflow.set_folding.common_divisors"></a>

#### common\_divisors

```python
def common_divisors(numbers: list[int]) -> np.ndarray
```

Return common divisors of the list of numbers.

<a id="finn.transformation.fpgadataflow.set_folding.SetFolding"></a>

## SetFolding Objects

```python
class SetFolding(Transformation)
```

Attempt to set parallelism attributes in all nodes to meet a specific
target expressed as cycles per frame target_cycles_per_frame. For each
HLSCustomOp node type, the attribute may vary but is typically one of {PE, SIMD},
and has a certain allowed-maximum value and divisibility constraints,
which SetFolding will take into account. Note that the algorithm implemented
by SetFolding is very simple and it is often possible to hand-tune the returned
parallelism configuration for better results.

In the returned model, each node's
cycles_estimate attribute will be set to its estimated number of cycles.

If two_pass_relaxation is enabled,
SetFolding will internally run a second time if the target cycles from the
first pass could not be achieved, instead using the achievable target (which
may be constrained by a single node) to obtain a balanced pipeline.

Notable exceptions and special behavior:

When folding dense convolution/FC compute engines ("MVAU"/MatrixVectorActivation),
which have two attributes (PE and SIMD):

* first increases SIMD while weight stream width per PE is <= mvau_wwidth_max
  (configurable in the SetFolding initializer, defaults to 36)
* then increases PE until the target is met or max PE reached

When folding depthwise convolutions ("VVAU"/VectorVectorActivation)
or spatial reduction ops (Pool_Batch):

* the producer of the node is expected to be a ConvolutionInputGenerator
  with depthwise=1, whose SIMD value will be set equal to the PE value of
  its consumer node
* the VVAU also supports SIMD ("input window") parallelism next to
  PE ("channels"), but current ConvInpGen limitations require PE to be fully
  unfolded before SIMD is increased

Besides logging warnings, SetFolding records what it could not achieve in attributes of
the transformation instance. They describe the most recent call of apply() (so with
apply_to_subgraphs=True the graph that was visited last) and always refer to the requested
target_cycles_per_frame, also if the two-pass relaxation folded the model for a lower
throughput afterwards:

* unhandled_op_types: op types of the HLS/RTL nodes that SetFolding does not know how to
  fold. Their folding attributes, if they have any, are left untouched.
* achieved_cycles_per_frame: cycle estimate of the slowest HLS/RTL node after folding
  towards the requested target (None before the first call of apply()). The requested
  target was missed if and only if this is larger than target_cycles_per_frame.
* any_throughput_target_missed: True if the search for at least one folding attribute
  ended without reaching the target, which is what the "did not reach the target
  throughput" warning reports. This is only a hint: it is also set if another folding
  attribute of the same node (e.g. PE after SIMD of an MVAU, SIMD after PE of a VVAU or
  the parallel window mode of a sliding window generator) reached the target afterwards,
  and it is not set for every op type. Use achieved_cycles_per_frame to decide whether
  the target was met.

If strict is set, SetFolding raises a FINNFoldingError after folding towards the requested
target if unhandled_op_types is not empty or the requested target was missed. The
two-pass relaxation, which would only rebalance the model for the lower throughput that
was achieved, is not run in this case. Without strict (the default) this is only logged.

<a id="finn.transformation.fpgadataflow.set_folding.SetFolding.__init__"></a>

#### \_\_init\_\_

```python
def __init__(target_cycles_per_frame: int = 1000,
             mvau_wwidth_max: int = 36,
             two_pass_relaxation: bool = True,
             strict: bool = False) -> None
```

Initialize the folding target and constraints.

<a id="finn.transformation.fpgadataflow.set_folding.SetFolding.optimize_attribute_val"></a>

#### optimize\_attribute\_val

```python
def optimize_attribute_val(node_inst: HWCustomOp, max_val: int,
                           attr_name: str) -> None
```

Optimize the folding attribute until the target cycles are met.

<a id="finn.transformation.fpgadataflow.set_folding.SetFolding.apply"></a>

#### apply

```python
def apply(model: "ModelWrapper") -> tuple[ModelWrapper, Literal[False]]
```

Apply SetFolding to all supported nodes in the model.

<a id="finn.transformation.fpgadataflow.insert_fifo"></a>

---

## finn.transformation.fpgadataflow.set\_loop\_boundary

Module for set loop boundary.

<a id="finn.transformation.fpgadataflow.set_loop_boundary.SetLoopBoundary"></a>

## SetLoopBoundary Objects

```python
class SetLoopBoundary(Transformation)
```

Sets metadata attributes to nodes between defined node or tensor ranges in an ONNX model.

**Arguments**:

- `node_metadata`: Dictionary containing metadata attributes to set on the nodes.
- `node_range`: Tuple containing start and end node names (start_node, end_node).
- `tensor_range`: Tuple containing start and end tensor names (start_tensor, end_tensor).

<a id="finn.transformation.fpgadataflow.set_loop_boundary.SetLoopBoundary.__init__"></a>

#### \_\_init\_\_

```python
def __init__(node_metadata: dict[str, str],
             node_range: tuple[NodeProto, NodeProto] | None = None,
             tensor_range: tuple[str, str] | None = None) -> None
```

Initialize instance.

<a id="finn.transformation.fpgadataflow.set_loop_boundary.SetLoopBoundary.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, Literal[False]]
```

Apply transformation.

<a id="finn.transformation.fpgadataflow.prepare_cppsim"></a>

---

## finn.transformation.fpgadataflow.simulation

Manages the Simulation superclass as well as general simulation related transforms.

<a id="finn.transformation.fpgadataflow.simulation.store_fifo_data"></a>

#### store\_fifo\_data

```python
def store_fifo_data(model: ModelWrapper,
                    data: pd.DataFrame,
                    default_path: Path,
                    delete_existing: bool,
                    sort_on: str = "onnx_index",
                    merge_on: list[str] | None = None,
                    merge_how: str = "inner",
                    store_html: bool = True) -> ModelWrapper
```

Store the given dataframe in a CSV file.

If the model already points to data, merge with it and store at the
path used before (unless delete_existing=True, then simply overwrite at that same path).
If no data is stored beforehand, use the `default_path` and simply store
the data there. The path is then entered into the `"fifo_data_path"` metadata prop of the model.

The function can be used to aggregate benchmarking data across several flow steps.

**Arguments**:

- `model` - The model that we check for a path to existing FIFO data.
- `data` - The data to store.
- `default_path` - Path to use in case that the model doesn't reference a data file yet.
  Is then stored as a metadata prop in the model.
- `delete_existing` - If true, delete the table and start a new one.
- `sort_on` - The column to sort on after merging.
- `merge_on` - What columns to merge on. If "None", use `["onnx_index", "node", "stream"]`
- `merge_how` - How to merge. Forwarded to pd.merge().
- `store_html` - If True, also store the data as a HTML with the same name next to the CSV.
  

**Returns**:

- `model` - Return the model since we might have modified its metadata.

<a id="finn.transformation.fpgadataflow.simulation.Simulation"></a>

## Simulation Objects

```python
class Simulation()
```

Manage simulation (runs) in FINN. Upon instance creation, the simulation will be built.
Simulations should inherit from this class and expand for their specific needs.

IMPORTANT: If the modelwrapper was somehow changed, create a NEW simulation object!

<a id="finn.transformation.fpgadataflow.simulation.Simulation.__init__"></a>

#### \_\_init\_\_

```python
def __init__(model: ModelWrapper,
             simulation_type: SimulationType,
             fpgapart: str,
             clk_ns: float,
             functional_sim: bool,
             workers: int | None = None,
             performance_sim: bool = False) -> None
```

Create a new simulation instance. Read simulation binary paths
from the simulation_binaries metadata prop field.

<a id="finn.transformation.fpgadataflow.simulation.Simulation.simulate"></a>

#### simulate

```python
def simulate() -> Any
```

Run the simulation and return the results.
The type of the results may differ based on the simulation type.

<a id="finn.transformation.fpgadataflow.simulation.SimulationController"></a>

## SimulationController Objects

```python
class SimulationController()
```

Control a node-node IPC connected simulation in threads.

<a id="finn.transformation.fpgadataflow.simulation.SimulationController.__init__"></a>

#### \_\_init\_\_

```python
def __init__(parallel_simulations: int,
             names: list[str],
             binaries: list[Path],
             console: Console,
             poll_interval: float = 1.0,
             with_progressbar: bool = True,
             enable_core_pinning: bool = False) -> None
```

Create a new controller, without starting the simulation.

**Arguments**:

- `parallel_simulations` - Number of simulations to run in parallel.
- `names` - List of names for the simulations.
- `binaries` - List of paths to the simulation binaries.
- `console` - The rich.console.Console to print with.
- `poll_interval` - How long the wait between checks of the processes stdout/stdin is.
- `with_progressbar` - Whether or not to display a progressbar for the cycle count.
- `enable_core_pinning` - Whether to pin each simulation process to a CPU core.

<a id="finn.transformation.fpgadataflow.transpose_decomposition"></a>

---

## finn.transformation.fpgadataflow.simulation\_build

Build FINN Simulations.

<a id="finn.transformation.fpgadataflow.simulation_build.nlohmann_json_cmake_flag"></a>

#### nlohmann\_json\_cmake\_flag

```python
def nlohmann_json_cmake_flag() -> str
```

Return the CMake flag pointing the simulation backend build to the pre-fetched
nlohmann/json sources. Raise a FINNUserError if they are not installed.

<a id="finn.transformation.fpgadataflow.simulation_build.SimulationType"></a>

## SimulationType Objects

```python
class SimulationType(str, Enum)
```

Type of simulation.

<a id="finn.transformation.fpgadataflow.simulation_build.SimulationCommMode"></a>

## SimulationCommMode Objects

```python
class SimulationCommMode(str, Enum)
```

Communication backend mode for simulation interconnects.

<a id="finn.transformation.fpgadataflow.simulation_build.distribute_mpi_ranks"></a>

#### distribute\_mpi\_ranks

```python
def distribute_mpi_ranks(
    model: ModelWrapper
) -> tuple[dict[str, int], dict[str, int], dict[str, str]]
```

Return the hybrid-MPI rank/worker/host maps for the given model, computing and
storing them in the model's metadata if missing or stale.

Maps assign each non-FIFO node a global rank, a worker (host) index, and a host
name, filling each host to its slot capacity before moving to the next one.
Recomputed whenever the stored maps don't cover every non-FIFO node currently in the
graph, since graph mutations between the initial computation and later use (e.g.
BuildSimulation inserting DWCs) can leave a stale map misaligned with the current
node set.

For sim_comm_mode other than "hybrid_mpi", this only loads (never computes) whatever
maps happen to already be stored, returning empty dicts if none are set.

**Returns**:

  (rank_map, worker_map, host_map), each keyed by node name.

<a id="finn.transformation.fpgadataflow.simulation_build.SimulationBuilder"></a>

## SimulationBuilder Objects

```python
class SimulationBuilder()
```

Build simulations in FINN.

<a id="finn.transformation.fpgadataflow.simulation_build.SimulationBuilder.__init__"></a>

#### \_\_init\_\_

```python
def __init__(model: ModelWrapper,
             fpgapart: str,
             clk_ns: float,
             shm_prefix: str,
             performance_sim: bool = False) -> None
```

Create a new simulation instance.

<a id="finn.transformation.fpgadataflow.simulation_build.SimulationBuilder.build_single_node_simulation"></a>

#### build\_single\_node\_simulation

```python
def build_single_node_simulation(node_model: ModelWrapper,
                                 node_index: int,
                                 total_nodes: int,
                                 input_interface_names: list[str] | None,
                                 output_interface_names: list[str] | None,
                                 build_dir: Path | None,
                                 timeout_cycles: int = 0,
                                 silent: bool = False) -> Path
```

Build the simulation binary for a single node.

This can be used both by the connected node-by-node sim and the isolated node sim.

Much of this is from the rtlsim_exec.py in core/

**Arguments**:

- `node_model` - The single node ModelWrapper to build the simulation from.
- `node_index` - The index of the simulated node. Used to determine whether a node shares IO
  with successors or predecessors.
- `total_nodes` - The total number of nodes in the complete design.
- `input_interface_names` - Names of input interfaces for IPC communication. Required by the
  connected simulation to access the correct shared memory segment
  between this node and its predecessors.
- `output_interface_names` - Names of output interfaces for IPC communication. Required by
  the connected simulation to access the correct shared memory segment
  between this node and its successors.
- `build_dir` - If given, use this directory for building the simulation. Otherwise one is
  created from the nodes name.
- `timeout_cycles` - Number of cycles until simulation timeout. When set to 0 (default), no
  timeout is given.
- `silent` - If True, silences the Cmake and make output (including stderr)
  

**Returns**:

- `Path` - The path to the simulation binary (shell script).

<a id="finn.transformation.fpgadataflow.simulation_build.SimulationBuilder.build_simulation"></a>

#### build\_simulation

```python
def build_simulation(with_live_display: bool,
                     functional_sim: bool) -> dict[int, Path]
```

Build a simulation of the given type, return the path to the executable directory
(indexed by the corresponding node index in the graph).

**Arguments**:

- `simtype` - Simulation type to build.
- `workers` - Number of workers to use in parallel.
  Normally set by the Simulation() class automatically.
- `with_live_display` - If True, display a live progress-bar.
- `functional_sim` - If True, use functional simulation (faster but takes some time to build)

<a id="finn.transformation.fpgadataflow.simulation_build.isolated_mvau_mem_mode"></a>

#### isolated\_mvau\_mem\_mode

```python
def isolated_mvau_mem_mode(op_type: str, params: dict) -> str
```

Memory mode of an MVAU in its isolated simulation copy.

The weights are streamed (``internal_decoupled``) instead of embedded so that
the FIFO sizing does not pay for a constant-weight HLS synthesis, except when
that is impossible or pointless: the distributed-arithmetic RTL core only
exists with embedded weights and simulates exactly as in the full design, and
a fully unrolled HLS MVAU whose weight stream would exceed the ap_int width
limit can only be built with embedded weights.

<a id="finn.transformation.fpgadataflow.simulation_build.BuildSimulation"></a>

## BuildSimulation Objects

```python
class BuildSimulation(Transformation)
```

Build a simulation of the given type for the model.
Puts the model into a prepared state (changes the graph).
If simulation binaries already exist, enter their directory and only re-compile.

<a id="finn.transformation.fpgadataflow.simulation_build.BuildSimulation.__init__"></a>

#### \_\_init\_\_

```python
def __init__(fpgapart: str,
             clk_ns: float,
             functional_sim: bool,
             performance_sim: bool = False,
             node_name_prefix: str | None = None) -> None
```

Create a new BuildSimulation transform.

**Arguments**:

- `fpgapart` - FPGA part to build for.
- `clk_ns` - Clock period in ns.
- `functional_sim` - Whether to build a functional simulation.
- `performance_sim` - Whether to build a performance simulation.
- `node_name_prefix` - Prefix of the node names the model must keep (as given to
  GiveUniqueNodeNamesRecursive by the caller). The IPs generated here are
  reused by the final build, so they must be generated under the final node
- `names` - the bodies of a multi-DNN NodeContainer are named
  <container>_body_<i>_<op>, and without the prefix every body's IPs would be
  named alike and collide in the final Vivado project.

<a id="finn.transformation.fpgadataflow.simulation_build.BuildSimulation.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Build / compile the model. Modifies the model.

<a id="finn.transformation.fpgadataflow.convert_to_hw.vector_vector_activation"></a>

---

## finn.transformation.fpgadataflow.simulation\_connected

Node connected parallel simulations.

<a id="finn.transformation.fpgadataflow.simulation_connected.MpiSimConfig"></a>

## MpiSimConfig Objects

```python
@dataclass
class MpiSimConfig()
```

Hybrid-MPI simulation settings, bundled to avoid threading a growing list of
individual keyword arguments through NodeConnectedSimulation.

<a id="finn.transformation.fpgadataflow.simulation_connected.MpiSimConfig.from_build_config"></a>

#### from\_build\_config

```python
@classmethod
def from_build_config(cls, cfg: DataflowBuildConfig) -> "MpiSimConfig"
```

Build an MpiSimConfig from the relevant fields of a DataflowBuildConfig.

<a id="finn.transformation.fpgadataflow.simulation_connected.MinimizationOrder"></a>

## MinimizationOrder Objects

```python
class MinimizationOrder(Enum)
```

The order in which the search algorithm minimizes the FIFO depths.

<a id="finn.transformation.fpgadataflow.simulation_connected.MpiLaunchParams"></a>

## MpiLaunchParams Objects

```python
@dataclass
class MpiLaunchParams()
```

Resolved MPI launch parameters for NodeConnectedSimulationController.

Distinct from MpiSimConfig: this also carries state resolved at runtime (whether
MPI is actually needed, and the model's host/rank assignment), not just the
user-configured settings.

<a id="finn.transformation.fpgadataflow.simulation_connected.NodeConnectedSimulationController"></a>

## NodeConnectedSimulationController Objects

```python
class NodeConnectedSimulationController(SimulationController)
```

Run simulations for node connected cases.

<a id="finn.transformation.fpgadataflow.simulation_connected.NodeConnectedSimulationController.__init__"></a>

#### \_\_init\_\_

```python
def __init__(parallel_simulations: int,
             names: list[str],
             binaries: list[Path],
             console: Console,
             shm_prefix: str,
             mpi_params: MpiLaunchParams | None = None,
             poll_interval: float = 1.0,
             with_progressbar: bool = True) -> None
```

Set up node connected simulation.

<a id="finn.transformation.fpgadataflow.simulation_connected.NodeConnectedSimulationController.run"></a>

#### run

```python
def run(
    depth: list[list[int]] | None = None,
    output_json: Path | None = None,
    max_cycles: int | None = None,
    fifo_first_valid_cycles: list[list[int]] | None = None
) -> dict[str, list[int]]
```

Run the simulation entirely with the given depth and sample count.

**Arguments**:

- `depth` - FIFO depth to configure for simulations.
- `samples` - Number of samples to simulate.
- `output_json` - Optional path to write merged simulation data as JSON.
- `max_cycles` - Max cycles
- `fifo_first_valid_cycles` - First valid cycle for each FIFO (used for timeout detection)
  

**Returns**:

  Dictionary mapping simulation names to their FIFO utilization arrays.

<a id="finn.transformation.fpgadataflow.simulation_connected.NodeConnectedSimulation"></a>

## NodeConnectedSimulation Objects

```python
class NodeConnectedSimulation(Simulation)
```

Run node-connected simulations for all layers in parallel.

<a id="finn.transformation.fpgadataflow.simulation_connected.NodeConnectedSimulation.__init__"></a>

#### \_\_init\_\_

```python
def __init__(model: ModelWrapper,
             simulation_type: SimulationType,
             fpgapart: str,
             clk_ns: float,
             functional_sim: bool,
             shm_prefix: str | None,
             workers: int | None = None,
             max_qsrl_depth: int = 256,
             performance_sim: bool = False,
             mpi_config: MpiSimConfig | None = None) -> None
```

Initialize node-connected simulation.

mpi_config is only used to supply defaults: if the model already has
sim_comm_mode metadata set (e.g. by a prior BuildSimulation run), that value
wins over mpi_config.sim_comm_mode.

<a id="finn.transformation.fpgadataflow.simulation_connected.NodeConnectedSimulation.simulate"></a>

#### simulate

```python
def simulate(
    depth: int | list[list[int]] | None = None,
    max_cycles: int | None = None,
    fifo_first_valid_cycles: list[list[int]] | None = None
) -> tuple[list[dict[str, list[int]]], bool]
```

Simulate the given number of samples for every layer. Layers are completely isolated
and simulated in parallel.
Simulation data is returned as a list of dicts (by node name as index).

<a id="finn.transformation.fpgadataflow.simulation_connected.RunLayerParallelSimulation"></a>

## RunLayerParallelSimulation Objects

```python
class RunLayerParallelSimulation(Transformation)
```

Transformation for running Layer Parallel Simulation.

<a id="finn.transformation.fpgadataflow.simulation_connected.RunLayerParallelSimulation.__init__"></a>

#### \_\_init\_\_

```python
def __init__(fpgapart: str,
             clk_ns: float,
             cfg: DataflowBuildConfig,
             minimization_orders: list[MinimizationOrder] | None = None,
             max_qsrl_depth: int = 256,
             vivado_ram_style: str = "auto",
             quality_of_results: str = "default") -> None
```

Run layer parallel simulations.

<a id="finn.transformation.fpgadataflow.simulation_connected.RunLayerParallelSimulation.create_starting_fifo_depths"></a>

#### create\_starting\_fifo\_depths

```python
def create_starting_fifo_depths(
    initial_fifo_depths: list[dict[str, list[int]]]
) -> tuple[list[list[int]], list[list[int]]]
```

From the given initial_fifo_depths returned by the simulation, create a starting
FIFO depth configuration that can be modified sequentially by the minimization algorithm.
Also return the fifo_first_valid_cycles.

<a id="finn.transformation.fpgadataflow.simulation_connected.RunLayerParallelSimulation.get_minimization_order_indices"></a>

#### get\_minimization\_order\_indices

```python
def get_minimization_order_indices(min_order: MinimizationOrder,
                                   model: ModelWrapper,
                                   bitwidths: list[int]) -> list[int]
```

Given a MinimizationOrder, return the list of indices to
access/minimize `fifo_depths` for that order. For example, NODE_ORDER would return
[0,1,2,...] and NODE_ORDER_REVERSED [N, N-1, N-2, ..., 0].

<a id="finn.transformation.fpgadataflow.simulation_connected.RunLayerParallelSimulation.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Run layer parallel simulations.

<a id="finn.transformation.fpgadataflow.simulation_connected.calculate_bram_blocks"></a>

#### calculate\_bram\_blocks

```python
def calculate_bram_blocks(depth: int, bitwidth: int) -> int
```

Calculate the number of BRAM blocks required for a BRAM FIFO.

**Arguments**:

- `depth` - FIFO depth
- `bitwidth` - Data bitwidth

<a id="finn.transformation.fpgadataflow.simulation_connected.calculate_bram_depth_range"></a>

#### calculate\_bram\_depth\_range

```python
def calculate_bram_depth_range(blocks: int, bitwidth: int) -> tuple[int, int]
```

Calculate the range of FIFO depths that use exactly the given number of BRAM blocks.

**Arguments**:

- `blocks` - Number of BRAM blocks
- `bitwidth` - Data bitwidth
  

**Returns**:

  Tuple of (min_depth, max_depth) that uses exactly 'blocks' BRAM blocks.

<a id="finn.transformation.fpgadataflow.simulation_connected.calculate_uram_blocks"></a>

#### calculate\_uram\_blocks

```python
def calculate_uram_blocks(depth: int, bitwidth: int) -> int
```

Calculate the number of URAM blocks required for a URAM FIFO.

**Arguments**:

- `depth` - FIFO depth
- `bitwidth` - Data bitwidth

<a id="finn.transformation.fpgadataflow.simulation_connected.calculate_uram_depth_range"></a>

#### calculate\_uram\_depth\_range

```python
def calculate_uram_depth_range(blocks: int, bitwidth: int) -> tuple[int, int]
```

Calculate the range of FIFO depths that use exactly the given number of URAM blocks.

**Arguments**:

- `blocks` - Number of URAM blocks
- `bitwidth` - Data bitwidth
  

**Returns**:

  Tuple of (min_depth, max_depth) that uses exactly 'blocks' URAM blocks.
  Returns (0, 0) if no valid range exists.

<a id="finn.transformation.fpgadataflow.simulation_connected.calculate_srl16e_luts"></a>

#### calculate\_srl16e\_luts

```python
def calculate_srl16e_luts(depth: int, bitwidth: int) -> int
```

Calculate the number of SRL16E LUTs required for a FIFO.

**Arguments**:

- `depth` - FIFO depth (must be >= 2)
- `bitwidth` - Data bitwidth
  

**Returns**:

  Number of SRL16E LUTs required without adress LUTs.
  
- `Formula` - LUTs = ⌈depth/32⌉ x ⌈bitwidth/2⌉

<a id="finn.transformation.fpgadataflow.simulation_connected.calculate_srl16e_depth_range"></a>

#### calculate\_srl16e\_depth\_range

```python
def calculate_srl16e_depth_range(luts: int, bitwidth: int) -> tuple[int, int]
```

Calculate the range of FIFO depths that use exactly the given number of SRL16E LUTs.

**Arguments**:

- `luts` - Number of SRL16E LUTs
- `bitwidth` - Data bitwidth
  

**Returns**:

  Tuple of (min_depth, max_depth) that uses exactly 'luts' LUTs.
  Returns (0, 0) if no valid range exists.

<a id="finn.transformation.fpgadataflow.set_fifo_depths"></a>

---

## finn.transformation.fpgadataflow.simulation\_isolated

Simulating layers on their own to observe their behaviour.

<a id="finn.transformation.fpgadataflow.simulation_isolated.get_time"></a>

#### get\_time

```python
def get_time() -> str
```

Return the current time in a formatted hour:minutes:second string.

<a id="finn.transformation.fpgadataflow.simulation_isolated.NodeIsolatedSimulationController"></a>

## NodeIsolatedSimulationController Objects

```python
class NodeIsolatedSimulationController(SimulationController)
```

Run simulations for node isolated cases.

<a id="finn.transformation.fpgadataflow.simulation_isolated.NodeIsolatedSimulationController.__init__"></a>

#### \_\_init\_\_

```python
def __init__(parallel_simulations: int,
             names: list[str],
             binaries: list[Path],
             console: Console,
             poll_interval: float = 1.0,
             with_progressbar: bool = False) -> None
```

Set up node isolated simulation.

<a id="finn.transformation.fpgadataflow.simulation_isolated.NodeIsolatedSimulationController.get_logfile_path"></a>

#### get\_logfile\_path

```python
def get_logfile_path(binary_or_idx: Path | int) -> Path
```

Get the logfile for the given binary or process index.

<a id="finn.transformation.fpgadataflow.simulation_isolated.NodeIsolatedSimulationController.write_log"></a>

#### write\_log

```python
def write_log(logfile: io.TextIOWrapper, msg: str, flush: bool = True) -> None
```

Write a timestamped message to log.

<a id="finn.transformation.fpgadataflow.simulation_isolated.NodeIsolatedSimulationController.collect_results"></a>

#### collect\_results

```python
def collect_results(d: Path,
                    readylog_name: str = "readylog.txt",
                    validlog_name: str = "validlog.txt") -> IsolatedSimLogData
```

Recieve the directory containing a binary and the simulation logs.
If no logs are found raises an error, otherwise return the postprocessed logs
read from JSON.

<a id="finn.transformation.fpgadataflow.simulation_isolated.NodeIsolatedSimulationController.run"></a>

#### run

```python
def run() -> dict[str, IsolatedSimLogData]
```

Run a node isolated simulation and return the collected
input ready / output valid data, indexed based on node names.

<a id="finn.transformation.fpgadataflow.simulation_isolated.IsoSimLogDataByLayer"></a>

#### IsoSimLogDataByLayer

Indexed by layer name

<a id="finn.transformation.fpgadataflow.simulation_isolated.IsolatedSimulation"></a>

## IsolatedSimulation Objects

```python
class IsolatedSimulation(Simulation)
```

Class for Isolated Simulation.

<a id="finn.transformation.fpgadataflow.simulation_isolated.IsolatedSimulation.__init__"></a>

#### \_\_init\_\_

```python
def __init__(model: ModelWrapper,
             simulation_type: SimulationType,
             fpgapart: str,
             clk_ns: float,
             functional_sim: bool,
             workers: int | None = None) -> None
```

Initialize instance.

<a id="finn.transformation.fpgadataflow.simulation_isolated.IsolatedSimulation.simulate"></a>

#### simulate

```python
def simulate() -> IsoSimLogDataByLayer
```

Simulate isolated nodes.

<a id="finn.transformation.fpgadataflow.simulation_isolated.RunLayerIsolatedSimulation"></a>

## RunLayerIsolatedSimulation Objects

```python
class RunLayerIsolatedSimulation(Transformation)
```

Run a layer isolated simulation and calculate some information for a
later layer parallel simulation.

This modifies or creates a pandas DF and stores it in a csv file. This file can be
modified by the node connected simulation as well.

<a id="finn.transformation.fpgadataflow.simulation_isolated.RunLayerIsolatedSimulation.__init__"></a>

#### \_\_init\_\_

```python
def __init__(fpgapart: str, clk_ns: float, functional_sim: bool,
             output_dir: Path) -> None
```

Run isolated layer simulations. The
default location is at cfg.output_dir/report/fifo_data.csv.

<a id="finn.transformation.fpgadataflow.simulation_isolated.RunLayerIsolatedSimulation.calculate_upper_bounds"></a>

#### calculate\_upper\_bounds

```python
def calculate_upper_bounds(
        data: IsoSimLogDataByLayer) -> dict[str, dict[str, int]]
```

Try to calculate an upper bound for the incoming FIFO size of the layers.
Return size indexed by layer name and stream name.

<a id="finn.transformation.fpgadataflow.simulation_isolated.RunLayerIsolatedSimulation.sanity_check_logged_data"></a>

#### sanity\_check\_logged\_data

```python
def sanity_check_logged_data(data: IsoSimLogDataByLayer) -> None
```

Do checks on the returned data to make sure it is in spec.

<a id="finn.transformation.fpgadataflow.simulation_isolated.RunLayerIsolatedSimulation.percent_ready"></a>

#### percent\_ready

```python
def percent_ready(data: IsoSimLogDataByLayer) -> dict[str, float]
```

Calculate how many percent of the time the layer was ready for input data.
Return indexed by layer name.

<a id="finn.transformation.fpgadataflow.simulation_isolated.RunLayerIsolatedSimulation.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Run isolated layer simulations.

<a id="finn.transformation.fpgadataflow.hlssynth_ip"></a>

---

## finn.transformation.fpgadataflow.specialize\_layers

Transformations for specializing FINN layers to HLS or RTL implementations.

This module provides functionality to automatically select and specialize FINN dataflow
layers to their optimal hardware implementation variants (HLS or RTL) based on FPGA
target, layer constraints, and user preferences.

<a id="finn.transformation.fpgadataflow.specialize_layers.SpecializeLayers"></a>

## SpecializeLayers Objects

```python
class SpecializeLayers(Transformation)
```

Specialize all layers to either HLS or RTL variants.

<a id="finn.transformation.fpgadataflow.specialize_layers.SpecializeLayers.__init__"></a>

#### \_\_init\_\_

```python
def __init__(fpgapart: str) -> None
```

Initialize the SpecializeLayers transformation.

**Arguments**:

- `fpgapart` - Target FPGA part string for implementation selection

<a id="finn.transformation.fpgadataflow.specialize_layers.SpecializeLayers.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply layer specialization transformation to model.

Converts all dataflow layers to their optimal HLS or RTL implementation
variants based on target FPGA and layer constraints.

<a id="finn.transformation.fpgadataflow.specialize_layers.SpecializeDAMVAU"></a>

## SpecializeDAMVAU Objects

```python
class SpecializeDAMVAU(Transformation)
```

Switch fully unrolled MVAU layers to the distributed-arithmetic RTL MVU.

Runs after the folding has been decided (build option ``enable_da_mvau``):
every ``MVAU_hls``/``MVAU_rtl`` node that the folding already implements with
``SIMD = MW`` and ``PE = MH`` and that meets the constraints of the DA core
(standalone thresholds, static integer weights, no XNOR mode, tiling, pumping
or explicit ``resType="dsp"``) is replaced by an ``MVAU_rtl`` with
``mem_mode="internal_embedded"`` and ``resType="lut"``, i.e. its constant
weight matrix is compiled into an adder graph instead of a MAC array. The
folding is never changed, so designs do not grow by enabling the option.

<a id="finn.transformation.fpgadataflow.specialize_layers.SpecializeDAMVAU.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Replace eligible fully unrolled MVAU nodes by the DA variant.

<a id="finn.transformation.fpgadataflow.make_zynq_proj"></a>

---

## finn.transformation.fpgadataflow.stream\_slices

AXI-stream register slices at the inputs of dataflow nodes.

A FINN dataflow node answers the valid of the stream it receives with a ready
that is, for most node types, a combinational function of that valid and of the
node's state. The producer's next state depends on that ready, so every such
stream carries a combinational round trip: producer register -> consumer logic
-> producer register. That round trip crosses the distance between the two nodes
twice, so it is the stream path class distance breaks: on mobilenetv1 (U55C) a
FIFO 300 tiles from the window buffer it fed was 0.52 ns short at 200 MHz.

An AXI-stream register slice at the consumer's input breaks the round trip: the
producer sees a registered ready, and the consumer's combinational ready reaches
only the slice. The slice is Vivado's auto-pipelined one: the placer inserts as
many register stages between producer and consumer as their distance needs (up to
24), with a credit buffer at the consumer, so throughput is unchanged and latency
grows by the stages inserted. Measured against a fully registered slice on
mobilenetv1, free placement, cores at the target clock: 280.8 /
269.9 / 278.2 MHz against 259.9 / 260.5 / 270.9 at 300 / 350 / 400 MHz requested,
for 8 % more kernel LUTs and registers (the credit buffers are LUT RAM) and about 40
minutes more link time. The fully registered mode was removed on that measurement.

This module holds the rule of where a slice goes, used by `CreateStitchedIP`.

<a id="finn.transformation.fpgadataflow.stream_slices.SLICE_VLNV"></a>

#### SLICE\_VLNV

Vivado's AXI4-Stream register slice.

<a id="finn.transformation.fpgadataflow.stream_slices.SLICE_REG_CONFIG"></a>

#### SLICE\_REG\_CONFIG

``REG_CONFIG`` 16 is "Auto-pipelined" (choices of the IP in Vivado 2024.2): its
registers carry ``autopipeline_*`` attributes, limit 24 stages, and the placer
decides how many a stream gets.

<a id="finn.transformation.fpgadataflow.stream_slices.slice_cell_name"></a>

#### slice\_cell\_name

```python
def slice_cell_name(node_name: str, input_index: int) -> str
```

Name of the register slice in front of input ``input_index`` of a node.

<a id="finn.transformation.fpgadataflow.stream_slices.slice_reset_dont_touch_tcl"></a>

#### slice\_reset\_dont\_touch\_tcl

```python
def slice_reset_dont_touch_tcl() -> list[str]
```

Tcl, for the synthesized kernel, that keeps the slices' own reset pipeline registers.

The slice pipelines its reset in the auto-pipelined part: ``s_/m_areset_fwd_reg``
in the ``fwd`` group, next to the payload, and ``s_/m_areset_resp_reg`` in the
``resp`` group. The placer inserts the same number of taps into every net of a
group, and ``write_bitstream`` checks that (DRC NTCN-15). All slices share one
reset, so all their reset registers at equal delay are equivalent, and the
placer's equivalent driver rewiring (Physical Synthesis In Placer, after the taps
go in) merges them across slices. On the vision transformer at 300 MHz it
grafted 49 tap chains onto another slice's ``resp`` register, so their
groups counted a tap short: NTCN-15 on two slices, no bitstream.

``DONT_TOUCH`` on these four registers per slice takes them out of the rewiring.
Replayed from that link's post-``opt_design`` netlist: no chain
ends on a foreign register any more (49 -> 0), NTCN-15 282 -> 0, the same 111
groups get taps, routed WNS +0.007 against +0.016 ns. Taps of equal stage are
still shared across slices, which the DRC accepts. ``DONT_TOUCH`` on the root
``areset_r_reg`` did not help (the rewiring follows the logic through it), nor
did ``EQUIVALENT_DRIVER_OPT``; ``place_design -no_psip`` drops the taps
altogether. The nets stay free: the taps are inserted into them. Kernels
without slices (the IODMA partitions) match no cell: ``set_property`` on an
empty list is an error.

<a id="finn.transformation.fpgadataflow.stream_slices.register_slice_inputs"></a>

#### register\_slice\_inputs

```python
def register_slice_inputs(node: NodeProto, model: ModelWrapper) -> list[int]
```

Return the input indices of ``node`` that get a register slice.

Every input another dataflow node drives, unless the node is a FIFO: a FIFO's
input ready is a registered "not full" flag already (`finn-rtllib/fifo/hdl/Q_srl.v`
drives it from a register; the XPM-based variant likewise), so a slice in front of
it would only add latency. Inputs with an initializer or from outside the
partition have no producer here and get none.

<a id="finn.transformation.fpgadataflow.compile_cppsim"></a>

---

## finn.transformation.fpgadataflow.synth\_ooc

Transformation for out-of-context place & route of stitched IP designs.

<a id="finn.transformation.fpgadataflow.synth_ooc.SynthOutOfContext"></a>

## SynthOutOfContext Objects

```python
class SynthOutOfContext(Transformation)
```

Run out-of-context synthesis and place & route on the stitched IP design.

Operates directly on the Vivado project created by ``CreateStitchedIP``
(metadata ``vivado_stitch_proj``): synthesizes the design out-of-context if
not done already, runs opt/place/route and writes utilization, timing and
power reports which are parsed into the ``res_total_ooc_synth`` metadata
property (see :func:`finn.util.vivado.parse_ooc_synth_results`).

<a id="finn.transformation.fpgadataflow.synth_ooc.SynthOutOfContext.__init__"></a>

#### \_\_init\_\_

```python
def __init__(part: str,
             clk_period_ns: float,
             clk_name: str = "ap_clk") -> None
```

Initialize the SynthOutOfContext transformation.

**Arguments**:

- `part` - Target FPGA part (informational, the project already targets it)
- `clk_period_ns` - Clock period in nanoseconds
- `clk_name` - Clock port name of the stitched design (default: "ap_clk")

<a id="finn.transformation.fpgadataflow.synth_ooc.SynthOutOfContext.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply out-of-context synthesis and P&R to the stitched IP project.

<a id="finn.transformation.fpgadataflow.simulation_isolated"></a>

---

## finn.transformation.fpgadataflow.templates

Template strings for FPGA dataflow build scripts.

<a id="finn.transformation.fpgadataflow.loop_rolling"></a>

---

## finn.transformation.fpgadataflow.transpose\_decomposition

Decompose Shuffle nodes into inner/outer shuffle operations.

<a id="finn.transformation.fpgadataflow.transpose_decomposition.shuffle_perfect_loopnest_coeffs"></a>

#### shuffle\_perfect\_loopnest\_coeffs

```python
def shuffle_perfect_loopnest_coeffs(shape: Sequence[int],
                                    perm: Sequence[int]) -> tuple[int, ...]
```

Given an input shape and permutation matrix calculate the
coefficients for the perfect loop nest for HLS generation.

<a id="finn.transformation.fpgadataflow.transpose_decomposition.apply_inner_shuffle_operation"></a>

#### apply\_inner\_shuffle\_operation

```python
def apply_inner_shuffle_operation(perm: list[int],
                                  shape: list[int] | None = None,
                                  simd: int = 1) -> list[int]
```

Apply inner_shuffle operation: swap the last two positions.

(..., a, b) -> (..., b, a)

<a id="finn.transformation.fpgadataflow.transpose_decomposition.apply_outer_shuffle_operation"></a>

#### apply\_outer\_shuffle\_operation

```python
def apply_outer_shuffle_operation(perm: list[int],
                                  i: int,
                                  j: int,
                                  shape: list[int] | None = None,
                                  simd: int = 1) -> list[int] | None
```

Apply outer_shuffle operation: swap positions i and j.

Constraint: cannot move the very last dimension

<a id="finn.transformation.fpgadataflow.transpose_decomposition.get_all_possible_moves"></a>

#### get\_all\_possible\_moves

```python
def get_all_possible_moves(
        perm: list[int],
        shape: list[int] | None = None,
        simd: int = 1) -> list[tuple[list[int], str, tuple[int, int] | None]]
```

Get all possible moves from current permutation.
Returns list of (new_permutation, operation_type, operation_params) tuples.

Each outer_shuffle move represents a single pairwise swap that doesn't
involve the last dimension. Complex permutations are built by chaining
multiple such operations.

operation_type is either 'inner_shuffle' or 'outer_shuffle'
operation_params is None for inner_shuffle, (i, j) for outer_shuffle

<a id="finn.transformation.fpgadataflow.transpose_decomposition.is_valid_hardware_permutation"></a>

#### is\_valid\_hardware\_permutation

```python
def is_valid_hardware_permutation(perm_array: list[int]) -> bool
```

Check if a permutation array represents a valid hardware operation.

Valid operations are:
- inner_shuffle: swap last two elements
- outer_shuffle: any permutation that doesn't move the last element

<a id="finn.transformation.fpgadataflow.transpose_decomposition.find_minimal_operation_sequence"></a>

#### find\_minimal\_operation\_sequence

```python
def find_minimal_operation_sequence(
        start_perm: list[int],
        target_perm: list[int],
        shape: list[int] | None = None,
        simd: int = 1) -> list[tuple[str, tuple[int, int] | None]] | None
```

Find minimal sequence of operations to transform start_perm into target_perm.
Uses BFS to find shortest path, ensuring all intermediate permutations
are hardware-valid.
Returns list of (operation_type, operation_params) tuples.


TODO: We want this to be cost based and include a buffer size cost model.

<a id="finn.transformation.fpgadataflow.transpose_decomposition.convert_operations_to_permutations"></a>

#### convert\_operations\_to\_permutations

```python
def convert_operations_to_permutations(start_perm: list[int],
                                       operations: list[tuple[str,
                                                              tuple[int, int]
                                                              | None]],
                                       shape: list[int] | None = None,
                                       simd: int = 1) -> list[list[int]]
```

Convert a sequence of operations to a list of permutation arrays.
Each permutation represents the transformation for that step.

<a id="finn.transformation.fpgadataflow.transpose_decomposition.can_be_single_operation"></a>

#### can\_be\_single\_operation

```python
def can_be_single_operation(
        target_perm: list[int],
        shape: list[int] | None = None,
        simd: int = 1) -> tuple[str, tuple[int, int] | None] | None
```

Check if the target permutation can be achieved with a single operation.
i.e. no decomposition is required.
Returns (operation_type, operation_params) or None if not possible.

<a id="finn.transformation.fpgadataflow.transpose_decomposition.decompose_transpose_with_constraints"></a>

#### decompose\_transpose\_with\_constraints

```python
def decompose_transpose_with_constraints(
        target_perm: list[int],
        shape: list[int] | None = None,
        simd: int = 1) -> tuple[list[list[int]], list[str]]
```

Decompose a target permutation into a sequence of hardware-constrained
operations.

inner_shuffle: swaps the last two dimensions
outer_shuffle: can implement any permutation that doesn't move the last
               dimension (may require multiple steps)

Returns (permutations, operation_types).
- permutations: list of permutation arrays for each step
- operation_types: list of operation types ('inner_shuffle' or
  'outer_shuffle') for each step

<a id="finn.transformation.fpgadataflow.transpose_decomposition.ShuffleDecomposition"></a>

## ShuffleDecomposition Objects

```python
class ShuffleDecomposition(Transformation)
```

Transformation that decomposes Shuffle nodes into
a chain of Shuffle ops that can map to InnerShuffle
and OuterShuffle nodes.

<a id="finn.transformation.fpgadataflow.transpose_decomposition.ShuffleDecomposition.__init__"></a>

#### \_\_init\_\_

```python
def __init__(debug: bool = False) -> None
```

Initialize the transformation with optional debug logging.

<a id="finn.transformation.fpgadataflow.transpose_decomposition.ShuffleDecomposition.get_perm"></a>

#### get\_perm

```python
def get_perm(node: NodeProto) -> list[int]
```

Extract the permutation list from a Shuffle node.

<a id="finn.transformation.fpgadataflow.transpose_decomposition.ShuffleDecomposition.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply shuffle decomposition to eligible Shuffle nodes.

<a id="finn.transformation.fpgadataflow.transpose_decomposition.InferInnerOuterShuffles"></a>

## InferInnerOuterShuffles Objects

```python
class InferInnerOuterShuffles(Transformation)
```

Infers Inner and Outer Shuffles from Shuffle operators.
This should run after the ShuffleDecomposition transformation.

<a id="finn.transformation.fpgadataflow.transpose_decomposition.InferInnerOuterShuffles.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Initialize the transformation.

<a id="finn.transformation.fpgadataflow.transpose_decomposition.InferInnerOuterShuffles.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Replace Shuffle nodes with InnerShuffle or OuterShuffle nodes.

<a id="finn.transformation.fpgadataflow.simulation_build"></a>

---

## finn.transformation.fpgadataflow.vitis\_build

Build a Vitis accelerator from a completed FINN design.

<a id="finn.transformation.fpgadataflow.vitis_build.ParallelVitisSynthesis"></a>

## ParallelVitisSynthesis Objects

```python
class ParallelVitisSynthesis(Transformation)
```

Execute a (parallel) synthesis on the model. Requires that the model has
a link config. Afterwards the bitstreams are available.
Stores the paths of all XCLBINs in as JSON, indexed by device
id in the metadata prop "bitfile". Also stores the paths to the synthesis reports
in vivado_synth_rpt, also as a JSON.

<a id="finn.transformation.fpgadataflow.vitis_build.ParallelVitisSynthesis.__init__"></a>

#### \_\_init\_\_

```python
def __init__(cfg: DataflowBuildConfig) -> None
```

Execute multiple Vitis link/synthesis runs in parallel.

<a id="finn.transformation.fpgadataflow.vitis_build.ParallelVitisSynthesis.link"></a>

#### link

```python
def link(config: VitisLinkConfiguration) -> Path
```

Link a single config. Returns the path where the XCLBIN is
expected to be produced.

<a id="finn.transformation.fpgadataflow.vitis_build.ParallelVitisSynthesis.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Run synthesis.

<a id="finn.transformation.fpgadataflow.vitis_build.VitisBuild"></a>

## VitisBuild Objects

```python
class VitisBuild(Transformation)
```

Build an accelerator for the Vitis platform. Receives an SDP graph with all
XO files packaged. This transform builds the configuration and starts a (parallel)
synthesis.

<a id="finn.transformation.fpgadataflow.vitis_build.VitisBuild.__init__"></a>

#### \_\_init\_\_

```python
def __init__(cfg: DataflowBuildConfig) -> None
```

Run a Vitis build on the entire graph by creating a linking config and executing it.

<a id="finn.transformation.fpgadataflow.vitis_build.VitisBuild.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Run the build.

<a id="finn.transformation.fpgadataflow.stream_slices"></a>

---

## finn.transformation.fpgadataflow.vitis\_linking\_configuration

Dataclass to store a linking configuration for vitis builds. This is essential to enable multiple
transformations / steps to edit the same configuration.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.CU_PORT_REGEX"></a>

#### CU\_PORT\_REGEX

Regex object to test whether the given CU includes a port.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.SYSTEM_PORT_REGEX"></a>

#### SYSTEM\_PORT\_REGEX

Regex object to test whether a system port tag (sp) looks correct.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.OPT_HIER_FANOUT_LIMIT"></a>

#### OPT\_HIER\_FANOUT\_LIMIT

opt_design replicates the driver of any net with more loads than this inside
one hierarchy (``-hier_fanout_limit``). Resets and other wide control nets then
reach their loads from registers placed next to them.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.IMPLEMENTATION_DIRECTIVES"></a>

#### IMPLEMENTATION\_DIRECTIVES

Vivado implementation run directives per `VitisOptStrategy`, as ``[vivado]`` lines of
the link config. DEFAULT, POWER, SIZE and BUILD_SPEED leave Vivado's defaults.
PERFORMANCE is the ``Explore`` set with physical optimisation switched on (what
PERFORMANCE_BEST used to be); PERFORMANCE_BEST is the strongest timing-driven set Vivado
offers: ``ExtraTimingOpt`` placement, ``AggressiveExplore`` physical optimisation and
routing, and post-route physical optimisation. No opt_design
directive: Vivado rejects ``opt_design -directive`` together with any other option
("Cannot specify additional options with '-directive'"), and the per-SLR
reset handling gives opt_design ``-hier_fanout_limit`` (`OPT_HIER_FANOUT_LIMIT`), which
stays. (v++ ``-O3`` itself adds ``-retiming`` to place_design; that one Vivado accepts
next to a directive.)

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.KERNEL_SYNTH_OPTIONS"></a>

#### KERNEL\_SYNTH\_OPTIONS

``synth_design`` options for the kernels' out-of-context synthesis per strategy. Both
performance strategies retime: the worst paths of mobilenetv1 at 200 MHz that no
placement could shorten were 5-9 LUT levels of window-buffer and MVAU control logic,
and moving registers across that logic is the synthesiser's job.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.implementation_directives"></a>

#### implementation\_directives

```python
def implementation_directives(strategy: VitisOptStrategy) -> tuple[str, ...]
```

Vivado run property lines the link config gets for ``strategy`` (see the table).

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.kernel_synth_options"></a>

#### kernel\_synth\_options

```python
def kernel_synth_options(strategy: VitisOptStrategy) -> str
```

Extra ``synth_design`` options for the kernels under ``strategy`` ("" for none).

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.KERNEL_CLOCK_PIN"></a>

#### KERNEL\_CLOCK\_PIN

The kernel clock pin of the Alveo dynamic platforms' clocking subsystem
(``<ulp>/ulp_ucs/aclk_kernel_00``); FINN's kernels run on clock 0.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.render_kernel_clock_tcl"></a>

#### render\_kernel\_clock\_tcl

```python
def render_kernel_clock_tcl(f_mhz: int) -> str
```

Tcl for the opt_design pre-hook: time the kernel clock at ``f_mhz`` in implementation.

v++ turns ``--kernel_frequency`` into a generated clock on the kernel MMCM's
output whose multiply/divide come from Vivado's clock-wizard solver
(``ocl_util.tcl``, ``GetClosestSolution``). In Vivado 2023.1, 2023.2 and 2024.2
that solver returns no solution -- 2024.2 says ``[Ip 78-110] Invalid part string
<project>``, 2023.x fails silently -- and both values stay 1, so placement and
routing are timed at the MMCM's input frequency (100 MHz on the U55C) whatever
frequency was requested. 2022.2 and 2024.1 solve it (x12 / 6 for 200 MHz from 100
MHz). Measured with Vitis' exact call in bare Vivado sessions; on
2024.2 the real links show it too (every 5 ns build reported the same placer and
router WNS as the 10 ns builds). This script re-creates the clock with the ratio
of the requested to the input frequency, and leaves it alone when the two
already agree (a 100 MHz build, or a Vivado whose solver works).

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.render_slr_reset_tcl"></a>

#### render\_slr\_reset\_tcl

```python
def render_slr_reset_tcl(pinned: dict[str, str]) -> str
```

Tcl for the post-system-link hook: move each pinned kernel's reset to its SLR.

**Arguments**:

- `pinned` - Compute-unit instance name -> ``"SLR<n>"``.
  
  The script leaves a kernel alone, and says so, when the platform has no
  ``proc_sys_reset_kernel_slr<n>`` (single-SLR platforms) or the kernel is
  already on it.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.VitisLinkConfiguration"></a>

## VitisLinkConfiguration Objects

```python
@dataclass
class VitisLinkConfiguration(DataClassYAMLMixin)
```

Manages XO files, CU instantiations, stream connections,
port connections, Vivado props, etc.
It can output a linking configuration to pass to v++ and
create a shell script to run it. Tries to be as strict and careful as possible,
and depending on the issue raises an Exception, logs an error or warning
or continues silently.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.VitisLinkConfiguration.__post_init__"></a>

#### \_\_post\_init\_\_

```python
def __post_init__() -> None
```

Make sure all paths exist after initializing the config object.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.VitisLinkConfiguration.store"></a>

#### store

```python
def store(p: Path) -> None
```

Store the config as a YAML file, so that it can be loaded
by other transformations again.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.VitisLinkConfiguration.load"></a>

#### load

```python
@staticmethod
def load(p: Path) -> VitisLinkConfiguration
```

Load a VitisLinkConfiguration from the given YAML file.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.VitisLinkConfiguration.load_from_model"></a>

#### load\_from\_model

```python
@staticmethod
def load_from_model(model: ModelWrapper) -> dict[int, VitisLinkConfiguration]
```

Load all VitisLinkConfigurations from a modelwrapper. The path to this
directory should be stored in the "vitis_link_configs" metadata prop.
The function expects the configs to be stored in directories
    `link_configs/0/config.yaml`
where 0 is the device ID and link_configs the stored path.

Returns
-------
    dict[int, VitisLinkConfiguration]: Maps device-IDs to their respective
        linking configurations.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.VitisLinkConfiguration.store_to_model"></a>

#### store\_to\_model

```python
@staticmethod
def store_to_model(configs: dict[int, VitisLinkConfiguration],
                   model: ModelWrapper) -> ModelWrapper
```

Store all VitisLinkConfigurations into a modelwrapper. The path to this
directory will be stored in the "vitis_link_configs" metadata prop.
The function stores the configs in directories
`link_configs/0/config.yaml`
where 0 is the device ID and link_configs the stored path.

>>> from tests.fpgadataflow.vitisbuild.test_vitis_build import get_empty_modelwrapper
>>> config = VitisLinkConfiguration(Path("conf.txt"), 100, "", "platform")
>>> model = VitisLinkConfiguration.store_to_model({0: config}, get_empty_modelwrapper())
>>> path = Path(model.get_metadata_prop("vitis_link_configs"))
>>> path.exists()
True
>>> (path / "0" / "config.yaml").exists()
True

**Arguments**:

  ---------
- ``configs`` - The configuration objects to store.
- ``model`` - The model to update when the configs are stored.
  

**Returns**:

  -------
- `ModelWrapper` - The modified modelwrapper with the updated metadata prop.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.VitisLinkConfiguration.add_cu"></a>

#### add\_cu

```python
def add_cu(kernel_name: str, cu_name: str) -> None
```

Add a compute unit (instance of a kernel).

>>> lc = VitisLinkConfiguration(Path("conf.txt"), 100, "", "platform")
>>> lc.add_cu("Kernel", "cu")
>>> lc.cu
['cu']
>>> lc.nk
[('Kernel', 'cu')]

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.VitisLinkConfiguration.add_sc"></a>

#### add\_sc

```python
def add_sc(cu_sender: str, cu_receiver: str) -> None
```

Add a Streaming Connection between two CUs:

>>> lc = VitisLinkConfiguration(Path("conf.txt"), 100, "", "platform")
>>> lc.add_cu("A", "a")
>>> lc.add_cu("B", "b")
>>> lc.add_sc("a.out", "b.in")
>>> lc.sc["a.out"]
['b.in']

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.VitisLinkConfiguration.add_slr"></a>

#### add\_slr

```python
def add_slr(cu: str, slr: str) -> None
```

Place the given CU on the given SLR.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.VitisLinkConfiguration.add_sp"></a>

#### add\_sp

```python
def add_sp(cu_port_name: str, mem_type: str) -> None
```

Add an SP assignment.

>>> lc = VitisLinkConfiguration(Path("conf.txt"), 100, "", "platform")
>>> lc.add_sp("cu.arg", "HBM[0]")
>>> lc.sp["cu.arg"]
'HBM[0]'

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.VitisLinkConfiguration.add_connect"></a>

#### add\_connect

```python
def add_connect(a: str, b: str) -> None
```

Add a connect assignment. Not to be confused with stream_connect (sc).

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.VitisLinkConfiguration.add_vivado_line"></a>

#### add\_vivado\_line

```python
def add_vivado_line(line: str) -> None
```

Add a custom line to the vivado section (one entry per line).

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.VitisLinkConfiguration.add_advanced_line"></a>

#### add\_advanced\_line

```python
def add_advanced_line(line: str) -> None
```

Add a custom line to the [advanced] section (``param=...`` entries).

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.VitisLinkConfiguration.add_xo"></a>

#### add\_xo

```python
def add_xo(xo_files: Path | list[Path] | str) -> None
```

Add an XO file to the list of XO files that will be passed upon linking.
Ignores duplicate calls. The files must exist when the method is called.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.VitisLinkConfiguration.add_connectivity"></a>

#### add\_connectivity

```python
def add_connectivity(txt: str) -> None
```

Add further lines to the connectivity section. For example to assign clocks or ports.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.VitisLinkConfiguration.get_config_validation_errors"></a>

#### get\_config\_validation\_errors

```python
def get_config_validation_errors(
        silent_warnings: bool = False
) -> list[FINNVitisLinkConfigError] | None
```

Check the configuration and if errors are found, return them. Also prints warnings.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.VitisLinkConfiguration.generate_config"></a>

#### generate\_config

```python
def generate_config() -> None
```

Write the complete config. Raises an error if the
config is invalid.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.VitisLinkConfiguration.generate_report_tcl_script"></a>

#### generate\_report\_tcl\_script

```python
def generate_report_tcl_script() -> None
```

Generate a tcl script to output a resource report as an XML. Stored
in the link directory as "vitis_gen_report_xml.tcl".

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.VitisLinkConfiguration.generate_run_script"></a>

#### generate\_run\_script

```python
def generate_run_script() -> None
```

Generate a shell script to start v++ with the correct parameters.
Produces the shell script next to the path of the config file
unless a path is specified.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.BuildBasicVitisLinkConfig"></a>

## BuildBasicVitisLinkConfig Objects

```python
class BuildBasicVitisLinkConfig(Transformation)
```

Build basic configs for an SDP-only graph. If multiple devices are used, generate a config
per device. The directory with all configurations is stored in the metadata
prop `vitis_link_configs`. If a config already exists, emits an error and does nothing.

Refer to `VitisLinkConfiguration.load_from_model` and
`VitsLinkConfiguration.store_to_model` for more information.

When done, the config is ready to link (for Single-FPGA).

To find the path of the final config, one can load the config from the model,
then check the `config_path` and `run_script_path` fields of the `VitisLinkConfiguration`.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.BuildBasicVitisLinkConfig.__init__"></a>

#### \_\_init\_\_

```python
def __init__(platform: str, board: str, mem_type: FpgaMemoryType,
             vitis_opt_strategy: VitisOptStrategy, optimization_level: str,
             f_mhz: int) -> None
```

Build a basic linking configuration and store it. Afterwards, the
model can be linked, or the config can be modified further.

**Arguments**:

- `platform` - Vitis platform name.
- `board` - Target board name.
- `mem_type` - Build-wide external memory choice.
- `vitis_opt_strategy` - Vitis optimization strategy.
- `optimization_level` - v++ optimization level.
- `f_mhz` - Target kernel clock in MHz.

<a id="finn.transformation.fpgadataflow.vitis_linking_configuration.BuildBasicVitisLinkConfig.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Build the configuration.

<a id="finn.transformation.fpgadataflow.prepare_rtlsim"></a>

---

## finn.transformation.fpgadataflow.vivado\_power\_estimation

Module for vivado power estimation.

<a id="finn.transformation.fpgadataflow.vivado_power_estimation.VivadoPowerEstimation"></a>

## VivadoPowerEstimation Objects

```python
class VivadoPowerEstimation(Transformation)
```

Run Vivado power estimation on the stitched IP after OOC synthesis.
simulate_switching_activity: False = use a fixed set of toggle rates and static probabilities.
True = additionally simulate the switching activity of the design for power estimation.

<a id="finn.transformation.fpgadataflow.vivado_power_estimation.VivadoPowerEstimation.__init__"></a>

#### \_\_init\_\_

```python
def __init__(report_dir: str,
             clk_period_ns: float = 10.0,
             simulate_switching_activity: bool = True,
             vivado_power_simulation_type: str = "functional") -> None
```

Initialize instance.

<a id="finn.transformation.fpgadataflow.vivado_power_estimation.VivadoPowerEstimation.run_vivado_tcl"></a>

#### run\_vivado\_tcl

```python
def run_vivado_tcl(script: str, tmp_dir: str, name: str) -> None
```

Write the given Tcl script into tmp_dir and run it through Vivado in batch mode.

<a id="finn.transformation.fpgadataflow.vivado_power_estimation.VivadoPowerEstimation.run_bash_script"></a>

#### run\_bash\_script

```python
def run_bash_script(script: str, tmp_dir: str, name: str) -> None
```

Write the given shell script into tmp_dir and run it.

<a id="finn.transformation.fpgadataflow.vivado_power_estimation.VivadoPowerEstimation.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation.

<a id="finn.transformation.fpgadataflow.insert_dwc"></a>

---

## finn.transformation.general

Generally applicable transformations.

<a id="finn.transformation.general.ApplyConfig"></a>

## ApplyConfig Objects

```python
class ApplyConfig(Transformation)
```

Applies node properties (attributes) from either a config dict or its JSON
representation given as a filename.
The JSON file can specify default values for particular op_types, as well
as values for nodes with particular names. Example dict::

    {
    # set kernel_size = 3 for all nodes with op_type=Im2Col
    "Defaults" : {"kernel_size" : [3, ["Im2Col"]]},
    # set kernel_size = 7 for the particular node with name Im2Col_0
    "Im2Col_0" : {"kernel_size" : 7}
    }

<a id="finn.transformation.general.ApplyConfig.__init__"></a>

#### \_\_init\_\_

```python
def __init__(
        config: Path | str | dict,
        node_filter: Callable[[NodeProto], bool] = lambda _: True) -> None
```

Apply a JSON config file to the model.

<a id="finn.transformation.general.ApplyConfig.configure_network"></a>

#### configure\_network

```python
def configure_network(target: GraphProto | ModelWrapper, model_config: dict,
                      subgraph_hier: str | None) -> None
```

Configure network - target can be a GraphProto or ModelWrapper.
If it's a ModelWrapper, get the graph.

<a id="finn.transformation.general.ApplyConfig.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the config to the model.

<a id="finn.xsi"></a>

---

## finn.transformation.move\_reshape

Module to removes a flatten node if it is between two fpgadataflow nodes.

<a id="finn.transformation.move_reshape.RemoveCNVtoFCFlatten"></a>

## RemoveCNVtoFCFlatten Objects

```python
class RemoveCNVtoFCFlatten(Transformation)
```

Removes a flatten node if it is between two fpgadataflow nodes.
For an NHWC-Conv to FC transition, the preceding transpose is absorbed.
The flatten operation can also be implemented by a reshape node.

<a id="finn.transformation.move_reshape.RemoveCNVtoFCFlatten.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation.

<a id="finn.transformation.util"></a>

---

## finn.transformation.multi\_dnn.multi\_dnn\_config

Configuration loader for multi-DNN build flows.

<a id="finn.transformation.multi_dnn.multi_dnn_config.MultiDNNConfig"></a>

## MultiDNNConfig Objects

```python
class MultiDNNConfig()
```

Parses and provides access to a multi-DNN JSON configuration file.

<a id="finn.transformation.multi_dnn.multi_dnn_config.MultiDNNConfig.__init__"></a>

#### \_\_init\_\_

```python
def __init__(multi_dnn_config_path: str | Path) -> None
```

Load and parse the multi-DNN config JSON from the given path.

<a id="finn.transformation.multi_dnn.multi_dnn_config.MultiDNNConfig.get_submodel_model"></a>

#### get\_submodel\_model

```python
def get_submodel_model(model_name: str) -> ModelWrapper
```

Return the ModelWrapper for the named submodel.

<a id="finn.transformation.multi_dnn.multi_dnn_config.MultiDNNConfig.get_steps"></a>

#### get\_steps

```python
def get_steps() -> list[tuple[str, list[str]]] | None
```

Return the list of (step_name, target_names) tuples from the config.

<a id="finn.transformation.multi_dnn.multi_dnn_config.MultiDNNConfig.generate_virtual_configs"></a>

#### generate\_virtual\_configs

```python
def generate_virtual_configs(
        model_names: str | list[str],
        cfg: DataflowBuildConfig) -> dict[str, DataflowBuildConfig]
```

Create per-submodel DataflowBuildConfig copies with adjusted output paths.

<a id="finn.transformation.multi_dnn.multi_dnn_steps"></a>

---

## finn.transformation.multi\_dnn.multi\_dnn\_pr

Transformation to apply partial reconfiguration to a multi-DNN model.

<a id="finn.transformation.multi_dnn.multi_dnn_pr.ApplyPartialReconfiguration"></a>

## ApplyPartialReconfiguration Objects

```python
class ApplyPartialReconfiguration(Transformation)
```

Restructure DNNContainer nodes into a partial reconfiguration NodeContainer.

<a id="finn.transformation.multi_dnn.multi_dnn_pr.ApplyPartialReconfiguration.__init__"></a>

#### \_\_init\_\_

```python
def __init__(**kwargs: Any) -> None
```

Initialize with reference_model_name and pr_regions keyword arguments.

<a id="finn.transformation.multi_dnn.multi_dnn_pr.ApplyPartialReconfiguration.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply partial reconfiguration restructuring to the model.

<a id="finn.transformation.multi_dnn.nodecontainer_transformations"></a>

---

## finn.transformation.multi\_dnn.multi\_dnn\_selectable

Transformation to extract selectable weights from multi-DNN models.

<a id="finn.transformation.multi_dnn.multi_dnn_selectable.ExtractSelectableWeights"></a>

## ExtractSelectableWeights Objects

```python
class ExtractSelectableWeights(Transformation)
```

Merge identical DNN bodies into a single NodeContainer with selectable weights.

<a id="finn.transformation.multi_dnn.multi_dnn_selectable.ExtractSelectableWeights.__init__"></a>

#### \_\_init\_\_

```python
def __init__(**kwargs: list[str]) -> None
```

Initialize with a 'models' list of submodel names to merge.

<a id="finn.transformation.multi_dnn.multi_dnn_selectable.ExtractSelectableWeights.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Extract selectable weights and restructure model into a NodeContainer.

<a id="finn.transformation.multi_dnn.multi_dnn_pr"></a>

---

## finn.transformation.multi\_dnn.multi\_dnn\_steps

Build-flow steps for multi-DNN model construction and collapsing.

<a id="finn.transformation.multi_dnn.multi_dnn_steps.step_apply_multi_dnn"></a>

#### step\_apply\_multi\_dnn

```python
def step_apply_multi_dnn(model: ModelWrapper,
                         cfg: DataflowBuildConfig) -> ModelWrapper
```

Apply the appropriate multi-DNN transformation (Parallel, SelectableWeights, or PR).

<a id="finn.transformation.multi_dnn.multi_dnn_steps.step_collapse_multi_dnn"></a>

#### step\_collapse\_multi\_dnn

```python
def step_collapse_multi_dnn(model: ModelWrapper,
                            cfg: DataflowBuildConfig) -> ModelWrapper
```

Collapse all DNNContainer subgraphs and specialize the resulting concat/split nodes.

<a id="finn.transformation.multi_dnn.multi_dnn_steps.step_maximize_concat_split_simd"></a>

#### step\_maximize\_concat\_split\_simd

```python
def step_maximize_concat_split_simd(model: ModelWrapper,
                                    cfg: DataflowBuildConfig) -> ModelWrapper
```

Set SIMD on StreamingConcat_hls nodes to match surrounding MVAU parallelism.

The Parallel multi-DNN flow inserts SplitMultiHeads_hls (already fully
parallel, no SIMD attribute) and StreamingConcat_hls (initialized with
SIMD=1). This step sets SIMD on StreamingConcat_hls nodes to PE*2 of the
upstream MVAU (x2 because the concat handles two input streams), using the
largest valid common divisor of ChannelsPerStream that does not exceed that
target. Falls back to the maximum common divisor if no upstream MVAU is found.

<a id="finn.transformation.multi_dnn.multi_dnn_wrapper_transformations"></a>

---

## finn.transformation.multi\_dnn.multi\_dnn\_wrapper

Wrapper class for managing a collection of DNN submodels as a multi-DNN graph.

<a id="finn.transformation.multi_dnn.multi_dnn_wrapper.MultiDNNWrapper"></a>

## MultiDNNWrapper Objects

```python
class MultiDNNWrapper()
```

Wraps multiple DNN models into a single multi-DNN ONNX graph with DNNContainer nodes.

<a id="finn.transformation.multi_dnn.multi_dnn_wrapper.MultiDNNWrapper.__init__"></a>

#### \_\_init\_\_

```python
def __init__(model_dict: dict[str, str | ModelWrapper]) -> None
```

Initialize from a dict mapping submodel names to ONNX model paths.

<a id="finn.transformation.multi_dnn.multi_dnn_wrapper.MultiDNNWrapper.apply_step"></a>

#### apply\_step

```python
def apply_step(step: Callable[[ModelWrapper, DataflowBuildConfig],
                              ModelWrapper], targets: str | list,
               cfgs: dict[str, DataflowBuildConfig]) -> None
```

Apply a build step to the specified target submodel(s) or the wrapper model.

<a id="finn.transformation.multi_dnn.multi_dnn_wrapper.MultiDNNWrapper.get_container_dict"></a>

#### get\_container\_dict

```python
def get_container_dict() -> dict[str, ModelWrapper]
```

Return a dict mapping submodel names to their ModelWrapper bodies.

<a id="finn.transformation.multi_dnn.multi_dnn_wrapper.MultiDNNWrapper.__getitem__"></a>

#### \_\_getitem\_\_

```python
def __getitem__(key: str) -> ModelWrapper | None
```

Return the submodel ModelWrapper for the given submodel name.

<a id="finn.transformation.multi_dnn.multi_dnn_wrapper.MultiDNNWrapper.__setitem__"></a>

#### \_\_setitem\_\_

```python
def __setitem__(key: str, value: ModelWrapper) -> None
```

Update the submodel body for the given submodel name.

<a id="finn.transformation.multi_dnn.multi_dnn_wrapper.MultiDNNWrapper.__len__"></a>

#### \_\_len\_\_

```python
def __len__() -> int
```

Return the number of submodels in the wrapper.

<a id="finn.transformation.multi_dnn.multi_dnn_config"></a>

---

## finn.transformation.multi\_dnn.multi\_dnn\_wrapper\_transformations

ONNX transformations for multi-DNN wrapper graphs.

<a id="finn.transformation.multi_dnn.multi_dnn_wrapper_transformations.MultiDNNWrapperExposeIO"></a>

## MultiDNNWrapperExposeIO Objects

```python
class MultiDNNWrapperExposeIO(Transformation)
```

Expose the IO of each DNNContainer as top-level graph inputs/outputs.

<a id="finn.transformation.multi_dnn.multi_dnn_wrapper_transformations.MultiDNNWrapperExposeIO.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Map DNNContainer body IO to the top-level graph.

<a id="finn.transformation.multi_dnn.multi_dnn_wrapper_transformations.CollapseModels"></a>

## CollapseModels Objects

```python
class CollapseModels(Transformation)
```

Collapse all DNNContainer nodes by inlining their subgraphs into the parent graph.

<a id="finn.transformation.multi_dnn.multi_dnn_wrapper_transformations.CollapseModels.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Inline each DNNContainer body into the top-level graph.

<a id="finn.transformation.multi_dnn.multi_dnn_wrapper_transformations.CombineInputsChannelwise"></a>

## CombineInputsChannelwise Objects

```python
class CombineInputsChannelwise(Transformation)
```

Merge all graph inputs into one tensor by concatenating along the channel dimension.

<a id="finn.transformation.multi_dnn.multi_dnn_wrapper_transformations.CombineInputsChannelwise.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Insert a Split node and combine graph inputs channel-wise.

<a id="finn.transformation.multi_dnn.multi_dnn_wrapper_transformations.CombineOutputsChannelwise"></a>

## CombineOutputsChannelwise Objects

```python
class CombineOutputsChannelwise(Transformation)
```

Merge all graph outputs into one tensor by concatenating along the channel dimension.

<a id="finn.transformation.multi_dnn.multi_dnn_wrapper_transformations.CombineOutputsChannelwise.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Insert a Concat node and combine graph outputs channel-wise.

<a id="finn.transformation.general"></a>

---

## finn.transformation.multi\_dnn.nodecontainer\_transformations

Transformations for generating and naming NodeContainer stitched IP blocks.

<a id="finn.transformation.multi_dnn.nodecontainer_transformations.GenerateNodeContainerStitched"></a>

## GenerateNodeContainerStitched Objects

```python
class GenerateNodeContainerStitched(Transformation)
```

Generate stitched HLS/RTL IP for each NodeContainer in the model.

<a id="finn.transformation.multi_dnn.nodecontainer_transformations.GenerateNodeContainerStitched.__init__"></a>

#### \_\_init\_\_

```python
def __init__(cfg: DataflowBuildConfig) -> None
```

Initialize with the DataflowBuildConfig used for IP generation.

<a id="finn.transformation.multi_dnn.nodecontainer_transformations.GenerateNodeContainerStitched.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Generate stitched IP for selectable-weights and PR NodeContainer nodes.

<a id="finn.transformation.multi_dnn.nodecontainer_transformations.NameNodeContainerNodes"></a>

## NameNodeContainerNodes Objects

```python
class NameNodeContainerNodes(Transformation)
```

Assign unique names to nodes inside partial-reconfiguration NodeContainer bodies.

<a id="finn.transformation.multi_dnn.nodecontainer_transformations.NameNodeContainerNodes.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Rename all nodes inside PR NodeContainer bodies with unique prefixed names.

<a id="finn.transformation.multi_dnn.multi_dnn_wrapper"></a>

---

## finn.transformation.qonnx

Transformations converting QONNX-dialect graphs into the FINN-ONNX dialect.

<a id="finn.transformation.qonnx.quant_act_to_multithreshold"></a>

---

## finn.transformation.qonnx.convert\_qonnx\_to\_finn

Module for convert qonnx to finn onnx.

<a id="finn.transformation.qonnx.convert_qonnx_to_finn.InferMissingGemmBias"></a>

## InferMissingGemmBias Objects

```python
class InferMissingGemmBias(Transformation)
```

Insert an explicit zero-valued bias (C) input for Gemm nodes that were
exported without one.

Newer versions of the ONNX exporter (e.g. torch.onnx dynamo-based export used by
newer Brevitas/PyTorch versions) omit the optional C (bias) input of the Gemm
operator entirely when no bias is present, whereas QONNX's GemmToMatMul
transformation still unconditionally expects three inputs (A, B, C). This
transformation restores compatibility by inserting an all-zero C initializer
matching the output feature dimension whenever it is missing.

<a id="finn.transformation.qonnx.convert_qonnx_to_finn.InferMissingGemmBias.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation.

<a id="finn.transformation.qonnx.convert_qonnx_to_finn.InferMissingConvKernelShape"></a>

## InferMissingConvKernelShape Objects

```python
class InferMissingConvKernelShape(Transformation)
```

Insert an explicit "kernel_shape" attribute for Conv/ConvTranspose nodes
that were exported without one.

The ONNX spec marks "kernel_shape" as optional for Conv and ConvTranspose,
to be inferred from the shape of the weight input W (its spatial dimensions,
i.e. W.shape[2:]) when not present. Newer versions of the ONNX exporter
(e.g. torch.onnx dynamo-based export used by newer Brevitas/PyTorch versions)
rely on this and omit "kernel_shape" entirely, whereas QONNX's
LowerConvsToMatMul transformation still unconditionally expects it to be set
explicitly. This transformation restores compatibility by inserting the
"kernel_shape" attribute inferred from W whenever it is missing.

<a id="finn.transformation.qonnx.convert_qonnx_to_finn.InferMissingConvKernelShape.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation.

<a id="finn.transformation.qonnx.convert_qonnx_to_finn.ConvertQONNXtoFINN"></a>

## ConvertQONNXtoFINN Objects

```python
class ConvertQONNXtoFINN(Transformation)
```

Converts QONNX dialect to FINN ONNX dialect.

First the weights are converted using the FoldQuantWeights transformation,
then the ConvertQuantActToMultiThreshold transformation is used to convert
the activations.
If incompatibilities are found a ValueError or RuntimeError is raised.

The optional keyword argument `filter_function`
presents a way to control which Quant and BipolarQuant nodes in the activation path
are converted to MultiThreshold nodes. A warning will be emitted when a Quant node
is not converted to a MultiThreshold node.

**Arguments**:

- `filter_function`: Each candidate Quant and BinaryQant node is first evaluated
by this function. If the function returns False,
then the node is not converted to a MultiTrheshold node.
The function is given the model and candidate node as parameters.
Per default a filter function is inserted, which disables the conversion of
Quant nodes, which have a bit width of larger than 8.
Defaults to: default_filter_function_generator(max_multithreshold_bit_width=8)

<a id="finn.transformation.qonnx.convert_qonnx_to_finn.ConvertQONNXtoFINN.__init__"></a>

#### \_\_init\_\_

```python
def __init__(filter_function: Callable | None = None) -> None
```

Initialize instance.

<a id="finn.transformation.qonnx.convert_qonnx_to_finn.ConvertQONNXtoFINN.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation.

<a id="finn.transformation.qonnx.fold_quant_weights"></a>

---

## finn.transformation.qonnx.fold\_quant\_weights

Module for fold quant weights.

<a id="finn.transformation.qonnx.fold_quant_weights.FoldQuantWeights"></a>

## FoldQuantWeights Objects

```python
class FoldQuantWeights(Transformation)
```

Merges Quant nodes, which are used as weights into the initializer
of the weight tensor.

<a id="finn.transformation.qonnx.fold_quant_weights.FoldQuantWeights.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation.

<a id="finn.transformation.multi_dnn.multi_dnn_selectable"></a>

---

## finn.transformation.qonnx.give\_unique\_node\_names\_recursive

Implementation of the GiveUniqueNodeNamesRecursive transformation,
which assigns unique names to each node in the graph and its subgraphs (e.g., loop bodies)
using enumeration with an optional prefix.

<a id="finn.transformation.qonnx.give_unique_node_names_recursive.GiveUniqueNodeNamesRecursive"></a>

## GiveUniqueNodeNamesRecursive Objects

```python
class GiveUniqueNodeNamesRecursive(Transformation)
```

Give unique names to each node in the graph using enumeration, starting
with given prefix (if specified in the constructor).

<a id="finn.transformation.qonnx.give_unique_node_names_recursive.GiveUniqueNodeNamesRecursive.__init__"></a>

#### \_\_init\_\_

```python
def __init__(prefix: str | None = None) -> None
```

Initialize the transformation with an optional prefix for node names.

<a id="finn.transformation.qonnx.give_unique_node_names_recursive.GiveUniqueNodeNamesRecursive.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, Literal[False]]
```

Apply the transformation to the given model and all of its submodels.

<a id="finn.transformation.qonnx.infer_quant_avg_pool_2d"></a>

---

## finn.transformation.qonnx.infer\_quant\_avg\_pool\_2d

Module for infer quant avg pool 2d.

<a id="finn.transformation.qonnx.infer_quant_avg_pool_2d.AvgPoolAndTruncToQuantAvgPool"></a>

## AvgPoolAndTruncToQuantAvgPool Objects

```python
class AvgPoolAndTruncToQuantAvgPool(Transformation)
```

Convert a section of nodes of the pattern:
AveragePool -> Mul (scalar) -> Trunc
To the FINN op: QuantAvgPool2d.

<a id="finn.transformation.qonnx.infer_quant_avg_pool_2d.AvgPoolAndTruncToQuantAvgPool.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, Literal[False]]
```

Apply transformation.

<a id="finn.transformation.qonnx.infer_quant_avg_pool_2d.AvgPoolAndTruncv1ToQuantAvgPool"></a>

## AvgPoolAndTruncv1ToQuantAvgPool Objects

```python
class AvgPoolAndTruncv1ToQuantAvgPool(Transformation)
```

Convert a section of nodes of the pattern:
AveragePool -> Mul (scalar) -> Trunc (v1)
To the FINN op: Div -> QuantAvgPool2d -> Mul.

<a id="finn.transformation.qonnx.infer_quant_avg_pool_2d.AvgPoolAndTruncv1ToQuantAvgPool.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation.

<a id="finn.transformation.qonnx.infer_quant_avg_pool_2d.AvgPoolAndTruncv2ToQuantAvgPool"></a>

## AvgPoolAndTruncv2ToQuantAvgPool Objects

```python
class AvgPoolAndTruncv2ToQuantAvgPool(Transformation)
```

Convert a section of nodes of the pattern:
AveragePool -> Trunc (v2)
To the FINN op: Div -> QuantAvgPool2d -> Mul.

<a id="finn.transformation.qonnx.infer_quant_avg_pool_2d.AvgPoolAndTruncv2ToQuantAvgPool.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation.

<a id="finn.transformation.qonnx.qonnx_activation_handlers"></a>

---

## finn.transformation.qonnx.qonnx\_activation\_handlers

Handlers converting QONNX quantized activations into FINN MultiThreshold nodes.

<a id="finn.transformation.qonnx.qonnx_activation_handlers.QuantActBaseHandler"></a>

## QuantActBaseHandler Objects

```python
class QuantActBaseHandler(ABC)
```

Convert a quantized activation from the QONNX dialect to the FINN ONNX dialect.

**Arguments**:

- `model` (`class: `qonnx.core.modelwrapper.ModelWrapper``): The model on which this handler should operate.
- `quant_node`: The Quant node which a given handler should replace.
- `quant_node_index` (``int``): The index of the Quant node in the given model.

<a id="finn.transformation.qonnx.qonnx_activation_handlers.QuantActBaseHandler.__init__"></a>

#### \_\_init\_\_

```python
def __init__(model: ModelWrapper, quant_node: NodeProto,
             quant_node_index: int) -> None
```

Initialize the handler for one Quant node in the given model.

<a id="finn.transformation.qonnx.qonnx_activation_handlers.QuantActBaseHandler.valid_predecessor_op_types"></a>

#### valid\_predecessor\_op\_types

```python
@classmethod
def valid_predecessor_op_types(cls) -> list[str | None]
```

Return the op types the preceding node is allowed to have.

Specific to this type of activation. ``None`` means the Quant node may
also be the first node in the graph, i.e. have no predecessor at all.

<a id="finn.transformation.qonnx.qonnx_activation_handlers.QuantActBaseHandler.calculate_node_parameters"></a>

#### calculate\_node\_parameters

```python
def calculate_node_parameters() -> dict
```

Calculate all parameters required for replacing the QONNX style activation
with a FINN style one.

<a id="finn.transformation.qonnx.qonnx_activation_handlers.QuantActBaseHandler.replace_quant_node"></a>

#### replace\_quant\_node

```python
def replace_quant_node() -> ModelWrapper
```

Replace the given QONNX style activation with a FINN style one.

<a id="finn.transformation.qonnx.qonnx_activation_handlers.QuantReluHandler"></a>

## QuantReluHandler Objects

```python
class QuantReluHandler(QuantActBaseHandler)
```

Class for converting a quantized relu operation expressed in the QONNX
dialect to the FINN ONNX dialect.

<a id="finn.transformation.qonnx.qonnx_activation_handlers.QuantReluHandler.valid_predecessor_op_types"></a>

#### valid\_predecessor\_op\_types

```python
@classmethod
def valid_predecessor_op_types(cls) -> list[str | None]
```

Return the activation op types (Relu, Selu) allowed before the Quant node.

<a id="finn.transformation.qonnx.qonnx_activation_handlers.QuantIdentityHandler"></a>

## QuantIdentityHandler Objects

```python
class QuantIdentityHandler(QuantActBaseHandler)
```

Class for converting a quantized identity operation expressed in the QONNX
dialect to the FINN ONNX dialect.
This handler also takes care of quantized HardTanh activations, because
these are equivalent to quantized identity activations.

<a id="finn.transformation.qonnx.qonnx_activation_handlers.QuantIdentityHandler.valid_predecessor_op_types"></a>

#### valid\_predecessor\_op\_types

```python
@classmethod
def valid_predecessor_op_types(cls) -> list[str | None]
```

Return the op types allowed before the Quant node (affine ops, DebugMarker or none).

<a id="finn.transformation.qonnx.convert_qonnx_to_finn"></a>

---

## finn.transformation.qonnx.quant\_act\_to\_multithreshold

Module for quant act to multithreshold.

<a id="finn.transformation.qonnx.quant_act_to_multithreshold.default_filter_function_generator"></a>

#### default\_filter\_function\_generator

```python
def default_filter_function_generator(
    max_multithreshold_bit_width: int = 8
) -> Callable[[ModelWrapper, NodeProto], bool]
```

Generate the default filter function for the
ConvertQuantActToMultiThreshold transformation. Per default the returned
function disables the conversion of Quant nodes which have a bit width above 8 bit.

This function generator can be used as a template to write custom
filter functions.

<a id="finn.transformation.qonnx.quant_act_to_multithreshold.ConvertQuantActToMultiThreshold"></a>

## ConvertQuantActToMultiThreshold Objects

```python
class ConvertQuantActToMultiThreshold(Transformation)
```

Converts Quant nodes in the activation path to MultiThreshold nodes.

The optional keyword argument `filter_function`
presents a way to control which Quant and BipolarQuant nodes in the activation path
are converted to MultiThreshold nodes. A warning will be emitted when a Quant node
is not converted to a MultiThreshold node.

**Arguments**:

- `filter_function`: Each candidate Quant and BinaryQant node is first evaluated
by this function. If the function returns False,
then the node is not converted to a MultiTrheshold node.
The function is given the model and candidate node as parameters.
Per default a filter function is inserted, which disables the conversion of
Quant nodes, which have a bit width of larger than 8.
Defaults to: default_filter_function_generator(max_multithreshold_bit_width=8)

<a id="finn.transformation.qonnx.quant_act_to_multithreshold.ConvertQuantActToMultiThreshold.__init__"></a>

#### \_\_init\_\_

```python
def __init__(
    filter_function: Callable[[ModelWrapper, NodeProto], bool] | None = None
) -> None
```

Initialize instance.

<a id="finn.transformation.qonnx.quant_act_to_multithreshold.ConvertQuantActToMultiThreshold.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation.

<a id="finn.transformation.qonnx.give_unique_node_names_recursive"></a>

---

## finn.transformation.squeeze

Transformation to squeeze tensors by removing dimensions of size 1.

<a id="finn.transformation.squeeze.Squeeze"></a>

## Squeeze Objects

```python
class Squeeze(Transformation)
```

Squeezes, i.e., removes, dimensions of size 1
Note: Use this transformation with great care, it currently serves only the
purpose of turning the not well-supported 3d data layouts encountered in
transformer models with batch dimension of size 1 into 2d data layouts where
the sequence dimension is treated as a batch dimension. Everything else is
not tested, it might break the model or simply lack support for certain node
op-types.

<a id="finn.transformation.squeeze.Squeeze.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply squeeze transformation to remove size-1 dimensions.

<a id="finn.transformation.qonnx"></a>

---

## finn.transformation.streamline

Collection of default streamlining transformations.

<a id="finn.transformation.streamline.Streamline"></a>

## Streamline Objects

```python
class Streamline(Transformation)
```

Apply the streamlining transform, see arXiv:1709.04060.

<a id="finn.transformation.streamline.Streamline.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Collect and apply the default list of streamlining transformations.

<a id="finn.transformation.streamline.absorb"></a>

---

## finn.transformation.streamline.absorb

Streamline transformations that absorb or reorder simple ops.

<a id="finn.transformation.streamline.absorb.AbsorbScalarBiasIntoMultiThreshold"></a>

## AbsorbScalarBiasIntoMultiThreshold Objects

```python
class AbsorbScalarBiasIntoMultiThreshold(Transformation)
```

Absorb a scalar bias following a MultiThreshold (as a downstream Add)
back into the MultiThreshold's out_bias and re-evaluate the output
datatype.

Unlike the historical sign-bias-only version, this absorbs any scalar
bias irrespective of signedness. Because the hardware carries out_bias as
an additive term, absorbing a (large positive) bias can widen the output
datatype. To keep this from inflating the downstream datapath, absorption
is only performed when the resulting output bitwidth does not grow by more
than ``max_bitwidth_increase`` bits (default 0, i.e. only absorb when the
output width stays the same or shrinks). Set a larger value to explicitly
allow trading a wider output type for one fewer elementwise Add node.

<a id="finn.transformation.streamline.absorb.AbsorbScalarBiasIntoMultiThreshold.__init__"></a>

#### \_\_init\_\_

```python
def __init__(max_bitwidth_increase: int = 0) -> None
```

Initialize instance.

<a id="finn.transformation.streamline.absorb.AbsorbScalarBiasIntoMultiThreshold.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Absorb scalar bias into MultiThreshold when possible.

<a id="finn.transformation.streamline.absorb.AbsorbSignBiasIntoMultiThreshold"></a>

## AbsorbSignBiasIntoMultiThreshold Objects

```python
class AbsorbSignBiasIntoMultiThreshold(AbsorbScalarBiasIntoMultiThreshold)
```

Deprecated alias for :class:`AbsorbScalarBiasIntoMultiThreshold`.

The transformation was renamed because it no longer only absorbs sign
bias but any scalar bias. This alias is kept for backwards compatibility
and will be removed in a future release.

<a id="finn.transformation.streamline.absorb.AbsorbSignBiasIntoMultiThreshold.__init__"></a>

#### \_\_init\_\_

```python
def __init__(max_bitwidth_increase: int = 0) -> None
```

Initialize instance and emit a deprecation warning.

<a id="finn.transformation.streamline.absorb.AbsorbAddIntoMultiThreshold"></a>

## AbsorbAddIntoMultiThreshold Objects

```python
class AbsorbAddIntoMultiThreshold(Transformation)
```

Absorb preceding Add ops into MultiThreshold by updating the threshold
values. Only scalar/1D add vectors can be absorbed.

<a id="finn.transformation.streamline.absorb.AbsorbAddIntoMultiThreshold.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Absorb Add nodes into MultiThreshold thresholds.

<a id="finn.transformation.streamline.absorb.AbsorbMulIntoMultiThreshold"></a>

## AbsorbMulIntoMultiThreshold Objects

```python
class AbsorbMulIntoMultiThreshold(Transformation)
```

Absorb preceding Mul ops into MultiThreshold by updating the threshold
values. Only *positive* scalar/1D mul vectors can be absorbed.

<a id="finn.transformation.streamline.absorb.AbsorbMulIntoMultiThreshold.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Absorb Mul nodes into MultiThreshold thresholds when allowed.

<a id="finn.transformation.streamline.absorb.FactorOutMulSignMagnitude"></a>

## FactorOutMulSignMagnitude Objects

```python
class FactorOutMulSignMagnitude(Transformation)
```

Split multiply-by-constant nodes into two multiply-by-constant nodes,
where the first node is a bipolar vector (of signs) and the second is a
vector of magnitudes.

<a id="finn.transformation.streamline.absorb.FactorOutMulSignMagnitude.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Factor signed muls into sign and magnitude stages.

<a id="finn.transformation.streamline.absorb.Absorb1BitMulIntoMatMul"></a>

## Absorb1BitMulIntoMatMul Objects

```python
class Absorb1BitMulIntoMatMul(Transformation)
```

Absorb bipolar or binary multiplications into the preceding matrix
multiply.

<a id="finn.transformation.streamline.absorb.Absorb1BitMulIntoMatMul.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Absorb 1-bit muls into MatMul weights where valid.

<a id="finn.transformation.streamline.absorb.Absorb1BitMulIntoConv"></a>

## Absorb1BitMulIntoConv Objects

```python
class Absorb1BitMulIntoConv(Transformation)
```

Absorb bipolar or binary multiplications into the preceding convolution.

<a id="finn.transformation.streamline.absorb.Absorb1BitMulIntoConv.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Absorb 1-bit muls into Conv weights where valid.

<a id="finn.transformation.streamline.absorb.AbsorbTransposeIntoMultiThreshold"></a>

## AbsorbTransposeIntoMultiThreshold Objects

```python
class AbsorbTransposeIntoMultiThreshold(Transformation)
```

For (NCHWTranspose -> MultiThreshold) move Transpose past MultiThreshold
and set its data_layout mode to NHWC.

<a id="finn.transformation.streamline.absorb.AbsorbTransposeIntoMultiThreshold.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Absorb Transpose into MultiThreshold when applicable.

<a id="finn.transformation.streamline.absorb.AbsorbTransposeIntoFlatten"></a>

## AbsorbTransposeIntoFlatten Objects

```python
class AbsorbTransposeIntoFlatten(Transformation)
```

Absorb transpose node into succeeding flatten node, if H=W=1 and the first
dimension stays the same. Can also be applied if flatten is implemented implicitly
by a reshape node with shape [1, -1] and the first input dimension is 1.

<a id="finn.transformation.streamline.absorb.AbsorbTransposeIntoFlatten.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Absorb Transpose into Flatten or equivalent Reshape.

<a id="finn.transformation.streamline.absorb.AbsorbScalarMulAddIntoTopK"></a>

## AbsorbScalarMulAddIntoTopK Objects

```python
class AbsorbScalarMulAddIntoTopK(Transformation)
```

Remove mul/add node prior to topk node if the op is scalar. Note that
the TopK output probabilities will change, but the indices won't.

<a id="finn.transformation.streamline.absorb.AbsorbScalarMulAddIntoTopK.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Remove scalar mul/add nodes before TopK when safe.

<a id="finn.transformation.streamline.absorb.AbsorbConsecutiveTransposes"></a>

## AbsorbConsecutiveTransposes Objects

```python
class AbsorbConsecutiveTransposes(Transformation)
```

Remove (Transpose -> Transpose) patterns when the input and output
of the pattern have the same layout.

<a id="finn.transformation.streamline.absorb.AbsorbConsecutiveTransposes.are_opposite_permutations"></a>

#### are\_opposite\_permutations

```python
def are_opposite_permutations(perms1: list[int], perms2: list[int]) -> bool
```

Return True if two permutations are inverses.

<a id="finn.transformation.streamline.absorb.AbsorbConsecutiveTransposes.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Remove consecutive Transpose pairs that cancel.

<a id="finn.transformation.streamline.absorb.AbsorbTransposeIntoResize"></a>

## AbsorbTransposeIntoResize Objects

```python
class AbsorbTransposeIntoResize(Transformation)
```

For (NCHWTranspose -> Resize) move Transpose past Resize and
change the Resize node's attributes accordingly.

<a id="finn.transformation.streamline.absorb.AbsorbTransposeIntoResize.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Move Transpose past Resize and adjust scales if needed.

<a id="finn.transformation.streamline.sign_to_thres"></a>

---

## finn.transformation.streamline.collapse\_repeated

Module for collapsing repeated operations.

<a id="finn.transformation.streamline.collapse_repeated.CollapseRepeatedOp"></a>

## CollapseRepeatedOp Objects

```python
class CollapseRepeatedOp(Transformation)
```

Collapse repeated consecutive operations with constant parameters into
a single operation. make_collapsed_param_fxn must take two tensors and
return a tensor which gives the equivalent result using a single op.

<a id="finn.transformation.streamline.collapse_repeated.CollapseRepeatedOp.__init__"></a>

#### \_\_init\_\_

```python
def __init__(
    op_name: str,
    make_collapsed_param_fxn: Callable[[npt.NDArray[Any], npt.NDArray[Any]],
                                       npt.NDArray[Any]]
) -> None
```

Initialize instance.

<a id="finn.transformation.streamline.collapse_repeated.CollapseRepeatedOp.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation.

<a id="finn.transformation.streamline.collapse_repeated.CollapseRepeatedAdd"></a>

## CollapseRepeatedAdd Objects

```python
class CollapseRepeatedAdd(CollapseRepeatedOp)
```

Collapse repeated adder node into a single operation.

<a id="finn.transformation.streamline.collapse_repeated.CollapseRepeatedAdd.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Initialize instance.

<a id="finn.transformation.streamline.collapse_repeated.CollapseRepeatedMul"></a>

## CollapseRepeatedMul Objects

```python
class CollapseRepeatedMul(CollapseRepeatedOp)
```

Collapse repeated multiplier node into a single operation.

<a id="finn.transformation.streamline.collapse_repeated.CollapseRepeatedMul.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Initialize instance.

<a id="finn.transformation.streamline.collapse_repeated.CollapseRepeatedTranspose"></a>

## CollapseRepeatedTranspose Objects

```python
class CollapseRepeatedTranspose(Transformation)
```

Transformation for collapsing repeated Transpose operations.

<a id="finn.transformation.streamline.collapse_repeated.CollapseRepeatedTranspose.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation.

<a id="finn.transformation.fpgadataflow.externalize_params"></a>

---

## finn.transformation.streamline.extract\_multithreshold\_scale\_bias

Transformation extracting MultiThreshold output scale and bias into separate nodes.

<a id="finn.transformation.streamline.extract_multithreshold_scale_bias.ExtractMultiThresholdScaleBias"></a>

## ExtractMultiThresholdScaleBias Objects

```python
class ExtractMultiThresholdScaleBias(Transformation)
```

Extract MultiThreshold out_scale and out_bias into separate nodes.

The attributes are reset to 1.0 and 0.0 respectively.

<a id="finn.transformation.streamline.extract_multithreshold_scale_bias.ExtractMultiThresholdScaleBias.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Initialize instance.

<a id="finn.transformation.streamline.extract_multithreshold_scale_bias.ExtractMultiThresholdScaleBias.apply"></a>

#### apply

```python
def apply(model: "ModelWrapper") -> tuple["ModelWrapper", bool]
```

Move non-trivial out_scale/out_bias of MultiThreshold nodes into Mul/Add nodes.

<a id="finn.transformation.streamline.reorder"></a>

---

## finn.transformation.streamline.extract\_norm\_scale\_bias

Module for extracting norm scale bias.

<a id="finn.transformation.streamline.extract_norm_scale_bias.ExtractNormScaleBias"></a>

## ExtractNormScaleBias Objects

```python
class ExtractNormScaleBias(Transformation)
```

Extract LayerNormalization scale and bias into separate nodes
and set initializers to 1 or 0 respectively.

<a id="finn.transformation.streamline.extract_norm_scale_bias.ExtractNormScaleBias.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Initialize instance.

<a id="finn.transformation.streamline.extract_norm_scale_bias.ExtractNormScaleBias.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation.

<a id="finn.transformation.streamline.remove"></a>

---

## finn.transformation.streamline.remove

Module to remove identity operations.

<a id="finn.transformation.streamline.remove.RemoveIdentityReshape"></a>

## RemoveIdentityReshape Objects

```python
class RemoveIdentityReshape(Transformation)
```

Transformation to remove Identity Reshape operations.

<a id="finn.transformation.streamline.remove.RemoveIdentityReshape.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation.

<a id="finn.transformation.streamline.remove.RemoveIdentityTranspose"></a>

## RemoveIdentityTranspose Objects

```python
class RemoveIdentityTranspose(Transformation)
```

Transformation to remove Identity Transpose operations.

<a id="finn.transformation.streamline.remove.RemoveIdentityTranspose.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation.

<a id="finn.transformation.streamline.extract_multithreshold_scale_bias"></a>

---

## finn.transformation.streamline.reorder

Graph-reordering transformations used by FINN streamline passes.

<a id="finn.transformation.streamline.reorder.MoveAddPastMul"></a>

## MoveAddPastMul Objects

```python
class MoveAddPastMul(Transformation)
```

Move add operations past multiply operations on linear segments of the graph.
The aim is to have them next to each other such that they can be collapsed into
a single add.

<a id="finn.transformation.streamline.reorder.MoveAddPastMul.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply Add/Mul reordering where safe.

<a id="finn.transformation.streamline.reorder.MoveScalarMulPastMatMul"></a>

## MoveScalarMulPastMatMul Objects

```python
class MoveScalarMulPastMatMul(Transformation)
```

Move scalar mul operations past matmul operations. We want to have muls
next to each other such that they can be collapsed into a single mul.

<a id="finn.transformation.streamline.reorder.MoveScalarMulPastMatMul.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply scalar Mul/MatMul reordering where possible.

<a id="finn.transformation.streamline.reorder.MoveScalarAddPastMatMul"></a>

## MoveScalarAddPastMatMul Objects

```python
class MoveScalarAddPastMatMul(Transformation)
```

Move scalar add operations past matmul operations. We want to have adds
next to each other such that they can be collapsed into a single add.

<a id="finn.transformation.streamline.reorder.MoveScalarAddPastMatMul.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply scalar Add/MatMul reordering where possible.

<a id="finn.transformation.streamline.reorder.MoveAddPastConv"></a>

## MoveAddPastConv Objects

```python
class MoveAddPastConv(Transformation)
```

Move scalar and channelwise add operations past conv operations. We want to have adds
next to each other such that they can be collapsed into a single add.

<a id="finn.transformation.streamline.reorder.MoveAddPastConv.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply Add/Conv reordering when padding permits.

<a id="finn.transformation.streamline.reorder.MoveScalarMulPastConv"></a>

## MoveScalarMulPastConv Objects

```python
class MoveScalarMulPastConv(Transformation)
```

Move scalar mul operations past conv operations. We want to have muls
next to each other such that they can be collapsed into a single mul.

<a id="finn.transformation.streamline.reorder.MoveScalarMulPastConv.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply scalar Mul/Conv reordering where possible.

<a id="finn.transformation.streamline.reorder.MoveScalarMulPastConvTranspose"></a>

## MoveScalarMulPastConvTranspose Objects

```python
class MoveScalarMulPastConvTranspose(Transformation)
```

Move scalar mul operations past ConvTranspose operations. We want to have muls
next to each other such that they can be collapsed into a single mul.

<a id="finn.transformation.streamline.reorder.MoveScalarMulPastConvTranspose.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply scalar Mul/ConvTranspose reordering where possible.

<a id="finn.transformation.streamline.reorder.MoveMulPastDWConv"></a>

## MoveMulPastDWConv Objects

```python
class MoveMulPastDWConv(Transformation)
```

Move channelwise mul operations past depthwise conv operations. We want to have muls
next to each other such that they can be collapsed into a single mul.

<a id="finn.transformation.streamline.reorder.MoveMulPastDWConv.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply channelwise Mul/depthwise Conv reordering.

<a id="finn.transformation.streamline.reorder.MoveMulPastMaxPool"></a>

## MoveMulPastMaxPool Objects

```python
class MoveMulPastMaxPool(Transformation)
```

Move non-negative scalar or channelwise mul operations past max pool operations.
We want to have muls next to each other such that they can be collapsed into a
single mul.

Handles both layouts: ``MaxPool`` (NCHW, channelwise parameter shaped ``(1, C, 1, 1)``)
and ``MaxPoolNHWC`` (NHWC, channelwise parameter shaped ``(1, 1, 1, C)``). The NHWC
case matters for graphs where a trained model leaves a genuinely per-channel scale in
front of the pool; with per-tensor scales the Mul is scalar and either layout works.

<a id="finn.transformation.streamline.reorder.MoveMulPastMaxPool.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply nonnegative Mul/MaxPool reordering when possible.

<a id="finn.transformation.streamline.reorder.MoveAddPastMaxPool"></a>

## MoveAddPastMaxPool Objects

```python
class MoveAddPastMaxPool(Transformation)
```

Move scalar or channelwise add operations past max pool operations.

Valid because a max pool takes the maximum over a spatial window within one channel,
and a per-channel bias is constant across that window::

    max(x + b) == max(x) + b

so the two commute. This mirrors :class:`MoveMulPastMaxPool` (which additionally has
to reject negative scales, since those turn a max into a min - an additive bias has no
such restriction).

Motivation: a trained network can leave a per-channel scale *and* bias in front of a
pool. Moving only the Mul still leaves the Add, and the pool input stays float, so the
pool cannot be mapped to hardware. Both have to move for the following MultiThreshold
to absorb them.

Handles ``MaxPool`` (NCHW, bias ``(1, C, 1, 1)``) and ``MaxPoolNHWC``
(NHWC, bias ``(1, 1, 1, C)``).

<a id="finn.transformation.streamline.reorder.MoveAddPastMaxPool.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply Add/MaxPool reordering when possible.

<a id="finn.transformation.streamline.reorder.MoveLinearPastEltwiseAdd"></a>

## MoveLinearPastEltwiseAdd Objects

```python
class MoveLinearPastEltwiseAdd(Transformation)
```

Move linear operations (mul, add) past elementwise add operations where possible.
Specifically,matches and transforms the following patterns:
(x*C) + (y*C) -> (x + y) * C
(x+A) + (y+B) -> (x + y) + (A + B)
where x and y are dynamic inputs, A, B, C are constant tensors (in general).

<a id="finn.transformation.streamline.reorder.MoveLinearPastEltwiseAdd.move_node"></a>

#### move\_node

```python
def move_node(graph: GraphProto, n: NodeProto, prod0: NodeProto,
              prod1: NodeProto, node_ind: int) -> None
```

Rewire the matched linear/eltwise add pattern in-place.

<a id="finn.transformation.streamline.reorder.MoveLinearPastEltwiseAdd.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply linear operation reordering past elementwise Add.

<a id="finn.transformation.streamline.reorder.MoveScalarLinearPastInvariants"></a>

## MoveScalarLinearPastInvariants Objects

```python
class MoveScalarLinearPastInvariants(Transformation)
```

Move scalar linear operations (mul, add) past functions which are invariant
to them. Specifically, matches and transforms the following patterns:
f(x*C) -> f(x) * C
f(x+C) -> f(x) + C
where x is a dynamic input, C is a constant tensor.
Known f which obey this property are: Reshape, Flatten, Transpose,
GlobalAveragePool.

<a id="finn.transformation.streamline.reorder.MoveScalarLinearPastInvariants.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply scalar linear reordering past invariant ops.

<a id="finn.transformation.streamline.reorder.MakeMaxPoolNHWC"></a>

## MakeMaxPoolNHWC Objects

```python
class MakeMaxPoolNHWC(Transformation)
```

Convert (MaxPool, NHWCTranspose) into (NHWCTranspose, MaxPoolNHWC)
and (NCHWTranspose, MaxPool) into (MaxPoolNHWC, NCHWTranspose).

<a id="finn.transformation.streamline.reorder.MakeMaxPoolNHWC.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply MaxPool/NHWC transpose reordering patterns.

<a id="finn.transformation.streamline.reorder.MakeScaleResizeNHWC"></a>

## MakeScaleResizeNHWC Objects

```python
class MakeScaleResizeNHWC(Transformation)
```

Converts the inputs and outputs for all scales Resize and Upsample nodes
from NCHW to NHWC.

<a id="finn.transformation.streamline.reorder.MakeScaleResizeNHWC.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply NHWC conversions for Resize/Upsample scale inputs.

<a id="finn.transformation.streamline.reorder.MoveOpPastFork"></a>

## MoveOpPastFork Objects

```python
class MoveOpPastFork(Transformation)
```

Move node operations past graph forks. Used when a node before a fork
can be merged with nodes in the branches.

<a id="finn.transformation.streamline.reorder.MoveOpPastFork.__init__"></a>

#### \_\_init\_\_

```python
def __init__(op_name_list: list[str]) -> None
```

Configure which op types should be moved past forks.

<a id="finn.transformation.streamline.reorder.MoveOpPastFork.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply operation replication past fork nodes.

<a id="finn.transformation.streamline.reorder.MoveAddPastFork"></a>

## MoveAddPastFork Objects

```python
class MoveAddPastFork(MoveOpPastFork)
```

Move Add operations past fork nodes.

<a id="finn.transformation.streamline.reorder.MoveAddPastFork.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Configure the Add-only fork transformation.

<a id="finn.transformation.streamline.reorder.MoveMulPastFork"></a>

## MoveMulPastFork Objects

```python
class MoveMulPastFork(MoveOpPastFork)
```

Move Mul operations past fork nodes.

<a id="finn.transformation.streamline.reorder.MoveMulPastFork.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Configure the Mul-only fork transformation.

<a id="finn.transformation.streamline.reorder.MoveLinearPastFork"></a>

## MoveLinearPastFork Objects

```python
class MoveLinearPastFork(MoveOpPastFork)
```

Move Add/Mul operations past fork nodes.

<a id="finn.transformation.streamline.reorder.MoveLinearPastFork.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Configure the Add/Mul fork transformation.

<a id="finn.transformation.streamline.reorder.MoveTransposePastFork"></a>

## MoveTransposePastFork Objects

```python
class MoveTransposePastFork(MoveOpPastFork)
```

Move Transpose operations past fork nodes.

<a id="finn.transformation.streamline.reorder.MoveTransposePastFork.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Configure the Transpose fork transformation.

<a id="finn.transformation.streamline.reorder.permute_shape"></a>

#### permute\_shape

```python
def permute_shape(shape: Sequence[int],
                  perm: Sequence[int] | npt.NDArray[np.intp]) -> list[int]
```

Return shape permuted by the given index order.

<a id="finn.transformation.streamline.reorder.MoveScalarLinearPastSplit"></a>

## MoveScalarLinearPastSplit Objects

```python
class MoveScalarLinearPastSplit(Transformation)
```

Move scalar Mul and Add nodes past channel split operation.

<a id="finn.transformation.streamline.reorder.MoveScalarLinearPastSplit.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Configure scalar linear ops to move past Split.

<a id="finn.transformation.streamline.reorder.MoveScalarLinearPastSplit.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply scalar linear reordering past Split nodes.

<a id="finn.transformation.streamline.reorder.MoveTransposePastSplit"></a>

## MoveTransposePastSplit Objects

```python
class MoveTransposePastSplit(Transformation)
```

Move Transpose operations past Split nodes.

<a id="finn.transformation.streamline.reorder.MoveTransposePastSplit.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Configure transpose moves past Split.

<a id="finn.transformation.streamline.reorder.MoveTransposePastSplit.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply Transpose/Split reordering where safe.

<a id="finn.transformation.streamline.reorder.MoveMaxPoolPastMultiThreshold"></a>

## MoveMaxPoolPastMultiThreshold Objects

```python
class MoveMaxPoolPastMultiThreshold(Transformation)
```

Move MaxPool nodes past MultiThreshold nodes on linear segments of the graph.

<a id="finn.transformation.streamline.reorder.MoveMaxPoolPastMultiThreshold.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply MaxPool/MultiThreshold reordering on linear segments.

<a id="finn.transformation.streamline.reorder.MoveFlattenPastTopK"></a>

## MoveFlattenPastTopK Objects

```python
class MoveFlattenPastTopK(Transformation)
```

Move flatten node past a succeeding topk node, if the "axis" attribute in topk
is set to -1 and the data layout before the flatten is NHWC with H=W=1.

<a id="finn.transformation.streamline.reorder.MoveFlattenPastTopK.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply Flatten/TopK reordering for NHWC H=W=1 cases.

<a id="finn.transformation.streamline.reorder.MoveFlattenPastAffine"></a>

## MoveFlattenPastAffine Objects

```python
class MoveFlattenPastAffine(Transformation)
```

Moves a node that implements a (1, -1) reshape past a MatMul, Mul or Add node.

<a id="finn.transformation.streamline.reorder.MoveFlattenPastAffine.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply Flatten reordering past MatMul/Mul/Add ops.

<a id="finn.transformation.streamline.reorder.MoveTransposePastScalarMul"></a>

## MoveTransposePastScalarMul Objects

```python
class MoveTransposePastScalarMul(Transformation)
```

Moves a Transpose node past a scalar Mul node.

<a id="finn.transformation.streamline.reorder.MoveTransposePastScalarMul.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply Transpose/scalar Mul reordering where possible.

<a id="finn.transformation.streamline.reorder.MoveIdenticalOpPastJoinOp"></a>

## MoveIdenticalOpPastJoinOp Objects

```python
class MoveIdenticalOpPastJoinOp(Transformation)
```

Move multiple identical operations on different branches past the common join node.
It assumes the shape to be preserved by the join op in the default move_node() method.

<a id="finn.transformation.streamline.reorder.MoveIdenticalOpPastJoinOp.__init__"></a>

#### \_\_init\_\_

```python
def __init__(identical_op_list: list[str], join_node_list: list[str]) -> None
```

Configure identical ops and join op types to target.

<a id="finn.transformation.streamline.reorder.MoveIdenticalOpPastJoinOp.move_node"></a>

#### move\_node

```python
def move_node(model: ModelWrapper, n: NodeProto,
              producers: list[NodeProto]) -> bool
```

Move the matched producers past the join node.

Override for op-specific rewiring.

**Returns**:

- `bool` - whether moving the node was successful

<a id="finn.transformation.streamline.reorder.MoveIdenticalOpPastJoinOp.are_producers_identical"></a>

#### are\_producers\_identical

```python
def are_producers_identical(model: ModelWrapper,
                            producers: list[NodeProto]) -> bool
```

Check that all producers share the same op_type.

Override for additional checks.

<a id="finn.transformation.streamline.reorder.MoveIdenticalOpPastJoinOp.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply identical-op movement past join nodes.

<a id="finn.transformation.streamline.reorder.MoveTransposePastJoinAdd"></a>

## MoveTransposePastJoinAdd Objects

```python
class MoveTransposePastJoinAdd(MoveIdenticalOpPastJoinOp)
```

Move identical Transpose ops past Add joins.

<a id="finn.transformation.streamline.reorder.MoveTransposePastJoinAdd.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Configure Transpose/Add join reordering.

<a id="finn.transformation.streamline.reorder.MoveTransposePastJoinAdd.are_producers_identical"></a>

#### are\_producers\_identical

```python
def are_producers_identical(model: ModelWrapper,
                            producers: list[NodeProto]) -> bool
```

Return True when all producer permutations match.

<a id="finn.transformation.streamline.reorder.MoveTransposePastJoinMul"></a>

## MoveTransposePastJoinMul Objects

```python
class MoveTransposePastJoinMul(MoveIdenticalOpPastJoinOp)
```

Move identical Transpose ops past Mul joins.

<a id="finn.transformation.streamline.reorder.MoveTransposePastJoinMul.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Configure Transpose/Mul join reordering.

<a id="finn.transformation.streamline.reorder.MoveTransposePastJoinMul.are_producers_identical"></a>

#### are\_producers\_identical

```python
def are_producers_identical(model: ModelWrapper,
                            producers: list[NodeProto]) -> bool
```

Return True when all producer permutations match.

<a id="finn.transformation.streamline.reorder.MoveMulPastJoinAdd"></a>

## MoveMulPastJoinAdd Objects

```python
class MoveMulPastJoinAdd(MoveIdenticalOpPastJoinOp)
```

Move identical Mul ops past Add joins.

<a id="finn.transformation.streamline.reorder.MoveMulPastJoinAdd.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Configure Mul/Add join reordering.

<a id="finn.transformation.streamline.reorder.MoveMulPastJoinAdd.are_producers_identical"></a>

#### are\_producers\_identical

```python
def are_producers_identical(model: ModelWrapper,
                            producers: list[NodeProto]) -> bool
```

Return True when all producer constants match.

<a id="finn.transformation.streamline.reorder.MoveMulPastJoinMul"></a>

## MoveMulPastJoinMul Objects

```python
class MoveMulPastJoinMul(MoveIdenticalOpPastJoinOp)
```

Move constant Mul ops past a join Mul node, folding their constants.

(x*A) * (y*B) -> (x*y) * (A*B). Unlike MoveMulPastJoinAdd, the two constants
need not be equal since they are combined into their product.

<a id="finn.transformation.streamline.reorder.MoveMulPastJoinMul.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Configure Mul/Mul join reordering.

<a id="finn.transformation.streamline.reorder.MoveMulPastJoinMul.are_producers_identical"></a>

#### are\_producers\_identical

```python
def are_producers_identical(model: ModelWrapper,
                            producers: list[NodeProto]) -> bool
```

Check that all producers are Mul nodes with constant second inputs.

<a id="finn.transformation.streamline.reorder.MoveMulPastJoinMul.move_node"></a>

#### move\_node

```python
def move_node(model: ModelWrapper, n: NodeProto,
              producers: list[NodeProto]) -> bool
```

Fold the producer constants into their product on the surviving producer.

Then use the base move_node to move it past the join node (and delete the rest).

<a id="finn.transformation.streamline.reorder.MoveAddPastJoinAdd"></a>

## MoveAddPastJoinAdd Objects

```python
class MoveAddPastJoinAdd(MoveIdenticalOpPastJoinOp)
```

Move Add ops past Add joins when constants exist.

<a id="finn.transformation.streamline.reorder.MoveAddPastJoinAdd.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Configure Add/Add join reordering.

<a id="finn.transformation.streamline.reorder.MoveAddPastJoinAdd.are_producers_identical"></a>

#### are\_producers\_identical

```python
def are_producers_identical(model: ModelWrapper,
                            producers: list[NodeProto]) -> bool
```

Return True when all producers have constant addends.

<a id="finn.transformation.streamline.reorder.MoveAddPastJoinAdd.move_node"></a>

#### move\_node

```python
def move_node(model: ModelWrapper, n: NodeProto,
              producers: list[NodeProto]) -> bool
```

Use the base move_node method to move the first producer past the join node.

The remaining producers are deleted.

<a id="finn.transformation.streamline.reorder.MoveTransposePastJoinConcat"></a>

## MoveTransposePastJoinConcat Objects

```python
class MoveTransposePastJoinConcat(MoveIdenticalOpPastJoinOp)
```

Move identical Transpose ops past Concat joins.

<a id="finn.transformation.streamline.reorder.MoveTransposePastJoinConcat.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Configure Transpose/Concat join reordering.

<a id="finn.transformation.streamline.reorder.MoveTransposePastJoinConcat.are_producers_identical"></a>

#### are\_producers\_identical

```python
def are_producers_identical(model: ModelWrapper,
                            producers: list[NodeProto]) -> bool
```

Return True when all producer permutations match.

<a id="finn.transformation.streamline.reorder.MoveTransposePastJoinConcat.move_node"></a>

#### move\_node

```python
def move_node(model: ModelWrapper, n: NodeProto,
              producers: list[NodeProto]) -> bool
```

Rewire Concat and Transpose nodes for the matched pattern.

<a id="finn.transformation.streamline.reorder.MoveAffinePastJoinConcat"></a>

## MoveAffinePastJoinConcat Objects

```python
class MoveAffinePastJoinConcat(MoveIdenticalOpPastJoinOp)
```

Applies to scalar linear or channelwise affine ops with the same parameter value.

<a id="finn.transformation.streamline.reorder.MoveAffinePastJoinConcat.__init__"></a>

#### \_\_init\_\_

```python
def __init__(linear_ops: list[str] | None = None) -> None
```

Configure affine ops that can be moved past Concat joins.

<a id="finn.transformation.streamline.reorder.MoveAffinePastJoinConcat.are_producers_identical_scalar_ops"></a>

#### are\_producers\_identical\_scalar\_ops

```python
def are_producers_identical_scalar_ops(model: ModelWrapper,
                                       producers: list[NodeProto]) -> bool
```

Return True when all scalar op parameters match.

<a id="finn.transformation.streamline.reorder.MoveAffinePastJoinConcat.are_producers_channelwise_ops"></a>

#### are\_producers\_channelwise\_ops

```python
def are_producers_channelwise_ops(channel_dim: int, model: ModelWrapper,
                                  producers: list[NodeProto]) -> bool
```

Return True when all producer params are channelwise compatible.

<a id="finn.transformation.streamline.reorder.MoveAffinePastJoinConcat.move_node"></a>

#### move\_node

```python
def move_node(model: ModelWrapper, n: NodeProto,
              producers: list[NodeProto]) -> bool
```

Rewire Concat and affine ops for the matched pattern.

<a id="finn.transformation.streamline.reorder.MoveMulPastJoinConcat"></a>

## MoveMulPastJoinConcat Objects

```python
class MoveMulPastJoinConcat(MoveAffinePastJoinConcat)
```

Move Mul ops past Concat joins when compatible.

<a id="finn.transformation.streamline.reorder.MoveMulPastJoinConcat.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Configure Mul/Concat join reordering.

<a id="finn.transformation.streamline.reorder.MoveAddPastJoinConcat"></a>

## MoveAddPastJoinConcat Objects

```python
class MoveAddPastJoinConcat(MoveAffinePastJoinConcat)
```

Move Add ops past Concat joins when compatible.

<a id="finn.transformation.streamline.reorder.MoveAddPastJoinConcat.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Configure Add/Concat join reordering.

<a id="finn.transformation.streamline.reorder.MoveSqueezePastMultiThreshold"></a>

## MoveSqueezePastMultiThreshold Objects

```python
class MoveSqueezePastMultiThreshold(Transformation)
```

Move Squeeze past MultiThreshold nodes on linear segments.

<a id="finn.transformation.streamline.reorder.MoveSqueezePastMultiThreshold.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply Squeeze/MultiThreshold reordering.

<a id="finn.transformation.streamline.reorder.MoveSqueezePastMatMul"></a>

## MoveSqueezePastMatMul Objects

```python
class MoveSqueezePastMatMul(Transformation)
```

Move Squeeze past MatMul nodes on linear segments.

<a id="finn.transformation.streamline.reorder.MoveSqueezePastMatMul.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply Squeeze/MatMul reordering.

<a id="finn.transformation.streamline.reorder.MoveTransposePastEltwise"></a>

## MoveTransposePastEltwise Objects

```python
class MoveTransposePastEltwise(Transformation)
```

Move Transpose past elementwise Add/Mul when possible.

<a id="finn.transformation.streamline.reorder.MoveTransposePastEltwise.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply Transpose/elementwise reordering.

<a id="finn.transformation.streamline.reorder.MoveAddPastMatMul"></a>

## MoveAddPastMatMul Objects

```python
class MoveAddPastMatMul(Transformation)
```

Move elementwise Add past MatMul when inputs are constant.

<a id="finn.transformation.streamline.reorder.MoveAddPastMatMul.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply Add/MatMul reordering for constant addends.

<a id="finn.transformation.streamline.reorder.MoveConstMulPastJoinMul"></a>

## MoveConstMulPastJoinMul Objects

```python
class MoveConstMulPastJoinMul(Transformation)
```

Move constant Mul past a joining Mul when possible.

<a id="finn.transformation.streamline.reorder.MoveConstMulPastJoinMul.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply constant Mul/JoinMul reordering.

<a id="finn.transformation.streamline.reorder.MoveMulPastAdd"></a>

## MoveMulPastAdd Objects

```python
class MoveMulPastAdd(Transformation)
```

Move elementwise Mul past Add when constants allow.

<a id="finn.transformation.streamline.reorder.MoveMulPastAdd.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply Mul/Add reordering for constant inputs.

<a id="finn.transformation.streamline.reorder.MoveScalarLinearPastFork"></a>

## MoveScalarLinearPastFork Objects

```python
class MoveScalarLinearPastFork(Transformation)
```

Move scalar linear ops past fork nodes.

<a id="finn.transformation.streamline.reorder.MoveScalarLinearPastFork.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply scalar linear replication across forks.

<a id="finn.transformation.streamline.reorder.MoveChannelwiseLinearPastFork"></a>

## MoveChannelwiseLinearPastFork Objects

```python
class MoveChannelwiseLinearPastFork(Transformation)
```

Move channelwise linear ops past fork nodes.

<a id="finn.transformation.streamline.reorder.MoveChannelwiseLinearPastFork.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply channelwise linear replication across forks.

<a id="finn.transformation.streamline.reorder.MoveScalesPastIm2Col"></a>

## MoveScalesPastIm2Col Objects

```python
class MoveScalesPastIm2Col(Transformation)
```

Move scalar scales past Im2Col/Col2Im/Pad when safe.

<a id="finn.transformation.streamline.reorder.MoveScalesPastIm2Col.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply scalar scale reordering past Im2Col/Col2Im/Pad.

<a id="finn.transformation.streamline.collapse_repeated"></a>

---

## finn.transformation.streamline.round\_thresholds

Rounding and clipping of thresholds to integer representations.

<a id="finn.transformation.streamline.round_thresholds.RoundAndClipThresholds"></a>

## RoundAndClipThresholds Objects

```python
class RoundAndClipThresholds(Transformation)
```

For MultiThreshold, Thresholding, MVAU, and VVAU nodes operating on integer inp/accumulators,
round up (ceil) threshold values to the nearest integer and clip to valid range.
Type-casts thresholds (back) to the float32 container type (this is separate from the
quantization annotation). Runs InferDataTypes() afterward to propagate any changes to the
quantization data types.

<a id="finn.transformation.streamline.round_thresholds.RoundAndClipThresholds.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply the rounding and clipping to all thresholds in the model.

<a id="finn.transformation.streamline.extract_norm_scale_bias"></a>

---

## finn.transformation.streamline.sign\_to\_thres

Module for sign to thres.

<a id="finn.transformation.streamline.sign_to_thres.ConvertSignToThres"></a>

## ConvertSignToThres Objects

```python
class ConvertSignToThres(Transformation)
```

Convert Sign node instances to MultiThreshold with threshold at 0.

<a id="finn.transformation.streamline.sign_to_thres.ConvertSignToThres.apply"></a>

#### apply

```python
def apply(model: ModelWrapper) -> tuple[ModelWrapper, bool]
```

Apply transformation.

<a id="finn.transformation.streamline.streamline_plus"></a>

---

## finn.transformation.streamline.streamline\_plus

Exhaustive composition of ONNX graph streamlining transformations.

<a id="finn.transformation.streamline.streamline_plus.StreamlinePlus"></a>

#### StreamlinePlus

```python
def StreamlinePlus() -> ComposedTransformation
```

Compose the exhaustive FINN+ streamlining transformation.

Returns a :class:`ComposedTransformation` that applies the standard and
residual-topology streamlining passes until the graph stops changing.

<a id="finn.transformation.streamline.round_thresholds"></a>

---

## finn.transformation.util

Utility functions for graph transformations and node type checking.

<a id="finn.transformation.util.is_threshold"></a>

#### is\_threshold

```python
def is_threshold(node: NodeProto) -> bool
```

Check if node is a MultiThreshold operator.

<a id="finn.transformation.util.is_attention"></a>

#### is\_attention

```python
def is_attention(node: NodeProto) -> bool
```

Check if node is an Attention operator.

<a id="finn.transformation.util.is_join_matmul"></a>

#### is\_join\_matmul

```python
def is_join_matmul(node: NodeProto, model: ModelWrapper) -> bool
```

Check if node is a join (two input) matrix multiplication.

<a id="finn.transformation.util.is_matmul"></a>

#### is\_matmul

```python
def is_matmul(node: NodeProto | None) -> bool
```

Check if node is a MatMul operator.

<a id="finn.transformation.util.is_softmax"></a>

#### is\_softmax

```python
def is_softmax(node: NodeProto | None) -> bool
```

Check if node is a Softmax operator.

<a id="finn.transformation.util.is_mul"></a>

#### is\_mul

```python
def is_mul(node: NodeProto | None) -> bool
```

Check if node is an element-wise Mul.

<a id="finn.transformation.util.is_add"></a>

#### is\_add

```python
def is_add(node: NodeProto | None) -> bool
```

Check if node is an element-wise Add.

<a id="finn.transformation.util.is_end"></a>

#### is\_end

```python
def is_end(node: NodeProto, model: ModelWrapper) -> bool
```

Check if node is an end node.

<a id="finn.transformation.util.is_scalar"></a>

#### is\_scalar

```python
def is_scalar(tensor: npt.NDArray[Any] | None) -> bool
```

Check whether tensor is a scalar, i.e., whether all dimensions are 1.

<a id="finn.transformation.util.all_upstream_to_matmul"></a>

#### all\_upstream\_to\_matmul

```python
def all_upstream_to_matmul(
        node: NodeProto,
        model: ModelWrapper) -> Iterator[list[NodeProto] | None]
```

Get all upstream nodes to matrix multiplication.

<a id="finn.transformation.util.op_types"></a>

#### op\_types

```python
def op_types(nodes: Sequence[NodeProto | None]) -> list[str]
```

Project a list of ONNX graph nodes to the string representation of the operator types.

<a id="finn.transformation.util.is_reshape"></a>

#### is\_reshape

```python
def is_reshape(node: NodeProto) -> bool
```

Check if node is a reshape operator.

<a id="finn.transformation.util.is_transpose"></a>

#### is\_transpose

```python
def is_transpose(node: NodeProto) -> bool
```

Check if node is a transpose operator.

<a id="finn.transformation.util.is_reshape_transpose"></a>

#### is\_reshape\_transpose

```python
def is_reshape_transpose(node: NodeProto, model: ModelWrapper) -> bool
```

Check if node is reshape followed by transpose.

<a id="finn.transformation.util.is_transpose_reshape"></a>

#### is\_transpose\_reshape

```python
def is_transpose_reshape(node: NodeProto, model: ModelWrapper) -> bool
```

Check if node is transpose followed by reshape.

<a id="finn.transformation.util.group_inputs_by_category"></a>

#### group\_inputs\_by\_category

```python
def group_inputs_by_category(
        node: NodeProto, model: ModelWrapper) -> tuple[list[str], list[str]]
```

Group inputs by categories, i.e., groups dynamic inputs first, followed by
initializers. Keep order of inputs in each category.

<a id="finn.transformation.squeeze"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*