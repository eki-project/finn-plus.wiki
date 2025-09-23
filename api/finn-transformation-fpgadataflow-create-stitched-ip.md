# 📦 finn.transformation.fpgadataflow.create\_stitched\_ip

---

<a id="finn.transformation.fpgadataflow.create_stitched_ip.CreateStitchedIP"></a>

## CreateStitchedIP Objects

```python
class CreateStitchedIP(Transformation)
```

Create a Vivado IP Block Design project from all the generated IPs of a
graph. All nodes in the graph must have the fpgadataflow backend attribute,
and the PrepareIP transformation must have been previously run on
the graph. The resulting block design is also packaged as IP. The
transformation gets the fpgapart as a string.

Outcome if successful: sets the vivado_stitch_proj attribute in the ONNX
ModelProto's metadata_props field, with the created project dir as the
value. A make_project.tcl script is also placed under the same folder,
which is called to instantiate the per-layer IPs and stitch them together.
The packaged block design IP can be found under the ip subdirectory.

<a id="finn.transformation.fpgadataflow.set_fifo_depths"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*