# 📦 finn.transformation.fpgadataflow.convert\_to\_hw\_layers

---

<a id="finn.transformation.fpgadataflow.convert_to_hw_layers.InferConvInpGen"></a>

## InferConvInpGen Objects

```python
class InferConvInpGen(Transformation)
```

Convert Im2Col layers to ConvolutionInputGenerator layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw_layers.InferThresholdingLayer"></a>

## InferThresholdingLayer Objects

```python
class InferThresholdingLayer(Transformation)
```

Convert any MultiThreshold into a standalone thresholding HLS layer.

<a id="finn.transformation.fpgadataflow.convert_to_hw_layers.InferUpsample"></a>

## InferUpsample Objects

```python
class InferUpsample(Transformation)
```

Convert Upsample and Resize nodes to layers to UpsampleNearestNeighbour nodes.

<a id="finn.transformation.fpgadataflow.convert_to_hw_layers.InferAddStreamsLayer"></a>

## InferAddStreamsLayer Objects

```python
class InferAddStreamsLayer(Transformation)
```

Convert any Add into a AddStreams HW layer.

<a id="finn.transformation.fpgadataflow.convert_to_hw_layers.InferDuplicateStreamsLayer"></a>

## InferDuplicateStreamsLayer Objects

```python
class InferDuplicateStreamsLayer(Transformation)
```

Insert a DuplicateStreams HW layer for any tensor with fanout == 2

<a id="finn.transformation.fpgadataflow.convert_to_hw_layers.InferChannelwiseLinearLayer"></a>

## InferChannelwiseLinearLayer Objects

```python
class InferChannelwiseLinearLayer(Transformation)
```

Convert any channel-wise Add/Mul into a HW layer.

<a id="finn.transformation.fpgadataflow.convert_to_hw_layers.InferChannelwiseLinearLayer.get_smallest_possible"></a>

#### get\_smallest\_possible

```python
def get_smallest_possible(vals)
```

Returns smallest (fewest bits) possible DataType that can represent
value. Prefers unsigned integers where possible.

<a id="finn.transformation.fpgadataflow.convert_to_hw_layers.InferLabelSelectLayer"></a>

## InferLabelSelectLayer Objects

```python
class InferLabelSelectLayer(Transformation)
```

Convert any TopK into a LabelSelect HW layer.

<a id="finn.transformation.fpgadataflow.convert_to_hw_layers.InferGlobalAccPoolLayer"></a>

## InferGlobalAccPoolLayer Objects

```python
class InferGlobalAccPoolLayer(Transformation)
```

Convert any GlobalAveragePool into a GlobalAccPool HW layer and a scalar Mul.

<a id="finn.transformation.fpgadataflow.convert_to_hw_layers.InferPool"></a>

## InferPool Objects

```python
class InferPool(Transformation)
```

If kernel_shape > strides, replace Pool layer with  with of Im2col
+ pool(with kernel_shape == strides), plus Transpose layers to keep the original
data layout.

<a id="finn.transformation.fpgadataflow.convert_to_hw_layers.InferLookupLayer"></a>

## InferLookupLayer Objects

```python
class InferLookupLayer(Transformation)
```

Convert Gather nodes with constant op0 into Lookup HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw_layers.InferConcatLayer"></a>

## InferConcatLayer Objects

```python
class InferConcatLayer(Transformation)
```

Convert suitable Concat nodes (operating on last/-1 axis)
into StreamingConcat HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw_layers.InferSplitLayer"></a>

## InferSplitLayer Objects

```python
class InferSplitLayer(Transformation)
```

Convert suitable Split nodes (operating on last/-1 axis)
into StreamingConcat HW layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw_layers.InferStreamingEltwise"></a>

## InferStreamingEltwise Objects

```python
class InferStreamingEltwise(Transformation)
```

Convert eltwise Add, Sub or Sub -> Abs to StreamingEltwise layer
with AddEltwise, SubEltwise or AbsDiffEltwise op.

<a id="finn.transformation.fpgadataflow.convert_to_hw_layers.InferBinaryMatrixVectorActivation"></a>

## InferBinaryMatrixVectorActivation Objects

```python
class InferBinaryMatrixVectorActivation(Transformation)
```

Convert XnorPopcountMatMul layers to
MatrixVectorActivation layers. Any immediately following MultiThreshold
layers will also be absorbed into the MVTU.

<a id="finn.transformation.fpgadataflow.convert_to_hw_layers.InferQuantizedMatrixVectorActivation"></a>

## InferQuantizedMatrixVectorActivation Objects

```python
class InferQuantizedMatrixVectorActivation(Transformation)
```

Convert MatMul layers with quantized inputs and weights to
MatrixVectorActivation layers.

<a id="finn.transformation.fpgadataflow.convert_to_hw_layers.InferVectorVectorActivation"></a>

## InferVectorVectorActivation Objects

```python
class InferVectorVectorActivation(Transformation)
```

Convert MatMul layers with quantized inputs and weights to
VectorVectorActivation layers, if the sparsity annotation
of the weight matrix indicates that the MatMul layer belongs to
a depthwise convolution. Any immediately following MultiThreshold
layers will also be absorbed into the VVAU.

<a id="finn.transformation.move_reshape"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*