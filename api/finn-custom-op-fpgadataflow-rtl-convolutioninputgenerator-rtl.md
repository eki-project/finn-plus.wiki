# 📦 finn.custom\_op.fpgadataflow.rtl.convolutioninputgenerator\_rtl

---

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl"></a>

## ConvolutionInputGenerator\_rtl Objects

```python
class ConvolutionInputGenerator_rtl(ConvolutionInputGenerator, RTLBackend)
```

Class that corresponds to finn-rtllib swg module.
Generates an RTL ConvolutionInputGenerator implementation
based on (System-)Verilog templates, defined in finn-rtllib/swg.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.get_number_input_values"></a>

#### get\_number\_input\_values

```python
def get_number_input_values()
```

Function to get the number of expected input values.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.get_buffer_depth"></a>

#### get\_buffer\_depth

```python
def get_buffer_depth()
```

Returns total depth of the internal buffer, depending on
implementation style.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.prepare_codegen_default"></a>

#### prepare\_codegen\_default

```python
def prepare_codegen_default()
```

Fills code generation dict for the default implementation style by computing
the incremental addressing scheme for the circular buffer.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.prepare_codegen_parallel"></a>

#### prepare\_codegen\_parallel

```python
def prepare_codegen_parallel()
```

Fills code generation dict for the parallel implementation style by computing
the loop controller configuration and partitioning the fixed buffer into
shift-registers (for parallel read access) and line buffers (for efficient
LUTRAM/BRAM/URAM implementation).

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.select_impl_style"></a>

#### select\_impl\_style

```python
def select_impl_style()
```

Selects implementation style based on folding configuration.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl(model, fpgapart, clk)
```

Generates HDL code and wrapper for the IP, depending on required
implementation style.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Constructs and returns the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.get_verilog_top_module_intf_names"></a>

#### get\_verilog\_top\_module\_intf\_names

```python
def get_verilog_top_module_intf_names()
```

Return a dict of names of input and output interfaces.
The keys reflect the protocols each interface implements:
'clk', 'rst', 'm_axis', 's_axis', 'aximm', 'axilite'.
Values are lists of tuples (axis, aximm) or names (axilite):
'axis' tuples correspond to the list of node inputs in order,
each tuple is (interface_name, interface_width_bits).
axilite always assumed to be 32 bits and is not tuple (name only).
Each block must have at most one aximm and one axilite.

<a id="finn.custom_op.fpgadataflow.rtl.convolutioninputgenerator_rtl.ConvolutionInputGenerator_rtl.get_dynamic_config"></a>

#### get\_dynamic\_config

```python
def get_dynamic_config(ifm_dim=None, stride=None, dilation=None)
```

Returns a configuration dict to re-configure FM dimension during
runtime. Stride and dilation can also be changed. Certain restrictions
apply (e.g. component must be synthesized for largest buffer size).

<a id="finn.custom_op.fpgadataflow.rtl.streamingdatawidthconverter_rtl"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*