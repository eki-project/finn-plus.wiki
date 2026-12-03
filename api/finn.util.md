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
- [finn.util.fifo\_cost](#finnutilfifo_cost)
- [finn.util.fpgadataflow](#finnutilfpgadataflow)
- [finn.util.hbm\_mock](#finnutilhbm_mock)
- [finn.util.hls](#finnutilhls)
- [finn.util.logging](#finnutillogging)
- [finn.util.memutil](#finnutilmemutil)
- [finn.util.multiprocessing](#finnutilmultiprocessing)
- [finn.util.onnxscript\_helpers](#finnutilonnxscript_helpers)
- [finn.util.platforms](#finnutilplatforms)
- [finn.util.resource\_models](#finnutilresource_models)
- [finn.util.resources](#finnutilresources)
- [finn.util.rtlsim](#finnutilrtlsim)
- [finn.util.settings](#finnutilsettings)
- [finn.util.slurmutil](#finnutilslurmutil)
- [finn.util.torch\_hw\_modules](#finnutiltorch_hw_modules)
- [finn.util.verification](#finnutilverification)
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

<a id="finn.util.basic.MAX_ALLOWED_AP_INT_W"></a>

#### MAX\_ALLOWED\_AP\_INT\_W

Constant which describes the max width of an `ap_int` HLS datatype.
The max width can be changed by setting the `AP_INT_MAX_W` macro in the HLS source code.
According to UG1399 (2022.02), the default is 1024 bit, the max value that the
macro can be set to 4096, however according to Vivado's error reporting, values
up to 8191 are possible (Vivado 2022.2). This constant should be the one checked
by all relevant transformations. If the default or max values ever change, this
should be modified.

<a id="finn.util.basic.get_metadata_prop_safe"></a>

#### get\_metadata\_prop\_safe

```python
def get_metadata_prop_safe(model: ModelWrapper,
                           key: str,
                           custom_error: str | None = None) -> Any
```

Get a metadata prop from the model. If the key does not exist,
this raises a FINNInternalError, and thus never returns none.

<a id="finn.util.basic.get_metadata_prop_path"></a>

#### get\_metadata\_prop\_path

```python
def get_metadata_prop_path(model: ModelWrapper,
                           key: str,
                           must_exist: bool,
                           custom_error: str | None = None) -> Path
```

Convenience function to load a path from a metadata prop. If the key does not exist,
a FINNInternalError is raised. If `must_exist` is set to True, the existence of
the file/directory is checked as well.

<a id="finn.util.basic.wait_for_file"></a>

#### wait\_for\_file

```python
def wait_for_file(path: Path,
                  timeout: float = 30.0,
                  stable_for: float = 0.05,
                  interval: float = 0.05,
                  expect_dir: bool | None = False) -> bool
```

Wait until path exists and is stable in size/mtime for stable_for seconds.

If expect_dir is True, only a directory satisfies the check. If False,
only a regular file satisfies it. If None, either file or directory is ok.

<a id="finn.util.basic.wait_for_dir"></a>

#### wait\_for\_dir

```python
def wait_for_dir(path: Path,
                 timeout: float = 30.0,
                 stable_for: float = 0.05,
                 interval: float = 0.05) -> bool
```

Wait until directory exists and is stable in size/mtime for stable_for seconds.

<a id="finn.util.basic.getHWCustomOp"></a>

#### getHWCustomOp

```python
def getHWCustomOp(node: "NodeProto") -> "HWCustomOp"
```

Get the HWCustomOp from a node. Throws an error if the node is not an HWCustomOp.

<a id="finn.util.basic.get_rtlsim_trace_depth"></a>

#### get\_rtlsim\_trace\_depth

```python
def get_rtlsim_trace_depth() -> int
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

<a id="finn.util.basic.get_vivado_root"></a>

#### get\_vivado\_root

```python
def get_vivado_root() -> str
```

Return the root directory that Vivado is installed into.

<a id="finn.util.basic.get_vivado_version"></a>

#### get\_vivado\_version

```python
def get_vivado_version() -> tuple[int, int] | None
```

Extract Vivado version as (year, minor) tuple from XILINX_VIVADO.

<a id="finn.util.basic.get_liveness_threshold_cycles"></a>

#### get\_liveness\_threshold\_cycles

```python
def get_liveness_threshold_cycles() -> int
```

Return the ``LIVENESS_THRESHOLD`` environment override (in cycles) for the
rtlsim watchdog. Defaults to 1000000 if unset.

<a id="finn.util.basic.get_watchdog_timeout_cycles"></a>

#### get\_watchdog\_timeout\_cycles

```python
def get_watchdog_timeout_cycles(cycles_estimate: float | None = None) -> int
```

Return the effective number of no-output cycles rtlsim will wait before
assuming the simulation is not finishing and throwing an exception. This is
the derived cycle estimate raised to at least the ``LIVENESS_THRESHOLD``
override; with no estimate, the override alone is used.

<a id="finn.util.basic.get_rtlsim_timeout_error_message"></a>

#### get\_rtlsim\_timeout\_error\_message

```python
def get_rtlsim_timeout_error_message(threshold: float,
                                     cycles_estimate: float | None = None
                                     ) -> str
```

Return an actionable RTL simulation timeout error message.

<a id="finn.util.basic.fifo_rtl_files"></a>

#### fifo\_rtl\_files

```python
def fifo_rtl_files(abspath: bool = True, gauge: bool = False) -> list[str]
```

Return the shared FIFO RTL sources, referenced in place so that the flat
elaboration namespace only ever sees one declaration of module fifo.

<a id="finn.util.basic.make_build_dir"></a>

#### make\_build\_dir

```python
def make_build_dir(prefix: str = "",
                   return_as_path: bool = False) -> str | Path
```

Create a folder with given prefix to be used as a build dir.
Use this function instead of tempfile.mkdtemp to ensure any generated files
will survive on the host after the FINN Docker container exits.

<a id="finn.util.basic.robust_rmtree"></a>

#### robust\_rmtree

```python
def robust_rmtree(path: str | Path | None,
                  retries: int = 6,
                  initial_delay: float = 0.1,
                  backoff: float = 2.0) -> None
```

Remove a directory tree with retries for transient NFS cleanup races.
Retries ``ENOTEMPTY``/``EBUSY``. Other errors propagate immediately.

<a id="finn.util.basic.VerboseCalledProcessError"></a>

## VerboseCalledProcessError Objects

```python
class VerboseCalledProcessError(subprocess.CalledProcessError)
```

CalledProcessError that includes captured stdout/stderr in its string representation.

<a id="finn.util.basic.VerboseCalledProcessError.__str__"></a>

#### \_\_str\_\_

```python
def __str__() -> str
```

Return a string representation of the error,
including captured stdout and stderr if available.

<a id="finn.util.basic.default_tool_timeout"></a>

#### default\_tool\_timeout

```python
def default_tool_timeout() -> float | None
```

Time limit in seconds for external tool calls, from FINN_TOOL_TIMEOUT_S.

Returns None when the variable is unset, empty, not a number or not positive, i.e.
no limit. Used by launch_process_helper for calls without an explicit timeout, so
that a single runaway synthesis (hours of Vitis HLS or Vivado) fails the build it
belongs to instead of blocking a whole batch of builds.

<a id="finn.util.basic.launch_process_helper"></a>

#### launch\_process\_helper

```python
def launch_process_helper(args: list[str | Path] | list[str] | list[Path],
                          proc_env: dict[str, str] | None = None,
                          cwd: str | Path | None = None,
                          print_stdout: bool = True,
                          print_stderr: bool = True,
                          timeout: float | None = None,
                          start_new_session: bool = False,
                          kill_process_group: bool = False) -> tuple[str, str]
```

Launch a helper process in a way that facilitates logging
stdout/stderr with Python loggers.
Returns (cmd_out, cmd_err) if successful, raises CalledProcessError otherwise.
If timeout is set, subprocess.run/communicate may raise TimeoutExpired.
Without an explicit timeout, FINN_TOOL_TIMEOUT_S (see default_tool_timeout) applies;
a call that exceeds it raises FINNUserError instead. Any time-limited call runs in its
own session and its whole process group is terminated when the limit is hit, so the
tool's helper processes (e.g. Vitis HLS and Vivado fork several) do not survive it.
When kill_process_group is True, the whole process group is
terminated after completion or timeout cleanup.

<a id="finn.util.basic.which"></a>

#### which

```python
def which(program: str | Path) -> str | Path | None
```

Python equivalent of the shell cmd 'which'.

<a id="finn.util.basic.resolve_xilinx_tool"></a>

#### resolve\_xilinx\_tool

```python
def resolve_xilinx_tool(tool_name: str) -> str
```

Resolve the command used to invoke a Xilinx tool. Update the following
list if new tools use this resolver.

Default names:
- vivado
- vitis_hls
- vitis-run
- v++
- xelab

With FINN_TOOL_DIR_OVERRIDE set, the command resolves to
<override>/<tool_name>, otherwise the bare tool_name is used.
The single directory override is all a tool-wrapping site (e.g. an LSF
bsub dispatcher) needs: point it at a shim dir whose filenames match the
bare tool names. Raises FileNotFoundError when the resolved command is
not found, so all the default names must have a corresponding shim filename.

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
def __init__() -> None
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
def append_includes(library_path: str) -> None
```

Add given library path to include_paths list.

<a id="finn.util.basic.CppBuilder.append_sources"></a>

#### append\_sources

```python
def append_sources(cpp_file: str) -> None
```

Add given c++ file to cpp_files list.

<a id="finn.util.basic.CppBuilder.set_executable_path"></a>

#### set\_executable\_path

```python
def set_executable_path(path: str) -> None
```

Set member variable "executable_path" to given path.

<a id="finn.util.basic.CppBuilder.build"></a>

#### build

```python
def build(code_gen_dir: str) -> None
```

Build the g++ compiler command according to entries in include_paths
and cpp_files lists. Saves it in bash script in given folder and
executes it.

<a id="finn.util.basic.is_versal"></a>

#### is\_versal

```python
def is_versal(fpgapart: str) -> bool
```

Return whether board is part of the Versal family.

<a id="finn.util.basic.get_dsp_block"></a>

#### get\_dsp\_block

```python
def get_dsp_block(fpgapart: str) -> str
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

<a id="finn.util.basic.get_dsp_datapath_limits"></a>

#### get\_dsp\_datapath\_limits

```python
def get_dsp_datapath_limits(dsp_block: str) -> tuple[int, int, int]
```

Return the maximum (activation, weight, accumulator) operand widths in bits
that fit the datapath of the given DSP block. These correspond to the DSP B, A
and P ports respectively. Widths exceeding these limits would be silently
truncated (or fail synthesis) if mapped onto the DSP-based RTL MVU.

<a id="finn.util.basic.get_driver_shapes"></a>

#### get\_driver\_shapes

```python
def get_driver_shapes(model: ModelWrapper) -> dict
```

Collect the I/O tensor information the generated driver needs from a

partitioned model: datatypes, normal/folded/packed shapes and the IODMA
instance names of all graph inputs and outputs.

Follows each graph input/output into its StreamingDataflowPartition and the
neighbouring partition to derive the folded shape from the first/last
dataflow node, and packs a dummy tensor to obtain the packed byte shape.

**Arguments**:

- `model`: Parent model after CreateDataflowPartition (and IODMA insertion)

**Returns**:

Dictionary with keys ``idt``, ``idma_names``, ``ishape_normal``,
``ishape_folded``, ``ishape_packed`` and their ``o*`` counterparts

<a id="finn.util.basic.resolve_resize_param_input"></a>

#### resolve\_resize\_param\_input

```python
def resolve_resize_param_input(model: ModelWrapper,
                               node: "NodeProto") -> tuple[int, bool]
```

Identify which input of an ONNX Resize node carries the resampling
parameter, across the different opset input signatures, and whether that
parameter is a target output size (``sizes``) rather than ``scales``.

Returns a ``(param_index, is_sizes)`` tuple where ``param_index`` is the
index into ``node.input`` and ``is_sizes`` is True if the parameter is a
``sizes`` input. Handles:

* ``(X, scales)`` (Resize-10)                  -> ``(1, False)``
* ``(X, roi, scales)`` (Resize-11+, no sizes)  -> ``(2, False)``
* ``(X, roi, scales, sizes)`` (Resize-11+)     -> ``(2, False)`` or ``(3, True)``

<a id="finn.util.onnxscript_helpers"></a>

---

## finn.util.config

Utility functions for extracting model configuration.

<a id="finn.util.config.extract_model_config"></a>

#### extract\_model\_config

```python
def extract_model_config(
    model: "ModelWrapper", subgraph_hier: str | None,
    attr_names_to_extract: Sequence[str]
) -> dict[str, dict[str, int | float | str | bool | npt.NDArray
                    | list[str | int | float] | None]]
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
def extract_model_config_to_json(model: ModelWrapper,
                                 json_filename: str | Path,
                                 attr_names_to_extract: Sequence[str]) -> None
```

Create a json file with layer name -> attribute mappings extracted from the
model. The created json file can be later applied on a model with
finn.transform.general.ApplyConfig.

<a id="finn.util.config.extract_model_config_consolidate_shuffles"></a>

#### extract\_model\_config\_consolidate\_shuffles

```python
def extract_model_config_consolidate_shuffles(model: "ModelWrapper",
                                              output_file: Path,
                                              hw_attrs: list[str]) -> None
```

Export flow that takes into consideration how Shuffle operations have been decomposed.

<a id="finn.util.fpgadataflow"></a>

---

## finn.util.create

Utility functions for creating ONNX models, including random MLPs and adjacency lists.

<a id="finn.util.create.hls_random_mlp_maker"></a>

#### hls\_random\_mlp\_maker

```python
def hls_random_mlp_maker(layer_spec: list[dict[str, Any]]) -> ModelWrapper
```

Create an MLP of given specification using HLSCustomOp instances.
Generate random weights/thresholds of appropriate size.

<a id="finn.util.create.hls_mlp_maker"></a>

#### hls\_mlp\_maker

```python
def hls_mlp_maker(layer_spec: list[dict[str, Any]]) -> ModelWrapper
```

Create an MLP of given specification using HLSCustomOp instances.

<a id="finn.util.create.adjacency_list"></a>

#### adjacency\_list

```python
def adjacency_list(
        model: ModelWrapper,
        filter_function: Callable[[Any], bool]) -> dict[str, list[str]]
```

Return adjacency list of nodes based on filter function.

<a id="finn.util.execution"></a>

---

## finn.util.data\_packing

Helpers for packing and unpacking FINN tensor data representations.

The runtime-relevant subset of this module is mirrored in ``finn_plus_driver.packing`` of
the separately published ``finn-plus-driver`` package, so that PYNQ boards do not have to
install the full compiler. Keep both sides in sync when changing either.

<a id="finn.util.data_packing.array2hexstring"></a>

#### array2hexstring

```python
def array2hexstring(array: npt.NDArray[Any],
                    dtype: BaseDataType,
                    pad_to_nbits: int,
                    prefix: str = "0x",
                    reverse: bool = False) -> str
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
def hexstring2npbytearray(hexstring: str,
                          remove_prefix: str = "0x") -> npt.NDArray[np.uint8]
```

Convert a hex string into a NumPy array of dtype uint8.

**Example**:

  hexstring2npbytearray("0f01") = array([15,  1], dtype=uint8)

<a id="finn.util.data_packing.npbytearray2hexstring"></a>

#### npbytearray2hexstring

```python
def npbytearray2hexstring(npbytearray: npt.NDArray[np.uint8],
                          prefix: str = "0x") -> str
```

Convert a NumPy array of uint8 dtype into a hex string.

**Example**:

  npbytearray2hexstring(array([15,  1], dtype=uint8)) = "0x0f01"

<a id="finn.util.data_packing.pack_innermost_dim_as_hex_string"></a>

#### pack\_innermost\_dim\_as\_hex\_string

```python
def pack_innermost_dim_as_hex_string(
        ndarray: npt.ArrayLike,
        dtype: BaseDataType,
        pad_to_nbits: int,
        reverse_inner: bool = False,
        prefix: str = "0x") -> npt.NDArray[np.str_]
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
def unpack_innermost_dim_from_hex_string(
        ndarray: npt.NDArray[Any],
        dtype: BaseDataType,
        out_shape: Sequence[int] | npt.NDArray[Any],
        packed_bits: int,
        reverse_inner: bool = False) -> npt.NDArray[Any]
```

Convert a NumPy array of hex strings into a FINN NumPy array by unpacking
the hex strings into the specified data type.

out_shape can be specified such that any padding in the packing dimension is
removed. If reverse_inner is set, the innermost unpacked dimension will be
reversed.

<a id="finn.util.data_packing.numpy_to_hls_code"></a>

#### numpy\_to\_hls\_code

```python
def numpy_to_hls_code(ndarray: npt.NDArray[Any],
                      dtype: BaseDataType,
                      hls_var_name: str,
                      pack_innermost_dim: bool = True,
                      no_decl: bool = False) -> str
```

Return C++ code representation of a numpy ndarray with FINN DataType
dtype, using hls_var_name as the resulting C++ variable name.

If pack_innermost_dim is specified, the innermost dimension of the ndarray
will be packed into a hex string using array2hexstring. If no_decl is
set to True, no variable name and type will be generated as part of the
emitted string.

<a id="finn.util.data_packing.npy_to_rtlsim_input"></a>

#### npy\_to\_rtlsim\_input

```python
def npy_to_rtlsim_input(input_file: npt.NDArray[Any] | str | Path,
                        input_dtype: BaseDataType,
                        pad_to_nbits: int,
                        reverse_inner: bool = True) -> list[int]
```

Convert the multidimensional NumPy array of integers (stored as floats)
from input_file into a flattened sequence of Python arbitrary-precision
integers, packing the innermost dimension.

See finn.util.basic.pack_innermost_dim_as_hex_string() for more info on how
the packing works. If reverse_inner is set, the innermost dimension will be
reversed prior to packing.

<a id="finn.util.data_packing.rtlsim_output_to_npy"></a>

#### rtlsim\_output\_to\_npy

```python
def rtlsim_output_to_npy(output: Sequence[int] | npt.NDArray[Any],
                         path: str | Path | None,
                         dtype: BaseDataType,
                         shape: Sequence[int] | npt.NDArray[Any],
                         packed_bits: int,
                         target_bits: int,
                         reverse_inner: bool = True) -> npt.NDArray[Any]
```

Convert a flattened sequence of Python arbitrary-precision integers
output into a NumPy array, saved as npy file at path.

Each arbitrary-precision integer is assumed to be a packed array of
targetBits-bit elements, which will be unpacked as the innermost dimension
of the NumPy array. If path is not None it will also be saved as a npy file.

<a id="finn.util.data_packing.finnpy_to_packed_bytearray"></a>

#### finnpy\_to\_packed\_bytearray

```python
def finnpy_to_packed_bytearray(
        ndarray: npt.ArrayLike,
        dtype: BaseDataType,
        reverse_inner: bool = False,
        reverse_endian: bool = False) -> npt.NDArray[np.uint8]
```

Given a numpy ndarray with FINN DataType dtype, pack the innermost
dimension and return the packed representation as an ndarray of uint8.

The packed innermost dimension will be padded to the nearest multiple
of 8 bits. The returned ndarray has the same number of dimensions as the
input.

Three packing paths are tried in order:
* whole-byte dtypes in a matching native container -> byte views/flips only
* 1-bit dtypes with no padding and both reverses -> direct np.packbits
* everything else -> general bit-level packing

Can return a non-contiguous ndarray. Use np.ascontiguousarray or np.copy to
make it contiguous.

<a id="finn.util.data_packing.finnpy_to_int_array"></a>

#### finnpy\_to\_int\_array

```python
def finnpy_to_int_array(ndarray: npt.NDArray[Any],
                        dtype: BaseDataType) -> npt.NDArray[Any]
```

Encode a float32 container ndarray into an unsigned-integer ndarray whose
values are the target_bits-wide bit pattern of each element. Container is the
smallest uint that fits target_bits.

<a id="finn.util.data_packing.int_array_to_packed_bytearray"></a>

#### int\_array\_to\_packed\_bytearray

```python
def int_array_to_packed_bytearray(int_array: npt.NDArray[Any],
                                  target_bits: int) -> npt.NDArray[np.uint8]
```

Pack the innermost dimension of an unsigned-integer ndarray into uint8
bytes, MSB-first with value 0 occupying the most significant bits and the
word left-padded to the nearest multiple of 8 bits.

<a id="finn.util.data_packing.packed_bytearray_to_finnpy"></a>

#### packed\_bytearray\_to\_finnpy

```python
def packed_bytearray_to_finnpy(
        packed_bytearray: npt.NDArray[np.uint8],
        dtype: BaseDataType,
        output_shape: Sequence[int],
        reverse_inner: bool = False,
        reverse_endian: bool = False) -> npt.NDArray[Any]
```

Given a packed numpy uint8 ndarray, unpack it into a FINN array of
given DataType.

output_shape must be specified to remove padding from the
packed dimension

<a id="finn.util.data_packing.prepare_values"></a>

#### prepare\_values

```python
def prepare_values(packed_bytearray: npt.NDArray[np.uint8],
                   dtype: BaseDataType, output_shape: Sequence[int],
                   reverse_inner: bool,
                   reverse_endian: bool) -> npt.NDArray[Any]
```

Unpack a byte array into an unsigned integer array with one element per value of `dtype`.

<a id="finn.util.data_packing.unsiged_array_to_signed"></a>

#### unsiged\_array\_to\_signed

```python
def unsiged_array_to_signed(data_array: npt.NDArray[Any],
                            bitsize: int) -> npt.NDArray[Any]
```

Sign-extend `bitsize`-bit unsigned values into a signed numpy integer array.

<a id="finn.util.data_packing.packed_bytearray_to_finnpy_fast"></a>

#### packed\_bytearray\_to\_finnpy\_fast

```python
def packed_bytearray_to_finnpy_fast(
        packed_bytearray: npt.NDArray[np.uint8], dtype: BaseDataType,
        output_shape: Sequence[int]) -> npt.NDArray[np.float32]
```

Reinterpret the byte array with the datatype's native numpy type and cast to float32.

<a id="finn.util.data_packing.data_prepared_to_finnpy_bipolar"></a>

#### data\_prepared\_to\_finnpy\_bipolar

```python
def data_prepared_to_finnpy_bipolar(
        data_prepared: npt.NDArray[Any]) -> npt.NDArray[np.float32]
```

Convert unpacked {0, 1} values into bipolar {-1, +1} float32 values.

<a id="finn.util.data_packing.data_prepared_to_finnpy_ternary"></a>

#### data\_prepared\_to\_finnpy\_ternary

```python
def data_prepared_to_finnpy_ternary(
        data_prepared: npt.NDArray[Any]) -> npt.NDArray[np.float32]
```

Convert unpacked 2-bit ternary values into {-1, 0, +1} float32 values.

<a id="finn.util.data_packing.data_prepared_to_finnpy_fixed"></a>

#### data\_prepared\_to\_finnpy\_fixed

```python
def data_prepared_to_finnpy_fixed(
        data_prepared: npt.NDArray[Any],
        dtype: BaseDataType) -> npt.NDArray[np.float32]
```

Convert unpacked fixed-point bit patterns into float32 values.

<a id="finn.util.data_packing.data_prepared_to_finnpy_int"></a>

#### data\_prepared\_to\_finnpy\_int

```python
def data_prepared_to_finnpy_int(
        data_prepared: npt.NDArray[Any],
        dtype: BaseDataType) -> npt.NDArray[np.float32]
```

Convert unpacked integer bit patterns into float32 values, sign-extending if signed.

<a id="finn.util.data_packing.packed_bytearray_to_finnpy_float"></a>

#### packed\_bytearray\_to\_finnpy\_float

```python
def packed_bytearray_to_finnpy_float(
        packed_bytearray: npt.NDArray[np.uint8],
        dtype: BaseDataType,
        reverse_inner: bool = False,
        reverse_endian: bool = False) -> npt.NDArray[np.float32]
```

Reinterpret the byte array as big-endian floats and return them as float32.

<a id="finn.util.data_packing.to_external_tensor"></a>

#### to\_external\_tensor

```python
def to_external_tensor(init: npt.NDArray[Any],
                       w_dtype: BaseDataType) -> npt.NDArray[np.uint8]
```

Return an appropriately formatted and packed numpy byte array for given
external parameter tensor.

<a id="finn.util.memutil"></a>

---

## finn.util.deprecated

Implements a decorator to mark functions as deprecated.

<a id="finn.util.deprecated.rT"></a>

#### rT

return type  # noqa: N816

<a id="finn.util.deprecated.pT"></a>

#### pT

parameters type  # noqa: N816

<a id="finn.util.deprecated.deprecated"></a>

#### deprecated

```python
def deprecated(func: Callable[pT, rT]) -> Callable[pT, rT]
```

Use this decorator to mark functions as deprecated.
Every time the decorated function runs, it will emit
a "deprecation" warning.

<a id="finn.util.logging"></a>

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

<a id="finn.util.exception.FINNNodeError"></a>

## FINNNodeError Objects

```python
class FINNNodeError(FINNUserError)
```

User-facing error that can be attributed to a single node of the model graph.

The message is available as ``msg`` (and via ``str()``), the name and the op type of the
node as ``node_name`` and ``op_type``. Both are ``None`` if the error could not be
attributed to a single node.

<a id="finn.util.exception.FINNNodeError.__init__"></a>

#### \_\_init\_\_

```python
def __init__(msg: str,
             node_name: str | None = None,
             op_type: str | None = None) -> None
```

Create a new FINNNodeError.

<a id="finn.util.exception.FINNUnsupportedOpError"></a>

## FINNUnsupportedOpError Objects

```python
class FINNUnsupportedOpError(FINNNodeError)
```

Error emitted if a node has no hardware mapping or no hardware implementation.

``unmapped_nodes`` is filled by the dataflow partitioning step with one entry per node
that is not mapped to a hardware layer, in the format of the ``unmapped_layer_report``
analysis (keys ``name``, ``op_type``, ``domain`` and ``position``). It is empty otherwise.

<a id="finn.util.exception.FINNUnsupportedOpError.__init__"></a>

#### \_\_init\_\_

```python
def __init__(msg: str,
             node_name: str | None = None,
             op_type: str | None = None,
             unmapped_nodes: list[dict[str, str]] | None = None) -> None
```

Create a new FINNUnsupportedOpError.

<a id="finn.util.exception.FINNFoldingError"></a>

## FINNFoldingError Objects

```python
class FINNFoldingError(FINNNodeError)
```

Error emitted if a folding (parallelization) configuration is illegal or cannot be
achieved.

``violations`` is filled by ``step_apply_folding_config``, which checks the whole model:
it maps the name of every node with an illegal folding to its message, and ``node_name``
and ``op_type`` describe the first of them. It is empty otherwise.

<a id="finn.util.exception.FINNFoldingError.__init__"></a>

#### \_\_init\_\_

```python
def __init__(msg: str,
             node_name: str | None = None,
             op_type: str | None = None,
             violations: dict[str, str] | None = None) -> None
```

Create a new FINNFoldingError.

<a id="finn.util.exception.FINNDataflowError"></a>

## FINNDataflowError Objects

```python
class FINNDataflowError(FINNInternalError)
```

(Internal) Errors regarding the dataflow, dataflow config, step resolution, etc.

<a id="finn.util.exception.FINNDataflowError.__init__"></a>

#### \_\_init\_\_

```python
def __init__(*args: object) -> None
```

Create a new FINNDataflowError.

<a id="finn.util.exception.FINNMultiFPGAError"></a>

## FINNMultiFPGAError Objects

```python
class FINNMultiFPGAError(FINNInternalError)
```

(Internal) Multi-FPGA error during one of the transformations.

<a id="finn.util.exception.FINNMultiFPGAError.__init__"></a>

#### \_\_init\_\_

```python
def __init__(*args: object) -> None
```

Create a new FINNMultiFPGAError.

<a id="finn.util.exception.FINNMultiFPGAUserError"></a>

## FINNMultiFPGAUserError Objects

```python
class FINNMultiFPGAUserError(FINNUserError)
```

(User) Multi-FPGA error during one of the transformations.

<a id="finn.util.exception.FINNMultiFPGAUserError.__init__"></a>

#### \_\_init\_\_

```python
def __init__(*args: object) -> None
```

Create a new FINNMultiFPGAUserError.

<a id="finn.util.exception.FINNMultiFPGAConfigError"></a>

## FINNMultiFPGAConfigError Objects

```python
class FINNMultiFPGAConfigError(FINNUserError)
```

(User) Multi-FPGA Error in the configuration or the model.

<a id="finn.util.exception.FINNMultiFPGAConfigError.__init__"></a>

#### \_\_init\_\_

```python
def __init__(*args: object) -> None
```

Create a new FINNMultiFPGAConfigError.

<a id="finn.util.exception.FINNMultiFPGAPartitionerError"></a>

## FINNMultiFPGAPartitionerError Objects

```python
class FINNMultiFPGAPartitionerError(FINNUserError)
```

(User) Multi-FPGA Error in the partitioning of the model.

<a id="finn.util.exception.FINNMultiFPGAPartitionerError.__init__"></a>

#### \_\_init\_\_

```python
def __init__(*args: object) -> None
```

Create a new FINNMultiFPGAPartitionerError.

<a id="finn.util.exception.FINNVitisLinkConfigError"></a>

## FINNVitisLinkConfigError Objects

```python
class FINNVitisLinkConfigError(FINNInternalError)
```

(Internal) An error appearing in a vitis link configuration when trying to
generate a script or config. May happen in both single- and multifpga cases.

<a id="finn.util.exception.FINNVitisLinkConfigError.__init__"></a>

#### \_\_init\_\_

```python
def __init__(*args: object) -> None
```

Create a new FINNVitisLinkConfigError.

<a id="finn.util.platforms"></a>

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

<a id="finn.templates"></a>

---

## finn.util.execution

Utility functions for executing ONNX models in FINN.

This module contains functions for executing parent models containing
StreamingDataflowPartition nodes and other execution-related utilities.

<a id="finn.util.execution.load_model_checkpoint"></a>

#### load\_model\_checkpoint

```python
def load_model_checkpoint(filename: str | Path) -> ModelWrapper
```

Load given .onnx file and return ModelWrapper.

**Arguments**:

- `filename` _str|Path_ - Path to the ONNX model file
  

**Returns**:

- `ModelWrapper` - Loaded model
  

**Raises**:

- `FileNotFoundError` - If the model file doesn't exist

<a id="finn.util.execution.execute_parent"></a>

#### execute\_parent

```python
def execute_parent(
        parent_path: str | Path,
        child_path: str | Path,
        input_tensor_npy: np.ndarray,
        return_full_ctx: bool = False) -> np.ndarray | dict[str, np.ndarray]
```

Execute parent model containing a single StreamingDataflowPartition by
replacing it with the model at child_path and return result.

**Arguments**:

- `parent_path` _str|Path_ - Path to the parent ONNX model file
- `child_path` _str|Path_ - Path to the child ONNX model file to replace the partition
- `input_tensor_npy` _numpy.ndarray_ - Input tensor data
- `return_full_ctx` _bool_ - If True, return full execution context,
  otherwise return only output tensor
  

**Returns**:

  numpy.ndarray or dict: Output tensor or full execution context

<a id="finn.util.verification"></a>

---

## finn.util.fifo\_cost

FPGA primitive cost of the consolidated RTL FIFO, for every FIFO sizing method.

Every FIFO sizing method of FINN+ (the distributed RTL simulation, the TEG based abstract
simulation and MILP, the live sizing on the board) trades FIFO depth against FPGA resources,
so they all need one answer to "what does a FIFO of depth *d* and width *W* cost once
``finn-rtllib/fifo/hdl/fifo.sv`` has built it?". This module gives that answer as a vector of
primitives (:class:`FIFOCost`), the depths at which that vector changes
(:func:`cost_breakpoints`: the candidate depths of any search, since no depth in between can be
cheaper) and one documented way of collapsing the vector into a scalar (:func:`scalarize`).

Sources
-------
The storage style and the implemented capacity are read off ``fifo.sv`` (``RAM_STYLE_EFF``,
``INIT_ABITS``, ``MEM_IMPL``, ``PIPE_DEPTH``, ``QDEPTH`` and ``DEPTH_ACTUAL``); the Python mirror
of the style ladder lives in :mod:`finn.util.resource_models` (``_resolve``, guarded against the
RTL by ``tests/fpgadataflow/test_fifo_ram_style_mirror.py``) and is reused here, not restated.
The LUT, RAMB18 and URAM288 counts are the fitted model of ``resource_models._fifo_cost``
(Vivado 2026.1 runs over all styles, widths 1..256, depths 2..262145; tiles exact, LUTs within a
few percent), which ``StreamingFIFO.get_fifo_cost()`` also uses, so the sizing searches and the
resource estimation report of a build agree by construction. The flip-flop count is not fitted:
it is the register inventory of ``fifo.sv`` (see :func:`ff_estimate`), with the read pipeline
stages that the memory primitives absorb discounted.

Depth convention
----------------
``depth`` is always the ``DEPTH`` parameter of ``fifo.sv``, i.e. the ``depth`` attribute of the
``StreamingFIFO`` node and the value in ``fifo_config.json``. The live sizing driver's capacity
register is one less (``fifo_depth_offset``); its cost tables are evaluated at register plus
offset (see ``make_driver.MakePYNQDriver._write_fifo_cost_tables``).

Integration with ``fifo_depth_search`` (branch ``feature/fifo_sizing_model``)
----------------------------------------------------------------------------
The TEG branch factors the cost model and the candidate ladder of the distributed simulation
into ``finn/transformation/fpgadataflow/fifo_depth_search.py``. It can switch to this module
with the following mapping (``w`` the stream width, ``upper`` the known-good starting depth):

- ``calculate_srl16e_luts(d, w)``, ``calculate_bram_blocks(d, w)``, ``calculate_uram_blocks(d,
  w)`` and ``max_qsrl_depth`` → ``fifo_cost(d, w, style, versal)`` (vector) and
  ``scalarize(...)`` (scalar); the style comes from the node's ``ram_style`` and the ladder of
  ``fifo.sv`` decides, there is no fixed LUTRAM/BRAM boundary any more.
- ``calculate_*_depth_range`` / ``get_valid_block_counts`` / ``candidate_depths(w, upper,
  max_qsrl_depth)`` → ``cost_breakpoints(w, upper, style, versal)`` (every depth that is the
  largest of a constant-cost step, ``upper`` included); ``monotone_steps`` drops the steps a
  deeper one dominates under the chosen weights, which is what a search that may only move
  up wants.
- ``round_up_to_full_bram_block(d, w, max_qsrl_depth)`` → ``realize_depth(d, w, style,
  versal, weights)``: the largest depth with the cheapest cost among all depths ``>= d``.
- ``minimize_fifo_depth``'s fixed sequence "32, then 256, then BRAM block counts" becomes a
  binary search over ``cost_breakpoints`` (equal-cost depths need not be tested) or, with
  ``monotone_steps``, a search whose cost is non-decreasing in the candidate index.
- ``needs_minimization`` and ``effective_capacity`` are unchanged (capacity equals depth).

What changes in the results: (1) a FIFO narrower than 5 bits is LUTRAM at every depth in
``fifo.sv`` (``DATA_WIDTH < 5``), so the old "above 256 it is BRAM" rounding to 4096-entry
blocks is replaced by LUTRAM steps of powers of two; (2) depths above 2028 with ``auto`` are
URAM, which the old model never counted (its BRAM tiles above 2028 were fictitious; on a part
without URAM Vivado falls back to BRAM, see ``resource_models._resolve``); (3) the LUTRAM
tier has steps at every power of two of ``depth - 1`` rather than every 32 entries, and the
shift tier is only used up to depth 33 (64 for words narrower than 12 bits); (4) the BRAM tier
has sub-steps where ``fifo.sv`` splits a non-power-of-two depth into a lo and a hi memory
space, so a depth just above a power of two costs more LUTs (hi space in LUTRAM) or more tiles
than the power of two itself; the dominated steps are removed by ``monotone_steps``.

<a id="finn.util.fifo_cost.RESOURCES"></a>

#### RESOURCES

Order of the primitives in the cost vector (and in the exported driver tables).

<a id="finn.util.fifo_cost.STYLES"></a>

#### STYLES

Storage styles a ``StreamingFIFO`` node may request; "auto" lets ``fifo.sv`` decide.

<a id="finn.util.fifo_cost.MIN_DEPTH"></a>

#### MIN\_DEPTH

Smallest FIFO ``fifo.sv`` builds (``DEPTH < 2`` is an elaboration error).

<a id="finn.util.fifo_cost.BRAM18_BITS"></a>

#### BRAM18\_BITS

Bits of one RAMB18 and one URAM288 (the URAM is 16 RAMB18 worth of bits).

<a id="finn.util.fifo_cost.URAM_PER_BRAM18"></a>

#### URAM\_PER\_BRAM18

Fallback LUT equivalents of one RAMB18 / URAM288 for :func:`capacity_weights` when the
device has none of that primitive; see there.

<a id="finn.util.fifo_cost.FIFOCost"></a>

## FIFOCost Objects

```python
@dataclass(frozen=True)
class FIFOCost()
```

Primitives one FIFO instance occupies: LUTs, flip-flops, RAMB18 tiles and URAM288s.

A RAMB36 is two RAMB18 tiles (``bram36``). The vector is kept as is everywhere so that
the way it is collapsed into one number (:func:`scalarize`) can be changed later.

<a id="finn.util.fifo_cost.FIFOCost.bram36"></a>

#### bram36

```python
@property
def bram36() -> float
```

RAMB36 equivalents (two RAMB18 tiles each).

<a id="finn.util.fifo_cost.FIFOCost.as_tuple"></a>

#### as\_tuple

```python
def as_tuple() -> tuple[int, int, int, int]
```

Return the vector in :data:`RESOURCES` order.

<a id="finn.util.fifo_cost.FIFOCost.as_dict"></a>

#### as\_dict

```python
def as_dict() -> dict[str, int]
```

Return the vector keyed by :data:`RESOURCES`.

<a id="finn.util.fifo_cost.FIFOCost.__add__"></a>

#### \_\_add\_\_

```python
def __add__(other: "FIFOCost") -> "FIFOCost"
```

Component-wise sum (the cost of several FIFOs).

<a id="finn.util.fifo_cost.FIFOCost.from_sequence"></a>

#### from\_sequence

```python
@classmethod
def from_sequence(cls, values: Sequence[float]) -> "FIFOCost"
```

Build from a sequence in :data:`RESOURCES` order.

<a id="finn.util.fifo_cost.FIFOGeometry"></a>

## FIFOGeometry Objects

```python
@dataclass(frozen=True)
class FIFOGeometry()
```

How ``fifo.sv`` lays out a FIFO of a given depth, width and resolved style.

All fields are the module's localparams of the same name:

- ``style``: ``RAM_STYLE_EFF`` in FINN vocabulary (srl, distributed, block, ultra).
- ``capacity``: ``DEPTH_ACTUAL``, the implemented capacity, which exceeds ``depth`` for
  shift registers below four stages and for memory backings rounded up to primitives.
- ``count_width``: ``COUNT_WIDTH`` of the occupancy counter.
- ``srl_depth`` / ``srl_stages``: ``DEPTH_IMPL`` of the shift path and the SRLC32E stages
  it needs (0 for the other styles).
- ``lutram_rows``: ``MEM_SIZE`` of the distributed path (0 for the other styles).
- ``abits_lo`` / ``abits_hi`` / ``mem_impl`` / ``pipe_depth`` / ``qdepth``: ``ABITS``,
  ``MEM_IMPL``, ``PIPE_DEPTH`` and ``QDEPTH`` of the memory path (0 for the other styles).

<a id="finn.util.fifo_cost.FIFOGeometry.is_memory"></a>

#### is\_memory

```python
@property
def is_memory() -> bool
```

Whether the FIFO is backed by BRAM or URAM.

<a id="finn.util.fifo_cost.resolve_style"></a>

#### resolve\_style

```python
def resolve_style(depth: int,
                  width: int,
                  requested_style: str = "auto",
                  versal: bool = False) -> str
```

Return the storage style ``fifo.sv`` elaborates for a request (``RAM_STYLE_EFF``).

Mirrors ``fifo.sv``'s ladder exactly: a depth of at most 33 is always a shift register
(``srl``), then an explicit request is honoured, ``auto`` takes a shift register up to 64
for words narrower than 12 bits, LUTRAM (``distributed``) up to 257 or for words narrower
than 5 bits at any depth, BRAM (``block``) up to 2028 and URAM (``ultra``) beyond. The
decision does not depend on the part (``fifo.sv`` cannot see it), ``versal`` is accepted
for API symmetry with :func:`fifo_cost` only. Delegates to ``resource_models._resolve``,
the single mirror of the RTL that is tested against ``fifo.sv``.

<a id="finn.util.fifo_cost.geometry"></a>

#### geometry

```python
def geometry(depth: int,
             width: int,
             style: str = "auto",
             versal: bool = False) -> FIFOGeometry
```

Return the ``fifo.sv`` layout of a FIFO: resolved style, capacity and memory decomposition.

Reads off ``fifo.sv``: ``DEPTH_IMPL = DEPTH > 4 ? DEPTH-1 : 4`` for the shift path (one
slot lives in the output register, minimum four stages), ``MEM_SIZE = 2**clog2(DEPTH-1)``
for LUTRAM, and for the memory path ``DEPTH_REQ = DEPTH - QDEPTH - 1`` (``QDEPTH`` 16 for
URAM, whose output queue holds that many, else 0), ``INIT_ABITS`` (a lo space of
``2**lo`` rows, optionally a hi space of ``2**hi`` rows when that saves a primitive),
``PIPE_DEPTH = 2`` for BRAM and ``3 + (2**lo - 1) // 8192`` for URAM, and
``DEPTH_ACTUAL = MEM_IMPL + PIPE_DEPTH + QDEPTH + 1``.

<a id="finn.util.fifo_cost.ff_estimate"></a>

#### ff\_estimate

```python
def ff_estimate(geom: FIFOGeometry) -> int
```

Flip-flops of a FIFO: the register inventory of ``fifo.sv``, not fitted.

Counted per style from the RTL (``W`` the width, ``cw`` the occupancy counter width):

- every style: ``Count`` and ``MaxCount`` of the occupancy monitor, ``2 * cw``;
- shift: ``Ptr`` (``clog2(DEPTH_IMPL) + 1`` bits), ``Rdy``, ``Vld`` and the output
  register ``B`` (``W``); the shift register itself is in SRLC32E LUTs;
- distributed: ``WrPtr``/``RdPtr`` (``ABITS`` each), ``Credit``/``Fill``
  (``clog2(MEM_DEPTH) + 1`` each), ``Vld``, ``B`` (``W``); the array is LUTRAM;
- block/ultra: ``WrPtr``/``RdPtr`` (``ABITS.lo + (ABITS.hi != 0)`` each), ``Credit``/
  ``Fill`` (``clog2(MEM_IMPL) + 1`` each), the ``OVld`` pipeline (``PIPE_DEPTH``) and,
  with a hi space, the ``OSelLo`` pipeline (``PIPE_DEPTH``) and its data pipeline. The
  ``ODatLo`` data pipeline is ``PIPE_DEPTH * W`` registers in the RTL, of which the
  primitive's own output register absorbs one stage for BRAM and the cascade and output
  registers two stages for URAM (``resource_models`` fits the further URAM stages as SRL
  LUTs, so they are not counted here); a hi space is charged one stage of ``W``;
- ultra additionally: ``QCredit`` (``clog2(QDEPTH + 1) + 1``) and the output queue, a
  recursive depth-17 shift FIFO whose own occupancy monitor is unconnected and trimmed:
  ``Ptr`` (5), ``Rdy``, ``Vld``, ``B`` (``W``).

<a id="finn.util.fifo_cost.fifo_cost"></a>

#### fifo\_cost

```python
def fifo_cost(depth: int,
              width: int,
              style: str = "auto",
              versal: bool = False) -> FIFOCost
```

Return the primitives a ``fifo.sv`` instance of this depth, width and requested style costs.

``width`` is the padded stream width (a multiple of 8 for AXI streams,
``get_instream_width_padded()``), the width the RTL is instantiated with. LUT, RAMB18 and
URAM288 counts are ``resource_models._fifo_cost`` evaluated at the style
:func:`resolve_style` predicts, the flip-flops :func:`ff_estimate`. ``versal`` selects the
Versal aspect tables and the Versal-specific LUT terms of the fitted model. A depth below
:data:`MIN_DEPTH` costs nothing (``fifo.sv`` does not build it; ``set_fifo_depths`` leaves
depth-0 placeholders on parameter inputs).

<a id="finn.util.fifo_cost.cost_steps"></a>

#### cost\_steps

```python
def cost_steps(width: int,
               max_depth: int,
               style: str = "auto",
               versal: bool = False) -> list[tuple[int, FIFOCost]]
```

Return the cost ladder up to ``max_depth``: ``(largest depth of the step, cost)`` per step.

Consecutive depths with the same cost vector form one step; the list is ascending in
depth, starts with the step containing :data:`MIN_DEPTH` and ends with the step containing
``max_depth`` (whose recorded depth is ``max_depth`` itself, even if the step would extend
beyond). Any search that may pick a depth freely within a step should pick the largest
one: same cost, most slack.

<a id="finn.util.fifo_cost.cost_breakpoints"></a>

#### cost\_breakpoints

```python
def cost_breakpoints(width: int,
                     max_depth: int,
                     style: str = "auto",
                     versal: bool = False) -> list[int]
```

Return the depths at which the cost vector changes: the largest depth of every step.

This is the candidate set of a depth search: a depth strictly inside a step costs the
same as the step's largest depth and is never preferable. ``max_depth`` is always the last
entry (the search's known-good starting depth stays a candidate).

<a id="finn.util.fifo_cost.capacity_weights"></a>

#### capacity\_weights

```python
def capacity_weights(lut: int, ff: int, bram18: int,
                     uram: int) -> dict[str, float]
```

Weights that express every primitive in LUT equivalents of a device's capacity.

``weight[r] = lut / capacity[r]``: a FIFO's scalar cost is then the sum over the
primitives of the fraction of the device it occupies, in units of LUTs (so that a LUT has
weight 1 and the numbers remain readable). A primitive the device does not have (``uram``
of a Zynq-7000, where Vivado backs an ``ultra`` array with BRAM) is charged the BRAM bits
it displaces: :data:`URAM_PER_BRAM18` RAMB18 tiles.

<a id="finn.util.fifo_cost.DEFAULT_WEIGHTS"></a>

#### DEFAULT\_WEIGHTS

Default weights of :func:`scalarize`: the capacity of a ZU7EV (ZCU104, the usual live
sizing target) from ``finn.util.platforms.ZU7EV_Platform``: 230000 LUTs, 460000 FFs,
610 RAMB18, 92 URAM288, i.e. 1 RAMB18 = 377 LUTs and 1 URAM288 = 2500 LUTs.
:func:`device_weights` derives the same for another part.

<a id="finn.util.fifo_cost.device_weights"></a>

#### device\_weights

```python
def device_weights(fpgapart: str | None = None,
                   board: str | None = None) -> dict[str, float]
```

Capacity weights of a target, from ``finn.util.platforms``; the defaults otherwise.

Looks the board up in the platform table (``platforms.platforms``), or, failing that, any
board there built on the same device as ``fpgapart`` (an RFSoC2x2 shares the ZU28DR of
the ZCU111), and uses the compute resources of one SLR. A target without a table entry
gets :data:`DEFAULT_WEIGHTS`. The result also carries the source of the numbers under
``"source"`` so a report can say which device the scalar cost refers to.

<a id="finn.util.fifo_cost.scalarize"></a>

#### scalarize

```python
def scalarize(cost: FIFOCost,
              weights: dict[str, float] | None = None) -> float
```

Collapse a cost vector into one number: the weighted sum over the primitives.

The default weighting (:data:`DEFAULT_WEIGHTS`) charges each primitive the fraction of
the device it takes, scaled to LUT equivalents, which is the only consolidation that
treats "one more URAM" and "300 more LUTs" as the comparable things they are on the
device the design must fit on; a plain bit count (the live driver's previous metric)
cannot see that a depth-2029 FIFO in one URAM is cheaper than a depth-2028 FIFO in eight
RAMB18. The weights are explicit so that a search can use the capacity of its actual
target (:func:`device_weights`) or, say, zero out flip-flops. The sum is additive over
FIFOs, which the exact searches need for their incremental cost updates; the vector
itself stays available for a different consolidation.

<a id="finn.util.fifo_cost.monotone_steps"></a>

#### monotone\_steps

```python
def monotone_steps(
        steps: Sequence[tuple[int, FIFOCost]],
        weights: dict[str, float] | None = None) -> list[tuple[int, FIFOCost]]
```

Return the steps of a ladder that no deeper step undercuts under the given weights.

The scalar cost of ``fifo.sv`` is not monotone in the depth (a URAM FIFO just above 2028
can be cheaper than the BRAM FIFO just below, a power-of-two BRAM depth cheaper than the
one with a small hi space above it). A sizing search whose feasibility is monotone in the
depth can always replace a depth by any deeper one, so the cost it should minimise is the
*envelope* ``min(cost(d') for d' >= d)``; its steps are exactly the undominated ones
returned here (ascending depth, strictly ascending scalar cost). The search's candidate
depths are these; :func:`realize_depth` maps any other depth onto them.

<a id="finn.util.fifo_cost.realize_depth"></a>

#### realize\_depth

```python
def realize_depth(depth: int,
                  width: int,
                  style: str = "auto",
                  versal: bool = False,
                  weights: dict[str, float] | None = None,
                  max_depth: int | None = None) -> int
```

Return the depth to build for a FIFO that needs at least ``depth``: the cheapest at or above.

Searches ``[depth, max_depth]`` (default: up to the next larger power of two times four,
enough to reach the next URAM step) for the smallest scalar cost and returns the largest
depth of that step, i.e. the depth with the most slack at that cost. Replaces the
distributed simulation's rounding to full BRAM blocks.

<a id="finn.util.fifo_cost.cost_table"></a>

#### cost\_table

```python
def cost_table(width: int,
               max_depth: int,
               style: str = "auto",
               versal: bool = False) -> dict
```

Return the ladder of one FIFO as plain JSON data: ``{"width", "ram_style", "steps"}``.

``steps`` is ``[[largest depth of the step, [lut, ff, bram18, uram]], ...]`` in
:data:`RESOURCES` order, as :func:`cost_steps` returns it. ``MakePYNQDriver`` writes one
such table per FIFO into the driver's ``settings.json`` (``fifo_cost_tables``), where the
live sizing driver, which runs without finn, looks its primitive cost up.

<a id="finn.util.settings"></a>

---

## finn.util.fpgadataflow

Utility functions for working with fpgadataflow nodes in ONNX graphs.

<a id="finn.util.fpgadataflow.is_mlo"></a>

#### is\_mlo

```python
def is_mlo(model: ModelWrapper) -> bool
```

Return True if the model is an MLO model (contains FINNLoop), False otherwise.

<a id="finn.util.fpgadataflow.is_fpgadataflow_node"></a>

#### is\_fpgadataflow\_node

```python
def is_fpgadataflow_node(node: NodeProto | None) -> bool
```

Return True if given node is fpgadataflow node. Otherwise False.

<a id="finn.util.fpgadataflow.is_hls_node"></a>

#### is\_hls\_node

```python
def is_hls_node(node: NodeProto | None) -> bool
```

Return True if given node is hls node. Otherwise False.

<a id="finn.util.fpgadataflow.is_rtl_node"></a>

#### is\_rtl\_node

```python
def is_rtl_node(node: NodeProto | None) -> bool
```

Return True if given node is rtl node. Otherwise False.

<a id="finn.util.fpgadataflow.get_submodel"></a>

#### get\_submodel

```python
def get_submodel(node: NodeProto) -> tuple[ModelWrapper, Path]
```

Try to retrieve the submodel (and its path) of a StreamingDataflowPartition
node. If the node is not an SDP or the `model` metadata prop does not exist,
or the path does not point to a file, an error is raised.

<a id="finn.util.fpgadataflow.get_device_id"></a>

#### get\_device\_id

```python
def get_device_id(node: NodeProto) -> int | None
```

Return the node's device ID. If no nodeattribute exists returns None.

<a id="finn.util.fpgadataflow.set_device_id"></a>

#### set\_device\_id

```python
def set_device_id(node: NodeProto, value: int) -> None
```

Set the device_id nodeattribute of the given node.

<a id="finn.util.fpgadataflow.get_input_nodes"></a>

#### get\_input\_nodes

```python
def get_input_nodes(model: ModelWrapper) -> list[tuple[NodeProto, int]]
```

Return a list of all input nodes (no predecessors) and their indices in the graph.

<a id="finn.util.fpgadataflow.get_output_nodes"></a>

#### get\_output\_nodes

```python
def get_output_nodes(model: ModelWrapper) -> list[tuple[NodeProto, int]]
```

Return a list of all input nodes (no successors) and their indices in the graph.

<a id="finn.util.fpgadataflow.check_all_sdp_nodes"></a>

#### check\_all\_sdp\_nodes

```python
def check_all_sdp_nodes(model: ModelWrapper) -> None
```

Verify that all nodes are SDP nodes.

<a id="finn.util.fpgadataflow.get_vitis_xo"></a>

#### get\_vitis\_xo

```python
def get_vitis_xo(node: NodeProto) -> Path
```

Get the path to the XO file of the submodel of the given node. Raises an error if the
path does not point to an existing file or the metadata prop does not exist.
The path to the xo must not necessarily point to an existing file.

<a id="finn.util.fpgadataflow.detect_hls_rtl_dsp_conflict"></a>

#### detect\_hls\_rtl\_dsp\_conflict

```python
def detect_hls_rtl_dsp_conflict(
        model: ModelWrapper,
        check_subgraphs: bool = True) -> tuple[bool, list[str], list[str]]
```

Detect if model contains both floating-point HLS ops and RTL LayerNorm.

This combination causes incorrect simulation results in xsim due to DSP
primitive initialization conflicts. The hardware is correct - only
simulation is affected.

HLS ops that use floating-point and trigger the conflict:
- HLS Elementwise ops with FLOAT32 datatypes
- LayerNorm_hls (uses hls::rsqrt)
- Requant_hls with FLOAT32 input

**Arguments**:

- `model` - ModelWrapper to check
- `check_subgraphs` - If True, also check inside FINNLoop bodies
  

**Returns**:

  Tuple of (has_conflict, hls_fp_ops, rtl_dsp_ops)

<a id="finn.util.fpgadataflow.warn_hls_rtl_dsp_conflict"></a>

#### warn\_hls\_rtl\_dsp\_conflict

```python
def warn_hls_rtl_dsp_conflict(model: ModelWrapper,
                              verification_type: str,
                              output_dir: str | Path | None = None) -> bool
```

Check for HLS+RTL DSP conflict and issue a warning if detected.

Used before running rtlsim verification: when the model contains both HLS
floating-point ops and RTL LayerNorm, xsim produces incorrect results due
to conflicting DSP primitive initializations.

Returns True if a conflict was detected (and verification should be skipped).

<a id="finn.util.exception_snapshot"></a>

---

## finn.util.hbm\_mock

Dummy class to mock the HBM interface for simulation purposes.

<a id="finn.util.hbm_mock.HBMDummy"></a>

## HBMDummy Objects

```python
class HBMDummy()
```

Dummy class to mock the HBM interface for simulation purposes.

<a id="finn.util.hbm_mock.HBMDummy.__init__"></a>

#### \_\_init\_\_

```python
def __init__(name: str, addr_width: int, data_width: int,
             codegen_dir: Path) -> None
```

Initialize the dummy HBM interface.

Parameters
----------
name : str
    Name of the HBM interface
addr_width : int
    Width of the address bus in bits
data_width : int
    Width of the data bus in bits
codegen_dir : Path
    Directory where the generated HDL code should be saved

<a id="finn.util.hbm_mock.HBMDummy.generate_hdl"></a>

#### generate\_hdl

```python
def generate_hdl() -> None
```

Render the mock HBM HDL template into the code generation directory.

<a id="finn.util.hbm_mock.HBMDummy.code_generation_ipi"></a>

#### code\_generation\_ipi

```python
def code_generation_ipi() -> list[str]
```

Code generation for IP integration.

<a id="finn.util.hbm_mock.HBMDummy.code_clk_rst"></a>

#### code\_clk\_rst

```python
def code_clk_rst() -> list[str]
```

Code generation for clock and reset signals.

<a id="finn.util.config"></a>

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

<a id="finn.util.resources"></a>

---

## finn.util.logging

Handle logging related functionality.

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

<a id="finn.util.logging.ThreadsafeProgressDisplay"></a>

## ThreadsafeProgressDisplay Objects

```python
class ThreadsafeProgressDisplay()
```

Small helper to display multithreaded display bars.
Logging has to be disabled before usage.

<a id="finn.util.logging.ThreadsafeProgressDisplay.__init__"></a>

#### \_\_init\_\_

```python
def __init__(tasks: list[str], totals: list[int | float],
             descriptions: list[str]) -> None
```

Create a new progress display.

<a id="finn.util.logging.ThreadsafeProgressDisplay.start"></a>

#### start

```python
def start() -> None
```

Start the display.

<a id="finn.util.logging.ThreadsafeProgressDisplay.update"></a>

#### update

```python
def update(task: str,
           value: float | None = None,
           total: float | None = None) -> None
```

Update a value and the progress bar. If the task does not exist do nothing.
This is practical, because it means any method can update the progressbar
without any danger. Just the initially calling method must create a fitting display object.

If value is None, the value is incremented once.

<a id="finn.util.logging.ThreadsafeProgressDisplay.stop"></a>

#### stop

```python
def stop() -> None
```

Stop the display.

<a id="finn.util.logging.ThreadsafeProgressDisplay.__enter__"></a>

#### \_\_enter\_\_

```python
def __enter__() -> None
```

Enter the context and start the display.

<a id="finn.util.logging.ThreadsafeProgressDisplay.__exit__"></a>

#### \_\_exit\_\_

```python
def __exit__(tp: type[BaseException] | None, vl: BaseException | None,
             tb: TracebackType | None) -> None
```

Exit the context and stop the display.

<a id="finn.util.create"></a>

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

<a id="finn.util.multiprocessing"></a>

---

## finn.util.multiprocessing

Multiprocessing start method configuration for FINN.

``fork`` is unsafe in a process that has already loaded threaded native libraries
(PyTorch, ONNX Runtime, Vivado tooling), and Python is moving away from it as the
default. FINN therefore selects a start method that creates a fresh interpreter,
which is set once per process before any pool or worker is created.

<a id="finn.util.multiprocessing.get_configured_start_method"></a>

#### get\_configured\_start\_method

```python
def get_configured_start_method() -> str
```

Return the configured start method, defaulting to spawn.

<a id="finn.util.multiprocessing.configure_start_method"></a>

#### configure\_start\_method

```python
def configure_start_method(start_method: str | None = None) -> str
```

Set the process-wide multiprocessing start method and return it.

This must run before any pool or child process is created, while the process is
still single-threaded, so that the start method is in effect for every later
``multiprocessing`` call, including those made by libraries such as ``qonnx``.

**Arguments**:

- `start_method` - Start method to use. If None, resolved from the environment.
  

**Returns**:

  The start method now in effect.

<a id="finn.util.resource_models"></a>

---

## finn.util.onnxscript\_helpers

Helpers for manipulating ONNX Script IR graphs in FINN.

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

<a id="finn.util.onnxscript_helpers.SubGraphView.__init__"></a>

#### \_\_init\_\_

```python
def __init__(graph: ir.Graph,
             name: str,
             nodes: list[ir.Node],
             include_initializers: bool = False) -> None
```

Initialize a subgraph view over the selected nodes.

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

<a id="finn.util.onnxscript_helpers.PytorchMetadataNode.__init__"></a>

#### \_\_init\_\_

```python
def __init__(node: ir.Node) -> None
```

Wrap a node and parse exporter metadata when present.

<a id="finn.util.onnxscript_helpers.PytorchMetadataNode.check_node_metadata_exists"></a>

#### check\_node\_metadata\_exists

```python
def check_node_metadata_exists() -> bool
```

Return True if the required PyTorch metadata keys are present.

<a id="finn.util.onnxscript_helpers.PytorchMetadataNode.is_last_level"></a>

#### is\_last\_level

```python
def is_last_level(level: int) -> bool
```

Return True if the provided level is the last metadata entry.

<a id="finn.util.onnxscript_helpers.PytorchMetadataNode.get_instance_name"></a>

#### get\_instance\_name

```python
def get_instance_name(depth: int = 0) -> str | None
```

Return the instance name at the given depth, if available.

<a id="finn.util.onnxscript_helpers.PytorchMetadataNode.get_class_name"></a>

#### get\_class\_name

```python
def get_class_name(depth: int = 0) -> str | None
```

Return the class name at the given depth, if available.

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

<a id="finn.util.onnxscript_helpers.PytorchHierarchyNode.__init__"></a>

#### \_\_init\_\_

```python
def __init__() -> None
```

Initialize an empty hierarchy node.

<a id="finn.util.onnxscript_helpers.PytorchHierarchyNode.print_hierarchy"></a>

#### print\_hierarchy

```python
def print_hierarchy(instance_hierarchy: list[str] | None = None) -> None
```

Print the module hierarchy and nodes to stdout.

<a id="finn.util.onnxscript_helpers.PytorchHierarchyNode.get_unwrapped_nodes"></a>

#### get\_unwrapped\_nodes

```python
def get_unwrapped_nodes() -> list[ir.Node]
```

Return the underlying IR nodes stored in this hierarchy node.

<a id="finn.util.onnxscript_helpers.PytorchHierarchyNode.hierarchy_matches"></a>

#### hierarchy\_matches

```python
def hierarchy_matches(search_hierarchy: list[str],
                      instance_hierarchy: list[str] | None = None) -> bool
```

Return True if the instance path matches the search prefix.

<a id="finn.util.onnxscript_helpers.PytorchHierarchyNode.get_nodes"></a>

#### get\_nodes

```python
def get_nodes(search_hierarchy: list[str],
              instance_hierarchy: list[str] | None = None) -> list[ir.Node]
```

Return all IR nodes under the matched hierarchy path.

<a id="finn.util.onnxscript_helpers.PytorchHierarchyNode.add_node"></a>

#### add\_node

```python
def add_node(node: PytorchMetadataNode | ir.Node, level: int = 0) -> bool
```

Insert a node into the hierarchy, creating children as needed.

<a id="finn.util.onnxscript_helpers.direct_convert_ir_graph_to_pattern"></a>

#### direct\_convert\_ir\_graph\_to\_pattern

```python
def direct_convert_ir_graph_to_pattern(graph: ir.Graph) -> GraphPattern
```

Convert an IR graph into an ONNX Script ``GraphPattern``.

The conversion walks nodes in order, mapping each IR ``Value`` to the
corresponding ``ValuePattern``/``NodeOutputPattern`` produced by the
pattern builder. The resulting pattern preserves input/output ordering and
captures every constructed operator so it can later drive rewrite rules.

<a id="finn.util.onnxscript_helpers.remove_input_from_node"></a>

#### remove\_input\_from\_node

```python
def remove_input_from_node(node: ir.Node, inp: ir.Value) -> None
```

Remove a single input value from a node and update usages.

<a id="finn.util.onnxscript_helpers.same"></a>

#### same

```python
def same(input_list: tuple[ir.Value | None, ...]) -> bool
```

Return True if all values in the tuple are identical.

<a id="finn.util.onnxscript_helpers.vdisconnect"></a>

#### vdisconnect

```python
def vdisconnect(value: ir.Value) -> ir.Value
```

Clear graph connectivity metadata from a value.

<a id="finn.util.onnxscript_helpers.is_fpgadataflow_onnxir_node"></a>

#### is\_fpgadataflow\_onnxir\_node

```python
def is_fpgadataflow_onnxir_node(node: ir.Node) -> bool
```

Return True if given node is fpgadataflow node. Otherwise False.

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

<a id="finn.util.onnxscript_helpers.ReplacementPatternGraph.__init__"></a>

#### \_\_init\_\_

```python
def __init__(ir_graph: ir.Graph) -> None
```

Store the IR graph to materialize during rewrite.

<a id="finn.util.onnxscript_helpers.ReplacementPatternGraph.get_replacement"></a>

#### get\_replacement

```python
def get_replacement(match: MatchResult) -> ReplacementSubgraph | None
```

Build the replacement subgraph for a successful match.

<a id="finn.util.onnxscript_helpers.find_nodes_of_optype"></a>

#### find\_nodes\_of\_optype

```python
def find_nodes_of_optype(graph: ir.Graph, layername: str) -> list[ir.Node]
```

Return all nodes matching the requested op type.

<a id="finn.util.onnxscript_helpers.build_constant_from_tensor"></a>

#### build\_constant\_from\_tensor

```python
def build_constant_from_tensor(name: str, tensor: ir.Tensor) -> ir.Node
```

Create a Constant node holding the provided tensor.

<a id="finn.util.onnxscript_helpers.build_concat_node_from_inputs"></a>

#### build\_concat\_node\_from\_inputs

```python
def build_concat_node_from_inputs(
        inputs: tuple[ir.Value | None, ...]) -> ir.Node
```

Build a Concat node that joins the provided inputs along axis 0.

<a id="finn.util.onnxscript_helpers.build_reshape_node"></a>

#### build\_reshape\_node

```python
def build_reshape_node(inp: ir.Value, reshape_shape: ir.Value) -> ir.Node
```

Build a Reshape node using the provided shape value.

<a id="finn.util.onnxscript_helpers.tensor_type_to_finn_datatype_string"></a>

#### tensor\_type\_to\_finn\_datatype\_string

```python
def tensor_type_to_finn_datatype_string(
    tensor_type: ir.TensorType
) -> Literal["FLOAT32", "INT8", "INT16", "INT32", "INT64", "UINT8", "UINT16",
             "UINT32", "UINT64", "BOOL"]
```

Map an ONNX Script tensor type to a FINN datatype string.

<a id="finn.util.hls"></a>

---

## finn.util.platforms

FPGA platform resource definitions and floorplanning constraints.

<a id="finn.util.platforms.Platform"></a>

## Platform Objects

```python
class Platform()
```

Base class for platform resource and interconnect models.

<a id="finn.util.platforms.Platform.__init__"></a>

#### \_\_init\_\_

```python
def __init__(
    nslr: int = 1,
    ndevices: int = 1,
    sll_count: list[list[int]] | None = None,
    hbm_slr: int = -1,
    ddr_slr: list[int] | None = None,
    eth_slr: int = 0,
    eth_gbps: int = 0,
    qsfp_slr: str | None = None,
    pcie_slr: int | None = None,
    limits: NDArray[np.float64] = DEFAULT_RES_LIMITS,
    avg_constraints: list[tuple[tuple[int, ...],
                                float]] = DEFAULT_AVG_CONSTRAINTS
) -> None
```

Initialize platform parameters and resource constraints.

<a id="finn.util.platforms.Platform.compute_resources"></a>

#### compute\_resources

```python
@property
@abstractmethod
def compute_resources() -> list[list[int]]
```

Return per-SLR compute resources as [LUT, FF, BRAM_18K, URAM, DSP].

<a id="finn.util.platforms.Platform.guide_resources"></a>

#### guide\_resources

```python
@property
def guide_resources() -> list[list[int]]
```

Return per-SLR guide resources after subtracting infra costs.

<a id="finn.util.platforms.Platform.resource_count_dict"></a>

#### resource\_count\_dict

```python
@property
def resource_count_dict() -> dict[str, dict[str, int]]
```

Return per-SLR resource counts keyed by SLR name.

<a id="finn.util.platforms.Platform.compute_connection_cost"></a>

#### compute\_connection\_cost

```python
@property
def compute_connection_cost() -> NDArray[np.int_]
```

Return an SLR-to-SLR connection cost matrix.

<a id="finn.util.platforms.Platform.compute_connection_resource"></a>

#### compute\_connection\_resource

```python
@property
def compute_connection_resource() -> list[list[tuple[int, int]]]
```

Return SLL/ETH constraints for each SLR-to-SLR connection.

<a id="finn.util.platforms.Platform.get_pcie_slr"></a>

#### get\_pcie\_slr

```python
def get_pcie_slr() -> int
```

Return the SLR that hosts the PCIe/XDMA shell interface.

This is the anchor target for nodes whose external memory is host memory
(`FpgaMemoryType.HOST_MEM`) rather than on-card HBM/DDR.

Boards whose shell layout has not been confirmed leave `pcie_slr` unset; for
those, SLR 0 is returned as a documented fallback, with a warning on multi-SLR
parts (on a single-SLR part there is nothing to choose, so no warning).

<a id="finn.util.platforms.Platform.map_device_to_slr"></a>

#### map\_device\_to\_slr

```python
def map_device_to_slr(idx: int) -> tuple[int, int]
```

Map a global SLR index to (local_slr, device_id).

<a id="finn.util.platforms.Zynq7020_Platform"></a>

## Zynq7020\_Platform Objects

```python
class Zynq7020_Platform(Platform)
```

Platform definition for Zynq-7020 devices.

<a id="finn.util.platforms.Zynq7020_Platform.__init__"></a>

#### \_\_init\_\_

```python
def __init__(
    ndevices: int = 1,
    limits: NDArray[np.float64] = DEFAULT_RES_LIMITS,
    avg_constraints: list[tuple[tuple[int, ...],
                                float]] = DEFAULT_AVG_CONSTRAINTS
) -> None
```

Initialize a Zynq-7020 platform.

<a id="finn.util.platforms.Zynq7020_Platform.compute_resources"></a>

#### compute\_resources

```python
@property
def compute_resources() -> list[list[int]]
```

Return per-SLR compute resources.

<a id="finn.util.platforms.ZU3EG_Platform"></a>

## ZU3EG\_Platform Objects

```python
class ZU3EG_Platform(Platform)
```

Platform definition for ZU3EG devices.

<a id="finn.util.platforms.ZU3EG_Platform.__init__"></a>

#### \_\_init\_\_

```python
def __init__(
    ndevices: int = 1,
    limits: NDArray[np.float64] = DEFAULT_RES_LIMITS,
    avg_constraints: list[tuple[tuple[int, ...],
                                float]] = DEFAULT_AVG_CONSTRAINTS
) -> None
```

Initialize a ZU3EG platform.

<a id="finn.util.platforms.ZU3EG_Platform.compute_resources"></a>

#### compute\_resources

```python
@property
def compute_resources() -> list[list[int]]
```

Return per-SLR compute resources.

<a id="finn.util.platforms.ZU7EV_Platform"></a>

## ZU7EV\_Platform Objects

```python
class ZU7EV_Platform(Platform)
```

Platform definition for ZU7EV devices.

<a id="finn.util.platforms.ZU7EV_Platform.__init__"></a>

#### \_\_init\_\_

```python
def __init__(
    ndevices: int = 1,
    limits: NDArray[np.float64] = DEFAULT_RES_LIMITS,
    avg_constraints: list[tuple[tuple[int, ...],
                                float]] = DEFAULT_AVG_CONSTRAINTS
) -> None
```

Initialize a ZU7EV platform.

<a id="finn.util.platforms.ZU7EV_Platform.compute_resources"></a>

#### compute\_resources

```python
@property
def compute_resources() -> list[list[int]]
```

Return per-SLR compute resources.

<a id="finn.util.platforms.ZU9EG_Platform"></a>

## ZU9EG\_Platform Objects

```python
class ZU9EG_Platform(Platform)
```

Platform definition for ZU9EG devices.

<a id="finn.util.platforms.ZU9EG_Platform.__init__"></a>

#### \_\_init\_\_

```python
def __init__(
    ndevices: int = 1,
    limits: NDArray[np.float64] = DEFAULT_RES_LIMITS,
    avg_constraints: list[tuple[tuple[int, ...],
                                float]] = DEFAULT_AVG_CONSTRAINTS
) -> None
```

Initialize a ZU9EG platform.

<a id="finn.util.platforms.ZU9EG_Platform.compute_resources"></a>

#### compute\_resources

```python
@property
def compute_resources() -> list[list[int]]
```

Return per-SLR compute resources.

<a id="finn.util.platforms.ZU28DR_Platform"></a>

## ZU28DR\_Platform Objects

```python
class ZU28DR_Platform(Platform)
```

Platform definition for ZU28DR devices.

<a id="finn.util.platforms.ZU28DR_Platform.__init__"></a>

#### \_\_init\_\_

```python
def __init__(
    ndevices: int = 1,
    limits: NDArray[np.float64] = DEFAULT_RES_LIMITS,
    avg_constraints: list[tuple[tuple[int, ...],
                                float]] = DEFAULT_AVG_CONSTRAINTS
) -> None
```

Initialize a ZU28DR platform.

<a id="finn.util.platforms.ZU28DR_Platform.compute_resources"></a>

#### compute\_resources

```python
@property
def compute_resources() -> list[list[int]]
```

Return per-SLR compute resources.

<a id="finn.util.platforms.Alveo_NxU50_Platform"></a>

## Alveo\_NxU50\_Platform Objects

```python
class Alveo_NxU50_Platform(Platform)
```

Platform definition for Alveo U50 devices.

<a id="finn.util.platforms.Alveo_NxU50_Platform.__init__"></a>

#### \_\_init\_\_

```python
def __init__(
    ndevices: int = 1,
    limits: NDArray[np.float64] = DEFAULT_RES_LIMITS,
    avg_constraints: list[tuple[tuple[int, ...],
                                float]] = DEFAULT_AVG_CONSTRAINTS
) -> None
```

Initialize an Alveo U50 platform.

<a id="finn.util.platforms.Alveo_NxU50_Platform.compute_resources"></a>

#### compute\_resources

```python
@property
def compute_resources() -> list[list[int]]
```

Return per-SLR compute resources.

<a id="finn.util.platforms.Alveo_NxU200_Platform"></a>

## Alveo\_NxU200\_Platform Objects

```python
class Alveo_NxU200_Platform(Platform)
```

Platform definition for Alveo U200 devices.

<a id="finn.util.platforms.Alveo_NxU200_Platform.__init__"></a>

#### \_\_init\_\_

```python
def __init__(
    ndevices: int = 1,
    limits: NDArray[np.float64] = DEFAULT_RES_LIMITS,
    avg_constraints: list[tuple[tuple[int, ...],
                                float]] = DEFAULT_AVG_CONSTRAINTS
) -> None
```

Initialize an Alveo U200 platform.

<a id="finn.util.platforms.Alveo_NxU200_Platform.compute_resources"></a>

#### compute\_resources

```python
@property
def compute_resources() -> list[list[int]]
```

Return per-SLR compute resources.

<a id="finn.util.platforms.Alveo_NxU250_Platform"></a>

## Alveo\_NxU250\_Platform Objects

```python
class Alveo_NxU250_Platform(Platform)
```

Platform definition for Alveo U250 devices.

<a id="finn.util.platforms.Alveo_NxU250_Platform.__init__"></a>

#### \_\_init\_\_

```python
def __init__(
    ndevices: int = 1,
    limits: NDArray[np.float64] = DEFAULT_RES_LIMITS,
    avg_constraints: list[tuple[tuple[int, ...],
                                float]] = DEFAULT_AVG_CONSTRAINTS
) -> None
```

Initialize an Alveo U250 platform.

<a id="finn.util.platforms.Alveo_NxU250_Platform.compute_resources"></a>

#### compute\_resources

```python
@property
def compute_resources() -> list[list[int]]
```

Return per-SLR compute resources.

<a id="finn.util.platforms.Alveo_NxU280_Platform"></a>

## Alveo\_NxU280\_Platform Objects

```python
class Alveo_NxU280_Platform(Platform)
```

Platform definition for Alveo U280 devices.

<a id="finn.util.platforms.Alveo_NxU280_Platform.__init__"></a>

#### \_\_init\_\_

```python
def __init__(
    ndevices: int = 1,
    limits: NDArray[np.float64] = DEFAULT_RES_LIMITS,
    avg_constraints: list[tuple[tuple[int, ...],
                                float]] = DEFAULT_AVG_CONSTRAINTS
) -> None
```

Initialize an Alveo U280 platform.

<a id="finn.util.platforms.Alveo_NxU280_Platform.compute_resources"></a>

#### compute\_resources

```python
@property
def compute_resources() -> list[list[int]]
```

Return per-SLR compute resources.

<a id="finn.util.platforms.Alveo_NxU55C_Platform"></a>

## Alveo\_NxU55C\_Platform Objects

```python
class Alveo_NxU55C_Platform(Platform)
```

Platform definition for Alveo U55C devices.

<a id="finn.util.platforms.Alveo_NxU55C_Platform.__init__"></a>

#### \_\_init\_\_

```python
def __init__(
    ndevices: int = 1,
    limits: NDArray[np.float64] = DEFAULT_RES_LIMITS,
    avg_constraints: list[tuple[tuple[int, ...],
                                float]] = DEFAULT_AVG_CONSTRAINTS
) -> None
```

Initialize an Alveo U55C platform.

<a id="finn.util.platforms.Alveo_NxU55C_Platform.compute_resources"></a>

#### compute\_resources

```python
@property
def compute_resources() -> list[list[int]]
```

Return per-SLR compute resources.

<a id="finn.util.rtlsim"></a>

---

## finn.util.resource\_models

Resource models for hardware custom ops.

So far this holds the cost/style model for finn-rtllib/fifo/hdl/fifo.sv, mirrored in
Python so the style decision and the estimators share one description of it; further
op resource models can be added here. W (``width`` in the code) is the padded stream width.

Coefficients marked "fitted" come from out-of-context Vivado runs (2026.1, xczu7ev and
xcvc1902) over every style, both memory geometries, widths 1..256 and depths 2..262145;
everything else is exact, read off the RTL or a datasheet. Tile counts are exact, LUTs
land within a few percent.

Keep _resolve() in sync with fifo.sv:84-90;
tests/fpgadataflow/test_fifo_ram_style_mirror.py fails if it drifts from the RTL.

<a id="finn.util.resource_models.BRAM_MIN_ABITS"></a>

#### BRAM\_MIN\_ABITS

RAMB18 at its deepest aspect, 512 x 36

<a id="finn.util.resource_models.URAM_MIN_ABITS"></a>

#### URAM\_MIN\_ABITS

URAM288 is a fixed 4096 x 72

<a id="finn.util.resource_models.FifoCost"></a>

## FifoCost Objects

```python
class FifoCost(NamedTuple)
```

Resources of one fifo.sv instance: RAMB18 tiles, URAM288 tiles and LUTs.

<a id="finn.util.hbm_mock"></a>

---

## finn.util.resources

Resource utility functions.

<a id="finn.util.resources.ResourceEstimates"></a>

#### ResourceEstimates

Short alias for a resource dict.

<a id="finn.util.resources.ResourceEstimatesByIndex"></a>

#### ResourceEstimatesByIndex

Short alias for a resource dict.

<a id="finn.util.resources.get_estimated_model_resources"></a>

#### get\_estimated\_model\_resources

```python
def get_estimated_model_resources(
        model: ModelWrapper, fpga_part: str, considered_resources: list[str],
        add_missing_resources: bool) -> ResourceEstimates
```

Gather resources of all layers based on estimates both from FINNs HWCustomOp implementation,
as well as the HLS reports. These are then merged to produce
the worst case resource estimates and returned.

**Arguments**:

  ---------
- ``model`` - The model to estimate.
- ``fpga_part`` - FPGA Part identifier.
- ``considered_resources`` - A list of resource types to consider.
- ``add_missing_resources`` - Determines behaviour in case a resource type
  from `considered_resources` is not found: If `True`, then missing
  resource types are set to 0. If, for example, a layer has no `FF` estimate
  in either FINN or HLS estimation, FF: 0 is entered for these layers. If set
  to `False`, an error is raised instead.

<a id="finn.util.resources.available_resources_on_platform"></a>

#### available\_resources\_on\_platform

```python
def available_resources_on_platform(
        p: Platform, considered_resources: list[str]) -> dict[str, int]
```

Return the total resources per device. Normally,
these values are split by SLR.

<a id="finn.util.resources.get_model_device_resource_factors"></a>

#### get\_model\_device\_resource\_factors

```python
def get_model_device_resource_factors(
        model: ModelWrapper, platform: Platform, fpga_part: str,
        considered_resources: list[str],
        max_utilization: float) -> dict[str, float] | None
```

For the given model and resources, return how many devices are required
per resource to fit the model. For example, {"LUT": 2.4} would mean that
2.4 of the given devices are required to fit the model (lower bound).

In case that a device or the model estimate does not have the requested
resource, None is returned.

<a id="finn.util.data_packing"></a>

---

## finn.util.rtlsim

Helpers for RTL simulation: MLO pre-hook setup and performance metrics annotation.

<a id="finn.util.rtlsim.annotate_rtlsim_performance"></a>

#### annotate\_rtlsim\_performance

```python
def annotate_rtlsim_performance(rtlsim_stats: dict[str, Any], batch_size: int,
                                clock_period_ns: float) -> dict[str, Any]
```

Add latency and throughput metrics to raw XSI simulation statistics.

Overall throughput includes pipeline fill and is available for any completed
run. Steady-state throughput requires at least two completed output frames;
one frame provides latency only and cannot define an output-to-output rate.

**Arguments**:

- `rtlsim_stats` - Dictionary of raw statistics from XSI simulation
- `batch_size` - Number of frames simulated
- `clock_period_ns` - Clock period in nanoseconds
  

**Returns**:

  Updated rtlsim_stats dictionary with computed metrics

<a id="finn.util.rtlsim.dat_file_to_numpy_array"></a>

#### dat\_file\_to\_numpy\_array

```python
def dat_file_to_numpy_array(file_path: Path | str) -> NDArray[np.uint8]
```

Load a .dat file of hex strings into a uint8 numpy array.

<a id="finn.util.rtlsim.mlo_prehook_func_factory"></a>

#### mlo\_prehook\_func\_factory

```python
def mlo_prehook_func_factory(node: NodeProto) -> Callable[["SimEngine"], None]
```

Construct a prehook function to
setup the axi memory mapped interfaces for MLO validation using a function factory.

<a id="finn.util.deprecated"></a>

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

<a id="finn.util.vivado"></a>

---

## finn.util.slurmutil

Utility functions for SLURM/MPI host discovery and allocation-aware worker
sizing used by distributed simulation.

<a id="finn.util.slurmutil.detect_slurm_hosts"></a>

#### detect\_slurm\_hosts

```python
def detect_slurm_hosts() -> str | None
```

Return a comma-separated hostname list for the current SLURM allocation, or None
if not running under SLURM (or the node list could not be expanded).

Uses the standard SLURM_JOB_NODELIST/SLURM_NODELIST environment variables (always
set by SLURM for a job, no FINN-specific configuration needed) and expands SLURM's
hostlist range syntax (e.g. "cn[0101,0103,0106]") via `scontrol show hostnames`.

<a id="finn.util.slurmutil.get_local_cores"></a>

#### get\_local\_cores

```python
def get_local_cores() -> int
```

Return the number of CPU cores available to this process.

<a id="finn.util.slurmutil.parse_hosts"></a>

#### parse\_hosts

```python
def parse_hosts(raw: str | None) -> list[str]
```

Parse a "host[:slots],host[:slots],..." string into a plain host list.

<a id="finn.util.slurmutil.parse_hosts_with_slots"></a>

#### parse\_hosts\_with\_slots

```python
def parse_hosts_with_slots(raw: str | None) -> list[tuple[str, int]]
```

Parse a "host[:slots],host[:slots],..." string into (host, slots) pairs.

Hosts without an explicit slot count default to the local core count.

<a id="finn.util.slurmutil.try_int"></a>

#### try\_int

```python
def try_int(value: str | None) -> int | None
```

Cast value to int, return None if it fails or if value is None.

<a id="finn.util.slurmutil.parse_slurm_job_cpus_per_node"></a>

#### parse\_slurm\_job\_cpus\_per\_node

```python
def parse_slurm_job_cpus_per_node(value: str | None) -> int | None
```

Return parse slurm job cpus per node.

<a id="finn.util.slurmutil.get_slurm_cpus"></a>

#### get\_slurm\_cpus

```python
def get_slurm_cpus() -> int | None
```

Return slurm workers while considering cpu allocation.

<a id="finn.util.slurmutil.get_slurm_mem_workers"></a>

#### get\_slurm\_mem\_workers

```python
def get_slurm_mem_workers(cpus_alloc: int | None) -> int | None
```

Return number of slurm workers while considering memory allocation.

<a id="finn.util.fifo_cost"></a>

---

## finn.util.torch\_hw\_modules

PyTorch modules that match FINN hardware-layer behavior.

These modules are intended as drop-in PyTorch layers for modelling the
functional behavior of FINN hardware layers before conversion to HWCustomOps.

<a id="finn.util.torch_hw_modules.PWPolyFFunction"></a>

## PWPolyFFunction Objects

```python
class PWPolyFFunction(torch.autograd.Function)
```

Emit a single PWPolyFunction ONNX node during torch.onnx export.

The ``symbolic`` hook is only honored by the TorchScript-based exporter, so
export with ``dynamo=False`` (the dynamo exporter traces through ``forward``
and emits the decomposed polynomial evaluation instead).

<a id="finn.util.torch_hw_modules.PWPolyFFunction.forward"></a>

#### forward

```python
@staticmethod
def forward(ctx: Any, x: torch.Tensor, coeffs: torch.Tensor,
            neg_clamp_val: torch.Tensor, pos_clamp_val: torch.Tensor,
            func: str, K: int, degree: int) -> torch.Tensor
```

Evaluate the piecewise polynomial activation on `x`.

<a id="finn.util.torch_hw_modules.PWPolyFFunction.symbolic"></a>

#### symbolic

```python
@staticmethod
def symbolic(g: Any, x: Any, coeffs: Any, neg_clamp_val: Any,
             pos_clamp_val: Any, func: str, K: int, degree: int) -> Any
```

Emit a qonnx PWPolyFunction node carrying func, K and degree during ONNX export.

<a id="finn.util.torch_hw_modules.PWPolyFActivation"></a>

## PWPolyFActivation Objects

```python
class PWPolyFActivation(nn.Module)
```

Drop-in activation matching FINN's PWPolyF RTL behavior.

Approximates nonlinear activations using piecewise polynomials over
segments defined by FP32 bit extraction. The polynomial is evaluated via
Horner's method to match the DSPFP32 FMA chain used by the RTL.

<a id="finn.util.torch_hw_modules.PWPolyFActivation.__init__"></a>

#### \_\_init\_\_

```python
def __init__(func: str = "gelu",
             K: int = 3,
             degree: int = 2,
             fit_samples: int = 1000) -> None
```

Initialize the activation and fit the polynomial coefficients for `func`.

<a id="finn.util.torch_hw_modules.PWPolyFActivation.forward"></a>

#### forward

```python
def forward(x: torch.Tensor) -> torch.Tensor
```

Apply the piecewise polynomial activation to `x`.

<a id="finn.util.exception"></a>

---

## finn.util.verification

Utilities for the simulation-based verification steps of the dataflow builder.

The verification steps compare the top-level output of a cppsim/rtlsim execution against the
expected output. When that comparison fails (or deviates), it does not tell *which* node
introduced the deviation. The helpers in this module execute the same folded graph with the
Python reference implementation of every layer and compare the two executions node by node.

<a id="finn.util.verification.SPECIALIZED_DOMAINS"></a>

#### SPECIALIZED\_DOMAINS

Domains of the specialized (backend-specific) custom op variants

<a id="finn.util.verification.HW_DOMAIN"></a>

#### HW\_DOMAIN

Domain of the hardware abstraction layer custom ops, which execute in Python

<a id="finn.util.verification.despecialize_model"></a>

#### despecialize\_model

```python
def despecialize_model(model: ModelWrapper) -> ModelWrapper
```

Return a copy of the model in which every HLS/RTL-specialized node is replaced by its
hardware abstraction layer counterpart (e.g. ``MVAU_hls`` -> ``MVAU``).

The abstraction layer ops implement ``execute_node`` in Python, so the returned model can
be executed with :func:`execute_onnx` to obtain a golden reference for every tensor of the
folded graph. Node and tensor names are left untouched, which allows a direct, name-based
comparison with a cppsim/rtlsim execution of the original model.

**Raises**:

- `FINNUserError` - if a specialized node has no abstraction layer counterpart.

<a id="finn.util.verification.compare_execution_contexts"></a>

#### compare\_execution\_contexts

```python
def compare_execution_contexts(
        model: ModelWrapper,
        sim_ctx: dict[str, np.ndarray],
        ref_ctx: dict[str, np.ndarray],
        sim_prefix: str = "",
        atol: float = 1e-3,
        rtol: float = 1e-5,
        sim_name_map: dict[str, str] | None = None) -> list[dict]
```

Compare the output tensors of every node of ``model`` between two execution contexts.

**Arguments**:

- `model` - The executed model, its node order defines the order of the result.
- `sim_ctx` - Execution context of the simulated (cppsim/rtlsim) execution.
- `ref_ctx` - Execution context of the reference (Python) execution.
- `sim_prefix` - Prefix of the tensor names in ``sim_ctx`` (the parent model's
  StreamingDataflowPartition node prefixes the tensors of its child model).
- `atol` - Absolute tolerance per element (as in ``np.isclose``).
- `rtol` - Relative tolerance per element (as in ``np.isclose``).
- `sim_name_map` - Explicit tensor name -> ``sim_ctx`` key mapping that takes precedence
  over ``sim_prefix`` (the child model's outputs appear under the parent's names).
  

**Returns**:

  One dict per node output tensor, in graph order, with the keys ``node``, ``op_type``,
  ``tensor``, ``shape``, ``num_elements``, ``num_mismatch``, ``max_abs_err``,
  ``mean_abs_err`` and ``status`` (``ok``, ``deviates``, ``missing`` or ``shape``).

<a id="finn.util.verification.first_deviation"></a>

#### first\_deviation

```python
def first_deviation(rows: list[dict]) -> dict | None
```

Return the first row (in graph order) whose tensor deviates, or None.

<a id="finn.util.verification.write_nodewise_report"></a>

#### write\_nodewise\_report

```python
def write_nodewise_report(path: "str | Path",
                          rows: list[dict],
                          header: str = "") -> None
```

Write the result of :func:`compare_execution_contexts` as a human-readable table.

<a id="finn.util.verification.nodewise_verification"></a>

#### nodewise\_verification

```python
def nodewise_verification(
        child_model: ModelWrapper,
        child_inputs: dict[str, np.ndarray],
        sim_ctx: dict[str, np.ndarray],
        sim_prefix: str,
        report_path: "str | Path",
        atol: float,
        rtol: float,
        header: str = "",
        sim_name_map: dict[str, str] | None = None) -> list[dict] | None
```

Execute the Python reference of ``child_model`` and compare it node by node against the
simulated execution context, writing the table to ``report_path``.

Returns the comparison rows, or None if no Python reference could be obtained (a warning is
logged in that case, the verification step itself is unaffected).

<a id="finn.util.basic"></a>

---

## finn.util.vivado

Vivado-related utility functions for FINN.

This module provides utilities for working with Xilinx Vivado, including
out-of-context place & route of the stitched IP design and report parsing.

<a id="finn.util.vivado.parse_ooc_synth_results"></a>

#### parse\_ooc\_synth\_results

```python
def parse_ooc_synth_results(report_dir: str | Path) -> dict[str, Any] | None
```

Parse OOC synthesis results from Vivado report files.

This function parses the utilization, timing, and power reports generated
by CreateStitchedIP with run_pnr=True. The reports are in Vivado's native
text format, which is parsed on the Python side for better maintainability.

**Arguments**:

- `report_dir` - Path to the directory containing the OOC report files
  (ooc_utilization.rpt, ooc_timing.rpt, ooc_power.rpt, ooc_metadata.txt)
  

**Returns**:

  Dictionary with resource utilization, timing, and power metrics
  including calculated fmax_mhz, or None if the report files don't exist.

<a id="finn.util.vivado.run_ooc_pnr"></a>

#### run\_ooc\_pnr

```python
def run_ooc_pnr(vivado_stitch_proj_dir: str | Path,
                prjname: str,
                block_name: str,
                clk_period_ns: float,
                clk_name: str = "ap_clk") -> Path
```

Open an existing stitched-IP Vivado project, make sure it is synthesized
out-of-context, then run opt/place/route and write the OOC report files
(ooc_utilization.rpt, ooc_timing.rpt, ooc_power.rpt, ooc_metadata.txt) into
the project directory. Returns the project directory; use
:func:`parse_ooc_synth_results` to read the reports.

This mirrors the ``run_pnr`` path of ``CreateStitchedIP`` but can be invoked
as a separate build step on a project that was already created and
(optionally) synthesized.

<a id="finn.util.vivado.check_vitis_envvars"></a>

#### check\_vitis\_envvars

```python
def check_vitis_envvars() -> None
```

Check environment variables for Vitis installation.

<a id="finn.util.torch_hw_modules"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*