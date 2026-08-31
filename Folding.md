# Folding

**Folding** is how you trade FPGA resources for throughput. The parallelization parameters —
conventionally called **PE** and **SIMD** — control how much compute each layer gets, and therefore
how many clock cycles it needs per sample. Getting them right is the single most impactful decision
in a FINN+ build.

> [!NOTE]
> This page is the user guide: what the parameters mean, how to set them from your build config, and
> how to read the reports. For the compiler-side view — the analysis-pass API, stream-width
> derivation and the `SetFolding` algorithm — see [Folding Internals](Folding-Internals).

## Why folding exists

A FINN+ accelerator does not time-share one compute engine across layers. Every layer becomes its
own hardware block, and all blocks run concurrently on different samples in a pipeline:

![Dataflow architecture](img/finn-dataflow.png)

Because each layer has its own hardware, each layer's parallelism can be set independently:

![Folding](img/finn-folding.png)

**The consequence that governs everything else: in a pipeline, throughput is set by the slowest
stage.** Spending resources on any layer other than the bottleneck buys you nothing. The goal of
folding is a *balanced* pipeline — every layer taking roughly the same number of cycles per sample —
not a maximally fast one.

## PE and SIMD

For the MVAU (the dense/fully-connected and convolution compute engine), the two parameters split
the weight matrix in two directions:

![MVAU folding](img/finn-folding-mvau.png)

With `MW` input features and `MH` output features:

* **SIMD** — parallelism along the input dimension. Constraint: `MW % SIMD == 0`
* **PE** — parallelism along the output dimension. Constraint: `MH % PE == 0`

Total folding, and hence the cycle count per sample, is:

```
total folding = (MH / PE) x (MW / SIMD)
```

Both default to `1` — maximally folded, minimally parallel.

Other layer types have their own parameters: a `ConvolutionInputGenerator` has only `SIMD`, a
`LabelSelect` only `PE`, and so on. The full per-layer table is in
[Folding Constraints](Folding-Constraints).

> [!IMPORTANT]
> Folding factors **cannot be chosen freely**. Violating a divisibility constraint fails the build,
> and the achievable values are further limited by the layer's implementation style.

## Setting folding

Folding is configured through your build config. The build **requires at least one** of the two
options below.

### `target_fps` — let the compiler decide

```yaml
target_fps: 1000000
synth_clk_period_ns: 5.0
```

FINN+ converts this into a cycles-per-frame budget and raises each layer's parallelism until the
target is met, respecting the per-layer constraints. Related options:

| Option | Default | Effect |
|---|---|---|
| `mvau_wwidth_max` | `36` | Caps the per-PE weight stream width while unfolding MVAUs |
| `folding_two_pass_relaxation` | `True` | If the target proves unreachable, re-target the *achievable* rate so the pipeline is balanced against the real bottleneck rather than over-provisioned against an impossible one |

The chosen configuration is written to `<output_dir>/report/auto_folding_config.json`.

> [!TIP]
> **The recommended workflow:** run an estimates-only build with `target_fps`, take
> `auto_folding_config.json` as your starting point, and refine it by hand. The automatic algorithm
> is deliberately simple and its output can usually be improved.

### `folding_config_file` — set it yourself

```yaml
folding_config_file: folding_config.json
```

The file is keyed by node name:

```json
{
  "Defaults": {},
  "Thresholding_hls_0": {
    "PE": 1,
    "ram_style": "distributed"
  },
  "ConvolutionInputGenerator_rtl_0": {
    "SIMD": 3,
    "ram_style": "distributed"
  },
  "MVAU_hls_0": {
    "PE": 8,
    "SIMD": 3,
    "ram_style": "auto"
  }
}
```

This is not restricted to PE and SIMD. The same file sets any of: `ram_style`,
`ram_style_thresholds`, `ram_style_mask`, `resType`, `mac_resource`, `mem_mode`, `impl_style`,
`depth`, `runtime_writeable_weights`, `depth_trigger_uram`, `depth_trigger_bram`, and the attention
folding parameters `EmbFold` / `SeqFold` (the embedding- and sequence-dimension equivalents of
PE/SIMD for scaled dot-product attention).

The `"Defaults"` section is **not** a flat dict of values. Each entry is
`"attribute": [value, [op_types]]`, so a default applies only to the listed op types — or to every
node, with the literal `"all"`. A per-node entry always overrides a default:

