# Tutorials

Where to start with FINN+, depending on what you want to do.

## Building an accelerator

If you want to compile a quantized network into an FPGA design:

1. [Quick Start Guide & Installation](Quick-Start) — get FINN+ installed and verify it runs
2. [Example Models](Example-Models) — ready-to-use quantized networks to build from
3. [Building an Accelerator](Building-an-Accelerator) — configure and run a build
4. [DataflowBuildConfig Documentation](DataflowBuildConfig-Documentation) — full configuration reference

For an overview of what the compiler does between your ONNX file and a bitstream, see
[End-to-End Flow](End-to-End-Flow) and the per-stage pages linked from it
([Brevitas Export](Brevitas-Export), [Network Preparation](Network-Preparation),
[Functional Verification](Functional-Verification),
[Hardware Build And Deployment](Hardware-Build-And-Deployment)).

Coming from upstream FINN? See the [Migration Guide](Migrating-from-FINN).

## Extending the compiler

If you are developing FINN+ itself, these pages cover the core concepts in the order they are
usually needed:

| Topic | Page |
|---|---|
| What an analysis pass is and how to write one | [Analysis Passes](Analysis-Passes) |
| How to write a transformation pass, and how to add your own build steps | [Writing Custom Transformations and Steps](Writing-your-own-FINN-transformations-and-steps) |
| The `CustomOp` system and how FINN+ hardware layers are built on it | [Custom Operations](Custom-Operations) |
| Parallelization parameters (PE & SIMD) and how to tune them for performance | [Folding](Folding) |

Background reading that complements these:

* [Implementation Details](Internals) — QONNX/FINN-ONNX, `ModelWrapper`, `mem_mode`, folding constraints
* [Development Guide](Development-Guide) — environment setup, linting, debugging, PR checklist
* [API Documentation](FINN-API-Documentation) — generated reference for every `finn` module

## FINN+ Example FPGA Flow Using MNIST Numerals

A worked command-line `build_dataflow` example lives in the repository at
[tutorials/fpga_flow](../blob/main/tutorials/fpga_flow). It shows how to bring a FINN+ compiled
model into the Vivado FPGA design environment, including a folding configuration and a SystemVerilog
testbench.

## External resources

* [finn-examples](https://github.com/Xilinx/finn-examples) — pre-built FINN accelerators for a
  range of networks and boards
* [Brevitas](https://github.com/Xilinx/brevitas) — quantization-aware training, the usual starting
  point for producing a model FINN+ can compile
* [QONNX](https://github.com/fastmachinelearning/qonnx) — the quantized ONNX representation FINN+
  consumes
