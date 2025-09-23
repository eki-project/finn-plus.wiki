# 📦 finn.analysis.fpgadataflow.hls\_synth\_res\_estimation

---

<a id="finn.analysis.fpgadataflow.hls_synth_res_estimation.hls_synth_res_estimation"></a>

#### hls\_synth\_res\_estimation

```python
def hls_synth_res_estimation(model)
```

Extracts the FPGA resource results from the Vitis HLS synthesis estimates.
Note that this analysis pass only works on nodes that have an HLS backend.
Ensure that all nodes have unique names (by calling the GiveUniqueNodeNames
transformation) prior to calling this analysis pass to ensure all nodes are
visible in the results.

Returns {node name : resources_dict}.

<a id="finn.analysis.fpgadataflow.op_and_param_counts"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*