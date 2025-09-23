# 📦 finn.custom\_op.fpgadataflow.thresholding

---

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding"></a>

## Thresholding Objects

```python
class Thresholding(HWCustomOp)
```

Abstraction layer for HW implementation of Thresholding.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.minimize_accumulator_width"></a>

#### minimize\_accumulator\_width

```python
def minimize_accumulator_width(model)
```

Minimize threshold width ('accumulator width' here due to convention)

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.get_hw_compatible_threshold_tensor"></a>

#### get\_hw\_compatible\_threshold\_tensor

```python
def get_hw_compatible_threshold_tensor(orig_thres_matrix)
```

Convert the original numpy weight matrix orig_weight_matrix into
a form suitable for passing to the hlslib call:
* ensure MH % PE == 0
* for unsigned inputs, ensure thresholds are positive
* interleave rows between PEs
* reshape into (PE, TMEM, n_thres_steps) and return

<a id="finn.custom_op.fpgadataflow.thresholding.Thresholding.calc_tmem"></a>

#### calc\_tmem

```python
def calc_tmem()
```

Calculates and returns TMEM.

<a id="finn.custom_op.fpgadataflow.hls.checksum_hls"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*