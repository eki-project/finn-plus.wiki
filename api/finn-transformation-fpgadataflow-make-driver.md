# 📦 finn.transformation.fpgadataflow.make\_driver

---

<a id="finn.transformation.fpgadataflow.make_driver.update_bitfile_path_after_copy"></a>

#### update\_bitfile\_path\_after\_copy

```python
def update_bitfile_path_after_copy(bitfile_path: str, json_path: str) -> None
```

Update the xclbinPath in the JSON configuration to point to the new bitfile location.

**Arguments**:

- `json_path` _str_ - Path to the JSON configuration file
- `bitfile_path` _str_ - New path to the bitfile (.xclbin)

<a id="finn.transformation.fpgadataflow.make_driver.MakeCPPDriver"></a>

## MakeCPPDriver Objects

```python
class MakeCPPDriver(Transformation)
```

Create CPP code to correctly interface the generated
accelerator, including data packing/unpacking. Should be called
after conversion to HLS layers, folding and the creation of
dataflow partitions for correct operation.
platform: has to be "alveo", otherwise an error is thrown
Outcome if successful: sets the cpp_driver_dir attribute in the ONNX
ModelProto's metadata_props field, with the created driver dir as the
value.
runtime writeable weights not yet supported.

<a id="finn.transformation.fpgadataflow.make_driver.MakePYNQDriverIODMA"></a>

## MakePYNQDriverIODMA Objects

```python
class MakePYNQDriverIODMA(Transformation)
```

Create PYNQ Python code to correctly interface the generated
accelerator, including data packing/unpacking. Should be called
after conversion to HLS layers, folding and the creation of
dataflow partitions for correct operation.

platform: one of ["zynq-iodma", "alveo"]

Outcome if successful: sets the pynq_driver_dir attribute in the ONNX
ModelProto's metadata_props field, with the created driver dir as the
value. If any layers use runtime-writable parameters, those will be gathered
under the runtime_weights/ subfolder of the pynq_driver_dir.

<a id="finn.transformation.fpgadataflow.create_stitched_ip"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*