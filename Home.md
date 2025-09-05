# Welcome to FINN+ 🚀

**FINN+** is a powerful framework for deploying quantized neural networks on FPGA hardware. Transform your models into high-performance, low-latency accelerators with automated dataflow compilation.

## 🎯 What is FINN+?

FINN+ takes your quantized neural networks (in ONNX format) and automatically generates optimized FPGA implementations. Whether you're targeting Zynq SoCs or Alveo data center cards, FINN+ handles the complex hardware generation process for you.

## ✨ Key Features

- 🔄 **Automated Compilation** - From ONNX model to FPGA bitstream
- ⚡ **High Performance** - Optimized dataflow architectures
- 🎛️ **Flexible Configuration** - Fine-tune performance vs. resource trade-offs  
- 📊 **Resource Estimation** - Predict FPGA utilization before synthesis
- 🔧 **Multiple Targets** - Support for Zynq and Alveo platforms
- 🐍 **PYNQ Integration** - Python driver for rapid prototyping
- ⚡ **High-Performance C++** - Optimized C++ driver for production deployment

## 🚀 Quick Start

### 1. Install FINN+

```bash
# Using pip (recommended)
pip install finn-plus

# Or using Poetry for development
git clone https://github.com/eki-project/finn-plus.git
cd finn-plus
poetry install
```

### 2. Prepare Your Model

Train and export your quantized model using [Brevitas](https://github.com/Xilinx/brevitas):

```python
# Export your Brevitas model to ONNX
from brevitas.export import export_qonnx
export_qonnx(model, dummy_input, "model.onnx")
```

### 3. Create Build Configuration

```yaml
# config.yaml
board: U55C
generate_outputs:
  - estimate_reports
  - bitfile
  - pynq_driver     # Python driver for prototyping
  - cpp_driver      # C++ driver for production
shell_flow_type: vitis_alveo
synth_clk_period_ns: 10.0
target_fps: 1000
```

### 4. Build Your Accelerator

```bash
finn build config.yaml model.onnx
```

We also have a more in-depth [Quick-start guide](Quick-Start), which covers a lot of the most common problems!

## 📚 Documentation Overview

| Section | Description |
|---------|-------------|
| **[Installation](Installation)** | Complete setup guide for different use cases |
| **[Configuration](Configuration-and-Running)** | Environment and runtime configuration |
| **[Build Configuration](Build-Configuration)** | How to configure your accelerator builds |
| **[DataflowBuildConfig](DataflowBuildConfig-Documentation)** | Complete reference for all configuration options |
| **[Development Guide](Development-Guide)** | Contributing and development IDE setup |

## 🎯 Use Cases

### 🖼️ Computer Vision

- Image classification on edge devices
- Real-time object detection
- Video processing pipelines

### 🔊 Signal Processing

- Audio classification and enhancement
- Sensor data processing
- Time-series analysis

### 🏭 Industrial Applications

- Predictive maintenance
- Quality control systems
- Process optimization

## 🛠️ CLI Commands Overview

| Command | Description |
|---------|-------------|
| `finn build <config> <model>` | Build FPGA accelerator from ONNX model |
| `finn run <flow_file>` | Run custom build flow (legacy) |
| `finn config create <path>` | Create configuration template |
| `finn config list` | Show current configuration |
| `finn deps update` | Update FINN+ dependencies |
| `finn test` | Run test suite |

## 🤝 Community & Support

- 📖 **Documentation**: This wiki contains comprehensive guides
- 🐛 **Issues**: [Report bugs](https://github.com/eki-project/finn-plus/issues) on GitHub
- 💬 **Discussions**: Join the community discussions
- 🔧 **Contributing**: See our [Development](Development-Guide) guide

## 🔗 Related Projects

- **[Brevitas](https://github.com/Xilinx/brevitas)** - Quantization-aware training library
- **[QONNX](https://github.com/fastmachinelearning/qonnx)** - Quantized ONNX representation
- **[PYNQ](http://www.pynq.io/)** - Python framework for FPGA acceleration

---

**Ready to get started?** 👉 [Begin with Installation](Installation) or jump to [Quick Start Guide](Quick-Start)
