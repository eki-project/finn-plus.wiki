# 📦 finn.builder

---

## finn.builder.build\_dataflow\_steps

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

<a id="finn.builder"></a>

---

## finn.builder.build\_dataflow\_config

Dataflow build configuration module for FINN.

This module provides configuration classes and enums for building dataflow
accelerators using the FINN framework. The main class DataflowBuildConfig
contains all the configuration options needed to control the dataflow build
process, including target hardware, optimization settings, verification options,
and output generation preferences.

The module also defines various enumerations for build options such as:
- LogLevel: Logging verbosity levels
- ShellFlowType: Different shell flows for FPGA integration
- DataflowOutputType: Types of outputs that can be generated
- VerificationStepType: Steps where verification can be performed

This configuration system allows users to customize the entire FINN dataflow
build process through a single, serializable configuration object.

<a id="finn.builder.build_dataflow_config.LogLevel"></a>

## LogLevel Objects

```python
class LogLevel(str, Enum)
```

Log levels printed on the commandline for the build process.

<a id="finn.builder.build_dataflow_config.AutoFIFOSizingMethod"></a>

## AutoFIFOSizingMethod Objects

```python
class AutoFIFOSizingMethod(str, Enum)
```

Select the type of automatic FIFO sizing strategy.

<a id="finn.builder.build_dataflow_config.ShellFlowType"></a>

## ShellFlowType Objects

```python
class ShellFlowType(str, Enum)
```

For builds that produce a bitfile, select the shell flow that will integrate
the FINN-generated accelerator.

<a id="finn.builder.build_dataflow_config.DataflowOutputType"></a>

## DataflowOutputType Objects

```python
class DataflowOutputType(str, Enum)
```

Output product types that can be generated by build_dataflow

<a id="finn.builder.build_dataflow_config.VitisOptStrategy"></a>

## VitisOptStrategy Objects

```python
class VitisOptStrategy(Enum)
```

Values applicable to VitisBuild optimization strategy.

<a id="finn.builder.build_dataflow_config.FpgaMemoryType"></a>

## FpgaMemoryType Objects

```python
class FpgaMemoryType(str, Enum)
```

Memory Type used by the FPGA to store input/output data

<a id="finn.builder.build_dataflow_config.LargeFIFOMemStyle"></a>

## LargeFIFOMemStyle Objects

```python
class LargeFIFOMemStyle(str, Enum)
```

Type of memory resource to use for large FIFOs.

<a id="finn.builder.build_dataflow_config.VerificationStepType"></a>

## VerificationStepType Objects

```python
class VerificationStepType(str, Enum)
```

Steps at which FINN ONNX execution can be launched for verification.

<a id="finn.builder.build_dataflow_config.VerificationStepType.QONNX_TO_FINN_PYTHON"></a>

#### QONNX\_TO\_FINN\_PYTHON

verify after step_qonnx_to_finn, using Python execution

<a id="finn.builder.build_dataflow_config.VerificationStepType.TIDY_UP_PYTHON"></a>

#### TIDY\_UP\_PYTHON

verify after step_tidy_up, using Python execution

<a id="finn.builder.build_dataflow_config.VerificationStepType.STREAMLINED_PYTHON"></a>

#### STREAMLINED\_PYTHON

verify after step_streamline , using Python execution

<a id="finn.builder.build_dataflow_config.VerificationStepType.FOLDED_HLS_CPPSIM"></a>

#### FOLDED\_HLS\_CPPSIM

verify after step_apply_folding_config, using C++ for each HLS node

<a id="finn.builder.build_dataflow_config.VerificationStepType.NODE_BY_NODE_RTLSIM"></a>

#### NODE\_BY\_NODE\_RTLSIM

verify after step_hw_ipgen

<a id="finn.builder.build_dataflow_config.VerificationStepType.STITCHED_IP_RTLSIM"></a>

#### STITCHED\_IP\_RTLSIM

verify after step_create_stitched_ip, using stitched-ip Verilog

<a id="finn.builder.build_dataflow_config.default_build_dataflow_steps"></a>

#### default\_build\_dataflow\_steps

List of steps that will be run as part of the standard dataflow build, in the
specified order. Use the `steps` as part of build config to restrict which
steps will be run.

<a id="finn.builder.build_dataflow_config.estimate_only_dataflow_steps"></a>

