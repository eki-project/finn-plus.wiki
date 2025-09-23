# 📦 finn.transformation.fpgadataflow.set\_fifo\_depths

---

<a id="finn.transformation.fpgadataflow.set_fifo_depths.RemoveShallowFIFOs"></a>

## RemoveShallowFIFOs Objects

```python
class RemoveShallowFIFOs(Transformation)
```

Remove zero-depth FIFOs The threshold used to be 2 instead of 0, but
with increasing number of FINN RTL components 2-depth FIFOs are still
important for decoupling..

<a id="finn.transformation.fpgadataflow.set_fifo_depths.CapConvolutionFIFODepths"></a>

## CapConvolutionFIFODepths Objects

```python
class CapConvolutionFIFODepths(Transformation)
```

Make the size of FIFOs for convolution layers smaller where possible.

Will be automatically called from InsertAndSetFIFODepths if the appropriate
constructor flag is set.

Constructor arguments:

**Arguments**:

- `max_qsrl_depth`: FIFOs deeper than this will use Vivado IP
instead of Verilog FIFOs (Q_srl.v)

Assumed input graph properties:

- all nodes are fpgadataflow nodes
- FIFOs inserted with InsertAndSetFIFODepths

Output:

- graph with smaller-depth FIFOs for convolutions

Background:
The simulation-based rtlsim_exec tends to overestimate the required depth
of FIFOs between the ConvolutionInputGenerator (here called SWG) and the
MatrixVectorActivation (here called MVAU). As the SWG has an internal buffer of 1
image row, we use this as a rule of thumb to set FIFO depth to be no larger
than 1 row.

<a id="finn.transformation.fpgadataflow.set_fifo_depths.xsi_fifosim"></a>

#### xsi\_fifosim

```python
def xsi_fifosim(model, n_inferences, max_iters=None, throttle_cycles=0)
```

Create a XSI model of stitched IP and use a simple C++
driver to drive the input stream. Useful for FIFO sizing, latency
and throughput measurement. If max_iters is None, use the default
liveness threshold instead. throttle_cycles can be used for throttling
the input stream every time a frame is finished.

<a id="finn.transformation.fpgadataflow.set_fifo_depths.InsertAndSetFIFODepths"></a>

## InsertAndSetFIFODepths Objects

```python
class InsertAndSetFIFODepths(Transformation)
```

Insert appropriate-depth StreamingFIFOs through RTLSim that preserve

throughput in the created accelerator.

Constructor arguments:

**Arguments**:

- `clk_ns`: clock period (used for IP preparation)
- `max_qsrl_depth`: FIFOs deeper than this will use Vivado IP
instead of Verilog FIFOs (Q_srl.v)
- `max_depth`: how deep the "max"-sized FIFOs initially inserted
will be. If set to None, use the tensor size as the depth
- `swg_exception`: call CapConvolutionFIFODepths to make convolution FIFOs
smaller where appropriate
- `vivado_ram_style`: the StreamingFIFO.ram_style attribute to be used
for large FIFOs implemented by Vivado afterwards
- `fifosim_input_throttle`: use input throttling based on dataflow analysis
while doing simulation-based FIFO sizing

Assumed input graph properties:

- all nodes are fpgadataflow nodes
- no FIFOs inserted,
- (inFIFODepths/outFIFODepths attrs will be ignored)

Output:

- graph with appropriate-depth FIFOs inserted

Background:
Even with all FINN HLS fpgadatflow layers appropriately parallelized, it is
necessary to insert FIFOs between them to prevent stalls due to bursty
behavior. The sizes of those FIFOs are hard to predict analytically, so
we do the following:

- insert deep (=tensor size) FIFOs between all fpgadataflow nodes
- create stitched design
- run through rtlsim with stream of multiple random input images (to fill pipeline)
- keep track of observed maximum occupancy for each FIFO during rtlsim
- when sim finished, update each FIFO depth to maximum observed occupancy
  and set inFIFODepths/outFIFODepths attrs to that depth as well

<a id="finn.transformation.fpgadataflow.set_fifo_depths.get_fifo_split_configs"></a>

#### get\_fifo\_split\_configs

```python
def get_fifo_split_configs(depth, max_qsrl_depth=256, max_vivado_depth=32768)
```

Break non-power-of-2 sized FIFO depths into several ones

<a id="finn.transformation.fpgadataflow.set_fifo_depths.SplitLargeFIFOs"></a>

## SplitLargeFIFOs Objects

```python
class SplitLargeFIFOs(Transformation)
```

Split large FIFOs before implementation, for two reasons:

- impl_style="vivado" supports a max depth of 32k. Any larger
  FIFOs must be implemented as a sequence of smaller FIFOs.
- impl_style="vivado" requires power-of-two depths, which is
  normally handled by rounding up to the nearest power-of-two.
  So a FIFO of size 8196 normally gets rounded-up to a depth of
  16384 and wastes a lot of resources. Here, instead, we split
  this up into two FIFOs of depth 8192 + 4.

<a id="finn.transformation.fpgadataflow.instrumentation"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*