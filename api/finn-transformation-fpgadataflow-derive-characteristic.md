# 📦 finn.transformation.fpgadataflow.derive\_characteristic

---

<a id="finn.transformation.fpgadataflow.derive_characteristic.DeriveCharacteristic"></a>

## DeriveCharacteristic Objects

```python
class DeriveCharacteristic(NodeLocalTransformation)
```

For each node in the graph, run rtlsim to obtain the i/o
characteristic function for FIFO sizing and set the attribute.
It is assumed that the PrepareRTLSim transformation was already
called on the graph.

This transformation performs rtlsim for each node, so it will run for
some time (minutes to hours depending on configuration).

* period (int) desired period over which the characteristic function
  will be derived.

* num_workers (int or None) number of parallel workers, see documentation in
  NodeLocalTransformation for more details.

<a id="finn.transformation.fpgadataflow.derive_characteristic.DeriveFIFOSizes"></a>

## DeriveFIFOSizes Objects

```python
class DeriveFIFOSizes(NodeLocalTransformation)
```

Prerequisite: DeriveCharacteristic already called on graph.
For each node in the graph, use the accumulated I/O characteristic function
to perform FIFO sizing, setting the in/outFIFODepths attributes of HLSCustomOp
nodes.

* num_workers (int or None) number of parallel workers, see documentation in
  NodeLocalTransformation for more details.

<a id="finn.transformation.fpgadataflow.replicate_stream"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*