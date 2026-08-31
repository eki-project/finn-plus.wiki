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

`generate_outputs` is a list of strings naming which **output products** the build should produce —
estimate reports, a stitched IP block, a bitfile, drivers, and so on.

Since `FINN+ v0.1.4.0` it defaults to **all** output products, so that users are not left debugging
why a design or report was not generated. The consequence is that a build with `generate_outputs`
unset goes all the way to a bitfile, taking hours and requiring the full Xilinx toolchain — set the
field explicitly if you want less.

While tuning, the useful setting is:

```yaml
generate_outputs: [estimate_reports]
```

For the full list of values, what each produces, and the dependencies between them, see
[Deployment](Hardware-Build-And-Deployment#choosing-what-to-generate).


### Advanced Configuration

For a complete list of configuration options and advanced settings, see the [DataflowBuildConfig Documentation](DataflowBuildConfig-Documentation).

## Build Process

A build proceeds through six stages: import, streamlining, conversion to hardware layers,
optimization, hardware generation and deployment. What each stage does, what you control in it, and
what typically goes wrong there is covered in **[How a Build Works](End-to-End-Flow)**.

The stages that need your attention are optimization — [Folding](Folding) and
[FIFO Sizing](FIFO-Sizing) determine your throughput and whether the design fits — and choosing
which outputs to generate.

### Customizing the Build Process

You can customize the build process using the `steps` option in your configuration. This allows you to:
- Add or remove steps
- Include custom steps (by adding 'my_costum_step_folder.my_new_step' to the steps list. Make sure, that your steps is located in the Python search path for modules!)
- Use steps from the [custom steps library](https://github.com/eki-project/finn-plus/tree/main/src/finn/builder/custom_step_library)

To create your own custom steps, see [Writing your own FINN transformations and steps](Writing-your-own-FINN-transformations-and-steps).

