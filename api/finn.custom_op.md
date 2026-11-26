This page contains the complete API reference for all modules in the `finn.custom_op` package.

## Table of Contents

- [finn.custom\_op.fpgadataflow](#finncustom_opfpgadataflow)
- [finn.custom\_op.fpgadataflow.\_registry](#finncustom_opfpgadataflow_registry)
- [finn.custom\_op.fpgadataflow.attention](#finncustom_opfpgadataflowattention)
- [finn.custom\_op.fpgadataflow.attention\_heads](#finncustom_opfpgadataflowattention_heads)
- [finn.custom\_op.fpgadataflow.concat](#finncustom_opfpgadataflowconcat)
- [finn.custom\_op.fpgadataflow.convolutioninputgenerator](#finncustom_opfpgadataflowconvolutioninputgenerator)
- [finn.custom\_op.fpgadataflow.crop](#finncustom_opfpgadataflowcrop)
- [finn.custom\_op.fpgadataflow.dnncontainer](#finncustom_opfpgadataflowdnncontainer)
- [finn.custom\_op.fpgadataflow.duplicatestreams](#finncustom_opfpgadataflowduplicatestreams)
- [finn.custom\_op.fpgadataflow.elementwise\_binary](#finncustom_opfpgadataflowelementwise_binary)
- [finn.custom\_op.fpgadataflow.fmpadding](#finncustom_opfpgadataflowfmpadding)
- [finn.custom\_op.fpgadataflow.globalaccpool](#finncustom_opfpgadataflowglobalaccpool)
- [finn.custom\_op.fpgadataflow.hls](#finncustom_opfpgadataflowhls)
- [finn.custom\_op.fpgadataflow.hls.attention\_heads\_hls](#finncustom_opfpgadataflowhlsattention_heads_hls)
- [finn.custom\_op.fpgadataflow.hls.attention\_hls](#finncustom_opfpgadataflowhlsattention_hls)
- [finn.custom\_op.fpgadataflow.hls.checksum\_hls](#finncustom_opfpgadataflowhlschecksum_hls)
- [finn.custom\_op.fpgadataflow.hls.concat\_hls](#finncustom_opfpgadataflowhlsconcat_hls)
- [finn.custom\_op.fpgadataflow.hls.crop\_hls](#finncustom_opfpgadataflowhlscrop_hls)
- [finn.custom\_op.fpgadataflow.hls.duplicatestreams\_hls](#finncustom_opfpgadataflowhlsduplicatestreams_hls)
- [finn.custom\_op.fpgadataflow.hls.elementwise\_binary\_hls](#finncustom_opfpgadataflowhlselementwise_binary_hls)
- [finn.custom\_op.fpgadataflow.hls.globalaccpool\_hls](#finncustom_opfpgadataflowhlsglobalaccpool_hls)
- [finn.custom\_op.fpgadataflow.hls.hwsoftmax\_hls](#finncustom_opfpgadataflowhlshwsoftmax_hls)
- [finn.custom\_op.fpgadataflow.hls.input\_dilation\_hls](#finncustom_opfpgadataflowhlsinput_dilation_hls)
- [finn.custom\_op.fpgadataflow.hls.iodma\_hls](#finncustom_opfpgadataflowhlsiodma_hls)
- [finn.custom\_op.fpgadataflow.hls.labelselect\_hls](#finncustom_opfpgadataflowhlslabelselect_hls)
- [finn.custom\_op.fpgadataflow.hls.layernorm\_hls](#finncustom_opfpgadataflowhlslayernorm_hls)
- [finn.custom\_op.fpgadataflow.hls.lookup\_hls](#finncustom_opfpgadataflowhlslookup_hls)
- [finn.custom\_op.fpgadataflow.hls.matrixvectoractivation\_hls](#finncustom_opfpgadataflowhlsmatrixvectoractivation_hls)
- [finn.custom\_op.fpgadataflow.hls.outer\_shuffle\_hls](#finncustom_opfpgadataflowhlsouter_shuffle_hls)
- [finn.custom\_op.fpgadataflow.hls.pool\_hls](#finncustom_opfpgadataflowhlspool_hls)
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
- [finn.custom\_op.fpgadataflow.input\_dilation](#finncustom_opfpgadataflowinput_dilation)
- [finn.custom\_op.fpgadataflow.labelselect](#finncustom_opfpgadataflowlabelselect)
- [finn.custom\_op.fpgadataflow.layernorm](#finncustom_opfpgadataflowlayernorm)
- [finn.custom\_op.fpgadataflow.lookup](#finncustom_opfpgadataflowlookup)
- [finn.custom\_op.fpgadataflow.matrixvectoractivation](#finncustom_opfpgadataflowmatrixvectoractivation)
- [finn.custom\_op.fpgadataflow.memstream](#finncustom_opfpgadataflowmemstream)
- [finn.custom\_op.fpgadataflow.outer\_shuffle](#finncustom_opfpgadataflowouter_shuffle)
- [finn.custom\_op.fpgadataflow.pad1d](#finncustom_opfpgadataflowpad1d)
- [finn.custom\_op.fpgadataflow.pool](#finncustom_opfpgadataflowpool)
- [finn.custom\_op.fpgadataflow.pwpolyf](#finncustom_opfpgadataflowpwpolyf)
- [finn.custom\_op.fpgadataflow.requant](#finncustom_opfpgadataflowrequant)
- [finn.custom\_op.fpgadataflow.reshape](#finncustom_opfpgadataflowreshape)
- [finn.custom\_op.fpgadataflow.rtl](#finncustom_opfpgadataflowrtl)
- [finn.custom\_op.fpgadataflow.rtl.convolutioninputgenerator\_rtl](#finncustom_opfpgadataflowrtlconvolutioninputgenerator_rtl)
- [finn.custom\_op.fpgadataflow.rtl.crop\_rtl](#finncustom_opfpgadataflowrtlcrop_rtl)
- [finn.custom\_op.fpgadataflow.rtl.da\_codegen](#finncustom_opfpgadataflowrtlda_codegen)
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
- [finn.custom\_op.fpgadataflow.thresholding](#finncustom_opfpgadataflowthresholding)
- [finn.custom\_op.fpgadataflow.unsqueeze](#finncustom_opfpgadataflowunsqueeze)
- [finn.custom\_op.fpgadataflow.upsampler](#finncustom_opfpgadataflowupsampler)
- [finn.custom\_op.fpgadataflow.vectorvectoractivation](#finncustom_opfpgadataflowvectorvectoractivation)
- [finn.custom\_op.general](#finncustom_opgeneral)
- [finn.custom\_op.general.pwpolyfunction](#finncustom_opgeneralpwpolyfunction)

---

## finn.custom\_op.fpgadataflow

Registry for the ``finn.custom_op.fpgadataflow`` ONNX domain.

Holds the abstract layer definitions that ``hls/`` and ``rtl/`` specialize, plus
the structural ops (``StreamingDataflowPartition``, ``Shuffle``, ``DNNContainer``)
that have no backend because a transformation lowers or replaces them before
synthesis.

Every operator module decorates its op class(es) with ``@register_custom_op``;
importing the submodule (below) is enough to make the op resolvable via
``qonnx.custom_op.registry``. There is no hand-maintained list of ops.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls"></a>

---

## finn.custom\_op.fpgadataflow.\_registry

Shared custom-op registry used by the three fpgadataflow ONNX domains.

Each domain package owns a ``custom_op`` dictionary plus a decorator that fills
it; this module builds both so the three packages do not each re-implement them.

The decorator also adds every op to qonnx's own registry with
``add_op_to_domain``. ``getCustomOp`` and ``is_custom_op`` would find an op
through the dictionary alone, but ``get_ops_in_domain`` never reads it: it lists
the qonnx registry plus the classes in the package namespace. Registering there
lists an op no matter when it is registered (e.g. by a plugin or a test after
the package was imported).

<a id="finn.custom_op.fpgadataflow._registry.make_registry"></a>

#### make\_registry

```python
def make_registry(
    base_cls: type[CustomOp], domain: str
) -> tuple[dict[str, type[CustomOp]], Callable[[type[_OpT]], type[_OpT]]]
```

Create a custom-op dictionary and the decorator that registers into it.

**Arguments**:

- `base_cls` - Class every registered op must subclass. This is what
  distinguishes the domains from one another: ``CustomOp`` for the
  abstract layers, ``HLSBackend`` / ``RTLBackend`` for the backends.
- `domain` - ONNX domain the ops belong to, i.e. the ``__name__`` of the
  package that owns the registry.
  

**Returns**:

  A ``(custom_op, register_custom_op)`` pair. ``custom_op`` maps class name
  to class; ``register_custom_op`` is a pass-through decorator that inserts
  a class into it and into qonnx's registry for ``domain``.

<a id="finn.custom_op.fpgadataflow.upsampler"></a>

---

## finn.custom\_op.fpgadataflow.attention

Scaled dot-product attention hardware custom operator.

<a id="finn.custom_op.fpgadataflow.attention.softmax"></a>

#### softmax

```python
def softmax(x: np.ndarray, axis: int) -> np.ndarray
```

Compute a softmax with overflow handling matching the HLS operator.

On overflow of the exponential sum, the probability mass is distributed
equally over all occurrences of the maximum input value along ``axis``.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention"></a>

## ScaledDotProductAttention Objects

```python
@register_custom_op
class ScaledDotProductAttention(HWCustomOp)
```

Scaled dot-product attention abstraction layer.

Computes ``softmax(Q @ Kᵀ + mask) @ V`` with optional quantizing
thresholding activations after each matmul and the softmax, matching the
behavior of the attention-hlslib operator.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize the operator from an ONNX node.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return the dictionary of node attributes for this operator.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.shapes"></a>

#### shapes

```python
@property
def shapes() -> tuple[int, int, int, int]
```

Return the (QKDim, QLen, VDim, KVLen) shape configuration.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.folds"></a>

#### folds

```python
@property
def folds() -> tuple[int, int]
```

Return the (EmbFold, SeqFold) folding configuration.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.is_valid_folding"></a>

#### is\_valid\_folding

```python
@property
def is_valid_folding() -> bool
```

Return whether the folding evenly divides the folded dimensions.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.iterations"></a>

#### iterations

```python
@property
def iterations() -> int
```

Return the number of attention heads / batch iterations.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model: ModelWrapper) -> NodeProto
```

Return an ONNX node with the same shape inference behavior.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer the output datatype and update the input datatypes.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the attention operator in the configured simulation mode.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list
```

Verify node attribute/input/output correctness.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Get the datatype of the input at index ind.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Get the datatype of the output at index ind (there is just one).

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Get the shape of the input at index ind without folding.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, int, int]
```

Get the shape of the output without folding (there is just one).

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_normal_attention_shape"></a>

#### get\_normal\_attention\_shape

```python
def get_normal_attention_shape(ind: int = 0) -> tuple[int, int, int]
```

Get the shape of the attention weights without folding.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Get the shape of the input at index ind with folding.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Get the shape of the output at index ind with folding.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_folded_attention_shape"></a>

#### get\_folded\_attention\_shape

```python
def get_folded_attention_shape(ind: int = 0) -> tuple[int, ...]
```

Get the shape of the attention weights at index ind with folding.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Get the width of the input data stream at index ind.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Get the width of the output data stream at index ind.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.minimize_accumulator_width"></a>

#### minimize\_accumulator\_width

```python
def minimize_accumulator_width(model: ModelWrapper,
                               datatype_only: bool = False) -> None
```

Minimize the accumulator bit widths of the internal matmuls.

**Arguments**:

- `model` - The model containing this node (unused).
- `datatype_only` - Accepted for interface compatibility only: the
  attention accumulator is always derived from the datatype
  bounds.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_number_input_values"></a>

#### get\_number\_input\_values

```python
def get_number_input_values(ind: int = 0) -> int
```

Get the number of expected input values for the input at index ind.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values() -> int
```

Get the number of expected output values on the output stream.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_input_name_by_name"></a>

#### get\_input\_name\_by\_name

```python
def get_input_name_by_name(name: str) -> str
```

Resolve an optional input's logical name to its ONNX tensor name.

<a id="finn.custom_op.fpgadataflow.attention.ScaledDotProductAttention.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Derive the expected cycles given the folding configuration.

<a id="finn.custom_op.fpgadataflow.hwsoftmax"></a>

---

## finn.custom\_op.fpgadataflow.attention\_heads

Multi-head attention split and merge operators.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads"></a>

## SplitMultiHeads Objects

```python
@register_custom_op
class SplitMultiHeads(HWCustomOp)
```

Split input tensor into multiple attention heads.

This operator splits the input tensor after input projections to create
separate attention heads for multi-head attention mechanisms. The output
can be either packed as a single tensor or split into multiple output tensors.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize the SplitMultiHeads operator.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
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
def heads() -> int
```

Get number of attention heads.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.packed"></a>

#### packed

```python
@property
def packed() -> bool
```

Get packed attribute.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.dtype"></a>

#### dtype

```python
@property
def dtype() -> BaseDataType
```

Get data type attribute.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.num_elems"></a>

#### num\_elems

```python
@property
def num_elems() -> int
```

Get number of elements attribute.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.num_inputs"></a>

#### num\_inputs

```python
@property
def num_inputs() -> list[int]
```

Get number of inputs attribute.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model: ModelWrapper) -> NodeProto
```

Make an operation compatible with the output shape for shape inference.

Note: Propagates shape forward, i.e., never asks for the shape of the output,
even if it seems easier.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer the datatype of the node output.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the node.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list
```

Verify node attribute/input/output correctness.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Get input data type.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Get output data type.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Get normal input shape.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Get normal output shape.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Get folded input shape.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Get folded output shape.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Get input stream width.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Get output stream width.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values() -> int | dict[str, int]
```

Get the number of expected output values.

I.e. how many times read() could/should be called on any output stream
of this operator. With more than one head the multi-I/O RTL simulation
back-end requires this per output stream, as a dict.

<a id="finn.custom_op.fpgadataflow.attention_heads.SplitMultiHeads.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Derive the expected cycles of the operator given the folding configuration.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads"></a>

## MergeMultiHeads Objects

```python
@register_custom_op
class MergeMultiHeads(HWCustomOp)
```

Merging of attention heads (before output projections) custom operator.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize the operator.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Define attributes which must be present on this node.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.heads"></a>

#### heads

```python
@property
def heads() -> int
```

Get number of attention heads.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.packed"></a>

#### packed

```python
@property
def packed() -> bool
```

Get packed attribute.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.dtype"></a>

#### dtype

```python
@property
def dtype() -> BaseDataType
```

Get data type.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.num_elems"></a>

#### num\_elems

```python
@property
def num_elems() -> int
```

Get number of elements.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.num_inputs"></a>

#### num\_inputs

```python
@property
def num_inputs() -> list[int]
```

Get number of inputs.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.squeezed"></a>

#### squeezed

```python
@property
def squeezed() -> bool
```

Get squeezed attribute.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model: ModelWrapper) -> NodeProto
```

Make an operation compatible with the output shape for shape inference.

Note: Propagates shape forward, i.e., never asks for the shape of the
output, even if it seems easier.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer the datatype of the node output.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute multi-head slicing in simulation (either python c++ or rtl sim).

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list
```

Verify node attribute/input/output correctness.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Get input data type.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Get output data type.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Get normal input shape.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Get normal output shape.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Get folded input shape.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Get folded output shape.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Get input stream width.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Get output stream width.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values() -> int
```

Get the number of expected output values.

I.e. how many times read() could/should be called on any output stream
of this operator.

<a id="finn.custom_op.fpgadataflow.attention_heads.MergeMultiHeads.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Derive the expected cycles of the operator given the folding configuration.

<a id="finn.custom_op.fpgadataflow.attention"></a>

---

## finn.custom\_op.fpgadataflow.concat

Streaming concatenation hardware custom operator.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat"></a>

## StreamingConcat Objects

```python
@register_custom_op
class StreamingConcat(HWCustomOp)
```

Abstraction layer for HW implementation of Concat.

Only supports concatenating along the last (channel) axis.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.simd"></a>

#### simd

```python
@property
def simd() -> int
```

Get the SIMD parallelism.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.channels_per_stream"></a>

#### channels\_per\_stream

```python
@property
def channels_per_stream() -> list[int]
```

Get the number of channels concatenated from each input stream.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.num_input_vectors"></a>

#### num\_input\_vectors

```python
@property
def num_input_vectors() -> list[int]
```

Get the number of input vectors along the non-concat axes.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.input_datatypes"></a>

#### input\_datatypes

```python
@property
def input_datatypes() -> list[str]
```

Get the per-input FINN datatype names.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_n_inputs"></a>

#### get\_n\_inputs

```python
def get_n_inputs() -> int
```

Return number of inputs.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_total_elems"></a>

#### get\_total\_elems

```python
def get_total_elems() -> int
```

Return total elems.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return input datatype.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return output datatype.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.concat.StreamingConcat.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation"></a>

---

## finn.custom\_op.fpgadataflow.convolutioninputgenerator

Sliding-window (im2col) hardware custom operator for convolutions.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator"></a>

## ConvolutionInputGenerator Objects

```python
@register_custom_op
class ConvolutionInputGenerator(HWCustomOp)
```

Abstraction layer for HW implementation of ConvolutionInputGenerator.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.kernel_dim"></a>

#### kernel\_dim

```python
@property
def kernel_dim() -> list[int]
```

Get the convolution kernel dimensions [H, W].

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.ifm_channels"></a>

#### ifm\_channels

```python
@property
def ifm_channels() -> int
```

Get the number of input feature map channels.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.ifm_dim"></a>

#### ifm\_dim

```python
@property
def ifm_dim() -> list[int]
```

Get the input feature map spatial dimensions [H, W].

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.ofm_dim"></a>

#### ofm\_dim

```python
@property
def ofm_dim() -> list[int]
```

Get the output feature map spatial dimensions [H, W].

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.simd"></a>

#### simd

```python
@property
def simd() -> int
```

Get the SIMD parallelism.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.stride"></a>

#### stride

```python
@property
def stride() -> list[int]
```

Get the convolution stride [H, W].

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.dilation"></a>

#### dilation

```python
@property
def dilation() -> list[int]
```

Get the convolution dilation [H, W].

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.depthwise"></a>

#### depthwise

```python
@property
def depthwise() -> bool
```

Get whether this is a depthwise convolution.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.ram_style"></a>

#### ram\_style

```python
@property
def ram_style() -> str
```

Get the FPGA resource type for the input buffer.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.parallel_window"></a>

#### parallel\_window

```python
@property
def parallel_window() -> bool
```

Get whether the parallel-window output mode is enabled.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.dynamic_mode"></a>

#### dynamic\_mode

```python
@property
def dynamic_mode() -> bool
```

Get whether runtime-reprogrammable (dynamic) mode is enabled.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.use_parallel_window_output"></a>

#### use\_parallel\_window\_output

```python
def use_parallel_window_output() -> bool
```

Return whether all window pixels are streamed out in parallel.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.check_folding"></a>

#### check\_folding

```python
def check_folding() -> None
```

Check the folding: SIMD must divide IFMChannels.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return instream width.

Input and output stream width are equal for the sliding window function.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_1d_conv_attrs_normalized"></a>

#### get\_1d\_conv\_attrs\_normalized

```python
def get_1d_conv_attrs_normalized(
) -> tuple[int, list[int], list[int], list[int], list[int], list[int]]
```

Return 1d conv attrs normalized.

Supports both (1, D) and (D, 1) cases transparently: for the kernel,
presenting the input data of size D as [H, W] = [Y, X] = [1, D] or
[D, 1] effectively gives the same result. For consistency and ease of
programming, this function returns the attributes of the layer such that
[H, W] = [Y, X] = [1, D] or [D, 1] are always mapped to [1, D]. The
dummy ('1') dimension is the Y-dimension.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart: str) -> int
```

Return bram estimation.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart: str) -> int
```

Return lut estimation.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart: str) -> int
```

Return uram estimation.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator.ConvolutionInputGenerator.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

Uses an Im2Col node to calculate the output.

<a id="finn.custom_op.fpgadataflow.attention_heads"></a>

---

## finn.custom\_op.fpgadataflow.crop

Spatial cropping hardware custom operator.

<a id="finn.custom_op.fpgadataflow.crop.Crop"></a>

## Crop Objects

```python
@register_custom_op
class Crop(HWCustomOp)
```

Abstraction layer for Crop layers.

<a id="finn.custom_op.fpgadataflow.crop.Crop.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.crop.Crop.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.crop.Crop.dtype"></a>

#### dtype

```python
@property
def dtype() -> BaseDataType
```

Get the element data type.

<a id="finn.custom_op.fpgadataflow.crop.Crop.img_dim"></a>

#### img\_dim

```python
@property
def img_dim() -> list[int]
```

Get the input image dimensions [h, w].

<a id="finn.custom_op.fpgadataflow.crop.Crop.num_channels"></a>

#### num\_channels

```python
@property
def num_channels() -> int
```

Get the number of channels.

<a id="finn.custom_op.fpgadataflow.crop.Crop.crop_north"></a>

#### crop\_north

```python
@property
def crop_north() -> int
```

Get the number of rows cropped from the top.

<a id="finn.custom_op.fpgadataflow.crop.Crop.crop_south"></a>

#### crop\_south

```python
@property
def crop_south() -> int
```

Get the number of rows cropped from the bottom.

<a id="finn.custom_op.fpgadataflow.crop.Crop.crop_west"></a>

#### crop\_west

```python
@property
def crop_west() -> int
```

Get the number of columns cropped from the left.

<a id="finn.custom_op.fpgadataflow.crop.Crop.crop_east"></a>

#### crop\_east

```python
@property
def crop_east() -> int
```

Get the number of columns cropped from the right.

<a id="finn.custom_op.fpgadataflow.crop.Crop.simd"></a>

#### simd

```python
@property
def simd() -> int
```

Get the SIMD parallelism.

<a id="finn.custom_op.fpgadataflow.crop.Crop.num_input_vectors"></a>

#### num\_input\_vectors

```python
@property
def num_input_vectors() -> list[int]
```

Get the number of input vectors along the non-spatial axes.

<a id="finn.custom_op.fpgadataflow.crop.Crop.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.crop.Crop.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.crop.Crop.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.crop.Crop.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return input datatype.

<a id="finn.custom_op.fpgadataflow.crop.Crop.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.crop.Crop.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.crop.Crop.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.crop.Crop.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return output datatype.

<a id="finn.custom_op.fpgadataflow.crop.Crop.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.crop.Crop.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.crop.Crop.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow"></a>

---

## finn.custom\_op.fpgadataflow.dnncontainer

Custom op for wrapping a sub-graph (DNN) as a container node.

<a id="finn.custom_op.fpgadataflow.dnncontainer.DNNContainer"></a>

## DNNContainer Objects

```python
@register_custom_op
class DNNContainer(CustomOp)
```

ONNX custom op that encapsulates an entire DNN subgraph as one node.

<a id="finn.custom_op.fpgadataflow.dnncontainer.DNNContainer.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return attribute type definitions for DNNContainer.

<a id="finn.custom_op.fpgadataflow.dnncontainer.DNNContainer.get_nodeattr"></a>

#### get\_nodeattr

```python
def get_nodeattr(name: str) -> BaseNodeAttrValue
```

Get a node attribute by name, handling graph-type attributes.

Note: the graph-typed ``body`` attribute is returned as a
``ModelWrapper`` (use the :attr:`body` property for a typed accessor).
The return type is kept identical to the base method; callers that need
the ``ModelWrapper`` cast it themselves.

<a id="finn.custom_op.fpgadataflow.dnncontainer.DNNContainer.set_nodeattr"></a>

#### set\_nodeattr

```python
def set_nodeattr(name: str, value: SetNodeAttrValue) -> None
```

Set a node attribute by name, handling graph-type attributes.

In addition to the base value types, the graph-typed ``body`` attribute
may be set from a ``ModelWrapper`` or a raw ``GraphProto``.

<a id="finn.custom_op.fpgadataflow.dnncontainer.DNNContainer.body"></a>

#### body

```python
@property
def body() -> ModelWrapper
```

Return the contained DNN model (the ``body`` graph attribute).

<a id="finn.custom_op.fpgadataflow.dnncontainer.DNNContainer.io_map"></a>

#### io\_map

```python
@property
def io_map() -> str
```

Return the JSON-encoded mapping between container and subgraph I/O.

<a id="finn.custom_op.fpgadataflow.dnncontainer.DNNContainer.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model: ModelWrapper) -> NodeProto
```

Not supported - DNNContainer is a container node.

<a id="finn.custom_op.fpgadataflow.dnncontainer.DNNContainer.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer output datatype (not applicable for DNNContainer).

<a id="finn.custom_op.fpgadataflow.dnncontainer.DNNContainer.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: GraphProto) -> None
```

Execute the contained subgraph using the FINN ONNX executor.

<a id="finn.custom_op.fpgadataflow.dnncontainer.DNNContainer.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list[str]
```

Verify that the DNNContainer node has the correct number of attributes.

Note: the qonnx ``CustomOp.verify_node`` base is annotated ``-> None`` but
the FINN verification passes expect a list of messages.

<a id="finn.custom_op.fpgadataflow.pool"></a>

---

## finn.custom\_op.fpgadataflow.duplicatestreams

Stream-duplication hardware custom operator.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams"></a>

## DuplicateStreams Objects

```python
@register_custom_op
class DuplicateStreams(HWCustomOp)
```

Abstraction layer for HW implementation of DuplicateStreams.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.num_channels"></a>

#### num\_channels

```python
@property
def num_channels() -> int
```

Get the number of channels.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.pe"></a>

#### pe

```python
@property
def pe() -> int
```

Get the PE parallelism.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.num_output_streams"></a>

#### num\_output\_streams

```python
@property
def num_output_streams() -> int
```

Get the number of duplicated output streams to create.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.num_input_vectors"></a>

#### num\_input\_vectors

```python
@property
def num_input_vectors() -> list[int]
```

Get the number of input vectors along the non-channel axes.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_num_output_streams"></a>

#### get\_num\_output\_streams

```python
def get_num_output_streams() -> int
```

Return num output streams.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.check_folding"></a>

#### check\_folding

```python
def check_folding() -> None
```

Check the folding: PE must divide NumChannels.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal output shape.

The output shape of every output stream is the same, so this is
returned independently of the index.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded output shape.

The output shape of every output stream is the same, so this is
returned independently of the index.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model: ModelWrapper) -> NodeProto
```

Create shape compatible op.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return input stream width.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return output stream width.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values() -> dict[str, int]
```

Return the number of words each output stream produces, one entry per stream.

Every output carries a copy of the whole input, so this counts all
``numInputVectors`` dimensions, including a leading one that is not 1,
times the number of folds. It equals ``get_exp_cycles``.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return exp cycles.

Channels/PE * batch size * fmdim * fmdim.

<a id="finn.custom_op.fpgadataflow.duplicatestreams.DuplicateStreams.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

Passes the input to every output to make the abstraction layer executable.

<a id="finn.custom_op.fpgadataflow.convolutioninputgenerator"></a>

---

## finn.custom\_op.fpgadataflow.elementwise\_binary

Elementwise binary HW custom ops for FINN dataflow.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation"></a>

## ElementwiseBinaryOperation Objects

```python
class ElementwiseBinaryOperation(MemStreamOp)
```

Base class for elementwise binary dataflow operators.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.npy_op"></a>

#### npy\_op

```python
@property
def npy_op() -> Callable[..., Any]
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
def rtl_op() -> str | None
```

Return the RTL operator template string.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize the custom op wrapper.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return the node attribute schema for this operator.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.lhs_dtype"></a>

#### lhs\_dtype

```python
@property
def lhs_dtype() -> BaseDataType
```

Return the lhs data type as a QONNX ``DataType``.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.rhs_dtype"></a>

#### rhs\_dtype

```python
@property
def rhs_dtype() -> BaseDataType
```

Return the rhs data type as a QONNX ``DataType``.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.out_dtype"></a>

#### out\_dtype

```python
@property
def out_dtype() -> BaseDataType
```

Return the output data type as a QONNX ``DataType``.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.lhs_shape"></a>

#### lhs\_shape

```python
@property
def lhs_shape() -> list[int]
```

Return the stored lhs shape.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.rhs_shape"></a>

#### rhs\_shape

```python
@property
def rhs_shape() -> list[int]
```

Return the stored rhs shape.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.out_shape"></a>

#### out\_shape

```python
@property
def out_shape() -> list[int]
```

Return the stored output shape.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.lhs_style"></a>

#### lhs\_style

```python
@property
def lhs_style() -> str
```

Return the lhs input style attribute.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.rhs_style"></a>

#### rhs\_style

```python
@property
def rhs_style() -> str
```

Return the rhs input style attribute.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.pe"></a>

#### pe

```python
@property
def pe() -> int
```

Return the parallelism (PE) setting.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.broadcast_last_axis"></a>

#### broadcast\_last\_axis

```python
@property
def broadcast_last_axis() -> bool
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
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the elementwise op in a numpy-based context.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return input datatype for the requested index.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return output datatype for the requested index.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> list[int]
```

Return the non-folded input shape for the requested index.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> list[int]
```

Return the non-folded output shape.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded input shape for the requested index.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded output shape.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.memstream_depth"></a>

#### memstream\_depth

```python
def memstream_depth() -> int
```

Return the words of the constant right-hand side (WMEM).

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.calc_wmem"></a>

#### calc\_wmem

```python
def calc_wmem() -> int
```

Calculate and return WMEM.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return the input stream width in bits.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return the output stream width in bits.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.minimize_accumulator_width"></a>

#### minimize\_accumulator\_width

```python
def minimize_accumulator_width(model: ModelWrapper,
                               datatype_only: bool = False) -> BaseDataType
```

Minimize output bit-width when possible.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model: ModelWrapper,
                              datatype_only: bool = False) -> None
```

Minimize constant input bit-widths when possible.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return expected cycles based on the folded output shape.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart: str) -> int
```

Estimate the number of BRAM18 blocks used for parameter storage.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart: str) -> int
```

Estimate the number of URAM blocks used for parameter storage.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.bram_efficiency_estimation"></a>

#### bram\_efficiency\_estimation

```python
def bram_efficiency_estimation(fpgapart: str) -> float
```

Estimate BRAM parameter storage efficiency.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation(fpgapart: str) -> float
```

Estimate URAM parameter storage efficiency.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBinaryOperation.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart: str) -> int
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
def npy_op() -> Callable[..., Any]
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
def rtl_op() -> str | None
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
def get_nodeattr_types() -> NodeAttrTypes
```

Return the attribute schema including shift direction.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseBitShift.npy_op"></a>

#### npy\_op

```python
@property
def npy_op() -> Callable[..., Any]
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
def rtl_op() -> str | None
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
def npy_op() -> Callable[..., Any]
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
def rtl_op() -> str | None
```

Return the RTL operator template string.

<a id="finn.custom_op.fpgadataflow.elementwise_binary.ElementwiseMax.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model: ModelWrapper,
                              datatype_only: bool = False) -> None
```

Skip minimization when float comparisons would be incompatible.

<a id="finn.custom_op.fpgadataflow.streamingfifo"></a>

---

## finn.custom\_op.fpgadataflow.fmpadding

Feature-map zero-padding hardware custom operator.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding"></a>

## FMPadding Objects

```python
@register_custom_op
class FMPadding(HWCustomOp)
```

Abstraction layer for HW implementation of FMPadding.

Pads the input image by the given amount.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.img_dim"></a>

#### img\_dim

```python
@property
def img_dim() -> list[int]
```

Get the input image spatial dimensions [H, W].

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.padding"></a>

#### padding

```python
@property
def padding() -> list[int]
```

Get the total padding [H_begin, W_begin, H_end, W_end].

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.num_channels"></a>

#### num\_channels

```python
@property
def num_channels() -> int
```

Get the number of channels.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.simd"></a>

#### simd

```python
@property
def simd() -> int
```

Get the SIMD parallelism.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.num_input_vectors"></a>

#### num\_input\_vectors

```python
@property
def num_input_vectors() -> int
```

Get the batch size (input vectors per execution).

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_padded_odim"></a>

#### get\_padded\_odim

```python
def get_padded_odim() -> list[int]
```

Return the padded spatial size of the output.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.check_folding"></a>

#### check\_folding

```python
def check_folding() -> None
```

Check the folding: SIMD must divide NumChannels.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of output (same as input datatype).

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.fmpadding.FMPadding.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

Simulates the behavior with plain Python.

<a id="finn.custom_op.fpgadataflow.globalaccpool"></a>

---

## finn.custom\_op.fpgadataflow.globalaccpool

Global accumulate-pooling hardware custom operator.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool"></a>

## GlobalAccPool Objects

```python
@register_custom_op
class GlobalAccPool(HWCustomOp)
```

Abstraction layer for HW implementation of GlobalAccPool.

Sums each channel over the spatial axes (a non-normalized global average
pool); the output datatype is widened to hold the accumulated sum.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.num_channels"></a>

#### num\_channels

```python
@property
def num_channels() -> int
```

Get the number of channels.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.pe"></a>

#### pe

```python
@property
def pe() -> int
```

Get the PE parallelism.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.num_input_vectors"></a>

#### num\_input\_vectors

```python
@property
def num_input_vectors() -> list[int]
```

Get the number of input vectors along the non-channel axes.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.check_folding"></a>

#### check\_folding

```python
def check_folding() -> None
```

Check the folding: PE must divide NumChannels.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of output.

Determined from the accumulation extent and the input datatype.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return input stream width.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return output stream width.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return exp cycles.

Channels/PE * batch size * idim * idim + Channels/PE.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.minimize_accumulator_width"></a>

#### minimize\_accumulator\_width

```python
def minimize_accumulator_width(model: ModelWrapper,
                               datatype_only: bool = False) -> BaseDataType
```

Minimize the output datatype based on the accumulation range.

**Arguments**:

- `model` - The model containing this node.
- `datatype_only` - Not used: GlobalAccPool has no weights and always uses
  the datatype bounds.
  

**Returns**:

  The minimized output datatype.

<a id="finn.custom_op.fpgadataflow.globalaccpool.GlobalAccPool.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

Simulates the behavior with plain Python.

<a id="finn.custom_op.fpgadataflow.streamingdataflowpartition"></a>

---

## finn.custom\_op.fpgadataflow.hls

Registry for the ``finn.custom_op.fpgadataflow.hls`` ONNX domain.

Every ``*_hls`` module in this package decorates its op class(es) with
``@register_custom_op``; importing the submodule (below) is enough to make the
op resolvable via ``qonnx.custom_op.registry``. There is no hand-maintained
list of ops.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.attention\_heads\_hls

HLS backend specializations for attention head split/merge ops.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls"></a>

## SplitMultiHeads\_hls Objects

```python
@register_custom_op
class SplitMultiHeads_hls(SplitMultiHeads, HLSBackend)
```

HLS backend implementation for splitting attention heads.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return attribute definitions including HLS backend settings.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w() -> int
```

Return the maximum ap_int width used by this operator.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Populate global C++ includes for code generation.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Emit C++ type aliases and constant definitions.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data() -> None
```

Emit C++ code to read numpy input data for cppsim.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl() -> None
```

Emit C++ stream declarations for cppsim.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Emit C++ compute loop for head splitting.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm() -> None
```

Emit C++ code to write output streams to numpy files.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.save_as_npy"></a>

#### save\_as\_npy

```python
def save_as_npy() -> None
```

Emit C++ code for saving outputs as numpy (unused).

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Emit the top-level HLS function signature.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Emit HLS pragmas for interface synthesis.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.SplitMultiHeads_hls.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names(
) -> dict[str, list[tuple[str, int]] | list[str]]
```

Return interface names grouped by protocol.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls"></a>

## MergeMultiHeads\_hls Objects

```python
@register_custom_op
class MergeMultiHeads_hls(MergeMultiHeads, HLSBackend)
```

HLS backend implementation for merging attention heads.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return attribute definitions including HLS backend settings.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w() -> int
```

Return the maximum ap_int width used by this operator.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Populate global C++ includes for code generation.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Emit C++ type aliases and constant definitions.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data() -> None
```

Emit C++ code to read numpy input data for cppsim.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl() -> None
```

Emit C++ stream declarations for cppsim.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Emit C++ compute loop for head merging.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm() -> None
```

Emit C++ code to write output streams to numpy files.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.save_as_npy"></a>

#### save\_as\_npy

```python
def save_as_npy() -> None
```

Emit C++ code for saving outputs as numpy (unused).

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Emit the top-level HLS function signature.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Emit HLS pragmas for interface synthesis.

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls.MergeMultiHeads_hls.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names(
) -> dict[str, list[tuple[str, int]] | list[str]]
```

Return interface names grouped by protocol.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.attention\_hls

HLS backend implementation of scaled dot-product attention operator.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls"></a>

## ScaledDotProductAttention\_hls Objects

```python
@register_custom_op
class ScaledDotProductAttention_hls(ScaledDotProductAttention, HLSBackend)
```

HLS Backend specialization of the Scaled Dot-product Attention Operator.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return node attributes matching the HLS operator.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w() -> int
```

Return the maximum width of any ap_int used in this operator.

Calculates the maximum bit width required across all inputs, outputs,
and optional mask elements for use in determining the widest ap_int
type needed for HLS synthesis.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Generate list of C++ includes to be placed at the top of the generated code.

Adds necessary header files for the attention operator HLS implementation,
including FINN HLSLIB activation functions and the attention-specific
HLS implementation header.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.generate_params"></a>

#### generate\_params

```python
def generate_params(model: ModelWrapper,
                    path: str | Path,
                    fpgapart: str | None = None) -> None
```

Generate C++ parameters file including activation function thresholds.

Creates parameter files including activation function thresholds and
other configuration parameters needed for HLS synthesis. The code
generation directory is specified as an argument to work for both
RTL and C++ simulation modes.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Generate C++ code of type alias, global constant and macro definitions.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Generate C++ code for calling the computation part of the operator.

Creates the main HLS computation call with proper RAM style directives
for thresholds and mask storage, along with necessary pragmas for
threshold arrays and storage binding.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Generate the head of the C++ function from which the IP block will be generated.

Creates the function signature describing the top level interface of the
attention operator for HLS synthesis (ipgen).

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Generate C++ pragmas to be inserted into the main function.

Makes the top-level function a dataflow region and creates HLS interface
directives specifying how to create RTL ports for the top-level function
arguments in both C++ simulation and ipgen-blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls.ScaledDotProductAttention_hls.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names(
) -> dict[str, list[tuple[str, int]] | list[str]]
```

Return the names of input and output interfaces grouped by protocol.

Collects interface names in a dictionary organized by protocol type
(clock, reset, AXI stream, etc.) for Verilog module generation.

<a id="finn.custom_op.fpgadataflow.hls.input_dilation_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.checksum\_hls

Module for checksum hls.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls"></a>

## CheckSum\_hls Objects

```python
@register_custom_op
class CheckSum_hls(HLSBackend, HWCustomOp)
```

Class that corresponds to custom_hls checksum function.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: "NodeProto", **kwargs: Any) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return the dictionary of node attributes for the CheckSum operator.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.words_per_frame"></a>

#### words\_per\_frame

```python
@property
def words_per_frame() -> int
```

Return the number of data words in a frame.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.items_per_word"></a>

#### items\_per\_word

```python
@property
def items_per_word() -> int
```

Return the subword count per data word.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.folded_shape"></a>

#### folded\_shape

```python
@property
def folded_shape() -> list[int]
```

Return the folded shape of the input/output.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: "ModelWrapper") -> None
```

Infer the node output datatype from the input datatype.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> list[int]
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> list[int]
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> list[int]
```

Return normal input shape, derived from the folded shape.

Checksum nodes are inserted in between fpgadataflow nodes. The folded
shape could be for example ``(1, nf, pe)`` with ``nf`` (neuron folding)
equal to ``mh // pe``; the normal input shape is then ``(1, mh)``. So the
two inner dimensions are multiplied together and prepended by all
previous dimensions.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w() -> int
```

Return ap int max w.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> Sequence[int]
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.npy_to_dynamic_output"></a>

#### npy\_to\_dynamic\_output

```python
def npy_to_dynamic_output(context: dict[str, np.ndarray]) -> None
```

Return npy to dynamic output.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data() -> None
```

Return read npy data.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl() -> None
```

Return strm decl.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm() -> None
```

Return dataoutstrm.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls.CheckSum_hls.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names() -> dict
```

Return verilog top module intf names.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.concat\_hls

HLS backend implementation of the streaming concatenation operator.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls.StreamingConcat_hls"></a>

## StreamingConcat\_hls Objects

```python
@register_custom_op
class StreamingConcat_hls(StreamingConcat, HLSBackend)
```

Streaming concatenation node with dynamically generated HLS.

Only supports concatenating along the last axis.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls.StreamingConcat_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: "NodeProto", **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls.StreamingConcat_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls.StreamingConcat_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls.StreamingConcat_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls.StreamingConcat_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls.StreamingConcat_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls.StreamingConcat_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls.StreamingConcat_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.crop\_hls

HLS backend implementation of the spatial cropping operator.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls.Crop_hls"></a>

## Crop\_hls Objects

```python
@register_custom_op
class Crop_hls(Crop, HLSBackend)
```

Crop node with dynamically generated HLS.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls.Crop_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: "NodeProto", **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls.Crop_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls.Crop_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls.Crop_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls.Crop_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls.Crop_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls.Crop_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls.Crop_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.duplicatestreams\_hls

HLS backend implementation of the stream-duplication operator.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls"></a>

## DuplicateStreams\_hls Objects

```python
@register_custom_op
class DuplicateStreams_hls(DuplicateStreams, HLSBackend)
```

Class that corresponds to finn-hlslib function of the same name.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: "NodeProto", **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list[str]
```

Verify node.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.timeout_condition"></a>

#### timeout\_condition

```python
def timeout_condition() -> None
```

Return timeout condition.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls.DuplicateStreams_hls.timeout_read_stream"></a>

#### timeout\_read\_stream

```python
def timeout_read_stream() -> None
```

Return timeout read stream.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls"></a>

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
def get_nodeattr_types() -> NodeAttrTypes
```

Get node attribute types for this operator.

Returns
-------
dict
    Dictionary of node attribute names and their types.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w() -> int
```

Get maximum ap_int width used in this operator.

Returns
-------
int
    Maximum bit width of any ap_int used in the operator.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.adapt_for_loop_body"></a>

#### adapt\_for\_loop\_body

```python
def adapt_for_loop_body(input_types: list) -> None
```

Adapt elementwise binary operator for loop body execution.

When an elementwise operator is placed inside a loop, parameters that
are indexed per iteration (PARAMETER type) need to be received as
streaming inputs rather than embedded constants. This method changes
the lhs_style/rhs_style attributes from "const" to "input" as needed.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.code_generation_ipgen"></a>

#### code\_generation\_ipgen

```python
def code_generation_ipgen(model: ModelWrapper, fpgapart: str,
                          clk: float) -> None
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
def generate_params(model: ModelWrapper,
                    path: str | Path,
                    fpgapart: str | None = None) -> None
```

Generate C++ parameters file for constant initializer inputs.

Parameters
----------
model : ModelWrapper
    The ONNX model wrapper.
path : str | Path
    Path to the code generation directory.
fpgapart : str | None
    Target FPGA part (unused, the parameter layout is device independent).

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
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
def get_verilog_top_module_intf_names(
) -> dict[str, list[tuple[str, int]] | list[str]]
```

Get the names of input and output interfaces grouped by protocol.

Returns
-------
dict
    Dictionary mapping protocol types to interface names.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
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

**Arguments**:

- `inp_val` - Input tensor in its normal (non-folded) shape.
- `ind` - Index of the input.
  

**Returns**:

  The input tensor in the layout expected by the cppsim npy reader.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls.ElementwiseBinaryOperation_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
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

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.globalaccpool\_hls

HLS backend implementation of the global accumulate-pooling operator.

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls.GlobalAccPool_hls"></a>

## GlobalAccPool\_hls Objects

```python
@register_custom_op
class GlobalAccPool_hls(GlobalAccPool, HLSBackend)
```

Class that corresponds to finn-hlslib AccPool_Batch function.

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls.GlobalAccPool_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: "NodeProto", **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls.GlobalAccPool_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls.GlobalAccPool_hls.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list[str]
```

Verify node.

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls.GlobalAccPool_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls.GlobalAccPool_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls.GlobalAccPool_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls.GlobalAccPool_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls.GlobalAccPool_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.hwsoftmax\_hls

HLS backend implementation of the hardware softmax operator.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls"></a>

## HWSoftmax\_hls Objects

```python
@register_custom_op
class HWSoftmax_hls(HWSoftmax, HLSBackend)
```

Class for HW Softmax hls.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: "NodeProto", **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return the expected cycle count including per-vector stalls and pipeline overhead.

**Returns**:

- `int` - Expected number of clock cycles for one inference.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.hwsoftmax_hls.HWSoftmax_hls.timeout_value"></a>

#### timeout\_value

```python
def timeout_value() -> None
```

Set the timeout value for HLS functions defined for one clock cycle.

<a id="finn.custom_op.fpgadataflow.hls.squeeze_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.input\_dilation\_hls

HLS backend implementation of the input-dilation operator.

<a id="finn.custom_op.fpgadataflow.hls.input_dilation_hls.InputDilation_hls"></a>

## InputDilation\_hls Objects

```python
@register_custom_op
class InputDilation_hls(InputDilation, HLSBackend)
```

HLS backend implementation of input dilation.

Uses the finn-hlslib ``FMPadding_Pixel_Nonsquare`` streamtools function.

<a id="finn.custom_op.fpgadataflow.hls.input_dilation_hls.InputDilation_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: "NodeProto", **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.input_dilation_hls.InputDilation_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.input_dilation_hls.InputDilation_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.input_dilation_hls.InputDilation_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.input_dilation_hls.InputDilation_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.input_dilation_hls.InputDilation_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.input_dilation_hls.InputDilation_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.iodma\_hls

Module for iodma hls.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls"></a>

## IODMA\_hls Objects

```python
@register_custom_op
class IODMA_hls(HLSBackend, HWCustomOp)
```

Class that corresponds to finn-hlslib DMA function(s).

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: "NodeProto", **kwargs: Any) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return the dictionary of node attributes for the IODMA operator.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.num_channels"></a>

#### num\_channels

```python
@property
def num_channels() -> int
```

Return the number of channels moved by the DMA.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.stream_width"></a>

#### stream\_width

```python
@property
def stream_width() -> int
```

Return the AXI-Stream interface width in bits.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.intf_width"></a>

#### intf\_width

```python
@property
def intf_width() -> int
```

Return the AXI-MM interface width in bits.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.direction"></a>

#### direction

```python
@property
def direction() -> str
```

Return the DMA direction ("in" or "out").

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.burst_mode"></a>

#### burst\_mode

```python
@property
def burst_mode() -> str
```

Return the AXI-MM burst mode ("increment" or "wrap").

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.intf_name"></a>

#### intf\_name

```python
@property
def intf_name() -> str
```

Return the configured AXI-MM interface name (empty for the default).

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.num_input_vectors"></a>

#### num\_input\_vectors

```python
@property
def num_input_vectors() -> list[int]
```

Return the shape describing the number of input vectors per execution.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the normal (unfolded) input shape.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the normal (unfolded) output shape.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded input shape (stream side only).

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded output shape (stream side only).

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: "ModelWrapper") -> None
```

Infer the node output datatype from the input datatype.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return the FINN DataType of the input.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return the FINN DataType of the output (same as the input datatype).

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return the input stream width in bits.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return the output stream width in bits.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values() -> int
```

Return the number of expected output values from the operator.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w() -> int
```

Return the maximum width of any ap_int used in this module.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node (no-op for the IODMA).

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls.IODMA_hls.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names() -> dict
```

Return verilog top module intf names.

<a id="finn.custom_op.fpgadataflow.labelselect"></a>

---

## finn.custom\_op.fpgadataflow.hls.labelselect\_hls

HLS backend implementation of the top-K label-selection operator.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls"></a>

## LabelSelect\_hls Objects

```python
@register_custom_op
class LabelSelect_hls(LabelSelect, HLSBackend)
```

Class that corresponds to finn-hlslib LabelSelect_Batch function.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: "NodeProto", **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list[str]
```

Verify node.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data() -> None
```

Return read npy data.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Emit the HLS interface pragmas and pipeline the top if a call is one beat.

<a id="finn.custom_op.fpgadataflow.hls.labelselect_hls.LabelSelect_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.layernorm\_hls

HLS backend implementation of the layer-normalization operator.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls"></a>

## LayerNorm\_hls Objects

```python
@register_custom_op
class LayerNorm_hls(LayerNorm, HLSBackend)
```

HLS backend implementation of LayerNorm.

Uses the finn-hlslib ``layernorm`` streamtools function.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: "NodeProto", **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls.LayerNorm_hls.timeout_value"></a>

#### timeout\_value

```python
def timeout_value() -> None
```

Set the timeout value for HLS functions defined for one clock cycle.

<a id="finn.custom_op.fpgadataflow.hls.pool_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.lookup\_hls

HLS backend implementation of the embedding-lookup operator.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls"></a>

## Lookup\_hls Objects

```python
@register_custom_op
class Lookup_hls(Lookup, HLSBackend)
```

Streaming elementwise HLS lookup, mapping indices to values.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: "NodeProto", **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.code_generation_ipgen"></a>

#### code\_generation\_ipgen

```python
def code_generation_ipgen(model: ModelWrapper, fpgapart: str,
                          clk: float) -> None
```

Generate C++ code and TCL script for IP generation.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm() -> None
```

Return dataoutstrm.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.generate_params"></a>

#### generate\_params

```python
def generate_params(model: ModelWrapper,
                    path: str | Path,
                    fpgapart: str | None = None) -> None
```

Generate params.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.lookup_hls.Lookup_hls.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w() -> int
```

Return ap int max w.

<a id="finn.custom_op.fpgadataflow.hls.globalaccpool_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.matrixvectoractivation\_hls

HLS backend implementation of the MatrixVectorActivation (MVAU) layer.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls"></a>

## MVAU\_hls Objects

```python
@register_custom_op
class MVAU_hls(MVAU, HLSBackend)
```

Corresponds to finn-hlslib MatrixVectorActivation_Batch function.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return node attribute types, combining MVAU and HLSBackend attributes.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart: str) -> int
```

Calculate resource estimations for LUTs based on:
- FINN-R: An End-to-End Deep-Learning Framework for Fast
Exploration of Quantized Neural Networks
- M. Blott, T. B. Preusser, N. J. Fraser, G. Gambardella, K. O'Brien,
Y. Umuroglu, M. Leeser and K. Vissers
- 12. Sep 2018.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.dsp_estimation"></a>

#### dsp\_estimation

```python
def dsp_estimation(fpgapart: str) -> int
```

Estimate the number of DSP slices used for the multiplications (0 if resType is lut).

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.code_generation_ipgen"></a>

#### code\_generation\_ipgen

```python
def code_generation_ipgen(model: ModelWrapper, fpgapart: str,
                          clk: float) -> None
```

Generate c++ code and tcl script for ip generation.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.get_template_param_values"></a>

#### get\_template\_param\_values

```python
def get_template_param_values() -> dict[str, str]
```

Return the template parameter values according to input, output and weight
data types.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Populate the C++ includes for the generated HLS code.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Emit C++ macro definitions for matrix dimensions, folding and datatypes.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data() -> None
```

Emit C++ code that reads the input (and streamed weight) numpy data for cppsim.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl() -> None
```

Emit C++ stream declarations for the input, weight and output streams.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Emit the C++ call to the finn-hlslib MVAU kernel for the selected mem_mode.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm() -> None
```

Emit C++ code that writes the output stream to a numpy file for cppsim.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.save_as_npy"></a>

#### save\_as\_npy

```python
def save_as_npy() -> None
```

Emit C++ code for saving outputs as numpy (unused, handled by dataoutstrm).

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Emit the top-level HLS function signature for the selected mem_mode.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.single_iteration_per_call"></a>

#### single\_iteration\_per\_call

```python
def single_iteration_per_call() -> bool
```

Return True if every call of the HLS top processes exactly one weight tile of one
input vector (WMEM=1, one input vector, static weights), i.e. no loop remains
to pipeline and the top function itself has to be pipelined.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Emit HLS interface, resource and array partition pragmas.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w() -> int
```

Return the maximum ap_int width needed, accounting for the
weight stream and single-PE entries.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: GraphProto) -> None
```

Execute the node via cppsim or rtlsim, handling weight inputs per mem_mode.

**Arguments**:

- `context` - Dictionary mapping tensor names to numpy arrays.
- `graph` - ONNX graph containing this node.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model: ModelWrapper,
                              datatype_only: bool = False) -> BaseDataType
```

Minimize weight and threshold datatypes, with HLS-specific adjustments.

The HLS implementation uses the threshold datatype for comparisons.
When the threshold datatype is narrower than the accumulator datatype,
accumulator values get truncated, which can cause incorrect results.
To prevent this, ensure threshold datatype is at least as wide as
accumulator datatype.

**Arguments**:

- `model` - FINN ModelWrapper containing this node.
- `datatype_only` - If True, skip value-based minimization. See base class.
  

**Returns**:

  The (possibly updated) weight datatype.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.instantiate_ip"></a>

#### instantiate\_ip

```python
def instantiate_ip(cmd: list[str]) -> None
```

Append Vivado IPI commands that instantiate the HLS IP for this node.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.outer\_shuffle\_hls

HLS backend implementation of the outer (rank-preserving) transpose.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.auto_size_simd"></a>

#### auto\_size\_simd

```python
def auto_size_simd(i_dim: int, simd: int) -> int | None
```

Return the smallest divisor d of ``i_dim`` such that d > ``simd``.

If no such divisor exists, return None.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls"></a>

## OuterShuffle\_hls Objects

```python
@register_custom_op
class OuterShuffle_hls(OuterShuffle, HLSBackend)
```

HLS backend implementation of OuterShuffle.

Uses the finn-hlslib ``input_gen`` streamtools function.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.outer_shuffle_hls.OuterShuffle_hls.timeout_value"></a>

#### timeout\_value

```python
def timeout_value() -> None
```

Set the timeout value for HLS functions defined for one clock cycle.

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.pool\_hls

HLS backend implementation of the generic pooling operator.

<a id="finn.custom_op.fpgadataflow.hls.pool_hls.Pool_hls"></a>

## Pool\_hls Objects

```python
@register_custom_op
class Pool_hls(Pool, HLSBackend)
```

Class that corresponds to the finn-hlslib ``Pool_batch`` function.

Requires ``ConvolutionInputGenerator(depthwise == 1)`` to format its input.

Input shape ``(BatchSize, OutImgDim, OutImgDim, TotalKernelSize * Channels)``
Output shape ``(BatchSize, OutImgDim, OutImgDim, Channels)``

**Notes**:

  * The input shape was chosen to be compatible with im2col (only true when there
  is not folding).
  * The actual data layout produced by the hlslib kernels is different
  for depthwise ops.
  
  * depthwise SWG: ``(1, OFMDim, OFMDim, IFMChannels/PE, K, K, PE)``
  
  Channels can be folded using PE (SIMD from the input perspective).

<a id="finn.custom_op.fpgadataflow.hls.pool_hls.Pool_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.pool_hls.Pool_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Get dictionary of custom node attributes with their types and default values.

<a id="finn.custom_op.fpgadataflow.hls.pool_hls.Pool_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

List include directives for generated HLS code.

<a id="finn.custom_op.fpgadataflow.hls.pool_hls.Pool_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Constant and type definitions for generated HLS code.

<a id="finn.custom_op.fpgadataflow.hls.pool_hls.Pool_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Generate the computational part of the HLS C++ code.

<a id="finn.custom_op.fpgadataflow.hls.pool_hls.Pool_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Generate HLS pragmas to apply to the HLS C++ code.

<a id="finn.custom_op.fpgadataflow.hls.pool_hls.Pool_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Blackbox function interface from which the IP will be generated.

<a id="finn.custom_op.fpgadataflow.hls.pool_hls.Pool_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: GraphProto) -> None
```

Execute the node in HLS C++ simulation.

<a id="finn.custom_op.fpgadataflow.hls.elementwise_binary_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.requant\_hls

HLS backend implementation of the uniform-affine requantization operator.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls"></a>

## Requant\_hls Objects

```python
@register_custom_op
class Requant_hls(Requant, HLSBackend)
```

HLS backend for Requant operation.

Computes: ``clip(round(x * scale + bias), min, max)``

Scale and bias are embedded as constants in the generated HLS code.
Per-channel scale and bias are supported. When scale=1 and bias=0,
the generated code skips the unnecessary multiply/add operations.

Note: This backend is primarily for FLOAT32 inputs. For integer inputs,
prefer Requant_rtl which is more efficient.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return expected number of cycles for execution.

Adds a constant offset to account for HLS pipeline initialization overhead.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.generate_params"></a>

#### generate\_params

```python
def generate_params(model: ModelWrapper,
                    path: str | Path,
                    fpgapart: str | None = None) -> None
```

Generate scale and bias parameter arrays as HLS header file.

**Arguments**:

- `model` - The model holding the scale/bias initializers of this node.
- `path` - Directory in which ``params.h`` is written.
- `fpgapart` - Target FPGA part (unused, the HLS parameters are device-independent).

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data() -> None
```

Generate code for reading input data from .npy file.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl() -> None
```

Generate stream declarations for C++ simulation.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm() -> None
```

Generate code for writing output data to .npy file.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.save_as_npy"></a>

#### save\_as\_npy

```python
def save_as_npy() -> None
```

Empty - output saving is handled in dataoutstrm.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.requant_hls.Requant_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: GraphProto) -> None
```

Execute the node using cppsim or rtlsim.

Custom implementation that only passes input 0 (data), since scale and
bias are embedded as parameters in the generated code.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.split\_hls

HLS backend implementation of the streaming channel-split operator.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls"></a>

## StreamingSplit\_hls Objects

```python
@register_custom_op
class StreamingSplit_hls(StreamingSplit, HLSBackend)
```

Streaming split node with dynamically generated HLS.

Only supports splitting along the last axis.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: GraphProto) -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls.timeout_condition"></a>

#### timeout\_condition

```python
def timeout_condition() -> None
```

Return timeout condition.

<a id="finn.custom_op.fpgadataflow.hls.split_hls.StreamingSplit_hls.timeout_read_stream"></a>

#### timeout\_read\_stream

```python
def timeout_read_stream() -> None
```

Return timeout read stream.

<a id="finn.custom_op.fpgadataflow.hls.iodma_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.squeeze\_hls

HLS backend implementation of the Squeeze operator.

Note: the HLS implementation is identical to the Unsqueeze operator; these
could potentially be unified.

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
def get_nodeattr_types() -> NodeAttrTypes
```

Return the dictionary of node attributes for the HLS Squeeze operator.

<a id="finn.custom_op.fpgadataflow.hls.squeeze_hls.Squeeze_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Generate the list of C++ includes for the top of the generated code.

<a id="finn.custom_op.fpgadataflow.hls.squeeze_hls.Squeeze_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Generate C++ code for type alias, global constant, and macro definitions.

<a id="finn.custom_op.fpgadataflow.hls.squeeze_hls.Squeeze_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: GraphProto) -> None
```

Execute node via the generic HLSBackend implementation (cppsim/rtlsim).

<a id="finn.custom_op.fpgadataflow.hls.squeeze_hls.Squeeze_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Generate the C++ code for the computation part of the operator.

<a id="finn.custom_op.fpgadataflow.hls.squeeze_hls.Squeeze_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Generate the C++ function signature for IP block generation.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.streamingdatawidthconverter\_hls

HLS backend implementation of the streaming data-width converter.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls"></a>

## StreamingDataWidthConverter\_hls Objects

```python
@register_custom_op
class StreamingDataWidthConverter_hls(StreamingDataWidthConverter, HLSBackend)
```

Corresponds to the finn-hlslib StreamingDataWidthConverter_Batch function.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.get_iowidth_lcm"></a>

#### get\_iowidth\_lcm

```python
def get_iowidth_lcm() -> int
```

Return the least common multiple of the input and output stream widths.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.needs_lcm"></a>

#### needs\_lcm

```python
def needs_lcm() -> bool
```

Return whether the widths have a non-integer ratio.

In that case the HLS implementation has to go through an intermediate
LCM-wide stream.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl() -> None
```

Return strm decl.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls.StreamingDataWidthConverter_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: GraphProto) -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.unsqueeze_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.streamingfifo\_hls

HLS backend implementation of the streaming FIFO (virtual FIFO for live sizing).

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls"></a>

## StreamingFIFO\_hls Objects

```python
@register_custom_op
class StreamingFIFO_hls(StreamingFIFO, HLSBackend)
```

HLS-based FIFO implementation.

Currently only used as a virtual FIFO for live FIFO-sizing.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Add the global include for the virtual FIFO implementation.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl() -> None
```

Return strm decl.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Return pragmas.

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names(
) -> dict[str, list[tuple[str, int]] | list[str]]
```

Return verilog top module intf names (adds the AXI-lite control interface).

<a id="finn.custom_op.fpgadataflow.hls.streamingfifo_hls.StreamingFIFO_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: GraphProto) -> None
```

Execute node.

Only ``cppsim`` (a shape-preserving no-op) is supported; the virtual
HLS FIFO has no standalone RTL simulation model.

<a id="finn.custom_op.fpgadataflow.hls.split_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.thresholding\_hls

HLS implementation of the Thresholding (multi-threshold activation) layer.

Provides the Thresholding_hls class, which maps the multi-threshold activation onto
the finn-hlslib ``Thresholding_Batch`` / ``Thresholding_Stream_Batch`` kernels, with
embedded or decoupled (streamed) threshold memories and optional runtime-writeable
thresholds.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls"></a>

## Thresholding\_hls Objects

```python
@register_custom_op
class Thresholding_hls(Thresholding, HLSBackend, MemStreamOp)
```

Class that corresponds to finn-hls Thresholding_Batch function.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: Any) -> None
```

Initialize the Thresholding_hls layer.

**Arguments**:

- `onnx_node` - ONNX node representing this operation.
- `**kwargs` - Additional arguments passed to parent classes.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return node attribute types, adding mem_mode, ram_style and runtime_writeable_weights.

**Returns**:

  Dictionary mapping attribute names to their type specifications.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.memstream_depth"></a>

#### memstream\_depth

```python
def memstream_depth() -> int
```

Return the threshold words of one set (TMEM).

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart: str) -> int
```

Calculate BRAM cost if resource set to BRAM.

**Arguments**:

- `fpgapart` - Target FPGA part (unused).
  

**Returns**:

  Number of BRAM blocks required.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart: str) -> int
```

Calculate URAM cost if resource set to URAM.

**Arguments**:

- `fpgapart` - Target FPGA part (unused).
  

**Returns**:

  Number of URAM blocks required.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.bram_efficiency_estimation"></a>

#### bram\_efficiency\_estimation

```python
def bram_efficiency_estimation(fpgapart: str) -> float
```

Return the fraction of estimated BRAM capacity actually used by thresholds.

**Arguments**:

- `fpgapart` - Target FPGA part, forwarded to the BRAM estimation.
  

**Returns**:

  Ratio of threshold bits to allocated BRAM bits (1 if no BRAM is used).

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation(fpgapart: str) -> float
```

Return the fraction of estimated URAM capacity actually used by thresholds.

**Arguments**:

- `fpgapart` - Target FPGA part, forwarded to the URAM estimation.
  

**Returns**:

  Ratio of threshold bits to allocated URAM bits (1 if no URAM is used).

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart: str) -> int
```

Calculate LUT cost, taking memory resource type into account.

**Arguments**:

- `fpgapart` - Target FPGA part (unused).
  

**Returns**:

  Number of LUTs required for comparators and optional LUTRAM.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w() -> int
```

Return the maximum ap_int width, including the threshold stream in decoupled mode.

**Returns**:

  Maximum bitwidth of any ap_int used in the operator.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.code_generation_ipgen"></a>

#### code\_generation\_ipgen

```python
def code_generation_ipgen(model: ModelWrapper, fpgapart: str,
                          clk: float) -> None
```

Generate C++ code and tcl script for IP generation.

**Arguments**:

- `model` - The ONNX model wrapper.
- `fpgapart` - Target FPGA part name.
- `clk` - Clock period in nanoseconds.
  

**Raises**:

- `FINNUserError` - If URAM thresholds are requested in a configuration the
  target device or tool version cannot support.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.get_template_param_values"></a>

#### get\_template\_param\_values

```python
def get_template_param_values() -> dict[str, str]
```

Return the template parameter values according to input and output data types.

**Returns**:

  Dictionary of template parameter names to their values.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.make_weight_file"></a>

#### make\_weight\_file

```python
def make_weight_file(weights: np.ndarray, weight_file_mode: str,
                     weight_file_name: str) -> None
```

Produce a file containing given weights (thresholds) in appropriate format.

This file can be used for either synthesis or run-time reconfig of weights.

**Arguments**:

- `weights` - Numpy array with weights to be put into the file.
- `weight_file_mode` - One of {hls_header, decoupled_verilog_dat,
  decoupled_runtime, decoupled_npy}.
- `weight_file_name` - Filename for the weight file to be generated.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.generate_params"></a>

#### generate\_params

```python
def generate_params(model: ModelWrapper,
                    path: str | Path,
                    fpgapart: str | None = None) -> None
```

Write threshold parameter files (header or decoupled npy/dat) into the given path.

**Arguments**:

- `model` - The ONNX model wrapper containing initializers.
- `path` - Code generation directory path.
- `fpgapart` - Target FPGA part (unused).

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the node via cppsim or rtlsim, including streamed thresholds if decoupled.

**Arguments**:

- `context` - Execution context containing input/output tensors.
- `graph` - The ONNX graph (unused but required by interface).

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Populate the C++ includes for the generated HLS code.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Emit C++ macro definitions for channel count, folding, steps and datatypes.

**Arguments**:

- `var` - Unused parameter for compatibility with base class.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data() -> None
```

Emit C++ code that reads the input (and streamed threshold) numpy data for cppsim.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl() -> None
```

Emit C++ stream declarations for the input, threshold and output streams.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Emit the C++ call to the finn-hlslib Thresholding kernel for the selected mem_mode.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm() -> None
```

Emit C++ code that writes the output stream to a numpy file for cppsim.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Emit the top-level HLS function signature for the selected mem_mode.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.pragmas"></a>

#### pragmas

```python
def pragmas() -> None
```

Emit HLS interface and resource pragmas for the selected mem_mode.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Construct the TCL for node instantiation in Vivado IPI, adding a memstream if decoupled.

**Returns**:

  List of tcl commands for IPI block design generation.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.get_op_and_param_counts"></a>

#### get\_op\_and\_param\_counts

```python
def get_op_and_param_counts() -> dict[str, int]
```

Return the number of threshold parameters keyed by their bit width.

**Returns**:

  Dictionary mapping parameter type to count.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.ipgen_extra_directives"></a>

#### ipgen\_extra\_directives

```python
def ipgen_extra_directives() -> list[str]
```

Return a list of extra tcl directives for HLS synthesis.

**Returns**:

  List of tcl directives for HLS IP generation.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model: ModelWrapper,
                              datatype_only: bool = False) -> BaseDataType
```

Minimize threshold datatype, with HLS-specific adjustments.

The HLS implementation uses the threshold datatype for comparisons.
When the threshold datatype is narrower than the input datatype,
input values get truncated, which can cause incorrect results.
To prevent this, ensure threshold datatype is at least as wide as
input datatype.

**Arguments**:

- `model` - The model containing this node and its threshold initializer.
- `datatype_only` - If True, skip value-based minimization. See base class.
  

**Returns**:

  The (possibly widened) threshold datatype.

<a id="finn.custom_op.fpgadataflow.hls.layernorm_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.tlastmarker\_hls

Module for tlastmarker hls.

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls"></a>

## TLastMarker\_hls Objects

```python
@register_custom_op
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
def get_nodeattr_types() -> NodeAttrTypes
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

<a id="finn.custom_op.fpgadataflow.hls.attention_heads_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.unsqueeze\_hls

HLS backend implementation of the Unsqueeze operator.

Note: the HLS implementation is identical to the Squeeze operator; these
could potentially be unified.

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
def get_nodeattr_types() -> NodeAttrTypes
```

Return the dictionary of node attributes for the HLS Unsqueeze operator.

<a id="finn.custom_op.fpgadataflow.hls.unsqueeze_hls.Unsqueeze_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Generate the list of C++ includes for the top of the generated code.

<a id="finn.custom_op.fpgadataflow.hls.unsqueeze_hls.Unsqueeze_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Generate C++ code for type alias, global constant, and macro definitions.

<a id="finn.custom_op.fpgadataflow.hls.unsqueeze_hls.Unsqueeze_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: GraphProto) -> None
```

Execute node via the generic HLSBackend implementation (cppsim/rtlsim).

<a id="finn.custom_op.fpgadataflow.hls.unsqueeze_hls.Unsqueeze_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Generate the C++ code for the computation part of the operator.

<a id="finn.custom_op.fpgadataflow.hls.unsqueeze_hls.Unsqueeze_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Generate the C++ function signature for IP block generation.

<a id="finn.custom_op.fpgadataflow.hls.attention_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.upsampler\_hls

HLS backend implementation of the nearest-neighbour upsampling operator.

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls.UpsampleNearestNeighbour_hls"></a>

## UpsampleNearestNeighbour\_hls Objects

```python
@register_custom_op
class UpsampleNearestNeighbour_hls(UpsampleNearestNeighbour, HLSBackend)
```

Corresponds to finn-hlslib UpsampleNearestNeighbour function.

Upsampling is done with the Nearest Neighbour algorithm. The layer expects
square feature maps for the in and output.

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls.UpsampleNearestNeighbour_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls.UpsampleNearestNeighbour_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls.UpsampleNearestNeighbour_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls.UpsampleNearestNeighbour_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls.UpsampleNearestNeighbour_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls.UpsampleNearestNeighbour_hls.blackboxfunction"></a>

#### blackboxfunction

```python
def blackboxfunction() -> None
```

Return blackboxfunction.

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls.UpsampleNearestNeighbour_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: GraphProto) -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls"></a>

---

## finn.custom\_op.fpgadataflow.hls.vectorvectoractivation\_hls

HLS backend implementation of the Vector-Vector Activation Unit (VVAU).

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls"></a>

## VVAU\_hls Objects

```python
@register_custom_op
class VVAU_hls(VVAU, HLSBackend)
```

Corresponds to finn-hlslib Vector_Vector_Activate_Batch function.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart: str) -> int
```

Calculate resource estimations for LUTs.

Based on: FINN-R: An End-to-End Deep-Learning Framework for Fast
Exploration of Quantized Neural Networks - M. Blott, T. B. Preusser,
N. J. Fraser, G. Gambardella, K. O'Brien, Y. Umuroglu, M. Leeser and
K. Vissers - 12. Sep 2018.

**Arguments**:

- `fpgapart` - Target FPGA part string.
  

**Returns**:

  Estimated number of LUTs.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.dsp_estimation"></a>

#### dsp\_estimation

```python
def dsp_estimation(fpgapart: str) -> int
```

Return dsp estimation.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: GraphProto) -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.code_generation_ipgen"></a>

#### code\_generation\_ipgen

```python
def code_generation_ipgen(model: ModelWrapper, fpgapart: str,
                          clk: float) -> None
```

Generate C++ code and tcl script for IP generation.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.get_template_param_values"></a>

#### get\_template\_param\_values

```python
def get_template_param_values() -> dict[str, str]
```

Return the template parameter values according to input, output and weight data types.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.global_includes"></a>

#### global\_includes

```python
def global_includes() -> None
```

Return global includes.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.defines"></a>

#### defines

```python
def defines(var: str) -> None
```

Return defines.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data() -> None
```

Return read npy data.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.strm_decl"></a>

#### strm\_decl

```python
def strm_decl() -> None
```

Return strm decl.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.docompute"></a>

#### docompute

```python
def docompute() -> None
```

Return docompute.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm() -> None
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
def minimize_weight_bit_width(model: ModelWrapper,
                              datatype_only: bool = False) -> BaseDataType
```

Minimize weight and threshold datatypes, with HLS-specific adjustments.

The HLS implementation uses the threshold datatype for comparisons.
When the threshold datatype is narrower than the accumulator datatype,
accumulator values get truncated, which can cause incorrect results.
To prevent this, ensure threshold datatype is at least as wide as
accumulator datatype.

**Arguments**:

- `model` - The model containing this node.
- `datatype_only` - If True, skip value-based minimization. See base class.
  

**Returns**:

  The (possibly narrowed) weight datatype.

<a id="finn.custom_op.fpgadataflow.hls.vectorvectoractivation_hls.VVAU_hls.instantiate_ip"></a>

#### instantiate\_ip

```python
def instantiate_ip(cmd: list[str]) -> None
```

Return instantiate ip.

<a id="finn.custom_op.fpgadataflow.hls.crop_hls"></a>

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
def get_nodeattr_types() -> NodeAttrTypes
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

<a id="finn.custom_op.fpgadataflow.lookup"></a>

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
def get_nodeattr_types() -> NodeAttrTypes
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

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.check_folding"></a>

#### check\_folding

```python
def check_folding() -> None
```

Check that the folding (parallelization) attributes of this node are legal, i.e.
that the node can be implemented with them. Can be implemented by nodes whose folding
is constrained, e.g. because a folding factor has to divide the number of channels.

The check only reads the node attributes: it neither needs the model nor generates
any files, so it can be called at any time, e.g. right after a folding configuration
was applied (see the ``folding_violations`` analysis pass).

**Raises**:

- `FINNFoldingError` - If a folding attribute is set to an illegal value.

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
- `fpgapart` - Target FPGA part, for nodes whose parameter layout depends on it.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values() -> int | dict[str, int]
```

Get the number of expected output values.

Member function of HWCustomOp class that must be implemented by every node.

Returns a single ``int`` for nodes with one output stream. Nodes with
multiple output streams must instead return a ``{"out<i>": count}`` dict,
one entry per stream, as required by the multi-I/O RTL simulation
back-end (see ``finn.xsi.rtlsim_multi_io``). Consumers that need a scalar
for a specific stream should call ``get_number_output_values_for_stream``.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_number_output_values_for_stream"></a>

#### get\_number\_output\_values\_for\_stream

```python
def get_number_output_values_for_stream(ind: int = 0) -> int
```

Get the expected output value count for a single output stream.

Resolves the per-stream scalar regardless of whether
``get_number_output_values`` returns a plain ``int`` (single-output
nodes) or a ``{"out<i>": count}`` dict (multi-output nodes).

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

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.find_ipgen_file"></a>

#### find\_ipgen\_file

```python
def find_ipgen_file(file_suffix: str) -> Path
```

Return the generated file in ``code_gen_dir_ipgen`` whose name ends in ``file_suffix``.

Generated wrappers (memstream, dynamic load, fetch weights) are found by
suffix rather than rebuilt from the node name: inside a FINNLoop body the
node is renamed between HDL generation (files carry the loop-prefixed name)
and IPI time. If several files match, the one named after the node wins;
any other ambiguity is an error instead of a filesystem-order pick.

**Arguments**:

- `file_suffix` - File name suffix to look for, e.g. ``"_memstream_wrapper.v"``.
  

**Returns**:

  Path to the matching file.
  

**Raises**:

- `FINNInternalError` - If no file matches, or several match and none of them
  is named after the node.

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

<a id="finn.custom_op.fpgadataflow.pad1d"></a>

---

## finn.custom\_op.fpgadataflow.hwsoftmax

Hardware softmax custom operator.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax"></a>

## HWSoftmax Objects

```python
@register_custom_op
class HWSoftmax(HWCustomOp)
```

Abstraction layer for HW implementation of SoftMax layers.

Applies ``softmax`` along the last axis; the output is always ``FLOAT32``.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.ifm_dim"></a>

#### ifm\_dim

```python
@property
def ifm_dim() -> list[int]
```

Get the input feature map shape.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.simd"></a>

#### simd

```python
@property
def simd() -> int
```

Get the SIMD parallelism.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.num_channels"></a>

#### num\_channels

```python
@property
def num_channels() -> int
```

Get the number of channels.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> list[int]
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> list[int]
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.hwsoftmax.HWSoftmax.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.elementwise_binary"></a>

---

## finn.custom\_op.fpgadataflow.hwwhere

Hardware abstraction layer for the elementwise Where operation.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere"></a>

## HWWhere Objects

```python
@register_custom_op
class HWWhere(HWCustomOp)
```

Elementwise ONNX Where with multidirectional broadcasting.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return node attribute types, adding shape, rank, PE,
datatype and ram_style attributes.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.pe"></a>

#### pe

```python
@property
def pe() -> int
```

Get the PE parallelism of the output stream.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.ram_style"></a>

#### ram\_style

```python
@property
def ram_style() -> str
```

Get the memory style of the input replay buffers.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the unfolded shape of input `ind`.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded shape of input `ind`.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the unfolded output shape.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded output shape.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model: ModelWrapper) -> NodeProto
```

Check the input shapes and return a constant-shape op for the output.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer and set the condition, input and output datatypes from the model tensors.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_condition_datatype"></a>

#### get\_condition\_datatype

```python
def get_condition_datatype() -> BaseDataType
```

Return the FINN DataType of the condition input.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return the FINN DataType of input `ind` (condition for 0, inputDataType for 1 and 2).

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return the FINN DataType of the output (defaults to the X input datatype).

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return the width of input stream `ind` in bits.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return the width of the output stream in bits.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values() -> int
```

Return the number of output stream words per frame.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return the expected cycle count from the longest input stream plus the output stream.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the node in Python using numpy.where.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart: str) -> int
```

Estimate the number of BRAMs used by the input replay buffers.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart: str) -> int
```

Estimate the number of URAMs used by the input replay buffers.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.bram_efficiency_estimation"></a>

#### bram\_efficiency\_estimation

```python
def bram_efficiency_estimation(fpgapart: str) -> float
```

Return the fraction of estimated BRAM capacity actually used by the buffers.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation(fpgapart: str) -> float
```

Return the fraction of estimated URAM capacity actually used by the buffers.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart: str) -> int
```

Estimate the LUTs used for selection logic and LUTRAM-backed buffers.

<a id="finn.custom_op.fpgadataflow.hwwhere.HWWhere.get_op_and_param_counts"></a>

#### get\_op\_and\_param\_counts

```python
def get_op_and_param_counts() -> dict[str, int]
```

Return a dictionary with the number of where operations per inference.

<a id="finn.custom_op.fpgadataflow.hwcustomop"></a>

---

## finn.custom\_op.fpgadataflow.inner\_shuffle

Parallel 2D transpose (inner shuffle) hardware custom operator.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle"></a>

## InnerShuffle Objects

```python
@register_custom_op
class InnerShuffle(HWCustomOp)
```

Abstraction layer for the parallel 2D transpose.

Swaps the last two axes of the input tensor (``(..., a, b) -> (..., b, a)``).

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.in_shape"></a>

#### in\_shape

```python
@property
def in_shape() -> list[int]
```

Get the physical input tensor shape.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.transpose_in_shape"></a>

#### transpose\_in\_shape

```python
@property
def transpose_in_shape() -> list[int]
```

Get the logical shape the transpose acts on (in_shape after any fused reshape).

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.simd"></a>

#### simd

```python
@property
def simd() -> int
```

Get the SIMD parallelism.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.dtype"></a>

#### dtype

```python
@property
def dtype() -> BaseDataType
```

Get the element data type.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> list[int]
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return input datatype.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return output datatype.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.inner_shuffle.InnerShuffle.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Estimate cycles for the double-buffered InnerShuffle RTL.

The RTL uses two BRAM banks with page_size = I*J/SIMD. The first page
must be fully written before reads can begin, adding one extra page of
latency beyond the streaming throughput. Empirically verified to match
cycles_rtlsim within atol=10.

<a id="finn.custom_op.fpgadataflow.selecttoken"></a>

---

## finn.custom\_op.fpgadataflow.input\_dilation

Interior zero-padding (input dilation) hardware custom operator.

This is neither an ONNX ``Pad``-style operator nor an ``Upsample``/``Resize``
operator - it is the input-dilation step of a strided ``ConvTranspose``. See
the ``InputDilation`` class docstring for details.

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation"></a>

## InputDilation Objects

```python
@register_custom_op
class InputDilation(HWCustomOp)
```

Interior zero-padding (input dilation) of a feature map.

This operator inserts ``Stride - 1`` rows/columns of zeros *between* every
pair of adjacent input pixels (per spatial axis), producing an output of
size ``odim = idim + (idim - 1) * (Stride - 1)``. The original pixels are
written at strided positions ``out[b, h * s_h, w * s_w, :] = in[b, h, w, :]``
and every gap is left at zero. The datatype is unchanged.

Relation to ONNX operators
--------------------------
The input-dilation (a.k.a. "fractionally-strided" or
"zero-insertion") is the first step of a strided ``ConvTranspose``. A stride-s
transposed convolution is equivalent to dilating the input with ``s - 1``
zeros between pixels and then running a stride-1 regular convolution. FINN
only produces this node when lowering ``ConvTranspose``:
``InferPixelPaddingDeconv`` (in
``finn.transformation.fpgadataflow.infer_pixel_padding_deconv``) rewrites a
``ConvTranspose`` (NCHW) into ``InputDilation + Im2Col + MatMul`` (NHWC).

Node attributes
---------------
``ImgDim``
    Input spatial size ``[H, W]``.
``Stride``
    Pixel spacing ``[H, W]``; ``Stride - 1`` zeros are inserted between
    pixels along each axis. ``Stride = [1, 1]`` is the identity.
``NumChannels`` / ``SIMD``
    Channel count and channel-axis parallelism (``SIMD`` must divide
    ``NumChannels``).
``inputDataType``
    FINN datatype of the elements; must be able to represent 0 since the
    inserted values are zeros.
``numInputVectors``
    Batch size (input vectors processed per execution).

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation.img_dim"></a>

#### img\_dim

```python
@property
def img_dim() -> list[int]
```

Get the input image spatial dimensions [H, W].

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation.stride"></a>

#### stride

```python
@property
def stride() -> list[int]
```

Get the pixel-padding stride [H, W].

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation.num_channels"></a>

#### num\_channels

```python
@property
def num_channels() -> int
```

Get the number of channels.

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation.simd"></a>

#### simd

```python
@property
def simd() -> int
```

Get the SIMD parallelism.

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation.num_input_vectors"></a>

#### num\_input\_vectors

```python
@property
def num_input_vectors() -> int
```

Get the batch size (input vectors per execution).

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation.get_padded_odim"></a>

#### get\_padded\_odim

```python
def get_padded_odim() -> list[int]
```

Return the padded spatial size of the output.

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation.check_folding"></a>

#### check\_folding

```python
def check_folding() -> None
```

Check the folding: SIMD must divide NumChannels.

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of output (same as input datatype).

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.input_dilation.InputDilation.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

Simulates the behavior with plain Python.

<a id="finn.custom_op.fpgadataflow.outer_shuffle"></a>

---

## finn.custom\_op.fpgadataflow.labelselect

Top-K label-selection hardware custom operator.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect"></a>

## LabelSelect Objects

```python
@register_custom_op
class LabelSelect(HWCustomOp)
```

Abstraction layer for HW implementation of LabelSelect.

Emits the indices (labels) of the ``K`` largest input values.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.labels"></a>

#### labels

```python
@property
def labels() -> int
```

Get the number of input labels/classes.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.pe"></a>

#### pe

```python
@property
def pe() -> int
```

Get the PE parallelism.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.k"></a>

#### k

```python
@property
def k() -> int
```

Get the number of top labels to select.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.num_input_vectors"></a>

#### num\_input\_vectors

```python
@property
def num_input_vectors() -> list[int]
```

Get the number of input vectors along the non-label axes.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.check_folding"></a>

#### check\_folding

```python
def check_folding() -> None
```

Check the folding: PE must divide Labels.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return input stream width.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return output stream width.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values() -> int
```

Return number output values.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

Uses an ONNX Runtime ``TopK`` node to compute the result.

<a id="finn.custom_op.fpgadataflow.labelselect.LabelSelect.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.fmpadding"></a>

---

## finn.custom\_op.fpgadataflow.layernorm

Layer-normalization hardware custom operator.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm"></a>

## LayerNorm Objects

```python
@register_custom_op
class LayerNorm(HWCustomOp)
```

Abstraction layer for HW implementation of LayerNorm.

Normalizes each input vector over its innermost (channel) axis. The affine
scale/bias of a full ``LayerNormalization`` are expected to have been split
out into separate nodes beforehand, so this operator performs the
zero-mean/unit-variance step only.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.simd"></a>

#### simd

```python
@property
def simd() -> int
```

Get the SIMD parallelism.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.ifm_dim"></a>

#### ifm\_dim

```python
@property
def ifm_dim() -> list[int]
```

Get the input feature-map shape.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.epsilon"></a>

#### epsilon

```python
@property
def epsilon() -> float
```

Get the numerical-stability epsilon added to the variance.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

Functionally verified against the PyTorch ``layer_norm`` implementation
(weight and bias are removed by an earlier transformation).

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> list[int]
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> list[int]
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.layernorm.LayerNorm.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.shuffle"></a>

---

## finn.custom\_op.fpgadataflow.lookup

Embedding-lookup hardware custom operator (index-to-value gather).

<a id="finn.custom_op.fpgadataflow.lookup.Lookup"></a>

## Lookup Objects

```python
@register_custom_op
class Lookup(HWCustomOp)
```

Abstraction layer for HW implementation of a streaming embedding lookup.

Maps a stream of integer indices to the corresponding rows of an embedding
table (equivalent to an ONNX ``Gather`` with a constant data operand). The
table can be baked into the bitstream (``mem_mode="internal_embedded"``,
stored in the memory resource selected by ``ram_style``) or fetched from
external memory over AXI-MM (``mem_mode="external"``).

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.num_embeddings"></a>

#### num\_embeddings

```python
@property
def num_embeddings() -> int
```

Get the number of embeddings (memory depth).

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.embedding_dim"></a>

#### embedding\_dim

```python
@property
def embedding_dim() -> int
```

Get the dimensionality of a single embedding.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.embedding_type"></a>

#### embedding\_type

```python
@property
def embedding_type() -> BaseDataType
```

Get the FINN DataType of the embedding values.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.input_type"></a>

#### input\_type

```python
@property
def input_type() -> BaseDataType
```

Get the FINN DataType of the index inputs.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.input_shape"></a>

#### input\_shape

```python
@property
def input_shape() -> list[int]
```

Get the shape of the index input stream.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.mem_mode"></a>

#### mem\_mode

```python
@property
def mem_mode() -> str
```

Get the memory mode (``internal_embedded`` or ``external``).

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.ram_style"></a>

#### ram\_style

```python
@property
def ram_style() -> str
```

Get the FPGA resource type for internal_embedded table storage.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.ext_mem_width"></a>

#### ext\_mem\_width

```python
@property
def ext_mem_width() -> int
```

Get the AXI-MM interface width (only used when ``mem_mode="external"``).

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return input datatype.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return output datatype.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

Uses an ONNX Runtime ``Gather`` node to compute the result.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart: str) -> int
```

Return bram estimation.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart: str) -> int
```

Return uram estimation.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.bram_efficiency_estimation"></a>

#### bram\_efficiency\_estimation

```python
def bram_efficiency_estimation(fpgapart: str) -> float
```

Return bram efficiency estimation.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation(fpgapart: str) -> float
```

Return uram efficiency estimation.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart: str) -> int
```

Return lut estimation (for distributed lookup table storage).

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model: ModelWrapper,
                              datatype_only: bool = False) -> BaseDataType
```

Minimize the embedding datatype based on the actual values.

**Arguments**:

- `model` - The model containing this node.
- `datatype_only` - If True, skip the value-based analysis and return the
  current datatype.
  

**Returns**:

  The (possibly narrowed) embedding datatype.

<a id="finn.custom_op.fpgadataflow.lookup.Lookup.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names(
) -> dict[str, list[tuple[str, int]] | list[str]]
```

Return the names of the interface signals for the verilog top module.

<a id="finn.custom_op.fpgadataflow.pwpolyf"></a>

---

## finn.custom\_op.fpgadataflow.matrixvectoractivation

Matrix-Vector-Activation Unit (MVAU) hardware custom op base class.

This module implements the MVAU operation for FPGA deployment, which performs
matrix-vector multiplication optionally followed by activation/thresholding.
Supports various weight memory modes (embedded, decoupled, external streams,
external memory and dynamic weights), tiling, parallelization strategies and
quantized datatypes.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU"></a>

## MVAU Objects

```python
@register_custom_op
class MVAU(MemStreamOp)
```

Abstraction layer for HW implementation of MatrixVectorActivation layers.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: "NodeProto", **kwargs: int) -> None
```

Initialize the MVAU custom operation.

**Arguments**:

- `onnx_node` - ONNX node to wrap.
- `**kwargs` - Additional arguments passed to the parent class.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return node attribute types for folding, datatypes, memory and weight infrastructure.

**Returns**:

  Dictionary mapping attribute names to type specifications.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.pe"></a>

#### pe

```python
@property
def pe() -> int
```

Get the PE (output-channel) parallelism.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.simd"></a>

#### simd

```python
@property
def simd() -> int
```

Get the SIMD (input-channel) parallelism.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.mw"></a>

#### mw

```python
@property
def mw() -> int
```

Get the matrix width (number of input features).

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.mh"></a>

#### mh

```python
@property
def mh() -> int
```

Get the matrix height (number of output features).

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.th"></a>

#### th

```python
@property
def th() -> int
```

Get the tiling height (TH > 1 only supported by the RTL backend).

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.res_type"></a>

#### res\_type

```python
@property
def res_type() -> str
```

Get the requested multiplier resource type (auto/lut/dsp).

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.act_val"></a>

#### act\_val

```python
@property
def act_val() -> int
```

Get the activation bias applied by the thresholding step.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.mem_mode"></a>

#### mem\_mode

```python
@property
def mem_mode() -> str
```

Get the weight memory mode.

One of internal_embedded, internal_decoupled, external, external_mem or dynamic.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.ram_style"></a>

#### ram\_style

```python
@property
def ram_style() -> str
```

Get the FPGA resource type for the weight memory.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.ram_style_thresholds"></a>

#### ram\_style\_thresholds

```python
@property
def ram_style_thresholds() -> str
```

Get the FPGA resource type for the threshold memory.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.binary_xnor_mode"></a>

#### binary\_xnor\_mode

```python
@property
def binary_xnor_mode() -> int
```

Get whether xnor-popcount (bipolar) mode is enabled (0/1).

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.no_activation"></a>

#### no\_activation

```python
@property
def no_activation() -> int
```

Get whether the node runs without thresholding (0/1).

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.runtime_writeable_weights"></a>

#### runtime\_writeable\_weights

```python
@property
def runtime_writeable_weights() -> int
```

Get whether weights are writeable at runtime via AXI-lite (0/1).

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.pumped_memory"></a>

#### pumped\_memory

```python
@property
def pumped_memory() -> int
```

Get whether the weight memory runs at 2x clock (0/1).

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.mlo_max_iter"></a>

#### mlo\_max\_iter

```python
@property
def mlo_max_iter() -> int
```

Get the multi-layer-offload maximum iteration count (0 if disabled).

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.num_input_vectors"></a>

#### num\_input\_vectors

```python
@property
def num_input_vectors() -> list[int]
```

Get the number of input vectors along the non-feature axes.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.instantiate_ip"></a>

#### instantiate\_ip

```python
def instantiate_ip(cmd: list[str]) -> None
```

Append the backend-specific IP instantiation TCL to ``cmd``.

**Arguments**:

- `cmd` - List of TCL commands to append to.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the node in Python via (xnorpopcount) matmul and optional multithresholding.

**Arguments**:

- `context` - Dictionary mapping tensor names to numpy arrays.
- `graph` - ONNX graph containing this node.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list[str]
```

Verify the node attributes, inputs and outputs.

**Returns**:

  List of info messages.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer and set the input, weight and output datatypes from the model tensors.

**Arguments**:

- `model` - FINN ModelWrapper containing this node.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.check_folding"></a>

#### check\_folding

```python
def check_folding() -> None
```

Check the folding: PE must divide MH and SIMD must divide MW.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of input ``ind`` (0: activations, 1: weights).

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_accumulator_datatype"></a>

#### get\_accumulator\_datatype

```python
def get_accumulator_datatype() -> BaseDataType
```

Return FINN DataType of accumulator.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return the width of input stream ``ind`` in bits.

**Arguments**:

- `ind` - Input stream index (0=activations, 1=weights, 2=thresholds).
  

**Returns**:

  Bit width of the specified input stream.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return the width of the output stream in bits.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded shape of input ``ind``.

**Arguments**:

- `ind` - Input index (0=activations, 1=weights).
  

**Returns**:

  Shape of the folded input tensor.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded output shape.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the unfolded shape of input ``ind`` (0=activations, 1=weights).

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the unfolded output shape.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.calc_wmem"></a>

#### calc\_wmem

```python
def calc_wmem() -> int
```

Calculate and return WMEM.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.memstream_depth"></a>

#### memstream\_depth

```python
def memstream_depth() -> int
```

Return the weight words of one set: WMEM per tile, times the tiles TH.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.calc_tmem"></a>

#### calc\_tmem

```python
def calc_tmem() -> int
```

Calculate and return TMEM.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart: str) -> int
```

Estimate the number of URAMs used for weight storage.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart: str) -> int
```

Calculate resource estimation for BRAM based on:
- FINN-R: An End-to-End Deep-Learning Framework for Fast
Exploration of Quantized Neural Networks
- M. Blott, T. B. Preusser, N. J. Fraser, G. Gambardella, K. O'Brien,
Y. Umuroglu, M. Leeser and K. Vissers
- 12. Sep 2018.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.bram_efficiency_estimation"></a>

#### bram\_efficiency\_estimation

```python
def bram_efficiency_estimation(fpgapart: str) -> float
```

Return the fraction of estimated BRAM capacity actually used by weights.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation(fpgapart: str) -> float
```

Estimate URAM efficiency (parameter storage needed / allocated URAM storage).

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.adapt_for_loop_body"></a>

#### adapt\_for\_loop\_body

```python
def adapt_for_loop_body(input_types: "list[LoopBodyInputType]") -> None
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
this deliberately raises a FINNUserError (not one of those) to surface loudly.

**Arguments**:

- `input_types` - Types of the loop body inputs (unused).

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return the expected cycle count given the folding configuration and tiling factor.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.minimize_accumulator_width"></a>

#### minimize\_accumulator\_width

```python
def minimize_accumulator_width(model: ModelWrapper,
                               datatype_only: bool = False) -> BaseDataType
```

Minimize the accumulator bit width according to the weight values,
input data types, and size of dot product.

**Arguments**:

- `model` - FINN ModelWrapper containing this node.
- `datatype_only` - If True, use worst-case datatype bounds instead of actual
  weight values.
  

**Returns**:

  The (possibly updated) accumulator datatype.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model: ModelWrapper,
                              datatype_only: bool = False) -> BaseDataType
```

Minimize the bit width based on the values of the weights.

**Arguments**:

- `model` - FINN ModelWrapper containing this node.
- `datatype_only` - If True, skip value-based minimization.
  

**Returns**:

  The (possibly updated) weight datatype.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_hw_compatible_threshold_tensor"></a>

#### get\_hw\_compatible\_threshold\_tensor

```python
def get_hw_compatible_threshold_tensor(
        orig_thres_matrix: np.ndarray) -> np.ndarray
```

Reshape a threshold matrix into the form expected by the hlslib call.

Ensures ``MH % PE == 0``, forces positive integer thresholds for
bipolar weights&inputs, interleaves rows between PEs, and reshapes into
``(1, PE, TMEM, n_thres_steps)``.

**Arguments**:

- `orig_thres_matrix` - Threshold matrix of shape (MH or 1, n_thres_steps).
  

**Returns**:

  The reshaped threshold tensor.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_hw_compatible_weight_tensor"></a>

#### get\_hw\_compatible\_weight\_tensor

```python
def get_hw_compatible_weight_tensor(
        orig_weight_matrix: np.ndarray) -> np.ndarray
```

Reshape a weight matrix into the form expected by the hlslib call.

Ensures ``MH % PE == 0`` and ``MW % SIMD == 0``, converts bipolar
``{-1, +1}`` weights to binary ``{0, 1}``, interleaves rows between PEs,
and reshapes into ``(1, PE, WMEM, SIMD)``.

**Arguments**:

- `orig_weight_matrix` - Weight matrix of shape (MW, MH).
  

**Returns**:

  The reshaped weight tensor.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.make_weight_file"></a>

#### make\_weight\_file

```python
def make_weight_file(weights: np.ndarray, weight_file_mode: str,
                     weight_file_name: str) -> None
```

Write ``weights`` to ``weight_file_name`` in the requested format.

The file can be used for synthesis or run-time weight reconfiguration.

**Arguments**:

- `weights` - Numpy array with the weights to be put into the file.
- `weight_file_mode` - One of ``hls_header``, ``decoupled_npy``,
  ``decoupled_verilog_dat`` or ``decoupled_runtime``.
- `weight_file_name` - Filename for the weight file to be generated.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.generate_params"></a>

#### generate\_params

```python
def generate_params(model: ModelWrapper,
                    path: str | Path,
                    fpgapart: str | None = None) -> None
```

Write weight and threshold parameter files for the selected mem_mode into ``path``.

**Arguments**:

- `model` - FINN ModelWrapper containing this node.
- `path` - Output directory for the generated files.
- `fpgapart` - Target FPGA part (unused, the MVAU parameter layout is device-agnostic).

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_op_and_param_counts"></a>

#### get\_op\_and\_param\_counts

```python
def get_op_and_param_counts() -> dict[str, int]
```

Return a dictionary with MAC operation, weight and threshold parameter counts.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names(
) -> dict[str, list[tuple[str, int]] | list[str]]
```

Return the top-level interface names grouped by protocol for the selected mem_mode.

**Returns**:

  Dictionary mapping interface types to port names.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.generate_hdl_fetch_weights"></a>

#### generate\_hdl\_fetch\_weights

```python
def generate_hdl_fetch_weights() -> None
```

Generate the Verilog wrapper of the unit that fetches the weights from external
memory (``mem_mode = "external_mem"``).

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.generate_hdl_dynload"></a>

#### generate\_hdl\_dynload

```python
def generate_hdl_dynload() -> None
```

Generate the Verilog wrapper of the dynamic weight loader
(``mem_mode = "dynamic"``).

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.generate_infra_hdl"></a>

#### generate\_infra\_hdl

```python
def generate_infra_hdl(fpgapart: str) -> None
```

Generate the weight-infrastructure HDL for the streamed weight mem_modes.

This is the dynamic load (dynamic), external-memory fetch (external_mem) or
on-chip memstream (internal_decoupled) component. Shared by the HLS and RTL
MVAU backends; the compute-core HDL is generated by each backend separately
(RTLBackend.generate_hdl / HLSBackend codegen).

**Arguments**:

- `fpgapart` - Target FPGA part.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Construct the TCL for node instantiation in Vivado IPI, including weight infra.

**Returns**:

  List of TCL commands for the Vivado IP integrator.

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation.MVAU.get_weight_mem_bytes"></a>

#### get\_weight\_mem\_bytes

```python
def get_weight_mem_bytes() -> tuple[int, int]
```

Return (size, offs) in bytes for one layer's weight matrix.

The DDR image is DMA-word-aligned: each DATA_BITS-wide bus word holds
DMA_PE = DATA_BITS // WEIGHT_WIDTH whole elements (top bits zero-padded),
so the per-layer size is ceil(MH*MW / DMA_PE) bus words. That is already
bus-aligned, so offs == size == LAYER_OFFS in fetch_weights.sv.

**Returns**:

  Tuple of the weight matrix size and the offset to the next layer in bytes.

<a id="finn.custom_op.fpgadataflow.dnncontainer"></a>

---

## finn.custom\_op.fpgadataflow.memstream

Ops that stream their weights or parameters from an on-chip memstream.

A memstream (``finn-rtllib/memstream``) holds a node's weights, thresholds or
parameters in block, ultra or distributed RAM and streams them into the node's
compute core. :class:`MemStreamOp` gives the ops that have one the code generation
for its Verilog wrapper and the node attributes that configure it; the other
fpgadataflow ops carry neither.

<a id="finn.custom_op.fpgadataflow.memstream.memstream_cascade_height"></a>

#### memstream\_cascade\_height

```python
def memstream_cascade_height(fpgapart: str, ram_style: str, depth: int) -> int
```

Return the CASCADE_HEIGHT for a memstream of ``depth`` words, 0 leaving it to synthesis.

Fitted to out-of-context runs of memstream (U55C at 2.5, 3.3 and 5 ns, ZU28DR and
V80 at 5 ns; block and ultra RAM, 8 to 512 bits wide, 2K to 128K words). On
UltraScale+ the synthesis default chains up to eight RAMs and leaves the read register
in the fabric, losing up to 1.9 ns to the best height. The heights below were best or
within 0.1 ns of best in 54 of 60 cases:

- Block RAM holds 32K words per RAMB36 without cascading, so height 1. Between 32K and
  64K words each bit takes exactly a RAMB36 pair, whose built-in cascade replaces a 2:1
  read mux in the fabric: height 2 saved 75 LUTs and 0.2 ns on 64000 x 64 words at
  3.3 ns. At 128K words heights 1 and 2 were even. "auto" mapped deep memories to block
  RAM with the same results.
- URAM holds 4K words; cascading only what an 8:1 read mux in the fabric cannot take
  gives height 1 up to 32K words and 4 at 128K words.

On Versal the default was as good as any fixed height; 7-series ignores the attribute.
Unlike the default, bounded block RAM heights cannot pack 64- or 512-bit words into
RAMB36 parity bits and take up to 12% more RAMB36; ``ram_cascade_height`` = 0 on a
node trades that back for timing.

<a id="finn.custom_op.fpgadataflow.memstream.MemStreamOp"></a>

## MemStreamOp Objects

```python
class MemStreamOp(HWCustomOp, ABC)
```

Base of the ops whose weights or parameters stream from a memstream.

An op takes it next to its other bases and implements :meth:`memstream_depth`; the
width defaults to the op's second input. Ops whose memstream holds something else
(RTL Requant streams scale, shift and bias together) pass the width explicitly to
:meth:`generate_hdl_memstream`.

<a id="finn.custom_op.fpgadataflow.memstream.MemStreamOp.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> dict[
    str,
    tuple[str, bool, int | float | str | bool | np.ndarray | list]
    | tuple[str, bool, int | float | str | bool | np.ndarray | list, set
            | None],
]
```

Return the memstream's node attributes on top of the next base's.

``ram_cascade_height`` is the longest chain of block or ultra RAMs the memstream
may join through their cascade pins: -1 picks it from the part and memory shape
(:func:`memstream_cascade_height`), 0 leaves it to synthesis, n > 0 forces n. Like
``ram_style`` it can be set per node in the folding config.

<a id="finn.custom_op.fpgadataflow.memstream.MemStreamOp.memstream_depth"></a>

#### memstream\_depth

```python
@abstractmethod
def memstream_depth() -> int
```

Return the number of words in one set of the memstream.

<a id="finn.custom_op.fpgadataflow.memstream.MemStreamOp.memstream_width"></a>

#### memstream\_width

```python
def memstream_width() -> int
```

Return the bit width of a memstream word, by default that of the second input.

<a id="finn.custom_op.fpgadataflow.memstream.MemStreamOp.generate_hdl_memstream"></a>

#### generate\_hdl\_memstream

```python
def generate_hdl_memstream(fpgapart: str,
                           pumped_memory: int = 0,
                           name: str | None = None,
                           width: int | None = None,
                           init_file: str | None = None,
                           ram_style: str | None = None) -> None
```

Generate the Verilog wrapper of the node's memstream.

By default the wrapper is named after the node, with width, init file and RAM
style taken from the node. A caller whose memstream differs (RTL Requant) passes
``name``, ``width``, ``init_file`` and ``ram_style``.

**Arguments**:

- `fpgapart` - Target FPGA part.
- `pumped_memory` - 1 to run the memory at twice the clock with half the width.
- `name` - Module name prefix of the wrapper, the node name if None.
- `width` - Word width in bits, :meth:`memstream_width` if None.
- `init_file` - Memory initialisation file, ``memblock.dat`` in the node's code
  generation directory if None.
- `ram_style` - RAM style, the node's ``ram_style`` if None.

<a id="finn.custom_op.fpgadataflow.rtlbackend"></a>

---

## finn.custom\_op.fpgadataflow.outer\_shuffle

Outer (rank-preserving) transpose hardware custom operator.

<a id="finn.custom_op.fpgadataflow.outer_shuffle._NestSim"></a>

## \_NestSim Objects

```python
class _NestSim()
```

Simulate the ``Nest<R, W, N, C, V...>`` HLS template from input_gen.hpp.

Models the read-pointer and free-pointer update logic of the HLS reorder
buffer, including loop termination and counter reset behavior. The argument
names mirror the C++ template parameters.

<a id="finn.custom_op.fpgadataflow.outer_shuffle._NestSim.__init__"></a>

#### \_\_init\_\_

```python
def __init__(r: bool, w: int, *rest: int) -> None
```

Initialize the nested loop simulation state.

<a id="finn.custom_op.fpgadataflow.outer_shuffle._NestSim.tick"></a>

#### tick

```python
def tick() -> tuple[int, int, bool]
```

Advance the simulation by one step and return increments.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle"></a>

## OuterShuffle Objects

```python
@register_custom_op
class OuterShuffle(HWCustomOp)
```

Abstraction layer for HW implementation of an outer (rank-preserving) transpose.

Rearranges the outer axes of a tensor according to ``perm``. Only
permutations that leave the innermost dimension in place are feasible.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize the OuterShuffle custom op wrapper.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return the node attribute schema for OuterShuffle.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.dtype"></a>

#### dtype

```python
@property
def dtype() -> BaseDataType
```

Get the element data type.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.simd"></a>

#### simd

```python
@property
def simd() -> int
```

Get the SIMD parallelism.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.num_channels"></a>

#### num\_channels

```python
@property
def num_channels() -> int
```

Get the channel count.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.transpose_in_shape"></a>

#### transpose\_in\_shape

```python
@property
def transpose_in_shape() -> list[int]
```

Get the pre-transpose (reshaped) input shape.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.in_shape"></a>

#### in\_shape

```python
@property
def in_shape() -> list[int]
```

Get the streaming input shape.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.transpose_out_shape"></a>

#### transpose\_out\_shape

```python
@property
def transpose_out_shape() -> list[int]
```

Get the post-transpose (pre-reshape) output shape.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.out_shape"></a>

#### out\_shape

```python
@property
def out_shape() -> list[int]
```

Get the streaming output shape.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.loop_coeffs"></a>

#### loop\_coeffs

```python
@property
def loop_coeffs() -> list[int]
```

Get the permuted input strides driving the reorder buffer.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.perm"></a>

#### perm

```python
@property
def perm() -> list[int]
```

Get the axis permutation.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> list[int]
```

Return the non-folded input shape.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> list[int]
```

Return the non-folded output shape.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the outer shuffle using numpy reshape/transpose.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return the input datatype.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer and propagate the node datatype.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list[str]
```

Validate node attributes and shapes (not implemented).

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return the input stream width in bits.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return the output stream width in bits.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return the output datatype.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded output shape for SIMD streaming.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded input shape for SIMD streaming.

<a id="finn.custom_op.fpgadataflow.outer_shuffle.OuterShuffle.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Estimate cycles by simulating the input_gen HLS pipeline.

Derives all parameters from transpose_in_shape, perm, and SIMD:
- output shape: apply perm to input shape
- loop coefficients: input strides permuted by perm
- buffer size: power-of-2 >= max_rp_retract + wp_delay + 2

The HLS pipeline has three stall sources:
1. wp_delay (=4): write-pointer pipeline latency before reads begin
2. Read stalls: consumer waits for data (rp >= wp_delayed)
3. Write stalls: producer blocked by full buffer (wp - fp >= buf_size)

When buf_size > 262144 (URAM), pipeline II=3 due to read latency.

<a id="finn.custom_op.general"></a>

---

## finn.custom\_op.fpgadataflow.pad1d

Hardware abstraction layer for one-dimensional token stream padding.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D"></a>

## Pad1D Objects

```python
@register_custom_op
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
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return node attribute types, adding token, channel,
padding, SIMD and datatype attributes.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.num_tokens"></a>

#### num\_tokens

```python
@property
def num_tokens() -> int
```

Get the number of tokens in the streamed input sequence.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.num_channels"></a>

#### num\_channels

```python
@property
def num_channels() -> int
```

Get the number of channels per token.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.pad_left"></a>

#### pad\_left

```python
@property
def pad_left() -> int
```

Get the number of pad tokens inserted before the sequence.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.pad_right"></a>

#### pad\_right

```python
@property
def pad_right() -> int
```

Get the number of pad tokens appended after the sequence.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.simd"></a>

#### simd

```python
@property
def simd() -> int
```

Get the SIMD parallelism.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the unfolded shape of input `ind` (tokens or pad data).

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded shape of input `ind` (only the token input is folded by SIMD).

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the unfolded output shape with padding added to the token dimension.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded output shape.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model: ModelWrapper) -> NodeProto
```

Check the input and pad shapes and return a constant-shape op for the output.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer and set the input, pad and output datatypes from the model tensors.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list[str]
```

Check that the size, padding and SIMD attributes are valid.

**Returns**:

  An empty list; invalid attributes raise a ``FINNUserError`` instead.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return the FINN DataType of the input.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return the FINN DataType of the output (defaults to the input datatype).

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return the width of input stream `ind` in bits (0 for pad inputs).

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return the width of the output stream in bits.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return the expected cycle count (one per output stream word).

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the node in Python by concatenating pad values around the input tokens.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart: str) -> int
```

Return the number of BRAMs used (none).

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart: str) -> int
```

Estimate the LUTs used for control logic and pad data storage.

<a id="finn.custom_op.fpgadataflow.pad1d.Pad1D.get_op_and_param_counts"></a>

#### get\_op\_and\_param\_counts

```python
def get_op_and_param_counts() -> dict[str, int]
```

Return a dictionary with the number of stored pad token parameters.

<a id="finn.custom_op.fpgadataflow._registry"></a>

---

## finn.custom\_op.fpgadataflow.pool

Generic pooling hardware custom operator (MaxPool, AvgPool, AccPool, QuantAvgPool).

<a id="finn.custom_op.fpgadataflow.pool.Pool"></a>

## Pool Objects

```python
@register_custom_op
class Pool(HWCustomOp)
```

Abstraction layer for HW implementation of Pool.

Requires ``ConvolutionInputGenerator(depthwise == 1)`` to format its input.

Input shape ``(BatchSize, OutImgDim, OutImgDim, TotalKernelSize * Channels)``
Output shape ``(BatchSize, OutImgDim, OutImgDim, Channels)``

**Notes**:

  * The input shape was chosen to be compatible with im2col (only true when there
  is not folding).
  * The actual data layout produced by the hlslib kernels is different
  for depthwise ops.
  
  * depthwise SWG: ``(1, OFMDim, OFMDim, IFMChannels/PE, K, K, PE)``
  
  Channels can be folded using PE (SIMD from the input perspective).

<a id="finn.custom_op.fpgadataflow.pool.Pool.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Get dictionary of custom node attributes with their types and default values.

<a id="finn.custom_op.fpgadataflow.pool.Pool.channels"></a>

#### channels

```python
@property
def channels() -> int
```

Get the number of channels.

<a id="finn.custom_op.fpgadataflow.pool.Pool.pe"></a>

#### pe

```python
@property
def pe() -> int
```

Get the PE (channel) parallelism.

<a id="finn.custom_op.fpgadataflow.pool.Pool.kernel_size"></a>

#### kernel\_size

```python
@property
def kernel_size() -> list[int]
```

Get the pooling kernel size per spatial axis.

<a id="finn.custom_op.fpgadataflow.pool.Pool.out_img_dims"></a>

#### out\_img\_dims

```python
@property
def out_img_dims() -> list[int]
```

Get the output feature-map spatial dimensions.

<a id="finn.custom_op.fpgadataflow.pool.Pool.function"></a>

#### function

```python
@property
def function() -> str
```

Get the pooling function name.

<a id="finn.custom_op.fpgadataflow.pool.Pool.accum_bits"></a>

#### accum\_bits

```python
@property
def accum_bits() -> int
```

Get the accumulator bit width (AvgPool/QuantAvgPool).

<a id="finn.custom_op.fpgadataflow.pool.Pool.size"></a>

#### size

```python
@property
def size() -> int
```

Get the quantization shift amount (QuantAvgPool).

<a id="finn.custom_op.fpgadataflow.pool.Pool.batch_size"></a>

#### batch\_size

```python
@property
def batch_size() -> int
```

Get the batch size.

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return shape of the input tensor.

<a id="finn.custom_op.fpgadataflow.pool.Pool.check_folding"></a>

#### check\_folding

```python
def check_folding() -> None
```

Check the folding: PE must divide Channels.

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return shape of the folded input tensor.

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return shape of the output tensor.

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return shape of the folded output tensor.

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return estimation of expected cycles for set folding.

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Width of the input stream.

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Width of the output stream.

<a id="finn.custom_op.fpgadataflow.pool.Pool.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer the datatype of the output from the node attribute.

<a id="finn.custom_op.fpgadataflow.pool.Pool.minimize_accumulator_width"></a>

#### minimize\_accumulator\_width

```python
def minimize_accumulator_width(
        model: ModelWrapper,
        datatype_only: bool = False) -> BaseDataType | None
```

Minimize the accumulator (and output) datatype.

Tightens the accumulator (and, for the accumulating FINN+ pools, the output)
datatype to the range reachable from the current input datatype. The output type
is first set when the operator is inferred, which may happen before the input
datatype has been minimized. QuantAvgPool keeps its OutputDataType and only gets
AccumBits (Xilinx#1701).

**Arguments**:

- `model` - The model containing this node.
- `datatype_only` - Not used: Pool has no weights and always uses the
  datatype bounds.
  

**Returns**:

  The accumulator datatype for QuantAvgPool, the (possibly narrowed)
  output datatype for AccPool/AvgPool, or None if nothing was minimized
  (MaxPool or a non-integer input).

<a id="finn.custom_op.fpgadataflow.pool.Pool.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list[str]
```

Verify the node configuration attributes.

<a id="finn.custom_op.fpgadataflow.pool.Pool.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the node with inputs from context, writing outputs to context.

<a id="finn.custom_op.fpgadataflow.hlsbackend"></a>

---

## finn.custom\_op.fpgadataflow.pwpolyf

Hardware abstraction layer for piecewise polynomial activation functions.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF"></a>

## PWPolyF Objects

```python
@register_custom_op
class PWPolyF(HWCustomOp)
```

HW op for piecewise polynomial activations (GELU, SiLU, Sigmoid, Tanh).

Element-wise FP32, coefficients baked into RTL.  No weights.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return node attribute types for the function, segmentation, folding and datatypes.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.func"></a>

#### func

```python
@property
def func() -> str
```

Get the name of the approximated activation function.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.k"></a>

#### k

```python
@property
def k() -> int
```

Get the number of top-mantissa subdivision bits (attribute ``K``).

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.pe"></a>

#### pe

```python
@property
def pe() -> int
```

Get the PE parallelism.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.num_channels"></a>

#### num\_channels

```python
@property
def num_channels() -> int
```

Get the number of channels (last dimension of the input tensor).

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.degree"></a>

#### degree

```python
@property
def degree() -> int
```

Get the polynomial degree.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.num_input_vectors"></a>

#### num\_input\_vectors

```python
@property
def num_input_vectors() -> list[int]
```

Get the number of input vectors along the non-channel axes.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_num_segments"></a>

#### get\_num\_segments

```python
def get_num_segments() -> int
```

Return the number of polynomial segments derived from K.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model: ModelWrapper) -> NodeProto
```

Return a constant-shape op for the output.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Check for FLOAT32 input and set the input and output datatypes accordingly.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list[str]
```

Verify the backend, function, folding and datatype attributes.

**Returns**:

  A list of info messages describing the verification results.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return the width of the input stream in bits.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return the width of the output stream in bits.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded input shape.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded output shape (same as input).

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the unfolded input shape.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the unfolded output shape (same as input).

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return the expected cycle count (one per output stream word).

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart: str) -> int
```

Estimate the LUTs used per FMA stage and PE.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart: str) -> int
```

Estimate the RAMB18s used for the per-stage coefficient ROMs.

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart: str) -> int
```

Return the number of URAMs used (none).

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.dsp_estimation"></a>

#### dsp\_estimation

```python
def dsp_estimation(fpgapart: str | None = None) -> int
```

Estimate the DSPs used (one per FMA stage and PE).

<a id="finn.custom_op.fpgadataflow.pwpolyf.PWPolyF.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the node in Python via segment lookup, Horner evaluation and clamping.

<a id="finn.custom_op.fpgadataflow.rtl.layernorm_rtl"></a>

---

## finn.custom\_op.fpgadataflow.requant

Uniform-affine requantization hardware custom operator.

<a id="finn.custom_op.fpgadataflow.requant.Requant"></a>

## Requant Objects

```python
@register_custom_op
class Requant(HWCustomOp)
```

Abstraction layer for HW implementation of Requantization.

Requantization computes: ``clip(round(x * scale + bias), min, max)``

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
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.requant.Requant.pe"></a>

#### pe

```python
@property
def pe() -> int
```

Get the PE (channel) parallelism.

<a id="finn.custom_op.fpgadataflow.requant.Requant.num_channels"></a>

#### num\_channels

```python
@property
def num_channels() -> int
```

Get the number of channels.

<a id="finn.custom_op.fpgadataflow.requant.Requant.narrow"></a>

#### narrow

```python
@property
def narrow() -> int
```

Get whether narrow-range quantization is used (0/1).

<a id="finn.custom_op.fpgadataflow.requant.Requant.num_input_vectors"></a>

#### num\_input\_vectors

```python
@property
def num_input_vectors() -> list[int]
```

Get the number of input vectors along the non-channel axes.

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_scale"></a>

#### get\_scale

```python
def get_scale(model: ModelWrapper) -> np.ndarray
```

Get scale tensor from model initializer (input[1]).

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_bias"></a>

#### get\_bias

```python
def get_bias(model: ModelWrapper) -> np.ndarray
```

Get bias tensor from model initializer (input[2]).

<a id="finn.custom_op.fpgadataflow.requant.Requant.is_per_channel"></a>

#### is\_per\_channel

```python
def is_per_channel(model: ModelWrapper) -> bool
```

Check if scale/bias are per-channel (vs per-tensor).

<a id="finn.custom_op.fpgadataflow.requant.Requant.decompose_params"></a>

#### decompose\_params

```python
def decompose_params(model: ModelWrapper, version: int) -> dict[str, Any]
```

Port of ``derive_PARAMS`` in finn-rtllib/requant/hdl/requant.sv.

Decomposes the float32 scale/bias per channel into the fixed-point
parameters the RTL datapath consumes: an integer ``scale`` mantissa, an
aligned integer ``bias`` (with the round-half-up constant folded in) and
a per-channel ``shift`` amount. This is the single source of truth
for the float->fixed-point conversion, used both by the embedded codegen
and by the decoupled memstream param generation.

**Arguments**:

- `model` - The model holding the scale/bias initializers of this node.
- `version` - DSP version (see ``_derive_mul_widths``).
  

**Returns**:

  A dict with numpy int (object) arrays shaped ``[PE][CF]``: ``scale``,
  ``bias``, ``shift`` plus scalars ``shift_min``, ``shift_max`` and the
  operand widths ``s_width`` (scale), ``x_width`` (data).
  

**Raises**:

- `FINNUserError` - For the same out-of-range conditions the RTL asserts
  (``$error``/``$finish``), so failures surface at build time.

<a id="finn.custom_op.fpgadataflow.requant.Requant.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.requant.Requant.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list[str]
```

Verify node.

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return input shape in format [N, H, W, C] or [N, C].

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return output shape.

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return expected number of cycles for execution.

<a id="finn.custom_op.fpgadataflow.requant.Requant.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the requant operation.

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return input stream width.

<a id="finn.custom_op.fpgadataflow.requant.Requant.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return output stream width.

<a id="finn.custom_op.fpgadataflow.memstream"></a>

---

## finn.custom\_op.fpgadataflow.reshape

Reshape hardware custom operator (ONNX ``Reshape``, folding-aware passthrough).

<a id="finn.custom_op.fpgadataflow.reshape.Reshape"></a>

## Reshape Objects

```python
@register_custom_op
class Reshape(HWCustomOp)
```

Reshape operator, essentially a passthrough with different input/output shape.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return custom node attributes with their types and default values.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.inp_shape"></a>

#### inp\_shape

```python
@property
def inp_shape() -> list[int]
```

Input shape attribute.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.out_shape"></a>

#### out\_shape

```python
@property
def out_shape() -> list[int]
```

Output shape attribute.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.dtype"></a>

#### dtype

```python
@property
def dtype() -> BaseDataType
```

Datatype attribute as a QONNX DataType.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.pe"></a>

#### pe

```python
@property
def pe() -> int
```

Parallel elements in the last dimension of the output.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Datatype of the input tensor, same as the output.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Datatype of the output tensor, same as the input.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> list[int]
```

Regular input shape as seen by the ONNX standard.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> list[int]
```

Regular output shape as seen by the ONNX standard.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Shape of the folded (PE) input tensor.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Shape of the folded (PE) output tensor.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Width of the input data stream of the input at index ``ind``.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Width of the output data stream of the output at index ``ind``.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values() -> int
```

Return the number of expected output values given the folding.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return the expected cycle count given the folding.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer the datatype of the node output from the model graph.

<a id="finn.custom_op.fpgadataflow.reshape.Reshape.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute reshape operation (Python fallback).

<a id="finn.custom_op.fpgadataflow.concat"></a>

---

## finn.custom\_op.fpgadataflow.rtl

Registry for the ``finn.custom_op.fpgadataflow.rtl`` ONNX domain.

Every ``*_rtl`` module in this package decorates its op class(es) with
``@register_custom_op``; importing the submodule (below) is enough to make the
op resolvable via ``qonnx.custom_op.registry``. There is no hand-maintained
list of ops.

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.convolutioninputgenerator\_rtl

RTL implementation of ConvolutionInputGenerator (Sliding Window Generator).

This module provides an RTL-based implementation of the ConvolutionInputGenerator,
generating sliding windows for convolution operations on FPGA. Supports non-square,
1D, strided, dilated, and depthwise convolutions with configurable buffer implementations.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl"></a>

## ConvolutionInputGenerator\_rtl Objects

```python
@register_custom_op
class ConvolutionInputGenerator_rtl(ConvolutionInputGenerator, RTLBackend)
```

Class that corresponds to finn-rtllib swg module.

Generates an RTL ConvolutionInputGenerator implementation
based on (System-)Verilog templates, defined in finn-rtllib/swg.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize the RTL ConvolutionInputGenerator.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.m_par"></a>

#### m\_par

```python
@property
def m_par() -> int
```

Get the additional parallelization parameter M.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.get_number_input_values"></a>

#### get\_number\_input\_values

```python
def get_number_input_values() -> int
```

Return the number of expected input values.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.use_parallel_window_output"></a>

#### use\_parallel\_window\_output

```python
def use_parallel_window_output() -> bool
```

Return whether the parallel window output mode is enabled.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.get_buffer_depth"></a>

#### get\_buffer\_depth

```python
def get_buffer_depth() -> int
```

Return total depth of the internal buffer, depending on
implementation style.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return expected number of clock cycles for one inference.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart: str) -> int
```

Estimate Block RAM (BRAM) resource usage.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart: str) -> int
```

Estimate LUT resource usage.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart: str) -> int
```

Estimate UltraRAM (URAM) resource usage.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation(fpgapart: str) -> float
```

Estimate URAM storage efficiency (used bits / allocated URAM capacity).

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute this ConvolutionInputGenerator node.

Performs sliding window generation for convolution operations.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.prepare_codegen_default"></a>

#### prepare\_codegen\_default

```python
def prepare_codegen_default() -> tuple[Path, dict[str, list[str]]]
```

Fill code generation dict for the default implementation style by computing
the incremental addressing scheme for the circular buffer.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.prepare_codegen_parallel"></a>

#### prepare\_codegen\_parallel

```python
def prepare_codegen_parallel() -> tuple[Path, dict[str, list[str]]]
```

Fill code generation dict for the parallel implementation style by computing
the loop controller configuration and partitioning the fixed buffer into
shift-registers (for parallel read access) and line buffers (for efficient
LUTRAM/BRAM/URAM implementation).

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.check_folding"></a>

#### check\_folding

```python
def check_folding() -> None
```

Check the folding: SIMD must divide IFMChannels, and equal it if the full window
is output in parallel (parallel_window) unless the kernel is depthwise or 1x1.

The constraints depend on the implementation style, so this runs the checks of
select_impl_style().

**Raises**:

- `FINNFoldingError` - If SIMD is illegal for the selected implementation style.
- `FINNUnsupportedOpError` - If the kernel or stride exceeds the feature map dimension,
  which no folding can implement.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.select_impl_style"></a>

#### select\_impl\_style

```python
def select_impl_style() -> Literal["parallel", "default"]
```

Select implementation style based on folding configuration.

**Raises**:

- `FINNFoldingError` - If SIMD is illegal for the selected implementation style.
- `FINNUnsupportedOpError` - If the kernel or stride exceeds the feature map dimension.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model: ModelWrapper, fpgapart: str, clk: float) -> None
```

Generate HDL code and wrapper for the IP, depending on required
implementation style.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False) -> list[str]
```

Return list of RTL files required for this node.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Construct and return the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names(
) -> dict[str, list[tuple[str, int]] | list[str]]
```

Return a dict of names of input and output interfaces.

Overloads the default HLSCustomOp implementation to add the axilite
control interface. The keys reflect the protocols each interface
implements: 'clk', 'rst', 'm_axis', 's_axis', 'aximm', 'axilite'.
Values are lists of tuples (axis, aximm) or names (axilite): 'axis'
tuples correspond to the list of node inputs in order, each tuple is
(interface_name, interface_width_bits). axilite always assumed to be
32 bits and is not a tuple (name only). Each block must have at most
one aximm and one axilite.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.get_dynamic_config"></a>

#### get\_dynamic\_config

```python
def get_dynamic_config(
        ifm_dim: list[int] | None = None,
        stride: list[int] | None = None,
        dilation: list[int] | None = None) -> dict[str, tuple[int, int]]
```

Return a configuration dict to re-configure FM dimension during runtime.

Stride and dilation can also be changed. Certain restrictions apply
(e.g. component must be synthesized for largest buffer size).

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.crop\_rtl

RTL backend implementation of the Crop layer.

<a id="finn.custom_op.fpgadataflow.rtl.crop_rtl.Crop_rtl"></a>

## Crop\_rtl Objects

```python
@register_custom_op
class Crop_rtl(Crop, RTLBackend)
```

RTL implementation of Crop using the finn-rtllib crop core.

<a id="finn.custom_op.fpgadataflow.rtl.crop_rtl.Crop_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.rtl.crop_rtl.Crop_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return node attribute types, combining Crop and RTLBackend attributes.

<a id="finn.custom_op.fpgadataflow.rtl.crop_rtl.Crop_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model: ModelWrapper, fpgapart: str, clk: float) -> None
```

Render the crop wrapper template with this node's parameters into the codegen dir.

<a id="finn.custom_op.fpgadataflow.rtl.crop_rtl.Crop_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False) -> list[str]
```

Return the list of RTL files (crop core and generated wrapper) for this node.

<a id="finn.custom_op.fpgadataflow.rtl.crop_rtl.Crop_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Construct and return the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.crop_rtl.Crop_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the node via Python (cppsim) or rtlsim depending on exec_mode.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer"></a>

---

## finn.custom\_op.fpgadataflow.rtl.da\_codegen

Constant-weight compute cores for the RTL MVAU via distributed arithmetic.

The functions in this module turn a constant weight matrix into a pipelined,
multiplier-free adder graph using the ``alkaid`` package (formerly ``da4ml``,
Sun et al., "da4ml: Distributed Arithmetic for Real-time Neural Networks on
FPGAs", TRETS 2026) and wrap the generated Verilog so that it can be dropped
into FINN's ``MVAU_rtl`` with ``mem_mode="internal_embedded"``.

Everything here is independent of ONNX and FINN node objects so that it can be
unit tested without Vivado. The only FINN dependencies are the ``DataType``
class (qonnx) and the ``FINNUserError`` exception.

Bus layout between FINN and the generated core (see also ``mvu_da_axi_wrapper.v``):

* FINN presents one input vector per beat, element ``i`` at bits
  ``[i*ACTIVATION_WIDTH +: ACTIVATION_WIDTH]``. BIPOLAR activations travel as
  single bits (0 for -1, 1 for +1), exactly as for the other MVAU backends.
* The alkaid io wrapper exposes the same layout with per-element slots of
  uniform width (``inp_slot_width``, asserted to equal ``ACTIVATION_WIDTH``).
* The alkaid output bus holds ``MH`` slots of ``out_slot_width`` bits. Slot
  ``pe`` carries ``y[pe] * 2**out_frac`` in two's complement if any output can
  be negative (``out_signed``), unsigned otherwise. ``out_frac`` is <= 0 (it is
  negative when every output is a multiple of a power of two), so the wrapper
  sign/zero-extends each slot to ``ACCU_WIDTH`` and shifts it left by
  ``out_shift_left = -out_frac``.

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.DACore"></a>

## DACore Objects

```python
@dataclass
class DACore()
```

Result of :func:`build_da_core`: generated Verilog plus interface facts.

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.DACore.top_name"></a>

#### top\_name

Name of the pipelined alkaid core module (registered input and output).

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.DACore.wrapper_name"></a>

#### wrapper\_name

Name of the alkaid io wrapper around ``top_name`` exposing uniform slots.

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.DACore.files"></a>

#### files

Mapping from file name (``<module>.v``) to Verilog text.

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.DACore.latency_cycles"></a>

#### latency\_cycles

Cycles from presenting ``model_inp`` to a valid ``model_out`` (registers on the path).

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.DACore.n_stages"></a>

#### n\_stages

Number of combinational pipeline stages.

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.DACore.cost"></a>

#### cost

alkaid's cost estimate (active adder result bits) for the graph.

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.DACore.adders"></a>

#### adders

Number of two- and three-input adders in the graph (incl. constant adds).

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.DACore.depth"></a>

#### depth

Maximum surrogate latency of the combinational graph before pipelining.

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.DACore.latency_cutoff"></a>

#### latency\_cutoff

Per-stage surrogate latency budget that was used for pipelining.

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.DACore.golden"></a>

#### golden

Bit-exact reference: takes FINN-encoded inputs of shape (N, MW), returns (N, MH).

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.DACore.comb"></a>

#### comb

The alkaid ``CombLogic`` program (kept for inspection, not serializable).

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.DACore.notice"></a>

#### notice

Third-party notice for the copied alkaid primitives (empty if none were copied).

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.ALKAID_LICENSE_FILES"></a>

#### ALKAID\_LICENSE\_FILES

License texts shipped in ``finn-rtllib/mvu_da/third_party/alkaid`` and copied
next to the notice when a core is generated.

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.alkaid_version"></a>

#### alkaid\_version

```python
def alkaid_version() -> str
```

Return the installed alkaid version, or ``"unknown"`` without package metadata.

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.alkaid_notice"></a>

#### alkaid\_notice

```python
def alkaid_notice(top_name: str, copied: dict[str, str], version: str) -> str
```

Return the third-party notice for a generated core.

**Arguments**:

- `top_name` - Name of the core (prefix of every generated file).
- `copied` - Mapping from the emitted file name to the alkaid primitive it copies.
- `version` - alkaid version the primitives were taken from.

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.latency_cutoff_from_clk"></a>

#### latency\_cutoff\_from\_clk

```python
def latency_cutoff_from_clk(clk_ns: float) -> float
```

Return alkaid's per-stage latency budget for a target clock period in ns.

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.prefix_module_names"></a>

#### prefix\_module\_names

```python
def prefix_module_names(text: str, prefix: str, names: Iterable[str]) -> str
```

Rename every whole-word occurrence of the module names in ``names`` by
prepending ``prefix``. Used to make alkaid's shared primitive and stage
module names unique per node.

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.module_names_in"></a>

#### module\_names\_in

```python
def module_names_in(text: str) -> list[str]
```

Return the names of all modules declared in a Verilog source text.

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.clear_da_solution_cache"></a>

#### clear\_da\_solution\_cache

```python
def clear_da_solution_cache() -> None
```

Forget all cached adder graphs.

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.pack_input_beat"></a>

#### pack\_input\_beat

```python
def pack_input_beat(x: np.ndarray, slot_width: int) -> int
```

Pack one FINN-encoded input vector into the core's ``model_inp`` word
(element 0 at the LSB, two's complement per slot).

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.unpack_output_beat"></a>

#### unpack\_output\_beat

```python
def unpack_output_beat(word: int, mh: int, slot_width: int, signed: bool,
                       shift_left: int) -> np.ndarray
```

Unpack the core's ``model_out`` word into ``mh`` integer outputs, applying
the sign interpretation and the left shift of the FINN-side glue.

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.build_da_core"></a>

#### build\_da\_core

```python
def build_da_core(weights: np.ndarray,
                  idt: "BaseDataType",
                  wdt: "BaseDataType",
                  odt: "BaseDataType",
                  top_name: str,
                  hard_dc: int = 2,
                  latency_cutoff: float = 0.0,
                  clk_ns: float | None = None,
                  ternary_fuse: bool = True,
                  search_all_decompose_dc: bool = True) -> DACore
```

Compile the constant matrix ``weights`` (shape ``(MW, MH)``, FINN initializer
layout, ``y = x @ weights``) into a pipelined adder graph.

**Arguments**:

- `weights` - weight matrix as stored in the ONNX initializer (BIPOLAR weights as +-1).
- `idt` - FINN datatype of the activations (integer types incl. BIPOLAR/BINARY).
- `wdt` - FINN datatype of the weights (integer types, at most 24 bits).
- `odt` - FINN datatype of the accumulator/output stream (``ACCU_WIDTH``).
- `top_name` - node-unique base name for all generated modules.
- `hard_dc` - alkaid depth constraint for the adder trees (-1: unconstrained).
- `latency_cutoff` - per-stage surrogate latency budget; 0 derives it from ``clk_ns``.
- `clk_ns` - target clock period, used when ``latency_cutoff`` is 0.
- `ternary_fuse` - fuse adder pairs into three-input adders (alkaid default flow).
- `search_all_decompose_dc` - alkaid solver option (exhaustive decomposition search).

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen.da_cost_estimate"></a>

#### da\_cost\_estimate

```python
def da_cost_estimate(weights: np.ndarray,
                     idt: "BaseDataType",
                     hard_dc: int = 2,
                     ternary_fuse: bool = True) -> dict
```

Run only the alkaid solver (no Verilog) and return the cost figures.
Used by the microbenchmark DUT to log the DA numbers next to HLS builds.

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
def __init__(onnx_node: "NodeProto", **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return node attribute types, adding mem_mode and runtime_writeable_weights.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.adapt_for_loop_body"></a>

#### adapt\_for\_loop\_body

```python
def adapt_for_loop_body(input_types: list) -> None
```

Adapt elementwise binary operator for loop body execution.

When an elementwise operator is placed inside a loop, parameters that
are indexed per iteration (PARAMETER type) need to be received as
streaming inputs rather than embedded constants. This method changes
the lhs_style/rhs_style attributes from "const" to "input" as needed.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model: ModelWrapper, fpgapart: str, clk: float) -> None
```

Render the eltwise wrapper template and generate the memstream if needed.

The static RTL sources are referenced in place from finn-rtllib (see
``get_rtl_file_list``), so nothing is copied.

**Arguments**:

- `model` - Model containing this node, used to look up constant initializers.
- `fpgapart` - Target FPGA part string.
- `clk` - Target clock period (unused).
  

**Raises**:

- `FINNUserError` - If the memory mode or the data types are not supported
  by the RTL eltwise core.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False) -> list[str]
```

Return the list of RTL files (eltwise core, wrapper and FIFO) for this node.

**Arguments**:

- `abspath` - If True, return absolute paths; otherwise bare file names.
  

**Returns**:

  List of RTL source file paths.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names(
) -> dict[str, list[tuple[str, int]] | list[str]]
```

Return the interface names for the Verilog top module.

For RTL elementwise operations, this includes handling for MLO mode
where the rhs parameter may be streamed as an input.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Construct and return the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.instantiate_ip"></a>

#### instantiate\_ip

```python
def instantiate_ip(cmd: list[str]) -> None
```

Append Vivado IPI commands that add the RTL sources and instantiate the core.

**Arguments**:

- `cmd` - TCL command list, extended in place.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the node via rtlsim (packing lhs/rhs streams) or fall back to Python.

**Arguments**:

- `context` - Execution context mapping tensor names to values.
- `graph` - The ONNX graph containing this node.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.generate_params"></a>

#### generate\_params

```python
def generate_params(model: ModelWrapper,
                    path: str | Path,
                    fpgapart: str | None = None) -> None
```

Write the constant operand as decoupled npy and Verilog dat files.

**Arguments**:

- `model` - Model containing this node, used to look up the initializer.
- `path` - Code generation directory to write the files into.
- `fpgapart` - Target FPGA part (unused, the parameter layout is device
  independent).

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.make_weight_file"></a>

#### make\_weight\_file

```python
def make_weight_file(weights: np.ndarray, weight_file_mode: str,
                     weight_file_name: str) -> None
```

Write the folded constant operand in the requested weight file format.

**Arguments**:

- `weights` - Constant operand tensor.
- `weight_file_mode` - Either ``"decoupled_npy"`` or ``"decoupled_verilog_dat"``.
- `weight_file_name` - Output file path.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.calc_wmem"></a>

#### calc\_wmem

```python
def calc_wmem() -> int
```

Return the number of constant memory words.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.calc_wmem_reps"></a>

#### calc\_wmem\_reps

```python
def calc_wmem_reps() -> int
```

Return how many times the compact parameter stream is replayed.

Elementwise constants often broadcast across non-channel axes, for
example a [C] scale applied to [N, T, C]. The memstream only needs to
store the compact [C] stream; regular single-set memstreams cycle on
their own, and FINNLoop multi-set memstreams use this value as the
stream-tap repetition count for each loop iteration.

**Returns**:

  Number of replays of the compact parameter stream per output stream.
  

**Raises**:

- `FINNInternalError` - If the const stream length is invalid or does not
  divide the output stream length.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseBinary_rtl.calc_num_input_vectors"></a>

#### calc\_num\_input\_vectors

```python
def calc_num_input_vectors() -> list[int]
```

Return the outer (non-channel) dimensions of the folded lhs input shape.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseAdd_rtl"></a>

## ElementwiseAdd\_rtl Objects

```python
@register_custom_op
class ElementwiseAdd_rtl(ElementwiseBinary_rtl,
                         elementwise_binary.ElementwiseAdd)
```

RTL implementation of elementwise addition.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseSub_rtl"></a>

## ElementwiseSub\_rtl Objects

```python
@register_custom_op
class ElementwiseSub_rtl(ElementwiseBinary_rtl,
                         elementwise_binary.ElementwiseSub)
```

RTL implementation of elementwise subtraction.

<a id="finn.custom_op.fpgadataflow.rtl.elementwise_binary_rtl.ElementwiseMul_rtl"></a>

## ElementwiseMul\_rtl Objects

```python
@register_custom_op
class ElementwiseMul_rtl(ElementwiseBinary_rtl,
                         elementwise_binary.ElementwiseMul)
```

RTL implementation of elementwise multiplication.

<a id="finn.custom_op.fpgadataflow.rtl.pad1d_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.finn\_loop

RTL backend for the FINN loop meta-operator (MLO).

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.collect_ip_dirs"></a>

#### collect\_ip\_dirs

```python
def collect_ip_dirs(model: ModelWrapper, ipstitch_path: str) -> list[str]
```

Return the IP directories of all nodes in the model plus the stitched IP and the
finn-rtllib repos its block design took cores from.

**Arguments**:

- `model` - The (loop body) model whose nodes' IP directories are collected.
- `ipstitch_path` - Path of the stitched IP project of the model.
  

**Returns**:

  The list of IP directories.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop"></a>

## FINNLoop Objects

```python
@register_custom_op
class FINNLoop(RTLBackend, HWCustomOp)
```

Meta/container node for a group of fpgadataflow nodes executed in a loop.

The wrapped nodes have been separated out into a FINN-ONNX model of their own
and are meant to be executed ``iteration`` times.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return node attribute types for the loop body, iteration count, datatypes and memory.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_nodeattr"></a>

#### get\_nodeattr

```python
def get_nodeattr(name: str) -> BaseNodeAttrValue
```

Get a node attribute by name.

Data is stored inside the ONNX node's AttributeProto container. The
attribute must be part of ``get_nodeattr_types``. The default value is
returned if the attribute is not set.

Note: the graph-typed ``body`` attribute is returned as a
``ModelWrapper`` (use the :attr:`body` property for a typed accessor).
The return type is kept identical to the base method; callers that need
the ``ModelWrapper`` cast it themselves.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.set_nodeattr"></a>

#### set\_nodeattr

```python
def set_nodeattr(name: str, value: SetNodeAttrValue) -> None
```

Set a node attribute by name.

Data is stored inside the ONNX node's AttributeProto container. The
attribute must be part of ``get_nodeattr_types``. In addition to the
base value types, the graph-typed ``body`` attribute may be set from a
``ModelWrapper`` or a raw ``GraphProto``.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.body"></a>

#### body

```python
@property
def body() -> ModelWrapper
```

Return the loop body model (the ``body`` graph attribute).

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.iteration"></a>

#### iteration

```python
@property
def iteration() -> int
```

Return the number of loop iterations.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.code_gen_dir_ipgen"></a>

#### code\_gen\_dir\_ipgen

```python
@property
def code_gen_dir_ipgen() -> str
```

Return the code generation directory for IP generation.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.has_address_offset"></a>

#### has\_address\_offset

```python
@property
def has_address_offset() -> bool
```

Return whether an ``address_offset`` was assigned (DDR-streamed loop).

Checks for the presence of the attribute on the ONNX node, not its value.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...] | list[int]
```

Return the unfolded shape of input ``ind`` as seen by its consumer in the loop body.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...] | list[int]
```

Return the unfolded output shape of the last node in the loop body.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...] | list[int]
```

Return the folded shape of input ``ind`` as seen by its consumer in the loop body.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...] | list[int]
```

Return the folded output shape of the last node in the loop body.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Do nothing; datatypes are fixed by the inputDataType/outputDataType attributes.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return the FINN DataType of the input at the given index.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return the FINN DataType of the output.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return the width of input stream ``ind`` as seen by its consumer in the loop body.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return the expected cycle count from the body latency, throughput and iteration count.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return the output stream width of the last node in the loop body.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values() -> int | dict[str, int]
```

Return the number of output values of the last node in the loop body.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.prepare_rtlsim"></a>

#### prepare\_rtlsim

```python
def prepare_rtlsim(behav: bool = False) -> None
```

Create an xsi emulation library for this node's RTL code.

Sets the ``rtlsim_so`` attribute to the resulting path.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: GraphProto) -> None
```

Execute the loop via rtlsim or by running the body model once per iteration in Python.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model: ModelWrapper, fpgapart: str, clk: float) -> None
```

Generate the loop control wrapper, stream taps, parameters and body IP for this loop.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.generate_params"></a>

#### generate\_params

```python
def generate_params(model: ModelWrapper,
                    path: str | Path,
                    fpgapart: str | None = None) -> None
```

Generate .dat files for loop parameters and concatenate them together.

For DDR-streamed loops (``address_offset`` assigned), also emit the
address_config wrapper that exposes the runtime base address.

**Arguments**:

- `model` - The model containing this loop node (holds the stacked parameters).
- `path` - Directory the parameter files are written to.
- `fpgapart` - Target FPGA part, forwarded to body nodes whose parameter layout
  depends on the device (e.g. Requant).

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.generate_hdl_stream_tap"></a>

#### generate\_hdl\_stream\_tap

```python
def generate_hdl_stream_tap() -> None
```

Generate verilog code for the stream tap components.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.ipgen_singlenode_code"></a>

#### ipgen\_singlenode\_code

```python
def ipgen_singlenode_code(fpgapart: str | None = None) -> None
```

Build the Vivado block design and package the loop as a single IP.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names() -> dict
```

Return the top-level interface names grouped by protocol, including body AXI-MM ports.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Return the TCL for node instantiation in Vivado IPI, adding IP repo paths.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False) -> list[str]
```

Return no RTL files; the loop is packaged as a Vivado IP.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop.FINNLoop.intermediate_frame_bytes"></a>

#### intermediate\_frame\_bytes

```python
def intermediate_frame_bytes() -> int
```

Return the DDR bytes reserved for intermediate frames.

**Returns**:

  The number of outstanding DMAs times the (bus-aligned) frame size in bytes.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.fmpadding\_rtl

RTL implementation of FMPadding for feature map padding.

This module provides an RTL-based implementation of feature map padding using the
finn-rtllib fmpadding_axi component. Supports runtime reconfiguration of padding
amounts and spatial feature sizes via optional AXI-Lite interface.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl"></a>

## FMPadding\_rtl Objects

```python
@register_custom_op
class FMPadding_rtl(FMPadding, RTLBackend)
```

CustomOp wrapper for the finn-rtllib fmpadding_axi component.

Supports adjusting the padding amount and spatial feature sizes at runtime.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize the RTL FMPadding component.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types, including dynamic_mode for runtime reconfiguration.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.dynamic_mode"></a>

#### dynamic\_mode

```python
@property
def dynamic_mode() -> bool
```

Get whether runtime-reprogrammable (dynamic) mode is enabled.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names(
) -> dict[str, list[tuple[str, int]] | list[str]]
```

Return Verilog top module interface names.

Overloads the default implementation to add the optional AXI-Lite
control interface when dynamic_mode is enabled.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.get_template_values"></a>

#### get\_template\_values

```python
def get_template_values(ifm_dims: list[int], pads: list[int], chans: int,
                        simd: int, idt: BaseDataType) -> dict[str, str | int]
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
def get_dynamic_config(
        ifm_dims: list[int] | None = None,
        pads: list[int] | None = None) -> dict[str, tuple[int, int]]
```

Return a configuration dict to re-configure FM dimension and
padding amounts during runtime.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model: ModelWrapper, fpgapart: str, clk: float) -> None
```

Generate HDL code from templates for this node.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False) -> list[str]
```

Return list of RTL files required for this node.

The list is four files: fmpadding_axi.sv, fmpadding.sv, axi2we.sv and
the generated .v file.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Construct and return the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute this FMPadding node via C++ or RTL simulation.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.hwsoftmax\_rtl

RTL backend implementation of the SoftMax layer.

<a id="finn.custom_op.fpgadataflow.rtl.hwsoftmax_rtl.HWSoftmax_rtl"></a>

## HWSoftmax\_rtl Objects

```python
@register_custom_op
class HWSoftmax_rtl(HWSoftmax, RTLBackend)
```

RTL backend implementation for SoftMax kernel.

Generates RTL code for hardware synthesis of SoftMax operations
via the streaming FP32 softmaxf core (with optional integer
input conversion via int_to_fp32).

<a id="finn.custom_op.fpgadataflow.rtl.hwsoftmax_rtl.HWSoftmax_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.rtl.hwsoftmax_rtl.HWSoftmax_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return node attribute types, combining RTLBackend and HWSoftmax attributes.

<a id="finn.custom_op.fpgadataflow.rtl.hwsoftmax_rtl.HWSoftmax_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model: ModelWrapper, fpgapart: str, clk: float) -> None
```

Render the softmax wrapper template and copy the RTL sources into the codegen dir.

<a id="finn.custom_op.fpgadataflow.rtl.hwsoftmax_rtl.HWSoftmax_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False) -> list[str]
```

Return the list of RTL files (core sources, wrapper and FIFO) for this node.

<a id="finn.custom_op.fpgadataflow.rtl.hwsoftmax_rtl.HWSoftmax_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Construct and return the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.hwsoftmax_rtl.HWSoftmax_rtl.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return the expected cycle count including pipeline fill latency.

<a id="finn.custom_op.fpgadataflow.rtl.hwsoftmax_rtl.HWSoftmax_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the node via Python (cppsim) or rtlsim depending on exec_mode.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.hwwhere\_rtl

RTL backend implementation of the elementwise Where layer.

<a id="finn.custom_op.fpgadataflow.rtl.hwwhere_rtl.HWWhere_rtl"></a>

## HWWhere\_rtl Objects

```python
@register_custom_op
class HWWhere_rtl(HWWhere, RTLBackend)
```

RTL implementation of the ONNX Where operator with multidirectional broadcasting.

<a id="finn.custom_op.fpgadataflow.rtl.hwwhere_rtl.HWWhere_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.rtl.hwwhere_rtl.HWWhere_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return node attribute types, combining HWWhere and RTLBackend attributes.

<a id="finn.custom_op.fpgadataflow.rtl.hwwhere_rtl.HWWhere_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model: ModelWrapper, fpgapart: str, clk: float) -> None
```

Render the where wrapper and core templates and copy the
RTL sources into the codegen dir.

<a id="finn.custom_op.fpgadataflow.rtl.hwwhere_rtl.HWWhere_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False) -> list[str]
```

Return the list of RTL files (core sources and generated wrappers) for this node.

<a id="finn.custom_op.fpgadataflow.rtl.hwwhere_rtl.HWWhere_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Construct and return the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.hwwhere_rtl.HWWhere_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the node via Python (cppsim) or rtlsim depending on exec_mode.

<a id="finn.custom_op.fpgadataflow.rtl.pwpolyf_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.inner\_shuffle\_rtl

RTL backend implementation of the parallel 2D transpose (inner shuffle).

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.auto_size_simd"></a>

#### auto\_size\_simd

```python
def auto_size_simd(i_dim: int, simd: int) -> int | None
```

Return the smallest divisor d of i_dim such that d > simd.

If no such divisor exists, return None.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.InnerShuffle_rtl"></a>

## InnerShuffle\_rtl Objects

```python
@register_custom_op
class InnerShuffle_rtl(InnerShuffle, RTLBackend)
```

CustomOp wrapper for the finn-rtllib inner_shuffle component.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.InnerShuffle_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.InnerShuffle_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.InnerShuffle_rtl.get_template_values"></a>

#### get\_template\_values

```python
def get_template_values(idims: list[int], simd: int,
                        dt: BaseDataType) -> dict[str, str | int]
```

Return template values.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.InnerShuffle_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model: ModelWrapper, fpgapart: str, clk: float) -> None
```

Generate hdl.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.InnerShuffle_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False) -> list[str]
```

Return rtl file list.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.InnerShuffle_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Construct and return the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.inner_shuffle_rtl.InnerShuffle_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.rtl.selecttoken_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.layernorm\_rtl

RTL backend implementation of the layer-normalization operator.

<a id="finn.custom_op.fpgadataflow.rtl.layernorm_rtl.LayerNorm_rtl"></a>

## LayerNorm\_rtl Objects

```python
@register_custom_op
class LayerNorm_rtl(LayerNorm, RTLBackend)
```

RTL backend implementation of LayerNorm.

Generates a thin Verilog wrapper around the finn-rtllib ``layernorm``
component for hardware synthesis.

<a id="finn.custom_op.fpgadataflow.rtl.layernorm_rtl.LayerNorm_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.rtl.layernorm_rtl.LayerNorm_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.rtl.layernorm_rtl.LayerNorm_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model: ModelWrapper, fpgapart: str, clk: float) -> None
```

Generate hdl.

<a id="finn.custom_op.fpgadataflow.rtl.layernorm_rtl.LayerNorm_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False) -> list[str]
```

Return rtl file list.

<a id="finn.custom_op.fpgadataflow.rtl.layernorm_rtl.LayerNorm_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Construct and return the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.layernorm_rtl.LayerNorm_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.rtl.layernorm_rtl.LayerNorm_rtl.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.matrixvectoractivation\_rtl

RTL implementation of the Matrix Vector Activation Unit (MVAU).

This module provides an RTL-based implementation of the Matrix Vector Activation
Unit for FPGA acceleration, supporting features like double-pumped DSPs, tiled
compute (TH > 1) and various weight memory modes.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl"></a>

## MVAU\_rtl Objects

```python
@register_custom_op
class MVAU_rtl(MVAU, RTLBackend)
```

Class that corresponds to finn-rtl Matrix Vector Unit.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize the RTL Matrix Vector Activation Unit.

**Arguments**:

- `onnx_node` - ONNX node to wrap.
- `**kwargs` - Additional arguments passed to the parent class.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return node attribute types, adding pumpedCompute to MVAU and RTLBackend attributes.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.pumped_compute"></a>

#### pumped\_compute

```python
@property
def pumped_compute() -> int
```

Get whether the compute core runs at 2x clock (0/1).

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.check_folding"></a>

#### check\_folding

```python
def check_folding() -> None
```

Check the folding; the distributed-arithmetic core needs SIMD=MW and PE=MH.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.prepare_da_solution"></a>

#### prepare\_da\_solution

```python
def prepare_da_solution(model: ModelWrapper, clk: float | None = None) -> None
```

Run the alkaid solver without writing HDL so that the da_* result
attributes (used by the resource estimation) are available early. Without
a target clock the pipeline depth is not meaningful and da_latency_cycles
is left untouched.

**Arguments**:

- `model` - ONNX model wrapper holding the weight initializer.
- `clk` - Target clock period in ns, or None if not known yet.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.adapt_for_loop_body"></a>

#### adapt\_for\_loop\_body

```python
def adapt_for_loop_body(input_types: "list[LoopBodyInputType]") -> None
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

**Arguments**:

- `input_types` - Types of the loop body inputs (unused).

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: GraphProto) -> None
```

Execute the node via Python (cppsim) or rtlsim, packing inputs and weights per mem_mode.

**Arguments**:

- `context` - Dictionary mapping tensor names to numpy arrays.
- `graph` - ONNX graph containing this node.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart: str) -> int
```

Estimate LUT resource usage.

Follows the same decomposition as the HLS MVAU's model, from FINN-R
(Blott et al., 2018), restricted to the parts an RTL MVU actually builds
out of LUTs:

* **weight memory** -- with `internal_decoupled` + `distributed`, or a
  small `internal_embedded` array, the weights live in LUTRAM. This term
  dominates everything else and is the reason returning 0 here was so
  costly: a layer holding a 4608x512 weight matrix in distributed RAM
  measures over 100k LUTs, and anything sized from the estimates (SLR
  assignment, resource checks) was told it was free.
* **adder tree and accumulator** -- scale with SIMD and the accumulator
  width.

There is no multiplier term: `get_dsp_version` rejects `res_type == "lut"`,
so an RTL MVU always multiplies in DSPs. There is no threshold term
either, for the same reason the HLS one is conditional -- an RTL MVU has
no integrated activation, so thresholds are separate Thresholding nodes.

Validated against post-synthesis measurements of resnet18-w3a3 on U55C,
where this returns 0.85-0.9 of the measured size for the three largest
MVAUs.

Returns
-------
int
    Estimated number of LUTs needed

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.dsp_estimation"></a>

#### dsp\_estimation

```python
def dsp_estimation(fpgapart: str) -> int
```

Estimate the number of DSPs used for the multiplications based on the DSP block type.

**Arguments**:

- `fpgapart` - Target FPGA part number.
  

**Returns**:

  Estimated number of DSP blocks.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.instantiate_ip"></a>

#### instantiate\_ip

```python
def instantiate_ip(cmd: list[str]) -> None
```

Append Vivado IPI commands that add the RTL sources and instantiate the MVU core.

**Arguments**:

- `cmd` - List of TCL commands to which the instantiation commands are appended.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model: ModelWrapper, fpgapart: str, clk: float) -> None
```

Generate parameters, render the MVU wrapper template and set the codegen attributes.

**Arguments**:

- `model` - ONNX model wrapper.
- `fpgapart` - Target FPGA part number.
- `clk` - Target clock period in ns.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.prepare_codegen_default"></a>

#### prepare\_codegen\_default

```python
def prepare_codegen_default(fpgapart: str,
                            clk: float) -> tuple[str, dict[str, list[str]]]
```

Return the wrapper template path and the code generation dictionary for this node.

**Arguments**:

- `fpgapart` - Target FPGA part number.
- `clk` - Target clock period in ns.
  

**Returns**:

  Template file path and code generation dictionary.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False) -> list[str]
```

Return the list of RTL files (wrapper and MVU core sources) for this node.

**Arguments**:

- `abspath` - If True, return absolute file paths; otherwise return file names
  relative to the code generation / finn-rtllib directories.
  

**Returns**:

  List of RTL file paths.

<a id="finn.custom_op.fpgadataflow.rtl.matrixvectoractivation_rtl.MVAU_rtl.get_verilog_paths"></a>

#### get\_verilog\_paths

```python
def get_verilog_paths() -> list[str]
```

Return the Verilog include paths, adding the mvu or mvu_tiled rtllib directory.

<a id="finn.custom_op.fpgadataflow.rtl.finn_loop"></a>

---

## finn.custom\_op.fpgadataflow.rtl.nodecontainer

Custom RTL op for wrapping multiple DNN bodies in a single NodeContainer.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer"></a>

## NodeContainer Objects

```python
@register_custom_op
class NodeContainer(RTLBackend, MemStreamOp)
```

Container node holding several DNN bodies that share one hardware instance.

Some functions are (partially) copied from FINNLoop.
Currently unsupported features:
    - Multiple inputs/outputs
    - FIFO sizing
    - Minimizing bitwitdh

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize NodeContainer and read the number of body graphs.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return attribute type definitions including per-body graph attributes.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_nodeattr"></a>

#### get\_nodeattr

```python
def get_nodeattr(name: str) -> BaseNodeAttrValue
```

Get a node attribute by name, handling graph-type attributes.

Note: the graph-typed ``body_*`` attributes are returned as a
``ModelWrapper``. The return type is kept identical to the base method;
callers that need the ``ModelWrapper`` cast it themselves (or go through
:meth:`_get_body`).

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.set_nodeattr"></a>

#### set\_nodeattr

```python
def set_nodeattr(name: str, value: SetNodeAttrValue) -> None
```

Set a node attribute by name, handling graph-type attributes.

In addition to the base value types, the graph-typed ``body_*`` attributes
may be set from a ``ModelWrapper`` or a raw ``GraphProto``.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.multi_dnn_type"></a>

#### multi\_dnn\_type

```python
@property
def multi_dnn_type() -> str
```

Return the multi-DNN container flavour.

Either ``selectable_weights`` or ``partial_reconfiguration``.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.num_bodies"></a>

#### num\_bodies

```python
@property
def num_bodies() -> int
```

Return the number of body graphs held by this container.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.code_gen_dir_ipgen"></a>

#### code\_gen\_dir\_ipgen

```python
@property
def code_gen_dir_ipgen() -> str
```

Return the IP-generation code directory.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(
        ind: int = 0) -> Sequence[int] | npt.NDArray[np.int_]
```

Return the unfolded input shape.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(
        ind: int = 0) -> Sequence[int] | npt.NDArray[np.int_]
```

Return the unfolded output shape.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(
        ind: int = 0) -> Sequence[int] | npt.NDArray[np.int_]
```

Return the folded input shape.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(
        ind: int = 0) -> Sequence[int] | npt.NDArray[np.int_]
```

Return the folded output shape.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer output datatype (not applicable for NodeContainer).

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return the input datatype.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return the output datatype.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return the input stream width.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return expected cycle count based on the multi_dnn_type attribute.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return the output stream width.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.memstream_depth"></a>

#### memstream\_depth

```python
def memstream_depth() -> int
```

Return the reference body's memstream depth; all bodies share its shape.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.generate_hdl_memstream"></a>

#### generate\_hdl\_memstream

```python
def generate_hdl_memstream(fpgapart: str,
                           pumped_memory: int = 0,
                           name: str | None = None,
                           width: int | None = None,
                           init_file: str | None = None,
                           ram_style: str | None = None) -> None
```

Delegate memstream HDL generation to the reference node's implementation.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.generate_params"></a>

#### generate\_params

```python
def generate_params(model: ModelWrapper,
                    path: str | Path,
                    fpgapart: str | None = None) -> None
```

Write weight parameter files for all bodies into the given path.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model: ModelWrapper, fpgapart: str, clk: float) -> None
```

Generate HDL for the NodeContainer based on multi_dnn_type.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.collect_ip_dirs"></a>

#### collect\_ip\_dirs

```python
def collect_ip_dirs(model: ModelWrapper, ipstitch_path: str) -> list[str]
```

Collect IP directories needed for stitching from all nodes in the model.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Return Vivado IPI tcl commands to instantiate the NodeContainer IP.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, npt.NDArray], graph: GraphProto) -> None
```

Execute the NodeContainer by delegating to the reference node's executor.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False) -> list[str] | list[Path]
```

Return the list of RTL source files.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names(
) -> dict[str, list[tuple[str, int]] | list[str]]
```

Return Verilog interface names for the NodeContainer top module.

<a id="finn.custom_op.fpgadataflow.rtl.nodecontainer.NodeContainer.generate_hdl_stream_tap"></a>

#### generate\_hdl\_stream\_tap

```python
def generate_hdl_stream_tap() -> None
```

Generate the verilog code for the stream tap components.

<a id="finn.custom_op.fpgadataflow.rtl.hwsoftmax_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.pad1d\_rtl

RTL backend implementation of the Pad1D layer.

<a id="finn.custom_op.fpgadataflow.rtl.pad1d_rtl.Pad1D_rtl"></a>

## Pad1D\_rtl Objects

```python
@register_custom_op
class Pad1D_rtl(Pad1D, RTLBackend)
```

RTL implementation of Pad1D.

<a id="finn.custom_op.fpgadataflow.rtl.pad1d_rtl.Pad1D_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.rtl.pad1d_rtl.Pad1D_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return node attribute types, combining Pad1D and RTLBackend attributes.

<a id="finn.custom_op.fpgadataflow.rtl.pad1d_rtl.Pad1D_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model: ModelWrapper, fpgapart: str, clk: float) -> None
```

Render the pad1d wrapper template with embedded pad data into the codegen dir.

<a id="finn.custom_op.fpgadataflow.rtl.pad1d_rtl.Pad1D_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False) -> list[str]
```

Return the list of RTL files (pad1d core and generated wrapper) for this node.

<a id="finn.custom_op.fpgadataflow.rtl.pad1d_rtl.Pad1D_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Construct and return the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.pad1d_rtl.Pad1D_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the node via Python (cppsim) or rtlsim on the streamed token input.

<a id="finn.custom_op.fpgadataflow.rtl.crop_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.pwpolyf\_rtl

RTL backend implementation of piecewise polynomial activation functions.

<a id="finn.custom_op.fpgadataflow.rtl.pwpolyf_rtl.PWPolyF_rtl"></a>

## PWPolyF\_rtl Objects

```python
@register_custom_op
class PWPolyF_rtl(PWPolyF, RTLBackend)
```

RTL variant of PWPolyF, wraps the finn-rtllib pwpolyf IP.

<a id="finn.custom_op.fpgadataflow.rtl.pwpolyf_rtl.PWPolyF_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.rtl.pwpolyf_rtl.PWPolyF_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return node attribute types, combining PWPolyF and RTLBackend attributes.

<a id="finn.custom_op.fpgadataflow.rtl.pwpolyf_rtl.PWPolyF_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model: ModelWrapper, fpgapart: str, clk: float) -> None
```

Render the pwpolyf wrapper template and write the coefficient package and RTL sources.

<a id="finn.custom_op.fpgadataflow.rtl.pwpolyf_rtl.PWPolyF_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False) -> list[str]
```

Return the list of RTL files (package, core, wrapper and FIFO) for this node.

<a id="finn.custom_op.fpgadataflow.rtl.pwpolyf_rtl.PWPolyF_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the node via Python (cppsim) or rtlsim depending on exec_mode.

<a id="finn.custom_op.fpgadataflow.rtl.pwpolyf_rtl.PWPolyF_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Construct and return the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.thresholding"></a>

---

## finn.custom\_op.fpgadataflow.rtl.removedatapath\_rtl

RTL implementation for RemoveDataPath custom operation.

This module provides the RTL backend implementation for the RemoveDataPath
custom operation, which removes data from the datapath while maintaining
the control flow.

<a id="finn.custom_op.fpgadataflow.rtl.removedatapath_rtl.RemoveDataPath_rtl"></a>

## RemoveDataPath\_rtl Objects

```python
@register_custom_op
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

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.requant\_rtl

RTL backend implementation of the uniform-affine requantization operator.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl"></a>

## Requant\_rtl Objects

```python
@register_custom_op
class Requant_rtl(Requant, RTLBackend, MemStreamOp)
```

RTL backend for Requant operation using finn-rtllib/requant.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.mem_mode"></a>

#### mem\_mode

```python
@property
def mem_mode() -> str
```

Get the memory mode of the scale/bias parameters.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.mlo_max_iter"></a>

#### mlo\_max\_iter

```python
@property
def mlo_max_iter() -> int
```

Get the number of loop iterations (0 if not inside an MLO loop body).

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.adapt_for_loop_body"></a>

#### adapt\_for\_loop\_body

```python
def adapt_for_loop_body(input_types: "list[LoopBodyInputType]") -> None
```

Adapt Requant_rtl for loop body (MLO) execution.

Requant's default ``mem_mode`` is ``internal_embedded``, which
constant-folds scale/bias into the SV datapath and therefore cannot vary
per loop iteration. When LoopRolling flags this node for MLO (it sets
``mlo_max_iter`` on the consumer of each per-iteration PARAMETER input),
switch to ``internal_decoupled`` so scale+bias are streamed from the
unified param memstream instead (mirrors MVAU_rtl's
embedded->external_mem switch, but with Requant's own decoupled target
mode). Gate on the per-node ``mlo_max_iter`` signal rather than the
positional ``input_types``.

**Arguments**:

- `input_types` - Loop body input types of this node (unused, see above).

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names(
) -> dict[str, list[tuple[str, int]] | list[str]]
```

Interface names for the Requant top module.

Base case exposes only the activation stream ``in0_V`` and output
``out0_V`` (scale/bias are internal to the decoupled hierarchy). In MLO
mode one extra set-select slave pin ``in1_V`` is appended; it is driven
by a FINNLoop stream_tap and selects the active parameter set in the
unified param memstream.

**Returns**:

  Dict mapping interface protocols to their interface names (and widths).

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.generate_params"></a>

#### generate\_params

```python
def generate_params(model: "ModelWrapper",
                    path: str | Path,
                    fpgapart: str | None = None) -> None
```

Emit the unified decoupled memstream init file for the current params.

Writes ``params_memblock.dat`` into ``path`` for the scale/bias
currently attached to this node in ``model``. Used both by standalone
decoupled generation and, per loop iteration, by
``FINNLoop.generate_params`` (which sets the per-iteration initializers
before calling this).

**Arguments**:

- `model` - The model holding the scale/bias initializers of this node.
- `path` - Directory in which the memstream init file is written.
- `fpgapart` - Target FPGA part. Required to resolve the DSP version so the
  fixed-point layout matches the elaborated core.
  

**Raises**:

- `FINNInternalError` - If ``fpgapart`` is not given.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model: "ModelWrapper", fpgapart: str, clk: float) -> None
```

Generate RTL code for the requant operation.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.memstream_depth"></a>

#### memstream\_depth

```python
def memstream_depth() -> int
```

Return the parameter words of the memstream: one per channel fold.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False) -> list[str]
```

Return list of RTL files needed for this node.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Return the Vivado IPI Tcl commands that instantiate this node.

<a id="finn.custom_op.fpgadataflow.rtl.requant_rtl.Requant_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: GraphProto) -> None
```

Execute the node, using RTL simulation if exec_mode is rtlsim.

<a id="finn.custom_op.fpgadataflow.rtl.reshape_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.reshape\_rtl

RTL backend implementation of the Reshape operator.

<a id="finn.custom_op.fpgadataflow.rtl.reshape_rtl.Reshape_rtl"></a>

## Reshape\_rtl Objects

```python
@register_custom_op
class Reshape_rtl(Reshape, RTLBackend)
```

RTL backend implementation of the Reshape operator.

Implements an AXI pass-through via the data-width converter, which reduces
to a no-op for identical input and output stream widths.

<a id="finn.custom_op.fpgadataflow.rtl.reshape_rtl.Reshape_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return custom node attributes with their types and default values.

<a id="finn.custom_op.fpgadataflow.rtl.reshape_rtl.Reshape_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: GraphProto) -> None
```

Execute reshape operation (RTL simulation or Python fallback).

<a id="finn.custom_op.fpgadataflow.rtl.reshape_rtl.Reshape_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model: ModelWrapper, fpgapart: str, clk: float) -> None
```

Generate HDL code by filling in the verilog template.

<a id="finn.custom_op.fpgadataflow.rtl.reshape_rtl.Reshape_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False) -> list[str]
```

Return list of RTL files required for this custom operation.

**Arguments**:

- `abspath` - Whether to return absolute paths (default: False).
  

**Returns**:

  List of paths pointing to required RTL files.
  

**Raises**:

- `FINNInternalError` - If ``code_gen_dir_ipgen`` or ``gen_top_module``
  attributes are invalid.

<a id="finn.custom_op.fpgadataflow.rtl.reshape_rtl.Reshape_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Construct and return the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.selecttoken\_rtl

RTL backend implementation of the SelectToken layer.

<a id="finn.custom_op.fpgadataflow.rtl.selecttoken_rtl.SelectToken_rtl"></a>

## SelectToken\_rtl Objects

```python
@register_custom_op
class SelectToken_rtl(SelectToken, Crop_rtl)
```

RTL SelectToken implemented by the shared Crop core.

<a id="finn.custom_op.fpgadataflow.rtl.selecttoken_rtl.SelectToken_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return node attribute types, combining SelectToken and Crop_rtl attributes.

<a id="finn.custom_op.fpgadataflow.rtl.selecttoken_rtl.SelectToken_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the node via Python (cppsim) or rtlsim depending on exec_mode.

<a id="finn.custom_op.fpgadataflow.rtl.da_codegen"></a>

---

## finn.custom\_op.fpgadataflow.rtl.streamingdatawidthconverter\_rtl

RTL backend implementation of the streaming data-width converter.

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl.StreamingDataWidthConverter_rtl"></a>

## StreamingDataWidthConverter\_rtl Objects

```python
@register_custom_op
class StreamingDataWidthConverter_rtl(StreamingDataWidthConverter, RTLBackend)
```

Corresponds to the finn-rtllib data-width converter module.

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl.StreamingDataWidthConverter_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl.StreamingDataWidthConverter_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Get the attribute types for this node.

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl.StreamingDataWidthConverter_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: GraphProto) -> None
```

Execute the node in the given context and graph for simulation.

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl.StreamingDataWidthConverter_rtl.get_template_values"></a>

#### get\_template\_values

```python
def get_template_values() -> dict[str, str | int]
```

Get the code generation template values for this node.

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl.StreamingDataWidthConverter_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model: ModelWrapper, fpgapart: str, clk: float) -> None
```

Generate the HDL code for this node.

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl.StreamingDataWidthConverter_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False) -> list[str]
```

Get list of RTL files required for this node.

**Arguments**:

- `abspath` - If True, return absolute file paths; otherwise return bare file names.
  

**Returns**:

- `list[str]` - The RTL file paths.

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl.StreamingDataWidthConverter_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Construct and return the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.streamingfifo\_rtl

RTL backend implementation of the streaming FIFO.

This module provides an RTL-based implementation of streaming FIFOs for buffering
data between layers, backed by the shared ``finn-rtllib/fifo/hdl/fifo.sv`` module
(or the ``fifo_gauge`` behavioral model under ``FINN_SIMULATION``), as well as the
"virtual" FIFO gauge used for live (on-FPGA) FIFO sizing.

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl"></a>

## StreamingFIFO\_rtl Objects

```python
@register_custom_op
class StreamingFIFO_rtl(StreamingFIFO, RTLBackend)
```

RTL implementation of a streaming FIFO for data buffering.

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize the RTL streaming FIFO.

**Arguments**:

- `onnx_node` - ONNX node to wrap.
- `**kwargs` - Additional arguments passed to the parent class.

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types, adding ``impl_style`` and ``fifo_id``.

``impl_style`` chooses between the RTL FIFO and the virtual FIFO gauge used for
live FIFO sizing.

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl.impl_style"></a>

#### impl\_style

```python
@property
def impl_style() -> str
```

Get the implementation style (rtl/virtual).

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names(
) -> dict[str, list[tuple[str, int]] | list[str]]
```

Return the Verilog top-module interface names for this node.

Includes the ring-bus config ports for virtual FIFOs and the optional maxcount
output for depth monitoring.

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl.is_sim_fifo_gauge"></a>

#### is\_sim\_fifo\_gauge

```python
def is_sim_fifo_gauge() -> bool
```

Return whether this FIFO uses the simulation-gauge implementation.

RTL FIFOs with depth monitoring enabled use the ``fifo_gauge`` behavioral model
(infinite queue) for simulation.

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model: ModelWrapper, fpgapart: str, clk: float) -> None
```

Generate HDL code from templates for this node.

**Arguments**:

- `model` - ONNX model wrapper.
- `fpgapart` - Target FPGA part number.
- `clk` - Target clock period in ns.

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Generate the TCL commands for instantiating this IP in Vivado IPI.

**Returns**:

- `list[str]` - TCL commands for IP instantiation.
  

**Raises**:

- `FINNUserError` - If impl_style is neither rtl nor virtual.

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False) -> list[str]
```

Get the list of RTL files required for this node.

For impl_style=rtl this is the per-node wrapper written by generate_hdl() plus the
shared FIFO sources (referenced in place so that the flat elaboration namespace only
ever sees one declaration of module fifo).

**Arguments**:

- `abspath` - If True, return absolute file paths; otherwise return bare file names.
  

**Returns**:

- `list[str]` - The RTL file paths.

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl.prepare_rtlsim"></a>

#### prepare\_rtlsim

```python
def prepare_rtlsim(behav: bool = False) -> None
```

Prepare this node for RTL simulation.

**Arguments**:

- `behav` - Passed through to RTLBackend.prepare_rtlsim().
  

**Raises**:

- `NotImplementedError` - If impl_style is 'virtual' (not supported for simulation).

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl.StreamingFIFO_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: GraphProto) -> None
```

Execute this FIFO node.

A FIFO only passes data through, so it is never simulated on its own: the
passthrough is pinned ahead of RTLBackend's rtlsim implementation.

**Arguments**:

- `context` - Dictionary mapping tensor names to numpy arrays.
- `graph` - ONNX graph containing this node.

<a id="finn.custom_op.fpgadataflow.rtl.hwwhere_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.thresholding\_rtl

RTL implementation of thresholding activation.

This module provides an RTL-based implementation of thresholding activations
for quantization and activation functions in FPGA dataflow architectures.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl"></a>

## Thresholding\_rtl Objects

```python
@register_custom_op
class Thresholding_rtl(Thresholding, RTLBackend)
```

Class that corresponds to finn-rtllib 'thresholding' function.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize the RTL thresholding activation node.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return the dictionary of attribute names and their types for this node.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.get_pe_mem_geometries"></a>

#### get\_pe\_mem\_geometries

```python
def get_pe_mem_geometries() -> list[tuple[int, float]]
```

Return a list of (bitwidth, depth) for PE memory configurations.

Used in resource estimation: for each bitwidth, the depth is the number
of thresholds that can be stored in a single memory block.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.get_memory_estimate"></a>

#### get\_memory\_estimate

```python
def get_memory_estimate() -> dict[str, int]
```

Return the memory estimate for this node.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart: str) -> int
```

Return the number of BRAMs required for this node.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart: str) -> int
```

Return the number of URAMs required for this node.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart: str) -> int
```

Return the number of LUTs required for this node.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.bram_efficiency_estimation"></a>

#### bram\_efficiency\_estimation

```python
def bram_efficiency_estimation(fpgapart: str) -> float
```

Return BRAM parameter storage efficiency for this node.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation(fpgapart: str) -> float
```

Return URAM parameter storage efficiency for this node.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.get_all_meminit_filenames"></a>

#### get\_all\_meminit\_filenames

```python
def get_all_meminit_filenames(abspath: bool = False) -> list[str]
```

Return a list of all .dat memory initializer files used for this node.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.prepare_codegen_rtl_values"></a>

#### prepare\_codegen\_rtl\_values

```python
def prepare_codegen_rtl_values(model: ModelWrapper) -> dict[str, list[str]]
```

Produce dictionary values to replace their key value(s) in the RTL templates.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False) -> list[str]
```

Thresholding binary search RTL file list.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model: ModelWrapper, fpgapart: str, clk: float) -> None
```

Prepare HDL files from templates for synthesis.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute this thresholding node via C++ or RTL simulation.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Construct the TCL commands for node instantiation as an RTL block.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names(
) -> dict[str, list[tuple[str, int]] | list[str]]
```

Get Verilog top module interface names for this node.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.generate_params"></a>

#### generate\_params

```python
def generate_params(model: ModelWrapper,
                    path: str | Path,
                    fpgapart: str | None = None) -> None
```

Generate threshold parameter files for RTL implementation.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.make_weight_file"></a>

#### make\_weight\_file

```python
def make_weight_file(weights: np.ndarray, weight_file_mode: str,
                     weight_file_name: str) -> None
```

Produce a file containing the given thresholds in the appropriate format.

This file can be used for either synthesis or run-time reconfig of weights.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model: ModelWrapper,
                              datatype_only: bool = False) -> BaseDataType
```

Minimize threshold datatype, with RTL-specific adjustments.

The RTL implementation saturates inputs to the threshold datatype range
when the threshold datatype is narrower than the input datatype. To ensure
correct comparisons at saturation boundaries, the threshold datatype must
be able to represent [min_threshold - 1 : max_threshold].

**Arguments**:

- `model` - The model containing this node and its threshold initializer.
- `datatype_only` - If True, skip value-based minimization. See base class.
  

**Returns**:

  The (possibly widened) threshold datatype.

<a id="finn.custom_op.fpgadataflow.rtl.removedatapath_rtl"></a>

---

## finn.custom\_op.fpgadataflow.rtl.vectorvectoractivation\_rtl

RTL implementation of Vector-Vector Activation Unit (VVAU).

This module provides an RTL-based implementation of the Vector-Vector Activation
Unit for DSP-based computation of quantized neural network activations in FPGA
dataflow architectures.

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl"></a>

## VVAU\_rtl Objects

```python
@register_custom_op
class VVAU_rtl(VVAU, RTLBackend)
```

RTL implementation of Vector-Vector Activation Unit.

Implements DSP-based activation functions using vector-vector
multiply-accumulate operations for efficient FPGA execution.

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize the RTL Vector-Vector Activation Unit node.

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return the dictionary of attribute names and their types for this node.

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: GraphProto) -> None
```

Execute this VVAU node via C++ or RTL simulation.

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart: str) -> Literal[0]
```

Estimate LUT utilization (always 0 for VVAU as it uses DSPs).

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl.dsp_estimation"></a>

#### dsp\_estimation

```python
def dsp_estimation(fpgapart: str) -> int
```

Estimate DSP utilization for this VVAU node (PE * ceil(SIMD / 3)).

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl.instantiate_ip"></a>

#### instantiate\_ip

```python
def instantiate_ip(cmd: list[str]) -> None
```

Add RTL IP instantiation commands to the Vivado script.

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model: ModelWrapper, fpgapart: str, clk: float) -> None
```

Generate HDL code for this VVAU node.

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl.prepare_codegen_default"></a>

#### prepare\_codegen\_default

```python
def prepare_codegen_default(fpgapart: str,
                            clk: float) -> tuple[str, dict[str, list[str]]]
```

Prepare the default code generation dictionary for HDL templates.

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath: bool = False) -> list[str]
```

Get the list of RTL files needed for this VVAU node.

<a id="finn.custom_op.fpgadataflow.rtl.vectorvectoractivation_rtl.VVAU_rtl.get_verilog_paths"></a>

#### get\_verilog\_paths

```python
def get_verilog_paths() -> list[str]
```

Get the list of Verilog paths required for this node.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl"></a>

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
def get_nodeattr_types() -> NodeAttrTypes
```

Return 4-tuple (dtype, required, default_val, allowed_values) for attribute
with name. allowed_values will be None if not specified.

**Returns**:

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

<a id="finn.custom_op.fpgadataflow.input_dilation"></a>

---

## finn.custom\_op.fpgadataflow.selecttoken

Hardware abstraction layer for selecting one token from a token sequence.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken"></a>

## SelectToken Objects

```python
@register_custom_op
class SelectToken(HWCustomOp)
```

Select one token vector from a sequence of token vectors.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return node attribute types, adding token, channel,
index, SIMD and datatype attributes.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.num_tokens"></a>

#### num\_tokens

```python
@property
def num_tokens() -> int
```

Get the number of tokens in the input sequence.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.num_channels"></a>

#### num\_channels

```python
@property
def num_channels() -> int
```

Get the number of channels per token.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.token_index"></a>

#### token\_index

```python
@property
def token_index() -> int
```

Get the index of the selected token as given (may be negative).

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.simd"></a>

#### simd

```python
@property
def simd() -> int
```

Get the SIMD parallelism.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the unfolded input shape (1, NumTokens, NumChannels).

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded input shape.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the unfolded output shape (1, NumChannels).

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded output shape.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model: ModelWrapper) -> NodeProto
```

Check the input shape and return a constant-shape op for the output.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer and set the input and output datatypes from the model tensors.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return the FINN DataType of the input.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return the FINN DataType of the output (defaults to the input datatype).

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return the width of the input stream in bits.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return the width of the output stream in bits.

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return the expected cycle count (one per input stream word).

<a id="finn.custom_op.fpgadataflow.selecttoken.SelectToken.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the node in Python by slicing the selected token from the sequence.

<a id="finn.custom_op.fpgadataflow.reshape"></a>

---

## finn.custom\_op.fpgadataflow.shuffle

Generic transpose (shuffle) hardware custom operator.

Later lowered into ``InnerShuffle`` / ``OuterShuffle`` stages by
``transpose_decomposition``.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle"></a>

## Shuffle Objects

```python
@register_custom_op
class Shuffle(HWCustomOp)
```

Abstraction layer for a generic transpose (rearrange + transpose).

This operator is later transformed into ``InnerShuffle`` and
``OuterShuffle`` operations.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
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

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.dtype"></a>

#### dtype

```python
@property
def dtype() -> BaseDataType
```

Get the element data type.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.simd"></a>

#### simd

```python
@property
def simd() -> int
```

Get the SIMD parallelism.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.transpose_in_shape"></a>

#### transpose\_in\_shape

```python
@property
def transpose_in_shape() -> list[int]
```

Get the pre-transpose (reshaped) input shape.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.perm"></a>

#### perm

```python
@property
def perm() -> list[int]
```

Get the axis permutation applied by the transpose.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> list[int]
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> list[int]
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return input datatype.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list[str]
```

Verify node.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return output datatype.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.shuffle.Shuffle.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Estimate cycles by decomposing into Inner/OuterShuffle stages.

Decomposes the transpose into a sequence of hardware-constrained
operations (inner_shuffle / outer_shuffle), creates temporary nodes
for each stage, and returns the MAX of their cycle estimates
(stages are pipelined, so throughput is limited by the slowest).

<a id="finn.custom_op.fpgadataflow.duplicatestreams"></a>

---

## finn.custom\_op.fpgadataflow.split

Streaming channel-split hardware custom operator (splits along the last axis).

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit"></a>

## StreamingSplit Objects

```python
@register_custom_op
class StreamingSplit(HWCustomOp)
```

Abstraction layer for HW implementation of Split.

Only supports splitting along the last (channel) axis.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.simd"></a>

#### simd

```python
@property
def simd() -> int
```

Get the SIMD parallelism.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.channels_per_stream"></a>

#### channels\_per\_stream

```python
@property
def channels_per_stream() -> list[int]
```

Get the element count of each output stream.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.num_input_vectors"></a>

#### num\_input\_vectors

```python
@property
def num_input_vectors() -> list[int]
```

Get the number of input vectors along the non-split axes.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_n_outputs"></a>

#### get\_n\_outputs

```python
def get_n_outputs() -> int
```

Return the number of output streams.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_total_elems"></a>

#### get\_total\_elems

```python
def get_total_elems() -> int
```

Return the total element count of the (unsplit) input channel axis.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model: ModelWrapper) -> NodeProto
```

Create shape compatible op.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list[str]
```

Verify node.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return input datatype.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return output datatype (all outputs share the input datatype).

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values() -> dict[str, int]
```

Return the number of words each output stream produces, one entry per stream.

This counts all ``numInputVectors`` dimensions, including a leading one
that is not 1, times the number of folds of the respective output.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.split.StreamingSplit.get_instream_width_padded"></a>

#### get\_instream\_width\_padded

```python
def get_instream_width_padded(ind: int = 0) -> int
```

Return instream width padded.

<a id="finn.custom_op.fpgadataflow.inner_shuffle"></a>

---

## finn.custom\_op.fpgadataflow.squeeze

Squeeze hardware custom operator (ONNX ``Squeeze``, folding-aware passthrough).

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze"></a>

## Squeeze Objects

```python
@register_custom_op
class Squeeze(HWCustomOp)
```

Hardware custom operator for the Squeeze operation.

Removes single-dimension entries from the shape of a tensor.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize the Squeeze operator from an ONNX node.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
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
def inp_shape() -> list[int]
```

Return the input shape.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.out_shape"></a>

#### out\_shape

```python
@property
def out_shape() -> list[int]
```

Return the output shape.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.pe"></a>

#### pe

```python
@property
def pe() -> int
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
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the squeeze operation (Python fallback).

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list[str]
```

Verify the node attributes, inputs and outputs.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return the datatype of the input at the given index.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return the datatype of the output at the given index.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...] | list[int]
```

Return the unfolded input shape at the given index.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> list[int]
```

Return the unfolded output shape at the given index.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded input shape at the given index.

Applies PE-based folding to the last dimension.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded output shape at the given index.

Applies PE-based folding to the last dimension.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return the width of the input stream in bits at the given index.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return the width of the output stream in bits at the given index.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values() -> int
```

Return the number of expected output values from the operator.

<a id="finn.custom_op.fpgadataflow.squeeze.Squeeze.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return the expected number of cycles for the squeeze operation.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation"></a>

---

## finn.custom\_op.fpgadataflow.streamingdataflowpartition

Container node grouping a partitioned FINN-ONNX dataflow sub-model.

<a id="finn.custom_op.fpgadataflow.streamingdataflowpartition.StreamingDataflowPartition"></a>

## StreamingDataflowPartition Objects

```python
@register_custom_op
class StreamingDataflowPartition(CustomOp)
```

Meta/container node for a group of fpgadataflow nodes.

The grouped nodes have been separated out into a FINN-ONNX model of their
own. This node is a placeholder only - it does not produce any HLS or
bitfile by itself.

<a id="finn.custom_op.fpgadataflow.streamingdataflowpartition.StreamingDataflowPartition.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.streamingdataflowpartition.StreamingDataflowPartition.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model: ModelWrapper) -> NodeProto
```

Not supported - StreamingDataflowPartition is a container node.

<a id="finn.custom_op.fpgadataflow.streamingdataflowpartition.StreamingDataflowPartition.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Not supported - StreamingDataflowPartition is a container node.

<a id="finn.custom_op.fpgadataflow.streamingdataflowpartition.StreamingDataflowPartition.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node by running the referenced partition sub-model.

<a id="finn.custom_op.fpgadataflow.streamingdataflowpartition.StreamingDataflowPartition.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list[str]
```

Verify node.

Note: the qonnx ``CustomOp.verify_node`` base is annotated ``-> None`` but
the FINN verification passes expect a list of messages.

<a id="finn.custom_op.fpgadataflow.layernorm"></a>

---

## finn.custom\_op.fpgadataflow.streamingdatawidthconverter

Module for streamingdatawidthconverter.

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter"></a>

## StreamingDataWidthConverter Objects

```python
@register_custom_op
class StreamingDataWidthConverter(HWCustomOp)
```

Abstraction layer for HW implementation of StreamingDataWidthConverter.

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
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
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded input shape.

The folded input shape is the input tensor shape with the last axis split into
(words, elements per input word).

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter.StreamingDataWidthConverter.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded output shape.

The folded output shape is the output tensor shape with the last axis split into
(words, elements per output word).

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

<a id="finn.custom_op.fpgadataflow.unsqueeze"></a>

---

## finn.custom\_op.fpgadataflow.streamingfifo

Streaming FIFO hardware custom operator (inter-layer buffering).

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO"></a>

## StreamingFIFO Objects

```python
@register_custom_op
class StreamingFIFO(HWCustomOp)
```

Hardware abstraction layer for a streaming FIFO buffering data between layers.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return node attribute types for depth, shapes, datatype and storage style.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.depth"></a>

#### depth

```python
@property
def depth() -> int
```

Get the configured FIFO depth.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.folded_shape"></a>

#### folded\_shape

```python
@property
def folded_shape() -> list[int]
```

Get the folded input/output shape.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.normal_shape"></a>

#### normal\_shape

```python
@property
def normal_shape() -> list[int]
```

Get the normal (unfolded) input/output shape.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.dtype"></a>

#### dtype

```python
@property
def dtype() -> BaseDataType
```

Get the element data type.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.ram_style"></a>

#### ram\_style

```python
@property
def ram_style() -> str
```

Get the requested storage style (see get_ram_style() for the built one).

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.depth_monitor"></a>

#### depth\_monitor

```python
@property
def depth_monitor() -> int
```

Get whether the maxcount occupancy output is exposed (0/1).

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.resolve_ram_style"></a>

#### resolve\_ram\_style

```python
def resolve_ram_style() -> str
```

Predict which of srl/distributed/block/ultra fifo.sv will elaborate.

generate_hdl() forwards ram_style to the RTL untouched, so this decides
nothing: it reproduces the RAM_STYLE_EFF ladder so that resource estimation,
the build report and the folding config describe what actually gets built.
The ladder is a function of depth, width and the request alone, so unlike the
estimators this needs no fpgapart.

**Returns**:

- `str` - The storage style fifo.sv will build (srl, distributed, block or ultra).

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer and set the datatype from the input tensor and propagate it to the output.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> list[int]
```

Return the unfolded input shape.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> list[int]
```

Return the unfolded output shape (same as input).

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> list[int]
```

Return the folded input shape.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> list[int]
```

Return the folded output shape (same as input).

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return the width of the input stream in bits.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return the width of the output stream in bits.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return the FINN DataType of the input.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return the FINN DataType of the output.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the node in Python by passing the input through unchanged.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_ram_style"></a>

#### get\_ram\_style

```python
def get_ram_style() -> str
```

Return the storage style this FIFO is built with.

Derived on demand rather than stored: the style depends only on attributes this
node already carries, so recomputing cannot go stale the way a recorded value
would when set_fifo_depths changes the depth.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.get_fifo_cost"></a>

#### get\_fifo\_cost

```python
def get_fifo_cost(fpgapart: str) -> "FifoCost"
```

Return the FifoCost of this node as fifo.sv implements it.

Needs the fpgapart because BRAM/URAM aspects differ on Versal.

**Arguments**:

- `fpgapart` - The target FPGA part.
  

**Returns**:

- `FifoCost` - The estimated (bram, uram, lut) cost.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart: str) -> int
```

Calculate resource estimation for BRAM.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart: str) -> int
```

Calculate resource estimation for URAM.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation(fpgapart: str) -> int
```

