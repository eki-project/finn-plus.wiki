FINN+ transforms quantized neural networks into optimized FPGA accelerators. This guide explains the build process and configuration options.

## Getting Started

Building an accelerator with FINN+ requires two components:

1. **Build Configuration**: Settings that control how FINN+ generates your hardware
2. **ONNX Model**: A quantized neural network exported using [Brevitas](https://github.com/Xilinx/brevitas) and QONNX


The basic command structure is:

```bash
finn build config.yaml model.onnx
```

You can also set the model to be used with this config in your flow configuration:

```yaml
model: my_model.onnx
``` 

Afterwards you can simply run

```bash
finn build config.yaml
```

In case that your setup is simple and your files have the default names, such as `config.yaml` and `model.onnx`, you can simply run
```bash
finn auto
```
and let FINN+ figure out which files to use. 

### Iterating quickly / Restarting flows
Often, when for example building a new step, you might want to re-run this step repeatedly. FINN+ steps can take a long time to execute though. To save yourself from waiting 15 minutes just to reach your target step again, you can pass the step from which the flow should start like this:

```bash
finn build --start <step> config.yaml model.onnx
```

In order to be able to do this, these have to be given:
- You have executed the flow to reach the _start_ of `step` at least once
- You have not moved or deleted your build files and your output directory (specifically the intermediate models)
- The step is available in the steplist read from the flow configuration

To stop your flow at a certain step simply pass `--stop`:

```bash
finn build --start <step> --stop <other-step> config.yaml model.onnx
```

## Preparing Your Neural Network

FINN+ requires quantized neural networks created with Brevitas. For detailed instructions on training quantized models:
- See the [Brevitas documentation](https://github.com/Xilinx/brevitas)
- Start from one of the included [example models](Example-Models)

## Build Configuration

FINN+ supports two configuration formats:
- **YAML files** (recommended)
- **Python files** (supported for backward compatibility)

### Minimal YAML Configuration

```yaml
# Basic accelerator configuration
board: U55C                    # Target FPGA
shell_flow_type: vitis_alveo   # Integration flow
synth_clk_period_ns: 10.0      # 100 MHz clock
target_fps: 1000               # Target throughput
  
# Build directory
output_dir: build_dir
```

This configuration generates an accelerator for the Alveo U55C FPGA with:
- ~1000 samples per second throughput
- 100MHz clock rate
- Various outputs stored in the `build_dir` directory

### Output Generation Options
There is a configuration field `generate_outputs` which is a list of strings detailing which output products (that a step can potentially produce) will be generated. As of `FINN+ v0.1.4.0` this defaults to _all steps_ in order to save users from debugging why their design / report / etc. was not generated. If you however on purpose want to disable some of these output products, simply set the `generate_outputs` field in the settings to a list of `DataflowOutputType`s. To find a list of available output products check out the [DataflowBuildConfig Documentation](DataflowBuildConfig-Documentation) 


### Advanced Configuration

For a complete list of configuration options and advanced settings, see the [DataflowBuildConfig Documentation](DataflowBuildConfig-Documentation).

## Build Process

By default, FINN+ executes these steps during compilation:

### 1. Initial Processing
- **step_qonnx_to_finn**: Convert QONNX to FINN
- **step_tidy_up**: Clean up the model representation
- **step_streamline**: Streamline the network

### 2. Hardware Preparation
- **step_convert_to_hw**: Convert to hardware representation
- **step_create_dataflow_partition**: Create dataflow partition
- **step_specialize_layers**: Specialize layers for hardware

### 3. Optimization
- **step_target_fps_parallelization**: Apply parallelization for target throughput
- **step_apply_folding_config**: Apply folding configuration
- **step_minimize_bit_width**: Minimize bit widths
- **step_generate_estimate_reports**: Generate resource estimates
- **step_set_fifo_depths**: Set FIFO depths

### 4. Hardware Generation
- **step_hw_codegen**: Generate hardware code
- **step_hw_ipgen**: Generate IP cores
- **step_create_stitched_ip**: Create stitched IP design
- **step_measure_rtlsim_performance**: Measure RTL simulation performance
- **step_out_of_context_synthesis**: Perform out-of-context synthesis
- **step_synthesize_bitfile**: Synthesize complete bitfile

### 5. Deployment
- **step_make_driver**: Generate drivers
- **step_deployment_package**: Create deployment package

### Customizing the Build Process

You can customize the build process using the `steps` option in your configuration. This allows you to:
- Add or remove steps
- Include custom steps (by adding 'my_costum_step_folder.my_new_step' to the steps list. Make sure, that your steps is located in the Python search path for modules!)
- Use steps from the [custom steps library](https://github.com/eki-project/finn-plus/tree/main/src/finn/builder/custom_step_library)

To create your own custom steps, see [Writing your own FINN transformations and steps](Writing-your-own-FINN-transformations-and-steps).

