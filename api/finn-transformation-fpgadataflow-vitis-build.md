# 📦 finn.transformation.fpgadataflow.vitis\_build

---

<a id="finn.transformation.fpgadataflow.vitis_build.CreateVitisXO"></a>

## CreateVitisXO Objects

```python
class CreateVitisXO(Transformation)
```

Create a Vitis object file from a stitched FINN ip.

Outcome if successful: sets the vitis_xo attribute in the ONNX
ModelProto's metadata_props field with the name of the object file as value.
The object file can be found under the ip subdirectory.

<a id="finn.transformation.fpgadataflow.vitis_build.VitisLink"></a>

## VitisLink Objects

```python
class VitisLink(Transformation)
```

Create an XCLBIN with Vitis.

Outcome if successful: sets the bitfile attribute in the ONNX
ModelProto's metadata_props field with the XCLBIN full path as value.

<a id="finn.transformation.fpgadataflow.vitis_build.VitisBuild"></a>

## VitisBuild Objects

```python
class VitisBuild(Transformation)
```

Best-effort attempt at building the accelerator with Vitis.

It assumes the model has only fpgadataflow nodes

**Arguments**:

- `fpga_part`: string identifying the target FPGA
- `period_ns`: target clock period
- `platform`: target Alveo platform, one of ["U50", "U200", "U250", "U280"]
- `strategy`: Vitis optimization strategy
- `enable_debug`: add Chipscope to all AXI interfaces
- `floorplan_file`: path to a JSON containing a dictionary with
SLR assignments for each node in the ONNX graph.
Must be parse-able by the ApplyConfig transform.
- `enable_link`: enable linking kernels (.xo files),
otherwise just synthesize them independently.
- `fpga_memory_type`: Specify whether Host or FPGA memory such as DDR/HBM should be used

<a id="finn.transformation.fpgadataflow.cleanup"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*