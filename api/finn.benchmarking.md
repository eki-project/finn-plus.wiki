This page contains the complete API reference for all modules in the `finn.benchmarking` package.

## Table of Contents

- [finn.benchmarking.bench](#finnbenchmarkingbench)
- [finn.benchmarking.bench\_base](#finnbenchmarkingbench_base)
- [finn.benchmarking.dut.mvau](#finnbenchmarkingdutmvau)
- [finn.benchmarking.dut.synthetic\_nonlinear](#finnbenchmarkingdutsynthetic_nonlinear)
- [finn.benchmarking.dut.transformer](#finnbenchmarkingduttransformer)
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
class PrefixPrinter(object)
```

Custom stream handler that adds a prefix to console output for run identification.

<a id="finn.benchmarking.bench.PrefixPrinter.__init__"></a>

#### \_\_init\_\_

```python
def __init__(prefix, originalstream)
```

Initialize the prefix printer with a prefix string and target stream.

<a id="finn.benchmarking.bench.PrefixPrinter.write"></a>

#### write

```python
def write(buf)
```

Write buffer content with prefix to the target stream.

<a id="finn.benchmarking.bench.PrefixPrinter.flush"></a>

#### flush

```python
def flush()
```

Flush the target stream.

<a id="finn.benchmarking.bench.start_bench_run"></a>

#### start\_bench\_run

```python
def start_bench_run(config_name)
```

Start a benchmarking run with the specified configuration.

This function handles both SLURM cluster execution and local testing,
loading configuration files, expanding parameter combinations, and
distributing work across available tasks.

**Arguments**:

- `config_name` _str_ - Name of configuration file or path to config file
  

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
def __init__(params,
             task_id,
             run_id,
             work_dir,
             artifacts_dir,
             save_dir,
             debug=True)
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
def save_artifacts_collection()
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
def save_local_artifacts_collection()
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
def run()
```

Execute the benchmark run.

This method defaults to running the complete FINN build flow but may be
overridden by subclasses to implement custom benchmark sequences.

**Returns**:

- `str` - Status of the benchmark run. Returns "skipped" if the benchmark
  cannot be executed with the given parameters.

<a id="finn.core.onnx_exec"></a>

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

<a id="finn.benchmarking.bench"></a>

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

<a id="finn.benchmarking.dut.mvau"></a>

---

## finn.benchmarking.dut.transformer

Transformer benchmarking module adapted from Christoph's attention-dummy repository.

<a id="finn.benchmarking.dut.transformer.seed"></a>

#### seed

```python
def seed(s)
```

Seeds all relevant random number generators to the same seed for reproducibility.

<a id="finn.benchmarking.dut.transformer.weight_quantizer"></a>

#### weight\_quantizer

```python
def weight_quantizer(bits, _signed=True)
```

Derives a weight quantizer, leaving bit-width and signedness configurable.

<a id="finn.benchmarking.dut.transformer.bias_quantizer"></a>

#### bias\_quantizer

```python
def bias_quantizer(bits, _signed=True)
```

Derives a bias quantizer, leaving bit-width and signedness configurable.

<a id="finn.benchmarking.dut.transformer.act_quantizer"></a>

#### act\_quantizer

```python
def act_quantizer(bits, _signed=True)
```

Derives an activation quantizer, leaving bit-width and signedness configurable.

<a id="finn.benchmarking.dut.transformer.get_norm"></a>

#### get\_norm

```python
def get_norm(key, normalized_shape)
```

Gets the normalization layer from configuration key.

<a id="finn.benchmarking.dut.transformer.get_mask"></a>

#### get\_mask

```python
def get_mask(key, length)
```

Gets the attention mask from configuration key and shape.

<a id="finn.benchmarking.dut.transformer.TransformerBlock"></a>

## TransformerBlock Objects

```python
class TransformerBlock(torch.nn.Module)
```

Single-layer scaled dot-product attention block with MLP and normalization.

<a id="finn.benchmarking.dut.transformer.TransformerBlock.__init__"></a>

#### \_\_init\_\_

```python
def __init__(num_heads, emb_dim, mlp_dim, seq_len, bias, norm, mask, bits)
```

Initializes the model and registers the module parameters.

<a id="finn.benchmarking.dut.transformer.TransformerBlock.forward"></a>

#### forward

```python
def forward(x)
```

Forward pass adding sinusoidal positional encoding to input tensor.

<a id="finn.benchmarking.dut.transformer.QuantSinusoidalPositionalEncoding"></a>

## QuantSinusoidalPositionalEncoding Objects

```python
class QuantSinusoidalPositionalEncoding(torch.nn.Module)
```

Quantized sinusoidal positional encoding layer.

<a id="finn.benchmarking.dut.transformer.QuantSinusoidalPositionalEncoding.__init__"></a>

#### \_\_init\_\_

```python
def __init__(input_quant, output_quant, return_quant_tensor)
```

Initializes the model and registers the module parameters.

<a id="finn.benchmarking.dut.transformer.QuantSinusoidalPositionalEncoding.forward"></a>

#### forward

```python
def forward(x)
```

Forward pass adding sinusoidal positional encoding to input tensor.

<a id="finn.benchmarking.dut.transformer.QuantLearnedPositionalEncoding"></a>

## QuantLearnedPositionalEncoding Objects

```python
class QuantLearnedPositionalEncoding(torch.nn.Module)
```

Quantized learned positional encoding layer.

<a id="finn.benchmarking.dut.transformer.QuantLearnedPositionalEncoding.__init__"></a>

#### \_\_init\_\_

```python
def __init__(seq_len, emb_dim, input_quant, output_quant, return_quant_tensor)
```

Initializes the model and registers the module parameters.

<a id="finn.benchmarking.dut.transformer.QuantLearnedPositionalEncoding.reset_parameters"></a>

#### reset\_parameters

```python
def reset_parameters()
```

Resets/Initializes positional encoding parameters from normal distribution.

<a id="finn.benchmarking.dut.transformer.QuantLearnedPositionalEncoding.forward"></a>

#### forward

```python
def forward(x)
```

Forward pass adding learned positional encoding to input tensor.

<a id="finn.benchmarking.dut.transformer.LazyQuantLearnedPositionalEncoding"></a>

## LazyQuantLearnedPositionalEncoding Objects

```python
class LazyQuantLearnedPositionalEncoding(torch.nn.modules.lazy.LazyModuleMixin,
                                         QuantLearnedPositionalEncoding)
```

Lazy version of the learned encoding not requiring input dimensions at initialization,
inferring these at the first forward pass.

<a id="finn.benchmarking.dut.transformer.LazyQuantLearnedPositionalEncoding.__init__"></a>

#### \_\_init\_\_

```python
def __init__(input_quant, output_quant, return_quant_tensor)
```

Initializes lazy learned positional encoding with uninitialized parameters.

<a id="finn.benchmarking.dut.transformer.LazyQuantLearnedPositionalEncoding.reset_parameters"></a>

#### reset\_parameters

```python
def reset_parameters()
```

Resets parameters if already initialized, otherwise delegates to parent.

<a id="finn.benchmarking.dut.transformer.LazyQuantLearnedPositionalEncoding.initialize_parameters"></a>

#### initialize\_parameters

```python
def initialize_parameters(x)
```

Materializes uninitialized parameter tensor by inferring dimensions from input.

<a id="finn.benchmarking.dut.transformer.QuantBinaryPositionalEncoding"></a>

## QuantBinaryPositionalEncoding Objects

```python
class QuantBinaryPositionalEncoding(torch.nn.Module)
```

Quantized binary positional encoding layer.

<a id="finn.benchmarking.dut.transformer.QuantBinaryPositionalEncoding.__init__"></a>

#### \_\_init\_\_

```python
def __init__(input_quant, output_quant, return_quant_tensor)
```

Initializes binary positional encoding with quantized addition.

<a id="finn.benchmarking.dut.transformer.QuantBinaryPositionalEncoding.forward"></a>

#### forward

```python
def forward(x)
```

Forward pass adding binary positional encoding to input tensor.

<a id="finn.benchmarking.dut.transformer.get_positional_encoding"></a>

#### get\_positional\_encoding

```python
def get_positional_encoding(key, input_quant, output_quant,
                            return_quant_tensor)
```

Gets the positional encoding layer from configuration key, quantizers and shape.

<a id="finn.benchmarking.dut.transformer.unpack_from_quant"></a>

#### unpack\_from\_quant

```python
def unpack_from_quant(tensor: torch.Tensor | QuantTensor)
```

Unpacks the standard PyTorch tensor from a brevitas QuantTensor.

<a id="finn.benchmarking.dut.transformer.DummyTransformer"></a>

## DummyTransformer Objects

```python
class DummyTransformer(torch.nn.Module)
```

Dummy transformer encoder model.

<a id="finn.benchmarking.dut.transformer.DummyTransformer.__init__"></a>

#### \_\_init\_\_

```python
def __init__(num_layers,
             num_heads,
             emb_dim,
             mlp_dim,
             seq_len,
             bias,
             bits,
             norm="none",
             mask="none",
             positional_encoding="none")
```

Initializes the model and registers the module parameters.

<a id="finn.benchmarking.dut.transformer.DummyTransformer.forward"></a>

#### forward

```python
def forward(x)
```

Model forward pass.

<a id="finn.benchmarking.dut.transformer.is_norm_layer"></a>

#### is\_norm\_layer

```python
def is_norm_layer(module)
```

Check whether a layer is a normalization layer of some supported type.

<a id="finn.benchmarking.dut.transformer.patch_non_affine_norms"></a>

#### patch\_non\_affine\_norms

```python
def patch_non_affine_norms(model: torch.nn.Module)
```

Fixes export issues of normalization layers with disabled affine parameters.

<a id="finn.benchmarking.dut.transformer.bench_transformer"></a>

## bench\_transformer Objects

```python
class bench_transformer(bench)
```

Benchmark class for quantized transformer models.

<a id="finn.benchmarking.dut.synthetic_nonlinear"></a>

---

## finn.benchmarking.util

Utility functions for benchmarking and report processing.

<a id="finn.benchmarking.util.summarize_table"></a>

#### summarize\_table

```python
def summarize_table(table)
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
def summarize_section(section)
```

Summarize report section.

<a id="finn.benchmarking.util.power_xml_to_dict"></a>

#### power\_xml\_to\_dict

```python
def power_xml_to_dict(xml_path)
```

Convert power XML to dictionary.

<a id="finn.benchmarking.util.delete_dir_contents"></a>

#### delete\_dir\_contents

```python
def delete_dir_contents(dir)
```

Delete directory contents.

<a id="finn.benchmarking.util.merge_dicts"></a>

#### merge\_dicts

```python
def merge_dicts(a: dict, b: dict)
```

Merge multiple dictionaries.

<a id="finn.benchmarking.util.merge_logs"></a>

#### merge\_logs

```python
def merge_logs(log_a, log_b, log_out)
```

Merge log files.

<a id="finn.benchmarking.bench_base"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*