# How a Build Works

A conceptual overview of what happens between your trained network and a running FPGA accelerator.
You do not need to know any of this to use FINN+ — but it explains what the build is doing, what the
intermediate outputs mean, and which knob to reach for when something goes wrong.

![image](img/finn-design-flow-example.svg)

The white boxes are the state of the network at each point; the coloured boxes are what FINN+ does
to get from one to the next.

> [!TIP]
> **The flow can be stopped at any point.** You do not have to go all the way to a bitfile — an
> estimates-only build, or a stitched IP block for integration into your own Vivado design, are both
> perfectly normal end points. Use `steps`, `start_step` and `stop_step` to control how far it goes.

## The stages

A build runs as a list of named **steps**, and FINN+ logs each one as it starts. The same names
appear in `intermediate_models/` and are what you pass to `start_step` / `stop_step`. Each stage
below lists the steps it consists of, so you can map what scrolls past in the log to what is
happening.

> [!TIP]
> **A step logging that it is skipped is normal.** Most later steps are gated on `generate_outputs`,
> and the folding steps are gated on which folding option you set. FINN+ says so and moves on rather
> than failing — *"skipping step_…"* is information, not a warning you need to act on.

### 1. Import

Your Brevitas model is exported to QONNX and converted into the representation FINN+ works with
internally. Quantized activations become threshold operations and quantized weights become
datatype-annotated tensors.

| # | Step | What it does | Notes |
|---|---|---|---|
| 1 | `step_qonnx_to_finn` | Converts the quantization in your exported model into FINN+'s internal form | **Skipped** if the model contains no `Quant`/`BinaryQuant`/`BipolarQuant`/`Trunc` nodes — e.g. if it was already converted |
| 2 | `step_tidy_up` | Shape and datatype inference, constant folding, readable node/tensor names | Fast. Housekeeping so later steps have what they need |

**What you control:** the export itself, and `max_multithreshold_bit_width`.
**Most common problem:** a layer quantized above the bit-width limit or unsupported layer is left unconverted.
→ [Brevitas Export](Brevitas-Export)

### 2. Streamlining

FINN+ rearranges the graph to eliminate floating-point arithmetic: scale and shift operations are
moved around, collapsed together, and finally absorbed into threshold operations. What remains is
integer-only, which is what can be built in hardware.

This stage is topology-sensitive and is where an unusual model most often fails to compile.

| # | Step | What it does | Notes |
|---|---|---|---|
| 3 | `step_streamline` | Moves float scale/shift operations around, collapses them, absorbs them into threshold nodes | Where an unusual topology most often fails |

**What you control:** little directly; the streamlining step can be customized or replaced.
**Most common problem:** a pattern FINN+ does not know how to streamline, leaving unsupported operations in the graph.

### 3. Conversion to hardware layers

Each remaining operation is matched to a hardware building block — a matrix-vector unit, a sliding
window generator, a thresholding unit, and so on. Blocks that have no hardware equivalent stay as
they are and will cause an error later.

Each block is then **specialized** to either an HLS or an RTL implementation, depending on the target
device and what the layer supports.

| # | Step | What it does | Notes |
|---|---|---|---|
| 4 | `step_convert_to_hw` | Matches operations to hardware building blocks | Anything not convertible stays as-is and causes an error later |
| 5 | `step_create_dataflow_partition` | Splits the hardware portion into its own subgraph | Only this subgraph can be synthesized; the rest stays in a parent graph |
| 6 | `step_specialize_layers` | Picks an HLS or RTL implementation for each hardware block | Guided by `preferred_impl_style` where you set it |

**What you control:** `preferred_impl_style` per layer, via your folding config.

### 4. Optimization

This is where you spend most of your tuning effort. FINN+ decides how much parallelism each layer
gets ([folding](Folding)), narrows datatypes where it safely can, and — once the design is built —
determines how much buffering each connection needs ([FIFO sizing](FIFO-Sizing)).

| # | Step | What it does | Notes |
|---|---|---|---|
| 7 | `step_target_fps_parallelization` | Chooses folding to meet `target_fps`; writes `auto_folding_config.json` | **Skipped** with *"No target_fps provided"* if unset |
| 8 | `step_apply_folding_config` | Applies your `folding_config_file`, overriding the above | **Skipped** with *"No folding config json provided"* if unset |
| 9 | `step_minimize_bit_width` | Tightens weight and accumulator bit widths | Controlled by `minimize_bit_width` |
| 10 | `step_transpose_decomposition` | Breaks transpose/shuffle operations into hardware-implementable pieces | Runs after folding, because the decomposition depends on it |
| 11 | `step_generate_estimate_reports` | Writes the cycle and resource estimates | Needs `estimate_reports` in `generate_outputs`. **An estimates-only build ends here** |

**What you control:** `target_fps` or `folding_config_file`, `auto_fifo_depths`, `minimize_bit_width`.
This stage determines your throughput and whether the design fits.
→ [Folding](Folding), [FIFO Sizing](FIFO-Sizing)

