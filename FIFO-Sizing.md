# FIFO Sizing

Between every pair of layers in a FINN+ design sits a FIFO. Layers do not produce and consume at a
perfectly matched rate — a layer may burst, stall while weights stream, or wait on a slower
neighbour — and the FIFOs absorb that jitter.

Sizing them is a real trade-off:

* **Too small** → back-pressure propagates, the pipeline stalls, and you lose the throughput you
  already paid for in [folding](Folding).
* **Too large** → memory spent on buffering instead of compute, and on a tight device this is what
  makes a design stop fitting.

There is no cheap analytical answer, because the required depth depends on the dynamic behaviour of
the whole pipeline. FINN+ therefore *measures* it — which is why this is normally the slowest part
of a build.

> [!NOTE]
> This page is the user guide: the options, the reports, and the workflow. For the transformations
> and the simulation infrastructure behind them, see
> [FIFO Sizing Internals](FIFO-Sizing-Internals).

## The two modes

Everything hinges on `auto_fifo_depths` (default `True`).

### Automatic

```yaml
auto_fifo_depths: true
auto_fifo_strategy: distributed_sim   # or live_fifo
```

| Strategy | Value | How depths are determined |
|---|---|---|
| Distributed simulation (default) | `distributed_sim` | Every layer is simulated as a separate communicating process; depths come from observed occupancy |
| Live FIFO sizing | `live_fifo` | Depths are measured during a live execution on an FPGA |

Both are expensive. Expect this to dominate build time.

### Manual

```yaml
auto_fifo_depths: false
fifo_config_file: fifo_config.json
```

Without a `fifo_config_file` the build fails with
`auto_fifo_depths is set to False but no fifo_config_file provided`.

> [!TIP]
> **The intended workflow is to size once and reuse.** Run automatic sizing, take the resulting
> `report/fifo_sizing.json` as the basis for a `fifo_config_file`, then switch to
> `auto_fifo_depths: false` and iterate quickly on everything else.
>
> Re-run automatic sizing whenever you change folding — the required depths follow directly from the
> rate mismatches folding creates.

## Options

| Option | Default | Effect |
|---|---|---|
| `auto_fifo_depths` | `True` | Measure depths automatically, or take them from a file |
| `auto_fifo_strategy` | `distributed_sim` | Which measurement method to use |
| `fifo_config_file` | – | Depths to apply when `auto_fifo_depths` is off |
| `large_fifo_mem_style` | `auto` | Memory primitive for large FIFOs: `auto`, `block` (BRAM), `distributed` (LUTRAM), `ultra` (URAM) |
| `split_large_fifos` | `True` | Split FIFOs deeper than 256 into chained smaller ones. A single very deep FIFO often maps poorly to primitives; splitting usually improves timing and utilization |
| `functional_simulation` | `True` | Slower to prepare, much faster to run. Leave on unless you have a reason not to |
| `fifosim_save_waveform` | `False` | Save a waveform of the sizing run for debugging |

### Running the simulation across a cluster

By default the simulation runs on one host. For large models it can be distributed over a multi-node
allocation:

```yaml
auto_fifo_strategy: distributed_sim
fifosim_comm_mode: hybrid_mpi     # default: shm (single host)
```

**Under SLURM no further configuration is needed** — FINN+ detects the allocation automatically.
Outside SLURM it falls back to a single local worker. To override:

| Option | Default | Purpose |
|---|---|---|
| `fifosim_mpi_hosts` | auto-detect | `host` or `host:slots` list, e.g. `"cn0101:32,cn0103:32"` |
| `fifosim_mpi_launcher` | `mpirun` | Launcher executable |
| `fifosim_mpi_oversubscribe` | `True` | Passes `--oversubscribe`, needed because an allocation often reports fewer slots than FINN+ wants ranks |
| `fifosim_mpi_args` | `""` | Extra launcher arguments for site-specific tuning |

> [!WARNING]
> If the allocation has fewer slots than the design has layers, FINN+ warns
> *"Not enough MPI node capacity for requested simulation partitioning"* and oversubscribes. It will
> work, but slowly — request more nodes instead.

Only use `hybrid_mpi` once the model no longer simulates comfortably on one host; `shm` is faster
when it fits.

## Reading the results

Automatic sizing writes `<output_dir>/report/fifo_sizing.json`:

| Key | Meaning |
|---|---|
| `fifo_depths` | Depth per FIFO, in elements |
| `fifo_sizes` | Size per FIFO in bits, rounded up to what the hardware actually allocates |
| `impl_style` | `rtl` or `vivado`, per FIFO |
| `ram_style` | Memory primitive chosen, per FIFO |
| `total_fifo_size_kiB` | Total buffering across the design |

**`total_fifo_size_kiB` is the number to watch.** If a design fails to fit, check it before assuming
compute is at fault — FIFOs are frequently the larger consumer.

This file is also the starting point for a manual `fifo_config_file`.

The `live_fifo` strategy additionally writes `report/folding_config_before_lfs.json`, a snapshot of
your attribute settings from before sizing. That strategy temporarily rewrites node attributes
(disabling runtime-writable weights, external weight memory and dynamic mode) to make the live
measurement possible, so **keep that file** — it is the only record of your original settings.

## Troubleshooting

**Sizing takes forever.** That is expected the first time. Size once, save the result, and switch to
a `fifo_config_file`.

**The design deadlocks in simulation or on hardware.** Usually FIFO depths that were never set. A
depth of `2` is the unconfigured default; if you see it in the reports, sizing did not run or the
config did not apply.

**Resources came in far above the per-layer estimates.** FIFOs and DataWidthConverters are inserted
late in the build and are absent from the estimate reports. Check `fifo_sizing.json`.

**Nothing explains a stall.** Enable `fifosim_save_waveform` and inspect
`report/fifosim_trace.wdb`.

## See also

* [Folding](Folding) — creates the rate mismatches FIFOs absorb; re-size after changing it
* [Performance Measurement](Performance-Measurement) — needs valid FIFO depths to give meaningful numbers
* [DataflowBuildConfig Documentation](DataflowBuildConfig-Documentation) — every option above
* [FIFO Sizing Internals](FIFO-Sizing-Internals) — how the measurement actually works
