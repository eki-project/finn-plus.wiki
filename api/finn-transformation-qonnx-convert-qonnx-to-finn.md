# 📦 finn.transformation.qonnx.convert\_qonnx\_to\_finn

---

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

<a id="finn.transformation.qonnx.infer_quant_avg_pool_2d"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*