# 📦 finn.custom\_op.fpgadataflow.hls.thresholding\_hls

---

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls"></a>

## Thresholding\_hls Objects

```python
class Thresholding_hls(Thresholding, HLSBackend)
```

Class that corresponds to finn-hls Thresholding_Batch function.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation()
```

Calculates BRAM cost if resource set to BRAM

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation()
```

Calculates LUT cost, taking memory resource type into account

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.code_generation_ipgen"></a>

#### code\_generation\_ipgen

```python
def code_generation_ipgen(model, fpgapart, clk)
```

Generates c++ code and tcl script for ip generation.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.get_template_param_values"></a>

#### get\_template\_param\_values

```python
def get_template_param_values()
```

Returns the template parameter values according to input, output and weight
data types.

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.make_weight_file"></a>

#### make\_weight\_file

```python
def make_weight_file(weights, weight_file_mode, weight_file_name)
```

Produce a file containing given weights (thresholds) in appropriate
format for this layer. This file can be used for either synthesis or
run-time reconfig of weights.

**Arguments**:

  
  * weights : numpy array with weights to be put into the file
  * weight_file_mode : one of {hls_header, decoupled_verilog_dat,
  decoupled_runtime}
  * weight_file_name : filename for the weight file to be generated

<a id="finn.custom_op.fpgadataflow.hls.thresholding_hls.Thresholding_hls.ipgen_extra_directives"></a>

#### ipgen\_extra\_directives

```python
def ipgen_extra_directives()
```

Return a list of extra tcl directives for HLS synthesis.

<a id="finn.custom_op.fpgadataflow.hls.streamingeltwise_hls"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*