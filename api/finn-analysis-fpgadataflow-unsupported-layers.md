# finn.analysis.fpgadataflow.unsupported\_layers

<a id="finn.analysis.fpgadataflow.unsupported_layers.unsupported_layers"></a>

#### unsupported\_layers

```python
def unsupported_layers(model: ModelWrapper)
```

Check if all sink nodes are only reachable by paths with at most one
connected section of nodes which are supported by the FPGA.

<a id="finn.analysis.fpgadataflow.dataflow_performance"></a>