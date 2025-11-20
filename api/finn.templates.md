This page contains the complete API reference for all modules in the `finn.templates` package.

## Table of Contents

- [finn.templates](#finntemplates)
- [finn.templates.python\_driver.driver\_base](#finntemplatespython_driverdriver_base)

---

## finn.templates

Templates module initialization.

<a id="finn.templates.get_templates_folder"></a>

#### get\_templates\_folder

```python
def get_templates_folder() -> Path
```

Return the Path to the finn/templates/ folder.

<a id="finn.templates.python_driver.driver_fifosizing"></a>

---

## finn.templates.python\_driver.driver\_base

<a id="finn.templates.python_driver.driver_base.FINNExampleOverlay"></a>

## FINNExampleOverlay Objects

```python
class FINNExampleOverlay(Overlay)
```

<a id="finn.templates.python_driver.driver_base.FINNExampleOverlay.__init__"></a>

#### \_\_init\_\_

```python
def __init__(bitfile_name,
             platform,
             io_shape_dict,
             batch_size=1,
             fclk_mhz=100.0,
             device=None,
             download=True,
             runtime_weight_dir="runtime_weights/")
```

Initialize the FINN accelerator.

Parameters
----------
bitfile_name: str
    Path to accelerator .bit/.xclbin file
platform: str
    FINN platform type, either "alveo" or "zynq-iodma"
io_shape_dict: dict
    Dictionary with particulars of the generated accelerator
batch_size: int
    Maximum batch size in driver (hardware batchsize is always 1)
fclk_mhz: float
    Override the clock frequency, only possible for Zynq.
device: pynq.Device
    Which PYNQ device to use, None for default.
download: bool
    Whether to flash the bitstream.
runtime_weight_dir: str
    Path to runtime weights folder.

<a id="finn.templates.python_driver.driver_base.FINNExampleOverlay.load_external_weights"></a>

#### load\_external\_weights

```python
def load_external_weights()
```

Load any existing external (DRAM) weights from the specified dir into the
appropriate layer of the accelerator. Note that this must be enabled
during the accelerator build process. The weights directory
is specified as the class member ``runtime_weight_dir``. External (DRAM)
weights are one .npy file per layer.

<a id="finn.templates.python_driver.driver_base.FINNExampleOverlay.load_runtime_weights"></a>

#### load\_runtime\_weights

```python
def load_runtime_weights(flush_accel=True, verify=True)
```

Load any existing runtime-writable weights from the specified dir into the
appropriate layer of the accelerator. Note that this must be enabled
during the accelerator build process. The runtime weights directory
is specified as the class member ``runtime_weight_dir``. Runtime-writable
weights are provided as one .dat file per layer.

Parameters
----------
flush_accel: bool
    Run the accelerator with dummy input after weights are written to
    flush any stale weight data in the weight streamer FIFOs.
verify: bool
    Whether the written weights will be re-read and verified.

<a id="finn.templates.python_driver.driver_base.FINNExampleOverlay.fold_input"></a>

#### fold\_input

```python
def fold_input(ibuf_normal, ind=0)
```

Reshapes input in desired shape.
Gets input data (ibuf_normal), checks if data is in expected normal shape.
Returns folded input.

<a id="finn.templates.python_driver.driver_base.FINNExampleOverlay.pack_input"></a>

#### pack\_input

```python
def pack_input(ibuf_folded, ind=0)
```

Packs folded input and reverses both SIMD dim and endianness.
Gets input data in folded shape and returns packed input data.

<a id="finn.templates.python_driver.driver_base.FINNExampleOverlay.unpack_output"></a>

#### unpack\_output

```python
def unpack_output(obuf_packed, ind=0)
```

Unpacks the packed output buffer from accelerator.
Gets packed output and returns output data in folded shape.

<a id="finn.templates.python_driver.driver_base.FINNExampleOverlay.unfold_output"></a>

#### unfold\_output

```python
def unfold_output(obuf_folded, ind=0)
```

Unfolds output data to normal shape.
Gets folded output data and returns output data in normal shape.

<a id="finn.templates.python_driver.driver_base.FINNExampleOverlay.copy_input_data_to_device"></a>

#### copy\_input\_data\_to\_device

```python
def copy_input_data_to_device(data, ind=0)
```

Copies given input data to PYNQ buffer.

<a id="finn.templates.python_driver.driver_base.FINNExampleOverlay.copy_output_data_from_device"></a>

#### copy\_output\_data\_from\_device

```python
def copy_output_data_from_device(data, ind=0)
```

Copies PYNQ output buffer from device.

<a id="finn.templates.python_driver.driver_base.FINNExampleOverlay.execute_on_buffers"></a>

#### execute\_on\_buffers

```python
def execute_on_buffers(asynch=False, batch_size=None)
```

Executes accelerator by setting up the DMA(s) on pre-allocated buffers.
Blocking behavior depends on the asynch parameter:
* ``asynch=True`` will block until all transfers are complete.
* ``asynch=False`` won't block, use ``wait_until_finished()`` to check
   completion

The optional batch_size parameter can be used to execute on a smaller
batch than the initialized ``self.batch_size``.

<a id="finn.templates.python_driver.driver_base.FINNExampleOverlay.wait_until_finished"></a>

#### wait\_until\_finished

```python
def wait_until_finished()
```

Block until all output DMAs have finished writing.

<a id="finn.templates.python_driver.driver_base.FINNExampleOverlay.execute"></a>

#### execute

```python
def execute(input_npy)
```

Given a single or a list of input numpy array, first perform necessary
packing and copying to device buffers, execute on accelerator, then unpack
output and return output numpy array from accelerator.

<a id="finn.templates.python_driver.driver_base.FINNExampleOverlay.throughput_test"></a>

#### throughput\_test

```python
def throughput_test()
```

Run accelerator with empty inputs to measure throughput and other metrics.
Returns dictionary with various metrics.

<a id="finn.templates.python_driver.driver_instrumentation"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*