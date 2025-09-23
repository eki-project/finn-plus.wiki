# 📦 finn.transformation.fpgadataflow.create\_dataflow\_partition

---

<a id="finn.transformation.fpgadataflow.create_dataflow_partition.CreateDataflowPartition"></a>

## CreateDataflowPartition Objects

```python
class CreateDataflowPartition(Transformation)
```

Split a graph into two graphs; one which contains non-FINN-dataflow nodes
and a StreamingDataflowPartition node, and another which only contains
FINN dataflow nodes. The StreamingDataflowPartition has a model attribute
that indicates the filename for the second graph that only contains
dataflow nodes. No action is taken if there are no dataflow nodes.

<a id="finn.transformation.fpgadataflow.prepare_rtlsim"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*