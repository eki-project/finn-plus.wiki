# 📦 finn.custom\_op.fpgadataflow.pool

---

<a id="finn.custom_op.fpgadataflow.pool.Pool"></a>

## Pool Objects

```python
class Pool(HWCustomOp)
```

Abstraction layer for HW implementation of Pool.
Requires ConvolutionInputGenerator(depthwise == 1) to format its input

Input shape (BatchSize,OutImgDim,OutImgDim,TotalKernelSize*Channels)
Output shape (BatchSize,OutImgDim,OutImgDim,Channels)

**Notes**:

  
  * The input shape was chosen to be compatible with im2col (only true when there
  is not folding).
  * The actual data layout produced by the hlslib kernels is different
  for depthwise ops.
  
  * depthwise SWG: (1, OFMDim, OFMDim, IFMChannels/PE, K, K, PE)
  
  Channels can be folded using PE (SIMD from the input perspective)

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_input_datatype"></a>

#### get\_input\_datatype

```python
def get_input_datatype(ind=0)
```

Returns FINN DataType of input.

<a id="finn.custom_op.fpgadataflow.pool.Pool.get_output_datatype"></a>

#### get\_output\_datatype

```python
def get_output_datatype(ind=0)
```

Returns FINN DataType of output.

<a id="finn.custom_op.fpgadataflow.unsqueeze"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*