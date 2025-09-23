# 📦 finn.transformation.fpgadataflow.set\_folding

---

<a id="finn.transformation.fpgadataflow.set_folding.SetFolding"></a>

## SetFolding Objects

```python
class SetFolding(Transformation)
```

Attempt to set parallelism attributes in all nodes to meet a specific
target expressed as cycles per frame target_cycles_per_frame. For each
HLSCustomOp node type, the attribute may vary but is typically one of {PE, SIMD},
and has a certain allowed-maximum value and divisibility constraints,
which SetFolding will take into account. Note that the algorithm implemented
by SetFolding is very simple and it is often possible to hand-tune the returned
parallelism configuration for better results.

In the returned model, each node's
cycles_estimate attribute will be set to its estimated number of cycles.

If two_pass_relaxation is enabled,
SetFolding will internally run a second time if the target cycles from the
first pass could not be achieved, instead using the achievable target (which
may be constrained by a single node) to obtain a balanced pipeline.

Notable exceptions and special behavior:

When folding dense convolution/FC compute engines ("MVAU"/MatrixVectorActivation),
which have two attributes (PE and SIMD):

* first increases SIMD while weight stream width per PE is <= mvau_wwidth_max
  (configurable in the SetFolding initializer, defaults to 36)
* then increases PE until the target is met or max PE reached

When folding depthwise convolutions ("VVAU"/VectorVectorActivation)
or spatial reduction ops (Pool_Batch):

* the producer of the node is expected to be a ConvolutionInputGenerator
  with depthwise=1, whose SIMD value will be set equal to the PE value of
  its consumer node
* the VVAU also supports SIMD ("input window") parallelism next to
  PE ("channels"), but current ConvInpGen limitations require PE to be fully
  unfolded before SIMD is increased

<a id="finn.transformation.fpgadataflow.attention"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*