This page contains the complete API reference for all modules in the `finn.custom_op` package.

## Table of Contents

- [finn.custom\_op.fpgadataflow](#finncustom_opfpgadataflow)
- [finn.custom\_op.fpgadataflow.attention](#finncustom_opfpgadataflowattention)
- [finn.custom\_op.fpgadataflow.attention\_heads](#finncustom_opfpgadataflowattention_heads)
- [finn.custom\_op.fpgadataflow.concat](#finncustom_opfpgadataflowconcat)
- [finn.custom\_op.fpgadataflow.convolutioninputgenerator](#finncustom_opfpgadataflowconvolutioninputgenerator)
- [finn.custom\_op.fpgadataflow.crop](#finncustom_opfpgadataflowcrop)
- [finn.custom\_op.fpgadataflow.dnncontainer](#finncustom_opfpgadataflowdnncontainer)
- [finn.custom\_op.fpgadataflow.duplicatestreams](#finncustom_opfpgadataflowduplicatestreams)
- [finn.custom\_op.fpgadataflow.elementwise\_binary](#finncustom_opfpgadataflowelementwise_binary)
- [finn.custom\_op.fpgadataflow.fmpadding](#finncustom_opfpgadataflowfmpadding)
- [finn.custom\_op.fpgadataflow.fmpadding\_pixel](#finncustom_opfpgadataflowfmpadding_pixel)
- [finn.custom\_op.fpgadataflow.globalaccpool](#finncustom_opfpgadataflowglobalaccpool)
- [finn.custom\_op.fpgadataflow.hls](#finncustom_opfpgadataflowhls)
- [finn.custom\_op.fpgadataflow.hls.attention\_heads\_hls](#finncustom_opfpgadataflowhlsattention_heads_hls)
- [finn.custom\_op.fpgadataflow.hls.attention\_hls](#finncustom_opfpgadataflowhlsattention_hls)
- [finn.custom\_op.fpgadataflow.hls.checksum\_hls](#finncustom_opfpgadataflowhlschecksum_hls)
- [finn.custom\_op.fpgadataflow.hls.concat\_hls](#finncustom_opfpgadataflowhlsconcat_hls)
- [finn.custom\_op.fpgadataflow.hls.crop\_hls](#finncustom_opfpgadataflowhlscrop_hls)
- [finn.custom\_op.fpgadataflow.hls.duplicatestreams\_hls](#finncustom_opfpgadataflowhlsduplicatestreams_hls)
- [finn.custom\_op.fpgadataflow.hls.elementwise\_binary\_hls](#finncustom_opfpgadataflowhlselementwise_binary_hls)
- [finn.custom\_op.fpgadataflow.hls.fmpadding\_pixel\_hls](#finncustom_opfpgadataflowhlsfmpadding_pixel_hls)
- [finn.custom\_op.fpgadataflow.hls.globalaccpool\_hls](#finncustom_opfpgadataflowhlsglobalaccpool_hls)
- [finn.custom\_op.fpgadataflow.hls.hwsoftmax\_hls](#finncustom_opfpgadataflowhlshwsoftmax_hls)
- [finn.custom\_op.fpgadataflow.hls.iodma\_hls](#finncustom_opfpgadataflowhlsiodma_hls)
- [finn.custom\_op.fpgadataflow.hls.labelselect\_hls](#finncustom_opfpgadataflowhlslabelselect_hls)
- [finn.custom\_op.fpgadataflow.hls.layernorm\_hls](#finncustom_opfpgadataflowhlslayernorm_hls)
- [finn.custom\_op.fpgadataflow.hls.lookup\_hls](#finncustom_opfpgadataflowhlslookup_hls)
- [finn.custom\_op.fpgadataflow.hls.matrixvectoractivation\_hls](#finncustom_opfpgadataflowhlsmatrixvectoractivation_hls)
- [finn.custom\_op.fpgadataflow.hls.outer\_shuffle\_hls](#finncustom_opfpgadataflowhlsouter_shuffle_hls)
- [finn.custom\_op.fpgadataflow.hls.pool\_hls](#finncustom_opfpgadataflowhlspool_hls)
- [finn.custom\_op.fpgadataflow.hls.replicate\_stream\_hls](#finncustom_opfpgadataflowhlsreplicate_stream_hls)
- [finn.custom\_op.fpgadataflow.hls.requant\_hls](#finncustom_opfpgadataflowhlsrequant_hls)
- [finn.custom\_op.fpgadataflow.hls.split\_hls](#finncustom_opfpgadataflowhlssplit_hls)
- [finn.custom\_op.fpgadataflow.hls.squeeze\_hls](#finncustom_opfpgadataflowhlssqueeze_hls)
- [finn.custom\_op.fpgadataflow.hls.streamingdatawidthconverter\_hls](#finncustom_opfpgadataflowhlsstreamingdatawidthconverter_hls)
- [finn.custom\_op.fpgadataflow.hls.streamingfifo\_hls](#finncustom_opfpgadataflowhlsstreamingfifo_hls)
- [finn.custom\_op.fpgadataflow.hls.thresholding\_hls](#finncustom_opfpgadataflowhlsthresholding_hls)
- [finn.custom\_op.fpgadataflow.hls.tlastmarker\_hls](#finncustom_opfpgadataflowhlstlastmarker_hls)
- [finn.custom\_op.fpgadataflow.hls.unsqueeze\_hls](#finncustom_opfpgadataflowhlsunsqueeze_hls)
- [finn.custom\_op.fpgadataflow.hls.upsampler\_hls](#finncustom_opfpgadataflowhlsupsampler_hls)
- [finn.custom\_op.fpgadataflow.hls.vectorvectoractivation\_hls](#finncustom_opfpgadataflowhlsvectorvectoractivation_hls)
- [finn.custom\_op.fpgadataflow.hlsbackend](#finncustom_opfpgadataflowhlsbackend)
- [finn.custom\_op.fpgadataflow.hwcustomop](#finncustom_opfpgadataflowhwcustomop)
- [finn.custom\_op.fpgadataflow.hwsoftmax](#finncustom_opfpgadataflowhwsoftmax)
- [finn.custom\_op.fpgadataflow.hwwhere](#finncustom_opfpgadataflowhwwhere)
- [finn.custom\_op.fpgadataflow.inner\_shuffle](#finncustom_opfpgadataflowinner_shuffle)
- [finn.custom\_op.fpgadataflow.labelselect](#finncustom_opfpgadataflowlabelselect)
- [finn.custom\_op.fpgadataflow.layernorm](#finncustom_opfpgadataflowlayernorm)
- [finn.custom\_op.fpgadataflow.lookup](#finncustom_opfpgadataflowlookup)
- [finn.custom\_op.fpgadataflow.matrixvectoractivation](#finncustom_opfpgadataflowmatrixvectoractivation)
- [finn.custom\_op.fpgadataflow.outer\_shuffle](#finncustom_opfpgadataflowouter_shuffle)
- [finn.custom\_op.fpgadataflow.pad1d](#finncustom_opfpgadataflowpad1d)
- [finn.custom\_op.fpgadataflow.pool](#finncustom_opfpgadataflowpool)
- [finn.custom\_op.fpgadataflow.pwpolyf](#finncustom_opfpgadataflowpwpolyf)
- [finn.custom\_op.fpgadataflow.replicate\_stream](#finncustom_opfpgadataflowreplicate_stream)
- [finn.custom\_op.fpgadataflow.requant](#finncustom_opfpgadataflowrequant)
- [finn.custom\_op.fpgadataflow.reshape](#finncustom_opfpgadataflowreshape)
- [finn.custom\_op.fpgadataflow.rtl](#finncustom_opfpgadataflowrtl)
- [finn.custom\_op.fpgadataflow.rtl.convolutioninputgenerator\_rtl](#finncustom_opfpgadataflowrtlconvolutioninputgenerator_rtl)
- [finn.custom\_op.fpgadataflow.rtl.crop\_rtl](#finncustom_opfpgadataflowrtlcrop_rtl)
- [finn.custom\_op.fpgadataflow.rtl.elementwise\_binary\_rtl](#finncustom_opfpgadataflowrtlelementwise_binary_rtl)
- [finn.custom\_op.fpgadataflow.rtl.finn\_loop](#finncustom_opfpgadataflowrtlfinn_loop)
- [finn.custom\_op.fpgadataflow.rtl.fmpadding\_rtl](#finncustom_opfpgadataflowrtlfmpadding_rtl)
- [finn.custom\_op.fpgadataflow.rtl.hwsoftmax\_rtl](#finncustom_opfpgadataflowrtlhwsoftmax_rtl)
- [finn.custom\_op.fpgadataflow.rtl.hwwhere\_rtl](#finncustom_opfpgadataflowrtlhwwhere_rtl)
- [finn.custom\_op.fpgadataflow.rtl.inner\_shuffle\_rtl](#finncustom_opfpgadataflowrtlinner_shuffle_rtl)
- [finn.custom\_op.fpgadataflow.rtl.layernorm\_rtl](#finncustom_opfpgadataflowrtllayernorm_rtl)
- [finn.custom\_op.fpgadataflow.rtl.matrixvectoractivation\_rtl](#finncustom_opfpgadataflowrtlmatrixvectoractivation_rtl)
- [finn.custom\_op.fpgadataflow.rtl.nodecontainer](#finncustom_opfpgadataflowrtlnodecontainer)
- [finn.custom\_op.fpgadataflow.rtl.pad1d\_rtl](#finncustom_opfpgadataflowrtlpad1d_rtl)
- [finn.custom\_op.fpgadataflow.rtl.pwpolyf\_rtl](#finncustom_opfpgadataflowrtlpwpolyf_rtl)
- [finn.custom\_op.fpgadataflow.rtl.removedatapath\_rtl](#finncustom_opfpgadataflowrtlremovedatapath_rtl)
- [finn.custom\_op.fpgadataflow.rtl.requant\_rtl](#finncustom_opfpgadataflowrtlrequant_rtl)
- [finn.custom\_op.fpgadataflow.rtl.reshape\_rtl](#finncustom_opfpgadataflowrtlreshape_rtl)
- [finn.custom\_op.fpgadataflow.rtl.selecttoken\_rtl](#finncustom_opfpgadataflowrtlselecttoken_rtl)
- [finn.custom\_op.fpgadataflow.rtl.streamingdatawidthconverter\_rtl](#finncustom_opfpgadataflowrtlstreamingdatawidthconverter_rtl)
- [finn.custom\_op.fpgadataflow.rtl.streamingfifo\_rtl](#finncustom_opfpgadataflowrtlstreamingfifo_rtl)
- [finn.custom\_op.fpgadataflow.rtl.thresholding\_rtl](#finncustom_opfpgadataflowrtlthresholding_rtl)
- [finn.custom\_op.fpgadataflow.rtl.vectorvectoractivation\_rtl](#finncustom_opfpgadataflowrtlvectorvectoractivation_rtl)
- [finn.custom\_op.fpgadataflow.rtlbackend](#finncustom_opfpgadataflowrtlbackend)
- [finn.custom\_op.fpgadataflow.selecttoken](#finncustom_opfpgadataflowselecttoken)
- [finn.custom\_op.fpgadataflow.shuffle](#finncustom_opfpgadataflowshuffle)
- [finn.custom\_op.fpgadataflow.split](#finncustom_opfpgadataflowsplit)
- [finn.custom\_op.fpgadataflow.squeeze](#finncustom_opfpgadataflowsqueeze)
- [finn.custom\_op.fpgadataflow.streamingdataflowpartition](#finncustom_opfpgadataflowstreamingdataflowpartition)
- [finn.custom\_op.fpgadataflow.streamingdatawidthconverter](#finncustom_opfpgadataflowstreamingdatawidthconverter)
- [finn.custom\_op.fpgadataflow.streamingfifo](#finncustom_opfpgadataflowstreamingfifo)
- [finn.custom\_op.fpgadataflow.templates](#finncustom_opfpgadataflowtemplates)
- [finn.custom\_op.fpgadataflow.thresholding](#finncustom_opfpgadataflowthresholding)
- [finn.custom\_op.fpgadataflow.unsqueeze](#finncustom_opfpgadataflowunsqueeze)
- [finn.custom\_op.fpgadataflow.upsampler](#finncustom_opfpgadataflowupsampler)
- [finn.custom\_op.fpgadataflow.vectorvectoractivation](#finncustom_opfpgadataflowvectorvectoractivation)
- [finn.custom\_op.general](#finncustom_opgeneral)
- [finn.custom\_op.general.pwpolyfunction](#finncustom_opgeneralpwpolyfunction)

---

## finn.custom\_op.fpgadataflow

Registry of FINN FPGA dataflow custom ops.

<a id="finn.custom_op.fpgadataflow.register_custom_op"></a>

#### register\_custom\_op

```python
def register_custom_op(cls) -> type[HWCustomOp]
```

Register a custom operation.

<a id="finn.custom_op.fpgadataflow.unsqueeze"></a>

---

## finn.custom\_op.fpgadataflow.attention

Scaled dot-product attention hardware custom operator.

<a id="finn.custom_op.fpgadataflow.attention.softmax"></a>

#### softmax

```python
def softmax(x, axis)
```

Softmax function on numpy arrays with overflow handling matching the HLS
operator.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention"></a>

## ScaledDotProductAttention Objects

```python
class ScaledDotProductAttention(HWCustomOp)
```

Scaled Dot-Product Attention Custom Operator.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initializes the operator given an onnx graph node.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Node attributes matching the HLS operator.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.shapes"></a>

#### shapes

```python
@property
def shapes()
```

Shape configuration of the operator.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.folds"></a>

#### folds

```python
@property
def folds()
```

Folding configuration of the operator.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.is_valid_folding"></a>

#### is\_valid\_folding

```python
@property
def is_valid_folding()
```

Tests whether the given folding is a valid configuration with
respect to the shape configuration.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.iterations"></a>

#### iterations

```python
@property
def iterations()
```

Number of iterations of the attention operator - this can be both, a
batch dimension and repetition over packed attention heads.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model)
```

Returns an ONNX node that has the same shape inference behavior.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infers the output data types and updates the input datatypes of the
node.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Executes the attention operator in simulation (either python, c++ or
rtl).

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Optional node verification.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Gets the datatype of input at index ind.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Gets the datatype of the output (at index ind, but there is just
one).

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Gets the shape of the input at index ind without folding.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Gets the shape of the output at index ind (there is just one)
without folding.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_normal_attention_shape"></a>

#### get\_normal\_attention\_shape

```python
def get_normal_attention_shape(ind=0)
```

Gets the shape of the attention weights at index ind (there is just
one) without folding.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Gets the shape of the input at index ind with folding.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Gets the shape of the output at index ind (there is just one) with
folding.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_folded_attention_shape"></a>

#### get\_folded\_attention\_shape

```python
def get_folded_attention_shape(ind=0)
```

Gets the shape of the attention weights at index ind (there is just
one) with folding.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Widths of the input data stream of the input at index ind.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Widths of the output data stream of the output at index ind.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.minimize_accumulator_width"></a>

#### minimize\_accumulator\_width

```python
def minimize_accumulator_width(model, datatype_only=False)
```

Minimize the accumulator bit width.

The datatype_only flag is accepted for interface compatibility only: the
attention accumulator is always derived from the datatype bounds.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_number_input_values"></a>

#### get\_number\_input\_values

```python
def get_number_input_values(ind=0)
```

Gets the number of expected input values, i.e. how many times read()
could/should be called on the input stream of this operator.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values()
```

Gets the number of expected output values, i.e. how many times
read() could/should be called on the output stream of this operator.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_input_name_by_name"></a>

#### get\_input\_name\_by\_name

```python
def get_input_name_by_name(name)
```

Converts names of optional inputs to the node input index and from
there to the ONNX node input name if the input is present.

Note: This mapping is required as the ONNX graph/node may provide
different names (in particular automatically generated unique names)
and some of these are optional inputs.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Derives the expected cycles for the attention operation given the
folding configuration.

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl"></a>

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

<a id="finn.custom_op.fpgadataflow.layernorm"></a>

---

## finn.custom\_op.fpgadataflow.concat

Module for concat.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat"></a>

## StreamingConcat Objects

```python
class StreamingConcat(HWCustomOp)
```

Abstraction layer for HW implementation of Concat.
Only supports concatenating along the last (channel) axis.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_n_inputs"></a>

#### get\_n\_inputs

```python
def get_n_inputs()
```

Return number of inputs.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_total_elems"></a>

#### get\_total\_elems

```python
def get_total_elems()
```

Return total elems.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Return input datatype.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Return output datatype.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.dnncontainer"></a>

---

## finn.custom\_op.fpgadataflow.convolutioninputgenerator

Module for convolutioninputgenerator.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator"></a>

## ConvolutionInputGenerator Objects

```python
class ConvolutionInputGenerator(HWCustomOp)
```

Abstraction layer for HW implementation of ConvolutionInputGenerator

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer node datatype.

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

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_1d_conv_attrs_normalized"></a>

#### get\_1d\_conv\_attrs\_normalized

```python
def get_1d_conv_attrs_normalized()
```

Return 1d conv attrs normalized.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart)
```

Return bram estimation.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart)
```

Return lut estimation.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart)
```

Return uram estimation.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.pool"></a>

---

## finn.custom\_op.fpgadataflow.crop

Module for crop.

<a id="finn.custom_op.fpgadataflow.crop.Crop"></a>

## Crop Objects

```python
class Crop(HWCustomOp)
```

Abstraction layer for Crop layers.

<a id="finn.custom_op.fpgadataflow.crop.Crop.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.crop.Crop.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.crop.Crop.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.crop.Crop.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.crop.Crop.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.crop.Crop.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Return input datatype.

<a id="finn.custom_op.fpgadataflow.crop.Crop.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.crop.Crop.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.crop.Crop.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.crop.Crop.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Return output datatype.

<a id="finn.custom_op.fpgadataflow.crop.Crop.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.crop.Crop.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.crop.Crop.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.fmpadding_pixel"></a>

---

## finn.custom\_op.fpgadataflow.dnncontainer

Custom op for wrapping a sub-graph (DNN) as a container node.

<a id="finn.custom_op.fpgadataflow.dnncontainer.DNNContainer"></a>

## DNNContainer Objects

```python
class DNNContainer(CustomOp)
```

ONNX custom op that encapsulates an entire DNN subgraph as one node.

<a id="finn.custom_op.fpgadataflow.dnncontainer.DNNContainer.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return attribute type definitions for DNNContainer.

<a id="finn.custom_op.fpgadataflow.dnncontainer.DNNContainer.get_nodeattr"></a>

#### get\_nodeattr

```python
def get_nodeattr(name)
```

Get a node attribute by name, handling graph-type attributes.

<a id="finn.custom_op.fpgadataflow.dnncontainer.DNNContainer.set_nodeattr"></a>

#### set\_nodeattr

```python
def set_nodeattr(name, value)
```

Set a node attribute by name, handling graph-type attributes.

<a id="finn.custom_op.fpgadataflow.dnncontainer.DNNContainer.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model)
```

Return a shape-compatible op (not applicable for DNNContainer).

<a id="finn.custom_op.fpgadataflow.dnncontainer.DNNContainer.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer output datatype (not applicable for DNNContainer).

<a id="finn.custom_op.fpgadataflow.dnncontainer.DNNContainer.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the contained subgraph using the FINN ONNX executor.

<a id="finn.custom_op.fpgadataflow.dnncontainer.DNNContainer.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Verify that the DNNContainer node has the correct number of attributes.

<a id="finn.custom_op.fpgadataflow.fmpadding"></a>

---

## finn.custom\_op.fpgadataflow.duplicatestreams

Module for duplicatestreams.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams"></a>

## DuplicateStreams Objects

```python
class DuplicateStreams(HWCustomOp)
```

Abstraction layer for HW implementation of DuplicateStreams.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_num_output_streams"></a>

#### get\_num\_output\_streams

```python
def get_num_output_streams()
```

Return num output streams.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model)
```

Create shape compatible op.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer node datatype.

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

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values()
```

Return number output values.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.globalaccpool"></a>

---

## finn.custom\_op.fpgadataflow.elementwise\_binary

Elementwise binary HW custom ops for FINN dataflow.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation"></a>

## ElementwiseBinaryOperation Objects

```python
class ElementwiseBinaryOperation(HWCustomOp)
```

Base class for elementwise binary dataflow operators.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.npy_op"></a>

#### npy\_op

```python
@property
def npy_op() -> np.ufunc
```

Return the NumPy ufunc implementing the operation.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.cpp_op"></a>

#### cpp\_op

```python
@property
def cpp_op() -> str
```

Return the C++ operator template string.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.rtl_op"></a>

#### rtl\_op

```python
@property
def rtl_op() -> str
```

Return the RTL operator template string.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize the custom op wrapper.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return the node attribute schema for this operator.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.lhs_dtype"></a>

#### lhs\_dtype

```python
@property
def lhs_dtype()
```

Return the lhs data type as a QONNX ``DataType``.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.rhs_dtype"></a>

#### rhs\_dtype

```python
@property
def rhs_dtype()
```

Return the rhs data type as a QONNX ``DataType``.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.out_dtype"></a>

#### out\_dtype

```python
@property
def out_dtype()
```

Return the output data type as a QONNX ``DataType``.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.lhs_shape"></a>

#### lhs\_shape

```python
@property
def lhs_shape() -> np.ndarray
```

Return the stored lhs shape.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.rhs_shape"></a>

#### rhs\_shape

```python
@property
def rhs_shape() -> np.ndarray
```

Return the stored rhs shape.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.out_shape"></a>

#### out\_shape

```python
@property
def out_shape() -> np.ndarray
```

Return the stored output shape.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.lhs_style"></a>

#### lhs\_style

```python
@property
def lhs_style()
```

Return the lhs input style attribute.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.rhs_style"></a>

#### rhs\_style

```python
@property
def rhs_style()
```

Return the rhs input style attribute.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.pe"></a>

#### pe

```python
@property
def pe()
```

Return the parallelism (PE) setting.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.broadcast_last_axis"></a>

#### broadcast\_last\_axis

```python
@property
def broadcast_last_axis()
```

Return True if only one input broadcasts the last axis.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model: ModelWrapper) -> NodeProto
```

Return an ONNX op used for shape inference with validated shapes.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer and update output datatype metadata.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph) -> None
```

Execute the elementwise op in a numpy-based context.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Return input datatype for the requested index.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Return output datatype for the requested index.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return the non-folded input shape for the requested index.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return the non-folded output shape.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return the folded input shape for the requested index.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return the folded output shape.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.calc_wmem"></a>

#### calc\_wmem

```python
def calc_wmem()
```

Calculates and returns WMEM.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return the input stream width in bits.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return the output stream width in bits.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.minimize_accumulator_width"></a>

#### minimize\_accumulator\_width

```python
def minimize_accumulator_width(model: ModelWrapper,
                               datatype_only: bool = False)
```

Minimize output bit-width when possible.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model: ModelWrapper,
                              datatype_only: bool = False)
```

Minimize constant input bit-widths when possible.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return expected cycles based on the folded output shape.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart)
```

Estimate the number of BRAM18 blocks used for parameter storage.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart)
```

Estimate the number of URAM blocks used for parameter storage.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.bram_efficiency_estimation"></a>

#### bram\_efficiency\_estimation

```python
def bram_efficiency_estimation(fpgapart)
```

Estimate BRAM parameter storage efficiency.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation(fpgapart)
```

Estimate URAM parameter storage efficiency.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart)
```

Estimate the number of LUTs used for (distributed) parameter storage.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseAdd"></a>

## ElementwiseAdd Objects

```python
@register_custom_op
class ElementwiseAdd(ElementwiseBinaryOperation)
```

Elementwise addition custom op.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseSub"></a>

## ElementwiseSub Objects

```python
@register_custom_op
class ElementwiseSub(ElementwiseBinaryOperation)
```

Elementwise subtraction custom op.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseAbsDiff"></a>

## ElementwiseAbsDiff Objects

```python
@register_custom_op
class ElementwiseAbsDiff(ElementwiseBinaryOperation)
```

Elementwise absolute difference custom op.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseAbsDiff.npy_op"></a>

#### npy\_op

```python
@property
def npy_op()
```

Return the NumPy abs-diff implementation.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseAbsDiff.cpp_op"></a>

#### cpp\_op

```python
@property
def cpp_op() -> str
```

Return the C++ operator template string.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseAbsDiff.rtl_op"></a>

#### rtl\_op

```python
@property
def rtl_op() -> str
```

Return the RTL operator template string.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseMul"></a>

## ElementwiseMul Objects

```python
@register_custom_op
class ElementwiseMul(ElementwiseBinaryOperation)
```

Elementwise multiplication custom op.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseDiv"></a>

## ElementwiseDiv Objects

```python
@register_custom_op
class ElementwiseDiv(ElementwiseBinaryOperation)
```

Elementwise division custom op.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseAnd"></a>

## ElementwiseAnd Objects

```python
@register_custom_op
class ElementwiseAnd(ElementwiseBinaryOperation)
```

Elementwise logical and custom op.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseOr"></a>

## ElementwiseOr Objects

```python
@register_custom_op
class ElementwiseOr(ElementwiseBinaryOperation)
```

Elementwise logical or custom op.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseXor"></a>

## ElementwiseXor Objects

```python
@register_custom_op
class ElementwiseXor(ElementwiseBinaryOperation)
```

Elementwise logical xor custom op.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseEqual"></a>

## ElementwiseEqual Objects

```python
@register_custom_op
class ElementwiseEqual(ElementwiseBinaryOperation)
```

Elementwise logical equal custom op.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseLess"></a>

## ElementwiseLess Objects

```python
@register_custom_op
class ElementwiseLess(ElementwiseBinaryOperation)
```

Elementwise logical less custom op.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseLessOrEqual"></a>

## ElementwiseLessOrEqual Objects

```python
@register_custom_op
class ElementwiseLessOrEqual(ElementwiseBinaryOperation)
```

Elementwise logical less-or-equal custom op.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseGreater"></a>

## ElementwiseGreater Objects

```python
@register_custom_op
class ElementwiseGreater(ElementwiseBinaryOperation)
```

Elementwise logical greater custom op.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseGreaterOrEqual"></a>

## ElementwiseGreaterOrEqual Objects

```python
@register_custom_op
class ElementwiseGreaterOrEqual(ElementwiseBinaryOperation)
```

Elementwise logical greater-or-equal custom op.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBitwiseAnd"></a>

## ElementwiseBitwiseAnd Objects

```python
@register_custom_op
class ElementwiseBitwiseAnd(ElementwiseBinaryOperation)
```

Elementwise bitwise and custom op.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBitwiseOr"></a>

## ElementwiseBitwiseOr Objects

```python
@register_custom_op
class ElementwiseBitwiseOr(ElementwiseBinaryOperation)
```

Elementwise bitwise or custom op.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBitwiseXor"></a>

## ElementwiseBitwiseXor Objects

```python
@register_custom_op
class ElementwiseBitwiseXor(ElementwiseBinaryOperation)
```

Elementwise bitwise xor custom op.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBitShift"></a>

## ElementwiseBitShift Objects

```python
@register_custom_op
class ElementwiseBitShift(ElementwiseBinaryOperation)
```

Elementwise bit shift custom op.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBitShift.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return the attribute schema including shift direction.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBitShift.npy_op"></a>

#### npy\_op

```python
@property
def npy_op()
```

Return the NumPy shift operation for the configured direction.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBitShift.cpp_op"></a>

#### cpp\_op

```python
@property
def cpp_op() -> str
```

Return the C++ operator template string.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBitShift.rtl_op"></a>

#### rtl\_op

```python
@property
def rtl_op() -> str
```

Return the RTL operator template string.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseMax"></a>

## ElementwiseMax Objects

```python
@register_custom_op
class ElementwiseMax(ElementwiseBinaryOperation)
```

Elementwise maximum custom op.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseMax.npy_op"></a>

#### npy\_op

```python
@property
def npy_op() -> np.ufunc
```

Return the NumPy maximum implementation.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseMax.cpp_op"></a>

#### cpp\_op

```python
@property
def cpp_op() -> str
```

Return the C++ operator template string.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseMax.rtl_op"></a>

#### rtl\_op

```python
@property
def rtl_op() -> str
```

Return the RTL operator template string.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseMax.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model: ModelWrapper,
                              datatype_only: bool = False)
```

Skip minimization when float comparisons would be incompatible.

<a id="finn.custom_op.fpgadataflow"></a>

---

## finn.custom\_op.fpgadataflow.fmpadding

Module for fmpadding.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding"></a>

## FMPadding Objects

```python
class FMPadding(HWCustomOp)
```

Abstraction layer for HW impplementation of FMPadding.
Pads input image by given amount.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_padded_odim"></a>

#### get\_padded\_odim

```python
def get_padded_odim()
```

Return the padded spatial size of the output.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer node datatype.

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

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.duplicatestreams"></a>

---

## finn.custom\_op.fpgadataflow.fmpadding\_pixel

Module for fmpadding pixel.

<a id="finn.custom_op.fpgadataflow.fmpadding_pixel.FMPadding_Pixel"></a>

## FMPadding\_Pixel Objects

```python
class FMPadding_Pixel(HWCustomOp)
```

Class for FM Padding Pixel.

<a id="finn.custom_op.fpgadataflow.fmpadding_pixel.FMPadding_Pixel.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.fmpadding_pixel.FMPadding_Pixel.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.fmpadding_pixel.FMPadding_Pixel.get_padded_odim"></a>

#### get\_padded\_odim

```python
def get_padded_odim()
```

Return the padded spatial size of the output.

<a id="finn.custom_op.fpgadataflow.fmpadding_pixel.FMPadding_Pixel.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.fmpadding_pixel.FMPadding_Pixel.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.fmpadding_pixel.FMPadding_Pixel.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.fmpadding_pixel.FMPadding_Pixel.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.fmpadding_pixel.FMPadding_Pixel.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.fmpadding_pixel.FMPadding_Pixel.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer node datatype.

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

<a id="finn.custom_op.fpgadataflow.fmpadding_pixel.FMPadding_Pixel.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.fmpadding_pixel.FMPadding_Pixel.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.fmpadding_pixel.FMPadding_Pixel.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.streamingdataflowpartition"></a>

---

## finn.custom\_op.fpgadataflow.globalaccpool

Module for globalaccpool.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool"></a>

## GlobalAccPool Objects

```python
class GlobalAccPool(HWCustomOp)
```

Abstraction layer for HW implementation of GlobalAccPool

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer node datatype.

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

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.minimize_accumulator_width"></a>

#### minimize\_accumulator\_width

```python
def minimize_accumulator_width(model, datatype_only=False)
```

Minimize output datatype based on accumulation range.

Parameters
----------
datatype_only : bool
    Not used - GlobalAccPool has no weights, always uses datatype bounds.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.lookup"></a>

---

## finn.custom\_op.fpgadataflow.hls

Module for init.

<a id="finn.custom_op.fpgadataflow.hls.register_custom_op"></a>

#### register\_custom\_op

```python
def register_custom_op(cls) -> type[HLSBackend]
```

Register a custom HLS operation.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.attention\_heads\_hls

HLS backend specializations for attention head split/merge ops.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls"></a>

## SplitMultiHeads\_hls Objects

```python
class SplitMultiHeads_hls(  # noqa: Class name does not follow
        # CapWords convention
        SplitMultiHeads,
        HLSBackend)
```

HLS backend implementation for splitting attention heads.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return attribute definitions including HLS backend settings.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w()
```

Return the maximum ap_int width used by this operator.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Populate global C++ includes for code generation.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.defines"></a>

#### defines

```python
def defines(var)
```

Emit C++ type aliases and constant definitions.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data()
```

Emit C++ code to read numpy input data for cppsim.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl()
```

Emit C++ stream declarations for cppsim.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Emit C++ compute loop for head splitting.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm()
```

Emit C++ code to write output streams to numpy files.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.save_as_npy"></a>

#### save\_as\_npy

```python
def save_as_npy()
```

Emit C++ code for saving outputs as numpy (unused).

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Emit the top-level HLS function signature.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Emit HLS pragmas for interface synthesis.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Return interface names grouped by protocol.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls"></a>

## MergeMultiHeads\_hls Objects

```python
class MergeMultiHeads_hls(  # noqa: Class name does not follow
        # CapWords convention
        MergeMultiHeads,
        HLSBackend)
```

HLS backend implementation for merging attention heads.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return attribute definitions including HLS backend settings.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w()
```

Return the maximum ap_int width used by this operator.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Populate global C++ includes for code generation.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.defines"></a>

#### defines

```python
def defines(var)
```

Emit C++ type aliases and constant definitions.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data()
```

Emit C++ code to read numpy input data for cppsim.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl()
```

Emit C++ stream declarations for cppsim.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Emit C++ compute loop for head merging.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm()
```

Emit C++ code to write output streams to numpy files.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.save_as_npy"></a>

#### save\_as\_npy

```python
def save_as_npy()
```

Emit C++ code for saving outputs as numpy (unused).

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Emit the top-level HLS function signature.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Emit HLS pragmas for interface synthesis.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Return interface names grouped by protocol.

<a id="finn.custom_op.fpgadataflow.hwwhere"></a>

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

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Generate C++ code for calling the computation part of the operator.

Creates the main HLS computation call with proper RAM style directives
for thresholds and mask storage, along with necessary pragmas for
threshold arrays and storage binding.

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

Makes the top-level function a dataflow region and creates HLS interface
directives specifying how to create RTL ports for the top-level function
arguments in both C++ simulation and ipgen-blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Return the names of input and output interfaces grouped by protocol.

Collects interface names in a dictionary organized by protocol type
(clock, reset, AXI stream, etc.) for Verilog module generation.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.checksum\_hls

Module for checksum hls.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls"></a>

## CheckSum\_hls Objects

```python
class CheckSum_hls(HLSBackend, HWCustomOp)
```

Class that corresponds to custom_hls checksum function.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Return FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Return FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w()
```

Return ap int max w.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.npy_to_dynamic_output"></a>

#### npy\_to\_dynamic\_output

```python
def npy_to_dynamic_output(context)
```

Return npy to dynamic output.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.defines"></a>

#### defines

```python
def defines(var)
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data()
```

Return read npy data.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl()
```

Return strm decl.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm()
```

Return dataoutstrm.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Return verilog top module intf names.

<a id="finn.custom_op.fpgadataflow.hls.squeeze_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.concat\_hls

Module for concat hls.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls.StreamingConcat_hls"></a>

## StreamingConcat\_hls Objects

```python
class StreamingConcat_hls(StreamingConcat, HLSBackend)
```

Streaming concatenation node with dynamically generated HLS.
Only supports concatenating along the last axis.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls.StreamingConcat_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls.StreamingConcat_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls.StreamingConcat_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls.StreamingConcat_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls.StreamingConcat_hls.defines"></a>

#### defines

```python
def defines(var)
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls.StreamingConcat_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls.StreamingConcat_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls.StreamingConcat_hls.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.replicate_stream_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.crop\_hls

Module for crop hls.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls.Crop_hls"></a>

## Crop\_hls Objects

```python
class Crop_hls(Crop, HLSBackend)
```

Class for Crop hls.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls.Crop_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls.Crop_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls.Crop_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls.Crop_hls.defines"></a>

#### defines

```python
def defines(var)
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls.Crop_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls.Crop_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls.Crop_hls.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls.Crop_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.duplicatestreams\_hls

Module for duplicatestreams hls.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls"></a>

## DuplicateStreams\_hls Objects

```python
class DuplicateStreams_hls(DuplicateStreams, HLSBackend)
```

Class that corresponds to finn-hlslib function of the same name.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Verify node.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.defines"></a>

#### defines

```python
def defines(var)
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.timeout_condition"></a>

#### timeout\_condition

```python
def timeout_condition()
```

Return timeout condition.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.timeout_read_stream"></a>

#### timeout\_read\_stream

```python
def timeout_read_stream()
```

Return timeout read stream.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.elementwise\_binary\_hls

HLS backend implementation for elementwise binary operations.

This module provides HLS (High-Level Synthesis) implementations of elementwise
binary operations with support for various memory modes, broadcasting, and
parallel execution.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls"></a>

## ElementwiseBinaryOperation\_hls Objects

```python
class ElementwiseBinaryOperation_hls(  # CapWords convention
        ElementwiseBinaryOperation, HLSBackend)
```

HLS backend implementation of elementwise binary operations.

Supports various binary operations (add, subtract, multiply, etc.) with
configurable memory modes, broadcasting, and parallel execution units (PEs).

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Get node attribute types for this operator.

Returns
-------
dict
    Dictionary of node attribute names and their types.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w()
```

Get maximum ap_int width used in this operator.

Returns
-------
int
    Maximum bit width of any ap_int used in the operator.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.adapt_for_loop_body"></a>

#### adapt\_for\_loop\_body

```python
def adapt_for_loop_body(input_types)
```

Adapt elementwise binary operator for loop body execution.

When an elementwise operator is placed inside a loop, parameters that
are indexed per iteration (PARAMETER type) need to be received as
streaming inputs rather than embedded constants. This method changes
the lhs_style/rhs_style attributes from "const" to "input" as needed.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.code_generation_ipgen"></a>

#### code\_generation\_ipgen

```python
def code_generation_ipgen(model, fpgapart, clk) -> None
```

Generate c++ code and tcl script for ip generation.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Generate list of C++ includes for the top of generated code.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.generate_params"></a>

#### generate\_params

```python
def generate_params(model: ModelWrapper, path: str) -> None
```

Generate C++ parameters file for constant initializer inputs.

Parameters
----------
model : ModelWrapper
    The ONNX model wrapper.
path : str
    Path to the code generation directory.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.defines"></a>

#### defines

```python
def defines(var) -> None
```

Generate C++ type aliases, global constants and macro definitions.

Parameters
----------
var : str
    Variable name (currently unused).

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data() -> None
```

Generate C++ code for reading data from .npy files for C++ simulation testing.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl() -> None
```

Generate C++ code for declaring all streams involved in C++ simulation testing.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Generate C++ code for the computation part of the operator.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm() -> None
```

Generate C++ code for reading output stream and converting to numpy format.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.save_as_npy"></a>

#### save\_as\_npy

```python
def save_as_npy() -> None
```

Generate C++ code for saving simulation output to numpy format.

**Notes**:

  ----
  This is currently empty in all HLSBackends. Functionality is now
  integrated into dataoutstrm().

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Generate C++ function head for the IP block (used during synthesis).

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Generate C++ HLS pragmas for simulation and synthesis.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names() -> dict[str, list[str]]
```

Get the names of input and output interfaces grouped by protocol.

Returns
-------
dict
    Dictionary mapping protocol types to interface names.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Generate IPI (IP Integrator) code for Vivado block design integration.

Returns
-------
list
    List of TCL commands for IP integration.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.fold_input_for_npy"></a>

#### fold\_input\_for\_npy

```python
def fold_input_for_npy(inp_val: np.ndarray, ind: int) -> np.ndarray
```

Lay out an input for the cppsim npy file, widening broadcast operands.

A broadcast operand's folded inner axis is 1 but its stream word is PE
wide, so the cppsim feeder over-reads the scalar npy. Widen it to the
stream word, but only for an npy-fed operand (runtime input or
internal_decoupled const). An embedded const is read from params, not
the npy, so there is nothing to widen.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph) -> None
```

Execute this node in the given context.

Parameters
----------
context : dict
    Execution context mapping tensor names to numpy arrays.
graph : onnx.GraphProto
    The ONNX graph containing this node.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseAdd_hls"></a>

## ElementwiseAdd\_hls Objects

```python
@register_custom_op
class ElementwiseAdd_hls(ElementwiseBinaryOperation_hls,
                         elementwise_binary.ElementwiseAdd)
```

HLS implementation of elementwise addition operation.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseSub_hls"></a>

## ElementwiseSub\_hls Objects

```python
@register_custom_op
class ElementwiseSub_hls(  # CapWords convention
        ElementwiseBinaryOperation_hls, elementwise_binary.ElementwiseSub)
```

HLS implementation of elementwise subtraction operation.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseAbsDiff_hls"></a>

## ElementwiseAbsDiff\_hls Objects

```python
@register_custom_op
class ElementwiseAbsDiff_hls(  # CapWords convention
        ElementwiseBinaryOperation_hls, elementwise_binary.ElementwiseAbsDiff)
```

HLS implementation of elementwise absolute diff operation.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseMul_hls"></a>

## ElementwiseMul\_hls Objects

```python
@register_custom_op
class ElementwiseMul_hls(  # CapWords convention
        ElementwiseBinaryOperation_hls, elementwise_binary.ElementwiseMul)
```

HLS implementation of elementwise multiplication operation.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseDiv_hls"></a>

## ElementwiseDiv\_hls Objects

```python
@register_custom_op
class ElementwiseDiv_hls(  # CapWords convention
        ElementwiseBinaryOperation_hls, elementwise_binary.ElementwiseDiv)
```

HLS implementation of elementwise division operation.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseAnd_hls"></a>

## ElementwiseAnd\_hls Objects

```python
@register_custom_op
class ElementwiseAnd_hls(  # CapWords convention
        ElementwiseBinaryOperation_hls, elementwise_binary.ElementwiseAnd)
```

HLS implementation of elementwise logical AND operation.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseOr_hls"></a>

## ElementwiseOr\_hls Objects

```python
@register_custom_op
class ElementwiseOr_hls(  # CapWords convention
        ElementwiseBinaryOperation_hls, elementwise_binary.ElementwiseOr)
```

HLS implementation of elementwise logical OR operation.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseXor_hls"></a>

## ElementwiseXor\_hls Objects

```python
@register_custom_op
class ElementwiseXor_hls(  # CapWords convention
        ElementwiseBinaryOperation_hls, elementwise_binary.ElementwiseXor)
```

HLS implementation of elementwise logical XOR operation.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseEqual_hls"></a>

## ElementwiseEqual\_hls Objects

```python
@register_custom_op
class ElementwiseEqual_hls(  # CapWords convention
        ElementwiseBinaryOperation_hls, elementwise_binary.ElementwiseEqual)
```

HLS implementation of elementwise equality comparison operation.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseLess_hls"></a>

## ElementwiseLess\_hls Objects

```python
@register_custom_op
class ElementwiseLess_hls(  # CapWords convention
        ElementwiseBinaryOperation_hls, elementwise_binary.ElementwiseLess)
```

HLS implementation of elementwise less-than comparison operation.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseLessOrEqual_hls"></a>

## ElementwiseLessOrEqual\_hls Objects

```python
@register_custom_op
class ElementwiseLessOrEqual_hls(  # CapWords convention
        ElementwiseBinaryOperation_hls,
        elementwise_binary.ElementwiseLessOrEqual)
```

HLS implementation of elementwise less-than-or-equal comparison operation.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseGreater_hls"></a>

## ElementwiseGreater\_hls Objects

```python
@register_custom_op
class ElementwiseGreater_hls(  # CapWords convention
        ElementwiseBinaryOperation_hls, elementwise_binary.ElementwiseGreater)
```

HLS implementation of elementwise greater-than comparison operation.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseGreaterOrEqual_hls"></a>

## ElementwiseGreaterOrEqual\_hls Objects

```python
@register_custom_op
class ElementwiseGreaterOrEqual_hls(  # CapWords convention
        ElementwiseBinaryOperation_hls,
        elementwise_binary.ElementwiseGreaterOrEqual)
```

HLS implementation of elementwise greater-than-or-equal comparison operation.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBitwiseAnd_hls"></a>

## ElementwiseBitwiseAnd\_hls Objects

```python
@register_custom_op
class ElementwiseBitwiseAnd_hls(  # CapWords convention
        ElementwiseBinaryOperation_hls,
        elementwise_binary.ElementwiseBitwiseAnd)
```

HLS implementation of elementwise bitwise AND operation.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBitwiseOr_hls"></a>

## ElementwiseBitwiseOr\_hls Objects

```python
@register_custom_op
class ElementwiseBitwiseOr_hls(  # CapWords convention
        ElementwiseBinaryOperation_hls,
        elementwise_binary.ElementwiseBitwiseOr)
```

HLS implementation of elementwise bitwise OR operation.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBitwiseXor_hls"></a>

## ElementwiseBitwiseXor\_hls Objects

```python
@register_custom_op
class ElementwiseBitwiseXor_hls(  # CapWords convention
        ElementwiseBinaryOperation_hls,
        elementwise_binary.ElementwiseBitwiseXor)
```

HLS implementation of elementwise bitwise XOR operation.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBitShift_hls"></a>

## ElementwiseBitShift\_hls Objects

```python
@register_custom_op
class ElementwiseBitShift_hls(  # CapWords convention
        ElementwiseBinaryOperation_hls,
        elementwise_binary.ElementwiseBitShift)
```

HLS implementation of elementwise bit shift operation.

Supports both left and right bit shift operations based on the 'direction'
attribute.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBitShift_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> dict
```

Get node attribute types for bit shift operation.

Returns
-------
dict
    Dictionary of node attribute names and their types, including the
    direction attribute for selecting shift direction.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseMax_hls"></a>

## ElementwiseMax\_hls Objects

```python
@register_custom_op
class ElementwiseMax_hls(  # CapWords convention
        ElementwiseBinaryOperation_hls, elementwise_binary.ElementwiseMax)
```

HLS Implementation of the elementwise max operation.

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.fmpadding\_pixel\_hls

Module for fmpadding pixel hls.

<a id="finn.custom_op.fpgadataflow.hls.fmpadding_pixel_hls.FMPadding_Pixel_hls"></a>

## FMPadding\_Pixel\_hls Objects

```python
class FMPadding_Pixel_hls(FMPadding_Pixel, HLSBackend)
```

Class for FM Padding Pixel hls.

<a id="finn.custom_op.fpgadataflow.hls.fmpadding_pixel_hls.FMPadding_Pixel_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.fmpadding_pixel_hls.FMPadding_Pixel_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.fmpadding_pixel_hls.FMPadding_Pixel_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.fmpadding_pixel_hls.FMPadding_Pixel_hls.defines"></a>

#### defines

```python
def defines(var)
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.fmpadding_pixel_hls.FMPadding_Pixel_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.fmpadding_pixel_hls.FMPadding_Pixel_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.fmpadding_pixel_hls.FMPadding_Pixel_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.globalaccpool\_hls

Module for globalaccpool hls.

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls.GlobalAccPool_hls"></a>

## GlobalAccPool\_hls Objects

```python
class GlobalAccPool_hls(GlobalAccPool, HLSBackend)
```

Class that corresponds to finn-hlslib AccPool_Batch function.

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls.GlobalAccPool_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls.GlobalAccPool_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls.GlobalAccPool_hls.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Verify node.

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls.GlobalAccPool_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls.GlobalAccPool_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls.GlobalAccPool_hls.defines"></a>

#### defines

```python
def defines(var)
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls.GlobalAccPool_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls.GlobalAccPool_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.hwsoftmax\_hls

Module for hwsoftmax hls.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls"></a>

## HWSoftmax\_hls Objects

```python
class HWSoftmax_hls(HWSoftmax, HLSBackend)
```

Class for HW Softmax hls.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return the expected cycle count including per-vector stalls and pipeline overhead.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.defines"></a>

#### defines

```python
def defines(var)
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.timeout_value"></a>

#### timeout\_value

```python
def timeout_value()
```

Set timeout value for HLS functions defined for one clock cycle

<a id="finn.custom_op.fpgadataflow.hls.concat_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.iodma\_hls

Module for iodma hls.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls"></a>

## IODMA\_hls Objects

```python
class IODMA_hls(HLSBackend, HWCustomOp)
```

Class that corresponds to finn-hlslib DMA function(s).

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer node datatype.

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

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values()
```

Return number output values.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.defines"></a>

#### defines

```python
def defines(var)
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w()
```

Return the maximum width of any ap_int used in this module.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Return verilog top module intf names.

<a id="finn.custom_op.fpgadataflow.hls.pool_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.labelselect\_hls

Module for labelselect hls.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls"></a>

## LabelSelect\_hls Objects

```python
class LabelSelect_hls(LabelSelect, HLSBackend)
```

Class that corresponds to finn-hlslib LabelSelect_Batch function.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Verify node.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls.defines"></a>

#### defines

```python
def defines(var)
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data()
```

Return read npy data.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.layernorm\_hls

Module for layernorm hls.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls"></a>

## LayerNorm\_hls Objects

```python
class LayerNorm_hls(LayerNorm, HLSBackend)
```

Class for Layer Norm hls.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls.defines"></a>

#### defines

```python
def defines(var)
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls.timeout_value"></a>

#### timeout\_value

```python
def timeout_value()
```

Set timeout value for HLS functions defined for one clock cycle

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.lookup\_hls

Module for lookup hls.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls"></a>

## Lookup\_hls Objects

```python
class Lookup_hls(Lookup, HLSBackend)
```

Streaming elementwise HLS lookup, mapping indices to values.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.code_generation_ipgen"></a>

#### code\_generation\_ipgen

```python
def code_generation_ipgen(model, fpgapart, clk)
```

Generates c++ code and tcl script for ip generation.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.defines"></a>

#### defines

```python
def defines(var)
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm()
```

Return dataoutstrm.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.generate_params"></a>

#### generate\_params

```python
def generate_params(model, path)
```

Generate params.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w()
```

Return ap int max w.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.matrixvectoractivation\_hls

HLS backend implementation of the MatrixVectorActivation (MVAU) layer.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls"></a>

## MVAU\_hls Objects

```python
class MVAU_hls(MVAU, HLSBackend)
```

Corresponds to finn-hlslib MatrixVectorActivation_Batch function.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return node attribute types, combining MVAU and HLSBackend attributes.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart)
```

Calculates resource estimations for LUTs based on:
- FINN-R: An End-to-End Deep-Learning Framework for Fast
Exploration of Quantized Neural Networks
- M. Blott, T. B. Preusser, N. J. Fraser, G. Gambardella, K. O'Brien,
Y. Umuroglu, M. Leeser and K. Vissers
- 12. Sep 2018

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.dsp_estimation"></a>

#### dsp\_estimation

```python
def dsp_estimation(fpgapart)
```

Estimate the number of DSP slices used for the multiplications (0 if resType is lut).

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

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Populate the C++ includes for the generated HLS code.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.defines"></a>

#### defines

```python
def defines(var)
```

Emit C++ macro definitions for matrix dimensions, folding and datatypes.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data()
```

Emit C++ code that reads the input (and streamed weight) numpy data for cppsim.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl()
```

Emit C++ stream declarations for the input, weight and output streams.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Emit the C++ call to the finn-hlslib MVAU kernel for the selected mem_mode.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm()
```

Emit C++ code that writes the output stream to a numpy file for cppsim.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.save_as_npy"></a>

#### save\_as\_npy

```python
def save_as_npy()
```

Emit C++ code for saving outputs as numpy (unused, handled by dataoutstrm).

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Emit the top-level HLS function signature for the selected mem_mode.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Emit HLS interface, resource and array partition pragmas.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w()
```

Return the maximum ap_int width needed, accounting for the
weight stream and single-PE entries.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node via cppsim or rtlsim, handling weight
and threshold inputs per mem_mode.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model, datatype_only=False)
```

Minimize weight and threshold datatypes, with HLS-specific adjustments.

The HLS implementation uses the threshold datatype for comparisons.
When the threshold datatype is narrower than the accumulator datatype,
accumulator values get truncated, which can cause incorrect results.
To prevent this, ensure threshold datatype is at least as wide as
accumulator datatype.

Parameters
----------
datatype_only : bool
    If True, skip value-based minimization. See base class.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.instantiate_ip"></a>

#### instantiate\_ip

```python
def instantiate_ip(cmd)
```

Append Vivado IPI commands that instantiate the HLS IP for this node.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.outer\_shuffle\_hls

Module for outer shuffle hls.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.auto_size_simd"></a>

#### auto\_size\_simd

```python
def auto_size_simd(I_dim: int, SIMD: int) -> int | None
```

Return the smallest divisor d of I_dim such that d > SIMD.
if no such divisor exists, return None.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls"></a>

## OuterShuffle\_hls Objects

```python
class OuterShuffle_hls(OuterShuffle, HLSBackend)
```

Class for Outer Shuffle hls.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls.defines"></a>

#### defines

```python
def defines(var)
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls.timeout_value"></a>

#### timeout\_value

```python
def timeout_value()
```

Set timeout value for HLS functions defined for one clock cycle

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.pool\_hls

HLSBackend specialization for generic pooling operators:
MaxPool, AvgPool, AccPool and QuantAvgPool.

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

<a id="finn.custom_op.fpgadataflow.hls.pool_hls.Pool_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Get dictionary of custom node attributes with their types and default values.

<a id="finn.custom_op.fpgadataflow.hls.pool_hls.Pool_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

List include directives for generated HLS code.

<a id="finn.custom_op.fpgadataflow.hls.pool_hls.Pool_hls.defines"></a>

#### defines

```python
def defines(var)
```

Constant and type definitions for generated HLS code.

<a id="finn.custom_op.fpgadataflow.hls.pool_hls.Pool_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Generates the computational part of the HLS C++ code.

<a id="finn.custom_op.fpgadataflow.hls.pool_hls.Pool_hls.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Generate HLS pragmas to apply to the HLS C++ coede.

<a id="finn.custom_op.fpgadataflow.hls.pool_hls.Pool_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Blackbox function interface from which the IP will be generated.

<a id="finn.custom_op.fpgadataflow.hls.pool_hls.Pool_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node in HLS C++ simulation.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.replicate\_stream\_hls

Module for replicate stream hls.

<a id="finn.custom_op.fpgadataflow.hls.replicate_stream_hls.ReplicateStream_hls"></a>

## ReplicateStream\_hls Objects

```python
class ReplicateStream_hls(  # noqa: Class name does not follow
        # CapWords convention
        ReplicateStream,
        HLSBackend)
```

Class for Replicate Stream hls.

<a id="finn.custom_op.fpgadataflow.hls.replicate_stream_hls.ReplicateStream_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.replicate_stream_hls.ReplicateStream_hls.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w()
```

Return ap int max w.

<a id="finn.custom_op.fpgadataflow.hls.replicate_stream_hls.ReplicateStream_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.replicate_stream_hls.ReplicateStream_hls.defines"></a>

#### defines

```python
def defines(var)
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.replicate_stream_hls.ReplicateStream_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.replicate_stream_hls.ReplicateStream_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.replicate_stream_hls.ReplicateStream_hls.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.replicate_stream_hls.ReplicateStream_hls.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Return verilog top module intf names.

<a id="finn.custom_op.fpgadataflow.hls.unsqueeze_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.requant\_hls

Module for requant hls.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls"></a>

## Requant\_hls Objects

```python
class Requant_hls(Requant, HLSBackend)
```

HLS backend for Requant operation.

Computes: clip(round(x * scale + bias), min, max)

Scale and bias are embedded as constants in the generated HLS code.
Per-channel scale and bias are supported. When scale=1 and bias=0,
the generated code skips the unnecessary multiply/add operations.

Note: This backend is primarily for FLOAT32 inputs. For integer inputs,
prefer Requant_rtl which is more efficient.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Returns expected number of cycles for execution.

Adds a constant offset to account for HLS pipeline initialization overhead.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.generate_params"></a>

#### generate\_params

```python
def generate_params(model, path)
```

Generate scale and bias parameter arrays as HLS header file.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.defines"></a>

#### defines

```python
def defines(var)
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data()
```

Generate code for reading input data from .npy file.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl()
```

Generate stream declarations for C++ simulation.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm()
```

Generate code for writing output data to .npy file.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.save_as_npy"></a>

#### save\_as\_npy

```python
def save_as_npy()
```

Empty - output saving is handled in dataoutstrm.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node using cppsim or rtlsim.

Custom implementation that only passes input 0 (data), since scale and
bias are embedded as parameters in the generated code.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.split\_hls

Module for split hls.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls"></a>

## StreamingSplit\_hls Objects

```python
class StreamingSplit_hls(StreamingSplit, HLSBackend)
```

Streaming split node with dynamically generated HLS.
Only supports splitting along the last axis.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls.defines"></a>

#### defines

```python
def defines(var)
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls.timeout_condition"></a>

#### timeout\_condition

```python
def timeout_condition()
```

Return timeout condition.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls.timeout_read_stream"></a>

#### timeout\_read\_stream

```python
def timeout_read_stream()
```

Return timeout read stream.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls"></a>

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

Module for streamingdatawidthconverter hls.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls"></a>

## StreamingDataWidthConverter\_hls Objects

```python
class StreamingDataWidthConverter_hls(StreamingDataWidthConverter, HLSBackend)
```

Class that corresponds to finn-hlslib StreamingDataWidthConverter_Batch
function.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.get_iowidth_lcm"></a>

#### get\_iowidth\_lcm

```python
def get_iowidth_lcm()
```

Return the least common multiple of the input and output stream widths.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.needs_lcm"></a>

#### needs\_lcm

```python
def needs_lcm()
```

Return whether the widths are non-integer ratios, i.e. whether the HLS
implementation has to go through an intermediate LCM-wide stream.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.defines"></a>

#### defines

```python
def defines(var)
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl()
```

Return strm decl.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.streamingfifo\_hls

Module for streamingfifo hls.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls"></a>

## StreamingFIFO\_hls Objects

```python
class StreamingFIFO_hls(StreamingFIFO, HLSBackend)
```

HLS-based FIFO implementation. Currently only used as virtual FIFO for live FIFO-sizing.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Add global include for virtual FIFO implementation.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls.defines"></a>

#### defines

```python
def defines(var) -> None
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl()
```

Return strm decl.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Return verilog top module intf names.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.fmpadding_pixel_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.thresholding\_hls

HLS implementation of the Thresholding (multi-threshold activation) layer.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls"></a>

## Thresholding\_hls Objects

```python
class Thresholding_hls(Thresholding, HLSBackend)
```

Class that corresponds to finn-hls Thresholding_Batch function.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return node attribute types, adding mem_mode, ram_style and runtime_writeable_weights.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart)
```

Calculates BRAM cost if resource set to BRAM

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart)
```

Calculates URAM cost if resource set to URAM

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.bram_efficiency_estimation"></a>

#### bram\_efficiency\_estimation

```python
def bram_efficiency_estimation(fpgapart)
```

Return the fraction of estimated BRAM capacity actually used by thresholds.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation(fpgapart)
```

Return the fraction of estimated URAM capacity actually used by thresholds.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart)
```

Calculates LUT cost, taking memory resource type into account

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w()
```

Return the maximum ap_int width, including the threshold
stream in internal_decoupled mode.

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

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.generate_params"></a>

#### generate\_params

```python
def generate_params(model, path)
```

Write threshold parameter files (header or decoupled npy/dat) into the given path.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node via cppsim or rtlsim, including streamed thresholds if decoupled.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Populate the C++ includes for the generated HLS code.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.defines"></a>

#### defines

```python
def defines(var)
```

Emit C++ macro definitions for channel count, folding, steps and datatypes.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data()
```

Emit C++ code that reads the input (and streamed threshold) numpy data for cppsim.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl()
```

Emit C++ stream declarations for the input, threshold and output streams.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Emit the C++ call to the finn-hlslib Thresholding kernel for the selected mem_mode.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm()
```

Emit C++ code that writes the output stream to a numpy file for cppsim.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Emit the top-level HLS function signature for the selected mem_mode.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Emit HLS interface and resource pragmas for the selected mem_mode.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Construct and return the TCL for node instantiation in Vivado
IPI, adding a memstream if decoupled.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.get_op_and_param_counts"></a>

#### get\_op\_and\_param\_counts

```python
def get_op_and_param_counts()
```

Return a dictionary with the number of threshold parameters keyed by their bit width.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.ipgen_extra_directives"></a>

#### ipgen\_extra\_directives

```python
def ipgen_extra_directives()
```

Return a list of extra tcl directives for HLS synthesis.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model, datatype_only=False)
```

Minimize threshold datatype, with HLS-specific adjustments.

The HLS implementation uses the threshold datatype for comparisons.
When the threshold datatype is narrower than the input datatype,
input values get truncated, which can cause incorrect results.
To prevent this, ensure threshold datatype is at least as wide as
input datatype.

Parameters
----------
datatype_only : bool
    If True, skip value-based minimization. See base class.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.tlastmarker\_hls

Module for tlastmarker hls.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls"></a>

## TLastMarker\_hls Objects

```python
class TLastMarker_hls(HLSBackend, HWCustomOp)
```

Node that adds/removes AXI stream TLAST signals where needed. Its behavior
is transparent in node-by-node execution, only visible in IP-stitched rtlsim or
actual hardware.
This node  may be needed at the end of the network to signal a DMA write
(needed by the FINN PYNQ shell) or at the beginning to remove the end-of-burst
from DMA read.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: "NodeProto", **kwargs: Any) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> dict[
    str,
    tuple[str, bool, int | float | str | bool | npt.NDArray | list]
    | tuple[str, bool, int | float | str | bool | npt.NDArray | list, set
            | None],
]
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model: "ModelWrapper") -> NodeProto
```

Create shape compatible op.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: "ModelWrapper") -> None
```

Not supported for datatype inference.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data() -> None
```

Return read npy data.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm() -> None
```

Return dataoutstrm.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values() -> int
```

Return number output values.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return the input data type.

**Arguments**:

- `ind` - Input index (unused, kept for interface compatibility).
  

**Returns**:

  The QONNX data type for the input.
  

**Raises**:

- `FINNInternalError` - If dataType attribute is invalid.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return the output data type.

**Arguments**:

- `ind` - Output index (unused, kept for interface compatibility).
  

**Returns**:

  The QONNX data type for the output.
  

**Raises**:

- `FINNInternalError` - If dataType attribute is invalid.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(
        ind: int = 0) -> Sequence[int] | npt.NDArray[np.int_]
```

Return the normal (unfolded) input shape.

**Arguments**:

- `ind` - Input index (unused, kept for interface compatibility).
  

**Returns**:

  The normal input shape dimensions.
  

**Raises**:

- `FINNInternalError` - If normal_shape attribute is invalid or empty.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(
        ind: int = 0) -> Sequence[int] | npt.NDArray[np.int_]
```

Return the normal (unfolded) output shape.

**Arguments**:

- `ind` - Output index (unused, kept for interface compatibility).
  

**Returns**:

  Tuple containing the normal output shape dimensions.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[Literal[1], int, int]
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[Literal[1], int, int]
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl() -> None
```

Return strm decl.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names(
) -> dict[str, list[tuple[str, int]] | list[str]]
```

Return verilog top module intf names.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls"></a>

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

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.upsampler\_hls

Module for upsampler hls.

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls.UpsampleNearestNeighbour_hls"></a>

## UpsampleNearestNeighbour\_hls Objects

```python
class UpsampleNearestNeighbour_hls(UpsampleNearestNeighbour, HLSBackend)
```

Corresponds to finn-hlslib UpsampleNearestNeighbour function.
Upsampling is done with the Nearest Neighbour algorithm.
The layer expects square feature maps for the in and output.

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls.UpsampleNearestNeighbour_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls.UpsampleNearestNeighbour_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls.UpsampleNearestNeighbour_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls.UpsampleNearestNeighbour_hls.defines"></a>

#### defines

```python
def defines(var)
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls.UpsampleNearestNeighbour_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls.UpsampleNearestNeighbour_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction()
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls.UpsampleNearestNeighbour_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.vectorvectoractivation\_hls

Module for vectorvectoractivation hls.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls"></a>

## VVAU\_hls Objects

```python
class VVAU_hls(VVAU, HLSBackend)
```

Corresponds to finn-hlslib Vector_Vector_Activate_Batch function

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart)
```

Calculates resource estimations for LUTs based on:
- FINN-R: An End-to-End Deep-Learning Framework for Fast
Exploration of Quantized Neural Networks
- M. Blott, T. B. Preusser, N. J. Fraser, G. Gambardella, K. O'Brien,
Y. Umuroglu, M. Leeser and K. Vissers
- 12. Sep 2018

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.dsp_estimation"></a>

#### dsp\_estimation

```python
def dsp_estimation(fpgapart)
```

Return dsp estimation.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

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

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.global_includes"></a>

#### global\_includes

```python
def global_includes()
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.defines"></a>

#### defines

```python
def defines(var)
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data()
```

Return read npy data.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl()
```

Return strm decl.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.docompute"></a>

#### docompute

```python
def docompute()
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm()
```

Return dataoutstrm.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.save_as_npy"></a>

#### save\_as\_npy

```python
def save_as_npy() -> None
```

Save as npy.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model, datatype_only=False) -> BaseDataType
```

Minimize weight and threshold datatypes, with HLS-specific adjustments.

The HLS implementation uses the threshold datatype for comparisons.
When the threshold datatype is narrower than the accumulator datatype,
accumulator values get truncated, which can cause incorrect results.
To prevent this, ensure threshold datatype is at least as wide as
accumulator datatype.

Parameters
----------
datatype_only : bool
    If True, skip value-based minimization. See base class.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.instantiate_ip"></a>

#### instantiate\_ip

```python
def instantiate_ip(cmd)
```

Return instantiate ip.

<a id="finn.custom_op.fpgadataflow.hls.split_hls"></a>

---

## finn.custom\_op.fpgadataflow.hlsbackend

HLS backend implementation for FINN custom operations.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend"></a>

## HLSBackend Objects

```python
class HLSBackend(HWCustomOp, ABC)
```

HLSBackend class all custom ops that correspond to a finn-hlslib
function are using functionality of. Contains different functions every HLS
custom node should have. Some as abstract methods, these have to be filled
when writing a new HLS custom op node.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> dict[
    str,
    tuple[str, bool, int | float | str | bool | npt.NDArray | list]
    | tuple[str, bool, int | float | str | bool | npt.NDArray | list, set
            | None],
]
```

Return dictionary of node attribute types and properties.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.find_subcore_path"></a>

#### find\_subcore\_path

```python
def find_subcore_path() -> list[str] | None
```

Return the simulation source folders of subcore IPs generated by Vitis HLS (if any).

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.get_all_verilog_paths"></a>

#### get\_all\_verilog\_paths

```python
def get_all_verilog_paths() -> list[str]
```

Return list of all folders containing Verilog code for this node.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.get_all_verilog_filenames"></a>

#### get\_all\_verilog\_filenames

```python
def get_all_verilog_filenames(abspath: bool = False) -> list[str]
```

Return list of all Verilog files used for this node.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.prepare_rtlsim"></a>

#### prepare\_rtlsim

```python
def prepare_rtlsim(behav: bool = False) -> None
```

Create a xsi emulation library for the RTL code generated
for this node, sets the rtlsim_so attribute to its path.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.code_generation_ipgen"></a>

#### code\_generation\_ipgen

```python
def code_generation_ipgen(model: "ModelWrapper", fpgapart: str,
                          clk: float) -> None
```

Generate C++ code and TCL script for IP generation.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.ipgen_default_directives"></a>

#### ipgen\_default\_directives

```python
def ipgen_default_directives() -> list[str]
```

Return list of default HLS synthesis directives.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.ipgen_extra_directives"></a>

#### ipgen\_extra\_directives

```python
def ipgen_extra_directives() -> list[str]
```

Return a list of extra TCL directives for HLS synthesis.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.ipgen_singlenode_code"></a>

#### ipgen\_singlenode\_code

```python
def ipgen_singlenode_code(fpgapart: str | None = None) -> None
```

Build the bash script for IP generation using the CallHLS utility.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.code_generation_cppsim"></a>

#### code\_generation\_cppsim

```python
def code_generation_cppsim(model: ModelWrapper) -> None
```

Generate C++ code for simulation (cppsim).

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Construct and return the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.compile_singlenode_code"></a>

#### compile\_singlenode\_code

```python
def compile_singlenode_code() -> None
```

Build bash script for compilation using CppBuilder and execute to produce executable.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.npy_to_dynamic_output"></a>

#### npy\_to\_dynamic\_output

```python
def npy_to_dynamic_output(context: dict[str, np.ndarray]) -> None
```

Read output.npy file generated from cppsim and place into context dictionary.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.exec_precompiled_singlenode_model"></a>

#### exec\_precompiled\_singlenode\_model

```python
def exec_precompiled_singlenode_model() -> None
```

Execute precompiled executable.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.hls_sname"></a>

#### hls\_sname

```python
def hls_sname() -> Literal["V"]
```

Get the naming convention used by Vitis HLS for stream signals
Example: the TDATA for a stream called "out" would be out_V_TDATA.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.fold_input_for_npy"></a>

#### fold\_input\_for\_npy

```python
def fold_input_for_npy(inp_val: np.ndarray, ind: int) -> np.ndarray
```

Lay an input tensor out into the folded shape written to the npy that
feeds cppsim/rtlsim. Overridable seam for ops whose npy layout differs
from the folded shape.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node in specified mode (cppsim or rtlsim).

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.global_includes"></a>

#### global\_includes

```python
@abstractmethod
def global_includes() -> None
```

Set the global includes for c++ code that has to be generated
for cppsim or rtlsim, is member function of HLSBackend class but has to
be filled by every node.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.defines"></a>

#### defines

```python
@abstractmethod
def defines(var: str) -> None
```

Set the define commands for c++ code that has to be generated
for cppsim or rtlsim, is member function of HLSBackend class but has to
be filled by every node.

var: makes it possible to reuse the function for different c++ code generation.
I.e. if set to "ipgen" in MatrixVectorActivation additional PRAGMA defines are
added.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data() -> None
```

Generate commands for reading data from .npy file in C++.
Might need to be overwritten depending on CustomOp.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.strm_decl"></a>

#### strm\_decl

```python
def strm_decl() -> None
```

Generate commands for stream declaration in C++.
Might need to be overwritten depending on CustomOp.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.docompute"></a>

#### docompute

```python
@abstractmethod
def docompute() -> None
```

Generate the commands for the computational part of the
c++ code, is member function of HLSBackend class but has to be filled
by every node.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm() -> None
```

Generate commands for reading out data from C++ and converting to npy format.
Might need to be overwritten depending on CustomOp.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.save_as_npy"></a>

#### save\_as\_npy

```python
def save_as_npy() -> None
```

Generate commands for saving data in .npy file in C++.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.blackboxfunction"></a>

#### blackboxfunction

```python
@abstractmethod
def blackboxfunction() -> None
```

Generate a blackbock function in c++ from which an IP block
will be generated, is member function of HLSBackend class but has to be filled
by every node.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Generate pragma commands in C++.
Might need to be overwritten depending on CustomOp.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w() -> int
```

Return the maximum width of any ap_int used in this module. Used to set the
AP_INT_MAX_W definition for HLS.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.timeout_value"></a>

#### timeout\_value

```python
def timeout_value() -> None
```

Set timeout value for HLS functions defined for one clock cycle.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.timeout_condition"></a>

#### timeout\_condition

```python
def timeout_condition() -> None
```

Set timeout condition for HLS functions defined for one clock cycle.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.timeout_read_stream"></a>

#### timeout\_read\_stream

```python
def timeout_read_stream() -> None
```

Set reading output stream procedure for HLS functions defined for one clock cycle.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls"></a>

---

## finn.custom\_op.fpgadataflow.hwcustomop

Base class for hardware custom operations in FINN dataflow architecture.

This module provides the HWCustomOp base class for custom operations that can be
implemented using HLS or RTL backends in FPGA dataflow architectures.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp"></a>

## HWCustomOp Objects

```python
class HWCustomOp(CustomOp)
```

HWCustomOp class all custom ops that can be implemented with either
HLS or RTL backend are based on. Contains different functions every fpgadataflow
custom node should have. Some as abstract methods, these have to be filled
when writing a new fpgadataflow custom op node.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize HWCustomOp with an ONNX node.

**Arguments**:

- `onnx_node` - The ONNX node to wrap.
- `**kwargs` - Additional keyword arguments passed to parent class.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> dict[
    str,
    tuple[str, bool, int | float | str | bool | np.ndarray | list]
    | tuple[str, bool, int | float | str | bool | np.ndarray | list, set
            | None],
]
```

Return node attribute types for HWCustomOp.

**Returns**:

  Dictionary mapping attribute names to their type specifications.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model: "ModelWrapper") -> NodeProto
```

Make a shape compatible operation.

**Arguments**:

- `model` - The model wrapper containing this node.
  

**Returns**:

  The ONNX node for the shape compatible operation.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_verilog_top_module_name"></a>

#### get\_verilog\_top\_module\_name

```python
def get_verilog_top_module_name() -> str
```

Return the Verilog top module name for this node.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names(
) -> dict[str, list[tuple[str, int]] | list[str]]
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
def get_rtlsim() -> "SimEngine"
```

Return a xsi wrapper for the emulation library for this node.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.close_rtlsim"></a>

#### close\_rtlsim

```python
def close_rtlsim(sim: "SimEngine") -> None
```

Close and free up resources for rtlsim.

**Arguments**:

- `sim` - The RTL simulation object to close.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.node_res_estimation"></a>

#### node\_res\_estimation

```python
def node_res_estimation(fpgapart: str) -> dict[str, int | float]
```

Return summarized resource estimation of BRAMs and LUTs of the node as a dictionary.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.bram_efficiency_estimation"></a>

#### bram\_efficiency\_estimation

```python
def bram_efficiency_estimation(fpgapart: str) -> float
```

Estimate BRAM efficiency.

Returns actual parameter storage needed divided by the allocated BRAM
storage (from estimation).

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation(fpgapart: str) -> float
```

Estimate URAM efficiency.

Returns actual parameter storage needed divided by the allocated URAM
storage (from estimation).

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart: str) -> int
```

Estimate BRAM resource usage.

Member function of HWCustomOp class that must be implemented by every node.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart: str) -> int
```

Estimate UltraRAM resource usage.

Member function of HWCustomOp class that must be implemented by every node.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart: str) -> int
```

Estimate LUT resource usage.

Member function of HWCustomOp class that must be implemented by every node.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.dsp_estimation"></a>

#### dsp\_estimation

```python
def dsp_estimation(fpgapart: str) -> int
```

Estimate DSP resource usage.

Member function of HWCustomOp class that must be implemented by every node.

**Arguments**:

- `fpgapart` - Target FPGA part string.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Estimate expected cycles for set folding.

Member function of HWCustomOp class that must be implemented by every node.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_op_and_param_counts"></a>

#### get\_op\_and\_param\_counts

```python
def get_op_and_param_counts() -> dict[str, int]
```

Return a dictionary with number of ops needed per inference.

Returns number of ops needed per inference for this layer as well as
parameter count (weights, thresholds, etc.). Entries should be in the
format: {op_<optype> : <count>, param_<paramtype>: <count>}.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.reset_rtlsim"></a>

#### reset\_rtlsim

```python
def reset_rtlsim(sim: "SimEngine") -> None
```

Set reset input in finnxsi to zero, toggle the clock and set it back to one.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.rtlsim_multi_io"></a>

#### rtlsim\_multi\_io

```python
def rtlsim_multi_io(sim: "SimEngine",
                    io_dict: dict[str, dict[str, list[int]]],
                    sname: str = "_V") -> None
```

Run rtlsim for this node, supports multiple i/o streams.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.verify_node"></a>

#### verify\_node

```python
def verify_node() -> Any
```

Can be implemented to verify that all attributes the node needs
are there and that particular attributes are set correctly. Can also
check if the number of inputs is equal to the expected number.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.generate_params"></a>

#### generate\_params

```python
def generate_params(model: "ModelWrapper",
                    path: str | Path,
                    fpgapart: str | None = None) -> None
```

Generate parameters (i.e. weights and thresholds). ``fpgapart`` is only
consumed by nodes whose parameter layout depends on the target device (e.g.
Requant, which resolves the DSP version from it).

Member function of HWCustomOp class that must be implemented by every node
that needs to generate parameters.

**Arguments**:

- `model` - The model wrapper containing this node.
- `path` - Path where parameters should be generated.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values() -> int
```

Get the number of expected output values.

Member function of HWCustomOp class that must be implemented by every node.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_input_datatype"></a>

#### get\_input\_datatype

```python
@abstractmethod
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of input stream ind.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_output_datatype"></a>

#### get\_output\_datatype

```python
@abstractmethod
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of output stream ind.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
@abstractmethod
def get_normal_input_shape(
        ind: int = 0) -> Sequence[int] | npt.NDArray[np.int_]
```

Return normal input shape if implemented.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
@abstractmethod
def get_normal_output_shape(
        ind: int = 0) -> Sequence[int] | npt.NDArray[np.int_]
```

Return folded output shape if implemented.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
@abstractmethod
def get_folded_input_shape(
        ind: int = 0) -> Sequence[int] | npt.NDArray[np.int_]
```

Return folded input shape (according to synapse folding), if implemented.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
@abstractmethod
def get_folded_output_shape(
        ind: int = 0) -> Sequence[int] | npt.NDArray[np.int_]
```

Return folded output shape (according to neuron folding), if implemented.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_instream_width"></a>

#### get\_instream\_width

```python
@abstractmethod
def get_instream_width(ind: int = 0) -> int
```

Return input stream width, if implemented.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_outstream_width"></a>

#### get\_outstream\_width

```python
@abstractmethod
def get_outstream_width(ind: int = 0) -> int
```

Return output stream width, if implemented.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_instream_width_padded"></a>

#### get\_instream\_width\_padded

```python
def get_instream_width_padded(ind: int = 0) -> int
```

Return input stream width padded to a multiple of 8.

This is required by the AXI Stream spec.

**Arguments**:

- `ind` - Input index (default: 0).

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_outstream_width_padded"></a>

#### get\_outstream\_width\_padded

```python
def get_outstream_width_padded(ind: int = 0) -> int
```

Return output stream width padded to a multiple of 8.

This is required by the AXI Stream spec.

**Arguments**:

- `ind` - Output index (default: 0).

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.calc_tmem"></a>

#### calc\_tmem

```python
def calc_tmem() -> int
```

Calculate and returns the TMEM.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.calc_wmem"></a>

#### calc\_wmem

```python
def calc_wmem() -> int
```

Calculate and returns the WMEM.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.generate_hdl_memstream"></a>

#### generate\_hdl\_memstream

```python
def generate_hdl_memstream(fpgapart: str,
                           pumped_memory: int = 0,
                           name: str | None = None,
                           depth: int | None = None,
                           width: int | None = None,
                           init_file: str | None = None,
                           ram_style: str | None = None) -> None
```

Helper function to generate verilog code for memstream component.
Currently utilized by MVAU, VVAU, HLS Thresholding and RTL Requant layer.

By default a single memstream wrapper named after the node is emitted,
with depth/width/init_file/ram_style derived from the node. Callers that
need more than one memstreamer (e.g. RTL Requant streams scale and bias
separately) can pass explicit ``name``, ``depth``, ``width``,
``init_file`` and ``ram_style`` to emit a named streamer without relying
on the op-specific defaults.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.generate_hdl_fetch_weights"></a>

#### generate\_hdl\_fetch\_weights

```python
def generate_hdl_fetch_weights() -> None
```

Generate verilog code for fetch_weights component.
Currently utilized by MVAU and Elementwise layers.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.generate_hdl_dynload"></a>

#### generate\_hdl\_dynload

```python
def generate_hdl_dynload() -> None
```

Generate HDL for dynamic load wrapper.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.adapt_for_loop_body"></a>

#### adapt\_for\_loop\_body

```python
def adapt_for_loop_body(input_types: "list[LoopBodyInputType]") -> None
```

Called by LoopRolling transformation to allow operators to adapt their
attributes when being placed inside a loop body.

This base implementation does nothing. Operators that need to modify
their behavior when placed in loops should override this method.

**Arguments**:

- `input_types` - List of LoopBodyInputType values for each input,
  indicating whether inputs are ACTIVATION, CONSTANT,
  PARAMETER, etc.
  

**Example**:

  If an operator has a parameter that becomes a streamed input
  in a loop context (PARAMETER type), it might need to change
  an attribute like `rhs_style` from "const" to "input".

<a id="finn.custom_op.fpgadataflow.upsampler"></a>

---

## finn.custom\_op.fpgadataflow.hwsoftmax

Module for hwsoftmax.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax"></a>

## HWSoftmax Objects

```python
class HWSoftmax(HWCustomOp)
```

Abstraction layer for HW implementation of SoftMax layers.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.reshape"></a>

---

## finn.custom\_op.fpgadataflow.hwwhere

Hardware abstraction layer for the elementwise Where operation.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere"></a>

## HWWhere Objects

```python
class HWWhere(HWCustomOp)
```

Elementwise ONNX Where with multidirectional broadcasting.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return node attribute types, adding shape, rank, PE,
datatype and ram_style attributes.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return the unfolded shape of input `ind`.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return the folded shape of input `ind`.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return the unfolded output shape.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return the folded output shape.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model)
```

Check the input shapes and return a constant-shape op for the output.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer and set the condition, input and output datatypes from the model tensors.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_condition_datatype"></a>

#### get\_condition\_datatype

```python
def get_condition_datatype()
```

Return the FINN DataType of the condition input.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Return the FINN DataType of input `ind` (condition for 0, inputDataType for 1 and 2).

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Return the FINN DataType of the output (defaults to the X input datatype).

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return the width of input stream `ind` in bits.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return the width of the output stream in bits.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values()
```

Return the number of output stream words per frame.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return the expected cycle count from the longest input stream plus the output stream.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node in Python using numpy.where.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart)
```

Estimate the number of BRAMs used by the input replay buffers.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart)
```

Estimate the number of URAMs used by the input replay buffers.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.bram_efficiency_estimation"></a>

#### bram\_efficiency\_estimation

```python
def bram_efficiency_estimation(fpgapart)
```

Return the fraction of estimated BRAM capacity actually used by the buffers.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation(fpgapart)
```

Return the fraction of estimated URAM capacity actually used by the buffers.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart)
```

Estimate the LUTs used for selection logic and LUTRAM-backed buffers.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_op_and_param_counts"></a>

#### get\_op\_and\_param\_counts

```python
def get_op_and_param_counts()
```

Return a dictionary with the number of where operations per inference.

<a id="finn.custom_op.fpgadataflow.crop"></a>

---

## finn.custom\_op.fpgadataflow.inner\_shuffle

Module for inner shuffle.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle"></a>

## InnerShuffle Objects

```python
class InnerShuffle(HWCustomOp)
```

Abstraction layer for the Parallel 2D transpose.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Return input datatype.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Return output datatype.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Estimate cycles for the double-buffered InnerShuffle RTL.

The RTL uses two BRAM banks with page_size = I*J/SIMD. The first page
must be fully written before reads can begin, adding one extra page of
latency beyond the streaming throughput. Empirically verified to match
cycles_rtlsim within atol=10.

<a id="finn.custom_op.fpgadataflow.thresholding"></a>

---

## finn.custom\_op.fpgadataflow.labelselect

Module for labelselect.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect"></a>

## LabelSelect Objects

```python
class LabelSelect(HWCustomOp)
```

Abstraction layer for HW implementation of LabelSelect

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer node datatype.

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

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values()
```

Return number output values.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.hwsoftmax"></a>

---

## finn.custom\_op.fpgadataflow.layernorm

Module for layernorm.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm"></a>

## LayerNorm Objects

```python
class LayerNorm(HWCustomOp)
```

Abstraction layer for HW implementation of the LayerNorm layer.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return folded output shape.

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

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.outer_shuffle"></a>

---

## finn.custom\_op.fpgadataflow.lookup

Module for lookup.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup"></a>

## Lookup Objects

```python
class Lookup(HWCustomOp)
```

Abstraction layer for HW implementation of streaming elementwise lookup,
mapping indices to values.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Return input datatype.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Return output datatype.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart)
```

Return bram estimation.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart)
```

Return uram estimation.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.bram_efficiency_estimation"></a>

#### bram\_efficiency\_estimation

```python
def bram_efficiency_estimation(fpgapart)
```

Return bram efficiency estimation.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation(fpgapart)
```

Return uram efficiency estimation.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart)
```

Return lut estimation (for distributed lookup table storage).

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model, datatype_only=False)
```

Minimize embedding datatype based on actual values.

Parameters
----------
datatype_only : bool
    If True, skip value-based analysis and return current datatype.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Return the names of the interface signals for the verilog top module.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator"></a>

---

## finn.custom\_op.fpgadataflow.matrixvectoractivation

Matrix-Vector-Activation Unit (MVAU) hardware custom op base class.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU"></a>

## MVAU Objects

```python
class MVAU(HWCustomOp)
```

Abstraction layer for HW implementation of MatrixVectorActivation layers.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return node attribute types for folding, datatypes, memory and weight infrastructure.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node in Python via (xnorpopcount) matmul and optional multithresholding.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Verify the node attributes, inputs and outputs and return a list of info messages.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer and set the input, weight and output datatypes from the model tensors.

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

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return the width of input stream `ind` (activations or weights) in bits.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return the width of the output stream in bits.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return the folded shape of input `ind` (activations or weights).

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return the folded output shape.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return the unfolded shape of input `ind` (activations or weights).

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return the unfolded output shape.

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

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart)
```

Estimate the number of URAMs used for weight storage.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart)
```

Calculates resource estimation for BRAM based on:
- FINN-R: An End-to-End Deep-Learning Framework for Fast
Exploration of Quantized Neural Networks
- M. Blott, T. B. Preusser, N. J. Fraser, G. Gambardella, K. O'Brien,
Y. Umuroglu, M. Leeser and K. Vissers
- 12. Sep 2018

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.bram_efficiency_estimation"></a>

#### bram\_efficiency\_estimation

```python
def bram_efficiency_estimation(fpgapart)
```

Return the fraction of estimated BRAM capacity actually used by weights.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation(fpgapart)
```

Function for URAM efficiency estimation: actual parameter storage
needed divided by the allocated URAM storage (from estimation).

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.adapt_for_loop_body"></a>

#### adapt\_for\_loop\_body

```python
def adapt_for_loop_body(input_types)
```

Adapt the MVAU for loop body execution.

When the weight tensor (input[1]) is indexed per iteration (PARAMETER
type), the weights must be streamed from external memory over the
AXI-MM interface. That path only exists in the RTL backend
(MVAU_rtl overrides this method to set mem_mode "external_mem").
The abstract HW op and the HLS backend cannot stream loop weights, so
reaching this base implementation with a streamed weight input is an
error: the node must be specialized to MVAU_rtl before loop rolling.

LoopRolling flags nodes with a per-iteration indexed weight by setting
mlo_max_iter (on the consumer of each PARAMETER loop input), so key off
that per-node signal rather than the positional loop signature.

NOTE: LoopRolling swallows KeyError/AttributeError from this hook, so
this deliberately raises a plain Exception to surface loudly.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return the expected cycle count given the folding configuration and tiling factor.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.minimize_accumulator_width"></a>

#### minimize\_accumulator\_width

```python
def minimize_accumulator_width(model, datatype_only=False)
```

Minimize the accumulator bit width according to the weight values,
input data types, and size of dot product.

Parameters
----------
datatype_only : bool
    If True, use worst-case datatype bounds instead of actual weight values.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model, datatype_only=False)
```

Minimize the bit width based on the values of the weights.

Parameters
----------
datatype_only : bool
    If True, skip value-based minimization.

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

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.generate_params"></a>

#### generate\_params

```python
def generate_params(model, path)
```

Write weight and threshold parameter files for the
selected mem_mode into the given path.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_op_and_param_counts"></a>

#### get\_op\_and\_param\_counts

```python
def get_op_and_param_counts()
```

Return a dictionary with MAC operation, weight and threshold parameter counts.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Return the top-level interface names grouped by protocol for the selected mem_mode.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.generate_infra_hdl"></a>

#### generate\_infra\_hdl

```python
def generate_infra_hdl(fpgapart)
```

Generate the weight-infrastructure HDL (dynamic load / external-memory
fetch / on-chip memstream) for the streamed weight mem_modes. Shared by
the HLS and RTL MVAU backends; the compute-core HDL is generated by each
backend separately (RTLBackend.generate_hdl / HLSBackend codegen).

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Construct and return the TCL for node instantiation in
Vivado IPI, including weight infra.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_weight_mem_bytes"></a>

#### get\_weight\_mem\_bytes

```python
def get_weight_mem_bytes()
```

Return (size, offs) in bytes for one layer's weight matrix.
The DDR image is DMA-word-aligned: each DATA_BITS-wide bus word holds
DMA_PE = DATA_BITS // WEIGHT_WIDTH whole elements (top bits zero-padded),
so the per-layer size is ceil(MH*MW / DMA_PE) bus words. That is already
bus-aligned, so offs == size == LAYER_OFFS in fetch_weights.sv.

<a id="finn.custom_op.fpgadataflow.requant"></a>

---

## finn.custom\_op.fpgadataflow.outer\_shuffle

OuterShuffle custom op and simulation helpers.

<a id="finn.custom_op.fpgadataflow.outer_shuffle._NestSim"></a>

## \_NestSim Objects

```python
class _NestSim()
```

Simulate the Nest<R, W, N, C, V...> HLS template from input_gen.hpp.

Models the read-pointer and free-pointer update logic of the HLS reorder
buffer, including loop termination and counter reset behavior.

<a id="finn.custom_op.fpgadataflow.outer_shuffle._NestSim.__init__"></a>

#### \_\_init\_\_

```python
def __init__(R, W, *rest)
```

Initialize the nested loop simulation state.

<a id="finn.custom_op.fpgadataflow.outer_shuffle._NestSim.tick"></a>

#### tick

```python
def tick()
```

Advance the simulation by one step and return increments.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle"></a>

## OuterShuffle Objects

```python
class OuterShuffle(HWCustomOp)
```

Abstraction layer for HW OuterShuffle (rearrange and transpose) layers.
Only permutations that do not effect the inner most dimensions are feasible

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize the OuterShuffle custom op wrapper.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return the node attribute schema for OuterShuffle.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return the non-folded input shape.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return the non-folded output shape.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the outer shuffle using numpy reshape/transpose.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Return the input datatype.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer and propagate the node datatype.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Validate node attributes and shapes (not implemented).

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return the input stream width in bits.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return the output stream width in bits.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Return the output datatype.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return the folded output shape for SIMD streaming.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return the folded input shape for SIMD streaming.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Estimate cycles by simulating the input_gen HLS pipeline.

Derives all parameters from transpose_in_shape, perm, and SIMD:
- output shape: apply perm to input shape
- loop coefficients: input strides permuted by perm
- buffer size: power-of-2 >= max_rp_retract + WP_DELAY + 2

The HLS pipeline has three stall sources:
1. WP_DELAY (=4): write-pointer pipeline latency before reads begin
2. Read stalls: consumer waits for data (rp >= wp_delayed)
3. Write stalls: producer blocked by full buffer (wp - fp >= buf_size)

When buf_size > 262144 (URAM), pipeline II=3 due to read latency.

<a id="finn.custom_op.fpgadataflow.pad1d"></a>

---

## finn.custom\_op.fpgadataflow.pad1d

Hardware abstraction layer for one-dimensional token stream padding.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D"></a>

## Pad1D Objects

```python
class Pad1D(HWCustomOp)
```

One-dimensional padding for token streams.

The first input is the streamed token sequence with shape
``(1, NumTokens, NumChannels)``. Optional second and third inputs provide
left and right padding data. Each pad input can be a single token
``(1, 1, NumChannels)`` to be repeated, or a full pad sequence
``(1, PadLeft/PadRight, NumChannels)``.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return node attribute types, adding token, channel,
padding, SIMD and datatype attributes.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return the unfolded shape of input `ind` (tokens or pad data).

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return the folded shape of input `ind` (only the token input is folded by SIMD).

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return the unfolded output shape with padding added to the token dimension.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return the folded output shape.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model)
```

Check the input and pad shapes and return a constant-shape op for the output.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer and set the input, pad and output datatypes from the model tensors.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Assert that the size, padding and SIMD attributes are valid.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Return the FINN DataType of the input.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Return the FINN DataType of the output (defaults to the input datatype).

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return the width of input stream `ind` in bits (0 for pad inputs).

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return the width of the output stream in bits.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return the expected cycle count (one per output stream word).

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node in Python by concatenating pad values around the input tokens.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart)
```

Return the number of BRAMs used (none).

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart)
```

Estimate the LUTs used for control logic and pad data storage.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_op_and_param_counts"></a>

#### get\_op\_and\_param\_counts

```python
def get_op_and_param_counts()
```

Return a dictionary with the number of stored pad token parameters.

<a id="finn.custom_op.fpgadataflow.hwcustomop"></a>

---

## finn.custom\_op.fpgadataflow.pool

HWCustomOp for generic pooling operators MaxPool, AvgPool, AccPool and QuantAvgPool.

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

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Get dictionary of custom node attributes with their types and default values.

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

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return shape of the input tensor.

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return shape of the folded input tensor.

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return shape of the output tensor.

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return shape of the folded output tensor.

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return estimation of expected cycles for set folding.

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Width of the input stream.

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Width of the output stream.

<a id="finn.custom_op.fpgadataflow.pool.Pool.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infers the datatype of the output from the node attribute.

<a id="finn.custom_op.fpgadataflow.pool.Pool.minimize_accumulator_width"></a>

#### minimize\_accumulator\_width

```python
def minimize_accumulator_width(model, datatype_only=False)
```

Tighten the accumulator (and, for the accumulating FINN+ pools, the output)
datatype to the range reachable from the current input datatype. The output type
is first set when the operator is inferred, which may happen before the input
datatype has been minimized. QuantAvgPool keeps its OutputDataType and only gets
AccumBits (Xilinx#1701). datatype_only is not used: Pool has no weights and always
uses the datatype bounds.

<a id="finn.custom_op.fpgadataflow.pool.Pool.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Verifies the node configuration attributes.

<a id="finn.custom_op.fpgadataflow.pool.Pool.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Executes the node with inputs from context writing outputs to context.

<a id="finn.custom_op.fpgadataflow.pwpolyf"></a>

---

## finn.custom\_op.fpgadataflow.pwpolyf

Hardware abstraction layer for piecewise polynomial activation functions.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF"></a>

## PWPolyF Objects

```python
class PWPolyF(HWCustomOp)
```

HW op for piecewise polynomial activations (GELU, SiLU, Sigmoid, Tanh).

Element-wise FP32, coefficients baked into RTL.  No weights.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return node attribute types for the function, segmentation, folding and datatypes.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_num_segments"></a>

#### get\_num\_segments

```python
def get_num_segments()
```

Return the number of polynomial segments derived from K.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model)
```

Return a constant-shape op for the output.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Assert FLOAT32 input and set the input and output datatypes accordingly.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Verify the backend, function, folding and datatype
attributes and return info messages.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return the width of the input stream in bits.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return the width of the output stream in bits.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return the folded input shape.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return the folded output shape (same as input).

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return the unfolded input shape.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return the unfolded output shape (same as input).

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return the expected cycle count (one per output stream word).

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart)
```

Estimate the LUTs used per FMA stage and PE.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart)
```

Estimate the RAMB18s used for the per-stage coefficient ROMs.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart)
```

Return the number of URAMs used (none).

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.dsp_estimation"></a>

#### dsp\_estimation

```python
def dsp_estimation(fpgapart=None)
```

Estimate the DSPs used (one per FMA stage and PE).

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node in Python via segment lookup, Horner evaluation and clamping.

<a id="finn.custom_op.fpgadataflow.squeeze"></a>

---

## finn.custom\_op.fpgadataflow.replicate\_stream

Module for replicate stream.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream"></a>

## ReplicateStream Objects

```python
class ReplicateStream(HWCustomOp)
```

Class for Replicate Stream.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.num"></a>

#### num

```python
@property
def num()
```

Return num.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.dtype"></a>

#### dtype

```python
@property
def dtype()
```

Return dtype.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.num_elems"></a>

#### num\_elems

```python
@property
def num_elems()
```

Return num elems.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.pe"></a>

#### pe

```python
@property
def pe()
```

Return pe.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.num_inputs"></a>

#### num\_inputs

```python
@property
def num_inputs()
```

Return num inputs.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model: ModelWrapper)
```

Create shape compatible op.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper)
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Verify node.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Return input datatype.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Return output datatype.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values()
```

Return number output values.

<a id="finn.custom_op.fpgadataflow.replicate_stream.ReplicateStream.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.inner_shuffle"></a>

---

## finn.custom\_op.fpgadataflow.requant

Module for requant.

<a id="finn.custom_op.fpgadataflow.requant.Requant"></a>

## Requant Objects

```python
class Requant(HWCustomOp)
```

Abstraction layer for HW implementation of Requantization.

Requantization computes: clip(round(x * scale + bias), min, max)

This is an alternative to Thresholding for cases where the thresholds
are uniformly spaced. Instead of comparing against N thresholds, we
compute the output directly using a multiply-add operation.

Inputs:
    input[0]: Data tensor to requantize
    input[1]: Scale tensor (per-channel or scalar, stored as initializer)
    input[2]: Bias tensor (per-channel or scalar, stored as initializer)

<a id="finn.custom_op.fpgadataflow.requant.Requant.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_scale"></a>

#### get\_scale

```python
def get_scale(model)
```

Get scale tensor from model initializer (input[1]).

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_bias"></a>

#### get\_bias

```python
def get_bias(model)
```

Get bias tensor from model initializer (input[2]).

<a id="finn.custom_op.fpgadataflow.requant.Requant.is_per_channel"></a>

#### is\_per\_channel

```python
def is_per_channel(model)
```

Check if scale/bias are per-channel (vs per-tensor).

<a id="finn.custom_op.fpgadataflow.requant.Requant.decompose_params"></a>

#### decompose\_params

```python
def decompose_params(model, version)
```

Port of ``derive_PARAMS`` in finn-rtllib/requant/hdl/requant.sv.

Decomposes the float32 scale/bias per channel into the fixed-point
parameters the RTL datapath consumes: an integer ``scale`` mantissa, an
aligned integer ``bias`` (with the round-half-up constant folded in) and
a per-channel ``shift`` amount. This is the single source of truth
for the float->fixed-point conversion, used both by the embedded codegen
and by the decoupled memstream param generation.

Returns a dict with numpy int arrays shaped ``[PE][CF]``:
``scale``, ``bias``, ``shift`` plus scalars ``shift_min``, ``shift_max`` and
the operand widths ``s_width`` (scale), ``x_width`` (data).
Raises ``ValueError`` for the same out-of-range conditions the RTL
asserts (``$error``/``$finish``), so failures surface at build time.

<a id="finn.custom_op.fpgadataflow.requant.Requant.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.requant.Requant.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Verify node.

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Return FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Return FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return input shape in format [N, H, W, C] or [N, C].

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return output shape.

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return expected number of cycles for execution.

<a id="finn.custom_op.fpgadataflow.requant.Requant.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the requant operation.

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return input stream width.

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return output stream width.

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter"></a>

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

<a id="finn.custom_op.fpgadataflow.selecttoken"></a>

---

## finn.custom\_op.fpgadataflow.rtl

RTLBackend specializations of HWCustomOps.

<a id="finn.custom_op.fpgadataflow.rtl.register_custom_op"></a>

#### register\_custom\_op

```python
def register_custom_op(cls)
```

Registers a class into the custom_op dictionary

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.convolutioninputgenerator\_rtl

RTL implementation of ConvolutionInputGenerator (Sliding Window Generator).

This module provides an RTL-based implementation of the ConvolutionInputGenerator,
generating sliding windows for convolution operations on FPGA. Supports non-square,
1D, strided, dilated, and depthwise convolutions with configurable buffer implementations.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl"></a>

## ConvolutionInputGenerator\_rtl Objects

```python
class ConvolutionInputGenerator_rtl(ConvolutionInputGenerator, RTLBackend)
```

Class that corresponds to finn-rtllib swg module.
Generates an RTL ConvolutionInputGenerator implementation
based on (System-)Verilog templates, defined in finn-rtllib/swg.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize the RTL ConvolutionInputGenerator.

Parameters
----------
onnx_node : NodeProto
    ONNX node to wrap
**kwargs : dict
    Additional arguments passed to parent class

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Get dictionary of attribute names and their types for this node.

Returns
-------
dict
    Dictionary mapping attribute names to type specifications

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.get_number_input_values"></a>

#### get\_number\_input\_values

```python
def get_number_input_values()
```

Function to get the number of expected input values.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.use_parallel_window_output"></a>

#### use\_parallel\_window\_output

```python
def use_parallel_window_output()
```

Check if parallel window output mode is enabled.

Returns
-------
bool
    True if parallel window output is enabled, False otherwise

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.get_buffer_depth"></a>

#### get\_buffer\_depth

```python
def get_buffer_depth()
```

Return total depth of the internal buffer, depending on
implementation style.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Get expected number of clock cycles for one inference.

Returns
-------
int
    Number of clock cycles required for processing

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart)
```

Estimate Block RAM (BRAM) resource usage.

Returns
-------
int
    Estimated number of BRAMs needed

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart)
```

Estimate LUT resource usage.

Returns
-------
int
    Estimated number of LUTs needed

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart)
```

Estimate UltraRAM (URAM) resource usage.

Returns
-------
int
    Estimated number of URAMs needed

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation(fpgapart)
```

Estimate URAM storage efficiency (used bits / allocated URAM capacity).

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute this ConvolutionInputGenerator node.

Performs sliding window generation for convolution operations.

Parameters
----------
context : dict
    Dictionary mapping tensor names to numpy arrays
graph : GraphProto
    ONNX graph containing this node

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.prepare_codegen_default"></a>

#### prepare\_codegen\_default

```python
def prepare_codegen_default()
```

Fill code generation dict for the default implementation style by computing
the incremental addressing scheme for the circular buffer.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.prepare_codegen_parallel"></a>

#### prepare\_codegen\_parallel

```python
def prepare_codegen_parallel()
```

Fill code generation dict for the parallel implementation style by computing
the loop controller configuration and partitioning the fixed buffer into
shift-registers (for parallel read access) and line buffers (for efficient
LUTRAM/BRAM/URAM implementation).

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.select_impl_style"></a>

#### select\_impl\_style

```python
def select_impl_style() -> Literal["parallel", "default"]
```

Select implementation style based on folding configuration.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Generate HDL code and wrapper for the IP, depending on required
implementation style.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath=False)
```

Get list of RTL files required for this node.

Parameters
----------
abspath : bool
    If True, return absolute file paths; otherwise return relative paths

Returns
-------
list of str
    List of RTL file paths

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

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer"></a>

---

## finn.custom\_op.fpgadataflow.rtl.crop\_rtl

RTL backend implementation of the Crop layer.

<a id="finn.custom_op.fpgadataflow.rtl.crop_rtl.Crop_rtl"></a>

## Crop\_rtl Objects

```python
class Crop_rtl(Crop, RTLBackend)
```

RTL implementation of Crop using the finn-rtllib crop core.

<a id="finn.custom_op.fpgadataflow.rtl.crop_rtl.Crop_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return node attribute types, combining Crop and RTLBackend attributes.

<a id="finn.custom_op.fpgadataflow.rtl.crop_rtl.Crop_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Render the crop wrapper template with this node's parameters into the codegen dir.

<a id="finn.custom_op.fpgadataflow.rtl.crop_rtl.Crop_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath=False)
```

Return the list of RTL files (crop core and generated wrapper) for this node.

<a id="finn.custom_op.fpgadataflow.rtl.crop_rtl.Crop_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Construct and return the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.crop_rtl.Crop_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node via Python (cppsim) or rtlsim depending on exec_mode.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.elementwise\_binary\_rtl

RTL backend implementations of elementwise binary operations (Add, Sub, Mul).

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl"></a>

## ElementwiseBinary\_rtl Objects

```python
class ElementwiseBinary_rtl(ElementwiseBinaryOperation, RTLBackend)
```

Base CustomOp wrapper for the finn-rtllib eltwise component.

Supports float/float, int/float, float/int, and int/int data paths.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return node attribute types, adding mem_mode and runtime_writeable_weights.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.adapt_for_loop_body"></a>

#### adapt\_for\_loop\_body

```python
def adapt_for_loop_body(input_types)
```

Adapt elementwise binary operator for loop body execution.

When an elementwise operator is placed inside a loop, parameters that
are indexed per iteration (PARAMETER type) need to be received as
streaming inputs rather than embedded constants. This method changes
the lhs_style/rhs_style attributes from "const" to "input" as needed.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Render the eltwise wrapper template, generate the
memstream if needed and copy RTL sources.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath=False)
```

Return the list of RTL files (eltwise core, wrapper and FIFO) for this node.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Return the interface names for the Verilog top module.

For RTL elementwise operations, this includes handling for MLO mode
where the rhs parameter may be streamed as an input.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Constructs and returns the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.instantiate_ip"></a>

#### instantiate\_ip

```python
def instantiate_ip(cmd)
```

Append Vivado IPI commands that add the RTL sources and instantiate the core.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node via rtlsim (packing lhs/rhs streams)
or fall back to Python execution.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.generate_params"></a>

#### generate\_params

```python
def generate_params(model, code_gen_dir)
```

Write the constant operand as decoupled npy and Verilog
dat files into the codegen dir.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.make_weight_file"></a>

#### make\_weight\_file

```python
def make_weight_file(weights, weight_file_mode, weight_file_name)
```

Write the folded constant operand in the requested weight file format.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.calc_wmem"></a>

#### calc\_wmem

```python
def calc_wmem()
```

Return the number of constant memory words as an int.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.calc_wmem_reps"></a>

#### calc\_wmem\_reps

```python
def calc_wmem_reps()
```

Return how many times the compact parameter stream is replayed.

Elementwise constants often broadcast across non-channel axes, for
example a [C] scale applied to [N, T, C]. The memstream only needs to
store the compact [C] stream; regular single-set memstreams cycle on
their own, and FINNLoop multi-set memstreams use this value as the
stream-tap repetition count for each loop iteration.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.calc_numInputVectors"></a>

#### calc\_numInputVectors

```python
def calc_numInputVectors()
```

Return the outer (non-channel) dimensions of the folded lhs input shape.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseAdd_rtl"></a>

## ElementwiseAdd\_rtl Objects

```python
class ElementwiseAdd_rtl(ElementwiseBinary_rtl,
                         elementwise_binary.ElementwiseAdd)
```

RTL implementation of elementwise addition.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseSub_rtl"></a>

## ElementwiseSub\_rtl Objects

```python
class ElementwiseSub_rtl(ElementwiseBinary_rtl,
                         elementwise_binary.ElementwiseSub)
```

RTL implementation of elementwise subtraction.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseMul_rtl"></a>

## ElementwiseMul\_rtl Objects

```python
class ElementwiseMul_rtl(ElementwiseBinary_rtl,
                         elementwise_binary.ElementwiseMul)
```

RTL implementation of elementwise multiplication.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.finn\_loop

Module for finn loop.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.collect_ip_dirs"></a>

#### collect\_ip\_dirs

```python
def collect_ip_dirs(model, ipstitch_path)
```

Return the IP directories of all nodes in the model plus
the stitched IP and memstream dirs.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop"></a>

## FINNLoop Objects

```python
class FINNLoop(RTLBackend, HWCustomOp)
```

Class that corresponds to the meta/container node FINN loop
which is a placeholder for a group of fpgadataflow nodes that have been separated
out into a FINN-ONNX model of its own and are meant to be executed in a loop.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return node attribute types for the loop body, iteration count, datatypes and memory.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_nodeattr"></a>

#### get\_nodeattr

```python
def get_nodeattr(name)
```

Get a node attribute by name. Data is stored inside the ONNX node's
AttributeProto container. Attribute must be part of get_nodeattr_types.
Default value is returned if attribute is not set.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.set_nodeattr"></a>

#### set\_nodeattr

```python
def set_nodeattr(name, value)
```

Set a node attribute by name. Data is stored inside the ONNX node's
AttributeProto container. Attribute must be part of get_nodeattr_types.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return the unfolded shape of input `ind` as seen by its consumer in the loop body.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return the unfolded output shape of the last node in the loop body.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return the folded shape of input `ind` as seen by its consumer in the loop body.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return the folded output shape of the last node in the loop body.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Do nothing; datatypes are fixed by the inputDataType/outputDataType attributes.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Return the FINN DataType of the output.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return the width of input stream `ind` as seen by its consumer in the loop body.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return the expected cycle count from the body latency, throughput and iteration count.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return the output stream width of the last node in the loop body.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values()
```

Return the number of output values of the last node in the loop body.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.prepare_rtlsim"></a>

#### prepare\_rtlsim

```python
def prepare_rtlsim(behav=False)
```

Creates a xsi emulation library for the RTL code generated
for this node, sets the rtlsim_so attribute to its path.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the loop via rtlsim or by running the body model once per iteration in Python.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Generate the loop control wrapper, stream taps, parameters and body IP for this loop.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.generate_params"></a>

#### generate\_params

```python
def generate_params(model: "ModelWrapper",
                    path: str,
                    fpgapart: str | None = None) -> None
```

Generate .dat files for loop parameters and concatenate them together. For
DDR-streamed loops (address_offset assigned), also emit the address_config
wrapper that exposes the runtime base address.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.generate_hdl_stream_tap"></a>

#### generate\_hdl\_stream\_tap

```python
def generate_hdl_stream_tap()
```

Helper function to generate verilog code for stream tap components.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.ipgen_singlenode_code"></a>

#### ipgen\_singlenode\_code

```python
def ipgen_singlenode_code(fpgapart=None)
```

Build the Vivado block design and package the loop as a single IP.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Return the top-level interface names grouped by protocol, including body AXI-MM ports.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Construct and return the TCL for node instantiation in
Vivado IPI, adding IP repo paths.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath=False)
```

Return no RTL files; the loop is packaged as a Vivado IP.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.intermediate_frame_bytes"></a>

#### intermediate\_frame\_bytes

```python
def intermediate_frame_bytes()
```

Return the DDR bytes reserved for intermediate frames
(outstanding DMAs times frame size).

<a id="finn.custom_op.fpgadataflow.rtl.selecttoken_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.fmpadding\_rtl

RTL implementation of FMPadding for feature map padding.

This module provides an RTL-based implementation of feature map padding using the
finn-rtllib fmpadding_axi component. Supports runtime reconfiguration of padding
amounts and spatial feature sizes via optional AXI-Lite interface.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl"></a>

## FMPadding\_rtl Objects

```python
class FMPadding_rtl(FMPadding, RTLBackend)
```

CustomOp wrapper for the finn-rtllib fmpadding_axi component.

Supports adjusting the padding amount and spatial feature sizes at runtime.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs) -> None
```

Initialize the RTL FMPadding component.

Parameters
----------
onnx_node : NodeProto
    ONNX node to wrap
**kwargs : dict
    Additional arguments passed to parent class

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Get dictionary of attribute names and their types for this node.

Returns
-------
dict
    Dictionary mapping attribute names to type specifications,
    including dynamic_mode for runtime reconfiguration

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Get Verilog top module interface names.

Returns
-------
dict
    Dictionary mapping interface types to interface names,
    including optional AXI-Lite interface if dynamic_mode is enabled

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.get_template_values"></a>

#### get\_template\_values

```python
def get_template_values(ifm_dims, pads, chans, simd, idt)
```

Calculate template parameter values for HDL generation.

Parameters
----------
ifm_dims : list
    Input feature map dimensions [H, W]
pads : list
    Padding amounts [top, left, bottom, right]
chans : int
    Number of channels
simd : int
    SIMD parallelism factor
idt : DataType
    Input data type

Returns
-------
dict
    Dictionary of template substitution values for HDL generation

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.get_dynamic_config"></a>

#### get\_dynamic\_config

```python
def get_dynamic_config(ifm_dims=None, pads=None)
```

Return a configuration dict to re-configure FM dimension and
padding amounts during runtime.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Generate HDL code from templates for this node.

Parameters
----------
model : ModelWrapper
    ONNX model wrapper
fpgapart : str
    Target FPGA part number
clk : float
    Target clock frequency in ns

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath=False)
```

Get list of RTL files required for this node.

Parameters
----------
abspath : bool
    If True, return absolute file paths; otherwise return relative paths

Returns
-------
list of str
    List of RTL file paths (4 files: fmpadding_axi.sv, fmpadding.sv,
    axi2we.sv, generated .v file)

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Constructs and returns the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute this FMPadding node.

Performs feature map padding using C++ or RTL simulation.

Parameters
----------
context : dict
    Dictionary mapping tensor names to numpy arrays
graph : GraphProto
    ONNX graph containing this node

<a id="finn.custom_op.fpgadataflow.rtl.hwwhere_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.hwsoftmax\_rtl

RTL backend implementation of the SoftMax layer.

<a id="finn.custom_op.fpgadataflow.rtl.hwsoftmax_rtl.HWSoftmax_rtl"></a>

## HWSoftmax\_rtl Objects

```python
class HWSoftmax_rtl(HWSoftmax, RTLBackend)
```

RTL backend implementation for SoftMax kernel.
Generates RTL code for hardware synthesis of SoftMax operations
via the streaming FP32 softmaxf core (with optional integer
input conversion via int_to_fp32).

<a id="finn.custom_op.fpgadataflow.rtl.hwsoftmax_rtl.HWSoftmax_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.rtl.hwsoftmax_rtl.HWSoftmax_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return node attribute types, combining RTLBackend and HWSoftmax attributes.

<a id="finn.custom_op.fpgadataflow.rtl.hwsoftmax_rtl.HWSoftmax_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Render the softmax wrapper template and copy the RTL sources into the codegen dir.

<a id="finn.custom_op.fpgadataflow.rtl.hwsoftmax_rtl.HWSoftmax_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath=False)
```

Return the list of RTL files (core sources, wrapper and FIFO) for this node.

<a id="finn.custom_op.fpgadataflow.rtl.hwsoftmax_rtl.HWSoftmax_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Construct and return the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.hwsoftmax_rtl.HWSoftmax_rtl.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return the expected cycle count including pipeline fill latency.

<a id="finn.custom_op.fpgadataflow.rtl.hwsoftmax_rtl.HWSoftmax_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node via Python (cppsim) or rtlsim depending on exec_mode.

<a id="finn.custom_op.fpgadataflow.rtl.crop_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.hwwhere\_rtl

RTL backend implementation of the elementwise Where layer.

<a id="finn.custom_op.fpgadataflow.rtl.hwwhere_rtl.HWWhere_rtl"></a>

## HWWhere\_rtl Objects

```python
class HWWhere_rtl(HWWhere, RTLBackend)
```

RTL implementation of the ONNX Where operator with multidirectional broadcasting.

<a id="finn.custom_op.fpgadataflow.rtl.hwwhere_rtl.HWWhere_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.rtl.hwwhere_rtl.HWWhere_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return node attribute types, combining HWWhere and RTLBackend attributes.

<a id="finn.custom_op.fpgadataflow.rtl.hwwhere_rtl.HWWhere_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Render the where wrapper and core templates and copy the
RTL sources into the codegen dir.

<a id="finn.custom_op.fpgadataflow.rtl.hwwhere_rtl.HWWhere_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath=False)
```

Return the list of RTL files (core sources and generated wrappers) for this node.

<a id="finn.custom_op.fpgadataflow.rtl.hwwhere_rtl.HWWhere_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Construct and return the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.hwwhere_rtl.HWWhere_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node via Python (cppsim) or rtlsim depending on exec_mode.

<a id="finn.custom_op.fpgadataflow.rtl.reshape_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.inner\_shuffle\_rtl

Module for inner shuffle rtl.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.auto_size_simd"></a>

#### auto\_size\_simd

```python
def auto_size_simd(I_dim: int, SIMD: int) -> int | None
```

Return the smallest divisor d of I_dim such that d > SIMD.
if no such divisor exists, return None.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.InnerShuffle_rtl"></a>

## InnerShuffle\_rtl Objects

```python
class InnerShuffle_rtl(InnerShuffle, RTLBackend)
```

CustomOp wrapper for the finn-rtllib inner_shuffle component.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.InnerShuffle_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.InnerShuffle_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.InnerShuffle_rtl.get_template_values"></a>

#### get\_template\_values

```python
def get_template_values(idims, simd, dt)
```

Return template values.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.InnerShuffle_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Generate hdl.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.InnerShuffle_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath=False)
```

Return rtl file list.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.InnerShuffle_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Constructs and returns the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.InnerShuffle_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.rtl.layernorm_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.layernorm\_rtl

Module for layernorm rtl.

<a id="finn.custom_op.fpgadataflow.rtl.layernorm_rtl.LayerNorm_rtl"></a>

## LayerNorm\_rtl Objects

```python
class LayerNorm_rtl(LayerNorm, RTLBackend)
```

RTL backend implementation for LayerNorm kernel.
Generates RTL code for hardware synthesis of LayerNorm operations.

<a id="finn.custom_op.fpgadataflow.rtl.layernorm_rtl.LayerNorm_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.rtl.layernorm_rtl.LayerNorm_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.rtl.layernorm_rtl.LayerNorm_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Generate hdl.

<a id="finn.custom_op.fpgadataflow.rtl.layernorm_rtl.LayerNorm_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath=False)
```

Return rtl file list.

<a id="finn.custom_op.fpgadataflow.rtl.layernorm_rtl.LayerNorm_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Construct and return the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.layernorm_rtl.LayerNorm_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.rtl.layernorm_rtl.LayerNorm_rtl.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.matrixvectoractivation\_rtl

RTL implementation of the Matrix Vector Activation Unit (MVAU).

This module provides an RTL-based implementation of the Matrix Vector Activation
Unit for FPGA acceleration, supporting features like double-pumped DSPs, tiled
compute (TH > 1) and various weight memory modes.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl"></a>

## MVAU\_rtl Objects

```python
class MVAU_rtl(MVAU, RTLBackend)
```

Class that corresponds to finn-rtl Matrix Vector Unit.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return node attribute types, adding pumpedCompute to MVAU and RTLBackend attributes.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.adapt_for_loop_body"></a>

#### adapt\_for\_loop\_body

```python
def adapt_for_loop_body(input_types)
```

Adapt MVAU_rtl for loop body execution.

A per-iteration indexed weight must be streamed from external memory over
the AXI-MM interface, which only mem_mode "external_mem" instantiates
(along with the per-iteration index input). LoopRolling flags such nodes
by setting mlo_max_iter on the consumer of each indexed (PARAMETER) loop
input, so gate the switch on that per-node signal rather than the
positional loop signature. Dynamic matmuls (streamed activation weights,
e.g. a merged branch) are not indexed per iteration, do not receive
mlo_max_iter, and thus correctly keep their mem_mode ("dynamic").

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node via Python (cppsim) or rtlsim, packing
inputs and weights per mem_mode.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart)
```

Return the LUT estimate (0, RTL MVU is DSP-based).

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.dsp_estimation"></a>

#### dsp\_estimation

```python
def dsp_estimation(fpgapart)
```

Estimate the number of DSPs used for the multiplications based on the DSP block type.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.instantiate_ip"></a>

#### instantiate\_ip

```python
def instantiate_ip(cmd)
```

Append Vivado IPI commands that add the RTL sources and instantiate the MVU core.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Generate parameters, render the MVU wrapper template and set the codegen attributes.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.prepare_codegen_default"></a>

#### prepare\_codegen\_default

```python
def prepare_codegen_default(fpgapart, clk)
```

Return the wrapper template path and the code generation dictionary for this node.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath=False)
```

Return the list of RTL files (wrapper and MVU core sources) for this node.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.get_verilog_paths"></a>

#### get\_verilog\_paths

```python
def get_verilog_paths()
```

Return the Verilog include paths, adding the mvu or mvu_tiled rtllib directory.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop"></a>

---

## finn.custom\_op.fpgadataflow.rtl.nodecontainer

Custom RTL op for wrapping multiple DNN bodies in a single NodeContainer.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer"></a>

## NodeContainer Objects

```python
class NodeContainer(RTLBackend, HWCustomOp)
```

Some functions are (partially) copied from FINNLoop
Currently unsupported features:
    - Multiple inputs/outputs
    - FIFO sizing
    - Minimizing bitwitdh

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize NodeContainer and read the number of body graphs.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return attribute type definitions including per-body graph attributes.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_nodeattr"></a>

#### get\_nodeattr

```python
def get_nodeattr(name)
```

Get a node attribute by name, handling graph-type attributes.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.set_nodeattr"></a>

#### set\_nodeattr

```python
def set_nodeattr(name, value)
```

Set a node attribute by name, handling graph-type attributes.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return the unfolded input shape.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return the unfolded output shape.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return the folded input shape.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return the folded output shape.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer output datatype (not applicable for NodeContainer).

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Return the input datatype.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Return the output datatype.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return the input stream width.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return expected cycle count based on the multi_dnn_type attribute.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return the output stream width.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.generate_hdl_memstream"></a>

#### generate\_hdl\_memstream

```python
def generate_hdl_memstream(fpgapart, pumped_memory=0)
```

Delegate memstream HDL generation to the reference node's implementation.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.generate_params"></a>

#### generate\_params

```python
def generate_params(model, path)
```

Write weight parameter files for all bodies into the given path.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Generate HDL for the NodeContainer based on multi_dnn_type.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.collect_ip_dirs"></a>

#### collect\_ip\_dirs

```python
def collect_ip_dirs(model, ipstitch_path)
```

Collect IP directories needed for stitching from all nodes in the model.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Return Vivado IPI tcl commands to instantiate the NodeContainer IP.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the NodeContainer by delegating to the reference node's executor.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath=False)
```

Return the list of RTL source files.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Return Verilog interface names for the NodeContainer top module.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.generate_hdl_stream_tap"></a>

#### generate\_hdl\_stream\_tap

```python
def generate_hdl_stream_tap()
```

Helper function to generate verilog code for stream tap components.

<a id="finn.custom_op.fpgadataflow.rtl.removedatapath_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.pad1d\_rtl

RTL backend implementation of the Pad1D layer.

<a id="finn.custom_op.fpgadataflow.rtl.pad1d_rtl.Pad1D_rtl"></a>

## Pad1D\_rtl Objects

```python
class Pad1D_rtl(Pad1D, RTLBackend)
```

RTL implementation of Pad1D.

<a id="finn.custom_op.fpgadataflow.rtl.pad1d_rtl.Pad1D_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.rtl.pad1d_rtl.Pad1D_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return node attribute types, combining Pad1D and RTLBackend attributes.

<a id="finn.custom_op.fpgadataflow.rtl.pad1d_rtl.Pad1D_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Render the pad1d wrapper template with embedded pad data into the codegen dir.

<a id="finn.custom_op.fpgadataflow.rtl.pad1d_rtl.Pad1D_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath=False)
```

Return the list of RTL files (pad1d core and generated wrapper) for this node.

<a id="finn.custom_op.fpgadataflow.rtl.pad1d_rtl.Pad1D_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Construct and return the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.pad1d_rtl.Pad1D_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node via Python (cppsim) or rtlsim on the streamed token input.

<a id="finn.custom_op.fpgadataflow.rtl.pwpolyf_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.pwpolyf\_rtl

RTL backend implementation of piecewise polynomial activation functions.

<a id="finn.custom_op.fpgadataflow.rtl.pwpolyf_rtl.PWPolyF_rtl"></a>

## PWPolyF\_rtl Objects

```python
class PWPolyF_rtl(PWPolyF, RTLBackend)
```

RTL variant of PWPolyF, wraps the finn-rtllib pwpolyf IP.

<a id="finn.custom_op.fpgadataflow.rtl.pwpolyf_rtl.PWPolyF_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.rtl.pwpolyf_rtl.PWPolyF_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return node attribute types, combining PWPolyF and RTLBackend attributes.

<a id="finn.custom_op.fpgadataflow.rtl.pwpolyf_rtl.PWPolyF_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Render the pwpolyf wrapper template and write the coefficient package and RTL sources.

<a id="finn.custom_op.fpgadataflow.rtl.pwpolyf_rtl.PWPolyF_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath=False)
```

Return the list of RTL files (package, core, wrapper and FIFO) for this node.

<a id="finn.custom_op.fpgadataflow.rtl.pwpolyf_rtl.PWPolyF_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node via Python (cppsim) or rtlsim depending on exec_mode.

<a id="finn.custom_op.fpgadataflow.rtl.pwpolyf_rtl.PWPolyF_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Constructs and returns the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.removedatapath\_rtl

RTL implementation for RemoveDataPath custom operation.

This module provides the RTL backend implementation for the RemoveDataPath
custom operation, which removes data from the datapath while maintaining
the control flow.

<a id="finn.custom_op.fpgadataflow.rtl.removedatapath_rtl.RemoveDataPath_rtl"></a>

## RemoveDataPath\_rtl Objects

```python
class RemoveDataPath_rtl(RTLBackend)
```

RTL implementation for RemoveDataPath custom op.

<a id="finn.custom_op.fpgadataflow.rtl.removedatapath_rtl.RemoveDataPath_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: Any) -> None
```

Initialize RemoveDataPath RTL backend.

**Arguments**:

- `onnx_node` - The ONNX node proto for this operation.
- `**kwargs` - Additional keyword arguments passed to parent class.

<a id="finn.custom_op.fpgadataflow.rtl.removedatapath_rtl.RemoveDataPath_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> dict
```

Return node attribute types for this custom operation.

**Returns**:

  Dictionary mapping attribute names to their type specifications.

<a id="finn.custom_op.fpgadataflow.rtl.removedatapath_rtl.RemoveDataPath_rtl.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: Any) -> None
```

Infer and set the output datatype based on input datatype.

**Arguments**:

- `model` - The model wrapper containing this node.

<a id="finn.custom_op.fpgadataflow.rtl.removedatapath_rtl.RemoveDataPath_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False) -> list[Path]
```

Return list of RTL files required for this custom operation.

**Arguments**:

- `abspath` - Whether to return absolute paths (default: False).
  

**Returns**:

  List of Path objects pointing to required RTL files.
  

**Raises**:

- `FINNInternalError` - If code_gen_dir_ipgen or gen_top_module attributes are invalid.

<a id="finn.custom_op.fpgadataflow.rtl.removedatapath_rtl.RemoveDataPath_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model: Any, fpgapart: str, clk: float) -> None
```

Generate the RTL code for this custom op.

**Arguments**:

- `model` - The model wrapper containing this node (unused).
- `fpgapart` - Target FPGA part string (unused).
- `clk` - Clock period in nanoseconds (unused).
  

**Raises**:

- `FINNInternalError` - If code_gen_dir_ipgen attribute is invalid.

<a id="finn.custom_op.fpgadataflow.rtl.removedatapath_rtl.RemoveDataPath_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Code generation for IP integration.

<a id="finn.custom_op.fpgadataflow.rtl.removedatapath_rtl.RemoveDataPath_rtl.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(
        ind: int = 0) -> Sequence[int] | npt.NDArray[np.int_]
```

Return the normal (unfolded) input shape.

**Arguments**:

- `ind` - Input index (unused, kept for interface compatibility).
  

**Returns**:

  The normal input shape dimensions.
  

**Raises**:

- `FINNInternalError` - If normal_shape attribute is invalid or empty.

<a id="finn.custom_op.fpgadataflow.rtl.removedatapath_rtl.RemoveDataPath_rtl.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(
        ind: int = 0) -> Sequence[int] | npt.NDArray[np.int_]
```

Return the normal (unfolded) output shape.

**Arguments**:

- `ind` - Output index (unused, kept for interface compatibility).
  

**Returns**:

  Tuple containing the normal output shape dimensions.

<a id="finn.custom_op.fpgadataflow.rtl.removedatapath_rtl.RemoveDataPath_rtl.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(
        ind: int = 0) -> Sequence[int] | npt.NDArray[np.int_]
```

Return the folded input shape.

**Arguments**:

- `ind` - Input index (unused, kept for interface compatibility).
  

**Returns**:

  Tuple containing the folded input shape dimensions.

<a id="finn.custom_op.fpgadataflow.rtl.removedatapath_rtl.RemoveDataPath_rtl.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(
        ind: int = 0) -> Sequence[int] | npt.NDArray[np.int_]
```

Return the folded output shape.

**Arguments**:

- `ind` - Output index (unused, kept for interface compatibility).
  

**Returns**:

  Tuple containing the folded output shape dimensions.

<a id="finn.custom_op.fpgadataflow.rtl.removedatapath_rtl.RemoveDataPath_rtl.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return the input stream width in bits.

**Arguments**:

- `ind` - Input index (unused, kept for interface compatibility).
  

**Returns**:

  Input stream width in bits.

<a id="finn.custom_op.fpgadataflow.rtl.removedatapath_rtl.RemoveDataPath_rtl.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return the output stream width in bits.

**Arguments**:

- `ind` - Output index (unused, kept for interface compatibility).
  

**Returns**:

  Output stream width in bits.
  

**Raises**:

- `FINNInternalError` - If dataType or folded_shape attributes are invalid.

<a id="finn.custom_op.fpgadataflow.rtl.removedatapath_rtl.RemoveDataPath_rtl.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return the input data type.

**Arguments**:

- `ind` - Input index (unused, kept for interface compatibility).
  

**Returns**:

  The QONNX data type for the input.
  

**Raises**:

- `FINNInternalError` - If dataType attribute is invalid.

<a id="finn.custom_op.fpgadataflow.rtl.removedatapath_rtl.RemoveDataPath_rtl.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return the output data type.

**Arguments**:

- `ind` - Output index (unused, kept for interface compatibility).
  

**Returns**:

  The QONNX data type for the output.
  

**Raises**:

- `FINNInternalError` - If dataType attribute is invalid.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.requant\_rtl

Module for requant rtl.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl"></a>

## Requant\_rtl Objects

```python
class Requant_rtl(Requant, RTLBackend)
```

RTL backend for Requant operation using finn-rtllib/requant.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.adapt_for_loop_body"></a>

#### adapt\_for\_loop\_body

```python
def adapt_for_loop_body(input_types)
```

Adapt Requant_rtl for loop body (MLO) execution.

Requant's default ``mem_mode`` is ``internal_embedded``, which
constant-folds scale/bias into the SV datapath and therefore cannot vary
per loop iteration. When LoopRolling flags this node for MLO (it sets
``mlo_max_iter`` on the consumer of each per-iteration PARAMETER input),
switch to ``internal_decoupled`` so scale+bias are streamed from the
unified param memstream instead (mirrors MVAU_rtl's
embedded->external_mem switch, but with Requant's own decoupled target
mode). Gate on the per-node
``mlo_max_iter`` signal rather than the positional ``input_types``.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Interface names for the Requant top module.

Base case exposes only the activation stream ``in0_V`` and output
``out0_V`` (scale/bias are internal to the decoupled hierarchy). In MLO
mode one extra set-select slave pin ``in1_V`` is appended; it is driven
by a FINNLoop stream_tap and selects the active parameter set in the
unified param memstream.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.generate_params"></a>

#### generate\_params

```python
def generate_params(model, path, fpgapart=None)
```

Emit the unified decoupled memstream init file for the current params.

Writes ``params_memblock.dat`` into ``path`` for the scale/bias
currently attached to this node in ``model``. Used both by standalone
decoupled generation and, per loop iteration, by
``FINNLoop.generate_params`` (which sets the per-iteration initializers
before calling this). ``fpgapart`` is required to resolve the DSP version
so the fixed-point layout matches the elaborated core. Returns the packed
``params_words`` list for reuse by callers.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Generate RTL code for the requant operation.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath=False)
```

Return list of RTL files needed for this node.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Return the Vivado IPI Tcl commands that instantiate this node.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node, using RTL simulation if exec_mode is rtlsim.

<a id="finn.custom_op.fpgadataflow.rtl.hwsoftmax_rtl"></a>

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

<a id="finn.custom_op.fpgadataflow.rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.selecttoken\_rtl

RTL backend implementation of the SelectToken layer.

<a id="finn.custom_op.fpgadataflow.rtl.selecttoken_rtl.SelectToken_rtl"></a>

## SelectToken\_rtl Objects

```python
class SelectToken_rtl(SelectToken, Crop_rtl)
```

RTL SelectToken implemented by the shared Crop core.

<a id="finn.custom_op.fpgadataflow.rtl.selecttoken_rtl.SelectToken_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return node attribute types, combining SelectToken and Crop_rtl attributes.

<a id="finn.custom_op.fpgadataflow.rtl.selecttoken_rtl.SelectToken_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node via Python (cppsim) or rtlsim depending on exec_mode.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.streamingdatawidthconverter\_rtl

RTL implementation of streaming data width converter.

This module provides an RTL-based implementation for converting between
different stream data widths while maintaining throughput.

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl.StreamingDataWidthConverter_rtl"></a>

## StreamingDataWidthConverter\_rtl Objects

```python
class StreamingDataWidthConverter_rtl(StreamingDataWidthConverter, RTLBackend)
```

Class that corresponds to finn-rtllib datawidth converter
module.

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl.StreamingDataWidthConverter_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Get the attribute types for this node.

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl.StreamingDataWidthConverter_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node in the given context and graph for simulation.

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl.StreamingDataWidthConverter_rtl.get_template_values"></a>

#### get\_template\_values

```python
def get_template_values()
```

Get the code generation template values for this node.

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl.StreamingDataWidthConverter_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Generate the HDL code for this node.

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl.StreamingDataWidthConverter_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath=False)
```

Get list of RTL files required for this node.

Parameters
----------
abspath : bool
    If True, return absolute file paths; otherwise return relative paths

Returns
-------
list of str
    List of RTL file paths

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl.StreamingDataWidthConverter_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Constructs and returns the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.streamingfifo\_rtl

RTL implementation of streaming FIFO.

This module provides an RTL-based implementation of streaming FIFOs for buffering
data between layers, backed by the shared ``finn-rtllib/fifo/hdl/fifo.sv`` module
(or the ``fifo_gauge`` behavioral model under ``FINN_SIMULATION``), as well as the
"virtual" FIFO gauge used for live (on-FPGA) FIFO sizing.

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl"></a>

## StreamingFIFO\_rtl Objects

```python
class StreamingFIFO_rtl(StreamingFIFO, RTLBackend)
```

RTL implementation of streaming FIFO for data buffering.

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize the RTL streaming FIFO.

Parameters
----------
onnx_node : NodeProto
    ONNX node to wrap
**kwargs : dict
    Additional arguments passed to parent class

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Get dictionary of attribute names and their types for this node.

Returns
-------
dict
    Dictionary mapping attribute names to type specifications,
    including impl_style for choosing between the RTL FIFO and the virtual
    FIFO gauge used for live FIFO sizing

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Get Verilog top module interface names for this node.

Returns
-------
dict
    Dictionary mapping interface types to port names,
    including optional maxcount output for depth monitoring

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl.is_sim_fifo_gauge"></a>

#### is\_sim\_fifo\_gauge

```python
def is_sim_fifo_gauge()
```

Check if this FIFO should use simulation gauge implementation.

Returns True for RTL FIFOs with depth monitoring enabled, which use the
``fifo_gauge`` behavioral model (infinite queue) for simulation.

Returns
-------
bool
    True if using simulation gauge, False otherwise

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Generate HDL code from templates for this node.

Parameters
----------
model : ModelWrapper
    ONNX model wrapper
fpgapart : str
    Target FPGA part number
clk : float
    Target clock frequency in ns

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Generate TCL commands for instantiating this IP in Vivado IPI.

Returns
-------
list of str
    List of TCL commands for IP instantiation

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath=False)
```

Get list of RTL files required for this node.

For impl_style=rtl this is the per-node wrapper written by generate_hdl() plus the
shared FIFO sources (referenced in place so that the flat elaboration namespace only
ever sees one declaration of module fifo).

Parameters
----------
abspath : bool
    If True, return absolute file paths; otherwise return relative paths

Returns
-------
list of str
    List of RTL file paths

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl.prepare_rtlsim"></a>

#### prepare\_rtlsim

```python
def prepare_rtlsim(behav=False)
```

Prepare this node for RTL simulation.

Raises
------
NotImplementedError
    If impl_style is 'virtual' (not supported for simulation)

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute this FIFO node.

A FIFO only passes data through, so it is never simulated on its own: the
passthrough is pinned ahead of RTLBackend's rtlsim implementation.

Parameters
----------
context : dict
    Dictionary mapping tensor names to numpy arrays
graph : GraphProto
    ONNX graph containing this node

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.thresholding\_rtl

RTL implementation of thresholding activation.

This module provides an RTL-based implementation of thresholding activations
for quantization and activation functions in FPGA dataflow architectures.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl"></a>

## Thresholding\_rtl Objects

```python
class Thresholding_rtl(Thresholding, RTLBackend)
```

Class that corresponds to finn-rtllib 'thresholding' function.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize the RTL thresholding activation node.

Parameters
----------
onnx_node : NodeProto
    ONNX node to wrap
**kwargs : dict
    Additional arguments passed to parent class

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Get dictionary of attribute names and their types for this node.

Returns
-------
dict
    Dictionary mapping attribute names to type specifications,
    including memory depth triggers and optimization flags

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.get_pe_mem_geometries"></a>

#### get\_pe\_mem\_geometries

```python
def get_pe_mem_geometries()
```

Return a list of (bitwidth, depth) for PE memory configurations to be used
in resource estimation.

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

Return the memory estimate for this node.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart)
```

Return the number of BRAMs required for this node.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart)
```

Return the number of URAMs required for this node.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart)
```

Return the number of LUTs required for this node.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.bram_efficiency_estimation"></a>

#### bram\_efficiency\_estimation

```python
def bram_efficiency_estimation(fpgapart)
```

Return BRAM parameter storage efficiency for this node.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation(fpgapart)
```

Return URAM parameter storage efficiency for this node.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.get_all_meminit_filenames"></a>

#### get\_all\_meminit\_filenames

```python
def get_all_meminit_filenames(abspath=False)
```

Return a list of all .dat memory initializer files used for this node.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.prepare_codegen_rtl_values"></a>

#### prepare\_codegen\_rtl\_values

```python
def prepare_codegen_rtl_values(model)
```

All dictionary values produced in this function are to replace
their key value(s) in the RTL template files.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath=False)
```

Thresholding binary search RTL file list.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Prepare HDL files from templates for synthesis.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute this thresholding node.

Performs threshold comparisons using C++ or RTL simulation.

Parameters
----------
context : dict
    Dictionary mapping tensor names to numpy arrays
graph : GraphProto
    ONNX graph containing this node

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Constructs and returns the TCL commands for node instantiation as an RTL
block.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Get Verilog top module interface names for this node.

Returns
-------
dict
    Dictionary mapping interface types to port names,
    including optional AXI-Lite interface for runtime weights

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.generate_params"></a>

#### generate\_params

```python
def generate_params(model, path)
```

Generate threshold parameter files for RTL implementation.

Parameters
----------
model : ModelWrapper
    ONNX model wrapper containing threshold values
path : str
    Directory path where parameter files will be generated

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.make_weight_file"></a>

#### make\_weight\_file

```python
def make_weight_file(weights, weight_file_mode, weight_file_name)
```

Produce a file containing given weights (thresholds) in appropriate
format for this layer. This file can be used for either synthesis or
run-time reconfig of weights.

Parameters
----------
weights : numpy array
    Weights to be put into the file
weight_file_mode : str
    Mode for the weight file ("decoupled_runtime" or "internal_embedded")
weight_file_name : str
    Filename for the weight file to be generated

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model, datatype_only=False)
```

Minimize threshold datatype, with RTL-specific adjustments.

The RTL implementation saturates inputs to the threshold datatype range
when the threshold datatype is narrower than the input datatype. To ensure
correct comparisons at saturation boundaries, the threshold datatype must
be able to represent [min_threshold - 1 : max_threshold].

Parameters
----------
datatype_only : bool
    If True, skip value-based minimization. See base class.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation"></a>

---

## finn.custom\_op.fpgadataflow.rtl.vectorvectoractivation\_rtl

RTL implementation of Vector-Vector Activation Unit (VVAU).

This module provides an RTL-based implementation of the Vector-Vector Activation
Unit for DSP-based computation of quantized neural network activations in FPGA
dataflow architectures.

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl"></a>

## VVAU\_rtl Objects

```python
class VVAU_rtl(VVAU, RTLBackend)
```

RTL implementation of Vector-Vector Activation Unit.

Implements DSP-based activation functions using vector-vector
multiply-accumulate operations for efficient FPGA execution.

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize the RTL Vector-Vector Activation Unit node.

Parameters
----------
onnx_node : NodeProto
    ONNX node to wrap
**kwargs : dict
    Additional arguments passed to parent class

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Get dictionary of attribute names and their types for this node.

Returns
-------
dict
    Dictionary mapping attribute names to type specifications,
    combining VVAU and RTLBackend attributes

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute this VVAU node.

Performs vector-vector activation using C++ or RTL simulation.

Parameters
----------
context : dict
    Dictionary mapping tensor names to numpy arrays
graph : GraphProto
    ONNX graph containing this node

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart) -> Literal[0]
```

Estimate LUT utilization for this VVAU node.

Returns
-------
int
    LUT count estimate (always 0 for VVAU as it uses DSPs)

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl.dsp_estimation"></a>

#### dsp\_estimation

```python
def dsp_estimation(fpgapart: str) -> int
```

Estimate DSP utilization for this VVAU node.

Parameters
----------
fpgapart : str
    Target FPGA part name

Returns
-------
int
    Number of DSP blocks required (PE * ceil(SIMD/3))

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl.instantiate_ip"></a>

#### instantiate\_ip

```python
def instantiate_ip(cmd) -> None
```

Add RTL IP instantiation commands to Vivado script.

Parameters
----------
cmd : list
    List of Vivado TCL commands to append to

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Generate HDL code for this VVAU node.

Parameters
----------
model : ModelWrapper
    ONNX model wrapper containing weights
fpgapart : str
    Target FPGA part name
clk : float
    Target clock period in nanoseconds

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl.prepare_codegen_default"></a>

#### prepare\_codegen\_default

```python
def prepare_codegen_default(fpgapart, clk)
```

Prepare default code generation dictionary for HDL templates.

Parameters
----------
fpgapart : str
    Target FPGA part name
clk : float
    Target clock period in nanoseconds

Returns
-------
tuple
    (template_path, code_gen_dict) where template_path is the path to
    the Verilog wrapper template and code_gen_dict contains substitutions

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath=False)
```

Get list of RTL files needed for this VVAU node.

Parameters
----------
abspath : bool, optional
    Whether to return absolute paths (default: False)

Returns
-------
list
    List of RTL file paths required for synthesis

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl.get_verilog_paths"></a>

#### get\_verilog\_paths

```python
def get_verilog_paths() -> list[str]
```

Get list of Verilog paths required for this node.

<a id="finn.custom_op.fpgadataflow.rtl.pad1d_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtlbackend

RTL backend support for FINN custom operations.

This module provides the RTLBackend abstract base class that all RTL-based custom
operations in FINN inherit from. It includes functionality for HDL code generation,
RTL simulation, and integration with Vivado IP Integrator.

<a id="finn.custom_op.fpgadataflow.rtlbackend.RTLBackend"></a>

## RTLBackend Objects

```python
class RTLBackend(HWCustomOp, ABC)
```

RTLBackend class all custom ops that correspond to a module in finn-rtllib
are using functionality of. Contains different functions every RTL
custom node should have. Some as abstract methods, these have to be filled
when writing a new RTL custom op node.

<a id="finn.custom_op.fpgadataflow.rtlbackend.RTLBackend.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> dict[
    str,
    tuple[str, bool, int | float | str | bool | npt.NDArray | list]
    | tuple[str, bool, int | float | str | bool | npt.NDArray | list, set
            | None],
]
```

Return 4-tuple (dtype, required, default_val, allowed_values) for attribute
with name. allowed_values will be None if not specified.

**Returns**:

  dict[ str, tuple[str, bool, int | float | str | bool | npt.NDArray | list] | tuple[
  str, bool, int | float | str | bool | npt.NDArray | list, set | None]]:
  Dictionary of node attribute types

<a id="finn.custom_op.fpgadataflow.rtlbackend.RTLBackend.generate_hdl"></a>

#### generate\_hdl

```python
@abstractmethod
def generate_hdl(model: "ModelWrapper", fpgapart: str, clk: float) -> None
```

Generate HDL code for this node.

**Arguments**:

- `model` - The FINN model containing this node
- `fpgapart` - Target FPGA part string
- `clk` - Clock period specification
  

**Returns**:

  None

<a id="finn.custom_op.fpgadataflow.rtlbackend.RTLBackend.prepare_rtlsim"></a>

#### prepare\_rtlsim

```python
def prepare_rtlsim(behav: bool) -> None
```

Create a xsi emulation library for the RTL code generated for this node.
Sets the rtlsim_so attribute to the path of the generated library.

**Returns**:

  None

<a id="finn.custom_op.fpgadataflow.rtlbackend.RTLBackend.get_verilog_paths"></a>

#### get\_verilog\_paths

```python
def get_verilog_paths() -> list[str]
```

Return path to code gen directory.
Can be overwritten to return additional paths to relevant verilog files.

**Returns**:

- `list[str]` - List of paths to directories containing Verilog files

<a id="finn.custom_op.fpgadataflow.rtlbackend.RTLBackend.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
@abstractmethod
def get_rtl_file_list(abspath: bool = False) -> list[str] | list[Path]
```

Return list of RTL files.
Must be implemented by each subclass to provide the list of RTL files used by this node.

**Arguments**:

- `abspath` - If True, return absolute paths; if False, return relative paths
  

**Returns**:

  list[str] | list[Path]: List of paths to RTL files

<a id="finn.custom_op.fpgadataflow.rtlbackend.RTLBackend.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
@abstractmethod
def code_generation_ipi() -> list[str]
```

Generate TCL commands for IP Integrator.
Must be implemented by each subclass to provide the TCL commands needed
to integrate this node into Vivado IP Integrator.

**Returns**:

- `list[str]` - List of TCL commands for IP Integrator

<a id="finn.custom_op.fpgadataflow.rtlbackend.RTLBackend.code_generation_ipgen"></a>

#### code\_generation\_ipgen

```python
def code_generation_ipgen(model: "ModelWrapper", fpgapart: str,
                          clk: float) -> None
```

Generate HDL code for IP generation.
Wrapper method that calls generate_hdl to produce the HDL code for this node.

**Arguments**:

- `model` - The FINN model containing this node
- `fpgapart` - Target FPGA part string
- `clk` - Clock period specification
  

**Returns**:

  None

<a id="finn.custom_op.fpgadataflow.rtlbackend.RTLBackend.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, npt.NDArray], graph: "GraphProto") -> None
```

Execute this node's RTL simulation.

**Arguments**:

- `context` - Dictionary mapping tensor names to their numpy array values
- `graph` - The ONNX graph containing this node
  

**Returns**:

  None
  

**Raises**:

- `Exception` - If exec_mode is not set to "rtlsim"

<a id="finn.custom_op.fpgadataflow.labelselect"></a>

---

## finn.custom\_op.fpgadataflow.selecttoken

Hardware abstraction layer for selecting one token from a token sequence.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken"></a>

## SelectToken Objects

```python
class SelectToken(HWCustomOp)
```

Select one token vector from a sequence of token vectors.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return node attribute types, adding token, channel,
index, SIMD and datatype attributes.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return the unfolded input shape (1, NumTokens, NumChannels).

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return the folded input shape.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return the unfolded output shape (1, NumChannels).

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return the folded output shape.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model)
```

Check the input shape and return a constant-shape op for the output.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer and set the input and output datatypes from the model tensors.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Return the FINN DataType of the input.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Return the FINN DataType of the output (defaults to the input datatype).

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return the width of the input stream in bits.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return the width of the output stream in bits.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return the expected cycle count (one per input stream word).

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node in Python by slicing the selected token from the sequence.

<a id="finn.custom_op.fpgadataflow.hlsbackend"></a>

---

## finn.custom\_op.fpgadataflow.shuffle

Module for shuffle.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle"></a>

## Shuffle Objects

```python
class Shuffle(HWCustomOp)
```

Abstraction layer for Shuffle (rearrange and transpose) layers.
This operator is later transformed into InnerShuffle and OuterShuffle operations.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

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

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Return input datatype.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Verify node.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Return output datatype.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Estimate cycles by decomposing into Inner/OuterShuffle stages.

Decomposes the transpose into a sequence of hardware-constrained
operations (inner_shuffle / outer_shuffle), creates temporary nodes
for each stage, and returns the MAX of their cycle estimates
(stages are pipelined, so throughput is limited by the slowest).

<a id="finn.custom_op.fpgadataflow.rtlbackend"></a>

---

## finn.custom\_op.fpgadataflow.split

Module for split.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit"></a>

## StreamingSplit Objects

```python
class StreamingSplit(HWCustomOp)
```

Abstraction layer for HW implementation of Split.
Only supports splitting along the last (channel) axis.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_n_outputs"></a>

#### get\_n\_outputs

```python
def get_n_outputs()
```

Return n outputs.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_total_elems"></a>

#### get\_total\_elems

```python
def get_total_elems()
```

Return total elems.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model)
```

Create shape compatible op.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Verify node.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Return input datatype.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Return output datatype.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values()
```

Return number output values.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_instream_width_padded"></a>

#### get\_instream\_width\_padded

```python
def get_instream_width_padded(ind=0)
```

Return instream width padded.

<a id="finn.custom_op.fpgadataflow.templates"></a>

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

<a id="finn.custom_op.fpgadataflow.elementwise_binary"></a>

---

## finn.custom\_op.fpgadataflow.streamingdataflowpartition

Meta containers for smaller dataflow graphs.

<a id="finn.custom_op.fpgadataflow.streamingdataflowpartition.StreamingDataflowPartition"></a>

## StreamingDataflowPartition Objects

```python
class StreamingDataflowPartition(CustomOp)
```

Class that corresponds to the meta/container node StreamingDataflowPartition
which is a placeholder for a group of fpgadataflow nodes that have been separated
out into a FINN-ONNX model of its own. Note that is does not produce any HLS or
bitfile by itself.

<a id="finn.custom_op.fpgadataflow.streamingdataflowpartition.StreamingDataflowPartition.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.streamingdataflowpartition.StreamingDataflowPartition.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model)
```

Create shape compatible op.

<a id="finn.custom_op.fpgadataflow.streamingdataflowpartition.StreamingDataflowPartition.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.streamingdataflowpartition.StreamingDataflowPartition.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.custom_op.fpgadataflow.streamingdataflowpartition.StreamingDataflowPartition.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Verify node.

<a id="finn.custom_op.fpgadataflow.attention"></a>

---

## finn.custom\_op.fpgadataflow.streamingdatawidthconverter

Module for streamingdatawidthconverter.

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter"></a>

## StreamingDataWidthConverter Objects

```python
class StreamingDataWidthConverter(HWCustomOp)
```

Abstraction layer for HW implementation of StreamingDataWidthConverter.

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> dict[
    str,
    tuple[str, bool, int | float | str | bool | np.ndarray | list]
    | tuple[str, bool, int | float | str | bool | np.ndarray | list, set
            | None],
]
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> list[int]
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> list[int]
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return the folded input shape, i.e. the input tensor shape with the
last axis split into (words, elements per input word).

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return the folded output shape, i.e. the output tensor shape with the
last axis split into (words, elements per output word).

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: "ModelWrapper") -> None
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list[str]
```

Verify node.

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart: str) -> int
```

Calculate resource estimations for LUTs.

<a id="finn.custom_op.fpgadataflow.concat"></a>

---

## finn.custom\_op.fpgadataflow.streamingfifo

Module for streamingfifo.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO"></a>

## StreamingFIFO Objects

```python
class StreamingFIFO(HWCustomOp)
```

Hardware abstraction layer for a streaming FIFO buffering data between layers.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return node attribute types for depth, shapes, datatype and storage style.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.resolve_ram_style"></a>

#### resolve\_ram\_style

```python
def resolve_ram_style()
```

Predicts which of srl/distributed/block/ultra fifo.sv will elaborate.

generate_hdl() forwards ram_style to the RTL untouched, so this decides
nothing: it reproduces the RAM_STYLE_EFF ladder so that resource estimation,
the build report and the folding config describe what actually gets built.
The ladder is a function of depth, width and the request alone, so unlike the
estimators this needs no fpgapart.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer and set the datatype from the input tensor and propagate it to the output.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return the unfolded input shape.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return the unfolded output shape (same as input).

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return the folded input shape.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return the folded output shape (same as input).

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return the width of the input stream in bits.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return the width of the output stream in bits.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Return the FINN DataType of the input.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Return the FINN DataType of the output.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the node in Python by passing the input through unchanged.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_ram_style"></a>

#### get\_ram\_style

```python
def get_ram_style()
```

Returns the storage style this FIFO is built with.

Derived on demand rather than stored: the style depends only on attributes this
node already carries, so recomputing cannot go stale the way a recorded value
would when set_fifo_depths changes the depth.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_fifo_cost"></a>

#### get\_fifo\_cost

```python
def get_fifo_cost(fpgapart)
```

Returns the FifoCost of this node as fifo.sv implements it.

Needs the fpgapart because BRAM/URAM aspects differ on Versal.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart)
```

Calculates resource estimation for BRAM

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart)
```

Calculates resource estimation for URAM

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart)
```

Calculates resource estimations for LUTs

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.bram_efficiency_estimation"></a>

#### bram\_efficiency\_estimation

```python
def bram_efficiency_estimation(fpgapart)
```

Return the fraction of estimated BRAM capacity actually used by the FIFO.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation(fpgapart)
```

Return the fraction of estimated URAM capacity actually used by the FIFO.

<a id="finn.custom_op.fpgadataflow.split"></a>

---

## finn.custom\_op.fpgadataflow.templates

Module for templates which will be filled at runtime.

<a id="finn.custom_op.fpgadataflow.shuffle"></a>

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

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model, datatype_only=False)
```

Minimize threshold datatype bitwidth based on actual threshold values.
This function should not round or clip the threshold values,
that is done in RoundAndClipThresholds.

Parameters
----------
datatype_only : bool
    If True, skip value-based minimization.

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

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Return the signal names for the Verilog top module.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation"></a>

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

<a id="finn.custom_op.fpgadataflow.attention_heads"></a>

---

## finn.custom\_op.fpgadataflow.upsampler

Module for upsampler.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour"></a>

## UpsampleNearestNeighbour Objects

```python
class UpsampleNearestNeighbour(HWCustomOp)
```

Abstraction layer for HW implementation of UpsampleNearestNeighbour.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node, **kwargs)
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind=0)
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind=0)
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind=0)
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind=0)
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer node datatype.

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

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind=0)
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind=0)
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute node.

<a id="finn.qor.database"></a>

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
def uram_estimation(fpgapart)
```

Estimate UltraRAM (URAM) usage for this layer.

**Returns**:

- `int` - Number of URAMs required

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart)
```

Calculates resource estimation for BRAM

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.bram_efficiency_estimation"></a>

#### bram\_efficiency\_estimation

```python
def bram_efficiency_estimation(fpgapart)
```

Estimate BRAM efficiency (utilization) for this layer.

**Returns**:

- `float` - BRAM efficiency ratio (actual usage / allocated capacity)

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation(fpgapart)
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
def minimize_accumulator_width(model, datatype_only=False)
```

Minimize the accumulator bit width according to the weight values,
input data types, and size of dot product.

Parameters
----------
datatype_only : bool
    If True, use worst-case datatype bounds instead of actual weight values.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model, datatype_only=False)
```

Minimize the bit width based on the values of the weights.

Parameters
----------
datatype_only : bool
    If True, skip value-based minimization.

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

<a id="finn.custom_op.fpgadataflow.streamingfifo"></a>

---

## finn.custom\_op.general

FINN general-purpose ONNX custom ops.

This package contains custom ops that are used during ONNX graph execution
but are not hardware-specific (unlike finn.custom_op.fpgadataflow).

Domain Registration
-------------------
Brevitas export_qonnx exports all custom ops with domain "qonnx.custom_op.general".
For QONNX to find and execute these custom ops, we register them with QONNX's
registry at import time using add_op_to_domain().

The registration flow:
1. User imports a PyTorch module (e.g., PWPolyFActivation) from finn.util
2. That module imports from this package (finn.custom_op.general)
3. This __init__.py executes and registers all custom ops with QONNX's registry
4. QONNX can now find and execute these ops when loading/transforming models

Any constants or helpers needed by the PyTorch modules should be re-exported here
to ensure this __init__.py is always executed (triggering the registration).

<a id="finn.custom_op.fpgadataflow.replicate_stream"></a>

---

## finn.custom\_op.general.pwpolyfunction

PWPolyFunction ONNX custom op for piecewise polynomial activations.

This module provides the ONNX graph execution layer for PWPolyF, analogous to
how qonnx.custom_op.general provides execution for Brevitas-exported ops.

<a id="finn.custom_op.general.pwpolyfunction.PWPolyFunction"></a>

## PWPolyFunction Objects

```python
class PWPolyFunction(CustomOp)
```

ONNX custom op for piecewise polynomial activation functions.

This op is exported by the PWPolyFActivation PyTorch module and can be
executed during ONNX graph simulation. It approximates GELU, SiLU,
Sigmoid, and Tanh using piecewise polynomials.

<a id="finn.custom_op.general.pwpolyfunction.PWPolyFunction.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types()
```

Return node attribute types for the function name, K and polynomial degree.

<a id="finn.custom_op.general.pwpolyfunction.PWPolyFunction.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model)
```

Return a standard op that produces the same output shape.

PWPolyFunction is an element-wise activation, so output shape equals input shape.
Using Identity allows shape inference to work even when input shape is unknown.

<a id="finn.custom_op.general.pwpolyfunction.PWPolyFunction.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model)
```

Infer and set output datatype (always FLOAT32).

<a id="finn.custom_op.general.pwpolyfunction.PWPolyFunction.execute_node"></a>

#### execute\_node

```python
def execute_node(context, graph)
```

Execute the PWPolyF operation using numpy.

<a id="finn.custom_op.general.pwpolyfunction.PWPolyFunction.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Verify node attributes are valid.

<a id="finn.custom_op.general"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*