# Where to Start

This wiki is split by audience. Pick the path that matches what you are doing.

## I want to compile a network → **User Guide**

You are treating FINN+ as a compiler: you have a quantized model and you want an FPGA accelerator.
You should not need to know how the compiler works internally.

1. **[Quick Start & Installation](Quick-Start)** — get FINN+ running
2. **[How a Build Works](End-to-End-Flow)** — what the compiler does to your model, conceptually
3. **[Preparing Your Model](Brevitas-Export)** — exporting from Brevitas, and the one gotcha that
   catches most people
4. **[Building an Accelerator](Building-an-Accelerator)** — writing a build config and running it
5. **[Folding](Folding)** — the tuning that determines your throughput and whether the design fits
6. **[Deployment](Hardware-Build-And-Deployment)** — getting it onto a board

Then, as needed:

| Task | Page |
|---|---|
| Check the compiled model still computes the right thing | [Functional Verification](Functional-Verification) |
| Find out how fast it actually is | [Performance Measurement](Performance-Measurement) |
| Size the buffers between layers | [FIFO Sizing](FIFO-Sizing) |
| Fit a deep network with a repeating block | [Multi-Layer Offload](Multi-Layer-Offload) |
| Look up a configuration option | [DataflowBuildConfig Options](DataflowBuildConfig-Documentation) |
| Legal PE/SIMD values for a layer type | [Folding Constraints](Folding-Constraints) |
| Start from a known-good model | [Example Models](Example-Models) |
| Coming from upstream FINN | [Migration Guide](Migrating-from-FINN) |

## I want to work on FINN+ itself → **Developer Guide**

You are changing the compiler: adding a layer, writing a transformation, fixing a pass.

1. **[Development Guide](Development-Guide)** — environment, linting, testing, PR conventions
2. **[Implementation Details](Internals)** — the IR, `ModelWrapper`, and the core concepts
3. The three extension points, in the order they are usually needed:
   - **[Analysis Passes](Analysis-Passes)** — inspecting a model
   - **[Transformations and Steps](Writing-your-own-FINN-transformations-and-steps)** — changing a
     model, and adding build steps
   - **[Custom Operations](Custom-Operations)** — adding an operator or a hardware layer

Then, per subsystem:

| Subsystem | Page |
|---|---|
| Streamlining, HW conversion, specialization | [Network Preparation](Network-Preparation) |
| DMA/DWC insertion, IP generation, synthesis, drivers | [Hardware Build](Hardware-Build-Internals) |
| Parallelism, estimation passes, `SetFolding` | [Folding Internals](Folding-Internals) |
| Depth search and distributed simulation | [FIFO Sizing Internals](FIFO-Sizing-Internals) |
| Loop rolling, `FINNLoop`, subgraph handling | [Multi-Layer Offload Internals](Multi-Layer-Offload-Internals) |
| Execution modes, XSI, `verify_step` | [Simulation Internals](Simulation-Internals) |
| Running and extending the test suite | [CI Test Suite](CI-Test-Benchmarking-Suite), [Benchmarking](Benchmarking) |
| Generated module reference | [API Documentation](FINN-API-Documentation) |

> [!TIP]
> Even if you never build one, [Multi-Layer Offload Internals](Multi-Layer-Offload-Internals)
> explains why subgraph handling (`apply_to_subgraphs`, `GiveUniqueNodeNamesRecursive`, recursive
> build steps) pervades the codebase.

## Command-line example

A worked `build_dataflow` example — including a folding configuration and a SystemVerilog testbench —
lives in the repository at [tutorials/fpga_flow](../blob/main/tutorials/fpga_flow).

## External resources

* [finn-examples](https://github.com/Xilinx/finn-examples) — pre-built FINN accelerators
* [Brevitas](https://github.com/Xilinx/brevitas) — quantization-aware training
* [QONNX](https://github.com/fastmachinelearning/qonnx) — the model format FINN+ consumes
