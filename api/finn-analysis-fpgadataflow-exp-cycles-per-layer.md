# 📦 finn.analysis.fpgadataflow.exp\_cycles\_per\_layer

---

<a id="finn.analysis.fpgadataflow.exp_cycles_per_layer.exp_cycles_per_layer"></a>

#### exp\_cycles\_per\_layer

```python
def exp_cycles_per_layer(model)
```

Estimates the number of cycles per sample for dataflow layers in the given model.
Ensure that all nodes have unique names (by calling the GiveUniqueNodeNames
transformation) prior to calling this analysis pass to ensure all nodes are
visible in the results.

Returns {node name : cycle estimation}.

<a id="finn.analysis.verify_custom_nodes"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*