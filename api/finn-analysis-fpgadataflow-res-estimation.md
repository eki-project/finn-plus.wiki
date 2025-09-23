# 📦 finn.analysis.fpgadataflow.res\_estimation

---

<a id="finn.analysis.fpgadataflow.res_estimation.res_estimation"></a>

#### res\_estimation

```python
def res_estimation(model, fpgapart)
```

Estimates the resources needed for the given model.
Ensure that all nodes have unique names (by calling the GiveUniqueNodeNames
transformation) prior to calling this analysis pass to ensure all nodes are
visible in the results.

Returns {node name : resource estimation}.

<a id="finn.analysis.fpgadataflow.res_estimation.res_estimation_complete"></a>

#### res\_estimation\_complete

```python
def res_estimation_complete(model, fpgapart)
```

Estimates the resources needed for the given model and all values for
resource-related switches.
Ensure that all nodes have unique names (by calling the GiveUniqueNodeNames
transformation) prior to calling this analysis pass to ensure all nodes are
visible in the results.

Returns {node name : [resource estimation(s)]}.

<a id="finn.analysis.fpgadataflow.hls_synth_res_estimation"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*