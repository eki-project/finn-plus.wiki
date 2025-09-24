# finn.builder - API Reference

This page contains the complete API reference for all modules in the `finn.builder` package.

## Table of Contents

- [finn.builder.build\_dataflow](#finnbuilderbuilddataflow)
- [finn.builder.build\_dataflow\_config](#finnbuilderbuilddataflowconfig)
- [finn.builder.build\_dataflow\_steps](#finnbuilderbuilddataflowsteps)

---

## finn.builder.build\_dataflow {#finnbuilderbuilddataflow}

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

## finn.builder.build\_dataflow\_config {#finnbuilderbuilddataflowconfig}

This module contains the DataflowBuildConfig class and related functionality for configuring FINN+ dataflow builds.

📖 **For detailed documentation, please visit:**
**[DataflowBuildConfig Documentation](https://github.com/eki-project/finn-plus/wiki/DataflowBuildConfig-Documentation)**



---

## finn.builder.build\_dataflow\_steps {#finnbuilderbuilddataflowsteps}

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

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*