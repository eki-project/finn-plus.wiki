This page contains the complete API reference for all modules in the `finn.custom_op` package.

## Table of Contents

- [finn.custom\_op.fpgadataflow.addstreams](#finncustom_opfpgadataflowaddstreams)
- [finn.custom\_op.fpgadataflow.attention\_heads](#finncustom_opfpgadataflowattention_heads)
- [finn.custom\_op.fpgadataflow.channelwise\_op](#finncustom_opfpgadataflowchannelwise_op)
- [finn.custom\_op.fpgadataflow.concat](#finncustom_opfpgadataflowconcat)
- [finn.custom\_op.fpgadataflow.convolutioninputgenerator](#finncustom_opfpgadataflowconvolutioninputgenerator)
- [finn.custom\_op.fpgadataflow.crop](#finncustom_opfpgadataflowcrop)
- [finn.custom\_op.fpgadataflow.duplicatestreams](#finncustom_opfpgadataflowduplicatestreams)
- [finn.custom\_op.fpgadataflow.elementwise\_binary](#finncustom_opfpgadataflowelementwise_binary)
- [finn.custom\_op.fpgadataflow.fmpadding](#finncustom_opfpgadataflowfmpadding)
- [finn.custom\_op.fpgadataflow.fmpadding\_pixel](#finncustom_opfpgadataflowfmpadding_pixel)
- [finn.custom\_op.fpgadataflow.globalaccpool](#finncustom_opfpgadataflowglobalaccpool)
- [finn.custom\_op.fpgadataflow.hls.addstreams\_hls](#finncustom_opfpgadataflowhlsaddstreams_hls)
- [finn.custom\_op.fpgadataflow.hls.attention\_hls](#finncustom_opfpgadataflowhlsattention_hls)
- [finn.custom\_op.fpgadataflow.hls.channelwise\_op\_hls](#finncustom_opfpgadataflowhlschannelwise_op_hls)
- [finn.custom\_op.fpgadataflow.hls.checksum\_hls](#finncustom_opfpgadataflowhlschecksum_hls)
- [finn.custom\_op.fpgadataflow.hls.concat\_hls](#finncustom_opfpgadataflowhlsconcat_hls)
- [finn.custom\_op.fpgadataflow.hls.duplicatestreams\_hls](#finncustom_opfpgadataflowhlsduplicatestreams_hls)
- [finn.custom\_op.fpgadataflow.hls.elementwise\_binary\_hls](#finncustom_opfpgadataflowhlselementwise_binary_hls)
- [finn.custom\_op.fpgadataflow.hls.globalaccpool\_hls](#finncustom_opfpgadataflowhlsglobalaccpool_hls)
- [finn.custom\_op.fpgadataflow.hls.hwsoftmax\_hls](#finncustom_opfpgadataflowhlshwsoftmax_hls)
- [finn.custom\_op.fpgadataflow.hls.iodma\_hls](#finncustom_opfpgadataflowhlsiodma_hls)
- [finn.custom\_op.fpgadataflow.hls.labelselect\_hls](#finncustom_opfpgadataflowhlslabelselect_hls)
- [finn.custom\_op.fpgadataflow.hls.layernorm\_hls](#finncustom_opfpgadataflowhlslayernorm_hls)
- [finn.custom\_op.fpgadataflow.hls.lookup\_hls](#finncustom_opfpgadataflowhlslookup_hls)
- [finn.custom\_op.fpgadataflow.hls.matrixvectoractivation\_hls](#finncustom_opfpgadataflowhlsmatrixvectoractivation_hls)
- [finn.custom\_op.fpgadataflow.hls.outer\_shuffle\_hls](#finncustom_opfpgadataflowhlsouter_shuffle_hls)
- [finn.custom\_op.fpgadataflow.hls.pool\_hls](#finncustom_opfpgadataflowhlspool_hls)
- [finn.custom\_op.fpgadataflow.hls.split\_hls](#finncustom_opfpgadataflowhlssplit_hls)
- [finn.custom\_op.fpgadataflow.hls.squeeze\_hls](#finncustom_opfpgadataflowhlssqueeze_hls)
- [finn.custom\_op.fpgadataflow.hls.streamingdatawidthconverter\_hls](#finncustom_opfpgadataflowhlsstreamingdatawidthconverter_hls)
- [finn.custom\_op.fpgadataflow.hls.streamingeltwise\_hls](#finncustom_opfpgadataflowhlsstreamingeltwise_hls)
- [finn.custom\_op.fpgadataflow.hls.streamingfifo\_hls](#finncustom_opfpgadataflowhlsstreamingfifo_hls)
- [finn.custom\_op.fpgadataflow.hls.thresholding\_hls](#finncustom_opfpgadataflowhlsthresholding_hls)
- [finn.custom\_op.fpgadataflow.hls.tlastmarker\_hls](#finncustom_opfpgadataflowhlstlastmarker_hls)
- [finn.custom\_op.fpgadataflow.hls.unsqueeze\_hls](#finncustom_opfpgadataflowhlsunsqueeze_hls)
- [finn.custom\_op.fpgadataflow.hls.upsampler\_hls](#finncustom_opfpgadataflowhlsupsampler_hls)
- [finn.custom\_op.fpgadataflow.hls.vectorvectoractivation\_hls](#finncustom_opfpgadataflowhlsvectorvectoractivation_hls)
- [finn.custom\_op.fpgadataflow.hlsbackend](#finncustom_opfpgadataflowhlsbackend)
- [finn.custom\_op.fpgadataflow.hwcustomop](#finncustom_opfpgadataflowhwcustomop)
- [finn.custom\_op.fpgadataflow.hwsoftmax](#finncustom_opfpgadataflowhwsoftmax)
- [finn.custom\_op.fpgadataflow.inner\_shuffle](#finncustom_opfpgadataflowinner_shuffle)
- [finn.custom\_op.fpgadataflow.labelselect](#finncustom_opfpgadataflowlabelselect)
- [finn.custom\_op.fpgadataflow.layernorm](#finncustom_opfpgadataflowlayernorm)
- [finn.custom\_op.fpgadataflow.lookup](#finncustom_opfpgadataflowlookup)
- [finn.custom\_op.fpgadataflow.matrixvectoractivation](#finncustom_opfpgadataflowmatrixvectoractivation)
- [finn.custom\_op.fpgadataflow.outer\_shuffle](#finncustom_opfpgadataflowouter_shuffle)
- [finn.custom\_op.fpgadataflow.pool](#finncustom_opfpgadataflowpool)
- [finn.custom\_op.fpgadataflow.reshape](#finncustom_opfpgadataflowreshape)
- [finn.custom\_op.fpgadataflow.rtl](#finncustom_opfpgadataflowrtl)
- [finn.custom\_op.fpgadataflow.rtl.convolutioninputgenerator\_rtl](#finncustom_opfpgadataflowrtlconvolutioninputgenerator_rtl)
- [finn.custom\_op.fpgadataflow.rtl.fmpadding\_rtl](#finncustom_opfpgadataflowrtlfmpadding_rtl)
- [finn.custom\_op.fpgadataflow.rtl.inner\_shuffle\_rtl](#finncustom_opfpgadataflowrtlinner_shuffle_rtl)
- [finn.custom\_op.fpgadataflow.rtl.layernorm\_rtl](#finncustom_opfpgadataflowrtllayernorm_rtl)
- [finn.custom\_op.fpgadataflow.rtl.matrixvectoractivation\_rtl](#finncustom_opfpgadataflowrtlmatrixvectoractivation_rtl)
- [finn.custom\_op.fpgadataflow.rtl.reshape\_rtl](#finncustom_opfpgadataflowrtlreshape_rtl)
- [finn.custom\_op.fpgadataflow.rtl.streamingdatawidthconverter\_rtl](#finncustom_opfpgadataflowrtlstreamingdatawidthconverter_rtl)
- [finn.custom\_op.fpgadataflow.rtl.thresholding\_rtl](#finncustom_opfpgadataflowrtlthresholding_rtl)
- [finn.custom\_op.fpgadataflow.rtl.vectorvectoractivation\_rtl](#finncustom_opfpgadataflowrtlvectorvectoractivation_rtl)
- [finn.custom\_op.fpgadataflow.rtlbackend](#finncustom_opfpgadataflowrtlbackend)
- [finn.custom\_op.fpgadataflow.shuffle](#finncustom_opfpgadataflowshuffle)
- [finn.custom\_op.fpgadataflow.split](#finncustom_opfpgadataflowsplit)
- [finn.custom\_op.fpgadataflow.squeeze](#finncustom_opfpgadataflowsqueeze)
- [finn.custom\_op.fpgadataflow.streamingdataflowpartition](#finncustom_opfpgadataflowstreamingdataflowpartition)
- [finn.custom\_op.fpgadataflow.streamingdatawidthconverter](#finncustom_opfpgadataflowstreamingdatawidthconverter)
- [finn.custom\_op.fpgadataflow.streamingeltwise](#finncustom_opfpgadataflowstreamingeltwise)
- [finn.custom\_op.fpgadataflow.streamingfifo](#finncustom_opfpgadataflowstreamingfifo)
- [finn.custom\_op.fpgadataflow.thresholding](#finncustom_opfpgadataflowthresholding)
- [finn.custom\_op.fpgadataflow.unsqueeze](#finncustom_opfpgadataflowunsqueeze)
- [finn.custom\_op.fpgadataflow.upsampler](#finncustom_opfpgadataflowupsampler)
- [finn.custom\_op.fpgadataflow.vectorvectoractivation](#finncustom_opfpgadataflowvectorvectoractivation)

---

## finn.custom\_op.fpgadataflow.addstreams

<a id="finn.custom_op.fpgadataflow.addstreams.AddStreams"></a>

## AddStreams Objects

```python
class AddStreams(HWCustomOp)
```

Abstraction layer for HW implementation of AddStreams.

<a id="finn.custom_op.fpgadataflow.addstreams.AddStreams.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.addstreams.AddStreams.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.addstreams.AddStreams.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Returns input stream width.

<a id="finn.custom_op.fpgadataflow.addstreams.AddStreams.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Returns output stream width.

<a id="finn.custom_op.fpgadataflow.layernorm"></a>

---

## finn.custom\_op.fpgadataflow.attention\_heads

Multi-head attention split and merge operators.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads"></a>

## SplitMultiHeads Objects

```python
class SplitMultiHeads(HWCustomOp)
```

Split input tensor into multiple attention heads.

This operator splits the input tensor after input projections to create
separate attention heads for multi-head attention mechanisms. The output
can be either packed as a single tensor or split into multiple output tensors.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize the SplitMultiHeads operator.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Get node attribute types for the SplitMultiHeads operator.

Defines the attributes that must be present on this node, including
the number of attention heads, packing mode, data type, and other
configuration parameters inherited from the parent HWCustomOp class.

**Returns**:

- `dict` - Dictionary mapping attribute names to their type specifications

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.heads"></a>

#### heads

```python
@property
def heads()
```

Get number of attention heads.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.packed"></a>

#### packed

```python
@property
def packed()
```

Get packed attribute.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.dtype"></a>

#### dtype

```python
@property
def dtype()
```

Get data type attribute.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.num_elems"></a>

#### num\_elems

```python
@property
def num_elems()
```

Get number of elements attribute.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.num_inputs"></a>

#### num\_inputs

```python
@property
def num_inputs()
```

Get number of inputs attribute.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model: ModelWrapper)
```

Make an operation compatible with the output shape for shape inference
Note: Propagates shape forward, i.e., never asks for the shape of the output,
even if it seems easier.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper)
```

Infer the datatype of the node output.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Verify node attribute/input/output correctness.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Get input data type.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Get output data type.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Get normal input shape.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Get normal output shape.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Get folded input shape.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Get folded output shape.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Get input stream width.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Get output stream width.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values()
```

Get the number of expected output values, i.e. how many times read()
could/should be called on any output stream of this operator

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Derive the expected cycles of the operator given the folding configuration.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads"></a>

## MergeMultiHeads Objects

```python
class MergeMultiHeads(HWCustomOp)
```

Merging of attention heads (before output projections) custom operator.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize the operator.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Define attributes which must be present on this node

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.heads"></a>

#### heads

```python
@property
def heads()
```

Get number of attention heads.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.packed"></a>

#### packed

```python
@property
def packed()
```

Get packed attribute.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.dtype"></a>

#### dtype

```python
@property
def dtype()
```

Get data type.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.num_elems"></a>

#### num\_elems

```python
@property
def num_elems()
```

Get number of elements.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.num_inputs"></a>

#### num\_inputs

```python
@property
def num_inputs()
```

Get number of inputs.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.squeezed"></a>

#### squeezed

```python
@property
def squeezed()
```

Get squeezed attribute.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model: ModelWrapper)
```

Makes an operation compatible with the output shape for shape inference
Note: Propagates shape forward, i.e., never asks for the shape of the
output, even if it seems easier.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper)
```

Infer the datatype of the node output.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Executes multi-head slicing in simulation (either python c++ or rtl sim).

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Verify node attribute/input/output correctness.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Get input data type.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Get output data type.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Get normal input shape.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Get normal output shape.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Get folded input shape.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Get folded output shape.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Get input stream width.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Get output stream width.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values()
```

Gets the number of expected output values, i.e. how many times read()
could/should be called on any output stream of this operator.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Derive the expected cycles of the operator given the folding configuration.

<a id="finn.custom_op.fpgadataflow.lookup"></a>

---

## finn.custom\_op.fpgadataflow.channelwise\_op

<a id="finn.custom_op.fpgadataflow.channelwise_op.get_smallest_possible"></a>

#### get\_smallest\_possible

```python
def get_smallest_possible(vals)
```

Returns smallest (fewest bits) possible DataType that can represent
value. Prefers unsigned integers where possible.

<a id="finn.custom_op.fpgadataflow.channelwise_op.ChannelwiseOp"></a>

## ChannelwiseOp Objects

```python
class ChannelwiseOp(HWCustomOp)
```

Abstraction layer for HW implementation of ChannelwiseOp.

<a id="finn.custom_op.fpgadataflow.channelwise_op.ChannelwiseOp.calc_tmem"></a>

#### calc\_tmem

```python
def calc_tmem()
```

Calculates and returns TMEM, the depth of the memory used
to store the channelwise op parameters.

<a id="finn.custom_op.fpgadataflow.channelwise_op.ChannelwiseOp.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.channelwise_op.ChannelwiseOp.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.thresholding"></a>

---

## finn.custom\_op.fpgadataflow.concat

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat"></a>

## StreamingConcat Objects

```python
class StreamingConcat(HWCustomOp)
```

Abstraction layer for HW implementation of Concat.
Only supports concatenating along the last (channel) axis.

<a id="finn.custom_op.fpgadataflow.upsampler"></a>

---

## finn.custom\_op.fpgadataflow.convolutioninputgenerator

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator"></a>

## ConvolutionInputGenerator Objects

```python
class ConvolutionInputGenerator(HWCustomOp)
```

Abstraction layer for HW implementation of ConvolutionInputGenerator

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Returns stream width, input and output stream width are equal for
the sliding window function

<a id="finn.custom_op.fpgadataflow.streamingdataflowpartition"></a>

---

## finn.custom\_op.fpgadataflow.crop

<a id="finn.custom_op.fpgadataflow.crop.Crop"></a>

## Crop Objects

```python
class Crop(HWCustomOp)
```

Abstraction layer for Crop layers.

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl"></a>

---

## finn.custom\_op.fpgadataflow.duplicatestreams

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams"></a>

## DuplicateStreams Objects

```python
class DuplicateStreams(HWCustomOp)
```

Abstraction layer for HW implementation of DuplicateStreams

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Returns input stream width.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Returns output stream width.

<a id="finn.custom_op.fpgadataflow.unsqueeze"></a>

---

## finn.custom\_op.fpgadataflow.elementwise\_binary

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation"></a>

## ElementwiseBinaryOperation Objects

```python
class ElementwiseBinaryOperation(HWCustomOp)
```

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.calc_wmem"></a>

#### calc\_wmem

```python
def calc_wmem()
```

Calculates and returns WMEM.

<a id="finn.custom_op.fpgadataflow.streamingfifo"></a>

---

## finn.custom\_op.fpgadataflow.fmpadding

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding"></a>

## FMPadding Objects

```python
class FMPadding(HWCustomOp)
```

Abstraction layer for HW impplementation of FMPadding.
Pads input image by given amount.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_padded_odim"></a>

#### get\_padded\_odim

```python
def get_padded_odim()
```

Return the padded spatial size of the output.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output. (Same as input datatype)

<a id="finn.custom_op.fpgadataflow.hlsbackend"></a>

---

## finn.custom\_op.fpgadataflow.fmpadding\_pixel

<a id="finn.custom_op.fpgadataflow.fmpadding_pixel.FMPadding_Pixel"></a>

## FMPadding\_Pixel Objects

```python
class FMPadding_Pixel(HWCustomOp)
```

<a id="finn.custom_op.fpgadataflow.fmpadding_pixel.FMPadding_Pixel.get_padded_odim"></a>

#### get\_padded\_odim

```python
def get_padded_odim()
```

Return the padded spatial size of the output.

<a id="finn.custom_op.fpgadataflow.fmpadding_pixel.FMPadding_Pixel.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.fmpadding_pixel.FMPadding_Pixel.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output. (Same as input datatype)

<a id="finn.custom_op.fpgadataflow.squeeze"></a>

---

## finn.custom\_op.fpgadataflow.globalaccpool

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool"></a>

## GlobalAccPool Objects

```python
class GlobalAccPool(HWCustomOp)
```

Abstraction layer for HW implementation of GlobalAccPool

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Returns input stream width.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Returns output stream width.

<a id="finn.custom_op.fpgadataflow.fmpadding"></a>

---

## finn.custom\_op.fpgadataflow.hls.addstreams\_hls

<a id="finn.custom_op.fpgadataflow.hls.addstreams_hls.AddStreams_hls"></a>

## AddStreams\_hls Objects

```python
class AddStreams_hls(AddStreams, HLSBackend)
```

Class that corresponds to finn-hlslib AddStreams_Batch function.

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.attention\_hls

HLS backend implementation of scaled dot-product attention operator.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls"></a>

## ScaledDotProductAttention\_hls Objects

```python
class ScaledDotProductAttention_hls(  # noqa: Class name does not follow
        # CapWords convention
        ScaledDotProductAttention,
        HLSBackend)
```

HLS Backend specialization of the Scaled Dot-product Attention Operator.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return node attributes matching the HLS operator.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w()
```

Return the maximum width of any ap_int used in this operator.

Calculates the maximum bit width required across all inputs, outputs,
and optional mask elements for use in determining the widest ap_int
type needed for HLS synthesis.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Generate list of C++ includes to be placed at the top of the generated code.

Adds necessary header files for the attention operator HLS implementation,
including FINN HLSLIB activation functions and the attention-specific
HLS implementation header.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.generate_params"></a>

#### generate\_params

```python
def generate_params(model: ModelWrapper, path)
```

Generate C++ parameters file including activation function thresholds.

Creates parameter files including activation function thresholds and
other configuration parameters needed for HLS synthesis. The code
generation directory is specified as an argument to work for both
RTL and C++ simulation modes.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.defines"></a>

#### defines

```python
def defines(var)
```

Generate C++ code of type alias, global constant and macro definitions.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data()
```

Generate C++ code for reading data from .npy for testing in C++ simulation.

Creates function calls for reading the input files (q, k, v, and optionally m)
into the input streams for C++ simulation testing.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl()
```

Generate C++ code for declaring all streams involved in C++ simulation for testing.

Declares input streams (query, key, value) and output streams, with optional
mask stream declaration if mask is provided as input.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Generate C++ code for calling the computation part of the operator.

Creates the main HLS computation call with proper RAM style directives
for thresholds and mask storage, along with necessary pragmas for
threshold arrays and storage binding.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm()
```

Generate C++ code for reading the output stream and converting back to numpy format.

Creates function calls for reading from the output stream into the output
file for testing in C++ simulation.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.save_as_npy"></a>

#### save\_as\_npy

```python
def save_as_npy()
```

Generate C++ code for saving the output of C++ simulation to a file in numpy format.

Note: This seems to be empty in ALL HLSCustomOps. Probably it was used
for something before, which is now integrated into dataoutstrm().

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Generate the head of the C++ function from which the IP block will be generated.

Creates the function signature describing the top level interface of the
attention operator for HLS synthesis (ipgen).

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Generate C++ pragmas to be inserted into the main function.

Creates HLS interface directives specifying how to create RTL ports for
the top-level function arguments in both C++ simulation and ipgen-blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Return the names of input and output interfaces grouped by protocol.

Collects interface names in a dictionary organized by protocol type
(clock, reset, AXI stream, etc.) for Verilog module generation.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.prepare_rtlsim"></a>

#### prepare\_rtlsim

```python
def prepare_rtlsim(behav=False)
```

Prepare for RTL simulation.

Currently there is no RTL simulation of the attention operator.
This attribute must be present anyway, but it is ok if it points
nowhere as long as execute_node does not try to execute the rtlsim.

<a id="finn.custom_op.fpgadataflow.hls.squeeze_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.channelwise\_op\_hls

<a id="finn.custom_op.fpgadataflow.hls.channelwise_op_hls.ChannelwiseOp_hls"></a>

## ChannelwiseOp\_hls Objects

```python
class ChannelwiseOp_hls(ChannelwiseOp, HLSBackend)
```

Class that corresponds to finn-hls Thresholding_Batch function.
It can implement a variety of channel-wise parametrized operations,
including Add, Mul and multi-thresholding.

<a id="finn.custom_op.fpgadataflow.hls.channelwise_op_hls.ChannelwiseOp_hls.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation()
```

Calculates BRAM cost if resource set to BRAM

<a id="finn.custom_op.fpgadataflow.hls.channelwise_op_hls.ChannelwiseOp_hls.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation()
```

Calculates LUT cost, taking memory resource type into account

<a id="finn.custom_op.fpgadataflow.hls.channelwise_op_hls.ChannelwiseOp_hls.get_template_param_values"></a>

#### get\_template\_param\_values

```python
def get_template_param_values()
```

Returns the template parameter values according to input, output and weight
data types.

<a id="finn.custom_op.fpgadataflow.hls.channelwise_op_hls.ChannelwiseOp_hls.get_hls_compatible_parameter_tensor"></a>

#### get\_hls\_compatible\_parameter\_tensor

```python
def get_hls_compatible_parameter_tensor(orig_param_vector)
```

Convert the original numpy weight matrix orig_weight_matrix into
a form suitable for passing to the hlslib call:
* ensure chn % PE == 0
* interleave rows between PEs
* reshape into (PE, TMEM) and return

<a id="finn.custom_op.fpgadataflow.hls.pool_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.checksum\_hls

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls"></a>

## CheckSum\_hls Objects

```python
class CheckSum_hls(HWCustomOp, HLSBackend)
```

Class that corresponds to custom_hls checksum function.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.concat\_hls

<a id="finn.custom_op.fpgadataflow.hls.concat_hls.StreamingConcat_hls"></a>

## StreamingConcat\_hls Objects

```python
class StreamingConcat_hls(StreamingConcat, HLSBackend)
```

Streaming concatenation node with dynamically generated HLS.
Only supports concatenating along the last axis.

<a id="finn.custom_op.fpgadataflow.hls.fmpadding_pixel_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.duplicatestreams\_hls

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls"></a>

## DuplicateStreams\_hls Objects

```python
class DuplicateStreams_hls(DuplicateStreams, HLSBackend)
```

Class that corresponds to finn-hlslib function of the same name.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.elementwise\_binary\_hls

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls"></a>

## ElementwiseBinaryOperation\_hls Objects

```python
class ElementwiseBinaryOperation_hls(  # CapWords convention
        ElementwiseBinaryOperation, HLSBackend)
```

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.code_generation_ipgen"></a>

#### code\_generation\_ipgen

```python
def code_generation_ipgen(model, fpgapart, clk)
```

Generates c++ code and tcl script for ip generation.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.globalaccpool\_hls

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls.GlobalAccPool_hls"></a>

## GlobalAccPool\_hls Objects

```python
class GlobalAccPool_hls(GlobalAccPool, HLSBackend)
```

Class that corresponds to finn-hlslib AccPool_Batch function.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.hwsoftmax\_hls

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls"></a>

## HWSoftmax\_hls Objects

```python
class HWSoftmax_hls(HWSoftmax, HLSBackend)
```

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.timeout_value"></a>

#### timeout\_value

```python
def timeout_value()
```

Set timeout value for HLS functions defined for one clock cycle

<a id="finn.custom_op.fpgadataflow.hls.unsqueeze_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.iodma\_hls

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls"></a>

## IODMA\_hls Objects

```python
class IODMA_hls(HWCustomOp, HLSBackend)
```

Class that corresponds to finn-hlslib DMA function(s).

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output. (Same as input datatype)

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w()
```

Return the maximum width of any ap_int used in this module.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.labelselect\_hls

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls"></a>

## LabelSelect\_hls Objects

```python
class LabelSelect_hls(LabelSelect, HLSBackend)
```

Class that corresponds to finn-hlslib LabelSelect_Batch function.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.layernorm\_hls

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls"></a>

## LayerNorm\_hls Objects

```python
class LayerNorm_hls(LayerNorm, HLSBackend)
```

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls.timeout_value"></a>

#### timeout\_value

```python
def timeout_value()
```

Set timeout value for HLS functions defined for one clock cycle

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.lookup\_hls

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls"></a>

## Lookup\_hls Objects

```python
class Lookup_hls(Lookup, HLSBackend)
```

Streaming elementwise HLS lookup, mapping indices to values.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.matrixvectoractivation\_hls

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls"></a>

## MVAU\_hls Objects

```python
class MVAU_hls(MVAU, HLSBackend)
```

Corresponds to finn-hlslib MatrixVectorActivation_Batch function.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation()
```

Calculates resource estimations for LUTs based on:
- FINN-R: An End-to-End Deep-Learning Framework for Fast
Exploration of Quantized Neural Networks
- M. Blott, T. B. Preusser, N. J. Fraser, G. Gambardella, K. O'Brien,
Y. Umuroglu, M. Leeser and K. Vissers
- 12. Sep 2018

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.code_generation_ipgen"></a>

#### code\_generation\_ipgen

```python
def code_generation_ipgen(model, fpgapart, clk)
```

Generates c++ code and tcl script for ip generation.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.get_template_param_values"></a>

#### get\_template\_param\_values

```python
def get_template_param_values()
```

Returns the template parameter values according to input, output and weight
data types.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.outer\_shuffle\_hls

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.auto_size_simd"></a>

#### auto\_size\_simd

```python
def auto_size_simd(I_dim: int, SIMD: int) -> Optional[int]
```

Return the smallest divisor d of I_dim such that d > SIMD.
if no such divisor exists, return None.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls"></a>

## OuterShuffle\_hls Objects

```python
class OuterShuffle_hls(OuterShuffle, HLSBackend)
```

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls.timeout_value"></a>

#### timeout\_value

```python
def timeout_value()
```

Set timeout value for HLS functions defined for one clock cycle

<a id="finn.custom_op.fpgadataflow.hls.replicate_stream_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.pool\_hls

<a id="finn.custom_op.fpgadataflow.hls.pool_hls.Pool_hls"></a>

## Pool\_hls Objects

```python
class Pool_hls(Pool, HLSBackend)
```

Class that corresponds to finn-hlslib Pool_batch function.
Requires ConvolutionInputGenerator(depthwise == 1) to format its input

Input shape (BatchSize,OutImgDim,OutImgDim,TotalKernelSize*Channels)
Output shape (BatchSize,OutImgDim,OutImgDim,Channels)

**Notes**:

  
  * The input shape was chosen to be compatible with im2col (only true when there
  is not folding).
  * The actual data layout produced by the hlslib kernels is different
  for depthwise ops.
  
  * depthwise SWG: (1, OFMDim, OFMDim, IFMChannels/PE, K, K, PE)
  
  Channels can be folded using PE (SIMD from the input perspective)

<a id="finn.custom_op.fpgadataflow.hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.split\_hls

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls"></a>

## StreamingSplit\_hls Objects

```python
class StreamingSplit_hls(StreamingSplit, HLSBackend)
```

Streaming split node with dynamically generated HLS.
Only supports splitting along the last axis.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.squeeze\_hls

HLS backend implementation of the Squeeze operator.

<a id="finn.custom_op.fpgadataflow.hls.squeeze_hls.Squeeze_hls"></a>

## Squeeze\_hls Objects

```python
@register_custom_op
class Squeeze_hls(Squeeze, HLSBackend)
```

HLS backend implementation of the Squeeze operator.

Removes single-dimension entries from the shape of a tensor using HLS synthesis.

<a id="finn.custom_op.fpgadataflow.hls.squeeze_hls.Squeeze_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return the dictionary of node attributes for the HLS Squeeze operator.

<a id="finn.custom_op.fpgadataflow.hls.squeeze_hls.Squeeze_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Generate list of C++ includes for the top of the generated code.

<a id="finn.custom_op.fpgadataflow.hls.squeeze_hls.Squeeze_hls.defines"></a>

#### defines

```python
def defines(var) -> None
```

Generate C++ code for type alias, global constant, and macro definitions.

<a id="finn.custom_op.fpgadataflow.hls.squeeze_hls.Squeeze_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph) -> None
```

Execute node via generic HLSBackend implementation (cppsim/rtlsim).

<a id="finn.custom_op.fpgadataflow.hls.squeeze_hls.Squeeze_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Generate C++ code for the computation part of the operator.

<a id="finn.custom_op.fpgadataflow.hls.squeeze_hls.Squeeze_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Generate the C++ function signature for the IP block generation.

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.streamingdatawidthconverter\_hls

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls"></a>

## StreamingDataWidthConverter\_hls Objects

```python
class StreamingDataWidthConverter_hls(StreamingDataWidthConverter, HLSBackend)
```

Class that corresponds to finn-hlslib StreamingDataWidthConverter_Batch
function.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.streamingeltwise\_hls

<a id="finn.custom_op.fpgadataflow.hls.streamingeltwise_hls.StreamingEltwise_hls"></a>

## StreamingEltwise\_hls Objects

```python
class StreamingEltwise_hls(StreamingEltwise, HLSBackend)
```

Class that corresponds to finn-hlslib StreamingEltwise function.

<a id="finn.custom_op.fpgadataflow.hls.split_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.streamingfifo\_hls

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls"></a>

## StreamingFIFO\_hls Objects

```python
class StreamingFIFO_hls(StreamingFIFO, HLSBackend)
```

HLS-based FIFO implementation. Currently only used as virtual FIFO for live FIFO-sizing.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.thresholding\_hls

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls"></a>

## Thresholding\_hls Objects

```python
class Thresholding_hls(Thresholding, HLSBackend)
```

Class that corresponds to finn-hls Thresholding_Batch function.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation()
```

Calculates BRAM cost if resource set to BRAM

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation()
```

Calculates LUT cost, taking memory resource type into account

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.code_generation_ipgen"></a>

#### code\_generation\_ipgen

```python
def code_generation_ipgen(model, fpgapart, clk)
```

Generates c++ code and tcl script for ip generation.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.get_template_param_values"></a>

#### get\_template\_param\_values

```python
def get_template_param_values()
```

Returns the template parameter values according to input, output and weight
data types.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.make_weight_file"></a>

#### make\_weight\_file

```python
def make_weight_file(weights, weight_file_mode, weight_file_name)
```

Produce a file containing given weights (thresholds) in appropriate
format for this layer. This file can be used for either synthesis or
run-time reconfig of weights.

**Arguments**:

  
  * weights : numpy array with weights to be put into the file
  * weight_file_mode : one of {hls_header, decoupled_verilog_dat,
  decoupled_runtime}
  * weight_file_name : filename for the weight file to be generated

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.ipgen_extra_directives"></a>

#### ipgen\_extra\_directives

```python
def ipgen_extra_directives()
```

Return a list of extra tcl directives for HLS synthesis.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.tlastmarker\_hls

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls"></a>

## TLastMarker\_hls Objects

```python
class TLastMarker_hls(HWCustomOp, HLSBackend)
```

Node that adds/removes AXI stream TLAST signals where needed. Its behavior
is transparent in node-by-node execution, only visible in IP-stitched rtlsim or
actual hardware.
This node  may be needed at the end of the network to signal a DMA write
(needed by the FINN PYNQ shell) or at the beginning to remove the end-of-burst
from DMA read.

<a id="finn.custom_op.fpgadataflow.hls.channelwise_op_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.unsqueeze\_hls

HLS backend implementation of the Unsqueeze operator.

<a id="finn.custom_op.fpgadataflow.hls.unsqueeze_hls.Unsqueeze_hls"></a>

## Unsqueeze\_hls Objects

```python
@register_custom_op
class Unsqueeze_hls(Unsqueeze, HLSBackend)
```

HLS backend implementation of the Unsqueeze operator.

Inserts single-dimension entries into the shape of a tensor using HLS synthesis.

<a id="finn.custom_op.fpgadataflow.hls.unsqueeze_hls.Unsqueeze_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return the dictionary of node attributes for the HLS Unsqueeze operator.

<a id="finn.custom_op.fpgadataflow.hls.unsqueeze_hls.Unsqueeze_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Generate list of C++ includes for the top of the generated code.

<a id="finn.custom_op.fpgadataflow.hls.unsqueeze_hls.Unsqueeze_hls.defines"></a>

#### defines

```python
def defines(var) -> None
```

Generate C++ code for type alias, global constant, and macro definitions.

<a id="finn.custom_op.fpgadataflow.hls.unsqueeze_hls.Unsqueeze_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph) -> None
```

Execute node via generic HLSBackend implementation (cppsim/rtlsim).

<a id="finn.custom_op.fpgadataflow.hls.unsqueeze_hls.Unsqueeze_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Generate C++ code for the computation part of the operator.

<a id="finn.custom_op.fpgadataflow.hls.unsqueeze_hls.Unsqueeze_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Generate the C++ function signature for the IP block generation.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.upsampler\_hls

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls.UpsampleNearestNeighbour_hls"></a>

## UpsampleNearestNeighbour\_hls Objects

```python
class UpsampleNearestNeighbour_hls(UpsampleNearestNeighbour, HLSBackend)
```

Corresponds to finn-hlslib UpsampleNearestNeighbour function.
Upsampling is done with the Nearest Neighbour algorithm.
The layer expects square feature maps for the in and output.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.vectorvectoractivation\_hls

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls"></a>

## VVAU\_hls Objects

```python
class VVAU_hls(VVAU, HLSBackend)
```

Corresponds to finn-hlslib Vector_Vector_Activate_Batch function

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation()
```

Calculates resource estimations for LUTs based on:
- FINN-R: An End-to-End Deep-Learning Framework for Fast
Exploration of Quantized Neural Networks
- M. Blott, T. B. Preusser, N. J. Fraser, G. Gambardella, K. O'Brien,
Y. Umuroglu, M. Leeser and K. Vissers
- 12. Sep 2018

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.code_generation_ipgen"></a>

#### code\_generation\_ipgen

```python
def code_generation_ipgen(model, fpgapart, clk)
```

Generates c++ code and tcl script for ip generation.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.get_template_param_values"></a>

#### get\_template\_param\_values

```python
def get_template_param_values()
```

Returns the template parameter values according to input, output and weight
data types.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls"></a>

---

## finn.custom\_op.fpgadataflow.hlsbackend

HLS backend implementation for FINN custom operations.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend"></a>

## HLSBackend Objects

```python
class HLSBackend(ABC)
```

HLSBackend class all custom ops that correspond to a finn-hlslib
function are using functionality of. Contains different functions every HLS
custom node should have. Some as abstract methods, these have to be filled
when writing a new HLS custom op node.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return dictionary of node attribute types and properties.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.get_all_verilog_paths"></a>

#### get\_all\_verilog\_paths

```python
def get_all_verilog_paths()
```

Return list of all folders containing Verilog code for this node.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.get_all_verilog_filenames"></a>

#### get\_all\_verilog\_filenames

```python
def get_all_verilog_filenames(abspath=False)
```

Return list of all Verilog files used for this node.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.prepare_rtlsim"></a>

#### prepare\_rtlsim

```python
def prepare_rtlsim(behav=False)
```

Creates a xsi emulation library for the RTL code generated
for this node, sets the rtlsim_so attribute to its path.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.code_generation_ipgen"></a>

#### code\_generation\_ipgen

```python
def code_generation_ipgen(model, fpgapart, clk)
```

Generate C++ code and TCL script for IP generation.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.ipgen_default_directives"></a>

#### ipgen\_default\_directives

```python
def ipgen_default_directives()
```

Return list of default HLS synthesis directives.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.ipgen_extra_directives"></a>

#### ipgen\_extra\_directives

```python
def ipgen_extra_directives()
```

Return a list of extra TCL directives for HLS synthesis.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.ipgen_singlenode_code"></a>

#### ipgen\_singlenode\_code

```python
def ipgen_singlenode_code()
```

Build the bash script for IP generation using the CallHLS utility.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.code_generation_cppsim"></a>

#### code\_generation\_cppsim

```python
def code_generation_cppsim(model)
```

Generate C++ code for simulation (cppsim).

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Construct and return the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.compile_singlenode_code"></a>

#### compile\_singlenode\_code

```python
def compile_singlenode_code()
```

Build bash script for compilation using CppBuilder and execute to produce executable.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.npy_to_dynamic_output"></a>

#### npy\_to\_dynamic\_output

```python
def npy_to_dynamic_output(context)
```

Read output.npy file generated from cppsim and place into context dictionary.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.exec_precompiled_singlenode_model"></a>

#### exec\_precompiled\_singlenode\_model

```python
def exec_precompiled_singlenode_model()
```

Execute precompiled executable.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.hls_sname"></a>

#### hls\_sname

```python
def hls_sname()
```

Get the naming convention used by Vitis HLS for stream signals
Example: the TDATA for a stream called "out" would be out_V_TDATA.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node in specified mode (cppsim or rtlsim).

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.global_includes"></a>

#### global\_includes

```python
@abstractmethod
def global_includes()
```

Function to set the global includes for c++ code that has to be generated
for cppsim or rtlsim, is member function of HLSBackend class but has to
be filled by every node.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.defines"></a>

#### defines

```python
@abstractmethod
def defines(var)
```

Function to set the define commands for c++ code that has to be generated
for cppsim or rtlsim, is member function of HLSBackend class but has to
be filled by every node.

var: makes it possible to reuse the function for different c++ code generation.
I.e. if set to "ipgen" in MatrixVectorActivation additional PRAGMA defines are
added.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data()
```

Generate commands for reading data from .npy file in C++.
Might need to be overwritten depending on CustomOp.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.strm_decl"></a>

#### strm\_decl

```python
def strm_decl()
```

Generate commands for stream declaration in C++.
Might need to be overwritten depending on CustomOp.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.docompute"></a>

#### docompute

```python
@abstractmethod
def docompute()
```

Function to generate the commands for the computational part of the
c++ code, is member function of HLSBackend class but has to be filled
by every node.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm()
```

Generate commands for reading out data from C++ and converting to npy format.
Might need to be overwritten depending on CustomOp.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.save_as_npy"></a>

#### save\_as\_npy

```python
def save_as_npy()
```

Generate commands for saving data in .npy file in C++.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.blackboxfunction"></a>

#### blackboxfunction

```python
@abstractmethod
def blackboxfunction()
```

Function to generate a blackbock function in c++ from which an IP block
will be generated, is member function of HLSBackend class but has to be filled
by every node.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Generate pragma commands in C++.
Might need to be overwritten depending on CustomOp.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w()
```

Return the maximum width of any ap_int used in this module. Used to set the
AP_INT_MAX_W definition for HLS.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.timeout_value"></a>

#### timeout\_value

```python
def timeout_value()
```

Set timeout value for HLS functions defined for one clock cycle.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.timeout_condition"></a>

#### timeout\_condition

```python
def timeout_condition()
```

Set timeout condition for HLS functions defined for one clock cycle.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.timeout_read_stream"></a>

#### timeout\_read\_stream

```python
def timeout_read_stream()
```

Set reading output stream procedure for HLS functions defined for one clock cycle.

<a id="finn.custom_op.fpgadataflow.concat"></a>

---

## finn.custom\_op.fpgadataflow.hwcustomop

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp"></a>

## HWCustomOp Objects

```python
class HWCustomOp(CustomOp)
```

HWCustomOp class all custom ops that can be implemented with either
HLS or RTL backend are based on. Contains different functions every fpgadataflow
custom node should have. Some as abstract methods, these have to be filled
when writing a new fpgadataflow custom op node.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_verilog_top_module_name"></a>

#### get\_verilog\_top\_module\_name

```python
def get_verilog_top_module_name()
```

Return the Verilog top module name for this node.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Return a dict of names of input and output interfaces.
The keys reflect the protocols each interface implements:
'clk', 'rst', 'm_axis', 's_axis', 'aximm', 'axilite'.
Values are lists of tuples (axis, aximm) or names (axilite):
'axis' tuples correspond to the list of node inputs in order,
each tuple is (interface_name, interface_width_bits).
axilite always assumed to be 32 bits and is not tuple (name only).
Each block must have at most one aximm and one axilite.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_rtlsim"></a>

#### get\_rtlsim

```python
def get_rtlsim()
```

Return a xsi wrapper for the emulation library
for this node.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.close_rtlsim"></a>

#### close\_rtlsim

```python
def close_rtlsim(sim)
```

Close and free up resources for rtlsim.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.node_res_estimation"></a>

#### node\_res\_estimation

```python
def node_res_estimation(fpgapart)
```

Returns summarized resource estimation of BRAMs and LUTs
of the node as a dictionary.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.bram_efficiency_estimation"></a>

#### bram\_efficiency\_estimation

```python
def bram_efficiency_estimation()
```

Function for BRAM efficiency estimation: actual parameter storage
needed divided by the allocated BRAM storage (from estimation)

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation()
```

Function for URAM efficiency estimation: actual parameter storage
needed divided by the allocated URAM storage (from estimation)

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation()
```

Function for BRAM resource estimation, is member function of
HWCustomOp class but has to be filled by every node

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation()
```

Function for UltraRAM resource estimation, is member function of
HWCustomOp class but has to be filled by every node

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation()
```

Function for LUT resource estimation, is member function of
HWCustomOp class but has to be filled by every node

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.dsp_estimation"></a>

#### dsp\_estimation

```python
def dsp_estimation(fpgapart)
```

Function for DSP resource estimation, is member function of
HWCustomOp class but has to be filled by every node

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Function for estimation of expected cycles for set folding,
is member function of HWCustomOp class but has to be filled
by every node

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_op_and_param_counts"></a>

#### get\_op\_and\_param\_counts

```python
def get_op_and_param_counts()
```

Return a dictionary with number of ops needed per inference for
this layer as well as parameter count (weights, thresholds, etc.).
Entries should be in the format:
{op_<optype> : <count>, param_<paramtype>: <count>}.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.reset_rtlsim"></a>

#### reset\_rtlsim

```python
def reset_rtlsim(sim)
```

Sets reset input in finnxsi to zero, toggles the clock and set it
back to one

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.rtlsim_multi_io"></a>

#### rtlsim\_multi\_io

```python
def rtlsim_multi_io(sim, io_dict, sname="_V")
```

Run rtlsim for this node, supports multiple i/o streams.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Can be implemented to verify that all attributes the node needs
are there and that particular attributes are set correctly. Can also
check if the number of inputs is equal to the expected number.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.generate_params"></a>

#### generate\_params

```python
def generate_params(model, path)
```

Function to generate parameters (i.e. weights and thresholds),
is member function of HWCustomOp class but has to be filled
by every node that needs to generate parameters.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values()
```

Function to get the number of expected output values,
is member function of HWCustomOp class but has to be filled
by every node.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_input_datatype"></a>

#### get\_input\_datatype

```python
@abstractmethod
def get_input_datatype(ind=0)
```

Returns FINN DataType of input stream ind.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_output_datatype"></a>

#### get\_output\_datatype

```python
@abstractmethod
def get_output_datatype(ind=0)
```

Returns FINN DataType of output stream ind.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
@abstractmethod
def get_normal_input_shape(ind=0)
```

Returns normal input shape if implemented.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
@abstractmethod
def get_normal_output_shape(ind=0)
```

Returns folded output shape if implemented.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
@abstractmethod
def get_folded_input_shape(ind=0)
```

Returns folded input shape (according to synapse folding), if implemented.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
@abstractmethod
def get_folded_output_shape(ind=0)
```

Returns folded output shape (according to neuron folding), if implemented.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_instream_width"></a>

#### get\_instream\_width

```python
@abstractmethod
def get_instream_width(ind=0)
```

Returns input stream width, if implemented.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_outstream_width"></a>

#### get\_outstream\_width

```python
@abstractmethod
def get_outstream_width(ind=0)
```

Returns output stream width, if implemented.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_instream_width_padded"></a>

#### get\_instream\_width\_padded

```python
def get_instream_width_padded(ind=0)
```

Returns input stream width padded to a multiple of 8. This is required
by the AXI Stream spec.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_outstream_width_padded"></a>

#### get\_outstream\_width\_padded

```python
def get_outstream_width_padded(ind=0)
```

Returns output stream width padded to a multiple of 8. This is required
by the AXI Stream spec.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.generate_hdl_memstream"></a>

#### generate\_hdl\_memstream

```python
def generate_hdl_memstream(fpgapart, pumped_memory=0)
```

Helper function to generate verilog code for memstream component.
Currently utilized by MVAU, VVAU and HLS Thresholding layer.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.derive_characteristic_fxns"></a>

#### derive\_characteristic\_fxns

```python
def derive_characteristic_fxns(period, override_rtlsim_dict=None)
```

Return the unconstrained characteristic functions for this node.

<a id="finn.custom_op.fpgadataflow.inner_shuffle"></a>

---

## finn.custom\_op.fpgadataflow.hwsoftmax

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax"></a>

## HWSoftmax Objects

```python
class HWSoftmax(HWCustomOp)
```

Abstraction layer for HW implementation of SoftMax layers.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator"></a>

---

## finn.custom\_op.fpgadataflow.inner\_shuffle

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle"></a>

## InnerShuffle Objects

```python
class InnerShuffle(HWCustomOp)
```

Abstraction layer for the Parallel 2D transpose.

<a id="finn.custom_op.fpgadataflow.reshape"></a>

---

## finn.custom\_op.fpgadataflow.labelselect

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect"></a>

## LabelSelect Objects

```python
class LabelSelect(HWCustomOp)
```

Abstraction layer for HW implementation of LabelSelect

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Returns input stream width.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Returns output stream width.

<a id="finn.custom_op.fpgadataflow.addstreams"></a>

---

## finn.custom\_op.fpgadataflow.layernorm

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm"></a>

## LayerNorm Objects

```python
class LayerNorm(HWCustomOp)
```

Abstraction layer for HW implementation of the LayerNorm layer.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation"></a>

---

## finn.custom\_op.fpgadataflow.lookup

<a id="finn.custom_op.fpgadataflow.lookup.Lookup"></a>

## Lookup Objects

```python
class Lookup(HWCustomOp)
```

Abstraction layer for HW implementation of streaming elementwise lookup,
mapping indices to values.

<a id="finn.custom_op.fpgadataflow.replicate_stream"></a>

---

## finn.custom\_op.fpgadataflow.matrixvectoractivation

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU"></a>

## MVAU Objects

```python
class MVAU(HWCustomOp)
```

Abstraction layer for HW implementation of MatrixVectorActivation layers.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_accumulator_datatype"></a>

#### get\_accumulator\_datatype

```python
def get_accumulator_datatype()
```

Returns FINN DataType of accumulator

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.calc_wmem"></a>

#### calc\_wmem

```python
def calc_wmem()
```

Calculates and returns WMEM.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.calc_tmem"></a>

#### calc\_tmem

```python
def calc_tmem()
```

Calculates and returns TMEM.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation()
```

Calculates resource estimation for BRAM based on:
- FINN-R: An End-to-End Deep-Learning Framework for Fast
Exploration of Quantized Neural Networks
- M. Blott, T. B. Preusser, N. J. Fraser, G. Gambardella, K. O'Brien,
Y. Umuroglu, M. Leeser and K. Vissers
- 12. Sep 2018

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation()
```

Function for URAM efficiency estimation: actual parameter storage
needed divided by the allocated URAM storage (from estimation)

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.minimize_accumulator_width"></a>

#### minimize\_accumulator\_width

```python
def minimize_accumulator_width(model)
```

Minimize the accumulator bit width according to the weight values,
input data types, and size of dot product

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model)
```

Minimize the bit width based on the values of the weights

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_hw_compatible_threshold_tensor"></a>

#### get\_hw\_compatible\_threshold\_tensor

```python
def get_hw_compatible_threshold_tensor(orig_thres_matrix)
```

Convert the original numpy weight matrix orig_weight_matrix into
a form suitable for passing to the hlslib call:
* ensure MH % PE == 0
* for bipolar weights&inputs, ensure thresholds are positive
* interleave rows between PEs
* reshape into (PE, TMEM, n_thres_steps) and return

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_hw_compatible_weight_tensor"></a>

#### get\_hw\_compatible\_weight\_tensor

```python
def get_hw_compatible_weight_tensor(orig_weight_matrix)
```

Convert the original numpy weight matrix orig_weight_matrix into
a form suitable for passing to the hlslib call:
* ensure MH % PE == 0 and MW % SIMD == 0
* for bipolar {-1,+1} weights, convert to binary {0, 1}
* interleave rows between PEs
* reshape into (1, PE, WMEM, SIMD) and return

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.make_weight_file"></a>

#### make\_weight\_file

```python
def make_weight_file(weights, weight_file_mode, weight_file_name)
```

Produce a file containing given weights in appropriate format for this
layer. This file can be used for either synthesis or run-time reconfig
of weights.

**Arguments**:

  
  * weights : numpy array with weights to be put into the file
  * weight_file_mode : one of {hls_header, decoupled_verilog_dat,
  decoupled_runtime}
  * weight_file_name : filename for the weight file to be generated

<a id="finn.custom_op.fpgadataflow.outer_shuffle"></a>

---

## finn.custom\_op.fpgadataflow.outer\_shuffle

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle"></a>

## OuterShuffle Objects

```python
class OuterShuffle(HWCustomOp)
```

Abstraction layer for HW OuterShuffle (rearrange and transpose) layers.
Only permutations that do not effect the inner most dimensions are feasible

<a id="finn.custom_op.fpgadataflow.attention"></a>

---

## finn.custom\_op.fpgadataflow.pool

<a id="finn.custom_op.fpgadataflow.pool.Pool"></a>

## Pool Objects

```python
class Pool(HWCustomOp)
```

Abstraction layer for HW implementation of Pool.
Requires ConvolutionInputGenerator(depthwise == 1) to format its input

Input shape (BatchSize,OutImgDim,OutImgDim,TotalKernelSize*Channels)
Output shape (BatchSize,OutImgDim,OutImgDim,Channels)

**Notes**:

  
  * The input shape was chosen to be compatible with im2col (only true when there
  is not folding).
  * The actual data layout produced by the hlslib kernels is different
  for depthwise ops.
  
  * depthwise SWG: (1, OFMDim, OFMDim, IFMChannels/PE, K, K, PE)
  
  Channels can be folded using PE (SIMD from the input perspective)

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.templates"></a>

---

## finn.custom\_op.fpgadataflow.reshape

Hardware operator corresponding to the standard ONNX Reshape.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape"></a>

## Reshape Objects

```python
@register_custom_op
class Reshape(HWCustomOp)
```

Reshape operator, essentially passthrough with different input/output shape.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Custom node attributes with their types and default values.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.inp_shape"></a>

#### inp\_shape

```python
@property
def inp_shape()
```

Input shape attribute.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.out_shape"></a>

#### out\_shape

```python
@property
def out_shape()
```

Output shape attribute.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.dtype"></a>

#### dtype

```python
@property
def dtype()
```

Datatype attribute as QONNX DataType.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.pe"></a>

#### pe

```python
@property
def pe()
```

Parallel elements in the last dimension of the output.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Datatype of the input tensor, same as the output.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Datatype of the output tensor, same as the input.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Regular input shape as seen by the ONNX standard.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Regular output shape as seen by the ONNX standard.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Shape of the folded (PE) input tensor

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Shape of the folded (PE) output tensor

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Widths of the input data stream of the input at index ind

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Widths of the output data stream of the output at index ind

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values()
```

Expected output values for the operation given the folding.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Expected cycles for the operation given the folding.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper)
```

Infers the datatype of the node output from the model graph.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute reshape operation (Python fallback).

<a id="finn.custom_op.fpgadataflow.duplicatestreams"></a>

---

## finn.custom\_op.fpgadataflow.rtl

RTLBackend specializations of HWCustomOps.

<a id="finn.custom_op.fpgadataflow.rtl.register_custom_op"></a>

#### register\_custom\_op

```python
def register_custom_op(cls)
```

Registers a class into the custom_op dictionary

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.convolutioninputgenerator\_rtl

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl"></a>

## ConvolutionInputGenerator\_rtl Objects

```python
class ConvolutionInputGenerator_rtl(ConvolutionInputGenerator, RTLBackend)
```

Class that corresponds to finn-rtllib swg module.
Generates an RTL ConvolutionInputGenerator implementation
based on (System-)Verilog templates, defined in finn-rtllib/swg.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.get_number_input_values"></a>

#### get\_number\_input\_values

```python
def get_number_input_values()
```

Function to get the number of expected input values.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.get_buffer_depth"></a>

#### get\_buffer\_depth

```python
def get_buffer_depth()
```

Returns total depth of the internal buffer, depending on
implementation style.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.prepare_codegen_default"></a>

#### prepare\_codegen\_default

```python
def prepare_codegen_default()
```

Fills code generation dict for the default implementation style by computing
the incremental addressing scheme for the circular buffer.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.prepare_codegen_parallel"></a>

#### prepare\_codegen\_parallel

```python
def prepare_codegen_parallel()
```

Fills code generation dict for the parallel implementation style by computing
the loop controller configuration and partitioning the fixed buffer into
shift-registers (for parallel read access) and line buffers (for efficient
LUTRAM/BRAM/URAM implementation).

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.select_impl_style"></a>

#### select\_impl\_style

```python
def select_impl_style()
```

Selects implementation style based on folding configuration.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Generates HDL code and wrapper for the IP, depending on required
implementation style.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Constructs and returns the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Return a dict of names of input and output interfaces.
The keys reflect the protocols each interface implements:
'clk', 'rst', 'm_axis', 's_axis', 'aximm', 'axilite'.
Values are lists of tuples (axis, aximm) or names (axilite):
'axis' tuples correspond to the list of node inputs in order,
each tuple is (interface_name, interface_width_bits).
axilite always assumed to be 32 bits and is not tuple (name only).
Each block must have at most one aximm and one axilite.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.get_dynamic_config"></a>

#### get\_dynamic\_config

```python
def get_dynamic_config(ifm_dim=None, stride=None, dilation=None)
```

Returns a configuration dict to re-configure FM dimension during
runtime. Stride and dilation can also be changed. Certain restrictions
apply (e.g. component must be synthesized for largest buffer size).

<a id="finn.custom_op.fpgadataflow.elementwise_binary"></a>

---

## finn.custom\_op.fpgadataflow.rtl.fmpadding\_rtl

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl"></a>

## FMPadding\_rtl Objects

```python
class FMPadding_rtl(FMPadding, RTLBackend)
```

CustomOp wrapper for the finn-rtllib fmpadding_axi component
Supports adjusting the padding amount and spatial feature sizes at
runtime.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.get_dynamic_config"></a>

#### get\_dynamic\_config

```python
def get_dynamic_config(ifm_dims=None, pads=None)
```

Returns a configuration dict to re-configure FM dimension and
padding amounts during runtime.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Constructs and returns the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.inner\_shuffle\_rtl

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.auto_size_simd"></a>

#### auto\_size\_simd

```python
def auto_size_simd(I_dim: int, SIMD: int) -> Optional[int]
```

Return the smallest divisor d of I_dim such that d > SIMD.
if no such divisor exists, return None.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.InnerShuffle_rtl"></a>

## InnerShuffle\_rtl Objects

```python
class InnerShuffle_rtl(InnerShuffle, RTLBackend)
```

CustomOp wrapper for the finn-rtllib inner_shuffle component.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.InnerShuffle_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Constructs and returns the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.layernorm\_rtl

<a id="finn.custom_op.fpgadataflow.rtl.layernorm_rtl.LayerNorm_rtl"></a>

## LayerNorm\_rtl Objects

```python
class LayerNorm_rtl(LayerNorm, RTLBackend)
```

RTL backend implementation for LayerNorm kernel.
Generates RTL code for hardware synthesis of LayerNorm operations.

<a id="finn.custom_op.fpgadataflow.rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.matrixvectoractivation\_rtl

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl"></a>

## MVAU\_rtl Objects

```python
class MVAU_rtl(MVAU, RTLBackend)
```

Class that corresponds to finn-rtl Matrix Vector Unit.

<a id="finn.custom_op.fpgadataflow.rtl.reshape_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.reshape\_rtl

RTLBackend specialization of the Reshape operator.

<a id="finn.custom_op.fpgadataflow.rtl.reshape_rtl.Reshape_rtl"></a>

## Reshape\_rtl Objects

```python
@register_custom_op
class Reshape_rtl(Reshape, RTLBackend)
```

RTLBackend specialization of the Reshape operator

<a id="finn.custom_op.fpgadataflow.rtl.reshape_rtl.Reshape_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Custom node attributes with their types and default values.

<a id="finn.custom_op.fpgadataflow.rtl.reshape_rtl.Reshape_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute reshape operation (RTL simulation or Python fallback).

<a id="finn.custom_op.fpgadataflow.rtl.reshape_rtl.Reshape_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Generate HLD code by filling in the verilog template.

<a id="finn.custom_op.fpgadataflow.rtl.reshape_rtl.Reshape_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False)
```

Return list of RTL files required for this custom operation.

**Arguments**:

- `abspath` - Whether to return absolute paths (default: False).
  

**Returns**:

  List of paths pointing to required RTL files.
  

**Raises**:

- `FINNInternalError` - If code_gen_dir_ipgen or gen_top_module
  attributes are invalid.

<a id="finn.custom_op.fpgadataflow.rtl.reshape_rtl.Reshape_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Code generation for IP integration.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.streamingdatawidthconverter\_rtl

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl.StreamingDataWidthConverter_rtl"></a>

## StreamingDataWidthConverter\_rtl Objects

```python
class StreamingDataWidthConverter_rtl(StreamingDataWidthConverter, RTLBackend)
```

Class that corresponds to finn-rtllib datawidth converter
module.

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl.StreamingDataWidthConverter_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Constructs and returns the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.thresholding\_rtl

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl"></a>

## Thresholding\_rtl Objects

```python
class Thresholding_rtl(Thresholding, RTLBackend)
```

Class that corresponds to finn-rtllib 'thresholding' function.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.get_pe_mem_geometries"></a>

#### get\_pe\_mem\_geometries

```python
def get_pe_mem_geometries()
```

return a list of (bitwidth, depth) for PE memory configurations to be used
in resource estimation

for each bitwidth, the depth is calculated as the
number of thresholds that can be stored in a single
memory block
the bitwidth is the bitwidth of the threshold values
the depth is the number of thresholds that can be stored
in a single memory block
the number of memory blocks is calculated as the number
of thresholds divided by the depth
the number of memory blocks is then multiplied by the
number of PEs to get the total number of memory blocks
required for the entire layer

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.get_memory_estimate"></a>

#### get\_memory\_estimate

```python
def get_memory_estimate()
```

return the memory estimate for this node

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation()
```

return the number of BRAMs required for this node

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation()
```

return the number of URAMs required for this node

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation()
```

return the number of LUTs required for this node

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.get_all_meminit_filenames"></a>

#### get\_all\_meminit\_filenames

```python
def get_all_meminit_filenames(abspath=False)
```

Return a list of all .dat memory initializer files used for this node

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.prepare_codegen_rtl_values"></a>

#### prepare\_codegen\_rtl\_values

```python
def prepare_codegen_rtl_values(model)
```

All dictionary values produced in this function are to replace
their key value(s) in the RTL template files

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath=False)
```

Thresholding binary search RTL file list

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Prepare HDL files from templates for synthesis

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Constructs and returns the TCL commands for node instantiation as an RTL
block.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.make_weight_file"></a>

#### make\_weight\_file

```python
def make_weight_file(weights, weight_file_mode, weight_file_name)
```

Produce a file containing given weights (thresholds) in appropriate
format for this layer. This file can be used for either synthesis or
run-time reconfig of weights.

**Arguments**:

  
  * weights : numpy array with weights to be put into the file
  * weight_file_name : filename for the weight file to be generated

<a id="finn.custom_op.fpgadataflow.rtl.layernorm_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.vectorvectoractivation\_rtl

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl"></a>

## VVAU\_rtl Objects

```python
class VVAU_rtl(VVAU, RTLBackend)
```

Class that corresponds to finn-rtl Vector Vector Unit.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtlbackend

<a id="finn.custom_op.fpgadataflow.rtlbackend.RTLBackend"></a>

## RTLBackend Objects

```python
class RTLBackend(ABC)
```

RTLBackend class all custom ops that correspond to a module in finn-rtllib
are using functionality of. Contains different functions every RTL
custom node should have. Some as abstract methods, these have to be filled
when writing a new RTL custom op node.

<a id="finn.custom_op.fpgadataflow.rtlbackend.RTLBackend.prepare_rtlsim"></a>

#### prepare\_rtlsim

```python
def prepare_rtlsim(behav=False)
```

Creates a xsi emulation library for the RTL code generated
for this node, sets the rtlsim_so attribute to its path.

<a id="finn.custom_op.fpgadataflow.rtlbackend.RTLBackend.get_verilog_paths"></a>

#### get\_verilog\_paths

```python
def get_verilog_paths()
```

Returns path to code gen directory. Can be overwritten to
return additional paths to relevant verilog files

<a id="finn.custom_op.fpgadataflow.rtlbackend.RTLBackend.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
@abstractmethod
def get_rtl_file_list(abspath=False)
```

Returns list of rtl files. Needs to be filled by each node.

<a id="finn.custom_op.fpgadataflow.globalaccpool"></a>

---

## finn.custom\_op.fpgadataflow.shuffle

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle"></a>

## Shuffle Objects

```python
class Shuffle(HWCustomOp)
```

Abstraction layer for Shuffle (rearrange and transpose) layers.
This operator is later transformed into InnerShuffle and OuterShuffle operations.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

The attributes for the Shuffle node capture the
optional reshapes either side of the transpose.
Below is a diagram indicating what tensors the
attribute names are referring to.

      │ in_shape
      │
      │
┌─────▼──────┐
│            │
│ Reshape    │
│            │
└─────┬──────┘
      │
      │ transpose_in_shape
┌─────▼──────┐
│            │
│  Transpose │
│            │
└─────┬──────┘
      │  transpose_out_shape
┌─────▼──────┐
│            │
│  Reshape   │
│            │
└─────┬──────┘
      │
      │  out_shape
      ▼

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation"></a>

---

## finn.custom\_op.fpgadataflow.split

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit"></a>

## StreamingSplit Objects

```python
class StreamingSplit(HWCustomOp)
```

Abstraction layer for HW implementation of Split.
Only supports splitting along the last (channel) axis.

<a id="finn.custom_op.fpgadataflow.shuffle"></a>

---

## finn.custom\_op.fpgadataflow.squeeze

FPGA dataflow custom operator for Squeeze operation.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze"></a>

## Squeeze Objects

```python
@register_custom_op
class Squeeze(HWCustomOp)
```

Hardware custom operator for Squeeze operation.

Removes single-dimension entries from the shape of a tensor.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs) -> None
```

Initialize the Squeeze operator from an ONNX node.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return the dictionary of node attributes for the Squeeze operator.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.inp_dtype"></a>

#### inp\_dtype

```python
@property
def inp_dtype() -> BaseDataType
```

Return the input datatype.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.out_dtype"></a>

#### out\_dtype

```python
@property
def out_dtype() -> BaseDataType
```

Return the output datatype.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.inp_shape"></a>

#### inp\_shape

```python
@property
def inp_shape()
```

Return the input shape.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.out_shape"></a>

#### out\_shape

```python
@property
def out_shape()
```

Return the output shape.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.pe"></a>

#### pe

```python
@property
def pe()
```

Return the number of parallel processing elements (PE).

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model: ModelWrapper) -> NodeProto
```

Create a shape-compatible operation for ONNX shape inference.

Returns a standard ONNX Squeeze node for shape inference purposes.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer and set the datatype of the node output.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph) -> None
```

Execute unsqueeze operation (Python fallback).

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Verify the node attributes, inputs and outputs.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0) -> BaseDataType
```

Return the datatype of the input at the given index.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0) -> BaseDataType
```

Return the datatype of the output at the given index.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return the unfolded input shape at the given index.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return the unfolded output shape at the given index.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return the folded input shape at the given index.

Applies PE-based folding to the last dimension.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return the folded output shape at the given index.

Applies PE-based folding to the last dimension.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return the width of the input stream in bits at the given index.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return the width of the output stream in bits at the given index.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values()
```

Return the number of expected output values from the operator.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return the expected number of cycles for the squeeze operation.

<a id="finn.custom_op.fpgadataflow.labelselect"></a>

---

## finn.custom\_op.fpgadataflow.streamingdataflowpartition

<a id="finn.custom_op.fpgadataflow.streamingdataflowpartition.StreamingDataflowPartition"></a>

## StreamingDataflowPartition Objects

```python
class StreamingDataflowPartition(CustomOp)
```

Class that corresponds to the meta/container node StreamingDataflowPartition
which is a placeholder for a group of fpgadataflow nodes that have been separated
out into a FINN-ONNX model of its own. Note that is does not produce any HLS or
bitfile by itself.

<a id="finn.custom_op.fpgadataflow"></a>

---

## finn.custom\_op.fpgadataflow.streamingdatawidthconverter

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter"></a>

## StreamingDataWidthConverter Objects

```python
class StreamingDataWidthConverter(HWCustomOp)
```

Abstraction layer for HW implementation of StreamingDataWidthConverter

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation()
```

Calculates resource estimations for LUTs

<a id="finn.custom_op.fpgadataflow.fmpadding_pixel"></a>

---

## finn.custom\_op.fpgadataflow.streamingeltwise

<a id="finn.custom_op.fpgadataflow.streamingeltwise.StreamingEltwise"></a>

## StreamingEltwise Objects

```python
class StreamingEltwise(HWCustomOp)
```

Abstraction layer for HW implementation of StreamingEltwise

<a id="finn.custom_op.fpgadataflow.streamingeltwise.StreamingEltwise.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.streamingeltwise.StreamingEltwise.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.streamingeltwise.StreamingEltwise.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Returns input stream width.

<a id="finn.custom_op.fpgadataflow.streamingeltwise.StreamingEltwise.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Returns output stream width.

<a id="finn.custom_op.fpgadataflow.attention_heads"></a>

---

## finn.custom\_op.fpgadataflow.streamingfifo

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO"></a>

## StreamingFIFO Objects

```python
class StreamingFIFO(HWCustomOp)
```

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation()
```

Calculates resource estimation for BRAM

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation()
```

Calculates resource estimation for URAM

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation()
```

Calculates resource estimations for LUTs

<a id="finn.custom_op.fpgadataflow.channelwise_op"></a>

---

## finn.custom\_op.fpgadataflow.thresholding

Module that provides the Thresholding class,that implements multi-threshold activation functions.
The thresholding operation compares input values against a set of thresholds to produce quantized
outputs.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding"></a>

## Thresholding Objects

```python
class Thresholding(HWCustomOp)
```

Abstraction layer for HW implementation of Thresholding.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize the Thresholding node.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return a dictionary of attribute names and their types for this node.

Returns a dictionary describing node attributes including parallelization (PE),
number of channels, data types, and runtime configuration options.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer and set the data types for node inputs and outputs.

Updates the inputDataType attribute based on the model's tensor datatype
and sets the output tensor datatype based on the outputDataType attribute.

**Arguments**:

- `model` - The ONNX model containing this node.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Verify that the node is configured correctly.

Checks that the backend attribute is set to 'fpgadataflow' and that
all necessary attributes exist.

**Returns**:

  List of informational messages about the node's configuration status.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Return FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Return FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.minimize_accumulator_width"></a>

#### minimize\_accumulator\_width

```python
def minimize_accumulator_width(model)
```

Minimize threshold width ('accumulator width' here due to convention).

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return the width of the input stream in bits.

**Arguments**:

- `ind` - Input index (0 for data input, 1 for threshold/weight input).
  

**Returns**:

  Width of the input stream in bits.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return the width of the output stream in bits.

**Arguments**:

- `ind` - Output index (currently only supports index 0).
  

**Returns**:

  Width of the output stream in bits.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return the folded input shape for hardware implementation.

The folded shape accounts for parallelization (PE) and temporal memory (TMEM)
organization used in the hardware accelerator.

**Arguments**:

- `ind` - Input index (currently only supports index 0).
  

**Returns**:

  Tuple representing the folded input shape.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return the folded output shape for hardware implementation.

**Arguments**:

- `ind` - Output index (currently only supports index 0).
  

**Returns**:

  Tuple representing the folded output shape (same as folded input shape).

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return the normal (unfolded) input shape.

**Arguments**:

- `ind` - Input index (currently only supports index 0).
  

**Returns**:

  Tuple representing the normal input shape.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return the normal (unfolded) output shape.

**Arguments**:

- `ind` - Output index (currently only supports index 0).
  

**Returns**:

  Tuple representing the normal output shape (same as normal input shape).

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return the expected number of execution cycles.

Calculates cycles as: Channels/PE * batch size * feature map dimensions.

**Returns**:

  Expected number of cycles for execution.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_hw_compatible_threshold_tensor"></a>

#### get\_hw\_compatible\_threshold\_tensor

```python
def get_hw_compatible_threshold_tensor(orig_thres_matrix)
```

Convert the original numpy weight matrix orig_weight_matrix into
a form suitable for passing to the hlslib call:
* ensure MH % PE == 0
* for unsigned inputs, ensure thresholds are positive
* interleave rows between PEs
* reshape into (PE, TMEM, n_thres_steps) and return.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the thresholding operation.

Performs multi-threshold comparison on input values using the threshold tensor.
Handles data layout transformations and applies output bias (ActVal) if configured.
Converts output to bipolar format if the output data type is BIPOLAR.

**Arguments**:

- `context` - Dictionary containing input values keyed by tensor names.
- `graph` - The ONNX graph containing this node.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.calc_tmem"></a>

#### calc\_tmem

```python
def calc_tmem()
```

Calculate and returns TMEM.

<a id="finn.custom_op.fpgadataflow.pool"></a>

---

## finn.custom\_op.fpgadataflow.unsqueeze

FPGA dataflow custom operator for Unsqueeze operation.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze"></a>

## Unsqueeze Objects

```python
@register_custom_op
class Unsqueeze(HWCustomOp)
```

Hardware custom operator for Unsqueeze operation.

Inserts single-dimension entries into the shape of a tensor.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs) -> None
```

Initialize the Unsqueeze operator from an ONNX node.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return the dictionary of node attributes for the Unsqueeze operator.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.inp_dtype"></a>

#### inp\_dtype

```python
@property
def inp_dtype() -> BaseDataType
```

Return the input datatype.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.out_dtype"></a>

#### out\_dtype

```python
@property
def out_dtype() -> BaseDataType
```

Return the output datatype.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.inp_shape"></a>

#### inp\_shape

```python
@property
def inp_shape()
```

Return the input shape.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.out_shape"></a>

#### out\_shape

```python
@property
def out_shape()
```

Return the output shape.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.pe"></a>

#### pe

```python
@property
def pe()
```

Return the number of parallel processing elements (PE).

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model: ModelWrapper) -> NodeProto
```

Create a shape-compatible operation for ONNX shape inference.

Returns a standard ONNX Unsqueeze node for shape inference purposes.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer and set the datatype of the node output.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph) -> None
```

Execute unsqueeze operation (Python fallback).

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Verify the node attributes, inputs and outputs.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0) -> BaseDataType
```

Return the datatype of the input at the given index.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0) -> BaseDataType
```

Return the datatype of the output at the given index.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return the unfolded input shape at the given index.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return the unfolded output shape at the given index.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return the folded input shape at the given index.

Applies PE-based folding to the last dimension.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return the folded output shape at the given index.

Applies PE-based folding to the last dimension.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return the width of the input stream in bits at the given index.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return the width of the output stream in bits at the given index.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values()
```

Return the number of expected output values from the operator.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return the expected number of cycles for the unsqueeze operation.

<a id="finn.custom_op.fpgadataflow.rtlbackend"></a>

---

## finn.custom\_op.fpgadataflow.upsampler

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour"></a>

## UpsampleNearestNeighbour Objects

```python
class UpsampleNearestNeighbour(HWCustomOp)
```

Abstraction layer for HW implementation of UpsampleNearestNeighbour.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output. (Same as input datatype)

<a id="finn.custom_op.fpgadataflow.hwsoftmax"></a>

---

## finn.custom\_op.fpgadataflow.vectorvectoractivation

Vector-Vector Activation Unit (VVAU) implementation for FPGA dataflow.

This module contains the VVAU class which provides hardware abstraction for
vector-vector activation layers in FPGA implementations. The VVAU performs
convolutional operations with thresholding activation functions.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU"></a>

## VVAU Objects

```python
class VVAU(HWCustomOp)
```

Abstraction layer for HW implementation of VectorVectorActivation layers.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize the VVAU (Vector-Vector Activation Unit) instance.

**Arguments**:

- `onnx_node` - ONNX node representing the VVAU operation
- `**kwargs` - Additional keyword arguments passed to parent class

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Get the dictionary of node attribute types for VVAU.

**Returns**:

- `dict` - Dictionary mapping attribute names to their types and constraints

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the VVAU node operation.

Performs the vector-vector activation computation including matrix multiplication
and optional thresholding activation.

**Arguments**:

- `context` - Execution context containing input tensors
- `graph` - ONNX graph containing the node

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer and set the node's data types based on the model.

**Arguments**:

- `model` - FINN model containing the node

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_accumulator_datatype"></a>

#### get\_accumulator\_datatype

```python
def get_accumulator_datatype()
```

Returns FINN DataType of accumulator

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Get the input stream width for the specified input.

**Arguments**:

- `ind` - Input index (0 for activations, 1 for weights, 2 for thresholds)
  

**Returns**:

- `int` - Input stream width in bits
  

**Raises**:

- `Exception` - If input index is out of range

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Get the output stream width.

**Arguments**:

- `ind` - Output index (default 0)
  

**Returns**:

- `int` - Output stream width in bits

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Get the folded input shape for hardware implementation.

**Arguments**:

- `ind` - Input index (0 for activations, 1 for weights)
  

**Returns**:

- `tuple` - Folded input shape dimensions
  

**Raises**:

- `Exception` - If input index is undefined or requirements not met

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Get the folded output shape for hardware implementation.

**Arguments**:

- `ind` - Output index (default 0)
  

**Returns**:

- `tuple` - Folded output shape dimensions

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Get the normal (unfolded) input shape.

**Arguments**:

- `ind` - Input index (default 0)
  

**Returns**:

- `tuple` - Normal input shape dimensions

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Get the normal (unfolded) output shape.

**Arguments**:

- `ind` - Output index (default 0)
  

**Returns**:

- `tuple` - Normal output shape dimensions

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.calc_wmem"></a>

#### calc\_wmem

```python
def calc_wmem()
```

Calculates and returns WMEM.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.calc_tmem"></a>

#### calc\_tmem

```python
def calc_tmem()
```

Calculates and returns TMEM.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation()
```

Estimate UltraRAM (URAM) usage for this layer.

**Returns**:

- `int` - Number of URAMs required

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation()
```

Calculates resource estimation for BRAM

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.bram_efficiency_estimation"></a>

#### bram\_efficiency\_estimation

```python
def bram_efficiency_estimation()
```

Estimate BRAM efficiency (utilization) for this layer.

**Returns**:

- `float` - BRAM efficiency ratio (actual usage / allocated capacity)

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation()
```

Function for URAM efficiency estimation: actual parameter storage
needed divided by the allocated URAM storage (from estimation)

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Get the expected number of execution cycles for this layer.

**Returns**:

- `int` - Expected number of clock cycles for execution

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.minimize_accumulator_width"></a>

#### minimize\_accumulator\_width

```python
def minimize_accumulator_width(model)
```

Minimize the accumulator bit width according to the weight values,
input data types, and size of dot product

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model)
```

Minimize the bit width based on the values of the weights

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_hw_compatible_threshold_tensor"></a>

#### get\_hw\_compatible\_threshold\_tensor

```python
def get_hw_compatible_threshold_tensor(orig_thres_matrix)
```

Convert the original numpy weight matrix orig_weight_matrix into
a form suitable for passing to the hlslib call:
* ensure MH % PE == 0
* for bipolar weights&inputs, ensure thresholds are positive
* interleave rows between PEs
* reshape into (PE, TMEM, n_thres_steps) and return

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_hw_compatible_weight_tensor"></a>

#### get\_hw\_compatible\_weight\_tensor

```python
def get_hw_compatible_weight_tensor(orig_weight_matrix)
```

Convert weight matrix to hardware-compatible format.

**Arguments**:

- `orig_weight_matrix` - Original weight matrix
  

**Returns**:

- `numpy.ndarray` - Hardware-compatible weight tensor

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.make_weight_file"></a>

#### make\_weight\_file

```python
def make_weight_file(weights, weight_file_mode, weight_file_name)
```

Produce a file containing given weights in appropriate format for this
layer. This file can be used for either synthesis or run-time reconfig
of weights.

**Arguments**:

  
  * weights : numpy array with weights to be put into the file
  * weight_file_mode : one of {hls_header, decoupled_verilog_dat,
  decoupled_runtime}
  * weight_file_name : filename for the weight file to be generated

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.generate_params"></a>

#### generate\_params

```python
def generate_params(model, path)
```

Generate parameter files for hardware implementation.

**Arguments**:

- `model` - FINN model containing the node
- `path` - Path to the code generation directory

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_op_and_param_counts"></a>

#### get\_op\_and\_param\_counts

```python
def get_op_and_param_counts()
```

Get operation and parameter counts for this layer.

**Returns**:

- `dict` - Dictionary containing operation and parameter counts by type

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.derive_characteristic_fxns"></a>

#### derive\_characteristic\_fxns

```python
def derive_characteristic_fxns(period)
```

Derive characteristic functions for RTL simulation.

**Arguments**:

- `period` - Clock period for simulation

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Get Verilog top module interface names.

**Returns**:

- `dict` - Dictionary mapping interface types to their names

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Generate IP integrator (IPI) commands for hardware synthesis.

**Returns**:

- `list` - List of TCL commands for IP integrator
  

**Raises**:

- `Exception` - If unrecognized mem_mode is specified

<a id="finn.custom_op.fpgadataflow.crop"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*