# 📦 finn.transformation.qonnx.qonnx\_activation\_handlers

---

<a id="finn.transformation.qonnx.qonnx_activation_handlers.QuantActBaseHandler"></a>

## QuantActBaseHandler Objects

```python
class QuantActBaseHandler(ABC)
```

Base class for converting quantized activation expressed in the QONNX dialect

to the FINN ONNX dialect.

**Arguments**:

- `model` (`class: `qonnx.core.modelwrapper.ModelWrapper``): The model on which this handler should operate.
- `quant_node`: The Quant node which a given handler should replace.
- `quant_node_index` (``int``): The index of the Quant node in the given model.

<a id="finn.transformation.qonnx.qonnx_activation_handlers.QuantActBaseHandler.__init__"></a>

#### \_\_init\_\_

```python
def __init__(model: ModelWrapper, quant_node, quant_node_index: int)
```

Base class constructor

<a id="finn.transformation.qonnx.qonnx_activation_handlers.QuantActBaseHandler.valid_predecessor_op_types"></a>

#### valid\_predecessor\_op\_types

```python
@classmethod
def valid_predecessor_op_types()
```

Defines which op types the preceding node is allowed to have for
this type of activation.

<a id="finn.transformation.qonnx.qonnx_activation_handlers.QuantActBaseHandler.calculate_node_parameters"></a>

#### calculate\_node\_parameters

```python
def calculate_node_parameters()
```

Calculate all parameters required for replacing the QONNX style activation
with a FINN style one.

<a id="finn.transformation.qonnx.qonnx_activation_handlers.QuantActBaseHandler.replace_quant_node"></a>

#### replace\_quant\_node

```python
def replace_quant_node()
```

Replace the given QONNX style activation with a FINN style one.

<a id="finn.transformation.qonnx.qonnx_activation_handlers.QuantReluHandler"></a>

## QuantReluHandler Objects

```python
class QuantReluHandler(QuantActBaseHandler)
```

Class for converting a quantized relu operation expressed in the QONNX
dialect to the FINN ONNX dialect.

<a id="finn.transformation.qonnx.qonnx_activation_handlers.QuantIdentityHandler"></a>

## QuantIdentityHandler Objects

```python
class QuantIdentityHandler(QuantActBaseHandler)
```

Class for converting a quantized identity operation expressed in the QONNX
dialect to the FINN ONNX dialect.
This handler also takes care of quantized HardTanh activations, because
these are equivalent to quantized identity activations.

<a id="finn.transformation.qonnx.fold_quant_weights"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*