# 📦 finn.custom\_op.fpgadataflow.vectorvectoractivation

---

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU"></a>

## VVAU Objects

```python
class VVAU(HWCustomOp)
```

Abstraction layer for HW implementation of VectorVectorActivation layers.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_accumulator_datatype"></a>

#### get\_accumulator\_datatype

```python
def get_accumulator_datatype()
```

Returns FINN DataType of accumulator

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.calc_wmem"></a>

#### calc\_wmem

```python
def calc_wmem()
```

Calculates and returns WMEM.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.calc_tmem"></a>

#### calc\_tmem

```python
def calc_tmem()
```

Calculates and returns TMEM.

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation()
```

Calculates resource estimation for BRAM

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation()
```

Function for URAM efficiency estimation: actual parameter storage
needed divided by the allocated URAM storage (from estimation)

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.minimize_accumulator_width"></a>

#### minimize\_accumulator\_width

```python
def minimize_accumulator_width(model)
```

Minimize the accumulator bit width according to the weight values,
input data types, and size of dot product

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.minimize_weight_bit_width"></a>

#### minimize\_weight\_bit\_width

```python
def minimize_weight_bit_width(model)
```

Minimize the bit width based on the values of the weights

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.get_hw_compatible_threshold_tensor"></a>

#### get\_hw\_compatible\_threshold\_tensor

```python
def get_hw_compatible_threshold_tensor(orig_thres_matrix)
```

Convert the original numpy weight matrix orig_weight_matrix into
a form suitable for passing to the hlslib call:
* ensure MH % PE == 0
* for bipolar weights&inputs, ensure thresholds are positive
* interleave rows between PEs
* reshape into (PE, TMEM, n_thres_steps) and return

<a id="finn.custom_op.fpgadataflow.vectorvectoractivation.VVAU.make_weight_file"></a>

#### make\_weight\_file

```python
def make_weight_file(weights, weight_file_mode, weight_file_name)
```

Produce a file containing given weights in appropriate format for this
layer. This file can be used for either synthesis or run-time reconfig
of weights.

**Arguments**:

  
  * weights : numpy array with weights to be put into the file
  * weight_file_mode : one of {hls_header, decoupled_verilog_dat,
  decoupled_runtime}
  * weight_file_name : filename for the weight file to be generated

<a id="finn.custom_op.fpgadataflow.templates"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*