# 📦 finn.analysis.verify\_custom\_nodes

---

<a id="finn.analysis.verify_custom_nodes.verify_nodes"></a>

#### verify\_nodes

```python
def verify_nodes(model)
```

Checks if custom ops in graph are correctly built, with all attributes
and inputs. Please note that many FINN CustomOps don't yet implement the
verify_node function required for this analysis pass to work correctly.

Returns {node op_type : info_messages}

* info_messages: is list of strings about the result of the verification.

<a id="finn.analysis"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*