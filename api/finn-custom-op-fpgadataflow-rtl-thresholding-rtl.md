# 📦 finn.custom\_op.fpgadataflow.rtl.thresholding\_rtl

---

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl"></a>

## Thresholding\_rtl Objects

```python
class Thresholding_rtl(Thresholding, RTLBackend)
```

Class that corresponds to finn-rtllib 'thresholding' function.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.get_pe_mem_geometries"></a>

#### get\_pe\_mem\_geometries

```python
def get_pe_mem_geometries()
```

return a list of (bitwidth, depth) for PE memory configurations to be used
in resource estimation

for each bitwidth, the depth is calculated as the
number of thresholds that can be stored in a single
memory block
the bitwidth is the bitwidth of the threshold values
the depth is the number of thresholds that can be stored
in a single memory block
the number of memory blocks is calculated as the number
of thresholds divided by the depth
the number of memory blocks is then multiplied by the
number of PEs to get the total number of memory blocks
required for the entire layer

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.get_memory_estimate"></a>

#### get\_memory\_estimate

```python
def get_memory_estimate()
```

return the memory estimate for this node

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation()
```

return the number of BRAMs required for this node

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation()
```

return the number of URAMs required for this node

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation()
```

return the number of LUTs required for this node

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.get_all_meminit_filenames"></a>

#### get\_all\_meminit\_filenames

```python
def get_all_meminit_filenames(abspath=False)
```

Return a list of all .dat memory initializer files used for this node

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.prepare_codegen_rtl_values"></a>

#### prepare\_codegen\_rtl\_values

```python
def prepare_codegen_rtl_values(model)
```

All dictionary values produced in this function are to replace
their key value(s) in the RTL template files

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
def get_rtl_file_list(abspath=False)
```

Thresholding binary search RTL file list

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Prepare HDL files from templates for synthesis

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Constructs and returns the TCL commands for node instantiation as an RTL
block.

<a id="finn.custom_op.fpgadataflow.rtl.thresholding_rtl.Thresholding_rtl.make_weight_file"></a>

#### make\_weight\_file

```python
def make_weight_file(weights, weight_file_mode, weight_file_name)
```

Produce a file containing given weights (thresholds) in appropriate
format for this layer. This file can be used for either synthesis or
run-time reconfig of weights.

**Arguments**:

  
  * weights : numpy array with weights to be put into the file
  * weight_file_name : filename for the weight file to be generated

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*