# 📦 finn.custom\_op.fpgadataflow.hwcustomop

---

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp"></a>

## HWCustomOp Objects

```python
class HWCustomOp(CustomOp)
```

HWCustomOp class all custom ops that can be implemented with either
HLS or RTL backend are based on. Contains different functions every fpgadataflow
custom node should have. Some as abstract methods, these have to be filled
when writing a new fpgadataflow custom op node.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_verilog_top_module_name"></a>

#### get\_verilog\_top\_module\_name

```python
def get_verilog_top_module_name()
```

Return the Verilog top module name for this node.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_verilog_top_module_intf_names"></a>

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

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_rtlsim"></a>

#### get\_rtlsim

```python
def get_rtlsim()
```

Return a xsi wrapper for the emulation library
for this node.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.close_rtlsim"></a>

#### close\_rtlsim

```python
def close_rtlsim(sim)
```

Close and free up resources for rtlsim.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.node_res_estimation"></a>

#### node\_res\_estimation

```python
def node_res_estimation(fpgapart)
```

Returns summarized resource estimation of BRAMs and LUTs
of the node as a dictionary.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.bram_efficiency_estimation"></a>

#### bram\_efficiency\_estimation

```python
def bram_efficiency_estimation()
```

Function for BRAM efficiency estimation: actual parameter storage
needed divided by the allocated BRAM storage (from estimation)

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.uram_efficiency_estimation"></a>

#### uram\_efficiency\_estimation

```python
def uram_efficiency_estimation()
```

Function for URAM efficiency estimation: actual parameter storage
needed divided by the allocated URAM storage (from estimation)

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.bram_estimation"></a>

#### bram\_estimation

```python
def bram_estimation()
```

Function for BRAM resource estimation, is member function of
HWCustomOp class but has to be filled by every node

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.uram_estimation"></a>

#### uram\_estimation

```python
def uram_estimation()
```

Function for UltraRAM resource estimation, is member function of
HWCustomOp class but has to be filled by every node

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.lut_estimation"></a>

#### lut\_estimation

```python
def lut_estimation()
```

Function for LUT resource estimation, is member function of
HWCustomOp class but has to be filled by every node

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.dsp_estimation"></a>

#### dsp\_estimation

```python
def dsp_estimation(fpgapart)
```

Function for DSP resource estimation, is member function of
HWCustomOp class but has to be filled by every node

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_exp_cycles"></a>

#### get\_exp\_cycles

```python
def get_exp_cycles()
```

Function for estimation of expected cycles for set folding,
is member function of HWCustomOp class but has to be filled
by every node

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_op_and_param_counts"></a>

#### get\_op\_and\_param\_counts

```python
def get_op_and_param_counts()
```

Return a dictionary with number of ops needed per inference for
this layer as well as parameter count (weights, thresholds, etc.).
Entries should be in the format:
{op_<optype> : <count>, param_<paramtype>: <count>}.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.reset_rtlsim"></a>

#### reset\_rtlsim

```python
def reset_rtlsim(sim)
```

Sets reset input in finnxsi to zero, toggles the clock and set it
back to one

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.rtlsim_multi_io"></a>

#### rtlsim\_multi\_io

```python
def rtlsim_multi_io(sim, io_dict, sname="_V")
```

Run rtlsim for this node, supports multiple i/o streams.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.verify_node"></a>

#### verify\_node

```python
def verify_node()
```

Can be implemented to verify that all attributes the node needs
are there and that particular attributes are set correctly. Can also
check if the number of inputs is equal to the expected number.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.generate_params"></a>

#### generate\_params

```python
def generate_params(model, path)
```

Function to generate parameters (i.e. weights and thresholds),
is member function of HWCustomOp class but has to be filled
by every node that needs to generate parameters.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_number_output_values"></a>

#### get\_number\_output\_values

```python
def get_number_output_values()
```

Function to get the number of expected output values,
is member function of HWCustomOp class but has to be filled
by every node.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_input_datatype"></a>

#### get\_input\_datatype

```python
@abstractmethod
def get_input_datatype(ind=0)
```

Returns FINN DataType of input stream ind.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_output_datatype"></a>

#### get\_output\_datatype

```python
@abstractmethod
def get_output_datatype(ind=0)
```

Returns FINN DataType of output stream ind.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_normal_input_shape"></a>

#### get\_normal\_input\_shape

```python
@abstractmethod
def get_normal_input_shape(ind=0)
```

Returns normal input shape if implemented.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_normal_output_shape"></a>

#### get\_normal\_output\_shape

```python
@abstractmethod
def get_normal_output_shape(ind=0)
```

Returns folded output shape if implemented.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_folded_input_shape"></a>

#### get\_folded\_input\_shape

```python
@abstractmethod
def get_folded_input_shape(ind=0)
```

Returns folded input shape (according to synapse folding), if implemented.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_folded_output_shape"></a>

#### get\_folded\_output\_shape

```python
@abstractmethod
def get_folded_output_shape(ind=0)
```

Returns folded output shape (according to neuron folding), if implemented.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_instream_width"></a>

#### get\_instream\_width

```python
@abstractmethod
def get_instream_width(ind=0)
```

Returns input stream width, if implemented.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_outstream_width"></a>

#### get\_outstream\_width

```python
@abstractmethod
def get_outstream_width(ind=0)
```

Returns output stream width, if implemented.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_instream_width_padded"></a>

#### get\_instream\_width\_padded

```python
def get_instream_width_padded(ind=0)
```

Returns input stream width padded to a multiple of 8. This is required
by the AXI Stream spec.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.get_outstream_width_padded"></a>

#### get\_outstream\_width\_padded

```python
def get_outstream_width_padded(ind=0)
```

Returns output stream width padded to a multiple of 8. This is required
by the AXI Stream spec.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.generate_hdl_memstream"></a>

#### generate\_hdl\_memstream

```python
def generate_hdl_memstream(fpgapart, pumped_memory=0)
```

Helper function to generate verilog code for memstream component.
Currently utilized by MVAU, VVAU and HLS Thresholding layer.

<a id="finn.custom_op.fpgadataflow.hwcustomop.HWCustomOp.derive_characteristic_fxns"></a>

#### derive\_characteristic\_fxns

```python
def derive_characteristic_fxns(period, override_rtlsim_dict=None)
```

Return the unconstrained characteristic functions for this node.

<a id="finn.custom_op.fpgadataflow.duplicatestreams"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*