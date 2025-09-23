# 📦 finn.transformation.move\_reshape

---

<a id="finn.transformation.move_reshape.RemoveCNVtoFCFlatten"></a>

## RemoveCNVtoFCFlatten Objects

```python
class RemoveCNVtoFCFlatten(Transformation)
```

Removes a flatten node if it is between two fpgadataflow nodes.
For an NHWC-Conv to FC transition, the preceding transpose is absorbed.
The flatten operation can also be implemented by a reshape node.

<a id="finn.transformation"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*