```json
"Defaults": {
  "ram_style": ["distributed", ["Thresholding_hls"]],
  "resType": ["lut", "all"]
}
```

If both `target_fps` and `folding_config_file` are set, **the file wins** — it is applied after the
automatic step.

### When a config seems to do nothing

Node names are the keys, so they must match the model at the point the config is applied. FINN+
never fails on a name mismatch; it logs two warnings instead, and they are the first thing to check:

* `No HW configuration for nodes: ...` — nodes your file does not mention. Often harmless (DWCs and
  FIFOs, for instance).
* `Unused HW configurations: ...` — entries that matched no node. **This almost always means the
  node names in your config are stale.**

## Reading the results

An estimates-only build writes these into `<output_dir>/report/`:

| File | Contents |
|---|---|
| `estimate_layer_cycles.json` | Expected cycles per sample, per layer — find the largest number to find your bottleneck |
| `estimate_layer_resources.json` | LUT / BRAM / URAM / DSP per layer, plus a `total` entry |
| `estimate_layer_config_alternatives.json` | The same resources for each `resType` / `ram_style` alternative, for comparing options |
| `estimate_network_performance.json` | Whole-network throughput and latency estimates |
| `auto_folding_config.json` | What `target_fps` chose (only when `target_fps` is set) |

The resource file also reports `BRAM_efficiency` / `URAM_efficiency` — the storage actually needed
divided by the storage allocated. A `BRAM_efficiency` of `0.83` means a layer's weights occupy 83%
of the block RAMs it reserves. An unused memory type reports `1`, so `URAM_efficiency: 1` on a
design with no URAM is not a signal.

You can also open any intermediate model in [Netron](https://netron.app) and click a layer to see
its current `PE`/`SIMD` — the quickest way to confirm a config was applied.

## A worked example

The cybersecurity MLP with everything at `PE = SIMD = 1`: the first MVAU needs **38400 cycles** while
every later layer is far cheaper. That layer *is* the throughput of the network.

Setting `PE = 2, SIMD = 5` on it cuts its folding from `600 x 64` to `120 x 32` — a 10× reduction,
to ~3840 cycles. The bottleneck moves elsewhere and the network reaches roughly **4096 cycles** per
inference: an order of magnitude better, bought with about a **45% increase in LUTs for that one
layer**.

That ratio is the whole story. Unfolding the bottleneck is nearly free in relative terms; unfolding
anything else is waste.

## A folding change has knock-on effects

Changing PE/SIMD changes the width of the data streams between layers. Where two neighbouring layers
no longer match, FINN+ automatically inserts a **DataWidthConverter**, which is a hardware block like
any other: it costs resources and adds latency.

On a small network this is negligible. A configuration that creates mismatches at many layer
boundaries can add up, so if resources come in higher than the per-layer estimates suggested, DWCs
are a likely cause. They are inserted late in the build and therefore do **not** appear in the
estimate reports.

Changing folding also changes the FIFO depths the design needs — see [FIFO Sizing](FIFO-Sizing).

## Practical guidance

* **Iterate on estimates, not on synthesis.** An estimates-only build takes seconds; a full build
  takes hours. Explore folding on the reports and only synthesize a configuration you believe in.
* **Unfold the bottleneck, then re-measure.** After every change the bottleneck moves. Fix one layer
  at a time.
* **Balance, don't maximize.** A layer ten times faster than the slowest one costs resources and
  buys nothing.
* **Watch memory efficiency, not just totals.** Low `BRAM_efficiency` means a layer reserves block
  RAMs it barely uses — often fixed with `ram_style` rather than folding.
* **Re-size FIFOs after retuning folding.** The depths follow from the rate mismatches folding
  creates.
* **Estimates are estimates.** They rank configurations well; the authoritative numbers come from
  synthesis.

## See also

* [Folding Constraints](Folding-Constraints) — the per-layer parameter and constraint table
* [FIFO Sizing](FIFO-Sizing) — the other half of tuning a dataflow design
* [Performance Measurement](Performance-Measurement) — confirming the design hits its predicted rate
* [DataflowBuildConfig Documentation](DataflowBuildConfig-Documentation) — every option named here
* [Folding Internals](Folding-Internals) — how the compiler implements all of this