#### estimate\_only\_dataflow\_steps

List of steps to run for an estimate-only (no synthesis) dataflow build

<a id="finn.builder.build_dataflow_config.hw_codegen_dataflow_steps"></a>

#### hw\_codegen\_dataflow\_steps

List of steps to run for a dataflow build including HW code generation, but
without any synthesis.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig"></a>

## DataflowBuildConfig Objects

```python
@dataclass
class DataflowBuildConfig(DataClassJSONMixin, DataClassYAMLMixin)
```

Build configuration to be passed to the build_dataflow function. Can be
serialized into or de-serialized from JSON files for persistence.
See list of attributes below for more information on the build configuration.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.output_dir"></a>

#### output\_dir

Directory where the final build outputs will be written into

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.synth_clk_period_ns"></a>

#### synth\_clk\_period\_ns

Target clock frequency (in nanoseconds) for Vivado synthesis.
e.g. synth_clk_period_ns=5.0 will target a 200 MHz clock.
If hls_clk_period_ns is not specified it will default to this value.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.generate_outputs"></a>

#### generate\_outputs

Which output(s) to generate from the build flow.  See documentation of
DataflowOutputType for available options.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.specialize_layers_config_file"></a>

#### specialize\_layers\_config\_file

(Optional) Path to configuration JSON file in which user can specify
a preferred implementation style (HLS or RTL) for each node.
The SpecializeLayers transformation picks up these settings and if possible
fulfills the desired implementation style for each layer by converting the
node into its HLS or RTL variant.
Will be applied with :py:mod:`qonnx.transformation.general.ApplyConfig`

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.folding_config_file"></a>

#### folding\_config\_file

(Optional) Path to configuration JSON file. May include parallelization,
FIFO sizes, RAM and implementation style attributes and so on.
If the parallelization attributes (PE, SIMD) are part of the config,
this will override the automatically generated parallelization
attributes inferred from target_fps (if any)
Will be applied with :py:mod:`qonnx.transformation.general.ApplyConfig`

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.target_fps"></a>

#### target\_fps

(Optional) Target inference performance in frames per second.
Note that target may not be achievable due to specific layer constraints,
or due to resource limitations of the FPGA.
If parallelization attributes are specified as part of folding_config_file
that will override the target_fps setting here.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.folding_two_pass_relaxation"></a>

#### folding\_two\_pass\_relaxation

