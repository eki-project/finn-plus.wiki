# Multi-Layer Offload (MLO)

A standard FINN+ design instantiates **every** layer as its own hardware block. That is what makes
the architecture fast, but it also means area grows linearly with depth. For a network built from a
repeating block — a transformer with 12 identical encoder layers, a deep ResNet stage — a fully
unrolled design might not fit.

**Multi-Layer Offload** builds *one* hardware instance of the repeating block and runs it `N` times,
feeding its output back to its input. Roughly `1/N` the resources, roughly `N×` the latency.

![MLO motivation](img/mlo-motivation.svg)

Within that one hardware copy, nodes fall into two categories. **Dynamic nodes** are
parameter-holding nodes whose parameters differ between iterations — their parameter set is
switched on every pass, while the hardware stays the same. **Static nodes** stay identical across
all iterations and simply reuse the same hardware and parameters every time. A shell around the
body selects the right parameters and feeds intermediate data back in on every iteration; see
[Multi-Layer Offload Internals](Multi-Layer-Offload-Internals#hardware-architecture) for how that
shell is built.

> [!NOTE]
> This page is the user guide: when to use MLO and how to enable it. For the loop-rolling
> transformations, the `FINNLoop` node and the subgraph machinery, see
> [Multi-Layer Offload Internals](Multi-Layer-Offload-Internals).

> [!WARNING]
> MLO is a young feature and is off by default. Read [Limitations](#limitations) before committing to
> it — in particular, network performance estimation does not work for MLO designs.

## When to use it

Use MLO when all of these hold:

* Your network contains a block that repeats identically several times.
* A fully unrolled build does not fit, or spends resources you would rather give to the bottleneck.
* You can accept the latency increase — the block now runs sequentially rather than as a pipeline.

If your model does not fit but has *no* repeating structure, MLO will not help; reduce parallelism
via [folding](Folding) instead.

## Enabling it

Two things are required, and missing either one silently produces an ordinary unrolled build.

**1. Set the options:**

```yaml
mlo: true
loop_body_hierarchy: [["", "layers.0"]]
```

| Option | Meaning |
|---|---|
| `mlo` | Master switch. When `false` (default), the loop-rolling step does nothing |
| `loop_body_hierarchy` | The PyTorch module hierarchy identifying the repeating block |
| `loop_body_range` | `(start_node, end_node)` — fallback when the model carries no PyTorch metadata |

**2. Add the step to your `steps` list.**

> [!IMPORTANT]
> `step_loop_rolling` is **not part of the default step list**. Setting `mlo: true` on its own has no
> effect, because the step that reads it never runs. You must specify `steps` explicitly and place
> `step_loop_rolling` after `step_create_dataflow_partition`:

```yaml
steps:
  - step_qonnx_to_finn
  - step_tidy_up
  - step_streamline
  - step_convert_to_hw
  - step_create_dataflow_partition
  - step_loop_rolling          # <- here
  - step_target_fps_parallelization
  - step_apply_folding_config
  - step_minimize_bit_width
  - step_generate_estimate_reports
  - step_generate_hardware
  - step_create_stitched_ip
```

If loop rolling ran, the log shows *"Running Loop Rolling on … hierarchy"* and
`loop-body-template.onnx` appears in your output directory. If you see *"MLO not selected, skipping
step_loop_rolling"*, `mlo` is not set; if you see neither, the step is not in your list.

## Identifying the repeating block

This is the part that most often needs attention.

FINN+ does **not** find the repetition by comparing subgraphs structurally. It reads the **PyTorch
module metadata** that `torch.onnx.export` attaches to each node — name scopes such as
`['', 'layers.0']`. `loop_body_hierarchy` is matched against those scopes, and FINN+ then finds every
other instance of the same structure (`layers.1`, `layers.2`, …) by pattern matching.

So `[["", "layers.0"]]` means: *the subgraph belonging to the `layers.0` submodule of the top-level
module.*

Two practical consequences:

1. **Your ONNX export must preserve module metadata.** If it does not, there is nothing to match on.
   Keep this in mind when choosing exporter settings — see [Brevitas Export](Brevitas-Export).
2. **Nodes missing metadata inherit it from a neighbour.** This makes small export gaps survivable,
   but can also pull an unexpected node into the loop body.

To check what FINN+ decided, open **`loop-body-template.onnx`** — written into your output directory
— in [Netron](https://netron.app). It is the clearest statement of what the compiler thinks your
repeating block is, and the first thing to inspect when a build behaves oddly.

### If your model has no metadata

`loop_body_range` lets you name the first and last node of the block by hand, and FINN+ synthesizes
the metadata that loop rolling expects.

This is explicitly a stopgap, expected to be replaced once node metadata can be preserved properly.
Prefer fixing the export if you can.

## What changes elsewhere in the flow

* **Folding still applies** inside the loop body, but body node names are prefixed with the enclosing
  loop node — so folding and FIFO config keys become hierarchical. If a config seems to have no
  effect on an MLO model, check the names against an intermediate model.
* **FIFO sizing runs per loop body** as well as for the parent graph.
* **Verification** goes through stitched-IP RTL simulation.

## Limitations

* **No network performance estimation.** The build logs *"Model contains MLO, currently network
  performance can't be estimated for this"* and skips `estimate_network_performance.json`. Per-layer
  cycle and resource estimates still work.
* **Not every layer type is supported inside a loop body**, and an unsupported layer misbehaves
  silently rather than erroring. Coverage is limited to the parameter-holding operators for which
  hardware knows how to switch parameters on every iteration:

  | Parameter-holding operator | Backend | Parameter streaming | Parameter memory |
  |---|---|---|---|
  | `MVAU` | RTL | Fetch Weights | external (DDR/HBM) |
  | `ElementwiseAdd` / `ElementwiseMul` | RTL and HLS | Memstream | internal |
  | `Thresholding` | RTL | Native | internal |

  See [Parameter streaming](Multi-Layer-Offload-Internals#parameter-streaming) for what these three
  streaming approaches mean in hardware.
* **All repetitions must be structurally identical.** The build fails if loop-body parameters at the
  same position differ in shape between instances. Only the parameter *values* may differ.

## Debugging

If results diverge from your reference, the loop body can dump the full tensor context of every
iteration under C++ simulation, letting you find the first iteration that goes wrong. See
[Multi-Layer Offload Internals](Multi-Layer-Offload-Internals#simulation).

## See also

* [Folding](Folding) — still applies inside the loop body
* [FIFO Sizing](FIFO-Sizing) — runs per loop body
* [Brevitas Export](Brevitas-Export) — preserving the metadata MLO depends on
* [DataflowBuildConfig Documentation](DataflowBuildConfig-Documentation)
* [Multi-Layer Offload Internals](Multi-Layer-Offload-Internals)