Calculate resource estimation for LUTs.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.bram_efficiency_estimation"></a>

#### bram\_efficiency\_estimation

```python
def bram_efficiency_estimation(fpgapart: str) -> float
```

Return the fraction of estimated BRAM capacity actually used by the FIFO.

<a id="finn.custom_op.fpgadataflow.streamingfifo.StreamingFIFO.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation(fpgapart: str) -> float
```

Return the fraction of estimated URAM capacity actually used by the FIFO.

<a id="finn.custom_op.fpgadataflow.streamingdatawidthconverter"></a>

---

## finn.custom\_op.fpgadataflow.thresholding

Multi-threshold activation hardware custom operator.

The thresholding operation compares input values against a set of thresholds to
produce quantized outputs.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding"></a>

## Thresholding Objects

```python
@register_custom_op
class Thresholding(HWCustomOp)
```

Abstraction layer for HW implementation of Thresholding.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize the Thresholding node.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return a dictionary of attribute names and their types for this node.

The dictionary describes node attributes including parallelization (PE),
number of channels, data types, and runtime configuration options.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.pe"></a>

#### pe

```python
@property
def pe() -> int
```

Return the configured parallelism (channels thresholded per cycle).

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.num_channels"></a>

#### num\_channels

```python
@property
def num_channels() -> int
```

Return the number of channels.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.num_steps"></a>

#### num\_steps

```python
@property
def num_steps() -> int
```

Return the number of threshold steps.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.act_val"></a>

#### act\_val

```python
@property
def act_val() -> int
```

Return the thresholding accumulator initialization value.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer and set the data types for node inputs and outputs.

Updates the ``inputDataType`` attribute based on the model's tensor datatype
and sets the output tensor datatype based on the ``outputDataType`` attribute.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list[str]
```