### 5. Hardware generation

FINN+ generates HLS C++ or RTL for every layer, runs the vendor tools to turn each into an IP block,
and stitches them into one design. From there it can synthesize a bitfile for a supported board, or
hand you the stitched IP to integrate yourself.

| # | Step | What it does | Notes |
|---|---|---|---|
| 12 | `step_generate_hardware` | Generates code for every layer, runs the vendor tools to build IP, and sizes the FIFOs | **The long one.** Expect up to hours. Internally this is code generation → IP generation → FIFO sizing, and it repeats for each loop body under [MLO](Multi-Layer-Offload) |
| 13 | `step_create_stitched_ip` | Assembles the per-layer IP into one design | Needs `stitched_ip` |
| 14 | `step_measure_rtlsim_performance` | Simulates the stitched design to measure real throughput and latency | Runs whenever it is in `steps` — the `rtlsim_performance` output value does not gate it. Requires valid FIFO depths |
| 15 | `step_out_of_context_synthesis` | Synthesizes without a platform, for real resource and timing numbers | Needs `out_of_context_synth`, which in turn requires `stitched_ip` |
| 16 | `step_synthesize_bitfile` | Full synthesis and implementation into a bitstream | Needs `bitfile`. Also hours |

**What you control:** `fpga_part` or `board`, `synth_clk_period_ns`, and which outputs you request.
**Note:** this is the slow part — hours, not minutes.

### 6. Deployment

A driver is generated alongside the bitfile so you can run the accelerator from Python (PYNQ) or C++
(XRT, for Alveo), and packaged for copying to the target.

| # | Step | What it does | Notes |
|---|---|---|---|
| 17 | `step_make_driver` | Generates the Python or C++ driver | Needs `pynq_driver` or `cpp_driver` |
| 18 | `step_deployment_package` | Bundles bitfile and driver for copying to the target | Needs `deployment_package` |

→ [Deployment](Hardware-Build-And-Deployment)

## Controlling which steps run

### Shorter presets

You do not have to list steps by hand. Two presets cover the common cases:

* **`estimate_only_dataflow_steps`** — steps 1–9 plus `step_generate_estimate_reports`. Seconds, no
  vendor tools. This is what you iterate on while tuning.
* **`hw_codegen_dataflow_steps`** — the above plus `step_hw_codegen`, to inspect generated code
  without running synthesis.

### Steps that are not in the default list

These exist but only run if you add them to `steps` yourself:

| Step | Purpose |
|---|---|
| `step_loop_rolling` | Rolls a repeating block into a loop for [Multi-Layer Offload](Multi-Layer-Offload). **Setting `mlo: true` is not enough — the step must also be in your `steps` list**, placed after `step_create_dataflow_partition` |
| `step_passes_frontend` | An alternative frontend pass pipeline |
| `step_vivado_power_estimation` | Power analysis; requires out-of-context synthesis to have run |
| `step_hw_codegen`, `step_hw_ipgen`, `step_set_fifo_depths` | The individual parts of `step_generate_hardware`, usable separately — `hw_codegen_dataflow_steps` uses the first to stop after code generation |
| `step_insert_dwc` | Standalone DataWidthConverter insertion |

### Resuming a build

Because each step saves its output to `intermediate_models/<step_name>.onnx`, you can restart from
part-way through instead of repeating hours of work:

```yaml
start_step: step_generate_hardware
stop_step: step_create_stitched_ip
```

Both take the step names listed in the stages above. See
[Building an Accelerator](Building-an-Accelerator#iterating-quickly--restarting-flows).

## Verification runs alongside

At most of these stages the partially-compiled model can be executed and compared against your
expected outputs — in Python early on, in simulated C++ or RTL later. This is how you find out
*which* stage broke your model rather than just that the final result is wrong.
→ [Functional Verification](Functional-Verification)

## What you get out

| Output | When |
|---|---|
| `report/` | Estimates, and measurements from whichever stages ran |
| `intermediate_models/` | The model after each step — open these in Netron when debugging |
| `stitched_ip/` | The assembled IP block, for integration into your own design |
| `bitfile/`, `driver/`, `deploy/` | A programmable design and the code to drive it |

## Portability

You can build an IP block for **any** AMD-Xilinx FPGA. Automatic system integration — bitfile plus
driver plus deployment package — is provided for a limited set of boards; for anything else, take
the stitched IP and integrate it in Vivado yourself.

## See also

* [Building an Accelerator](Building-an-Accelerator) — how to actually run a build
* [Folding](Folding) and [FIFO Sizing](FIFO-Sizing) — the tuning stages
* [Functional Verification](Functional-Verification) and [Performance Measurement](Performance-Measurement)
* [Network Preparation Internals](Network-Preparation) — the same flow at transformation-pass level, for
  developers
