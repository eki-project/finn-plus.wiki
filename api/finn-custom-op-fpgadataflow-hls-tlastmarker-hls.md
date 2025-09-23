# 📦 finn.custom\_op.fpgadataflow.hls.tlastmarker\_hls

---

<a id="finn.custom_op.fpgadataflow.hls.tlastmarker_hls.TLastMarker_hls"></a>

## TLastMarker\_hls Objects

```python
class TLastMarker_hls(HWCustomOp, HLSBackend)
```

Node that adds/removes AXI stream TLAST signals where needed. Its behavior
is transparent in node-by-node execution, only visible in IP-stitched rtlsim or
actual hardware.
This node  may be needed at the end of the network to signal a DMA write
(needed by the FINN PYNQ shell) or at the beginning to remove the end-of-burst
from DMA read.

<a id="finn.custom_op.fpgadataflow.hls.streamingdatawidthconverter_hls"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*