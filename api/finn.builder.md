This page contains the complete API reference for all modules in the `finn.builder` package.

## Table of Contents

- [finn.builder.build\_dataflow](#finnbuilderbuild_dataflow)
- [finn.builder.build\_dataflow\_config](#finnbuilderbuild_dataflow_config)
- [finn.builder.build\_dataflow\_steps](#finnbuilderbuild_dataflow_steps)
- [finn.builder.custom\_step\_library.transformer](#finnbuildercustom_step_librarytransformer)

---

## finn.builder.build\_dataflow

FINN dataflow build system.

This module provides the main build infrastructure for converting ONNX models
to FINN dataflow accelerators. It handles step resolution, logging, error handling,
and the complete build pipeline from ONNX input to hardware accelerator output.

<a id="finn.builder.build_dataflow.get_logfile_path"></a>

#### get\_logfile\_path

```python
def get_logfile_path(cfg: DataflowBuildConfig) -> str
```

Return the path to the logfile in the build dir.

<a id="finn.builder.build_dataflow.PrintLogger"></a>

## PrintLogger Objects

```python
class PrintLogger(object)
```

Custom stream handler that writes to both console and log file with timestamps.

<a id="finn.builder.build_dataflow.PrintLogger.__init__"></a>

#### \_\_init\_\_

```python
def __init__(logger, level, originalstream)
```

Initialize the print logger with logger, level, and original stream.

<a id="finn.builder.build_dataflow.PrintLogger.write"></a>

#### write

```python
def write(buf)
```

Write buffer content to both logger and console with timestamp.

<a id="finn.builder.build_dataflow.PrintLogger.flush"></a>

#### flush

```python
def flush()
```

Flush the console stream.

<a id="finn.builder.build_dataflow.resolve_build_steps"></a>

#### resolve\_build\_steps

```python
def resolve_build_steps(cfg: DataflowBuildConfig,
                        partial: bool = True) -> list[Callable]
```

Resolve build step names to callable functions.

Converts string step names to callable functions by looking up in the step registry,
importing from modules, or using direct callable objects. Supports partial execution
between start_step and stop_step if specified in config.

**Arguments**:

- `cfg` - Build configuration containing step definitions
- `partial` - If True, respect start_step/stop_step boundaries
  

**Returns**:

  List of callable step functions ready for execution

<a id="finn.builder.build_dataflow.resolve_step_filename"></a>

#### resolve\_step\_filename

```python
def resolve_step_filename(step_name: str,
                          cfg: DataflowBuildConfig,
                          step_delta: int = 0)
```

Resolve the intermediate model filename for a given build step.

**Arguments**:

- `step_name` - Name of the build step
- `cfg` - Build configuration
- `step_delta` - Offset from the step (0=current, -1=previous, +1=next)
  

**Returns**:

  Path to the intermediate model file for the specified step

<a id="finn.builder.build_dataflow.setup_logging"></a>

#### setup\_logging

```python
def setup_logging(cfg: DataflowBuildConfig)
```

Configure logging for the build process.

Sets up file logging, console mirroring, and rich console handlers
based on the build configuration settings.

**Arguments**:

- `cfg` - Build configuration with logging settings
  

**Returns**:

  Configured logger instance

<a id="finn.builder.build_dataflow.exit_buildflow"></a>

#### exit\_buildflow

```python
def exit_buildflow(cfg: DataflowBuildConfig,
                   time_per_step: dict = None,
                   exit_code: int = 0)
```

Handle build completion and generate metadata files.

Creates metadata_builder.json and time_per_step.json files with build results.

**Arguments**:

- `cfg` - Build configuration
- `time_per_step` - Dictionary of step execution times
- `exit_code` - Build exit code (0=success, non-zero=failure)
  

**Returns**:

  The provided exit code

<a id="finn.builder.build_dataflow.build_dataflow_cfg"></a>

#### build\_dataflow\_cfg

```python
def build_dataflow_cfg(model_filename, cfg: DataflowBuildConfig)
```

Build a dataflow accelerator using the given configuration.

Main entry point for building FINN dataflow accelerators. Handles step execution,
logging, error handling, and intermediate model saving.

**Arguments**:

- `model_filename` - ONNX model filename to build
- `cfg` - Build configuration specifying steps and options
  

**Returns**:

  Exit code (0=success, non-zero=failure)

<a id="finn.builder.build_dataflow.build_dataflow_directory"></a>

#### build\_dataflow\_directory

```python
def build_dataflow_directory(path_to_cfg_dir: str)
```

Build a dataflow accelerator from a directory containing model and config.

**Arguments**:

- `path_to_cfg_dir` - Directory containing model.onnx and dataflow_build_config.json
  

**Returns**:

  Exit code from build process
  
  The directory must contain:
  - model.onnx: ONNX model to be converted to dataflow accelerator
  - dataflow_build_config.json: JSON file with build configuration

<a id="finn.builder.custom_step_library.general"></a>

---

## finn.builder.build\_dataflow\_config

This module contains the DataflowBuildConfig class and related functionality for configuring FINN+ dataflow builds.

📖 **For detailed documentation, please visit:**
**[DataflowBuildConfig Documentation](https://github.com/eki-project/finn-plus/wiki/DataflowBuildConfig-Documentation)**



---

## finn.builder.build\_dataflow\_steps

Collection of default build steps for building and verifying a dataflow
accelerator from an ONNX model.

<a id="finn.builder.build_dataflow_steps.verify_step"></a>

#### verify\_step

```python
def verify_step(model: ModelWrapper,
                cfg: DataflowBuildConfig,
                step_name: str,
                need_parent: bool,
                rtlsim_pre_hook=None)
```

Verify a build step by running simulation and comparing results.

**Arguments**:

- `model` - The ONNX model to verify
- `cfg` - Build configuration object
- `step_name` - Name of the build step being verified
- `need_parent` - Whether parent model execution is needed for comparison
- `rtlsim_pre_hook` - Optional pre-hook function for RTL simulation

<a id="finn.builder.build_dataflow_steps.prepare_for_stitched_ip_rtlsim"></a>

#### prepare\_for\_stitched\_ip\_rtlsim

```python
def prepare_for_stitched_ip_rtlsim(verify_model, cfg)
```

Prepare model for stitched IP RTL simulation.

Switches implementation styles from Vivado components to RTL where needed
and ensures proper configuration for RTL simulation.

**Arguments**:

- `verify_model` - The model to prepare for RTL simulation
- `cfg` - Build configuration object

<a id="finn.builder.build_dataflow_steps.step_qonnx_to_finn"></a>

#### step\_qonnx\_to\_finn

```python
def step_qonnx_to_finn(model: ModelWrapper, cfg: DataflowBuildConfig)
```

This step will only execute if QONNX nodes are found.
These include the following op_types: "Quant" , "Trunc" and "BinaryQuant".
If such nodes are found the step will run the tidy-up step from QONNX
and then convert the QONNX model to the FINN-ONNX dialect.

<a id="finn.builder.build_dataflow_steps.step_tidy_up"></a>

#### step\_tidy\_up

```python
def step_tidy_up(model: ModelWrapper, cfg: DataflowBuildConfig)
```

Run the tidy-up step on given model. This includes shape and datatype
inference, constant folding, and giving nodes and tensors better names.

<a id="finn.builder.build_dataflow_steps.step_streamline"></a>

#### step\_streamline

```python
def step_streamline(model: ModelWrapper, cfg: DataflowBuildConfig)
```

Run streamlining on given model. Streamlining involves moving floating point
scale/shift parameters around, collapsing adjacent ones into a single parameter,
then absorbing the scale/shift into the following `MultiThreshold` node.
Streamlining requires careful topology design and cannot be applied to all
topologies.

<a id="finn.builder.build_dataflow_steps.step_convert_to_hw"></a>

#### step\_convert\_to\_hw

```python
def step_convert_to_hw(model: ModelWrapper, cfg: DataflowBuildConfig)
```

Convert eligible nodes to `HWCustomOp` subclasses that represent HW
layers. Which nodes and particular configurations can be converted to HW
is limited, see the source code of the `convert_to_hw` module for more.
In the end am empty json file is created which can be used to set user specific
preferred implementation styles for each node.

<a id="finn.builder.build_dataflow_steps.step_create_dataflow_partition"></a>

#### step\_create\_dataflow\_partition

```python
def step_create_dataflow_partition(model: ModelWrapper,
                                   cfg: DataflowBuildConfig)
```

Separate consecutive groups of HWCustomOp nodes into StreamingDataflowPartition
nodes, which point to a separate ONNX file. Dataflow accelerator synthesis
can only be performed on those HWCustomOp sub-graphs.

<a id="finn.builder.build_dataflow_steps.step_specialize_layers"></a>

#### step\_specialize\_layers

```python
def step_specialize_layers(model: ModelWrapper, cfg: DataflowBuildConfig)
```

Convert HW nodes to either an HLS or RTL variant of the node. HW nodes
get converted either based on pre-determined rules (details can be found
in `specialize_layers` source code) or the user provides a configuration file
which contains the desired setting. If the user preference cannot be fulfilled,
a warning will be printed and the implementation style will be set to a default.

<a id="finn.builder.build_dataflow_steps.step_transpose_decomposition"></a>

#### step\_transpose\_decomposition

```python
def step_transpose_decomposition(model: ModelWrapper,
                                 cfg: DataflowBuildConfig)
```

Decomposes a Shuffle into a chain of InnerShuffle and OuterShuffles that
can be specialised into hardware operators.
This should be executed after the folding has been configured.

<a id="finn.builder.build_dataflow_steps.step_target_fps_parallelization"></a>

#### step\_target\_fps\_parallelization

```python
def step_target_fps_parallelization(model: ModelWrapper,
                                    cfg: DataflowBuildConfig)
```

If target_fps was specified, use the SetFolding transformation to determine
parallelization attributes. The auto-generated config will be saved under
auto_folding_config.json under the outputs, which can serve as a basis for
customizing the folding factors further.

<a id="finn.builder.build_dataflow_steps.step_apply_folding_config"></a>

#### step\_apply\_folding\_config

```python
def step_apply_folding_config(model: ModelWrapper, cfg: DataflowBuildConfig)
```

Apply the folding configuration file onto the model to set folding (parallelization)
and other attributes, if config file is specified.

<a id="finn.builder.build_dataflow_steps.step_generate_estimate_reports"></a>

#### step\_generate\_estimate\_reports

```python
def step_generate_estimate_reports(model: ModelWrapper,
                                   cfg: DataflowBuildConfig)
```

Generate per-layer resource and cycle estimates using analytical models.

<a id="finn.builder.build_dataflow_steps.step_minimize_bit_width"></a>

#### step\_minimize\_bit\_width

```python
def step_minimize_bit_width(model: ModelWrapper, cfg: DataflowBuildConfig)
```

Tighten the weight and accumulator bit widths for each layer.

<a id="finn.builder.build_dataflow_steps.step_hw_codegen"></a>

#### step\_hw\_codegen

```python
def step_hw_codegen(model: ModelWrapper, cfg: DataflowBuildConfig)
```

Generate Vitis HLS code to prepare HLSBackend nodes for IP generation.
And fills RTL templates for RTLBackend nodes.

<a id="finn.builder.build_dataflow_steps.step_hw_ipgen"></a>

#### step\_hw\_ipgen

```python
def step_hw_ipgen(model: ModelWrapper, cfg: DataflowBuildConfig)
```

Run Vitis HLS synthesis on generated code for HLSBackend nodes,
in order to generate IP blocks. For RTL nodes this step does not do anything.

<a id="finn.builder.build_dataflow_steps.step_set_fifo_depths"></a>

#### step\_set\_fifo\_depths

```python
def step_set_fifo_depths(model: ModelWrapper, cfg: DataflowBuildConfig)
```

Depending on the auto_fifo_depths setting, do one of the following:
* if auto_fifo_depths=True:  Run the appropriate auto-sizing transformation
to attempt to determine the FIFO sizes that provide full throughput.
May take a long time.
* if auto_fifo_depths=False:  Assume the folding config file contains FIFO
sizes as well. Runs the `InsertFIFO` transformation, then
`ApplyConfig(cfg.folding_config_file)`, and finally `RemoveShallowFIFOs`.
Coherency with config file node naming is ensured by calling
`GiveUniqueNodeNames`.

<a id="finn.builder.build_dataflow_steps.step_create_stitched_ip"></a>

#### step\_create\_stitched\_ip

```python
def step_create_stitched_ip(model: ModelWrapper, cfg: DataflowBuildConfig)
```

Create stitched IP for a graph after all HLS IP blocks have been generated.
Depends on the DataflowOutputType.STITCHED_IP output product.

<a id="finn.builder.build_dataflow_steps.step_measure_rtlsim_performance"></a>

#### step\_measure\_rtlsim\_performance

```python
def step_measure_rtlsim_performance(model: ModelWrapper,
                                    cfg: DataflowBuildConfig)
```

Measure performance + latency of stitched-IP model in rtlsim (xsi).
Depends on the DataflowOutputType.STITCHED_IP output product.

<a id="finn.builder.build_dataflow_steps.step_make_driver"></a>

#### step\_make\_driver

```python
def step_make_driver(model: ModelWrapper, cfg: DataflowBuildConfig)
```

Create a driver that can be used to interface the generated accelerator.
Use DataflowBuildConfig to select PYNQ Python or C++ driver.

<a id="finn.builder.build_dataflow_steps.step_out_of_context_synthesis"></a>

#### step\_out\_of\_context\_synthesis

```python
def step_out_of_context_synthesis(model: ModelWrapper,
                                  cfg: DataflowBuildConfig)
```

Run out-of-context synthesis and generate reports.
Depends on the DataflowOutputType.STITCHED_IP output product.

<a id="finn.builder.build_dataflow_steps.step_vivado_power_estimation"></a>

#### step\_vivado\_power\_estimation

```python
def step_vivado_power_estimation(model: ModelWrapper,
                                 cfg: DataflowBuildConfig)
```

Run Vivado power estimation on the stitched IP after OOC synthesis.

<a id="finn.builder.build_dataflow_steps.step_synthesize_bitfile"></a>

#### step\_synthesize\_bitfile

```python
def step_synthesize_bitfile(model: ModelWrapper, cfg: DataflowBuildConfig)
```

Synthesize a bitfile for the using the specified shell flow, using either
Vivado or Vitis, to target the specified board.

<a id="finn.builder.build_dataflow_steps.step_deployment_package"></a>

#### step\_deployment\_package

```python
def step_deployment_package(model: ModelWrapper, cfg: DataflowBuildConfig)
```

Create a deployment package including the driver and bitfile.

<a id="finn.builder.build_dataflow_steps.build_dataflow_step_lookup"></a>

#### build\_dataflow\_step\_lookup

map step name strings to step functions

<a id="finn.builder.build_dataflow_config"></a>

---

## finn.builder.custom\_step\_library.transformer

Transformer-specific build steps for FINN.

ADAPTED FROM Christoph's radioml-transformer repository, specifically these files:
build_steps.py
custom/apply_config.py

This module contains custom build steps and transformations specifically designed
for transformer neural network architectures, including attention mechanisms,
elementwise operations, and various hardware conversion steps.

<a id="finn.builder.custom_step_library.transformer.prepare_graph"></a>

#### prepare\_graph

```python
def prepare_graph()
```

Prepares the graph to be consumed by FINN.

Performs graph cleanup, lowers complex operations to basic ones, and converts
QONNX Quant nodes to MultiThreshold operations.

**Arguments**:

- `range_info` - Range information for seeding range analysis.
  

**Returns**:

  A wrapped transformation step function that performs graph preparation.

<a id="finn.builder.custom_step_library.transformer.step_streamline"></a>

#### step\_streamline

```python
def step_streamline(model: ModelWrapper, cfg: DataflowBuildConfig)
```

Applies custom exhaustive streamlining transformations.

Takes special topology like attention, residuals, splits and transposes into account.

**Arguments**:

- `model` - The model wrapper containing the ONNX graph.
- `cfg` - The dataflow build configuration.
  

**Returns**:

  The streamlined model.

<a id="finn.builder.custom_step_library.transformer.step_convert_attention_to_hw"></a>

#### step\_convert\_attention\_to\_hw

```python
def step_convert_attention_to_hw(model: ModelWrapper, _: DataflowBuildConfig)
```

Converts scaled dot-product attention operations to FINN hardware operations.

Includes necessary cleanup after converting the pattern, in particular squeezing
the data layouts throughout the graph.

**Arguments**:

- `model` - The model wrapper containing the ONNX graph.
- `_` - The dataflow build configuration (unused).
  

**Returns**:

  The model with attention and multi-heads mapped to hardware operators.

<a id="finn.builder.custom_step_library.transformer.step_convert_elementwise_binary_to_hw"></a>

#### step\_convert\_elementwise\_binary\_to\_hw

```python
def step_convert_elementwise_binary_to_hw(model: ModelWrapper, _)
```

Converts elementwise binary operations to their hardware implementations.

**Arguments**:

- `model` - The model wrapper containing the ONNX graph.
- `_` - The dataflow build configuration (unused).
  

**Returns**:

  The model with elementwise operations converted to hardware operators.

<a id="finn.builder.custom_step_library.transformer.step_convert_split_concat_to_hw"></a>

#### step\_convert\_split\_concat\_to\_hw

```python
def step_convert_split_concat_to_hw(model: ModelWrapper, _)
```

Converts Split and Concat operations to hardware custom operators.

**Arguments**:

- `model` - The model wrapper containing the ONNX graph.
- `_` - The dataflow build configuration (unused).
  

**Returns**:

  The model with Split and Concat operations converted to hardware layers.

<a id="finn.builder.custom_step_library.transformer.step_convert_lookup_to_hw"></a>

#### step\_convert\_lookup\_to\_hw

```python
def step_convert_lookup_to_hw(model: ModelWrapper, _)
```

Converts Gather (index lookup) nodes to their hardware implementations.

**Arguments**:

- `model` - The model wrapper containing the ONNX graph.
- `_` - The dataflow build configuration (unused).
  

**Returns**:

  The model with Gather operations converted to Lookup layers.

<a id="finn.builder.custom_step_library.transformer.step_convert_depth_wise_to_hw"></a>

#### step\_convert\_depth\_wise\_to\_hw

```python
def step_convert_depth_wise_to_hw(model: ModelWrapper, _: DataflowBuildConfig)
```

Converts depth-wise convolution to hardware operator.

Calls the InferVectorVectorActivation transformation.

**Arguments**:

- `model` - The model wrapper containing the ONNX graph.
- `_` - The dataflow build configuration (unused).
  

**Returns**:

  The model with depth-wise convolutions converted to hardware operators.

<a id="finn.builder.custom_step_library.transformer.step_replicate_streams"></a>

#### step\_replicate\_streams

```python
def step_replicate_streams(model: ModelWrapper, _)
```

Runs the InferReplicateStream transformation.

Properly replicates the stream feeding the query, key and value projections.

**Arguments**:

- `model` - The model wrapper containing the ONNX graph.
- `_` - The dataflow build configuration (unused).
  

**Returns**:

  The model with replicated streams for attention projections.

<a id="finn.builder.custom_step_library.transformer.set_target_parallelization"></a>

#### set\_target\_parallelization

```python
def set_target_parallelization(seq_len: int, emb_dim: int)
```

Custom step for setting the parallelism to meet the target of T^2 cycles per sequence.

**Arguments**:

- `seq_len` - The sequence length.
- `emb_dim` - The embedding dimension (unused but kept for compatibility).
  

**Returns**:

  A wrapped transformation step function that configures parallelization.

<a id="finn.builder.custom_step_library.transformer.ApplyConfig"></a>

## ApplyConfig Objects

```python
class ApplyConfig(Transformation)
```

Applies configuration dictionary to the model graph.

Transformation that applies operator-specific and node-specific configurations
from a dictionary to the model graph nodes.

<a id="finn.builder.custom_step_library.transformer.ApplyConfig.__init__"></a>

#### \_\_init\_\_

```python
def __init__(config)
```

Initializes the transformation with the configuration dictionary.

**Arguments**:

- `config` - Configuration dictionary containing default and node-specific settings.

<a id="finn.builder.custom_step_library.transformer.ApplyConfig.apply"></a>

#### apply

```python
def apply(model: ModelWrapper)
```

Applies the transform to a whole model graph.

**Arguments**:

- `model` - The model wrapper containing the ONNX graph.
  

**Returns**:

  Tuple of (transformed_model, graph_modified_flag).

<a id="finn.builder.custom_step_library.transformer.set_fifo_depths"></a>

#### set\_fifo\_depths

```python
def set_fifo_depths(seq_len: int, emb_dim: int, uram_threshold: int = 32)
```

Custom build step to set appropriate FIFO sizes for the transformer.

**Arguments**:

- `seq_len` - The sequence length.
- `emb_dim` - The embedding dimension (unused but kept for compatibility).
- `uram_threshold` - Threshold depth for using URAM instead of BRAM (default: 32).
  

**Returns**:

  A wrapped transformation step function that configures FIFO depths.

<a id="finn.builder.custom_step_library.transformer.step_apply_folding_config"></a>

#### step\_apply\_folding\_config

```python
def step_apply_folding_config(model: ModelWrapper, cfg: DataflowBuildConfig)
```

Custom step applying custom format of folding configuration to the graph.

Loads and applies folding configuration from YAML file if specified in the
build configuration.

**Arguments**:

- `model` - The model wrapper containing the ONNX graph.
- `cfg` - The dataflow build configuration.
  

**Returns**:

  The model with folding configuration applied.

<a id="finn.builder.custom_step_library.mobilenet"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*