This page contains the complete API reference for all modules in the `finn.util` package.

## Table of Contents

- [finn.util.basic](#finnutilbasic)
- [finn.util.create](#finnutilcreate)
- [finn.util.data\_packing](#finnutildata_packing)
- [finn.util.deps](#finnutildeps)
- [finn.util.exception](#finnutilexception)
- [finn.util.fpgadataflow](#finnutilfpgadataflow)
- [finn.util.hls](#finnutilhls)
- [finn.util.imagenet](#finnutilimagenet)
- [finn.util.platforms](#finnutilplatforms)
- [finn.util.test](#finnutiltest)
- [finn.util.visualization](#finnutilvisualization)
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

<a id="finn.util.basic.get_memutil_alternatives"></a>

#### get\_memutil\_alternatives

```python
def get_memutil_alternatives(req_mem_spec,
                             mem_primitives=mem_primitives_versal,
                             sort_min_waste=True)
```

Computes how many instances of a memory primitive are necessary to
implement a desired memory size, where req_mem_spec is the desired
size and the primitive_spec is the primitve size. The sizes are expressed
as tuples of (mem_width, mem_depth). Returns a list of tuples of the form
(primitive_name, (primitive_count, efficiency, waste)) where efficiency in
range [0,1] indicates how much of the total capacity is utilized, and waste
indicates how many bits of storage are wasted. If sort_min_waste is True,
the list is sorted by increasing waste.

<a id="finn.util.basic.memutil"></a>

#### memutil

```python
def memutil(req_mem_spec, primitive_spec)
```

Computes how many instances of a memory primitive are necessary to
implemented a desired memory size, where req_mem_spec is the desired
size and the primitive_spec is the primitve size. The sizes are expressed
as tuples of (mem_width, mem_depth). Returns (primitive_count, efficiency, waste)
where efficiency in range [0,1] indicates how much of the total capacity is
utilized, and waste indicates how many bits of storage are wasted.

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

<a id="finn.util.fpgadataflow"></a>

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

<a id="finn.util.logging"></a>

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
                               output_shape=None,
                               reverse_inner=False,
                               reverse_endian=False,
                               fast_mode=False)
```

Given a packed numpy uint8 ndarray, unpack it into a FINN array of
given DataType.

output_shape can be specified to remove padding from the
packed dimension, or set to None to be inferred from the input.

If fast_mode is enabled, will attempt to use shortcuts (casting) to save
on runtime for certain cases.
This mode is currently not well-tested, use at your own risk.

<a id="finn.util.data_packing.to_external_tensor"></a>

#### to\_external\_tensor

```python
def to_external_tensor(init, w_dtype)
```

Return an appropriately formatted and packed numpy byte array for given
external parameter tensor.

<a id="finn.util.exception"></a>

---

## finn.util.deps

<a id="finn.util.deps.get_deps_path"></a>

#### get\_deps\_path

```python
def get_deps_path() -> Path
```

Get the dependency path from the environment variable.
If it is not set, use the default location

<a id="finn.util"></a>

---

## finn.util.exception

Here we organize FINN+`s exceptions and error handling. It also contains a decorator to
snapshot FINN+ when it crashes for debugging purposes.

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

<a id="finn.util.exception.snapshot_on_exception"></a>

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

<a id="finn.util.imagenet"></a>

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

<a id="finn.util.visualization"></a>

---

## finn.util.imagenet

<a id="finn.util.imagenet.get_val_images"></a>

#### get\_val\_images

```python
def get_val_images(n_images=100, interleave_classes=False)
```

Returns generator over (path_to_jpeg, imagenet_class_id) for the first n_images
in the ILSVRC2012 validation dataset. The IMAGENET_VAL_PATH environment variable
must point to the validation dataset folder, containing 1000 folders (one for
each ImageNet-1K class), in turn each containing 50 test images.

interleave_classes controls the ordering of the picked images. If False
(default), consecutive images will have the same class until that class has
no more images. Otherwise, consecutive images will be from classes 0, 1, 2...
and back to class 0 after the first 1000 images.

For more information on how to prepare the ILSVRC2012 validation dataset,
please see:
https://github.com/Xilinx/brevitas/blob/dev/brevitas_examples/imagenet_classification/README.md

<a id="finn.util.imagenet.load_resize_crop"></a>

#### load\_resize\_crop

```python
def load_resize_crop(img_path, layout=NCHW, dtype=np.float32)
```

Load, resize and center crop given image for standard ImageNet preprocessing,
return a numpy array.

<a id="finn.util.imagenet.measure_topk"></a>

#### measure\_topk

```python
def measure_topk(n_images, fxn_pre, fxn_exec, fxn_post, verbose=True, k=5)
```

Do top-k accuracy measurement on ILSVRC2012 with given functions.

<a id="finn.util.platforms"></a>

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

<a id="finn.util.pytorch"></a>

---

## finn.util.test

<a id="finn.util.test.get_test_model"></a>

#### get\_test\_model

```python
def get_test_model(netname, wbits, abits, pretrained)
```

Returns the model specified by input arguments from the Brevitas BNN-PYNQ
test networks. Pretrained weights loaded if pretrained is True.

<a id="finn.util.test.get_test_model_trained"></a>

#### get\_test\_model\_trained

```python
def get_test_model_trained(netname, wbits, abits)
```

get_test_model with pretrained=True

<a id="finn.util.test.get_test_model_untrained"></a>

#### get\_test\_model\_untrained

```python
def get_test_model_untrained(netname, wbits, abits)
```

get_test_model with pretrained=False

<a id="finn.util.test.get_topk"></a>

#### get\_topk

```python
def get_topk(vec, k)
```

Return indices of the top-k values in given array vec (treated as 1D).

<a id="finn.util.test.soft_verify_topk"></a>

#### soft\_verify\_topk

```python
def soft_verify_topk(invec, idxvec, k)
```

Check that the topK indices provided actually point to the topK largest
values in the input vector

<a id="finn.util.test.load_test_checkpoint_or_skip"></a>

#### load\_test\_checkpoint\_or\_skip

```python
def load_test_checkpoint_or_skip(filename)
```

Try to load given .onnx and return ModelWrapper, else skip current test.

<a id="finn.util.test.get_build_env"></a>

#### get\_build\_env

```python
def get_build_env(board, target_clk_ns)
```

Get board-related build environment for testing.
- board = any from pynq_part_map or alveo_part_map

<a id="finn.util.test.get_example_input"></a>

#### get\_example\_input

```python
def get_example_input(topology)
```

Get example numpy input tensor for given topology.

<a id="finn.util.test.get_trained_network_and_ishape"></a>

#### get\_trained\_network\_and\_ishape

```python
def get_trained_network_and_ishape(topology, wbits, abits)
```

Return (trained_model, shape) for given BNN-PYNQ test config.

<a id="finn.util.test.execute_parent"></a>

#### execute\_parent

```python
def execute_parent(parent_path,
                   child_path,
                   input_tensor_npy,
                   return_full_ctx=False)
```

Execute parent model containing a single StreamingDataflowPartition by
replacing it with the model at child_path and return result.

<a id="finn.util.test.resize_smaller_side"></a>

#### resize\_smaller\_side

```python
def resize_smaller_side(target_pixels, img)
```

Resizes smallest side of image to target pixels and resizes larger side with
same ratio. Expects a PIL image.

<a id="finn.util.test.crop_center"></a>

#### crop\_center

```python
def crop_center(size, img)
```

Crop central size*size window out of a PIL image.

<a id="finn.util.basic"></a>

---

## finn.util.visualization

<a id="finn.util.visualization.showInNetron"></a>

#### showInNetron

```python
def showInNetron(model_filename: str,
                 localhost_url: str = None,
                 port: int = None)
```

Shows a ONNX model file in the Jupyter Notebook using Netron.

**Arguments**:

- `model_filename` (`str`): The path to the ONNX model file.
- `localhost_url` (`str, optional`): The IP address used by the Jupyter IFrame to show the model.
Defaults to localhost.
- `port` (`int, optional`): The port number used by Netron and the Jupyter IFrame to show
the ONNX model.  Defaults to 8081.

**Returns**:

`IPython.lib.display.IFrame`: The IFrame displaying the ONNX model.

<a id="finn.util.create"></a>

---

## finn.util.vivado

<a id="finn.util.vivado.out_of_context_synth"></a>

#### out\_of\_context\_synth

```python
def out_of_context_synth(verilog_dir,
                         top_name,
                         float_ip_tcl,
                         fpga_part="xczu3eg-sbva484-1-e",
                         clk_name="ap_clk_0",
                         clk_period_ns=5.0)
```

Run out-of-context Vivado synthesis, return resources and slack.

<a id="finn.util.deps"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*