Verify that the node is configured correctly.

Checks that the backend attribute is set to ``fpgadataflow`` and that
all necessary attributes exist.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model: ModelWrapper,
                              datatype_only: bool = False) -> BaseDataType
```

Minimize threshold datatype bitwidth based on actual threshold values.

This function should not round or clip the threshold values; that is done
in RoundAndClipThresholds.

**Arguments**:

- `model` - The model containing this node and its threshold initializer.
- `datatype_only` - If True, skip value-based minimization.
  

**Returns**:

  The (possibly minimized) threshold datatype.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return the width of the input stream in bits.

``ind`` is the input index (0 for data input, 1 for threshold/weight input).

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return the width of the output stream in bits.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded input shape for hardware implementation.

The folded shape accounts for parallelization (PE) and temporal memory
(TMEM) organization used in the hardware accelerator.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded output shape for hardware implementation.

Same shape as the folded input shape.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the normal (unfolded) input shape.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the normal (unfolded) output shape.

Same shape as the normal input shape.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return the expected number of execution cycles.

Calculated as: Channels/PE * batch size * feature map dimensions.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_hw_compatible_threshold_tensor"></a>

#### get\_hw\_compatible\_threshold\_tensor

```python
def get_hw_compatible_threshold_tensor(
        orig_thres_matrix: np.ndarray) -> np.ndarray
