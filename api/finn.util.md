This page contains the complete API reference for all modules in the `finn.util` package.

## Table of Contents

- [finn.util.basic](#finnutilbasic)
- [finn.util.config](#finnutilconfig)
- [finn.util.create](#finnutilcreate)
- [finn.util.data\_packing](#finnutildata_packing)
- [finn.util.deprecated](#finnutildeprecated)
- [finn.util.exception](#finnutilexception)
- [finn.util.exception\_snapshot](#finnutilexception_snapshot)
- [finn.util.execution](#finnutilexecution)
- [finn.util.fpgadataflow](#finnutilfpgadataflow)
- [finn.util.hls](#finnutilhls)
- [finn.util.logging](#finnutillogging)
- [finn.util.memutil](#finnutilmemutil)
- [finn.util.mlo\_sim](#finnutilmlo_sim)
- [finn.util.onnxscript\_helpers](#finnutilonnxscript_helpers)
- [finn.util.platforms](#finnutilplatforms)
- [finn.util.settings](#finnutilsettings)
- [finn.util.vivado](#finnutilvivado)

---

## finn.util.basic

Basic utility functions and classes for FINN.

This module provides essential utility functions and classes used throughout
the FINN framework, including:

- FPGA board and part mappings (PYNQ boards, Alveo cards, etc.)
- File system utilities and path operations
- Build environment helpers (Vivado, Vitis, etc.)
- C++ compilation utilities through the CppBuilder class
- FPGA-specific functionality detection (Versal, DSP blocks, etc.)

The module serves as a foundation for other FINN components that need
basic system operations, hardware abstraction, and build tool integration.

<a id="finn.util.basic.get_rtlsim_trace_depth"></a>

#### get\_rtlsim\_trace\_depth

```python
def get_rtlsim_trace_depth()
```

Return the trace depth for rtlsim. Controllable
via the RTLSIM_TRACE_DEPTH environment variable. If the env.var. is
undefined, the default value of 1 is returned. A trace depth of 1
will only show top-level signals and yield smaller .vcd files.

The following depth values are of interest for whole-network stitched IP
rtlsim:
- level 1 shows top-level input/output streams
- level 2 shows per-layer input/output streams
- level 3 shows per full-layer I/O including FIFO count signals

<a id="finn.util.basic.get_finn_root"></a>

#### get\_finn\_root

```python
def get_finn_root()
```

Deprecated function that should not be used anymore.

This function was previously used to get the FINN root directory,
but has been deprecated and should not be called in new code.

**Raises**:

- `Exception` - Always raises an exception indicating the function
  should not be used.

<a id="finn.util.basic.get_vivado_root"></a>

#### get\_vivado\_root

```python
def get_vivado_root()
```

Return the root directory that Vivado is installed into.

<a id="finn.util.basic.get_liveness_threshold_cycles"></a>

#### get\_liveness\_threshold\_cycles

```python
def get_liveness_threshold_cycles()
```

Return the number of no-output cycles rtlsim will wait before assuming
the simulation is not finishing and throwing an exception.

<a id="finn.util.basic.make_build_dir"></a>

#### make\_build\_dir

```python
def make_build_dir(prefix: str = "",
                   return_as_path: bool = False) -> str | Path
```

Creates a folder with given prefix to be used as a build dir.
Use this function instead of tempfile.mkdtemp to ensure any generated files
will survive on the host after the FINN Docker container exits.

<a id="finn.util.basic.VerboseCalledProcessError"></a>

## VerboseCalledProcessError Objects

```python
class VerboseCalledProcessError(subprocess.CalledProcessError)
```

CalledProcessError that includes captured stdout/stderr in its string representation.

<a id="finn.util.basic.launch_process_helper"></a>

#### launch\_process\_helper

```python
def launch_process_helper(args, proc_env=None, cwd=None, print_stdout=True)
```

Helper function to launch a process in a way that facilitates logging
stdout/stderr with Python loggers.
Returns (cmd_out, cmd_err) if successful, raises CalledProcessError otherwise.

<a id="finn.util.basic.which"></a>

#### which

```python
def which(program)
```

Python equivalent of the shell cmd 'which'.

<a id="finn.util.basic.CppBuilder"></a>

## CppBuilder Objects

```python
class CppBuilder()
```

Builds the g++ compiler command to produces the executable of the c++ code
in code_gen_dir which is passed to the function build() of this class.

<a id="finn.util.basic.CppBuilder.__init__"></a>

#### \_\_init\_\_

```python
def __init__()
```

Initialize a new CppBuilder instance.

Sets up empty lists and variables for building C++ compilation commands.
All instance variables are initialized to empty states and should be
populated using the various setter and append methods before calling build().

Instance variables initialized:
    include_paths (list): List of include directory paths
    cpp_files (list): List of C++ source file paths
    executable_path (str): Path where the compiled executable will be placed
    code_gen_dir (str): Directory for code generation
    compile_components (list): List of compilation command components
    compile_script (str): Generated compilation script content

<a id="finn.util.basic.CppBuilder.append_includes"></a>

#### append\_includes

```python
def append_includes(library_path)
```

Adds given library path to include_paths list.

<a id="finn.util.basic.CppBuilder.append_sources"></a>

#### append\_sources

```python
def append_sources(cpp_file)
```

Adds given c++ file to cpp_files list.

<a id="finn.util.basic.CppBuilder.set_executable_path"></a>

#### set\_executable\_path

```python
def set_executable_path(path)
```

Sets member variable "executable_path" to given path.

<a id="finn.util.basic.CppBuilder.build"></a>

#### build

```python
def build(code_gen_dir)
```

Builds the g++ compiler command according to entries in include_paths
and cpp_files lists. Saves it in bash script in given folder and
executes it.

<a id="finn.util.basic.is_versal"></a>

#### is\_versal

```python
def is_versal(fpgapart)
```

Returns whether board is part of the Versal family

<a id="finn.util.basic.get_dsp_block"></a>

#### get\_dsp\_block

```python
def get_dsp_block(fpgapart)
```

Determine the DSP block type based on the FPGA part name.

Different FPGA families and generations use different DSP block types.
This function maps FPGA part names to their corresponding DSP block
architecture for proper resource utilization and optimization.

**Arguments**:

- `fpgapart` _str_ - FPGA part name/identifier (e.g., "xczu7ev-ffvc1156-2-e")
  

**Returns**:

- `str` - DSP block type identifier. Returns:
  - "DSP58" for Versal family FPGAs
  - "DSP48E1" for 7-series FPGAs
  - "DSP48E2" for UltraScale/UltraScale+ FPGAs

<a id="finn.util.basic.get_driver_shapes"></a>

#### get\_driver\_shapes

```python
def get_driver_shapes(model: ModelWrapper) -> Dict
```

Get all the IO shapes for the driver.

<a id="finn.util.exception"></a>

---

## finn.util.config

<a id="finn.util.config.extract_model_config"></a>

#### extract\_model\_config

```python
def extract_model_config(model, subgraph_hier, attr_names_to_extract)
```

Create a dictionary with layer name -> attribute mappings extracted from the
model. The created dictionary can be later applied on a model with
finn.transform.general.ApplyConfig.

Nodes in subgraphs are prefixed with their parent hierarchy using '_' as separator.
For example, a node 'Conv_0' inside a subgraph of node 'IfNode_0' will be exported
as 'IfNode_0_Conv_0' in the config.

<a id="finn.util.config.extract_model_config_to_json"></a>

#### extract\_model\_config\_to\_json

```python
def extract_model_config_to_json(model, json_filename, attr_names_to_extract)
```

Create a json file with layer name -> attribute mappings extracted from the
model. The created json file can be later applied on a model with
finn.transform.general.ApplyConfig.

<a id="finn.util.config.extract_model_config_consolidate_shuffles"></a>

#### extract\_model\_config\_consolidate\_shuffles

```python
def extract_model_config_consolidate_shuffles(model, output_file, hw_attrs)
```

Export flow that takes into consideration how Shuffle operations have been decomposed

<a id="finn.util.logging"></a>

---

## finn.util.create

<a id="finn.util.create.hls_random_mlp_maker"></a>

#### hls\_random\_mlp\_maker

```python
def hls_random_mlp_maker(layer_spec)
```

Create an MLP of given specification using HLSCustomOp instances.
Generate random weights/thresholds of appropriate size.

<a id="finn.util.create.hls_mlp_maker"></a>

#### hls\_mlp\_maker

```python
def hls_mlp_maker(layer_spec)
```

Create an MLP of given specification using HLSCustomOp instances.

<a id="finn.util.create.adjacency_list"></a>

#### adjacency\_list

```python
def adjacency_list(model, filter_function)
```

Returns adjacency list of nodes based on filter function.

<a id="finn.util.platforms"></a>

---

## finn.util.data\_packing

<a id="finn.util.data_packing.array2hexstring"></a>

#### array2hexstring

```python
def array2hexstring(array, dtype, pad_to_nbits, prefix="0x", reverse=False)
```

Pack given one-dimensional NumPy array with FINN DataType dtype into a hex
string.
Any BIPOLAR values will be converted to a single bit with a 0 representing
-1.
pad_to_nbits is used to prepend leading zeros to ensure packed strings of
fixed width. The minimum value for pad_to_nbits is 4, since a single hex
digit is four bits. reverse can be used to reverse the array prior to
packing.

**Examples**:

  
  array2hexstring([1, 1, 1, 0], DataType["BINARY"], 4) = "0xe"
  
  array2hexstring([1, 1, 1, 0], DataType["BINARY"], 8) = "0x0e"
  
  array2hexstring([1, 1, 0, 1], DataType["BINARY"], 4, reverse=True) = "0xb"
  
  array2hexstring([1, 1, 1, 0], DataType["BINARY"], 8, reverse=True) = "0x07"

<a id="finn.util.data_packing.hexstring2npbytearray"></a>

#### hexstring2npbytearray

```python
def hexstring2npbytearray(hexstring, remove_prefix="0x")
```

Convert a hex string into a NumPy array of dtype uint8.

**Example**:

  
  hexstring2npbytearray("0f01") = array([15,  1], dtype=uint8)

<a id="finn.util.data_packing.npbytearray2hexstring"></a>

#### npbytearray2hexstring

```python
def npbytearray2hexstring(npbytearray, prefix="0x")
```

Convert a NumPy array of uint8 dtype into a hex string.

**Example**:

  
  npbytearray2hexstring(array([15,  1], dtype=uint8)) = "0x0f01"

<a id="finn.util.data_packing.pack_innermost_dim_as_hex_string"></a>

#### pack\_innermost\_dim\_as\_hex\_string

```python
def pack_innermost_dim_as_hex_string(ndarray,
                                     dtype,
                                     pad_to_nbits,
                                     reverse_inner=False,
                                     prefix="0x")
```

Pack the innermost dimension of the given numpy ndarray into hex
strings using array2hexstring.

**Examples**:

  
  A = [[1, 1, 1, 0], [0, 1, 1, 0]]
  
  eA = ["0e", "06"]
  
  pack_innermost_dim_as_hex_string(A, DataType["BINARY"], 8) == eA
  
  B = [[[3, 3], [3, 3]], [[1, 3], [3, 1]]]
  
  eB = [[ "0f", "0f"], ["07", "0d"]]
  
  pack_innermost_dim_as_hex_string(B, DataType["UINT2"], 8) == eB

<a id="finn.util.data_packing.unpack_innermost_dim_from_hex_string"></a>

#### unpack\_innermost\_dim\_from\_hex\_string

```python
def unpack_innermost_dim_from_hex_string(ndarray,
                                         dtype,
                                         out_shape,
                                         packedBits,
                                         reverse_inner=False)
```

Convert a NumPy array of hex strings into a FINN NumPy array by unpacking
the hex strings into the specified data type. out_shape can be specified
such that any padding in the packing dimension is removed. If reverse_inner
is set, the innermost unpacked dimension will be reversed.

<a id="finn.util.data_packing.numpy_to_hls_code"></a>

#### numpy\_to\_hls\_code

```python
def numpy_to_hls_code(ndarray,
                      dtype,
                      hls_var_name,
                      pack_innermost_dim=True,
                      no_decl=False)
```

Return C++ code representation of a numpy ndarray with FINN DataType
dtype, using hls_var_name as the resulting C++ variable name. If
pack_innermost_dim is specified, the innermost dimension of the ndarray
will be packed into a hex string using array2hexstring. If no_decl is
set to True, no variable name and type will be generated as part of the
emitted string.

<a id="finn.util.data_packing.npy_to_rtlsim_input"></a>

#### npy\_to\_rtlsim\_input

```python
def npy_to_rtlsim_input(input_file,
                        input_dtype,
                        pad_to_nbits,
                        reverse_inner=True)
```

Convert the multidimensional NumPy array of integers (stored as floats)
from input_file into a flattened sequence of Python arbitrary-precision
integers, packing the innermost dimension. See
finn.util.basic.pack_innermost_dim_as_hex_string() for more info on how the
packing works. If reverse_inner is set, the innermost dimension will be
reversed prior to packing.

<a id="finn.util.data_packing.rtlsim_output_to_npy"></a>

#### rtlsim\_output\_to\_npy

```python
def rtlsim_output_to_npy(output,
                         path,
                         dtype,
                         shape,
                         packedBits,
                         targetBits,
                         reverse_inner=True)
```

Convert a flattened sequence of Python arbitrary-precision integers
output into a NumPy array, saved as npy file at path. Each arbitrary-precision
integer is assumed to be a packed array of targetBits-bit elements, which
will be unpacked as the innermost dimension of the NumPy array. If path is
not None it will also be saved as a npy file.

<a id="finn.util.data_packing.finnpy_to_packed_bytearray"></a>

#### finnpy\_to\_packed\_bytearray

```python
def finnpy_to_packed_bytearray(ndarray,
                               dtype,
                               reverse_inner=False,
                               reverse_endian=False,
                               fast_mode=False)
```

Given a numpy ndarray with FINN DataType dtype, pack the innermost
dimension and return the packed representation as an ndarray of uint8.
The packed innermost dimension will be padded to the nearest multiple
of 8 bits. The returned ndarray has the same number of dimensions as the
input.

If fast_mode is enabled, will attempt to use shortcuts  to save
on runtime for certain cases:
* 8-bit ndarray -> 8-bit
* ndarray -> 1-bit and total bits % 8 == 0
This mode is currently not well-tested, use at your own risk!

<a id="finn.util.data_packing.packed_bytearray_to_finnpy"></a>

#### packed\_bytearray\_to\_finnpy

```python
def packed_bytearray_to_finnpy(packed_bytearray,
                               dtype,
                               output_shape,
                               reverse_inner=False,
                               reverse_endian=False)
```

Given a packed numpy uint8 ndarray, unpack it into a FINN array of
given DataType.

output_shape must be specified to remove padding from the
packed dimension

<a id="finn.util.data_packing.to_external_tensor"></a>

#### to\_external\_tensor

```python
def to_external_tensor(init, w_dtype)
```

Return an appropriately formatted and packed numpy byte array for given
external parameter tensor.

<a id="finn.util.execution"></a>

---

## finn.util.deprecated

Implements a decorator to mark functions as deprecated.

<a id="finn.util.deprecated.rT"></a>

#### rT

return type  # noqa: N816

<a id="finn.util.deprecated.pT"></a>

#### pT

parameters type # noqa: N816

<a id="finn.util.deprecated.deprecated"></a>

#### deprecated

```python
def deprecated(func: Callable[pT, rT]) -> Callable[pT, rT]
```

Use this decorator to mark functions as deprecated.
Every time the decorated function runs, it will emit
a "deprecation" warning.

<a id="finn.util.data_packing"></a>

---

## finn.util.exception

Here we organize FINN+`s exceptions and error handling.

<a id="finn.util.exception.FINNError"></a>

## FINNError Objects

```python
class FINNError(Exception)
```

Base-class for all FINN exceptions. Useful to differentiate exceptions while catching.

<a id="finn.util.exception.FINNError.__init__"></a>

#### \_\_init\_\_

```python
def __init__(*args: object) -> None
```

Create a new FINNError.

<a id="finn.util.exception.FINNInternalError"></a>

## FINNInternalError Objects

```python
class FINNInternalError(FINNError)
```

Custom exception class for internal compiler errors.

<a id="finn.util.exception.FINNInternalError.__init__"></a>

#### \_\_init\_\_

```python
def __init__(*args: object) -> None
```

Create a new FINNInternalError.

<a id="finn.util.exception.FINNUserError"></a>

## FINNUserError Objects

```python
class FINNUserError(FINNError)
```

Custom exception class which should be used to
print errors without stacktraces if debug is disabled.

<a id="finn.util.exception.FINNUserError.__init__"></a>

#### \_\_init\_\_

```python
def __init__(*args: object) -> None
```

Create a new FINNUserError.

<a id="finn.util.exception.FINNDependencyInstallationError"></a>

## FINNDependencyInstallationError Objects

```python
class FINNDependencyInstallationError(FINNUserError)
```

Error emitted by the DependencyManager if something fails.

<a id="finn.util.exception.FINNDependencyInstallationError.__init__"></a>

#### \_\_init\_\_

```python
def __init__(*args: object) -> None
```

Create a new FINNValidationError.

<a id="finn.util.exception.FINNValidationError"></a>

## FINNValidationError Objects

```python
class FINNValidationError(FINNUserError)
```

Error emitted if the settings could not be properly parsed by Pydantic.

<a id="finn.util.exception.FINNValidationError.__init__"></a>

#### \_\_init\_\_

```python
def __init__(*args: object) -> None
```

Create a new FINNValidationError.

<a id="finn.util.exception.FINNSynthesisError"></a>

## FINNSynthesisError Objects

```python
class FINNSynthesisError(FINNUserError)
```

Error emitted if synthesis fails. Contains the path to the Vivado logfile.

<a id="finn.util.exception.FINNSynthesisError.__init__"></a>

#### \_\_init\_\_

```python
def __init__(msg: str, vivado_logfile: Path) -> None
```

Create a new FINNSynthesisError.

<a id="finn.util.exception.FINNConfigurationError"></a>

## FINNConfigurationError Objects

```python
class FINNConfigurationError(FINNUserError)
```

Error emitted if FINN is configured incorrectly.

<a id="finn.util.exception.FINNConfigurationError.__init__"></a>

#### \_\_init\_\_

```python
def __init__(*args: object) -> None
```

Create a new FINNConfigurationError.

<a id="finn.util.exception.FINNDataflowError"></a>

## FINNDataflowError Objects

```python
class FINNDataflowError(FINNInternalError)
```

Errors regarding the dataflow, dataflow config, step resolution, etc.

<a id="finn.util.exception.FINNDataflowError.__init__"></a>

#### \_\_init\_\_

```python
def __init__(*args: object) -> None
```

Create a new FINNDataflowError.

<a id="finn.util.fpgadataflow"></a>

---

## finn.util.exception\_snapshot

Contains a decorator to snapshot FINN+ when it crashes for debugging purposes.

<a id="finn.util.exception_snapshot.snapshot_on_exception"></a>

#### snapshot\_on\_exception

```python
def snapshot_on_exception(
    snapshot_finn: bool = False,
    snapshot_config: bool = True,
    snapshot_model: bool = True,
    include_every_modelwrapper: bool = True,
    snapshot_buildlog: bool = True,
    snapshot_finn_envvars: bool = True,
    additional_envvars: list[str] | None = None,
    build_dir_prefix: str | None = None
) -> Callable[[StepFunction], StepFunction]
```

Apply this decorator to any step function with the signature
```
@snapshot_on_exception()
def step_...(model: ModelWrapper, cfg: DataflowBuildConfig) -> ModelWrapper:
        ...
```
to, in case an exception is raised, snapshot the ONNX model directly after the crash, as
well as a snapshot of FINN itself, as well as the build config and the dataflow build log.

The items that can be snapshot are these:
- FINN itself (the source tree)
- The build config
- The current ONNX model
    - (Optionally) every ONNX model in the current scope
- The build log file
- FINN specific environment variables
- Other environment variables

Everything is stored in a new directory in your configured output directory for the run, with a
timestamp. For example: .../<cfg.output_dir>/crash_reports/crash_<date+time>_<random suffix>/

For the ONNX model, the function first tries to find a ModelWrapper object called model in the
scope where the exception was raised. If this is not found, the first object of type
ModelWrapper is used. If this is not available, the ModelWrapper of the step function is used.
Furthermore, if include_every_modelwrapper is set to True, every ModelWrapper object
in the scope where the exception was raised will be saved as well.

Keep in mind that when an exception is raised while working on a SDP submodel, the submodel, not
the parent model, will be saved. The parent model can then be found in intermediate_models, if
enabled.

additional_envvars can be set to include environment variables that don't natively belong to
FINN, but might help in debugging
certain steps (for example LD_LIBRARY_PATH), into the snapshot.

<a id="finn.util.deprecated"></a>

---

## finn.util.execution

Utility functions for executing ONNX models in FINN.

This module contains functions for executing parent models containing
StreamingDataflowPartition nodes and other execution-related utilities.

<a id="finn.util.execution.load_model_checkpoint"></a>

#### load\_model\_checkpoint

```python
def load_model_checkpoint(filename)
```

Load given .onnx file and return ModelWrapper.

**Arguments**:

- `filename` _str_ - Path to the ONNX model file
  

**Returns**:

- `ModelWrapper` - Loaded model
  

**Raises**:

- `FileNotFoundError` - If the model file doesn't exist

<a id="finn.util.execution.execute_parent"></a>

#### execute\_parent

```python
def execute_parent(parent_path,
                   child_path,
                   input_tensor_npy,
                   return_full_ctx=False)
```

Execute parent model containing a single StreamingDataflowPartition by
replacing it with the model at child_path and return result.

**Arguments**:

- `parent_path` _str_ - Path to the parent ONNX model file
- `child_path` _str_ - Path to the child ONNX model file to replace the partition
- `input_tensor_npy` _numpy.ndarray_ - Input tensor data
- `return_full_ctx` _bool_ - If True, return full execution context,
  otherwise return only output tensor
  

**Returns**:

  numpy.ndarray or dict: Output tensor or full execution context

<a id="finn.util.memutil"></a>

---

## finn.util.fpgadataflow

<a id="finn.util.fpgadataflow.is_fpgadataflow_node"></a>

#### is\_fpgadataflow\_node

```python
def is_fpgadataflow_node(node)
```

Returns True if given node is fpgadataflow node. Otherwise False.

<a id="finn.util.fpgadataflow.is_hls_node"></a>

#### is\_hls\_node

```python
def is_hls_node(node)
```

Returns True if given node is hls node. Otherwise False.

<a id="finn.util.fpgadataflow.is_rtl_node"></a>

#### is\_rtl\_node

```python
def is_rtl_node(node)
```

Returns True if given node is rtl node. Otherwise False.

<a id="finn.util.create"></a>

---

## finn.util.hls

Utilities for Vitis HLS synthesis and IP generation.

<a id="finn.util.hls.CallHLS"></a>

## CallHLS Objects

```python
class CallHLS()
```

Call vitis_hls to run HLS build tcl scripts.

<a id="finn.util.hls.CallHLS.__init__"></a>

#### \_\_init\_\_

```python
def __init__(tcl_script: str | Path, code_gen_dir: str | Path,
             ipgen_path: str | Path) -> None
```

Create a new HLS builder.

**Arguments**:

- `tcl_script` - Path to the Tcl script that will be executed to build.
- `code_gen_dir` - Directory that contains the Tcl script (and sources).
- `ipgen_path` - Path to the IP Generation project.

<a id="finn.util.hls.CallHLS.build"></a>

#### build

```python
def build() -> None
```

Create and run a shell script to execute the Tcl script in code_gen_dir.

<a id="finn.util.mlo_sim"></a>

---

## finn.util.logging

Logging utilities for FINN using Rich console.

This module provides logging configuration and utilities for FINN,
including a Rich console for formatted output.

<a id="finn.util.logging.get_console"></a>

#### get\_console

```python
def get_console() -> Console
```

Get the global Rich console instance used by the FINN logger.

Returns
-------
Console
    The Rich console instance.

<a id="finn.util.logging.set_console"></a>

#### set\_console

```python
def set_console(console: Console) -> None
```

Set the global Rich console instance used by the FINN logger.

Parameters
----------
console : Console
    The Rich console instance to set.

<a id="finn.util.logging.LogDisabledConsole"></a>

## LogDisabledConsole Objects

```python
class LogDisabledConsole()
```

Use to get a console to use for Rich formatting without logging enabled.

<a id="finn.util.logging.LogDisabledConsole.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Initialize the context manager and disable logging.

<a id="finn.util.logging.LogDisabledConsole.__enter__"></a>

#### \_\_enter\_\_

```python
def __enter__() -> Console
```

Enter the context and return the Rich console.

Returns
-------
Console
    The Rich console instance.

<a id="finn.util.logging.LogDisabledConsole.__exit__"></a>

#### \_\_exit\_\_

```python
def __exit__(tp: type[BaseException] | None, vl: BaseException | None,
             tb: TracebackType | None) -> None
```

Exit the context and re-enable logging.

Parameters
----------
tp : type[BaseException] | None
    Exception type.
vl : BaseException | None
    Exception value.
tb : TracebackType | None
    Exception traceback.

<a id="finn.util.exception_snapshot"></a>

---

## finn.util.memutil

Memory utility functions for FPGA memory primitives.

This module provides functions for calculating memory primitive utilization
on Versal FPGAs, including URAM and BRAM configurations.

<a id="finn.util.memutil.get_memutil_alternatives"></a>

#### get\_memutil\_alternatives

```python
def get_memutil_alternatives(
        req_mem_spec: tuple[int, int],
        mem_primitives: dict[str, tuple[int, int]] = mem_primitives_versal,
        sort_min_waste: bool = True
) -> list[tuple[str, tuple[int, float, int]]]
```

Compute how many instances of a memory primitive are necessary to
implement a desired memory size, where req_mem_spec is the desired
size and the primitive_spec is the primitve size. The sizes are expressed
as tuples of (mem_width, mem_depth). Returns a list of tuples of the form
(primitive_name, (primitive_count, efficiency, waste)) where efficiency in
range [0,1] indicates how much of the total capacity is utilized, and waste
indicates how many bits of storage are wasted. If sort_min_waste is True,
the list is sorted by increasing waste.

<a id="finn.util.memutil.memutil"></a>

#### memutil

```python
def memutil(req_mem_spec: tuple[int, int],
            primitive_spec: tuple[int, int]) -> tuple[int, float, int]
```

Compute how many instances of a memory primitive are necessary to
implemented a desired memory size, where req_mem_spec is the desired
size and the primitive_spec is the primitve size. The sizes are expressed
as tuples of (mem_width, mem_depth). Returns (primitive_count, efficiency, waste)
where efficiency in range [0,1] indicates how much of the total capacity is
utilized, and waste indicates how many bits of storage are wasted.

<a id="finn.util.settings"></a>

---

## finn.util.mlo\_sim

<a id="finn.util.mlo_sim.is_mlo"></a>

#### is\_mlo

```python
def is_mlo(model: ModelWrapper) -> bool
```

Returns True if the model is an MLO model, false otherwise

<a id="finn.util.mlo_sim.mlo_prehook_func_factory"></a>

#### mlo\_prehook\_func\_factory

```python
def mlo_prehook_func_factory(node) -> Callable[[SimEngine], None]
```

Factory that will construct a prehook function to
setup the axi memory mapped interfaces for MLO validation.

<a id="finn.util.config"></a>

---

## finn.util.onnxscript\_helpers

<a id="finn.util.onnxscript_helpers.SubGraphView"></a>

## SubGraphView Objects

```python
class SubGraphView(ir.GraphView)
```

Create a read-only view of a subgraph defined by a set of nodes.

**Arguments**:

- `graph` _ir.Graph_ - The parent graph containing the nodes.
- `name` _str_ - Name of the subgraph.
- `nodes` _List[ir.Node]_ - List of nodes that make up the subgraph.
- `include_initializers` _bool_ - Whether to include initializers connected to the
  subgraph nodes as part of the subgraph.

<a id="finn.util.onnxscript_helpers.PytorchMetadataNode"></a>

## PytorchMetadataNode Objects

```python
class PytorchMetadataNode()
```

Wrap an ONNX IR node and expose PyTorch exporter metadata.

The Torch ONNX exporter stores per-node metadata describing the originating
module instance hierarchy and class names. This helper parses the serialized
metadata strings into Python objects and provides convenience accessors for
querying instance/class names at different nesting depths.

<a id="finn.util.onnxscript_helpers.PytorchHierarchyNode"></a>

## PytorchHierarchyNode Objects

```python
class PytorchHierarchyNode()
```

Represent a node in the hierarchy reconstructed from PyTorch metadata.

Each instance mirrors a PyTorch module captured by the exporter. It stores
child modules plus the wrapped ONNX nodes and exposes helpers that let
callers traverse or query the reconstructed module tree.

Example::

root = PytorchHierarchyNode()
for ir_node in graph._nodes:
root.add_node(ir_node)

root.print_hierarchy()
target_path = ["top_module", "encoder", "layer_0"]
ir_nodes = root.get_nodes(target_path)

Notes
-----
``add_node`` can be called in any order because the structure is built
incrementally. ``get_nodes`` performs prefix matching so supplying
``["top_module", "encoder"]`` returns every descendant of that subtree.
Nodes that are missing exporter metadata are ignored, and the maximum
depth matches the length of the serialized ``name_scopes`` list.

<a id="finn.util.onnxscript_helpers.direct_convert_ir_graph_to_pattern"></a>

#### direct\_convert\_ir\_graph\_to\_pattern

```python
def direct_convert_ir_graph_to_pattern(graph)
```

Convert an IR graph into an ONNX Script ``GraphPattern``.

The conversion walks nodes in order, mapping each IR ``Value`` to the
corresponding ``ValuePattern``/``NodeOutputPattern`` produced by the
pattern builder. The resulting pattern preserves input/output ordering and
captures every constructed operator so it can later drive rewrite rules.

<a id="finn.util.onnxscript_helpers.is_fpgadataflow_onnxir_node"></a>

#### is\_fpgadataflow\_onnxir\_node

```python
def is_fpgadataflow_onnxir_node(node)
```

Returns True if given node is fpgadataflow node. Otherwise False.

<a id="finn.util.onnxscript_helpers.ReplacementPatternGraph"></a>

## ReplacementPatternGraph Objects

```python
class ReplacementPatternGraph(ReplacementPatternFunction)
```

Instantiate a replacement pattern graph from an ONNX Script IR graph.

The class adapts an ``ir.Graph`` into the replacement side of a rewrite
rule: when the pattern matches, ``get_replacement`` materialises the stored
graph inside the active rewrite context while remapping bound values to the
match result.

<a id="finn.util"></a>

---

## finn.util.platforms

<a id="finn.util.platforms.DEFAULT_AVG_CONSTRAINTS"></a>

#### DEFAULT\_AVG\_CONSTRAINTS



<a id="finn.util.platforms.Platform"></a>

## Platform Objects

```python
class Platform()
```

<a id="finn.util.platforms.Platform.map_device_to_slr"></a>

#### map\_device\_to\_slr

```python
def map_device_to_slr(idx)
```

Given a global SLR index, return device id and local slr index

<a id="finn.util.vivado"></a>

---

## finn.util.settings

Global FINN settings management.

This module provides access to the global FINN settings instance that is
initialized when FINN is started via run_finn.py.

<a id="finn.util.settings.initialize_dummy_settings"></a>

#### initialize\_dummy\_settings

```python
def initialize_dummy_settings() -> None
```

Initialize and set the global settings. This might be useful when for example running
FINN Transformation outside the FINN CLI context.

Since this constructs a settings object, if the FINN_SETTINGS environment variable is given,
it is used for the path to the settings file.

<a id="finn.util.settings.get_settings"></a>

#### get\_settings

```python
def get_settings() -> FINNSettings
```

Get the global FINN settings instance.

Returns
-------
FINNSettings
    The global FINN settings instance

Raises
------
FINNUserError
    If FINN was not properly started via run_finn.py

<a id="finn.transformation.general"></a>

---

## finn.util.vivado

Vivado-related utility functions for FINN.

This module provides utilities for working with Xilinx Vivado, including
out-of-context synthesis, project creation, and other Vivado-related operations.

<a id="finn.util.vivado.out_of_context_synth"></a>

#### out\_of\_context\_synth

```python
def out_of_context_synth(
        verilog_dir: str | Path,
        top_name: str,
        float_ip_tcl: list[str],
        fpga_part: str = "xczu3eg-sbva484-1-e",
        clk_name: str = "ap_clk_0",
        clk_period_ns: float = 5.0,
        post_synth_verilog: bool = False) -> dict[str, str | float]
```

Run out-of-context Vivado synthesis, return resources and slack.

<a id="finn.util.onnxscript_helpers"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*