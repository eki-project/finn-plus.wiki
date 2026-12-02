This page contains the complete API reference for all modules in the `finn.benchmarking` package.

## Table of Contents

- [finn.benchmarking.bench](#finnbenchmarkingbench)
- [finn.benchmarking.bench\_base](#finnbenchmarkingbench_base)
- [finn.benchmarking.dut](#finnbenchmarkingdut)
- [finn.benchmarking.dut.bench\_mvau\_multi\_dnn](#finnbenchmarkingdutbench_mvau_multi_dnn)
- [finn.benchmarking.dut.dwc](#finnbenchmarkingdutdwc)
- [finn.benchmarking.dut.eltwise](#finnbenchmarkingduteltwise)
- [finn.benchmarking.dut.fifo](#finnbenchmarkingdutfifo)
- [finn.benchmarking.dut.fmpadding](#finnbenchmarkingdutfmpadding)
- [finn.benchmarking.dut.microbench\_base](#finnbenchmarkingdutmicrobench_base)
- [finn.benchmarking.dut.mvau](#finnbenchmarkingdutmvau)
- [finn.benchmarking.dut.pool](#finnbenchmarkingdutpool)
- [finn.benchmarking.dut.swg](#finnbenchmarkingdutswg)
- [finn.benchmarking.dut.synthetic\_nonlinear](#finnbenchmarkingdutsynthetic_nonlinear)
- [finn.benchmarking.dut.thresholding](#finnbenchmarkingdutthresholding)
- [finn.benchmarking.dut.vvau](#finnbenchmarkingdutvvau)
- [finn.benchmarking.exchange](#finnbenchmarkingexchange)
- [finn.benchmarking.param\_space](#finnbenchmarkingparam_space)
- [finn.benchmarking.sampling](#finnbenchmarkingsampling)
- [finn.benchmarking.util](#finnbenchmarkingutil)

---

## finn.benchmarking.bench

FINN benchmarking execution framework.

This module provides the main entry point for running FINN benchmarks, supporting
both SLURM-based cluster execution and local testing. It handles configuration
expansion, job distribution, and result collection.

<a id="finn.benchmarking.bench.PrefixPrinter"></a>

## PrefixPrinter Objects

```python
class PrefixPrinter()
```

Custom stream handler that adds a prefix to console output for run identification.

<a id="finn.benchmarking.bench.PrefixPrinter.__init__"></a>

#### \_\_init\_\_

```python
def __init__(prefix: str, originalstream: TextIO) -> None
```

Initialize the prefix printer with a prefix string and target stream.

<a id="finn.benchmarking.bench.PrefixPrinter.write"></a>

#### write

```python
def write(buf: str) -> None
```

Write buffer content with prefix to the target stream.

<a id="finn.benchmarking.bench.PrefixPrinter.flush"></a>

#### flush

```python
def flush() -> None
```

Flush the target stream.

<a id="finn.benchmarking.bench.start_bench_run"></a>

#### start\_bench\_run

```python
def start_bench_run(config_name: str,
                    config: list | None = None) -> int | None
```

Start a benchmarking run with the specified configuration.

This function handles both SLURM cluster execution and local testing,
loading configuration files, expanding parameter combinations (Cartesian
product and/or random sampling, see finn.benchmarking.sampling), and
distributing work across available tasks.

**Arguments**:

- `config_name` _str_ - Name of configuration file or path to config file
- `config` _list, optional_ - Inline configuration (list of entries) used instead of
  loading ``config_name`` from a file, e.g. built by ``finn bench --sample``
  

**Returns**:

- `int` - Exit code (0 for success, 1 for failure)

<a id="finn.benchmarking.util"></a>

---

## finn.benchmarking.bench\_base

Base class for FINN benchmarking framework.

This module provides the foundational `bench` class for running automated benchmarks
of FINN dataflow builds. It wraps the existing FINN builder and handles configuration
management, build setup, and artifact collection.

Classes:
    bench: Main benchmarking class that orchestrates the complete build flow

<a id="finn.benchmarking.bench_base.bench"></a>

## bench Objects

```python
class bench()
```

Base class for FINN benchmarking operations.

This class provides the foundational framework for running automated benchmarks
of FINN dataflow builds. It manages the complete lifecycle from configuration
setup to build execution and artifact collection. Simple flows (also referred to
as Designs-under-Tests (DUTs) in this context) can use this base class directly, while
complex flows can subclass and override specific methods as needed.

**Attributes**:

- `report_dir` _str_ - Directory where build reports are stored
- `output_dict` _dict_ - Collection of additional metrics produced by this infrastructure

<a id="finn.benchmarking.bench_base.bench.__init__"></a>

#### \_\_init\_\_

```python
def __init__(params: dict,
             task_id: int,
             run_id: int,
             work_dir: str,
             artifacts_dir: str,
             save_dir: str,
             debug: bool | None = True) -> None
```

Initialize a new benchmark instance that manages a single FINN build.

**Arguments**:

- `params` _dict_ - Parameters for the FINN builder and the bench instance itself
- `task_id` - Identifier for the SLURM task (job array index) or 0 if not using SLURM
- `run_id` - Unique identifier for this run instance
- `work_dir` _str_ - Working directory for build files
- `artifacts_dir` _str_ - Directory where output artifacts will be saved
- `save_dir` _str_ - Directory where additional (debug) artifacts will be saved
- `debug` _bool, optional_ - Enable debug mode for additional artifact collection.
  Defaults to True.
  
  The run parameter ``save_local_artifacts`` decides whether the local (debug) artifacts
  are written at all: ``"always"`` (default), ``"on_failure"`` (only for runs that
  failed) or ``"never"``. The pipeline artifacts on the exchange are not affected.
  
  The constructor performs several initialization tasks:
  - Sets up default board and timing configurations
  - Configures shell flow type based on board selection
  - Loads DUT-specific configuration from YAML files
  - Initializes artifact collection mechanisms
  - Prepares build directories and clears previous build artifacts

<a id="finn.benchmarking.bench_base.bench.save_artifacts_collection"></a>

#### save\_artifacts\_collection

```python
def save_artifacts_collection() -> None
```

Save all collected pipeline artifacts.

This method should be called upon successful or failed completion of a run.
It processes all artifacts in the artifacts_collection list and saves them
to the pipeline artifacts directory structure.

Pipeline artifacts typically include:
- Build reports and logs
- Deployment packages

<a id="finn.benchmarking.bench_base.bench.save_local_artifacts_collection"></a>

#### save\_local\_artifacts\_collection

```python
def save_local_artifacts_collection(failed: bool = False) -> None
```

Save all collected local artifacts for debugging.

This method should be called upon successful or failed completion of a run.
It processes all artifacts in the local_artifacts_collection list and saves
them to the local save directory, unless the ``save_local_artifacts`` run
parameter is ``"never"``, or ``"on_failure"`` and the run did not fail.

**Arguments**:

- `failed` _bool_ - Whether the run failed (bench or builder reported a failure)
  
  Local artifacts typically include:
  - Complete build output directories
  - FINN build directory contents (when debug=True)

<a id="finn.benchmarking.bench_base.bench.run"></a>

#### run

```python
def run() -> Literal["skipped"] | None
```

Execute the benchmark run.

This method defaults to running the complete FINN build flow but may be
overridden by subclasses to implement custom benchmark sequences.

**Returns**:

- `str` - Status of the benchmark run. Returns "skipped" if the benchmark
  cannot be executed with the given parameters.

<a id="finn.benchmarking.exchange"></a>

---

## finn.benchmarking.dut

Benchmark DUT (design under test) definitions.

:data:`MICROBENCH_DUTS` lists the single-operator microbenchmarks (subclasses of
:class:`~finn.benchmarking.dut.microbench_base.MicrobenchDUT`) keyed by their ``NAME``,
which is also the ``dut`` parameter of benchmark configs and the operator name in the
microbenchmark database / QoR feature specs.

<a id="finn.benchmarking.dut.fmpadding"></a>

---

## finn.benchmarking.dut.bench\_mvau\_multi\_dnn

Benchmark DUT for multi-DNN MVAU configurations.

<a id="finn.benchmarking.dut.bench_mvau_multi_dnn.bench_mvau_multi_dnn"></a>

## bench\_mvau\_multi\_dnn Objects

```python
class bench_mvau_multi_dnn(bench)
```

Benchmark class for multi-DNN MVAU hardware configurations.

<a id="finn.benchmarking.dut.bench_mvau_multi_dnn.bench_mvau_multi_dnn.__init__"></a>

#### \_\_init\_\_

```python
def __init__(params: dict,
             task_id: int,
             run_id: int,
             work_dir: str,
             artifacts_dir: str,
             save_dir: str,
             debug: bool = False) -> None
```

Initialize benchmark with parameters and output directories.

<a id="finn.benchmarking.dut.bench_mvau_multi_dnn.bench_mvau_multi_dnn.run"></a>

#### run

```python
def run() -> None
```

Run the multi-DNN build flow.

<a id="finn.benchmarking.dut.pool"></a>

---

## finn.benchmarking.dut.dwc

StreamingDataWidthConverter microbenchmark DUT (HLS and RTL backends).

<a id="finn.benchmarking.dut.dwc.bench_dwc"></a>

## bench\_dwc Objects

```python
class bench_dwc(MicrobenchDUT)
```

Microbenchmark DUT of the data width converter (StreamingDataWidthConverter HLS/RTL)
operator; parameters in ``PARAMS``.

<a id="finn.benchmarking.dut.dwc.bench_dwc.validate"></a>

#### validate

```python
@staticmethod
def validate(params: dict) -> str | None
```

Reason why ``params`` cannot be built, or None if the configuration is valid.

<a id="finn.benchmarking.dut.dwc.bench_dwc.param_space"></a>

#### param\_space

```python
@classmethod
def param_space(cls) -> ParamSpace
```

Return the sampling dimensions of this DUT (see ``finn.benchmarking.param_space``).

<a id="finn.benchmarking.dut.dwc.bench_dwc.make_model"></a>

#### make\_model

```python
@classmethod
def make_model(cls, params: dict, fpga_part: str) -> tuple[ModelWrapper, dict]
```

Build the single-node model for ``params`` and return it with its dut_info.

<a id="finn.benchmarking.dut.mvau"></a>

---

## finn.benchmarking.dut.eltwise

Elementwise binary operation (Add/Mul with a constant operand) microbenchmark DUT.

<a id="finn.benchmarking.dut.eltwise.rhs_shape_for"></a>

#### rhs\_shape\_for

```python
def rhs_shape_for(bcast: str, shape: list[int]) -> list[int]
```

Shape of the constant operand for a broadcast kind (scalar, channel, full).

<a id="finn.benchmarking.dut.eltwise.bench_eltwise"></a>

## bench\_eltwise Objects

```python
class bench_eltwise(MicrobenchDUT)
```

Microbenchmark DUT of the elementwise Add/Mul (ElementwiseBinaryOperation HLS/RTL)
operator; parameters in ``PARAMS``.

<a id="finn.benchmarking.dut.eltwise.bench_eltwise.validate"></a>

#### validate

```python
@staticmethod
def validate(params: dict) -> str | None
```

Reason why ``params`` cannot be built, or None if the configuration is valid.

<a id="finn.benchmarking.dut.eltwise.bench_eltwise.param_space"></a>

#### param\_space

```python
@classmethod
def param_space(cls) -> ParamSpace
```

Return the sampling dimensions of this DUT (see ``finn.benchmarking.param_space``).

<a id="finn.benchmarking.dut.eltwise.bench_eltwise.make_model"></a>

#### make\_model

```python
@classmethod
def make_model(cls, params: dict, fpga_part: str) -> tuple[ModelWrapper, dict]
```

Build the single-node model for ``params`` and return it with its dut_info.

<a id="finn.benchmarking.dut.dwc"></a>

---

## finn.benchmarking.dut.fifo

StreamingFIFO (RTL) microbenchmark DUT.

All RTL FIFOs are built from ``finn-rtllib/fifo/hdl/fifo.sv``; ``ram_style`` requests the
storage (``auto`` lets the RTL's ladder decide, ``srl`` a shift register, ``block`` BRAM,
``distributed`` LUTRAM, ``ultra`` URAM) and ``StreamingFIFO.resolve_ram_style()`` predicts
what actually gets built (recorded as ``ram_style_eff``).

<a id="finn.benchmarking.dut.fifo.MAX_LUT_FIFO_BITS"></a>

#### MAX\_LUT\_FIFO\_BITS

Largest shift-register / LUTRAM FIFO (bits) that is still synthesizable and sensible

<a id="finn.benchmarking.dut.fifo.MAX_RAM_FIFO_BITS"></a>

#### MAX\_RAM\_FIFO\_BITS

Largest block/ultra RAM FIFO (bits); the RFSoC 2x2 has 38 Mbit BRAM and 22.5 Mbit URAM

<a id="finn.benchmarking.dut.fifo.bench_fifo"></a>

## bench\_fifo Objects

```python
class bench_fifo(MicrobenchDUT)
```

Microbenchmark DUT of the StreamingFIFO (RTL)
operator; parameters in ``PARAMS``.

<a id="finn.benchmarking.dut.fifo.bench_fifo.validate"></a>

#### validate

```python
@staticmethod
def validate(params: dict) -> str | None
```

Reason why ``params`` cannot be built, or None if the configuration is valid.

<a id="finn.benchmarking.dut.fifo.bench_fifo.param_space"></a>

#### param\_space

```python
@classmethod
def param_space(cls) -> ParamSpace
```

Return the sampling dimensions of this DUT (see ``finn.benchmarking.param_space``).

<a id="finn.benchmarking.dut.fifo.bench_fifo.make_model"></a>

#### make\_model

```python
@classmethod
def make_model(cls, params: dict, fpga_part: str) -> tuple[ModelWrapper, dict]
```

Build the single-node model for ``params`` and return it with its dut_info.

<a id="finn.benchmarking.dut.microbench_base"></a>

---

## finn.benchmarking.dut.fmpadding

FMPadding (RTL) microbenchmark DUT.

<a id="finn.benchmarking.dut.fmpadding.bench_fmpadding"></a>

## bench\_fmpadding Objects

```python
class bench_fmpadding(MicrobenchDUT)
```

Microbenchmark DUT of the feature map padding (FMPadding RTL)
operator; parameters in ``PARAMS``.

<a id="finn.benchmarking.dut.fmpadding.bench_fmpadding.validate"></a>

#### validate

```python
@staticmethod
def validate(params: dict) -> str | None
```

Reason why ``params`` cannot be built, or None if the configuration is valid.

<a id="finn.benchmarking.dut.fmpadding.bench_fmpadding.param_space"></a>

#### param\_space

```python
@classmethod
def param_space(cls) -> ParamSpace
```

Return the sampling dimensions of this DUT (see ``finn.benchmarking.param_space``).

<a id="finn.benchmarking.dut.fmpadding.bench_fmpadding.make_model"></a>

#### make\_model

```python
@classmethod
def make_model(cls, params: dict, fpga_part: str) -> tuple[ModelWrapper, dict]
```

Build the single-node model for ``params`` and return it with its dut_info.

<a id="finn.benchmarking.dut.bench_mvau_multi_dnn"></a>

---

## finn.benchmarking.dut.microbench\_base

Common base class for single-operator microbenchmark DUTs.

A :class:`MicrobenchDUT` generates a one-node FINN dataflow graph from a parameter set,
builds it with the full flow (up to bitfile and deployment package) and records auxiliary
facts about the generated node in ``report/dut_info.json``. Subclasses provide:

* :attr:`NAME` (== ``params["dut"]`` == database subfolder == ``OperatorFeatureSpec.name``),
* :attr:`OP_TYPES` (specialized op types the DUT may produce),
* :meth:`validate` - a pure function rejecting invalid parameter sets *without* building
  anything (also used by the random sampler),
* :meth:`param_space` - the declarative parameter space for random sampling,
* :meth:`make_model` - model construction, returning the model and the dut_info dict.

Parameters that do not apply to the selected backend/variant must be ``None`` (strings) or
``0`` (numbers), which :meth:`validate` enforces; otherwise the parameter-set based
deduplication of the result database would keep spurious duplicates.

<a id="finn.benchmarking.dut.microbench_base.MAX_STREAM_WIDTH"></a>

#### MAX\_STREAM\_WIDTH

Widest stream the instrumentation shell (and HLS ap_uint) can handle

<a id="finn.benchmarking.dut.microbench_base.resolve_part"></a>

#### resolve\_part

```python
def resolve_part(params: dict) -> str
```

FPGA part for a parameter set (``part`` or ``board`` key, default RFSoC2x2 like
:class:`bench`).

<a id="finn.benchmarking.dut.microbench_base.backend_of"></a>

#### backend\_of

```python
def backend_of(node: NodeProto) -> str
```

``"hls"`` or ``"rtl"`` from a specialized node's op_type.

<a id="finn.benchmarking.dut.microbench_base.uses_instrumentation"></a>

#### uses\_instrumentation

```python
def uses_instrumentation(params: dict) -> bool
```

Whether the run is built into a bitfile, i.e. wrapped in the instrumentation shell.

Grid configurations that stop after out-of-context synthesis (``generate_outputs``
without ``bitfile``, e.g. the distributed-arithmetic sweeps) are not bound by the shell's
stream limits. Runs without the parameter get the full flow (sampled runs set it).

<a id="finn.benchmarking.dut.microbench_base.stream_width_ok"></a>

#### stream\_width\_ok

```python
def stream_width_ok(bits: int) -> bool
```

Whether a stream of ``bits`` fits the instrumentation shell.

<a id="finn.benchmarking.dut.microbench_base.MAX_FRAME_CYCLES"></a>

#### MAX\_FRAME\_CYCLES

Upper bound on the expected cycles per frame of a DUT. Resources and power do not depend
on the loop bound, so there is no reason for huge frames: a 224x224x512 input (12.8 M
cycles) once kept a build busy for 18 hours in the (since removed) frame-long rtlsim and
power simulation, and the instrumentation measures complete frames only.
2^22 still admits the fully folded 64x64 MVAU of the smoke config (1024 vectors).

<a id="finn.benchmarking.dut.microbench_base.frame_cycles_ok"></a>

#### frame\_cycles\_ok

```python
def frame_cycles_ok(cycles: int) -> bool
```

Whether a frame of ``cycles`` (expected cycles per frame) is short enough to build.

<a id="finn.benchmarking.dut.microbench_base.output_words_ok"></a>

#### output\_words\_ok

```python
def output_words_ok(elems: int, bits: int) -> bool
```

Return whether the instrumentation shell can slice the output words into ``elems`` parts.

The shell's checksum slices every output word, padded to a byte multiple as on the AXI
stream, into ``elems`` equal subwords (``static_assert(T::width % K == 0)`` in
instrumentation.template.cpp). So the padded width of the output stream must be a
multiple of the number of elements it carries.

<a id="finn.benchmarking.dut.microbench_base.check_foreign"></a>

#### check\_foreign

```python
def check_foreign(params: dict, keys: list[str], reason: str) -> str | None
```

Reject parameter sets where inapplicable keys are set (not None/0).

<a id="finn.benchmarking.dut.microbench_base.specialize_single_node"></a>

#### specialize\_single\_node

```python
def specialize_single_node(model: ModelWrapper, backend: str,
                           fpga_part: str) -> ModelWrapper
```

Set ``preferred_impl_style`` on all HW nodes and run SpecializeLayers.

<a id="finn.benchmarking.dut.microbench_base.MicrobenchDUT"></a>

## MicrobenchDUT Objects

```python
class MicrobenchDUT(bench)
```

Base class for single-operator microbenchmarks (see module docstring).

<a id="finn.benchmarking.dut.microbench_base.MicrobenchDUT.PARAMS"></a>

#### PARAMS

parameter name -> short description (documentation for configs and the sampler)

<a id="finn.benchmarking.dut.microbench_base.MicrobenchDUT.validate"></a>

#### validate

```python
@staticmethod
def validate(params: dict) -> str | None
```

Return a rejection reason for invalid parameter sets, None if valid.

<a id="finn.benchmarking.dut.microbench_base.MicrobenchDUT.param_space"></a>

#### param\_space

```python
@classmethod
def param_space(cls) -> ParamSpace
```

Return the declarative parameter space for random sampling (see param_space.py).

<a id="finn.benchmarking.dut.microbench_base.MicrobenchDUT.make_model"></a>

#### make\_model

```python
@classmethod
def make_model(cls, params: dict,
               fpga_part: str) -> tuple[ModelWrapper, dict[str, Any]]
```

Build the single-node model and return it with the dut_info dict.

<a id="finn.benchmarking.dut.microbench_base.MicrobenchDUT.sampling_constraint"></a>

#### sampling\_constraint

```python
@staticmethod
def sampling_constraint(params: dict) -> str | None
```

Reason why a valid parameter set is left out of the random sampling, or None.

``validate()`` says what can be built; this bounds the region the sampler draws
from (e.g. to keep builds tractable). Grid configurations are not affected.

<a id="finn.benchmarking.dut.microbench_base.MicrobenchDUT.sample_validate"></a>

#### sample\_validate

```python
@classmethod
def sample_validate(cls, params: dict) -> str | None
```

``validate()`` plus ``sampling_constraint()``: what the random sampler accepts.

<a id="finn.benchmarking.dut.microbench_base.MicrobenchDUT.build_steps"></a>

#### build\_steps

```python
@classmethod
def build_steps(cls, params: dict) -> list[str]
```

Build steps for this parameter set (default: the full microbenchmark flow).

A run that requests ``rtlsim_performance`` in ``generate_outputs`` additionally gets
the RTL performance simulation, which the default flow leaves out for its run time.

<a id="finn.benchmarking.dut.microbench_base.MicrobenchDUT.sample_defaults"></a>

#### sample\_defaults

```python
@classmethod
def sample_defaults(cls) -> dict[str, Any]
```

Return the fixed parameters every sampled run of this DUT needs (configs override).

<a id="finn.benchmarking.dut.eltwise"></a>

---

## finn.benchmarking.dut.mvau

MVAU (Matrix Vector Activation Unit) benchmarking module for FINN.

This module provides micro-benchmarking capabilities for FINN's MVAU operator.
The module supports both HLS and RTL backend implementations with configurable
sparsity patterns, data types, and folding parameters.

Key Features:
    - Synthetic MVAU model generation with configurable dimensions and data types
    - Support for various sparsity patterns (unstructured, structured row/column)
    - HLS and RTL backend compatibility with appropriate constraints
    - Automatic SIMD/PE folding parameter calculation and validation
    - Weight and threshold generation with realistic accumulator ranges
    - Integration with FINN's dataflow build pipeline for complete benchmarking

Classes:
    bench_mvau: Specialized benchmark implementation for MVAU operations

<a id="finn.benchmarking.dut.mvau.resolve_folding"></a>

#### resolve\_folding

```python
def resolve_folding(params: dict) -> tuple[int, int] | None
```

(simd, pe) from the sf/nf folding factors (-1 = maximum folding) or, if ``sf`` is not
given, directly from ``simd``/``pe``; None if the folding is invalid.

<a id="finn.benchmarking.dut.mvau.bench_mvau"></a>

## bench\_mvau Objects

```python
class bench_mvau(MicrobenchDUT)
```

Specialized benchmark class for FINN Matrix Vector Activation Unit (MVAU) operations.

This class extends the microbenchmark base class to provide MVAU-specific model
generation. It supports synthetic model creation with configurable matrix dimensions,
data types, sparsity patterns, and folding parameters for both the HLS and the RTL
backend.

Supported Features:
    - Matrix dimensions: configurable input/output widths (mw, mh)
    - Data types: BINARY, BIPOLAR, INT4, INT8, etc. for weights, inputs, and outputs
    - Sparsity: unstructured, structured (row/column), regular patterns
    - Folding: SIMD/PE parameters via the folding factors sf/nf (-1 = maximum)
    - Backends: HLS (LUT-based) and RTL (DSP-based, or the LUT-only distributed-arithmetic
      core for embedded weights) implementations
    - Memory modes: const, internal_embedded, internal_decoupled
    - Activation functions: configurable threshold-based quantization

<a id="finn.benchmarking.dut.mvau.bench_mvau.validate"></a>

#### validate

```python
@staticmethod
def validate(params: dict) -> str | None
```

Reason why ``params`` cannot be built, or None if the configuration is valid.

<a id="finn.benchmarking.dut.mvau.bench_mvau.sampling_constraint"></a>

#### sampling\_constraint

```python
@staticmethod
def sampling_constraint(params: dict) -> str | None
```

Keep the weight tile of sampled HLS MVAUs within ``MAX_ALLOWED_AP_INT_W`` bits.

Streamed weights need this to build (see ``validate``). Embedded weights do not, but
the database was sampled under the same bound for every mem_mode and tiles beyond it
are mostly too large for the one-hour tool limit; grid configurations (e.g. the
fully unrolled distributed-arithmetic baselines) may exceed it.

<a id="finn.benchmarking.dut.mvau.bench_mvau.param_space"></a>

#### param\_space

```python
@classmethod
def param_space(cls) -> ParamSpace
```

Return the sampling dimensions of this DUT (see ``finn.benchmarking.param_space``).

<a id="finn.benchmarking.dut.mvau.bench_mvau.make_model"></a>

#### make\_model

```python
@classmethod
def make_model(cls, params: dict, fpga_part: str) -> tuple[ModelWrapper, dict]
```

Build the single-node model for ``params`` and return it with its dut_info.

<a id="finn.benchmarking.sampling"></a>

---

## finn.benchmarking.dut.pool

Pool (HLS) microbenchmark DUT: MaxPool and QuantAvgPool.

<a id="finn.benchmarking.dut.pool.quant_avg_pool_accum_bits"></a>

#### quant\_avg\_pool\_accum\_bits

```python
def quant_avg_pool_accum_bits(ibits: int, k: int) -> int
```

Accumulator width of QuantAvgPool2d (as ``qonnx.custom_op.general.QuantAvgPool2d``).

<a id="finn.benchmarking.dut.pool.bench_pool"></a>

## bench\_pool Objects

```python
class bench_pool(MicrobenchDUT)
```

Microbenchmark DUT of the pooling (Pool HLS)
operator; parameters in ``PARAMS``.

<a id="finn.benchmarking.dut.pool.bench_pool.validate"></a>

#### validate

```python
@staticmethod
def validate(params: dict) -> str | None
```

Reason why ``params`` cannot be built, or None if the configuration is valid.

<a id="finn.benchmarking.dut.pool.bench_pool.param_space"></a>

#### param\_space

```python
@classmethod
def param_space(cls) -> ParamSpace
```

Return the sampling dimensions of this DUT (see ``finn.benchmarking.param_space``).

<a id="finn.benchmarking.dut.pool.bench_pool.make_model"></a>

#### make\_model

```python
@classmethod
def make_model(cls, params: dict, fpga_part: str) -> tuple[ModelWrapper, dict]
```

Build the single-node model for ``params`` and return it with its dut_info.

<a id="finn.benchmarking.dut.swg"></a>

---

## finn.benchmarking.dut.swg

ConvolutionInputGenerator (sliding window generator, RTL) microbenchmark DUT.

<a id="finn.benchmarking.dut.swg.bench_swg"></a>

## bench\_swg Objects

```python
class bench_swg(MicrobenchDUT)
```

Microbenchmark DUT of the sliding window generator (ConvolutionInputGenerator RTL)
operator; parameters in ``PARAMS``.

<a id="finn.benchmarking.dut.swg.bench_swg.validate"></a>

#### validate

```python
@staticmethod
def validate(params: dict) -> str | None
```

Reason why ``params`` cannot be built, or None if the configuration is valid.

<a id="finn.benchmarking.dut.swg.bench_swg.param_space"></a>

#### param\_space

```python
@classmethod
def param_space(cls) -> ParamSpace
```

Return the sampling dimensions of this DUT (see ``finn.benchmarking.param_space``).

<a id="finn.benchmarking.dut.swg.bench_swg.make_model"></a>

#### make\_model

```python
@classmethod
def make_model(cls, params: dict, fpga_part: str) -> tuple[ModelWrapper, dict]
```

Build the single-node model for ``params`` and return it with its dut_info.

<a id="finn.benchmarking.dut.thresholding"></a>

---

## finn.benchmarking.dut.synthetic\_nonlinear

Synthetic nonlinear CNN benchmarking module for FINN.

This module provides capabilities for generating and benchmarking synthetic nonlinear
convolutional neural network models. This is used mostly to test FIFO sizing.

Key Features:
    - Synthetic CNN generation with configurable branching topologies
    - Parallel branch processing with split-process-merge patterns
    - Convolutional building blocks with configurable parameters
    - Support for various folding configurations and parallel processing
    - Integration with FINN's dataflow build pipeline for comprehensive analysis

Classes:
    bench_synthetic_nonlinear: Benchmark class for synthetic nonlinear CNNs

<a id="finn.benchmarking.dut.synthetic_nonlinear.bench_synthetic_nonlinear"></a>

## bench\_synthetic\_nonlinear Objects

```python
class bench_synthetic_nonlinear(bench)
```

Specialized benchmark class for synthetic nonlinear CNN topologies.

This class extends the base benchmark framework to generate and evaluate
complex synthetic CNN models with branching topologies.

Model Generation Features:
    - Configurable number of layers per branch (lb_num_layers, rb_num_layers)
    - Adjustable spatial dimensions and channel counts
    - Flexible folding parameters (SIMD, PE, parallel_window)

<a id="finn.benchmarking.dut"></a>

---

## finn.benchmarking.dut.thresholding

Thresholding (standalone activation) microbenchmark DUT (HLS and RTL backends).

<a id="finn.benchmarking.dut.thresholding.bench_thresholding"></a>

## bench\_thresholding Objects

```python
class bench_thresholding(MicrobenchDUT)
```

Microbenchmark DUT of the multi-threshold activation (Thresholding HLS/RTL)
operator; parameters in ``PARAMS``.

<a id="finn.benchmarking.dut.thresholding.bench_thresholding.validate"></a>

#### validate

```python
@staticmethod
def validate(params: dict) -> str | None
```

Reason why ``params`` cannot be built, or None if the configuration is valid.

<a id="finn.benchmarking.dut.thresholding.bench_thresholding.param_space"></a>

#### param\_space

```python
@classmethod
def param_space(cls) -> ParamSpace
```

Return the sampling dimensions of this DUT (see ``finn.benchmarking.param_space``).

<a id="finn.benchmarking.dut.thresholding.bench_thresholding.make_model"></a>

#### make\_model

```python
@classmethod
def make_model(cls, params: dict, fpga_part: str) -> tuple[ModelWrapper, dict]
```

Build the single-node model for ``params`` and return it with its dut_info.

<a id="finn.benchmarking.dut.vvau"></a>

---

## finn.benchmarking.dut.vvau

VVAU (vector-vector activation unit, depthwise convolution) microbenchmark DUT.

<a id="finn.benchmarking.dut.vvau.bench_vvau"></a>

## bench\_vvau Objects

```python
class bench_vvau(MicrobenchDUT)
```

Microbenchmark DUT of the vector-vector activation unit (VVAU HLS/RTL)
operator; parameters in ``PARAMS``.

<a id="finn.benchmarking.dut.vvau.bench_vvau.validate"></a>

#### validate

```python
@staticmethod
def validate(params: dict) -> str | None
```

Reason why ``params`` cannot be built, or None if the configuration is valid.

<a id="finn.benchmarking.dut.vvau.bench_vvau.param_space"></a>

#### param\_space

```python
@classmethod
def param_space(cls) -> ParamSpace
```

Return the sampling dimensions of this DUT (see ``finn.benchmarking.param_space``).

<a id="finn.benchmarking.dut.vvau.bench_vvau.make_model"></a>

#### make\_model

```python
@classmethod
def make_model(cls, params: dict, fpga_part: str) -> tuple[ModelWrapper, dict]
```

Build the single-node model for ``params`` and return it with its dut_info.

<a id="finn.benchmarking.dut.fifo"></a>

---

## finn.benchmarking.exchange

Exchange of benchmark artifacts between CI runners via a shared filesystem.

The build job (cluster), the measurement job (FPGA board) and the result collection job run
on different GitLab runners. Instead of GitLab artifacts (which hit size limits with
hundreds of bitstreams), the large per-run artifacts are exchanged through a directory on
the cluster fileshare that is mounted on all runners, possibly under different paths::

    <FINN_BENCH_EXCHANGE_DIR>/CI_<pipeline id>/
        CREATED                                    # marker, mtime used for retention
        build_artifacts[_followup]/
            runs_output/run_<id>/{reports/, deploy.zip, DONE}
            TASK_<k>_DONE
        measurement_artifacts[_followup]/
            runs_output/run_<id>/{reports/, DONE}

Every job exports ``FINN_BENCH_EXCHANGE_DIR`` from its runner-specific project variable
(``OTUS_EXCHANGE_DIR``, ``BOARD_EXCHANGE_DIR``, ``LOCAL_EXCHANGE_DIR``). If the variable is
unset (local runs, old pipelines), all paths fall back to the previous layout relative to
the working directory (``build_artifacts/...``), so nothing changes for local use.

Completion is signalled with ``DONE`` markers written atomically; consumers never trust a
``deploy.zip`` without one (a SLURM time-out may kill a task mid-archive).

Stdlib only: this module is imported by the PYNQ python on the board and by the bare
python of the collection runner via ``sys.path.insert(0, "<repo>/src")``.

<a id="finn.benchmarking.exchange.exchange_root"></a>

#### exchange\_root

```python
def exchange_root() -> Path | None
```

Root of the exchange directory from the environment, None if unset or empty.

<a id="finn.benchmarking.exchange.pipeline_dir_name"></a>

#### pipeline\_dir\_name

```python
def pipeline_dir_name(pipeline_id: str | None = None) -> str
```

Name of the per-pipeline subdirectory: ``$FINN_BENCH_EXCHANGE_PIPELINE`` if set,
else ``CI_<pipeline_id>`` (default ``$CI_PIPELINE_ID``), else ``local``.

<a id="finn.benchmarking.exchange.pipeline_exchange_dir"></a>

#### pipeline\_exchange\_dir

```python
def pipeline_exchange_dir(create: bool = False) -> Path | None
```

``<root>/<pipeline dir>``, None if no exchange root is configured. With ``create``
the directory (and its CREATED marker) is created.

<a id="finn.benchmarking.exchange.artifacts_dir"></a>

#### artifacts\_dir

```python
def artifacts_dir(kind: str,
                  followup: bool = False,
                  base: PathLike | None = None) -> Path
```

Directory holding the ``runs_output`` tree of one kind (``build``/``measurement``):
inside the pipeline exchange dir if configured, else ``<base>/<kind>_artifacts`` as
before (``base`` defaults to the working directory).

<a id="finn.benchmarking.exchange.run_dir"></a>

#### run\_dir

```python
def run_dir(kind: str,
            run_id: int,
            followup: bool = False,
            base: PathLike | None = None) -> Path
```

``<artifacts dir>/runs_output/run_<id>``.

<a id="finn.benchmarking.exchange.list_run_ids"></a>

#### list\_run\_ids

```python
def list_run_ids(kind: str,
                 followup: bool = False,
                 base: PathLike | None = None,
                 require_done: bool | None = None) -> list[int]
```

Sorted run ids found under ``<artifacts dir>/runs_output``; [] if it does not exist.

``require_done=True`` only returns runs with a DONE marker, ``False`` all runs, ``None``
(default) requires the marker only if at least one run has one (old trees without
markers are consumed as before).

<a id="finn.benchmarking.exchange.mark_done"></a>

#### mark\_done

```python
def mark_done(run_path: PathLike, status: str, **info: Any) -> Path
```

Atomically write the DONE marker (JSON with status, time and extra info).

<a id="finn.benchmarking.exchange.is_done"></a>

#### is\_done

```python
def is_done(run_path: PathLike) -> bool
```

Whether a run directory carries a DONE marker.

<a id="finn.benchmarking.exchange.read_done"></a>

#### read\_done

```python
def read_done(run_path: PathLike) -> dict | None
```

Contents of the DONE marker, None if absent or unreadable.

<a id="finn.benchmarking.exchange.ensure_dir"></a>

#### ensure\_dir

```python
def ensure_dir(path: PathLike, mode: int = 0o2775) -> Path
```

Create ``path`` (parents included) and make it group-writable with the setgid bit so
that the different runner users can share it (best effort: chmod errors are ignored).

<a id="finn.benchmarking.exchange.check_writable"></a>

#### check\_writable

```python
def check_writable(path: PathLike) -> None
```

Create and delete a probe file; raise RuntimeError with a hint if that fails.

<a id="finn.benchmarking.exchange.set_shared_umask"></a>

#### set\_shared\_umask

```python
def set_shared_umask() -> None
```

Make files created by this process group-writable when an exchange dir is used.

<a id="finn.benchmarking.exchange.chown_to_sudo_user"></a>

#### chown\_to\_sudo\_user

```python
def chown_to_sudo_user(path: PathLike) -> None
```

When running under sudo, hand the files created under ``path`` back to the invoking
user (``SUDO_UID``/``SUDO_GID``) so the runner user can delete them later.

<a id="finn.benchmarking.exchange.cleanup_pipeline"></a>

#### cleanup\_pipeline

```python
def cleanup_pipeline(pipeline_dir: PathLike,
                     patterns: tuple[str, ...] = ("deploy.zip", ),
                     dry_run: bool = False) -> dict
```

Delete the large per-run files (default: ``deploy.zip``) of one pipeline directory,
keeping the reports. Returns ``{"files": n, "bytes": total}``.

<a id="finn.benchmarking.exchange.cleanup_stale"></a>

#### cleanup\_stale

```python
def cleanup_stale(
    root: PathLike,
    max_age_days: float,
    dry_run: bool = False,
    keep: tuple[str, ...] = ()) -> list[Path]
```

Delete pipeline directories under ``root`` whose CREATED marker is older than
``max_age_days``. Only ``CI_*`` directories with a marker are considered; the current
pipeline's directory and names in ``keep`` are never touched.

<a id="finn.benchmarking.exchange.describe"></a>

#### describe

```python
def describe() -> str
```

One-line description of the resolved exchange configuration for job logs.

<a id="finn.benchmarking.param_space"></a>

---

## finn.benchmarking.param\_space

Declarative parameter spaces for microbenchmark DUTs.

A :data:`ParamSpace` maps parameter names to :class:`Dimension` objects in sampling order.
Dimensions are sampled one after another and may depend on the values sampled so far
(``partial``), e.g. a folding factor that must divide a previously sampled matrix width.
The sampler in :mod:`finn.benchmarking.sampling` draws candidates from a space and hands
them to the DUT's ``validate`` function, which encodes the remaining cross-parameter
constraints.

Pure python (random/math only) so that it can be used and tested without FINN.

<a id="finn.benchmarking.param_space.Dimension"></a>

## Dimension Objects

```python
@runtime_checkable
class Dimension(Protocol)
```

One sampled parameter.

<a id="finn.benchmarking.param_space.Dimension.sample"></a>

#### sample

```python
def sample(rng: random.Random, partial: dict) -> Any
```

Draw a value; ``partial`` holds the parameters sampled so far.

<a id="finn.benchmarking.param_space.Choice"></a>

## Choice Objects

```python
@dataclass(frozen=True)
class Choice()
```

Uniform (or weighted) choice from a fixed list of values.

<a id="finn.benchmarking.param_space.Choice.sample"></a>

#### sample

```python
def sample(rng: random.Random, partial: dict) -> Any
```

Draw a value of this dimension; ``partial`` holds the already sampled parameters.

<a id="finn.benchmarking.param_space.IntRange"></a>

## IntRange Objects

```python
@dataclass(frozen=True)
class IntRange()
```

Integer in ``[lo, hi]``; ``log=True`` samples log-uniformly; ``step`` rounds to a grid.

<a id="finn.benchmarking.param_space.IntRange.sample"></a>

#### sample

```python
def sample(rng: random.Random, partial: dict) -> int
```

Draw a value of this dimension; ``partial`` holds the already sampled parameters.

<a id="finn.benchmarking.param_space.Pow2Range"></a>

## Pow2Range Objects

```python
@dataclass(frozen=True)
class Pow2Range()
```

Power of two in ``[lo, hi]`` (log-uniform, i.e. uniform over the exponents).

<a id="finn.benchmarking.param_space.Pow2Range.values"></a>

#### values

```python
def values() -> list[int]
```

All powers of two in ``[lo, hi]``.

<a id="finn.benchmarking.param_space.Pow2Range.sample"></a>

#### sample

```python
def sample(rng: random.Random, partial: dict) -> int
```

Draw a value of this dimension; ``partial`` holds the already sampled parameters.

<a id="finn.benchmarking.param_space.FloatRange"></a>

## FloatRange Objects

```python
@dataclass(frozen=True)
class FloatRange()
```

Float in ``[lo, hi]``; ``log=True`` samples log-uniformly; ``step`` rounds to a grid.

<a id="finn.benchmarking.param_space.FloatRange.sample"></a>

#### sample

```python
def sample(rng: random.Random, partial: dict) -> float
```

Draw a value of this dimension; ``partial`` holds the already sampled parameters.

<a id="finn.benchmarking.param_space.divisors"></a>

#### divisors

```python
def divisors(n: int, pow2: bool = False) -> list[int]
```

All divisors of ``n`` (or only its power-of-two divisors).

<a id="finn.benchmarking.param_space.Divisor"></a>

## Divisor Objects

```python
@dataclass(frozen=True)
class Divisor()
```

Uniform choice among the divisors of an earlier parameter ``of`` (e.g. SIMD dividing
the matrix width). ``extra`` values (e.g. ``-1`` for "maximum") are added with the given
total weight.

<a id="finn.benchmarking.param_space.Divisor.sample"></a>

#### sample

```python
def sample(rng: random.Random, partial: dict) -> int
```

Draw a value of this dimension; ``partial`` holds the already sampled parameters.

<a id="finn.benchmarking.param_space.Derived"></a>

## Derived Objects

```python
@dataclass(frozen=True)
class Derived()
```

Deterministic function of the parameters sampled so far.

<a id="finn.benchmarking.param_space.Derived.sample"></a>

#### sample

```python
def sample(rng: random.Random, partial: dict) -> Any
```

Draw a value of this dimension; ``partial`` holds the already sampled parameters.

<a id="finn.benchmarking.param_space.Fixed"></a>

## Fixed Objects

```python
@dataclass(frozen=True)
class Fixed()
```

A constant value (kept in the space so that it is part of the parameter key).

<a id="finn.benchmarking.param_space.Fixed.sample"></a>

#### sample

```python
def sample(rng: random.Random, partial: dict) -> Any
```

Draw a value of this dimension; ``partial`` holds the already sampled parameters.

<a id="finn.benchmarking.param_space.ParamSpace"></a>

#### ParamSpace

Parameter name -> dimension, in sampling order (conditional dimensions after their deps)

<a id="finn.benchmarking.param_space.SpaceOverride"></a>

## SpaceOverride Objects

```python
@dataclass
class SpaceOverride()
```

Overrides applied to a DUT's default space (see ``finn.benchmarking.sampling``).

<a id="finn.benchmarking.param_space.sample_params"></a>

#### sample\_params

```python
def sample_params(space: ParamSpace,
                  rng: random.Random,
                  fixed: dict | None = None) -> dict
```

Draw one parameter set: fixed values first, then every dimension in space order.

<a id="finn.benchmarking.param_space.Conditional"></a>

## Conditional Objects

```python
@dataclass(frozen=True)
class Conditional()
```

Select a dimension depending on the value of an earlier parameter ``on``:
``cases[key(value)]`` if present, else ``default``. Lists are looked up as tuples.

<a id="finn.benchmarking.param_space.Conditional.sample"></a>

#### sample

```python
def sample(rng: random.Random, partial: dict) -> Any
```

Draw a value of this dimension; ``partial`` holds the already sampled parameters.

<a id="finn.interface"></a>

---

## finn.benchmarking.sampling

Expansion of benchmark configurations, including random sampling of microbenchmarks.

A benchmark config is a list of entries. A plain entry maps every parameter to a list of
values and is expanded to the Cartesian product (as before). An entry with ``mode: sample``
draws ``num_samples`` parameter sets at random from the DUT's declarative parameter space
(``MicrobenchDUT.param_space()``), rejects sets the DUT's ``validate()`` refuses and,
with ``skip_existing``, sets already present in the microbenchmark result database::

    - mode: sample
      dut: mvau
      num_samples: 200
      seed: 1234              # optional; default $SAMPLE_SEED, else CI_PIPELINE_ID, else 0
      skip_existing: true     # false | true (runs with status ok) | "all" (any status)
      max_attempts: 20000     # default 50 * num_samples
      space:                  # optional overrides of the DUT's default space
        mw: {type: pow2, lo: 16, hi: 1024}
        idt: {type: choice, values: [INT2, INT4, INT8]}
      board: RFSoC2x2         # any other key: scalar = fixed value, list = uniform choice

The expansion is deterministic for a given seed, so every SLURM array task derives the same
run list. When an exchange directory is available (see :mod:`finn.benchmarking.exchange`),
the first task additionally publishes its expansion and later tasks read it, which also
covers the case that the database changes between task starts.

Pure python: DUT classes are passed in, so the module is testable without FINN.

<a id="finn.benchmarking.sampling.RESERVED_KEYS"></a>

#### RESERVED\_KEYS

Keys of a sample entry that are not run parameters

<a id="finn.benchmarking.sampling.SampleStats"></a>

## SampleStats Objects

```python
@dataclass
class SampleStats()
```

Outcome of sampling one config entry.

<a id="finn.benchmarking.sampling.SampleStats.to_dict"></a>

#### to\_dict

```python
def to_dict() -> dict
```

Plain dict for ``sampling_stats.json``.

<a id="finn.benchmarking.sampling.dimension_from_config"></a>

#### dimension\_from\_config

```python
def dimension_from_config(cfg: Any) -> Dimension
```

Build a dimension from its config form: a list (uniform choice), a scalar (fixed) or
a dict ``{type: choice|pow2|int|float, ...}``.

<a id="finn.benchmarking.sampling.build_space"></a>

#### build\_space

```python
def build_space(base: ParamSpace, entry: dict) -> tuple[ParamSpace, dict]
```

Apply an entry's ``space`` overrides and extra keys to a DUT's default space.

Returns the space (base order, overridden dimensions in place, new keys appended) and
the fixed values (scalars given directly in the entry).

<a id="finn.benchmarking.sampling.default_seed"></a>

#### default\_seed

```python
def default_seed(entry_index: int = 0) -> int
```

``$SAMPLE_SEED``, else ``$CI_PIPELINE_ID``, else 0; plus the entry index so that
several sample entries of one config draw different sequences.

<a id="finn.benchmarking.sampling.sample_entry"></a>

#### sample\_entry

```python
def sample_entry(
    entry: dict,
    space: ParamSpace,
    validate: Callable[[dict], str | None],
    existing: set[tuple] | None = None,
    rng: random.Random | None = None,
    fixed: dict | None = None,
    irrelevant: tuple[str, ...] = IRRELEVANT_PARAMS
) -> tuple[list[dict], SampleStats]
```

Draw ``entry["num_samples"]`` valid, mutually distinct parameter sets that are not in
``existing`` (keys as :func:`params_key` over the sampled + fixed names).

<a id="finn.benchmarking.sampling.expand_config"></a>

#### expand\_config

```python
def expand_config(
        config: list[dict],
        dut_registry: dict[str, type],
        database_path: str | None = None
) -> tuple[list[dict], list[SampleStats]]
```

Expand all entries of a benchmark config into the flat list of run parameter sets.

Plain entries are expanded to their Cartesian product; ``mode: sample`` entries are
sampled from ``dut_registry[dut].param_space()`` (see module docstring). ``database_path``
(the microbenchmark database) enables ``skip_existing``; if it is None the check is
skipped with a warning.

<a id="finn.benchmarking.sampling.pop_sampling_info"></a>

#### pop\_sampling\_info

```python
def pop_sampling_info(params: dict) -> dict | None
```

Remove and return the sampling bookkeeping added by :func:`expand_config`.

<a id="finn.benchmarking.sampling.publish_expanded"></a>

#### publish\_expanded

```python
def publish_expanded(directory: Path,
                     config_expanded: list[dict],
                     wait_s: float = 120.0) -> list[dict]
```

First-writer-wins publication of the expanded config in a shared directory.

The first caller (holding the ``.lock`` created with O_EXCL) writes the file and
returns its own list; later callers wait for the file and return its content, so all
SLURM array tasks of a job work on the same expansion.

<a id="finn.benchmarking.bench"></a>

---

## finn.benchmarking.util

Utility functions for benchmarking and report processing.

<a id="finn.benchmarking.util.summarize_table"></a>

#### summarize\_table

```python
def summarize_table(table: ET.Element) -> dict[str, Any]
```

Summarize table data into a structured dictionary format.

Parses XML table structure to extract headers and row data,
organizing the information into a summary dictionary for easier
processing and analysis of benchmarking results.

**Arguments**:

- `table` - XML table element to summarize
  

**Returns**:

- `dict` - Summary containing headers and processed row data

<a id="finn.benchmarking.util.summarize_section"></a>

#### summarize\_section

```python
def summarize_section(section: ET.Element) -> dict[str, Any]
```

Summarize report section.

<a id="finn.benchmarking.util.power_xml_to_dict"></a>

#### power\_xml\_to\_dict

```python
def power_xml_to_dict(xml_path: str | Path) -> dict[str, Any]
```

Convert power XML to dictionary.

<a id="finn.benchmarking.util.delete_dir_contents"></a>

#### delete\_dir\_contents

```python
def delete_dir_contents(dir_path: str | Path) -> None
```

Delete directory contents.

<a id="finn.benchmarking.util.merge_dicts"></a>

#### merge\_dicts

```python
def merge_dicts(a: dict[str, Any], b: dict[str, Any]) -> dict[str, Any]
```

Merge multiple dictionaries.

<a id="finn.benchmarking.util.merge_logs"></a>

#### merge\_logs

```python
def merge_logs(log_a: str | Path, log_b: str | Path,
               log_out: str | Path) -> None
```

Merge log files.

<a id="finn.benchmarking.bench_base"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*