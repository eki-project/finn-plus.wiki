# 📦 finn.custom\_op.fpgadataflow.rtlbackend

---

<a id="finn.custom_op.fpgadataflow.rtlbackend.RTLBackend"></a>

## RTLBackend Objects

```python
class RTLBackend(ABC)
```

RTLBackend class all custom ops that correspond to a module in finn-rtllib
are using functionality of. Contains different functions every RTL
custom node should have. Some as abstract methods, these have to be filled
when writing a new RTL custom op node.

<a id="finn.custom_op.fpgadataflow.rtlbackend.RTLBackend.prepare_rtlsim"></a>

#### prepare\_rtlsim

```python
def prepare_rtlsim()
```

Creates a xsi emulation library for the RTL code generated
for this node, sets the rtlsim_so attribute to its path.

<a id="finn.custom_op.fpgadataflow.rtlbackend.RTLBackend.get_verilog_paths"></a>

#### get\_verilog\_paths

```python
def get_verilog_paths()
```

Returns path to code gen directory. Can be overwritten to
return additional paths to relevant verilog files

<a id="finn.custom_op.fpgadataflow.rtlbackend.RTLBackend.get_rtl_file_list"></a>

#### get\_rtl\_file\_list

```python
@abstractmethod
def get_rtl_file_list(abspath=False)
```

Returns list of rtl files. Needs to be filled by each node.

<a id="finn.custom_op.fpgadataflow.streamingeltwise"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*