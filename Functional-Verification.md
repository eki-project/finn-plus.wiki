<p align="center">
  <img src="img/verification.svg" alt="FINN Stack" width="650"/>
</p>

# Functional Verification

The FINN+ flow rewrites your network many times on the way to hardware. Each rewrite is supposed to
preserve behaviour, but an unsupported pattern or an overly aggressive optimization can change
results. Verification checks that the compiled model still computes what your trained model
computes.

This page is about **correctness**. For speed, see [Performance Measurement](Performance-Measurement).

> [!NOTE]
> For how execution and comparison are implemented, see
> [Simulation Internals](Simulation-Internals).

## What you provide

Two `.npy` files — an input batch and the expected output batch:

```yaml
verify_steps:
  - streamlined_python
  - folded_hls_cppsim
  - stitched_ip_rtlsim
verify_input_npy: input.npy
verify_expected_output_npy: expected_output.npy
```

Both are **batched**: the first axis is the batch dimension and every sample is checked
individually. The two files must agree on batch size. Generate them by running your trained model on
a handful of representative inputs.

## Where you can verify

Each entry in `verify_steps` inserts a check after a particular stage. Later stages are closer to
the real hardware, and much slower:

| Value | Checks the model after | Cost |
|---|---|---|
| `finn_onnx_python` | Conversion from QONNX | Seconds |
| `initial_python` | Tidy-up | Seconds |
| `streamlined_python` | Streamlining | Seconds |
| `passes_frontend` | The frontend passes (via ONNX Runtime) | Seconds |
| `folded_hls_cppsim` | Folding, using compiled C++ per layer | Minutes |
| `node_by_node_rtlsim` | IP generation, simulating each layer's RTL | Slow |
| `stitched_ip_rtlsim` | Stitching, simulating the whole design | Slowest |

> [!TIP]
> A good default is **`streamlined_python` plus `stitched_ip_rtlsim`**. The first catches the large
> majority of problems for almost no cost; the second confirms the real hardware before you commit
> to synthesis. Add the intermediate stages only when you already know something is wrong and need to
> narrow down where.

> [!IMPORTANT]
> `folded_hls_cppsim` does **not** exercise RTL layer variants — those fall back to a
> Python implementation under C++ simulation. A design that passes cppsim can still fail rtlsim if
> the problem is in an RTL layer.

## Pass and fail

A step passes only if all three of these hold, for every sample:

1. Every output element is close to expected, within `verification_atol` / `verification_rtol`
2. The **mean absolute** error is within `verification_mean_atol`
3. The **mean relative** error is within `verification_mean_rtol`

| Option | Default |
|---|---|
| `verification_atol` | `1e-3` |
| `verification_rtol` | `1e-5` |
| `verification_mean_atol` | `1e-3` |
| `verification_mean_rtol` | `1e-1` |

The mean checks exist because element-wise closeness alone is brittle — a single near-zero output
element can fail it on a model that is otherwise correct. Requiring both catches genuine divergence
without tripping on numerical noise.

Results are logged as `SUCCESS` or `FAIL` per step and per sample.

## When verification fails

**First, find out where.** Enable full context dumps:

```yaml
verify_save_full_context: true
```

Each verified step then writes
`verification_output/verify_<step>_<sample>_<SUCCESS|FAIL>.npz` containing **every intermediate
tensor**, together with per-tensor statistics in execution order. Walk the tensors in order and find
the first one that diverges from your reference — the node producing it is where the problem is.

**Then narrow down the stage.** If `streamlined_python` already fails, the problem is in export or
streamlining, not in the hardware flow — a much smaller search space. If Python passes but
`stitched_ip_rtlsim` fails, it is in the hardware path.

**For hardware-only failures**, waveforms show what the design is actually doing:

```yaml
verify_save_rtlsim_waveforms: true
```

**For failures that only appear on the board**, FINN+ can insert per-layer checksum nodes to find
where hardware and reference diverge — see
[Performance Measurement](Performance-Measurement#checksum-hooks).

### Common causes

| Symptom | Likely cause |
|---|---|
| Fails from `finn_onnx_python` onward | Export problem, or a `Quant` node above `max_multithreshold_bit_width` was left unconverted — see [Brevitas Export](Brevitas-Export#the-bit-width-limit) |
| Passes Python, fails cppsim | A layer's hardware implementation disagrees with its Python model |
| Passes cppsim, fails rtlsim | Often an RTL layer variant, which cppsim does not exercise |
| Fails only at `stitched_ip_rtlsim` | Stream widths, FIFO depths or stitching — check [FIFO Sizing](FIFO-Sizing) |
| Small mismatches everywhere | Tolerances may be genuinely too tight for your model's numerics |

## Note on partitioned steps

Verifying stages after dataflow partitioning requires `save_intermediate_models` to be enabled, since
the check needs both the parent and child graphs. FINN+ asserts this rather than failing obscurely.

## MLO

Verifying a rolled [MLO](Multi-Layer-Offload) model goes through `stitched_ip_rtlsim`. Full context
dumps are not available for it; use the per-iteration context dump described in
[Multi-Layer Offload](Multi-Layer-Offload#debugging) instead.

## See also

* [Brevitas Export](Brevitas-Export) — where a mismatch most often originates
* [Performance Measurement](Performance-Measurement) — speed rather than correctness
* [DataflowBuildConfig Documentation](DataflowBuildConfig-Documentation) — all `verify_*` options
* [Simulation Internals](Simulation-Internals) — how execution and comparison work