(Optional) Use two-pass relaxation for folding, only relevant if target_fps
is set. If enabled, parallelization will internally run a second time if the
target cycles from the first pass could not be achieved, instead using the
achievable target to obtain a balanced pipeline. If disabled, this can be
useful for decreasing the latency (even though throughput won't increase).

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.verify_steps"></a>

#### verify\_steps

(Optional) At which steps the generated intermediate output model
will be verified. See documentation of VerificationStepType for
available options.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.verify_input_npy"></a>

#### verify\_input\_npy

(Optional) Name of .npy file that will be used as the input for
verification. Only required if verify_steps is not empty.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.verify_expected_output_npy"></a>

#### verify\_expected\_output\_npy

(Optional) Name of .npy file that will be used as the expected output for
verification. Only required if verify_steps is not empty.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.verify_save_full_context"></a>

#### verify\_save\_full\_context

(Optional) Save full execution context for each of the verify_steps.
By default, only the top-level graph output is saved.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.verify_save_rtlsim_waveforms"></a>

#### verify\_save\_rtlsim\_waveforms

(Optional) Save .vcd waveforms from rtlsim under reports.
By default, waveforms won't be saved.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.stitched_ip_gen_dcp"></a>

#### stitched\_ip\_gen\_dcp

(Optional) Run synthesis to generate a .dcp for the stitched-IP output product.
This can make it easier to treat it as a standalone artifact without requiring
the full list of layer IP build directories. By default, synthesis will not run.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.signature"></a>

#### signature

Insert a signature node to the stitched-IP to read/write information
to the design: e.g. Customer signature, application signature, version

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.mvau_wwidth_max"></a>

#### mvau\_wwidth\_max

(Optional) Control the maximum width of the per-PE MVAU stream while
exploring the parallelization attributes to reach target_fps
Only relevant if target_fps is specified.
Set this to a large value (e.g. 10000) if targeting full unfolding or
very high performance.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.standalone_thresholds"></a>

#### standalone\_thresholds

(Optional) Whether thresholding layers (which implement quantized
activations in FINN) will be implemented as stand-alone HW layers,
instead of being part of MatrixVectorActivation layer. This gives larger
flexibility, and makes it possible to have runtime-writable thresholds.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.minimize_bit_width"></a>

#### minimize\_bit\_width

(Optional) Whether optimizations that minimize the bit width of the
weights and accumulator will be applied. Because this optimization relies
on the the values of the weights, it will only be applied if runtime-
writeable weights is not enabled.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.board"></a>

#### board

Target board, only needed for generating full bitfiles where the FINN
design is integrated into a shell.
e.g. "Pynq-Z1" or "U250"

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.shell_flow_type"></a>

#### shell\_flow\_type

Target shell flow, only needed for generating full bitfiles where the FINN
design is integrated into a shell. See documentation of ShellFlowType
for options.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.fpga_part"></a>

#### fpga\_part

Target Xilinx FPGA part. Only needed when board is not specified.
e.g. "xc7z020clg400-1"

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.auto_fifo_depths"></a>

#### auto\_fifo\_depths

Whether FIFO depths will be set automatically. Involves running stitched
rtlsim and can take a long time.
If set to False, the folding_config_file can be used to specify sizes
for each FIFO.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.live_fifo_sizing"></a>

#### live\_fifo\_sizing

Enables experimental live FIFO sizing on the FPGA.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.split_large_fifos"></a>

#### split\_large\_fifos

Whether FIFO nodes with depth larger than 32768 will be split.
Allow to configure very large FIFOs in the folding_config_file.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.auto_fifo_strategy"></a>

#### auto\_fifo\_strategy

When `auto_fifo_depths = True`, select which method will be used for
setting the FIFO sizes.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.large_fifo_mem_style"></a>

#### large\_fifo\_mem\_style

Memory resource type for large FIFOs
Only relevant when `auto_fifo_depths = True`

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.fifosim_input_throttle"></a>

#### fifosim\_input\_throttle

Enable input throttling for simulation-based FIFO sizing
Only relevant if auto_fifo_strategy = LARGEFIFO_RTLSIM

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.fifosim_save_waveform"></a>

#### fifosim\_save\_waveform

Enable saving waveforms from simulation-based FIFO sizing
Only relevant if auto_fifo_strategy = LARGEFIFO_RTLSIM

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.hls_clk_period_ns"></a>

#### hls\_clk\_period\_ns

Target clock frequency (in nanoseconds) for Vitis HLS synthesis.
e.g. `hls_clk_period_ns=5.0` will target a 200 MHz clock.
If not specified it will default to synth_clk_period_ns

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.default_swg_exception"></a>

#### default\_swg\_exception

Call CapConvolutionFIFODepths in InsertAndSetFIFODepths transform
to make convolution FIFOs smaller where appropriate

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.vitis_platform"></a>

#### vitis\_platform

Which Vitis platform will be used.
Only relevant when `shell_flow_type = ShellFlowType.VITIS_ALVEO`
e.g. "xilinx_u250_xdma_201830_2"
If not specified but "board" is specified, will use the FINN
default (if any) for that Alveo board

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.vitis_floorplan_file"></a>

#### vitis\_floorplan\_file

Path to JSON config file assigning each layer to an SLR.
Only relevant when `shell_flow_type = ShellFlowType.VITIS_ALVEO`
Will be applied with :py:mod:`qonnx.transformation.general.ApplyConfig`

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.vitis_opt_strategy"></a>

#### vitis\_opt\_strategy

Vitis optimization strategy
Only relevant when `shell_flow_type = ShellFlowType.VITIS_ALVEO`

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.fpga_memory"></a>

#### fpga\_memory

FPGA memory type
Can be used to use host memory for input/output data instead of DDR or HBM memory

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.save_intermediate_models"></a>

#### save\_intermediate\_models

Whether intermediate ONNX files will be saved during the build process.
These can be useful for debugging if the build fails.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.enable_hw_debug"></a>

#### enable\_hw\_debug

Whether hardware debugging will be enabled (e.g. ILA cores inserted to
debug signals in the generated hardware)

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.enable_instrumentation"></a>

#### enable\_instrumentation

Whether the accelerator will be simulated and synthesized with an
instrumentation wrapper attached to accurately measure performance.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.enable_build_pdb_debug"></a>

#### enable\_build\_pdb\_debug

Whether pdb postmortem debuggig will be launched when the build fails

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.verbose"></a>

#### verbose

When True, additional information (level = DEBUG) will be written to the log file.
Otherwise, this additional information will be suppressed (level = INFO).

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.console_log_level"></a>

#### console\_log\_level

Log level to be used on the command line for finn-plus internal logging.
This is different from the log level used for build_dataflow.log,
which is controlled using the verbose flag.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.steps"></a>

#### steps

If given, only run the steps in the list. If not, run default steps.
See `default_build_dataflow_steps` for the default list of steps.
When specified:
Each item can either be a string, or a function (does not apply to json
serialized configs) and does the following:
- strings are resolved to functions from the default list
- functions are called with (model, DataflowBuildConfig) as args

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.start_step"></a>

#### start\_step

If given, start from this step, loading the intermediate model generated
from the previous step (save_intermediate_models must be enabled)

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.stop_step"></a>

#### stop\_step

If given, stop at this step.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.max_multithreshold_bit_width"></a>

#### max\_multithreshold\_bit\_width

The optional argument `max_multithreshold_bit_width` affects which Quant nodes
of the QONNX format get converted to the MultiThreshold nodes of FINN. This
only affects Quant nodes in the activation path. Quant nodes, which define a
bit width larger than `max_multithreshold_bit_width` are not converted to
MultiThreshold nodes and a warning is raised instead.
If not given `max_multithreshold_bit_width` defaults to 8.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.rtlsim_batch_size"></a>

#### rtlsim\_batch\_size

Override the number of inputs for rtlsim performance measurement.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.rtlsim_use_vivado_comps"></a>

#### rtlsim\_use\_vivado\_comps

If set to True, FIFOs with impl_style=vivado will be kept during
rtlsim, otherwise they will be replaced by RTL implementations.

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.cpp_driver_version"></a>

#### cpp\_driver\_version

Determine if the C++ driver should be generated instead of the PYNQ driver
If set to latest newest version will be used
If set to commit hash specified version will be used

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.validation_dataset"></a>

#### validation\_dataset

Specify validation dataset to be used for deployment of the PYNQ driver

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.vivado_power_simulate_activity"></a>

#### vivado\_power\_simulate\_activity

Whether to simulate the switching activity of the design for Vivado power estimation
If set to False, use only a fixed set of static toggle rates and static probabilities
If set to True, use simulated activity to generate an additonal power report

<a id="finn.builder.build_dataflow_config.DataflowBuildConfig.vivado_power_simulation_type"></a>

#### vivado\_power\_simulation\_type

Whether to use "functional" or "timing" simulation for Vivado power estimation,
only relevant if vivado_power_simulate_activity is True.

<a id="finn.builder.build_dataflow"></a>

---

## finn.builder.build\_dataflow

<a id="finn.builder.build_dataflow.PrintLogger"></a>

## PrintLogger Objects

```python
class PrintLogger(object)
```

Create a custom stream handler that writes to both the console and the log file.

<a id="finn.builder.build_dataflow.build_dataflow_cfg"></a>

#### build\_dataflow\_cfg

```python
def build_dataflow_cfg(model_filename, cfg: DataflowBuildConfig)
```

Best-effort build a dataflow accelerator using the given configuration.

**Arguments**:

- `model_filename`: ONNX model filename to build
- `cfg`: Build configuration

<a id="finn.builder.build_dataflow.build_dataflow_directory"></a>

#### build\_dataflow\_directory

```python
def build_dataflow_directory(path_to_cfg_dir: str)
```

Best-effort build a dataflow accelerator from the specified directory.

**Arguments**:

- `path_to_cfg_dir`: Directory containing the model and build config
The specified directory path_to_cfg_dir must contain the following files:

* model.onnx : ONNX model to be converted to dataflow accelerator
* dataflow_build_config.json : JSON file with build configuration

<a id="finn.builder.build_dataflow.main"></a>

#### main

```python
def main()
```

Entry point for dataflow builds. Invokes `build_dataflow_directory` using
command line arguments

<a id="finn.builder.custom_step_library.transformer"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*