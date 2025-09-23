# 📦 finn.custom\_op.fpgadataflow.hls.channelwise\_op\_hls

---

<a id="finn.custom_op.fpgadataflow.hls.channelwise_op_hls.ChannelwiseOp_hls"></a>

## ChannelwiseOp\_hls Objects

```python
class ChannelwiseOp_hls(ChannelwiseOp, HLSBackend)
```

Class that corresponds to finn-hls Thresholding_Batch function.
It can implement a variety of channel-wise parametrized operations,
including Add, Mul and multi-thresholding.

<a id="finn.custom_op.fpgadataflow.hls.channelwise_op_hls.ChannelwiseOp_hls.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation()
```

Calculates BRAM cost if resource set to BRAM

<a id="finn.custom_op.fpgadataflow.hls.channelwise_op_hls.ChannelwiseOp_hls.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation()
```

Calculates LUT cost, taking memory resource type into account

<a id="finn.custom_op.fpgadataflow.hls.channelwise_op_hls.ChannelwiseOp_hls.get_template_param_values"></a>

#### get\_template\_param\_values

```python
def get_template_param_values()
```

Returns the template parameter values according to input, output and weight
data types.

<a id="finn.custom_op.fpgadataflow.hls.channelwise_op_hls.ChannelwiseOp_hls.get_hls_compatible_parameter_tensor"></a>

#### get\_hls\_compatible\_parameter\_tensor

```python
def get_hls_compatible_parameter_tensor(orig_param_vector)
```

Convert the original numpy weight matrix orig_weight_matrix into
a form suitable for passing to the hlslib call:
* ensure chn % PE == 0
* interleave rows between PEs
* reshape into (PE, TMEM) and return

<a id="finn.custom_op.fpgadataflow.hls.duplicatestreams_hls"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*