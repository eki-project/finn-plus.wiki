# 📦 finn.analysis.fpgadataflow.dataflow\_performance

---

<a id="finn.analysis.fpgadataflow.dataflow_performance.dataflow_performance"></a>

#### dataflow\_performance

```python
def dataflow_performance(model)
```

Extract key performance indicators from given model with dataflow nodes.
Note that the latency (critical path) analysis is very pessimistic, it
assumes no overlap between executions and simply sums the expected cycles
for each node along the critical path.

Preconditions:
- model consists of HLS/RTL nodes
- model has cycle estimates annotated (see AnnotateCycles transformation)
- nodes have unique names (see GiveUniqueNodeNames)

**Returns**:

  - max_cycles : number of cycles for slowest node
  - max_cycles_node_name : name of slowest node
  - critical_path_cycles : pessimistic expected latency from input to output

<a id="finn.analysis.fpgadataflow.exp_cycles_per_layer"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*