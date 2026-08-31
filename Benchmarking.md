# Benchmarking

FINN+ includes a benchmarking framework for running **many builds across a parameter sweep** and
collecting their results — the tool you want when comparing folding strategies, memory styles or
backends, rather than measuring one design (for that see
[Performance Measurement](Performance-Measurement)).

It is built to run as a **SLURM job array**, with each array task taking a slice of the sweep, but
degrades gracefully to a single local process.

> [!NOTE]
> This page covers the framework itself. For how benchmarks are wired into continuous integration
> and which suites run when, see [CI Test/Benchmarking Suite](CI-Test-Benchmarking-Suite).

## Running one

```bash
finn bench --bench_config <name-or-path>
```

The argument resolves in three ways:

| Form | Resolves to |
|---|---|
| A path ending in `.yml`/`.yaml` | That file directly |
| A bare name | `ci/cfg/<name>.yml` in the repo |
| `manual` / `followup` | CI-driven paths (see below) |

Build files default to `/tmp/FINN_BENCH_DIR` unless `--finn-build-dir` is given. The command exits
with the run's exit code, so it is usable as a CI gate.

## Configuration

A benchmark config is a **JSON-style list of parameter sets** (in a `.yml` file). Every key maps to a
*list* of values, and FINN+ expands the **Cartesian product** of them — this is a grid search:

```json
[
    {
        "dut": ["mvau"],
        "idt": ["INT4", "INT2"],
        "wdt": ["INT4"],
        "mw": [64],
        "mh": [64],
        "backend": ["hls"],
        "generate_outputs": [["estimate_reports", "stitched_ip", "rtlsim_performance"]]
    }
]
```

That expands to two runs (`idt` varies, everything else is fixed). Note the nested list for
`generate_outputs`: because every value must be a list of alternatives, a parameter whose value is
*itself* a list has to be wrapped one level deeper. Forgetting this is the most common config
mistake — it silently sweeps over the individual output types instead of passing them together.

Multiple parameter sets in the same file are expanded independently and concatenated, which is how
`ci/cfg/regression_basic.yml` runs several unrelated networks in one job:

```json
[
    {"dut": ["vgg10"],   "generate_outputs": [["estimate_reports", "bitfile"]]},
    {"dut": ["mobilenetv1"], "generate_outputs": [["estimate_reports", "bitfile"]]},
    {"dut": ["cybsec"],  "generate_outputs": [["estimate_reports", "bitfile"]]}
]
```

The fully expanded list is written out as JSON so you can see exactly which runs were generated.

## Designs under test (DUTs)

`dut` is the only required parameter — without it the run aborts with `ERROR: NO DUT SPECIFIED`.
DUT definitions live in [`src/finn/benchmarking/dut/`](../blob/main/src/finn/benchmarking/dut) and
come in two flavours:

**YAML DUTs** — a declarative build description, used with the base `bench` class. For example
[`cybsec.yml`](../blob/main/src/finn/benchmarking/dut/cybsec.yml):

```yaml
model_path: models/cybsec/unsw_nb15-mlp-w2a2.onnx
# No steps defined here -> use default steps
target_fps: 1000000
mvau_wwidth_max: 80
```

**Python DUTs** — a subclass of `bench` (e.g. [`mvau.py`](../blob/main/src/finn/benchmarking/dut/mvau.py),
`synthetic_nonlinear.py`) for cases that must *generate* a model rather than load one, or otherwise
customize the flow.

Resolution is automatic: if a `bench` subclass is registered under the `dut` name it is used;
otherwise FINN+ falls back to the base class and expects a matching YAML definition. Bundled DUTs
cover BNN-PYNQ, cybersecurity, GTSRB, KWS, MobileNetV1, ResNet-18/50, VGG-10, transformers, and
synthetic MVAU microbenchmarks.

Some DUT files are not DUT definitions at all but **folding configurations** referenced by one —
[`transformer_folding.yml`](../blob/main/src/finn/benchmarking/dut/transformer_folding.yml) is a
well-commented catalogue of per-op-type attribute defaults (`ram_style`, `mem_mode`, `resType`,
`depth_trigger_uram`/`bram`, …) and is worth reading as a reference for those attributes regardless
of whether you benchmark.

## The `bench` class

[`bench_base.py`](../blob/main/src/finn/benchmarking/bench_base.py) orchestrates one build. The
lifecycle is a set of `_step_*` methods, each overridable in a subclass:

| Method | Responsibility |
|---|---|
| `_step_export_onnx` | Produce the ONNX model (generate it, or use `model_path`) |
| `_step_build_setup` | Construct the `DataflowBuildConfig` from the run's parameters |
| `_steps_full_build_flow` | Run the build; may return `"skipped"` |
| `_step_parse_builder_output` | Read `report/` back and collect metrics |
| `save_artifacts_collection` | Persist artifacts for later analysis |

A run can report `"skipped"` (e.g. an infeasible parameter combination), which is tracked separately
from a failure — the summary distinguishes ok / skipped / failed.

Parameters from the config are passed through to the `DataflowBuildConfig`, so anything in
[DataflowBuildConfig Documentation](DataflowBuildConfig-Documentation) can be swept.

## Cluster execution

Under SLURM, `finn bench` reads the environment to place itself in the sweep:

| Variable | Use |
|---|---|
| `SLURM_JOB_ID` | Marks a cluster run |
| `SLURM_ARRAY_TASK_ID` / `SLURM_ARRAY_TASK_COUNT` | Selects this task's slice of the expanded run list |
| `PATH_WORKDIR` | Working directory (often a RAM disk) |
| `CI_PROJECT_DIR`, `CI_PIPELINE_ID`, `CI_PIPELINE_NAME` | Artifact naming under `LOCAL_ARTIFACT_DIR` |

Runs are distributed across array tasks, so a 40-run sweep over a 10-task array gives each task four
builds. Without SLURM, everything runs in one process and outputs go to timestamped
`bench_output/`, `bench_save/` and `bench_work/` directories.

Console output from each run is prefixed with `RUN <id> (<dut>)`, which is what makes interleaved
output from a job array readable.

> [!NOTE]
> `bench.py` installs a workaround for an
> [onnxruntime issue on SLURM clusters](https://github.com/microsoft/onnxruntime/issues/8313) by
> forcing `inter_op_num_threads`/`intra_op_num_threads` to 1. It triggers when allocated CPU cores are
> non-contiguous. Worth knowing before you go hunting for why ORT is single-threaded here.

## CI entry points

Two config names are special and exist for the CI pipeline:

* **`manual`** — looks up `ci/cfg/$MANUAL_CFG_PATH.yml`, falling back to `$LOCAL_CFG_DIR`. Used to
  trigger an arbitrary benchmark from a pipeline variable.
* **`followup`** — reads `followup_bench_config.json` from the working directory and writes results
  to a `_followup` artifact directory. This is how a run schedules further runs derived from its own
  results.

Ready-made suites live in [`ci/cfg/`](../blob/main/ci/cfg): `regression_basic`,
`regression_extended`, `regression_transformer`, `microbenchmark_basic`, `live_fifosizing`.

## See also

* [CI Test/Benchmarking Suite](CI-Test-Benchmarking-Suite) — when each suite runs in CI
* [Performance Measurement](Performance-Measurement) — measuring a single design
* [DataflowBuildConfig Documentation](DataflowBuildConfig-Documentation) — the sweepable parameters
* [Example Models](Example-Models) — the networks the bundled DUTs build
* [Folding](Folding) — the most common thing to sweep
