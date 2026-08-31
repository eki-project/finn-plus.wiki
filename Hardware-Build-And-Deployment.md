# Deployment

Getting a compiled design onto hardware and running it.

> [!NOTE]
> For how the bitfile is actually produced — the transformations, partitioning and IP stitching —
> see [Hardware Build Internals](Hardware-Build-Internals).

## Choosing a target

You can generate an IP block for **any** AMD-Xilinx FPGA. Full automatic system integration —
bitfile, driver and deployment package — is available for a limited set of supported boards.

```yaml
board: Pynq-Z1          # supported board: full automatic integration
# or
fpga_part: xc7z020clg400-1   # any part: IP block, integrate it yourself
```

If your device is not a supported board, request the stitched IP output and integrate it in Vivado
as part of your own design. It exposes AXI-Stream input and output interfaces.

## Choosing what to generate

`generate_outputs` decides which **output products** a build produces. It is a list of strings, and
each one enables the step that produces it:

| Output | Produces | In `<output_dir>/` | Cost |
|---|---|---|---|
| `estimate_reports` | Predicted cycles and resources | `report/estimate_*.json` | Seconds |
| `stitched_ip` | The assembled IP block | `stitched_ip/` | Minutes–hours |
| `out_of_context_synth` | Real resource and timing numbers | `report/ooc_synth_and_timing.json` | Hours |
| `bitfile` | A programmable bitstream | `bitfile/` | Hours |
| `pynq_driver` | Python driver for the design | `driver/` | Fast |
| `cpp_driver` | C++/XRT driver | `driver/` | Fast |
| `deployment_package` | Bitfile and driver bundled for the target | `deploy/` | Fast |
| `rtlsim_performance` | *(see the note below)* | `report/rtlsim_performance.json` | Hours |

> [!IMPORTANT]
> **The default is all eight outputs.** This is deliberate — it saves users from wondering why a
> report was not produced — but it means a build with no `generate_outputs` set runs all the way
> through synthesis to a bitfile, which takes hours and requires the full Xilinx toolchain. Set the
> field explicitly whenever you want less than that.

### Dependencies between outputs

Some outputs need others. FINN+ checks this **when your config is loaded** — before any step runs —
and raises `FINNConfigurationError` naming the missing output, rather than failing part-way through a
build that may already have run for hours.

| Output | Requires |
|---|---|
| `out_of_context_synth` | `stitched_ip` |
| `deployment_package` | `bitfile` **and** a driver (`pynq_driver` or `cpp_driver`) |

`bitfile` does **not** require `stitched_ip` — the board flows build from the partitioned model
directly.

The same check also covers a custom `steps` list (see
[How a Build Works](End-to-End-Flow#controlling-which-steps-run)): if you trim `steps` down and the
result no longer includes the step that produces a requested output, that is also a
`FINNConfigurationError` at load time — not a silently missing report or a confusing failure in a
later step that assumed the output existed. This only applies when `steps` is set explicitly; the
default step list always covers every output.

> [!NOTE]
> `rtlsim_performance` is currently a **no-op**: the value exists and is in the default list, but
> nothing in the compiler reads it. Whether performance is measured depends only on whether
> `step_measure_rtlsim_performance` is in your `steps` list — it is in the default step list, so the
> measurement runs regardless of what `generate_outputs` says. See
> [Performance Measurement](Performance-Measurement#rtl-simulation).

### Common combinations

```yaml
# Tuning: fast, no vendor tools
generate_outputs: [estimate_reports]
```

```yaml
# IP block for integration into your own Vivado design
generate_outputs: [estimate_reports, stitched_ip]
```

```yaml
# Full build for a supported board
generate_outputs:
  - estimate_reports
  - bitfile
  - pynq_driver
  - deployment_package
```

Note that limiting `generate_outputs` skips the *work*, but the corresponding steps still appear in
the log announcing that they are skipped. To shorten the step list itself, use `steps` — see
[How a Build Works](End-to-End-Flow#controlling-which-steps-run).

## The drivers

**Python (PYNQ)** — the default for Zynq boards and rapid prototyping. It handles the packing and
layout conversion between ordinary NumPy arrays and the accelerator's internal format, so you work
with normal tensors:

```python
from driver import FINNExampleOverlay

accel = FINNExampleOverlay(bitfile_name="resizer.bit", platform="zynq-iodma", io_shape_dict=io_shape_dict)
output = accel.execute(input_array)
```

**C++ (XRT)** — for high-performance Alveo deployment, where Python driver overhead would dominate.
Select it with `cpp_driver` in `generate_outputs`; `cpp_driver_version` pins a specific version if
you need reproducibility.

> [!TIP]
> The driver does the data layout conversion for you. Doing it by hand is fiddly — the "word size" of
> a FINN+ accelerator depends on the parallelism of the first and last layers, not on any standard
> endianness. See the [FAQ](Frequently-Asked-Questions) if you must.

## Deploying

The deployment package contains the bitfile and driver files. Copy it to the board and run the driver
there.

Once running, `run_throughput_test()` measures achieved throughput, latency and DRAM bandwidth — see
[Performance Measurement](Performance-Measurement#on-hardware).

## Runtime-writable weights

Layers configured with `runtime_writeable_weights` expose their parameters over AXI-Lite, so weights
can be reloaded without rebuilding the bitfile. The driver loads them from a weights directory at
startup. Set it per layer in your [folding config](Folding#folding_config_file--set-it-yourself).

Note that some optimizations are disabled for runtime-writable layers, and live FIFO sizing turns the
flag off entirely while measuring — see [FIFO Sizing](FIFO-Sizing#reading-the-results).

## See also

* [Building an Accelerator](Building-an-Accelerator) — running the build
* [Performance Measurement](Performance-Measurement) — measuring on hardware
* [Example Models](Example-Models) — designs known to build and deploy
* [DataflowBuildConfig Documentation](DataflowBuildConfig-Documentation) — `board`, `fpga_part`, `generate_outputs`
* [Hardware Build Internals](Hardware-Build-Internals) — how the bitfile is produced
