# 📦 finn.transformation.qonnx.infer\_quant\_avg\_pool\_2d

---

<a id="finn.transformation.qonnx.infer_quant_avg_pool_2d.AvgPoolAndTruncToQuantAvgPool"></a>

## AvgPoolAndTruncToQuantAvgPool Objects

```python
class AvgPoolAndTruncToQuantAvgPool(Transformation)
```

Convert a section of nodes of the pattern:
AveragePool -> Mul (scalar) -> Trunc
To the FINN op: QuantAvgPool2d

<a id="finn.transformation.qonnx"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*