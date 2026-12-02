This page contains the complete API reference for all modules in the `finn.builder` package.

## Table of Contents

- [finn.builder.build\_dataflow](#finnbuilderbuild_dataflow)
- [finn.builder.build\_dataflow\_config](#finnbuilderbuild_dataflow_config)
- [finn.builder.build\_dataflow\_steps](#finnbuilderbuild_dataflow_steps)
- [finn.builder.custom\_step\_library](#finnbuildercustom_step_library)
- [finn.builder.custom\_step\_library.conv1d](#finnbuildercustom_step_libraryconv1d)
- [finn.builder.custom\_step\_library.general](#finnbuildercustom_step_librarygeneral)
- [finn.builder.custom\_step\_library.mobilenet](#finnbuildercustom_step_librarymobilenet)
- [finn.builder.custom\_step\_library.resnet](#finnbuildercustom_step_libraryresnet)
- [finn.builder.custom\_step\_library.transformer\_adhoc](#finnbuildercustom_step_librarytransformer_adhoc)
- [finn.builder.passes](#finnbuilderpasses)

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
class PrintLogger()
```

Custom stream handler that writes to both console and log file with timestamps.

<a id="finn.builder.build_dataflow.PrintLogger.__init__"></a>

#### \_\_init\_\_

```python
def __init__(logger: logging.Logger, level: int,
             originalstream: TextIO | Any) -> None
```

Initialize the print logger with logger, level, and original stream.

<a id="finn.builder.build_dataflow.PrintLogger.write"></a>

#### write

```python
def write(buf: str) -> None
```

Write buffer content to both logger and console with timestamp.

<a id="finn.builder.build_dataflow.PrintLogger.flush"></a>

#### flush

```python
def flush() -> None
```

Flush the console stream.

<a id="finn.builder.build_dataflow.resolve_build_steps"></a>

#### resolve\_build\_steps

```python
def resolve_build_steps(
        cfg: DataflowBuildConfig,
        partial: bool = True,
        list_as_input: list[str] | None = None) -> list[BuildStep]
```

Resolve build step names to callable functions.

Converts string step names to callable functions by looking up in the step registry,
importing from modules, or using direct callable objects. Supports partial execution
between start_step and stop_step if specified in config.

**Arguments**:

- `cfg` - Build configuration containing step definitions
- `partial` - If True, respect start_step/stop_step boundaries
- `list_as_input` - If True, ignore cfg and partial flags and instead use the
  list to generate the callable build_steps
  

**Returns**:

  List of callable step functions ready for execution

<a id="finn.builder.build_dataflow.resolve_step_filename"></a>

#### resolve\_step\_filename

```python
def resolve_step_filename(step_name: str,
                          cfg: DataflowBuildConfig,
                          step_delta: int = 0) -> Path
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
def setup_logging(cfg: DataflowBuildConfig) -> logging.Logger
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
                   time_per_step: dict[str, float] | None = None,
                   exit_code: int = 0) -> int
```

Create metadata_builder.json and time_per_step.json files with build results.

**Arguments**:

- `cfg` - Build configuration
- `time_per_step` - Dictionary of step execution times
- `exit_code` - Build exit code (0=success, non-zero=failure)
  

**Returns**:

  The provided exit code

<a id="finn.builder.build_dataflow.create_model_wrapper"></a>

#### create\_model\_wrapper

```python
def create_model_wrapper(model_filename: str | Path,
                         cfg: DataflowBuildConfig) -> ModelWrapper
```

Create a modelwrapper from the given config and filename. If a start-step
is given, the ModelWrapper is constructed from a previous intermediate model.

<a id="finn.builder.build_dataflow.build_dataflow_cfg"></a>

#### build\_dataflow\_cfg

```python
def build_dataflow_cfg(model_filename: str | Path | None,
                       cfg: DataflowBuildConfig) -> int
```

Build a dataflow accelerator using the given configuration.

Main entry point for building FINN dataflow accelerators. Handles step execution,
logging, error handling, and intermediate model saving.

**Arguments**:

- `model_filename` - ONNX model filename to build. Ignored (may be None) when
  cfg.multi_dnn_config_path is set, since models are then loaded from the
  multi-DNN config instead.
- `cfg` - Build configuration specifying steps and options
  

**Returns**:

  Exit code (0=success, non-zero=failure)

<a id="finn.custom_op.fpgadataflow.crop"></a>

---

## finn.builder.build\_dataflow\_config

This module contains the DataflowBuildConfig class and related functionality for configuring FINN+ dataflow builds.

📖 **For detailed documentation, please visit:**
**[DataflowBuildConfig Documentation](https://github.com/eki-project/finn-plus/wiki/DataflowBuildConfig-Documentation)**



---

## finn.builder.build\_dataflow\_steps

Collection of default build steps for building and verifying a dataflow
accelerator from an ONNX model.

<a id="finn.builder.build_dataflow_steps.register_build_dataflow_step"></a>

#### register\_build\_dataflow\_step

```python
def register_build_dataflow_step(
    step_name: str | None = None
) -> Callable[[BuildDataflowStep], BuildDataflowStep]
```

Register a dataflow build step.

Uses the function name by default, unless step_name is explicitly provided.

<a id="finn.builder.build_dataflow_steps.verify_step"></a>

#### verify\_step

```python
def verify_step(
        model: ModelWrapper,
        cfg: DataflowBuildConfig,
        step_name: str,
        need_parent: bool,
        rtlsim_pre_hook: Callable[[SimEngine], None] | None = None) -> None
```

Verify a build step by running simulation and comparing results.

**Arguments**:

- `model` - The ONNX model to verify
- `cfg` - Build configuration object
- `step_name` - Name of the build step being verified
- `need_parent` - Whether parent model execution is needed for comparison
- `rtlsim_pre_hook` - Optional pre-hook function for RTL simulation

<a id="finn.builder.build_dataflow_steps.step_hw_codegen"></a>

#### step\_hw\_codegen

```python
@register_build_dataflow_step()
def step_hw_codegen(model: ModelWrapper,
                    cfg: DataflowBuildConfig,
                    parent_node: str | None = None) -> ModelWrapper
```

Generate Vitis HLS code to prepare HLSBackend nodes for IP generation.
And fills RTL templates for RTLBackend nodes.

<a id="finn.builder.build_dataflow_steps.step_hw_ipgen"></a>

#### step\_hw\_ipgen

```python
@register_build_dataflow_step()
def step_hw_ipgen(model: ModelWrapper,
                  cfg: DataflowBuildConfig,
                  parent_node: str | None = None) -> ModelWrapper
```

Run Vitis HLS synthesis on generated code for HLSBackend nodes,
in order to generate IP blocks. For RTL nodes this step does not do anything.

<a id="finn.builder.build_dataflow_steps.step_set_fifo_depths"></a>

#### step\_set\_fifo\_depths

```python
@register_build_dataflow_step()
def step_set_fifo_depths(model: ModelWrapper,
                         cfg: DataflowBuildConfig,
                         parent_node: str | None = None) -> ModelWrapper
```

Depending on the auto_fifo_depths setting, do one of the following:
* if auto_fifo_depths=True:  Run the appropriate auto-sizing transformation
to attempt to determine the FIFO sizes that provide full throughput.
May take a long time. The `force_minimal_fifos` strategy is the exception here:
it inserts all FIFOs at their minimal default depth without running any simulation.
* if auto_fifo_depths=False:  Load the FIFO sizes from the FIFO config file and apply them.
Coherency with config file node naming is ensured by calling
`GiveUniqueNodeNamesRecursive`.

<a id="finn.builder.build_dataflow_steps.step_generate_hardware"></a>

#### step\_generate\_hardware

```python
@register_build_dataflow_step()
def step_generate_hardware(model: ModelWrapper,
                           cfg: DataflowBuildConfig,
                           parent_node: str | None = None) -> ModelWrapper
```

Generate the hardware IP of the model. This includes generating the code, IPs and sizing the
fifos for the model and all submodels.

<a id="finn.builder.build_dataflow_steps.step_prepare_nodecontainer"></a>

#### step\_prepare\_nodecontainer

```python
@register_build_dataflow_step()
def step_prepare_nodecontainer(model: ModelWrapper,
                               cfg: DataflowBuildConfig) -> ModelWrapper
```

Prepare NodeContainer nodes in the model.

<a id="finn.builder.build_dataflow_steps.step_qonnx_to_finn"></a>

#### step\_qonnx\_to\_finn

```python
@register_build_dataflow_step()
def step_qonnx_to_finn(model: ModelWrapper,
                       cfg: DataflowBuildConfig) -> ModelWrapper
```

Step will only execute if QONNX nodes are found.
These include the following op_types: "Quant" , "Trunc" and "BinaryQuant".
If such nodes are found the step will run the tidy-up step from QONNX
and then convert the QONNX model to the FINN-ONNX dialect.

<a id="finn.builder.build_dataflow_steps.step_tidy_up"></a>

#### step\_tidy\_up

```python
@register_build_dataflow_step()
def step_tidy_up(model: ModelWrapper,
                 cfg: DataflowBuildConfig) -> ModelWrapper
```

Run the tidy-up step on given model. This includes shape and datatype
inference, constant folding, and giving nodes and tensors better names.

<a id="finn.builder.build_dataflow_steps.step_streamline"></a>

#### step\_streamline

```python
@register_build_dataflow_step()
def step_streamline(model: ModelWrapper,
                    cfg: DataflowBuildConfig) -> ModelWrapper
```

Run streamlining on given model. Streamlining involves moving floating point
scale/shift parameters around, collapsing adjacent ones into a single parameter,
then absorbing the scale/shift into the following `MultiThreshold` node.
Streamlining requires careful topology design and cannot be applied to all
topologies.

<a id="finn.builder.build_dataflow_steps.step_convert_to_hw"></a>

#### step\_convert\_to\_hw

```python
@register_build_dataflow_step()
def step_convert_to_hw(model: ModelWrapper,
                       cfg: DataflowBuildConfig) -> ModelWrapper
```

Convert eligible nodes to `HWCustomOp` subclasses that represent HW
layers. Which nodes and particular configurations can be converted to HW
is limited, see the source code of the `convert_to_hw` module for more.
In the end an empty json file is created which can be used to set user specific
preferred implementation styles for each node.

<a id="finn.builder.build_dataflow_steps.step_create_dataflow_partition"></a>

#### step\_create\_dataflow\_partition

```python
@register_build_dataflow_step()
def step_create_dataflow_partition(model: ModelWrapper,
                                   cfg: DataflowBuildConfig) -> ModelWrapper
```

Separate consecutive groups of HWCustomOp nodes into StreamingDataflowPartition
nodes, which point to a separate ONNX file. Dataflow accelerator synthesis
can only be performed on those HWCustomOp sub-graphs.

<a id="finn.builder.build_dataflow_steps.step_specialize_layers"></a>

#### step\_specialize\_layers

```python
@register_build_dataflow_step()
def step_specialize_layers(model: ModelWrapper,
                           cfg: DataflowBuildConfig) -> ModelWrapper
```

Convert HW nodes to either an HLS or RTL variant of the node. HW nodes
get converted either based on pre-determined rules (details can be found
in `specialize_layers` source code) or the user provides a configuration file
which contains the desired setting. If the user preference cannot be fulfilled,
a warning will be printed and the implementation style will be set to a default.

<a id="finn.builder.build_dataflow_steps.step_transpose_decomposition"></a>

#### step\_transpose\_decomposition

```python
@register_build_dataflow_step()
def step_transpose_decomposition(model: ModelWrapper,
                                 cfg: DataflowBuildConfig) -> ModelWrapper
```

Decomposes a Shuffle into a chain of InnerShuffle and OuterShuffles that
can be specialised into hardware operators.
This should be executed after the folding has been configured.

<a id="finn.builder.build_dataflow_steps.step_target_fps_parallelization"></a>

#### step\_target\_fps\_parallelization

```python
@register_build_dataflow_step()
def step_target_fps_parallelization(model: ModelWrapper,
                                    cfg: DataflowBuildConfig) -> ModelWrapper
```

If target_fps was specified, use the SetFolding transformation to determine
parallelization attributes. The auto-generated config will be saved under
auto_folding_config.json under the outputs, which can serve as a basis for
customizing the folding factors further.

<a id="finn.builder.build_dataflow_steps.step_apply_folding_config"></a>

#### step\_apply\_folding\_config

```python
@register_build_dataflow_step()
def step_apply_folding_config(model: ModelWrapper,
                              cfg: DataflowBuildConfig) -> ModelWrapper
```

Apply the folding configuration file onto the model to set folding (parallelization)
and other attributes, if config file is specified.

Afterwards the folding of all layers is checked (see the `folding_violations` analysis),
no matter whether it was set by this step, by `step_target_fps_parallelization` or before
the build: a folding that cannot be implemented raises a FINNFoldingError here instead of
failing later, e.g. during code generation or FIFO insertion.

<a id="finn.builder.build_dataflow_steps.generate_empirical_estimate_reports"></a>

#### generate\_empirical\_estimate\_reports

```python
def generate_empirical_estimate_reports(model: ModelWrapper,
                                        cfg: DataflowBuildConfig,
                                        report_dir: Path,
                                        suffix: str = "") -> None
```

Write empirical (learned) resource and power estimate reports next to the analytical
ones, if fitted QoR models are available via the FINN_QOR_MODEL_DIR environment variable.

The feature rows of the hardware nodes (``qor_node_features.json``) are written in any
case: they let ci/qor/end2end_models.py evaluate any set of QoR models on the design
offline, without the models or their dependencies being present at build time.

<a id="finn.builder.build_dataflow_steps.step_generate_estimate_reports"></a>

#### step\_generate\_estimate\_reports

```python
@register_build_dataflow_step()
def step_generate_estimate_reports(model: ModelWrapper,
                                   cfg: DataflowBuildConfig) -> ModelWrapper
```

Generate per-layer resource and cycle estimates using analytical models.

<a id="finn.builder.build_dataflow_steps.step_minimize_bit_width_datatype_only"></a>

#### step\_minimize\_bit\_width\_datatype\_only

```python
@register_build_dataflow_step()
def step_minimize_bit_width_datatype_only(
        model: ModelWrapper, cfg: DataflowBuildConfig) -> ModelWrapper
```

Datatype-based bit width minimization, upstream's first pass (Xilinx#1700): uses
the worst-case bounds of the annotated datatypes instead of the actual values.

The FINN+ default step sequence runs step_minimize_bit_width_initial (value-based)
at this point instead: the onnx-passes frontend annotates integer initializers with
an INT64 placeholder that a datatype-only pass leaves in place, so specialization
would still see the inflated widths. This step is kept for configurations ported
from upstream.

<a id="finn.builder.build_dataflow_steps.step_minimize_bit_width_initial"></a>

#### step\_minimize\_bit\_width\_initial

```python
@register_build_dataflow_step()
def step_minimize_bit_width_initial(model: ModelWrapper,
                                    cfg: DataflowBuildConfig) -> ModelWrapper
```

First pass of weight and accumulator bit width minimization, run right after the
conversion to HW layers. Datatype inference alone leaves placeholder widths behind
(e.g. 32 bit results of integer MatMul/Add or the 64 bit annotations of integer
initializers from the ONNX passes frontend), which would otherwise be what layer
specialization and folding base their decisions on, such as whether a layer fits
the DSP datapaths of an RTL implementation. step_minimize_bit_width repeats the
minimization after specialization for the implementation specific adjustments.

<a id="finn.builder.build_dataflow_steps.step_minimize_bit_width"></a>

#### step\_minimize\_bit\_width

```python
@register_build_dataflow_step()
def step_minimize_bit_width(model: ModelWrapper,
                            cfg: DataflowBuildConfig) -> ModelWrapper
```

Tighten the weight and accumulator bit widths for each layer.

<a id="finn.builder.build_dataflow_steps.step_create_stitched_ip"></a>

#### step\_create\_stitched\_ip

```python
@register_build_dataflow_step()
def step_create_stitched_ip(model: ModelWrapper,
                            cfg: DataflowBuildConfig) -> ModelWrapper
```

Create stitched IP for a graph after all HLS IP blocks have been generated.
Depends on the DataflowOutputType.STITCHED_IP output product.

<a id="finn.builder.build_dataflow_steps.step_measure_rtlsim_performance"></a>

#### step\_measure\_rtlsim\_performance

```python
@register_build_dataflow_step()
def step_measure_rtlsim_performance(model: ModelWrapper,
                                    cfg: DataflowBuildConfig) -> ModelWrapper
```

Measure performance + latency of stitched-IP model in rtlsim (xsi).
Depends on the DataflowOutputType.STITCHED_IP output product.

<a id="finn.builder.build_dataflow_steps.step_make_driver"></a>

#### step\_make\_driver

```python
@register_build_dataflow_step()
def step_make_driver(model: ModelWrapper,
                     cfg: DataflowBuildConfig) -> ModelWrapper
```

Create a driver that can be used to interface the generated accelerator.
Use DataflowBuildConfig to select PYNQ Python or C++ driver.

<a id="finn.builder.build_dataflow_steps.step_out_of_context_synthesis"></a>

#### step\_out\_of\_context\_synthesis

```python
@register_build_dataflow_step()
def step_out_of_context_synthesis(model: ModelWrapper,
                                  cfg: DataflowBuildConfig) -> ModelWrapper
```

Run out-of-context synthesis and generate reports.
Depends on the DataflowOutputType.STITCHED_IP output product.

<a id="finn.builder.build_dataflow_steps.step_prepare_synthesis"></a>

#### step\_prepare\_synthesis

```python
@register_build_dataflow_step()
def step_prepare_synthesis(model: ModelWrapper,
                           cfg: DataflowBuildConfig) -> ModelWrapper
```

Prepare synthesis. For Zynq this currently does nothing.
This does everything required for Multi-FPGA.

For Alveo:
    - Insert IODMAs
    - Partition / Floorplan
    - Create SDPs (IODMAs separate or not)
    - Metadata creation (Only Multi-FPGA)
    - Communication kernel preparation (Only Multi-FPGA)
    - BuildAllXOs

Afterwards, only writing the linking configuration and running synthesis is left.

<a id="finn.builder.build_dataflow_steps.step_vivado_power_estimation"></a>

#### step\_vivado\_power\_estimation

```python
@register_build_dataflow_step()
def step_vivado_power_estimation(model: ModelWrapper,
                                 cfg: DataflowBuildConfig) -> ModelWrapper
```

Run Vivado power estimation on the stitched IP after OOC synthesis.

<a id="finn.builder.build_dataflow_steps.copy_synthesis_reports"></a>

#### copy\_synthesis\_reports

```python
def copy_synthesis_reports(model: ModelWrapper,
                           report_dir: Path,
                           name_prefix: str = "post_synth_report") -> None
```

Look up all Vivado synth reports from the 'vivado_synth_rpt' metadata prop and copy them
into the specified report directory.

<a id="finn.builder.build_dataflow_steps.copy_and_rename_bitfiles"></a>

#### copy\_and\_rename\_bitfiles

```python
def copy_and_rename_bitfiles(model: ModelWrapper, cfg: DataflowBuildConfig,
                             bitfile_dir: Path) -> None
```

Copy and rename all bitstreams. Tries to read them from the 'bitfile' metadata property.
Target directory is the output directory, "bitfile".

The paths to the devices are placed in the metadata prop
"bitfile_output". For Vitis, this is a dict with device indices as keys;
for Zynq, it is the path of the bitfile.

<a id="finn.builder.build_dataflow_steps.generate_resource_report"></a>

#### generate\_resource\_report

```python
def generate_resource_report(model: ModelWrapper, cfg: DataflowBuildConfig,
                             report_dir: Path) -> None
```

Generate the resource report JSON in the specified directory.

<a id="finn.builder.build_dataflow_steps.copy_timing_report"></a>

#### copy\_timing\_report

```python
def copy_timing_report(model: ModelWrapper, report_dir: Path) -> None
```

Copy the timing report from the Pynq project into the report directory.

<a id="finn.builder.build_dataflow_steps.copy_partial_reconfiguration_artifacts"></a>

#### copy\_partial\_reconfiguration\_artifacts

```python
def copy_partial_reconfiguration_artifacts(model: ModelWrapper,
                                           bitfile_dir: Path,
                                           report_dir: Path) -> None
```

Copy DFX partial bitstreams and PR region resource reports, if the build produced any.

<a id="finn.builder.build_dataflow_steps.step_synthesize_bitfile"></a>

#### step\_synthesize\_bitfile

```python
@register_build_dataflow_step()
def step_synthesize_bitfile(model: ModelWrapper,
                            cfg: DataflowBuildConfig) -> ModelWrapper
```

Synthesize a bitfile for the using the specified shell flow, using either
Vivado or Vitis, to target the specified board.

The results currently differ depending on the build flow used. The files generated are:

VITIS:
- <output_dir>/bitfile/finn-accel-<device>.xclbin
- <output_dir>/report/post_synth_report_<device>.rpt
- <output_dir>/report/post_synth_resources_<device>.json

PYNQ:
- <output_dir>/bitfile/finn-accel.bit
- <output_dir>/bitfile/finn-accel.hwh
- <output_dir>/report/post_synth_report.rpt
- <output_dir>/report/post_synth_resources.json
- <output_dir>/report/post_route_timing.rpt

<a id="finn.builder.build_dataflow_steps.step_deployment_package"></a>

#### step\_deployment\_package

```python
@register_build_dataflow_step()
def step_deployment_package(model: ModelWrapper,
                            cfg: DataflowBuildConfig) -> ModelWrapper
```

Create a deployment package including the driver and bitfile.

<a id="finn.builder.build_dataflow_steps.step_loop_rolling"></a>

#### step\_loop\_rolling

```python
@register_build_dataflow_step()
def step_loop_rolling(model: ModelWrapper,
                      cfg: DataflowBuildConfig) -> ModelWrapper
```

Roll a repeating sequence of layers into a loop. PyTorch metadata node hierarchy
is used to indicate the loop structure.

<a id="finn.builder.build_dataflow_steps.step_assign_ddr_weight_offsets"></a>

#### step\_assign\_ddr\_weight\_offsets

```python
@register_build_dataflow_step()
def step_assign_ddr_weight_offsets(model: ModelWrapper,
                                   cfg: DataflowBuildConfig) -> ModelWrapper
```

MLO only: assign DDR address offsets for streamed weights.

Must run before step_hw_codegen, because PrepareIP bakes the assigned
address_offset into the generated RTL, and after folding/bit-width
minimization, because the offsets depend on the final weight layout.
No-op unless MLO is enabled. AssignMemoryOffset itself skips any FINNLoop
node whose mem_type attribute is not "DDR".

Any FINNLoop whose mem_type is still unset is resolved here.

<a id="finn.builder.custom_step_library"></a>

---

## finn.builder.custom\_step\_library

Library of reusable custom build steps for specific model families.

<a id="finn.builder.custom_step_library.mobilenet"></a>

---

## finn.builder.custom\_step\_library.conv1d

Custom build steps for 1D convolutional model processing.

<a id="finn.builder.custom_step_library.conv1d.step_pre_streamline"></a>

#### step\_pre\_streamline

```python
def step_pre_streamline(model: ModelWrapper,
                        cfg: DataflowBuildConfig) -> ModelWrapper
```

Prepare a 1D convolutional model for streamlining.

Converts 3D tensors to 4D and absorbs scalar mul/add operations into TopK.

<a id="finn.builder.custom_step_library.conv1d.step_convert_final_layers"></a>

#### step\_convert\_final\_layers

```python
def step_convert_final_layers(model: ModelWrapper,
                              cfg: DataflowBuildConfig) -> ModelWrapper
```

Convert the final elementwise-binary and label-select layers to hardware operations.

<a id="finn.builder.custom_step_library.general"></a>

---

## finn.builder.custom\_step\_library.general

General-purpose custom build steps usable across different model families.

<a id="finn.builder.custom_step_library.general.add_preproc_divide_by_255"></a>

#### add\_preproc\_divide\_by\_255

```python
def add_preproc_divide_by_255(model: ModelWrapper,
                              _cfg: DataflowBuildConfig) -> ModelWrapper
```

Insert a Div node to divide the raw uint8 input by 255.

This is used when raw uint8 pixel data is divided by 255 prior to training (e.g., GTSRB
example). We want to reflect this in the model, so inference can be performed directly on
raw uint8 data.

<a id="finn.builder.custom_step_library.general.add_postproc_top1"></a>

#### add\_postproc\_top1

```python
def add_postproc_top1(model: ModelWrapper,
                      _cfg: DataflowBuildConfig) -> ModelWrapper
```

Insert a TopK node to get the predicted Top-1 class.

<a id="finn.builder.custom_step_library.general.flatten_global_input"></a>

#### flatten\_global\_input

```python
def flatten_global_input(model: ModelWrapper,
                         _cfg: DataflowBuildConfig) -> ModelWrapper
```

Remove a Reshape or Flatten that directly consumes the graph input and give the graph
the flattened [N, C] input instead.

Reshaping the input is free in software (the driver reshapes its input to the
accelerator's input shape anyway), while the hardware Reshape folds along the last axis
of its input and so limits a [N, 1, H, W] image to W elements per cycle. Without it the
first layer sees all H*W elements as channels and can be parallelized up to one frame
per cycle (e.g. the MLPs of the BNN-PYNQ examples). To be run after streamlining and
before the conversion to HW layers.

<a id="finn.builder.build_dataflow_config"></a>

---

## finn.builder.custom\_step\_library.mobilenet

Custom build steps for MobileNet model processing.

<a id="finn.builder.custom_step_library.mobilenet.step_mobilenet_streamline"></a>

#### step\_mobilenet\_streamline

```python
def step_mobilenet_streamline(model: ModelWrapper,
                              cfg: DataflowBuildConfig) -> ModelWrapper
```

Streamline a MobileNet model, optionally verifying the result afterward.

<a id="finn.builder.custom_step_library.mobilenet.step_mobilenet_lower_convs"></a>

#### step\_mobilenet\_lower\_convs

```python
def step_mobilenet_lower_convs(model: ModelWrapper,
                               _cfg: DataflowBuildConfig) -> ModelWrapper
```

Lower convolutions to matrix multiplications for a MobileNet model.

<a id="finn.builder.custom_step_library.mobilenet.step_mobilenet_convert_to_hw_layers"></a>

#### step\_mobilenet\_convert\_to\_hw\_layers

```python
def step_mobilenet_convert_to_hw_layers(
        model: ModelWrapper, _cfg: DataflowBuildConfig) -> ModelWrapper
```

Convert MobileNet model layers to hardware-specific operations.

<a id="finn.builder.custom_step_library.mobilenet.step_mobilenet_slr_floorplan"></a>

#### step\_mobilenet\_slr\_floorplan

```python
def step_mobilenet_slr_floorplan(model: ModelWrapper,
                                 cfg: DataflowBuildConfig) -> ModelWrapper
```

Apply SLR floorplanning to a MobileNet model when targeting Vitis Alveo.

<a id="finn.builder.custom_step_library.mobilenet.step_mobilenet_convert_to_hw_layers_separate_th"></a>

#### step\_mobilenet\_convert\_to\_hw\_layers\_separate\_th

```python
def step_mobilenet_convert_to_hw_layers_separate_th(
        model: ModelWrapper, _cfg: DataflowBuildConfig) -> ModelWrapper
```

Convert MobileNet model layers to hardware operations, keeping thresholding separate.

<a id="finn.builder.custom_step_library.transformer_adhoc"></a>

---

## finn.builder.custom\_step\_library.resnet

Custom build steps for ResNet model processing.

This module provides specialized transformation steps for converting quantized
ResNet models from QONNX format through various stages of optimization and
hardware conversion.

<a id="finn.builder.custom_step_library.resnet.step_resnet_tidy"></a>

#### step\_resnet\_tidy

```python
def step_resnet_tidy(model: ModelWrapper,
                     cfg: DataflowBuildConfig) -> ModelWrapper
```

Tidy up ResNet models.

<a id="finn.builder.custom_step_library.resnet.step_resnet_streamline"></a>

#### step\_resnet\_streamline

```python
def step_resnet_streamline(model: ModelWrapper,
                           _cfg: DataflowBuildConfig) -> ModelWrapper
```

Streamline ResNet models.

<a id="finn.builder.custom_step_library.resnet.step_resnet_convert_to_hw"></a>

#### step\_resnet\_convert\_to\_hw

```python
def step_resnet_convert_to_hw(model: ModelWrapper,
                              _cfg: DataflowBuildConfig) -> ModelWrapper
```

Convert ResNet models to hardware-specific operations.

<a id="finn.builder.custom_step_library.resnet.step_resnet50_tidy"></a>

#### step\_resnet50\_tidy

```python
def step_resnet50_tidy(model: ModelWrapper,
                       _cfg: DataflowBuildConfig) -> ModelWrapper
```

Tidy up ResNet-50 models (backwards-compatible legacy step).

Applies shape and datatype inference, constant folding, unique naming, and
inserts a TopK layer at the output.

<a id="finn.builder.custom_step_library.resnet.step_resnet50_streamline_linear"></a>

#### step\_resnet50\_streamline\_linear

```python
def step_resnet50_streamline_linear(model: ModelWrapper,
                                    _cfg: DataflowBuildConfig) -> ModelWrapper
```

Apply linear streamlining transformations to a ResNet-50 model.

Moves and absorbs scalar linear operations (mul, add) past convolutions and
matrix multiplications, collapses repeated operations, converts sign nodes
to thresholds, and absorbs values into multithreshold nodes.

<a id="finn.builder.custom_step_library.resnet.step_resnet50_streamline_nonlinear"></a>

#### step\_resnet50\_streamline\_nonlinear

```python
def step_resnet50_streamline_nonlinear(
        model: ModelWrapper, _cfg: DataflowBuildConfig) -> ModelWrapper
```

Apply non-linear streamlining transformations to a ResNet-50 model.

Moves linear operations past elementwise-add nodes and fork points to
enable further fusion in subsequent linear streamlining passes.

<a id="finn.builder.custom_step_library.resnet.step_resnet50_streamline"></a>

#### step\_resnet50\_streamline

```python
def step_resnet50_streamline(model: ModelWrapper,
                             cfg: DataflowBuildConfig) -> ModelWrapper
```

Streamline a ResNet-50 model (backwards-compatible legacy step).

Iterates linear and non-linear streamlining passes, then lowers convolutions
to matrix multiplications and absorbs the resulting transpose operations.

<a id="finn.builder.custom_step_library.resnet.step_resnet50_convert_to_hw"></a>

#### step\_resnet50\_convert\_to\_hw

```python
def step_resnet50_convert_to_hw(model: ModelWrapper,
                                _cfg: DataflowBuildConfig) -> ModelWrapper
```

Convert a ResNet-50 model to hardware-specific operations (backwards-compatible legacy step).

Sets the input datatype to UINT8, then sequentially converts channelwise
linear layers, pooling, matrix-vector activations, thresholding, convolution
input generators, stream duplication/addition, and label selection to their
corresponding HLS hardware layer variants.

<a id="finn.builder.custom_step_library.conv1d"></a>

---

## finn.builder.custom\_step\_library.transformer\_adhoc

Ad-hoc build steps for transformer models, covering hardware conversion and
folding configuration for operators not yet handled by the standard FINN
pipeline, in particular scaled dot-product attention.

<a id="finn.builder.custom_step_library.transformer_adhoc.step_convert_to_hw"></a>

#### step\_convert\_to\_hw

```python
def step_convert_to_hw(model: ModelWrapper,
                       cfg: DataflowBuildConfig) -> ModelWrapper
```

Convert a streamlined transformer ONNX model to FINN hardware operators.

Applies the full sequence of hardware-conversion transformations, including
split/concat infrastructure, pooling, convolution input generation, fused
scaled dot-product attention, MVAUs/VVAUs, thresholding, lookup layers, and
elementwise binary operators.  A cleanup pass (type/shape inference, unique
node naming) is executed at the end.

**Arguments**:

- `model` - QONNX ``ModelWrapper`` of the streamlined model to convert.
- `cfg` - FINN ``DataflowBuildConfig`` controlling optional steps such as
  ``standalone_thresholds``.
  

**Returns**:

  The transformed ``ModelWrapper`` with all supported operators replaced
  by FINN HW custom-ops.

<a id="finn.builder.custom_step_library.transformer_adhoc.step_set_folding"></a>

#### step\_set\_folding

```python
def step_set_folding(model: ModelWrapper,
                     cfg: DataflowBuildConfig) -> ModelWrapper
```

Configure the folding (parallelism) of all dataflow operators in *model*.

When ``cfg`` specifies a throughput target the function first applies
``_set_folding_attention`` for attention operators and then FINN's
``SetFolding`` for the remaining operators.  An optional two-pass relaxation
step re-runs attention folding at the cycle count of the identified
bottleneck.  When only a ``folding_config_file`` is provided (no FPS
target), the config is applied directly without any auto-folding.

After auto-folding, the resolved configuration is written to
``<output_dir>/auto_folding_config.yaml``.  If ``cfg.folding_config_file``
is also set its entries are applied on top to override resource-style
defaults (``mem_mode``, ``ram_style``, etc.).

**Arguments**:

- `model` - ``ModelWrapper`` containing the dataflow graph.
- `cfg` - FINN ``DataflowBuildConfig`` with throughput targets and optional
  folding overrides.
  

**Returns**:

  The ``ModelWrapper`` with folding attributes fully configured.
  

**Raises**:

- `FINNUserError` - If neither a throughput target nor a folding config file
  is provided.

<a id="finn.builder.custom_step_library.resnet"></a>

---

## finn.builder.passes

Integrates ONNX Passes and ONNX Script passes into the FINN build steps.

<a id="finn.builder.passes.prepare"></a>

#### prepare

```python
def prepare(model: ModelWrapper, cfg: DataflowBuildConfig) -> ModelWrapper
```

Prepare a model to be processed by ONNX Passes.

<a id="finn.builder.passes.inline"></a>

#### inline

```python
def inline(model: ModelWrapper, cfg: DataflowBuildConfig) -> ModelWrapper
```

Apply ONNX Passes inlining transformations.

<a id="finn.builder.passes.streamline"></a>

#### streamline

```python
def streamline(model: ModelWrapper, cfg: DataflowBuildConfig) -> ModelWrapper
```

Apply ONNX Passes streamlining transformations.

<a id="finn.builder.passes._ExportThresholdsToFINN"></a>

## \_ExportThresholdsToFINN Objects

```python
class _ExportThresholdsToFINN(Transformation, RewriteRulePass)
```

Exports MultiThreshold representation from ONNX Passes to FINN format.

<a id="finn.builder.passes._ExportThresholdsToFINN.pattern"></a>

#### pattern

```python
def pattern(op: Any, x: Var, thresholds: Var, weights: Var) -> Any
```

Return the target pattern to match.

<a id="finn.builder.passes._ExportThresholdsToFINN.check"></a>

#### check

```python
def check(context: Any, x: ir.Value, thresholds: ir.Value,
          weights: ir.Value) -> MatchResult
```

Return the match condition.

<a id="finn.builder.passes._ExportThresholdsToFINN.rewrite"></a>

#### rewrite

```python
def rewrite(op: Any, x: ir.Value, thresholds: ir.Value,
            weights: ir.Value) -> Any
```

Return the replacement pattern.

<a id="finn.builder.passes._ExportIm2ColToFINN"></a>

## \_ExportIm2ColToFINN Objects

```python
class _ExportIm2ColToFINN(Transformation, RewriteRulePass)
```

Exports Im2Col representation from ONNX Passes to FINN format.

<a id="finn.builder.passes._ExportIm2ColToFINN.pattern"></a>

#### pattern

```python
def pattern(op: Any, x: Var, indices: Var, dilations: Var, kernel_shape: Var,
            strides: Var) -> Any
```

Return the target pattern to match.

<a id="finn.builder.passes._ExportIm2ColToFINN.check"></a>

#### check

```python
def check(context: Any, x: ir.Value, indices: ir.Value, dilations: ir.Attr,
          kernel_shape: ir.Attr, strides: ir.Attr) -> MatchResult
```

Return the match condition.

<a id="finn.builder.passes._ExportIm2ColToFINN.rewrite"></a>

#### rewrite

```python
def rewrite(op: Any, x: ir.Value, indices: ir.Value, dilations: ir.Attr,
            kernel_shape: ir.Attr, strides: ir.Attr) -> Any
```

Return the replacement pattern.

<a id="finn.builder.passes.export"></a>

#### export

```python
def export(model: ModelWrapper, cfg: DataflowBuildConfig) -> ModelWrapper
```

Convert the model back to the FINN compatible format.

<a id="finn.builder.passes.step_passes_frontend"></a>

#### step\_passes\_frontend

```python
def step_passes_frontend(model: ModelWrapper,
                         cfg: DataflowBuildConfig) -> ModelWrapper
```

Call the ONNX Passes steps in the expected order as a meta build step.

<a id="finn.builder.build_dataflow"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*