```

Convert the original numpy threshold matrix into hlslib-compatible form.

The steps performed are:
* ensure MH % PE == 0
* for unsigned inputs, ensure thresholds are positive
* interleave rows between PEs
* reshape into (PE, TMEM, n_thres_steps) and return

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the thresholding operation.

Performs multi-threshold comparison on input values using the threshold
tensor along the last (channel) axis and applies output bias
(ActVal) if configured. Converts output to bipolar format if the output
data type is BIPOLAR.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.calc_tmem"></a>

#### calc\_tmem

```python
def calc_tmem() -> int
```

Calculate and return TMEM.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names(
) -> dict[str, list[tuple[str, int]] | list[str]]
```

Return the signal names for the Verilog top module.

<a id="finn.custom_op.fpgadataflow.squeeze"></a>

---

## finn.custom\_op.fpgadataflow.unsqueeze

Unsqueeze hardware custom operator (ONNX ``Unsqueeze``, folding-aware passthrough).

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze"></a>

## Unsqueeze Objects

```python
@register_custom_op
class Unsqueeze(HWCustomOp)
```

Hardware custom operator for the Unsqueeze operation.

Inserts single-dimension entries into the shape of a tensor.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize the Unsqueeze operator from an ONNX node.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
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
def inp_shape() -> list[int]
```

Return the input shape.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.out_shape"></a>

#### out\_shape

```python
@property
def out_shape() -> list[int]
```

Return the output shape.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.pe"></a>

#### pe

```python
@property
def pe() -> int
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
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the unsqueeze operation (Python fallback).

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list[str]
```

Verify the node attributes, inputs and outputs.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return the datatype of the input at the given index.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return the datatype of the output at the given index.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...] | list[int]
```

