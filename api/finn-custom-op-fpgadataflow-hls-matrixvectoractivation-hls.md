# 📦 finn.custom\_op.fpgadataflow.hls.matrixvectoractivation\_hls

---

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls"></a>

## MVAU\_hls Objects

```python
class MVAU_hls(MVAU, HLSBackend)
```

Corresponds to finn-hlslib MatrixVectorActivation_Batch function.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation()
```

Calculates resource estimations for LUTs based on:
- FINN-R: An End-to-End Deep-Learning Framework for Fast
Exploration of Quantized Neural Networks
- M. Blott, T. B. Preusser, N. J. Fraser, G. Gambardella, K. O'Brien,
Y. Umuroglu, M. Leeser and K. Vissers
- 12. Sep 2018

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.code_generation_ipgen"></a>

#### code\_generation\_ipgen

```python
def code_generation_ipgen(model, fpgapart, clk)
```

Generates c++ code and tcl script for ip generation.

<a id="finn.custom_op.fpgadataflow.hls.matrixvectoractivation_hls.MVAU_hls.get_template_param_values"></a>

#### get\_template\_param\_values

```python
def get_template_param_values()
```

Returns the template parameter values according to input, output and weight
data types.

<a id="finn.custom_op.fpgadataflow.hls.concat_hls"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*