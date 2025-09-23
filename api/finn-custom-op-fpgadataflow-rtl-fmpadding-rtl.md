# 📦 finn.custom\_op.fpgadataflow.rtl.fmpadding\_rtl

---

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl"></a>

## FMPadding\_rtl Objects

```python
class FMPadding_rtl(FMPadding, RTLBackend)
```

CustomOp wrapper for the finn-rtllib fmpadding_axi component
Supports adjusting the padding amount and spatial feature sizes at
runtime.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.get_dynamic_config"></a>

#### get\_dynamic\_config

```python
def get_dynamic_config(ifm_dims=None, pads=None)
```

Returns a configuration dict to re-configure FM dimension and
padding amounts during runtime.

<a id="finn.custom_op.fpgadataflow.rtl.fmpadding_rtl.FMPadding_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Constructs and returns the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.streamingfifo_rtl"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*