Return the unfolded input shape at the given index.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> list[int]
```

Return the unfolded output shape at the given index.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded input shape at the given index.

Applies PE-based folding to the last dimension.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded output shape at the given index.

Applies PE-based folding to the last dimension.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return the width of the input stream in bits at the given index.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return the width of the output stream in bits at the given index.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values() -> int
```

Return the number of expected output values from the operator.

<a id="finn.custom_op.fpgadataflow.unsqueeze.Unsqueeze.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return the expected number of cycles for the unsqueeze operation.

<a id="finn.custom_op.fpgadataflow.split"></a>

---

## finn.custom\_op.fpgadataflow.upsampler

Nearest-neighbour upsampling hardware custom operator.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour"></a>

## UpsampleNearestNeighbour Objects

```python
@register_custom_op
class UpsampleNearestNeighbour(HWCustomOp)
```

Abstraction layer for HW implementation of UpsampleNearestNeighbour.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize instance.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Return nodeattr types.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.simd"></a>

#### simd

```python
@property
def simd() -> int
```

Get the SIMD parallelism.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.num_channels"></a>

#### num\_channels

```python
@property
def num_channels() -> int
```

Get the number of input feature map channels.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.hi"></a>

#### hi

```python
@property
def hi() -> int
```

Get the input feature map height.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.wi"></a>

