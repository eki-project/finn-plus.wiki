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

## Preparing Your Neural Network

FINN+ requires quantized neural networks created with Brevitas. For detailed instructions on training quantized models:
- See the [Brevitas documentation](https://github.com/Xilinx/brevitas)
- Explore example notebooks in the FINN+ repository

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

# Output generation options
generate_outputs:
  - estimate_reports
  - bitfile
  - pynq_driver
  - deployment_package
  
# Build directory
output_dir: build_dir
```

This configuration generates an accelerator for the Alveo U55C FPGA with:
- ~1000 samples per second throughput
- 100MHz clock rate
- Various outputs stored in the `build_dir` directory

### Output Generation Options

| Option | Description |
|--------|-------------|
| `estimate_reports` | Resource and performance estimates |
| `stitched_ip` | IP core for integration into larger designs |
| `out_of_context_synth` | Out-of-context synthesis (requires `stitched_ip`) |
| `rtlsim_performance` | RTL simulation performance reports (requires `stitched_ip`) |
| `bitfile` | Complete FPGA bitstream |
| `pynq_driver` | Python driver for PYNQ-based prototyping |
| `cpp_driver` | High-performance C++ driver |
| `deployment_package` | Complete package with bitfile, drivers, and support files |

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

