# Multi-Layer Offload Internals

How loop rolling and the `FINNLoop` node are implemented. For when and how to *use* MLO, see
[Multi-Layer Offload](Multi-Layer-Offload).

MLO is also the reason the compiler has subgraph machinery at all, so this page is worth reading
even if you never build an MLO design — see [Why subgraphs are everywhere](#why-subgraphs-are-everywhere).

## Block identification

Loop rolling reads the PyTorch export metadata attached to each node:

* `pkg.torch.onnx.name_scopes` — e.g. `['', 'layers.0']`
* `pkg.torch.onnx.class_hierarchy` — e.g. `['MyModel', 'EncoderLayer']`

`loop_body_hierarchy` is matched against the name scopes. `LoopExtraction` builds a
`PytorchHierarchyNode` tree from the metadata and selects the nodes belonging to the requested
hierarchy.

Nodes carrying no metadata are patched up by copying `name_scopes`/`class_hierarchy` from a
predecessor, or failing that a successor. The code notes this selection could be more robust; it is
what makes an unexpected node occasionally land inside the body.

When the model has no metadata at all,
[`SetLoopBoundary`](../blob/main/src/finn/transformation/fpgadataflow/set_loop_boundary.py)
synthesizes it over a node or tensor range — exactly one of `node_range` / `tensor_range` must be
given. `step_loop_rolling` hardcodes the fake hierarchy as `['', 'layers.0']` for this path.

## The two transformations

Both live in
[`loop_rolling.py`](../blob/main/src/finn/transformation/fpgadataflow/loop_rolling.py) and operate on
the `onnxscript` IR rather than on `ModelWrapper` directly.

**`LoopExtraction(hierarchy_list)`** collects the matching nodes into a `SubGraphView`, serializes it
to `loop-body-template.onnx`, wraps it in a `LoopBodyTemplate`, and rewrites every occurrence of the
pattern in the main graph into a call to a shared ONNX function via `onnxscript.rewriter`.

**`LoopRolling(template)`** replaces the repeated function calls with a single `FINNLoop` node. It
raises if loop-body initializers at the same index differ in shape across instances.

`step_loop_rolling` runs both and moves `loop-body-template.onnx` into the output directory.

## The `FINNLoop` node

[`FINNLoop`](../blob/main/src/finn/custom_op/fpgadataflow/rtl/finn_loop.py) subclasses `RTLBackend`
and `HWCustomOp`, and holds the loop body as an ONNX **graph attribute**.

| Attribute | Type | Meaning |
|---|---|---|
| `body` | `g` | The loop body subgraph |
| `iteration` | `i` | Iterations per inference |
| `inputDataType` / `outputDataType` | `s` | FINN datatypes at the loop boundary |
| `iteration_context_path` | `s` | If set, dumps each iteration's execution context (cppsim only) |

It overrides `get_nodeattr`/`set_nodeattr` so that `body` round-trips as a **`ModelWrapper`** rather
than a raw `GraphProto`:

```python
node_inst = getCustomOp(finnloop_node)
loop_model = node_inst.get_nodeattr("body")   # ModelWrapper
```

## Hardware Architecture

The sections above cover how loop rolling produces a `FINNLoop` node in the compiler's IR. This
section covers what that node turns into in hardware.

Conceptually, the `FINNLoop` is a single physical copy of the body with two streams circulating
around it in parallel, one iteration at a time. A **data path** carries the actual data, and an
**index path** carries a stream index (ID) that selects which parameters the body uses on each
iteration.

![FINNLoop conceptual model](img/mlo-finnloop.svg)

On the data path, the input data is processed by the body on the first iteration, and its output
becomes the input of the next iteration. After the final iteration the result leaves as the loop
output. Between iterations the data is buffered so it can be replayed into the body; this buffering
is implemented via external memory access, either DDR or HBM.

On the index path, the stream index is essentially the iteration (or layer) counter, starting at
0. Parameter-holding operators are instantiated only once in hardware, but logically stand in for
many different operators (one per iteration). The index tells each of them which parameter set to
use, so the same compute hardware realizes a different layer on every pass, and also signals when
the last iteration has been reached and the result should be emitted. The index is held in an
on-chip FIFO that keeps it in lockstep with the data path, so the parameters selected on each pass
stay synchronized with the frame currently flowing through the body.

This behavior is realized by three kinds of hardware block, described below: the **loop
controller**, which acts as the loop shell around the body to recirculate the data and index; the
**stream-tap graph**, which distributes the index to every parameter-holding operator; and the
per-operator **parameter streaming**, which turns an index into the actual parameters.

### Loop Controller

The loop controller (`loop_control`, `finn-rtllib/mlo/loop_control.sv`) is the loop shell around
the body. It manages both the data path and the index path, and contains three sub-blocks:

* the **mux** on the input side, which chooses what data stream is fed into the body on each
  iteration — either the fresh external input (on the first iteration) or the frames recirculated
  from the previous iteration. It also emits the index that travels alongside the data.
* the **demux** on the output side, which inspects the returning index to decide where the body's
  output should go — back into the buffer for another iteration, or out of the loop when the last
  iteration has completed.
* the **intermediate frames** engine, a DMA-backed buffer in external memory that stores each
  iteration's body output and replays it as the next iteration's input, while carrying the index
  alongside in internal memory and advancing it for the next iteration.

### Stream-Tap Graph

The stream-tap graph reconstructs the parameter connectivity of the body as an AXI4-Stream
network, driven by the index. It consists of output stream-tap components, where each stream-tap
component is a three-port element that:

* forwards the incoming index stream to the next tap
* taps a copy of the index out to its own parameter operator, repeating each value `TAP_REP` times

![Stream-tap component](img/mlo-streamtap-component.svg)

`TAP_REP` accounts for how often an operator consumes the index relative to how often it changes.

The taps are wired together according to the parameter connectivity of the body, derived as an
adjacency list over the parameter-holding operators (plus the body inputs and outputs). Most
connections are point-to-point, one tap's output feeding the next tap's input. Two special cases
arise from the topology: forks and joins.

A **fork** occurs when a single source drives more than one tap, i.e. the same index stream has to
reach several parameter operators. There are two implementations:

* When the fork originates at the body input, an `axis_broadcaster` IP is instantiated. Its single
  slave stream is fanned out to one master stream per destination tap, with full AXI4-Stream
  handshaking.
* When the fork originates at an internal tap, the data (`TDATA`) is fanned out directly to every
  destination, and the AXI4-Stream handshake is rebuilt from discrete logic. A cascade of AND gates
  combines the source `TVALID` with every destination `TREADY`, so a transfer only fires once the
  source is valid and all destinations are ready. The combined signal drives the source `TREADY`
  and every destination `TVALID`.

A **join** occurs when a tap is reachable from more than one source. Since a tap only needs a
single index stream, joins are not built in hardware — instead the adjacency list is pruned so
that each tap keeps exactly one feeding edge.

Regardless of its internal topology, the stream-tap graph ingests and outputs the same index
stream. It distributes copies to the parameter operators along the way, but passes the index
through unchanged.

![Stream-tap graph](img/mlo-streamtap.svg)

### Data path

1. The external input enters the controller.
2. The mux chooses the body's input between the fresh external input and the recirculated frame
   coming back from the intermediate frames buffer.
3. The body computes one layer and emits the data to the demux.
4. The demux routes that output either back to the intermediate frames buffer if more iterations
   remain, or out on the final iteration.
5. `intermediate_frames` is the recirculation store, a circular buffer in external memory
   (DDR/HBM), accessed over an AXI4 master. Each slot holds one full feature-map frame; it writes
   the body output, then reads it back to feed the mux on the next iteration.

![Data path](img/mlo-datapath.svg)

### Index path

The index is the per-iteration layer counter. It rides in a ring parallel to the data path, where
it selects the current layer's parameters, tells the demux when to stop, and increments for the
next iteration.

1. The mux emits index `ID = 0` for a fresh external input, or the index returned by the frame
   buffer for recirculated data. It leaves the controller together with the outgoing data.
2. The stream-tap graph forwards the index to every parameter node and passes it through,
   unchanged, to its output.
3. The index returns to the demux. If `ID == N_ITERATIONS - 1` the demux routes the data to the
   output. Otherwise it forwards both the data and the index to the intermediate frames buffer.
4. `intermediate_frames` emits `ID = ID + 1` back to the mux.

![Index path](img/mlo-indexpath.svg)

### Parameter Streaming

The stream-tap delivers the index to the parameter-holding operators; the stream-tap emits the
index as many times as needed to compute a single frame (`TAP_REP`). There are three approaches to
turning that index into actual parameters, one per supported operator:

| Parameter-holding operator | Backend | Parameter streaming | Memory |
|---|---|---|---|
| **MVAU** | RTL | Fetch Weights | external |
| **Elementwise** | RTL and HLS | Memstream | internal |
| **Thresholding** | RTL | Native | internal |

All three receive the index as an AXI4-Stream, which triggers some component to stream the
parameters to the compute unit, but differ in where the parameters live and how the index selects
them:

* **Fetch Weights:** the index looks up a per-layer base address, which drives a DMA read from
  external memory. The weights are double-buffered on-chip before reaching the compute core. This
  is the only approach that keeps parameters off-chip.
* **Memstream:** all parameter sets sit consecutively in on-chip memory. The index sets the read
  pointer to the start of its section, which is then streamed out.
* **Native (RTL Thresholding):** all threshold sets are stored inside the thresholding core
  itself. The index rides as a sideband field with each activation and selects the correct
  threshold row directly.

![Parameter streaming](img/mlo-parameterstream.svg)

### Address Offset

If MLO for DDR is enabled, FINN+ generates an additional block to introduce base address offsets
to the intermediate frames buffer and the Fetch Weights components. This is required because all
of these hardware components access memory from a single contiguous region. For HBM, the
different components always read from memory address 0, so this block is not needed.

The final external memory address of a component is built from two offsets:

* a **compile-time offset**, known when the bitstream is generated. FINN+ lays out all components
  into one contiguous region and assigns each its own base offset within that region, so
  parameters and intermediate frames never overlap.
* a **runtime offset**, the physical address of the memory region, only known once the driver
  allocates the buffer at startup. It is programmed into the hardware through an AXI4-Lite
  register and added to every access.

For HBM the runtime base and compile-time offset are both zero, so only the index-scaled stride
remains.

### Complete Hardware System

Putting all of the blocks together yields the complete MLO system. The loop controller wraps the
body and recirculates the data and index. The stream-tap graph fans the index out to every
parameter-holding operator, and the per-operator parameter streaming turns each index into the
actual parameters. The data is buffered through the intermediate frames engine in external memory,
while the index ring stays in lockstep with the activations so the right parameters are selected
on every pass.

The figure below shows how these components connect in a single `FINNLoop` instance, from the
external input entering the controller, through the body and the stream-tap graph, to the final
result leaving on the last iteration. It shows a configuration with `N_ITERATIONS` of 2, meaning
every parameter-holding operator has two different parameter sets.

![Complete MLO hardware system](img/mlo-complete.svg)

> [!NOTE]
> For clarity, the diagram depicts the starting-ID generation as occurring outside the mux. In the
> actual implementation, it takes place inside the mux.

RTL sources for all of the above live in
[`finn-rtllib/mlo`](https://github.com/Xilinx/finn-rtllib/tree/main/mlo).

## `LoopBodyInputType` and `adapt_for_loop_body`

Loop-body inputs are classified as `ACTIVATION`, `CONSTANT`, `PARAMETER`, `ITERATOR`, `CONDITION` or
`UNDEFINED`. Layers that must behave differently inside a loop override

```python
def adapt_for_loop_body(self, input_types: list[LoopBodyInputType]) -> None
```

declared on [`HWCustomOp`](../blob/main/src/finn/custom_op/fpgadataflow/hwcustomop.py). The base
implementation does nothing, which is why an unsupported layer misbehaves silently rather than
erroring — a layer that needs adaptation but does not implement this is the usual cause.

## `mlo_max_iter`

Loop rolling sets `mlo_max_iter` (declared on `HWCustomOp`, default `0`) on the consumers of loop
inputs, recording the iteration count. It is the flag that distinguishes "inside a rolled loop" from
"ordinary layer":

| Consumer | Uses it for |
|---|---|
| [`insert_fifo.py`](../blob/main/src/finn/transformation/fpgadataflow/insert_fifo.py) | Treating non-primary inputs of loop-body nodes differently |
| [`create_stitched_ip.py`](../blob/main/src/finn/transformation/fpgadataflow/create_stitched_ip.py) | Deciding what to stitch |
| `hwcustomop.py` weight streaming | Sizing the per-iteration parameter set |
| `simulation_build.py` | Strips it from generated parameters |

A non-zero value means "this node runs N times per inference with different parameters".

## Why subgraphs are everywhere

A rolled model is not a flat graph — the real work lives inside a `FINNLoop`'s `body`. This is the
reason for machinery that otherwise looks unmotivated:

* `ModelWrapper.transform(..., apply_to_subgraphs=True)` and `transform_subgraphs`, with pre- or
  post-order traversal.
* `GiveUniqueNodeNamesRecursive` alongside `GiveUniqueNodeNames`. Names inside a body are prefixed
  with the enclosing node, which is why folding and FIFO config keys are hierarchical for MLO models.
* [`step_generate_hardware`](../blob/main/src/finn/builder/build_dataflow_steps.py) **calls itself
  recursively** for every `FINNLoop`: it generates code and IP for the body, stitches the body into
  its own IP with `CreateStitchedIP`, writes the result back into the `body` attribute, and only then
  processes the parent graph.

When writing a transformation that must reach loop bodies, apply it with `apply_to_subgraphs=True`;
`step_minimize_bit_width` and `step_apply_folding_config` are the reference examples.

## Simulation

[`util/mlo_sim.py`](../blob/main/src/finn/util/mlo_sim.py) provides the MLO-aware simulation helpers,
including the RTL-simulation pre-hook that `verify_mlo` installs. Verification of a rolled model goes
through `stitched_ip_rtlsim` with that hook rather than the ordinary path — and because a pre-hook is
in use, `verify_save_full_context` is skipped.

To debug divergence, set `iteration_context_path` on the `FINNLoop` node to dump the full tensor
context of every iteration under cppsim, then compare iteration `k` against a reference.

## Known gaps

* `step_generate_estimate_reports` cannot estimate network performance for MLO models and logs so.
* Layer support is limited to those exercised by
  [`test_fpgadataflow_finnloop.py`](../blob/main/tests/fpgadataflow/test_fpgadataflow_finnloop.py).
* `loop_body_range` and its metadata faking are explicitly temporary, pending a way to preserve node
  metadata through export.

## See also

* [Multi-Layer Offload](Multi-Layer-Offload) — the user-facing guide
* [Custom Operations](Custom-Operations) — `HWCustomOp`, and where `adapt_for_loop_body` fits
* [FIFO Sizing Internals](FIFO-Sizing-Internals) — recursion and `mlo_max_iter` handling
* [Simulation Internals](Simulation-Internals)
* [`finn-rtllib/mlo`](https://github.com/Xilinx/finn-rtllib/tree/main/mlo) — RTL implementation source
  for the loop controller, stream-tap graph and parameter streaming