#### wi

```python
@property
def wi() -> int
```

Get the input feature map width.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.ho"></a>

#### ho

```python
@property
def ho() -> int
```

Get the output feature map height.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.wo"></a>

#### wo

```python
@property
def wo() -> int
```

Get the output feature map width.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.batch_size"></a>

#### batch\_size

```python
@property
def batch_size() -> int
```

Get the batch size.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Return exp cycles.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal input shape.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return normal output shape.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded input shape.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return folded output shape.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer node datatype.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of output (same as input datatype).

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return instream width.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return outstream width.

<a id="finn.custom_op.fpgadataflow.upsampler.UpsampleNearestNeighbour.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute node.

<a id="finn.custom_op.fpgadataflow.requant"></a>

---

## finn.custom\_op.fpgadataflow.vectorvectoractivation

Vector-Vector Activation Unit (VVAU) implementation for FPGA dataflow.

This module contains the VVAU class which provides hardware abstraction for
vector-vector activation layers in FPGA implementations. The VVAU performs
convolutional operations with thresholding activation functions.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU"></a>

## VVAU Objects

```python
@register_custom_op
class VVAU(MemStreamOp)
```

Abstraction layer for HW implementation of VectorVectorActivation layers.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.__init__"></a>

#### \_\_init\_\_

