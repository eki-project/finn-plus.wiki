# 📦 finn.transformation.streamline.round\_thresholds

---

<a id="finn.transformation.streamline.round_thresholds.RoundAndClipThresholds"></a>

## RoundAndClipThresholds Objects

```python
class RoundAndClipThresholds(Transformation)
```

For MultiThreshold nodes operating on integer inputs, round up
thresholds values to the nearest integer. Additionally, if the input
is unsigned, sets negative thresholds to zero. Type-casts thresholds (back)
to the float32 container type (this is separate from the quantization
annotation). Runs InferDataTypes() afterward to propagate any changes to the
quantization data types.

<a id="finn.transformation.streamline.collapse_repeated"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*