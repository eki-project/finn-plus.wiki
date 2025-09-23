# 📦 finn.transformation.fpgadataflow.make\_zynq\_proj

---

<a id="finn.transformation.fpgadataflow.make_zynq_proj.MakeZYNQProject"></a>

## MakeZYNQProject Objects

```python
class MakeZYNQProject(Transformation)
```

Create a Vivado overlay project (including the shell infrastructure)
from the already-stitched IP block for this graph.
All nodes in the graph must have the fpgadataflow backend attribute,
and the CreateStitchedIP transformation must have been previously run on
the graph. This is functionally equivalent with MakePYNQProject but does
not use Pynq infrastructure and instead creates a fully custom block design.
However, this transform requires DMAs in the accelerator design.

Outcome if successful: sets the vivado_pynq_proj attribute in the ONNX
ModelProto's metadata_props field, with the created project dir as the
value.

<a id="finn.transformation.fpgadataflow.make_zynq_proj.ZynqBuild"></a>

## ZynqBuild Objects

```python
class ZynqBuild(Transformation)
```

Best-effort attempt at building the accelerator for Zynq.
It assumes the model has only fpgadataflow nodes

<a id="finn.transformation.fpgadataflow.vivado_power_estimation"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*