```python
def __init__(onnx_node: NodeProto, **kwargs: int) -> None
```

Initialize the VVAU (Vector-Vector Activation Unit) instance.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_nodeattr_types"></a>

#### get\_nodeattr\_types

```python
def get_nodeattr_types() -> NodeAttrTypes
```

Get the dictionary of node attribute types for VVAU.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.pe"></a>

#### pe

```python
@property
def pe() -> int
```

Get the PE (output-channel) parallelism.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.simd"></a>

#### simd

```python
@property
def simd() -> int
```

Get the SIMD (kernel) parallelism.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.channels"></a>

#### channels

```python
@property
def channels() -> int
```

Get the number of channels.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.dim"></a>

#### dim

```python
@property
def dim() -> list[int]
```

Get the feature map dimensions [H, W].

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.kernel"></a>

#### kernel

```python
@property
def kernel() -> list[int]
```

Get the kernel dimensions [H, W].

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.res_type"></a>

#### res\_type

```python
@property
def res_type() -> str
```

Get the requested multiplier resource type (auto/lut/dsp).

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.act_val"></a>

#### act\_val

```python
@property
def act_val() -> int
```

Get the activation bias applied by the thresholding step.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.mem_mode"></a>

#### mem\_mode

```python
@property
def mem_mode() -> str
```

