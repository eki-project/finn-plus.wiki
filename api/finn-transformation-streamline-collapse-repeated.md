# 📦 finn.transformation.streamline.collapse\_repeated

---

<a id="finn.transformation.streamline.collapse_repeated.CollapseRepeatedOp"></a>

## CollapseRepeatedOp Objects

```python
class CollapseRepeatedOp(Transformation)
```

Collapse repeated consecutive operations with constant parameters into
a single operation. make_collapsed_param_fxn must take two tensors and
return a tensor which gives the equivalent result using a single op.

<a id="finn.transformation.streamline.collapse_repeated.CollapseRepeatedAdd"></a>

## CollapseRepeatedAdd Objects

```python
class CollapseRepeatedAdd(CollapseRepeatedOp)
```

Collapse repeated adder node into a single operation.

<a id="finn.transformation.streamline.collapse_repeated.CollapseRepeatedMul"></a>

## CollapseRepeatedMul Objects

```python
class CollapseRepeatedMul(CollapseRepeatedOp)
```

Collapse repeated multiplier node into a single operation.

<a id="finn.transformation.qonnx.convert_qonnx_to_finn"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*