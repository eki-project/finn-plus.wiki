# 📦 finn.transformation.qonnx.quant\_act\_to\_multithreshold

---

<a id="finn.transformation.qonnx.quant_act_to_multithreshold.default_filter_function_generator"></a>

#### default\_filter\_function\_generator

```python
def default_filter_function_generator(max_multithreshold_bit_width=8)
```

This function generates the default filter function for the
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

<a id="finn.benchmarking.util"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*