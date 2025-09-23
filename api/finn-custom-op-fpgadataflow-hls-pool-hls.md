# 📦 finn.custom\_op.fpgadataflow.hls.pool\_hls

---

<a id="finn.custom_op.fpgadataflow.hls.pool_hls.Pool_hls"></a>

## Pool\_hls Objects

```python
class Pool_hls(Pool, HLSBackend)
```

Class that corresponds to finn-hlslib Pool_batch function.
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

<a id="finn.custom_op.fpgadataflow.hls.upsampler_hls"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*