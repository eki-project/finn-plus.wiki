# 📦 finn.custom\_op.fpgadataflow.channelwise\_op

---

<a id="finn.custom_op.fpgadataflow.channelwise_op.get_smallest_possible"></a>

#### get\_smallest\_possible

```python
def get_smallest_possible(vals)
```

Returns smallest (fewest bits) possible DataType that can represent
value. Prefers unsigned integers where possible.

<a id="finn.custom_op.fpgadataflow.channelwise_op.ChannelwiseOp"></a>

## ChannelwiseOp Objects

```python
class ChannelwiseOp(HWCustomOp)
```

Abstraction layer for HW implementation of ChannelwiseOp.

<a id="finn.custom_op.fpgadataflow.channelwise_op.ChannelwiseOp.calc_tmem"></a>

#### calc\_tmem

```python
def calc_tmem()
```

Calculates and returns TMEM, the depth of the memory used
to store the channelwise op parameters.

<a id="finn.custom_op.fpgadataflow.channelwise_op.ChannelwiseOp.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.channelwise_op.ChannelwiseOp.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.squeeze"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*