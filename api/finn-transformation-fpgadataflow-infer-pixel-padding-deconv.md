# 📦 finn.transformation.fpgadataflow.infer\_pixel\_padding\_deconv

---

<a id="finn.transformation.fpgadataflow.infer_pixel_padding_deconv.InferPixelPaddingDeconv"></a>

## InferPixelPaddingDeconv Objects

```python
class InferPixelPaddingDeconv(Transformation)
```

Lowering and conversion of ConvTranspose (NCHW) nodes to
FMPadding_Pixel + Im2Col + MatMul (NHWC) surrounded by Transpose nodes
note: this transformation produces a mix of hw layers and non hw layers
to implement this on an FPGA the Im2Col and MatMul nodes need to be converted to hw layers
after applying this transformation and the resulting transpose nodes need to be streamlined.
See deconv test case under tests/fpgadataflow for an example.

<a id="finn.transformation.fpgadataflow.insert_dwc"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*