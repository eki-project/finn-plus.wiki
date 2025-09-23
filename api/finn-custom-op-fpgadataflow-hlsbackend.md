# 📦 finn.custom\_op.fpgadataflow.hlsbackend

---

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend"></a>

## HLSBackend Objects

```python
class HLSBackend(ABC)
```

HLSBackend class all custom ops that correspond to a finn-hlslib
function are using functionality of. Contains different functions every HLS
custom node should have. Some as abstract methods, these have to be filled
when writing a new HLS custom op node.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.get_all_verilog_paths"></a>

#### get\_all\_verilog\_paths

```python
def get_all_verilog_paths()
```

Return list of all folders containing Verilog code for this node.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.get_all_verilog_filenames"></a>

#### get\_all\_verilog\_filenames

```python
def get_all_verilog_filenames(abspath=False)
```

Return list of all Verilog files used for this node.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.prepare_rtlsim"></a>

#### prepare\_rtlsim

```python
def prepare_rtlsim()
```

Creates a xsi emulation library for the RTL code generated
for this node, sets the rtlsim_so attribute to its path.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.code_generation_ipgen"></a>

#### code\_generation\_ipgen

```python
def code_generation_ipgen(model, fpgapart, clk)
```

Generates c++ code and tcl script for ip generation.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.ipgen_default_directives"></a>

#### ipgen\_default\_directives

```python
def ipgen_default_directives()
```

Return list of default HLS synthesis directives

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.ipgen_extra_directives"></a>

#### ipgen\_extra\_directives

```python
def ipgen_extra_directives()
```

Return a list of extra tcl directives for HLS synthesis.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.ipgen_singlenode_code"></a>

#### ipgen\_singlenode\_code

```python
def ipgen_singlenode_code()
```

Builds the bash script for IP generation using the CallHLS utility.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.code_generation_cppsim"></a>

#### code\_generation\_cppsim

```python
def code_generation_cppsim(model)
```

Generates c++ code for simulation (cppsim).

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi()
```

Constructs and returns the TCL for node instantiation in Vivado IPI.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.compile_singlenode_code"></a>

#### compile\_singlenode\_code

```python
def compile_singlenode_code()
```

Builds the bash script for compilation using the CppBuilder from
finn.util.basic and executes the script to produce the executable.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.npy_to_dynamic_output"></a>

#### npy\_to\_dynamic\_output

```python
def npy_to_dynamic_output(context)
```

Reads the output from an output.npy file generated from cppsim and
places its content into the context dictionary.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.exec_precompiled_singlenode_model"></a>

#### exec\_precompiled\_singlenode\_model

```python
def exec_precompiled_singlenode_model()
```

Executes precompiled executable.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.hls_sname"></a>

#### hls\_sname

```python
def hls_sname()
```

Get the naming convention used by Vitis HLS for stream signals
Example: the TDATA for a stream called "out" would be out_V_TDATA.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.global_includes"></a>

#### global\_includes

```python
@abstractmethod
def global_includes()
```

Function to set the global includes for c++ code that has to be generated
for cppsim or rtlsim, is member function of HLSBackend class but has to
be filled by every node.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.defines"></a>

#### defines

```python
@abstractmethod
def defines(var)
```

Function to set the define commands for c++ code that has to be generated
for cppsim or rtlsim, is member function of HLSBackend class but has to
be filled by every node.

var: makes it possible to reuse the function for different c++ code generation.
I.e. if set to "ipgen" in MatrixVectorActivation additional PRAGMA defines are
added.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.read_npy_data"></a>

#### read\_npy\_data

```python
def read_npy_data()
```

Function to generate the commands for reading data from .npy file in c++,
might need to be overwritten depending on custom op.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.strm_decl"></a>

#### strm\_decl

```python
def strm_decl()
```

Function to generate the commands for the stream declaration in c++,
is member function of HLSBackend class but might need to be filled
by node.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.docompute"></a>

#### docompute

```python
@abstractmethod
def docompute()
```

Function to generate the commands for the computational part of the
c++ code, is member function of HLSBackend class but has to be filled
by every node.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.dataoutstrm"></a>

#### dataoutstrm

```python
def dataoutstrm()
```

Function to generate the commands for reading out data from c++ and convert
into npy format, is member function of HLSBackend class might need to be filled
by node.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.save_as_npy"></a>

#### save\_as\_npy

```python
def save_as_npy()
```

Function to generate the commands for saving data in .npy file in c++

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.blackboxfunction"></a>

#### blackboxfunction

```python
@abstractmethod
def blackboxfunction()
```

Function to generate a blackbock function in c++ from which an IP block
will be generated, is member function of HLSBackend class but has to be filled
by every node.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.pragmas"></a>

#### pragmas

```python
def pragmas()
```

Function to generate the pragma commands in c++,
might need to be overwritten depending on custom op.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.get_ap_int_max_w"></a>

#### get\_ap\_int\_max\_w

```python
def get_ap_int_max_w()
```

Return the maximum width of any ap_int used in this module. Used to set the
AP_INT_MAX_W definition for HLS.

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.timeout_value"></a>

#### timeout\_value

```python
def timeout_value()
```

Set timeout value for HLS functions defined for one clock cycle

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.timeout_condition"></a>

#### timeout\_condition

```python
def timeout_condition()
```

Set timeout condition for HLS functions defined for one clock cycle

<a id="finn.custom_op.fpgadataflow.hlsbackend.HLSBackend.timeout_read_stream"></a>

#### timeout\_read\_stream

```python
def timeout_read_stream()
```

Set reading output stream procedure for HLS functions defined for one clock cycle

<a id="finn.custom_op.fpgadataflow.fmpadding_pixel"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*