Get the weight memory mode (internal_embedded/internal_decoupled/external).

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.ram_style"></a>

#### ram\_style

```python
@property
def ram_style() -> str
```

Get the FPGA resource type for the weight memory.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.no_activation"></a>

#### no\_activation

```python
@property
def no_activation() -> int
```

Get whether the node runs without thresholding (0/1).

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.binary_xnor_mode"></a>

#### binary\_xnor\_mode

```python
@property
def binary_xnor_mode() -> int
```

Get whether xnor-popcount (bipolar) mode is enabled (0/1).

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.runtime_writeable_weights"></a>

#### runtime\_writeable\_weights

```python
@property
def runtime_writeable_weights() -> int
```

Get whether weights are writeable at runtime via AXI-lite (0/1).

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.instantiate_ip"></a>

#### instantiate\_ip

```python
def instantiate_ip(cmd: list[str]) -> None
```

Append the backend-specific IP instantiation TCL to ``cmd``.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the VVAU node operation.

Performs the vector-vector activation computation including matrix
multiplication and optional thresholding activation.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: ModelWrapper) -> None
```

Infer and set the node's data types based on the model.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_accumulator_datatype"></a>

#### get\_accumulator\_datatype

```python
def get_accumulator_datatype() -> BaseDataType
```

Return FINN DataType of accumulator.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind: int = 0) -> BaseDataType
```

Return FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_instream_width"></a>

#### get\_instream\_width

```python
def get_instream_width(ind: int = 0) -> int
```

Return the input stream width in bits for the specified input.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_outstream_width"></a>

#### get\_outstream\_width

```python
def get_outstream_width(ind: int = 0) -> int
```

Return the output stream width in bits.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.check_folding"></a>

#### check\_folding

```python
def check_folding() -> None
```

Check the folding: SIMD must divide the kernel size (k_h * k_w) and PE must
divide Channels.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
def get_folded_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded input shape for hardware implementation.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
def get_folded_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the folded output shape for hardware implementation.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
def get_normal_input_shape(ind: int = 0) -> tuple[int, ...]
```

Return the normal (unfolded) input shape.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
def get_normal_output_shape(ind: int = 0) -> tuple[int, ...]
```

Return the normal (unfolded) output shape.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.calc_wmem"></a>

#### calc\_wmem

```python
def calc_wmem() -> int
```

Calculate and return WMEM.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.memstream_depth"></a>

#### memstream\_depth

```python
def memstream_depth() -> int
```

Return the weight words of one set (WMEM).

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.calc_tmem"></a>

#### calc\_tmem

```python
def calc_tmem() -> int
```

Calculate and return TMEM.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation(fpgapart: str) -> int
```

Estimate UltraRAM (URAM) usage for this layer.

**Arguments**:

- `fpgapart` - Target FPGA part string.
  

**Returns**:

  Number of URAMs required.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation(fpgapart: str) -> int
```

Calculate resource estimation for BRAM.

**Arguments**:

- `fpgapart` - Target FPGA part string.
  

**Returns**:

  Number of BRAM_18K blocks required.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.bram_efficiency_estimation"></a>

#### bram\_efficiency\_estimation

```python
def bram_efficiency_estimation(fpgapart: str) -> float
```

Estimate BRAM efficiency (utilization) for this layer.

**Arguments**:

- `fpgapart` - Target FPGA part string.
  

**Returns**:

  BRAM efficiency ratio (actual usage / allocated capacity).

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation(fpgapart: str) -> float
```

Estimate URAM efficiency: parameter storage needed / allocated URAM storage.

**Arguments**:

- `fpgapart` - Target FPGA part string.
  

**Returns**:

  URAM efficiency ratio (actual usage / allocated capacity).

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles() -> int
```

Get the expected number of execution cycles for this layer.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.minimize_accumulator_width"></a>

#### minimize\_accumulator\_width

```python
def minimize_accumulator_width(model: ModelWrapper,
                               datatype_only: bool = False) -> BaseDataType
```

Minimize the accumulator bit width.

The width is derived from the weight values, input data types, and the
size of the dot product.

**Arguments**:

- `model` - The model containing this node.
- `datatype_only` - If True, use worst-case datatype bounds instead of actual
  weight values.
  

**Returns**:

  The (possibly narrowed) accumulator datatype.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model: ModelWrapper,
                              datatype_only: bool = False) -> BaseDataType
```

Minimize the bit width based on the values of the weights.

**Arguments**:

- `model` - The model containing this node.
- `datatype_only` - If True, skip value-based minimization.
  

**Returns**:

  The (possibly narrowed) weight datatype.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_hw_compatible_threshold_tensor"></a>

#### get\_hw\_compatible\_threshold\_tensor

```python
def get_hw_compatible_threshold_tensor(
        orig_thres_matrix: np.ndarray) -> np.ndarray
```

Convert the original numpy threshold matrix into hlslib-compatible form.

The steps performed are:
* ensure MH % PE == 0
* for bipolar weights&inputs, ensure thresholds are positive
* interleave rows between PEs
* reshape into (PE, TMEM, n_thres_steps) and return

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_hw_compatible_weight_tensor"></a>

#### get\_hw\_compatible\_weight\_tensor

```python
def get_hw_compatible_weight_tensor(
        orig_weight_matrix: np.ndarray) -> np.ndarray
```

Convert weight matrix to hardware-compatible format.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.make_weight_file"></a>

#### make\_weight\_file

```python
def make_weight_file(weights: np.ndarray, weight_file_mode: str,
                     weight_file_name: str) -> None
```

Produce a file containing the given weights in the appropriate format.

This file can be used for either synthesis or run-time reconfig of
weights. ``weight_file_mode`` is one of ``hls_header``,
``decoupled_npy``, ``decoupled_verilog_dat`` or ``decoupled_runtime``.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.generate_params"></a>

#### generate\_params

```python
def generate_params(model: ModelWrapper,
                    path: str | Path,
                    fpgapart: str | None = None) -> None
```

Generate parameter files for hardware implementation.

**Arguments**:

- `model` - The model containing this node.
- `path` - Directory in which the parameter files are written.
- `fpgapart` - Target FPGA part string (unused, the layout is device-independent).

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_op_and_param_counts"></a>

#### get\_op\_and\_param\_counts

```python
def get_op_and_param_counts() -> dict[str, int]
```

Get operation and parameter counts for this layer.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names(
) -> dict[str, list[tuple[str, int]] | list[str]]
```

Get Verilog top module interface names.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Generate IP integrator (IPI) commands for hardware synthesis.

<a id="finn.custom_op.fpgadataflow.hwwhere"></a>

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

<a id="finn.custom_op.general.pwpolyfunction"></a>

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
def get_nodeattr_types() -> dict[
    str,
    tuple[str, bool, int | float | str | bool | np.ndarray | list]
    | tuple[str, bool, int | float | str | bool | np.ndarray | list, set
            | None],
]
```

Return node attribute types for the function name, K and polynomial degree.

<a id="finn.custom_op.general.pwpolyfunction.PWPolyFunction.make_shape_compatible_op"></a>

#### make\_shape\_compatible\_op

```python
def make_shape_compatible_op(model: "ModelWrapper") -> NodeProto
```

Return a standard op that produces the same output shape.

PWPolyFunction is an element-wise activation, so output shape equals input shape.
Using Identity allows shape inference to work even when input shape is unknown.

<a id="finn.custom_op.general.pwpolyfunction.PWPolyFunction.infer_node_datatype"></a>

#### infer\_node\_datatype

```python
def infer_node_datatype(model: "ModelWrapper") -> None
```

Infer and set output datatype (always FLOAT32).

<a id="finn.custom_op.general.pwpolyfunction.PWPolyFunction.execute_node"></a>

#### execute\_node

```python
def execute_node(context: dict[str, np.ndarray], graph: "GraphProto") -> None
```

Execute the PWPolyF operation using numpy.

<a id="finn.custom_op.general.pwpolyfunction.PWPolyFunction.verify_node"></a>

#### verify\_node

```python
def verify_node() -> list[str]
```

Verify node attributes are valid.

Note: the qonnx ``CustomOp.verify_node`` base is annotated ``-> None`` but
the FINN verification passes expect a list of messages.

**Returns**:

  A list of info messages describing the verification results.

<a id="finn.analysis"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*