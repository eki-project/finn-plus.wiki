# 📦 finn.analysis.fpgadataflow.post\_synth\_res

---

<a id="finn.analysis.fpgadataflow.post_synth_res.post_synth_res"></a>

#### post\_synth\_res

```python
def post_synth_res(model, override_synth_report_filename=None)
```

Extracts the FPGA resource results from the Vivado synthesis.
Ensure that all nodes have unique names (by calling the GiveUniqueNodeNames
transformation) prior to calling this analysis pass to ensure all nodes are
visible in the results.

Returns {node name : resources_dict}.

<a id="finn.analysis.fpgadataflow.unsupported_layers"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*