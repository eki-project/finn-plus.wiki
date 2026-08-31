# Hardware Build Internals

![image](img/finn-hw-build.png)

The transformation-level view of how a model of HLS/RTL layers becomes a bitfile. For the user-facing
view — what to configure and what you get — see [Deployment](Hardware-Build-And-Deployment).

A model where all layers have been specialized can be built into a bitfile and driver targeting Zynq
or Alveo, or into a Vivado IP Integrator design with AXI-Stream in/out interfaces for integration
into a larger system on any AMD-Xilinx FPGA.

## Stages

1. DMA and DWC node insertion
2. Partitioning for floorplanning
3. FIFO insertion and IP generation
4. Vivado/Vitis project generation and synthesis
5. Driver generation

In the build flow these are reached through `step_generate_hardware`, which also recurses into
[MLO](Multi-Layer-Offload-Internals) loop bodies before processing the parent graph.

## DMA and DWC node insertion

FINN+ inserts hardware-oriented ONNX nodes: DMA engines for moving data between DRAM and the
accelerator, and data width converters wherever two neighbouring layers disagree on stream width.

Performed by
[`InsertIODMA`](../blob/main/src/finn/transformation/fpgadataflow/insert_iodma.py) and
[`InsertDWC`](../blob/main/src/finn/transformation/fpgadataflow/insert_dwc.py).

Where stream widths come from is covered in [Folding Internals](Folding-Internals#folded-shapes-and-stream-widths).

## Partitioning for floorplanning

The graph is partitioned into several `StreamingDataflowPartition` nodes. This exists to facilitate
floorplanning and does not alter model behaviour. Each DMA node goes into its own partition; without
explicit partition attributes, all regular nodes become a single partition.

Performed by
[`Floorplan`](../blob/main/src/finn/transformation/fpgadataflow/floorplan.py) and
[`CreateDataflowPartition`](../blob/main/src/finn/transformation/fpgadataflow/create_dataflow_partition.py).

> [!TIP]
> For Vitis, each partition is compiled as a separate kernel and linked afterwards. For Zynq, each
> partition becomes an IP block.

The relevant node attributes — `slr`, `partition_id`, `device_id`, `mem_port` — are declared on
[`HWCustomOp`](../blob/main/src/finn/custom_op/fpgadataflow/hwcustomop.py). `floorplan_params` is the
[analysis pass](Analysis-Passes) that reads them back.

## FIFO insertion and IP generation

FINN+ descends into each partition and inserts FIFO nodes between streaming nodes with depths taken
from node attributes, using
[`InsertFIFO`](../blob/main/src/finn/transformation/fpgadataflow/insert_fifo.py). How those depths
are determined is [FIFO Sizing Internals](FIFO-Sizing-Internals).

IP blocks are then created per partition:

* **HLS layers** — `PrepareIP` generates the C++, `HLSSynthIP` runs Vitis HLS to produce an IP block.
* **RTL layers** — `PrepareIP` fills the RTL wrapper templates and collects the module's files.

The per-partition blocks are assembled in Vivado IPI by
[`CreateStitchedIP`](../blob/main/src/finn/transformation/fpgadataflow/create_stitched_ip.py).

## Project generation and synthesis

`MakeZYNQProject` for Zynq, `VitisLink` for Alveo, followed by synthesis to a bitfile.

`step_out_of_context_synthesis` offers OOC synthesis for resource and timing numbers without a full
platform build; `step_vivado_power_estimation` builds on it — see
[Performance Measurement](Performance-Measurement#power).

## Driver generation

[`MakePYNQDriver`](finn.transformation#makepynqdriver-objects) generates the Python driver: it
packs/unpacks tensors into the accelerator's expected layout and uses PYNQ APIs for data movement.

[`MakeCPPDriver`](finn.transformation#makecppdriver-objects) generates the C++/XRT driver for
high-performance Alveo use.

When `enable_instrumentation` is set, `step_create_stitched_ip` additionally inserts a TLastMarker
(required for framing) and `step_make_driver` emits a `FINNDMAInstrumentationOverlay` instead of the
standard driver. Instrumentation raises `FINNUserError` on the Alveo/Vitis path.

## See also

* [Deployment](Hardware-Build-And-Deployment) — the user-facing view
* [Network Preparation Internals](Network-Preparation) — the stages before this one
* [FIFO Sizing Internals](FIFO-Sizing-Internals)
* [Multi-Layer Offload Internals](Multi-Layer-Offload-Internals) — recursion into loop bodies
* [Implementation Details](Internals)
