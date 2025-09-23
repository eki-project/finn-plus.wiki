# 📦 finn.util.basic

---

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

<a id="finn.util.logging"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*