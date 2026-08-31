# Welcome to FINN+ 🚀

**FINN+** is a powerful framework for deploying quantized neural networks on FPGA hardware.
It specifically targets quantized neural networks (QNNs), with emphasis on generating dataflow-style
architectures customized for each network.

## IMPORTANT
**This Wiki is currently being updated for FINN+ 1.4.0. Some information may be oudated!**

## 🎯 What is FINN+?

FINN+ takes your quantized neural networks (in [QONNX format](https://github.com/fastmachinelearning/qonnx)) and automatically generates optimized FPGA implementations. Whether you're targeting Zynq SoCs or Alveo data center cards, FINN+ handles the complex hardware generation process for you.

FINN+ is a fork of AMD's [FINN framework](https://github.com/Xilinx/finn) and is developed as part of the [EKI research project](https://www.eki-project.tech/).
For additional information on the original FINN framework, we refer to the project website: https://xilinx.github.io/finn/

## ✨ Key Features

- 🔄 **Automated Compilation** - From ONNX model to FPGA bitstream
- ⚡ **High Performance** - Optimized dataflow architectures
- 🎛️ **Flexible Configuration** - Fine-tune performance vs. resource trade-offs  
- 📊 **Resource Estimation** - Predict FPGA utilization before synthesis
- 🔧 **Multiple Targets** - Support for Zynq and Alveo platforms
- 🐍 **PYNQ Integration** - Python driver for rapid prototyping
- ⚡ **High-Performance C++** - Optimized C++ driver for production deployment

## 🚀 Quick Start
**Check out our [Quick-start guide](Quick-Start) page to get started immediately!**

## 📚 Documentation Overview

This wiki is split by audience. **[Where to Start](Tutorials)** routes you to the right path.

### 📖 User Guide — compiling a network with FINN+

| Page | Description |
|---|---|
| **[Quick Start & Installation](Quick-Start)** | Get FINN+ running |
| **[How a Build Works](End-to-End-Flow)** | What the compiler does to your model |
| **[Preparing Your Model](Brevitas-Export)** | Exporting from Brevitas |
| **[Building an Accelerator](Building-an-Accelerator)** | Configuring and running a build |
| **[Folding](Folding)** | Trading resources for throughput |
| **[Deployment](Hardware-Build-And-Deployment)** | Getting the design onto hardware |
| **[DataflowBuildConfig](DataflowBuildConfig-Documentation)** | Complete configuration reference |

### 🛠️ Developer Guide — working on FINN+ itself

| Page | Description |
|---|---|
| **[Development Guide](Development-Guide)** | Environment setup, linting, testing, PR conventions |
| **[Implementation Details](Internals)** | The IR, `ModelWrapper`, core concepts |
| **[Analysis Passes](Analysis-Passes)** | Inspecting a model |
| **[Transformations and Steps](Writing-your-own-FINN-transformations-and-steps)** | Changing a model |
| **[Custom Operations](Custom-Operations)** | Adding operators and hardware layers |
| **[API Documentation](FINN-API-Documentation)** | Generated module reference |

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

## 🛠️ CLI Top Level Commands Overview
These are FINN+'s top level commands. To learn how they are used, simply run them with the `--help` flag.

| Command | Description |
|---------|-------------|
| `finn build <config> [<model>]` | Build FPGA accelerator from ONNX model |
| `finn run <flow_file>` | Run custom build flow (legacy) |
| `finn settings` | Manage your FINN+ settings |
| `finn deps` | Manage FINN+'s dependencies |
| `finn wizard` | Get assistance with setting up FINN+ |
| `finn test` | Run a test suite |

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

**Ready to get started?** 👉 Begin with the [Quick Start Guide & Installation](Quick-Start), or browse the [Tutorials](Tutorials)
