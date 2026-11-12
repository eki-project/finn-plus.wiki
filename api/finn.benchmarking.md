This page contains the complete API reference for all modules in the `finn.benchmarking` package.

## Table of Contents

- [finn.benchmarking.bench](#finnbenchmarkingbench)
- [finn.benchmarking.bench\_base](#finnbenchmarkingbench_base)
- [finn.benchmarking.dut.bench\_mvau\_multi\_dnn](#finnbenchmarkingdutbench_mvau_multi_dnn)
- [finn.benchmarking.dut.mvau](#finnbenchmarkingdutmvau)
- [finn.benchmarking.dut.synthetic\_nonlinear](#finnbenchmarkingdutsynthetic_nonlinear)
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
def start_bench_run(config_name: str) -> int | None
```

Start a benchmarking run with the specified configuration.

This function handles both SLURM cluster execution and local testing,
loading configuration files, expanding parameter combinations, and
distributing work across available tasks.

**Arguments**:

- `config_name` _str_ - Name of configuration file or path to config file
  

**Returns**:

- `int` - Exit code (0 for success, 1 for failure)

<a id="finn.benchmarking.bench_base"></a>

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
def save_local_artifacts_collection() -> None
```

Save all collected local artifacts for debugging.

This method should be called upon successful or failed completion of a run.
It processes all artifacts in the local_artifacts_collection list and saves
them to the local save directory.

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

<a id="finn.benchmarking.util"></a>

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

<a id="finn.benchmarking.dut.mvau"></a>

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

<a id="finn.benchmarking.dut.mvau.bench_mvau"></a>

## bench\_mvau Objects

```python
class bench_mvau(bench)
```

Specialized benchmark class for FINN Matrix Vector Activation Unit (MVAU) operations.

This class extends the base benchmark class to provide MVAU-specific model generation
and benchmarking capabilities. It supports synthetic model creation with configurable
matrix dimensions, data types, sparsity patterns, and folding parameters.

The class handles both HLS and RTL backend implementations with appropriate constraints
and optimizations. It generates realistic MVAU models for performance characterization
and resource utilization analysis.

Supported Features:
    - Matrix dimensions: configurable input/output widths (mw, mh)
    - Data types: BINARY, BIPOLAR, INT4, INT8, etc. for weights, inputs, and outputs
    - Sparsity: unstructured, structured (row/column), regular patterns
    - Folding: SIMD/PE parameters for parallel processing optimization
    - Backends: HLS (LUT-based) and RTL (DSP-based) implementations
    - Memory modes: const, internal_embedded, internal_decoupled
    - Activation functions: configurable threshold-based quantization

<a id="finn.xsi.setup"></a>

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

<a id="finn.benchmarking.dut.bench_mvau_multi_dnn"></a>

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

<a id="finn.benchmarking.dut.synthetic_nonlinear"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*