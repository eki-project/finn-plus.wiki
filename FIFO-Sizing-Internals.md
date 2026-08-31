# FIFO Sizing Internals

How FINN+ determines FIFO depths. For the options and workflow, see [FIFO Sizing](FIFO-Sizing).

## Where it happens

[`step_set_fifo_depths`](../blob/main/src/finn/builder/build_dataflow_steps.py), called from
`step_generate_hardware` after IP generation. It is a registered step but is **not** in the default
step list under its own name — it is reached through `step_generate_hardware`, which also recurses
into [MLO](Multi-Layer-Offload-Internals) loop bodies.

The step does more than size FIFOs:

1. Inserts DataWidthConverters (`InsertDWC`) and FIFOs (`InsertFIFO`) — together, which is why
   neither appears in the earlier estimate reports.
2. Determines depths, by one of two strategies.
3. Writes `report/fifo_sizing.json`.
4. Optionally splits large FIFOs (`SplitLargeFIFOs`, `max_qsrl_depth=256`).
5. Re-runs `step_hw_codegen` and `step_hw_ipgen` so the newly inserted nodes get IP built.

## Distributed simulation (`distributed_sim`)

The default strategy, built from three transformations:

| Transformation | Module | Role |
|---|---|---|
| `BuildSimulation` | [`simulation_build.py`](../blob/main/src/finn/transformation/fpgadataflow/simulation_build.py) | Compiles a simulation backend per node; honours `functional_simulation` |
| `RunLayerParallelSimulation` | [`simulation_connected.py`](../blob/main/src/finn/transformation/fpgadataflow/simulation_connected.py) | Runs each layer as its own process over real channels, observing occupancy |
| `ApplySimulatedFIFOSizes` | [`set_fifo_depths.py`](../blob/main/src/finn/transformation/fpgadataflow/set_fifo_depths.py) | Writes discovered depths back onto the model |

Sizing is a **search**, not a single measurement. `RunLayerParallelSimulation` minimizes depths in an
order given by `MinimizationOrder`:

| Order | Notes |
|---|---|
| `NODE_ORDER`, `REVERSE_NODE_ORDER` | Topological, forwards or backwards |
| `LARGEST_BITWIDTH_DIFF_FIRST`, `SMALLEST_BITWIDTH_DIFF_FIRST` | Prioritize by stream-width mismatch |
| `AFTER_THRESHOLDS_FIRST`, `AFTER_DWC_FIRST` | Model-aware heuristics |
| `REUSE_PREVIOUS_ORDER` | Reuse a previous run's knowledge; works when the model changed only slightly |

### Communication backends

`SimulationCommMode` in `simulation_build.py` selects how simulated layers communicate:

* `SHM` — all streams via local shared memory.
* `HYBRID_MPI` — intra-node streams stay on shared memory, cross-node streams use MPI.

There is a deliberate duplicate of this enum, `FifosimCommMode`, in `build_dataflow_config.py`. The
docstring explains why: `simulation_build` transitively imports `finn.xsi`, which runs
Vivado-availability checks, and `build_dataflow_config` must stay importable without Vivado for
config validation and docs generation. The two are value-compatible; keep them in sync.

### MPI rank assignment

`distribute_mpi_ranks(model)` computes and caches rank/worker/host maps in the model's metadata. The
step calls it **before** `BuildSimulation` when `hybrid_mpi` is requested, and this ordering is
load-bearing:

> Without this, all channels default to SHM and cross-node links can deadlock/time out in multi-node
> runs.

Host discovery order: explicit `fifosim_mpi_hosts` → `SLURM_JOB_NODELIST` / `SLURM_NODELIST` →
`localhost`. The resolved list is written back to the model as `sim_mpi_hosts` in `host:slots` form
so the launcher's `-H` flag matches the assignment that `simulation_build` and
`simulation_connected` computed.

If `len(sim_nodes) > len(hosts) * local_cores`, the step warns and relies on oversubscription.

## Live FIFO sizing (`live_fifo`)

Measures on real hardware instead of in simulation. Because the design has to actually run, the step
first rewrites attributes that would prevent it:

* `runtime_writeable_weights` → `0` (and `ram_style: ultra` → `block`)
* `mem_mode: external` → `internal_decoupled`
* `dynamic_mode` → `0`

The pre-modification configuration is dumped to `report/folding_config_before_lfs.json` and recorded
in the model metadata as `folding_config_before_lfs`, because this rewriting is otherwise
irreversible from the user's point of view.

FIFOs are then forced to the RTL backend with `impl_style = "virtual"` and given a `fifo_id` derived
from the node name — the ID cannot be inferred at IP instantiation time, since nodes get wrapped in
StreamingDataflowPartitions.

## Manual application

With `auto_fifo_depths=False` the step inserts DWCs and FIFOs with `create_shallow_fifos=True` — so
every FIFO exists and is addressable by name — specializes them, and applies the file with
`ApplyFIFODepthsFromFile`.

## Report generation

Depths are read back from every `StreamingFIFO_rtl` node. The reported size is:

```python
instream_width * ceil(depth / 32) * 32
```

rounded up to a multiple of 32 to reflect actual hardware allocation rather than the nominal depth.
The report is written **before** `SplitLargeFIFOs` runs, so it describes logical FIFOs rather than
the post-split chain.

## MLO interaction

`insert_fifo.py` checks `mlo_max_iter` when deciding how to treat inputs of nodes inside a rolled
loop body. Because `step_generate_hardware` recurses, sizing happens per loop body as well as for
the parent graph, with the `parent_node` prefix keeping node names unambiguous across levels. See
[Multi-Layer Offload Internals](Multi-Layer-Offload-Internals).

## See also

* [FIFO Sizing](FIFO-Sizing) — the user-facing guide
* [Folding Internals](Folding-Internals) — stream widths, which determine where DWCs go
* [Simulation Internals](Simulation-Internals) — the simulation infrastructure shared with verification
* [Multi-Layer Offload Internals](Multi-Layer-Offload-Internals)
