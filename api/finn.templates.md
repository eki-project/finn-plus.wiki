This page contains the complete API reference for all modules in the `finn.templates` package.

## Table of Contents

- [finn.templates](#finntemplates)
- [finn.templates.python\_driver.driver](#finntemplatespython_driverdriver)
- [finn.templates.validate.cifar.validate](#finntemplatesvalidatecifarvalidate)
- [finn.templates.validate.imagenet.validate](#finntemplatesvalidateimagenetvalidate)
- [finn.templates.validate.mnist.validate](#finntemplatesvalidatemnistvalidate)
- [finn.templates.validate.radioml.validate](#finntemplatesvalidateradiomlvalidate)
- [finn.templates.validate.run\_validate](#finntemplatesvalidaterun_validate)
- [finn.templates.validate.unswnb15.validate](#finntemplatesvalidateunswnb15validate)

---

## finn.templates

Templates module initialization.

<a id="finn.templates.get_templates_folder"></a>

#### get\_templates\_folder

```python
def get_templates_folder() -> Path
```

Return the Path to the finn/templates/ folder.

<a id="finn.templates.python_driver.driver"></a>

---

## finn.templates.python\_driver.driver

FINN driver for PYNQ.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay"></a>

## FINNDMAOverlay Objects

```python
class FINNDMAOverlay(Overlay)
```

FINN overlay for DMA.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.__init__"></a>

#### \_\_init\_\_

```python
def __init__(bitfile_name,
             platform,
             io_shape_dict,
             batch_size=1,
             fclk_mhz=100.0,
             device=None,
             download=True,
             runtime_weight_dir="runtime_weights/",
             validation_dataset=None,
             **kwargs)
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

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.load_external_weights"></a>

#### load\_external\_weights

```python
def load_external_weights()
```

Load any existing external (DRAM) weights from the specified dir into the
appropriate layer of the accelerator. Note that this must be enabled
during the accelerator build process. The weights directory
is specified as the class member ``runtime_weight_dir``. External (DRAM)
weights are one .npy file per layer.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.load_runtime_weights"></a>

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

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.idt"></a>

#### idt

```python
def idt(ind=0)
```

Get input data type for specified index.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.odt"></a>

#### odt

```python
def odt(ind=0)
```

Get output data type for specified index.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.ishape_normal"></a>

#### ishape\_normal

```python
def ishape_normal(ind=0)
```

Get normal input shape with current batch size.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.oshape_normal"></a>

#### oshape\_normal

```python
def oshape_normal(ind=0)
```

Get normal output shape with current batch size.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.ishape_folded"></a>

#### ishape\_folded

```python
def ishape_folded(ind=0)
```

Get folded input shape with current batch size.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.oshape_folded"></a>

#### oshape\_folded

```python
def oshape_folded(ind=0)
```

Get folded output shape with current batch size.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.ishape_packed"></a>

#### ishape\_packed

```python
def ishape_packed(ind=0)
```

Get packed input shape with current batch size.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.oshape_packed"></a>

#### oshape\_packed

```python
def oshape_packed(ind=0)
```

Get packed output shape with current batch size.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.num_inputs"></a>

#### num\_inputs

```python
@property
def num_inputs()
```

Number of accelerator inputs.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.num_outputs"></a>

#### num\_outputs

```python
@property
def num_outputs()
```

Number of accelerator outputs.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.batch_size"></a>

#### batch\_size

```python
@property
def batch_size()
```

Current batch size.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.io_shape_dict"></a>

#### io\_shape\_dict

```python
@property
def io_shape_dict()
```

Dictionary of I/O shapes and data types.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.io_shape_dict"></a>

#### io\_shape\_dict

```python
@io_shape_dict.setter
def io_shape_dict(value)
```

Set I/O shape dictionary and convert data types.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.batch_size"></a>

#### batch\_size

```python
@batch_size.setter
def batch_size(value)
```

Set batch size and reallocate buffers.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.fold_input"></a>

#### fold\_input

```python
def fold_input(ibuf_normal, ind=0)
```

Reshapes input in desired shape.
Gets input data (ibuf_normal), checks if data is in expected normal shape.
Returns folded input.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.pack_input"></a>

#### pack\_input

```python
def pack_input(ibuf_folded, ind=0)
```

Packs folded input and reverses both SIMD dim and endianness.
Gets input data in folded shape and returns packed input data.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.unpack_output"></a>

#### unpack\_output

```python
def unpack_output(obuf_packed, ind=0)
```

Unpacks the packed output buffer from accelerator.
Gets packed output and returns output data in folded shape.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.unfold_output"></a>

#### unfold\_output

```python
def unfold_output(obuf_folded, ind=0)
```

Unfolds output data to normal shape.
Gets folded output data and returns output data in normal shape.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.copy_input_data_to_device"></a>

#### copy\_input\_data\_to\_device

```python
def copy_input_data_to_device(data, ind=0)
```

Copies given input data to PYNQ buffer.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.copy_output_data_from_device"></a>

#### copy\_output\_data\_from\_device

```python
def copy_output_data_from_device(data, ind=0)
```

Copies PYNQ output buffer from device.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.execute_on_buffers"></a>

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

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.wait_until_finished"></a>

#### wait\_until\_finished

```python
def wait_until_finished()
```

Block until all output DMAs have finished writing.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.execute"></a>

#### execute

```python
def execute(input_npy)
```

Given a single or a list of input numpy array, first perform necessary
packing and copying to device buffers, execute on accelerator, then unpack
output and return output numpy array from accelerator.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.throughput_test"></a>

#### throughput\_test

```python
def throughput_test(**kwargs)
```

Run accelerator with empty inputs to measure throughput and other metrics.
Returns dictionary with various metrics.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.validate"></a>

#### validate

```python
def validate(*args, **kwargs)
```

Validate accelerator accuracy on dataset.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.idle"></a>

#### idle

```python
def idle(*args, **kwargs)
```

Run idle for specified time.

<a id="finn.templates.python_driver.driver.FINNDMAOverlay.run_throughput_test"></a>

#### run\_throughput\_test

```python
def run_throughput_test(*args, **kwargs)
```

Run throughput test and save report.

<a id="finn.templates.python_driver.driver.FINNInstrumentationOverlay"></a>

## FINNInstrumentationOverlay Objects

```python
class FINNInstrumentationOverlay(Overlay)
```

FINN overlay for instrumentation.

<a id="finn.templates.python_driver.driver.FINNInstrumentationOverlay.__init__"></a>

#### \_\_init\_\_

```python
def __init__(bitfile_name,
             platform="zynq",
             fclk_mhz=100.0,
             device=None,
             download=True,
             seed=1,
             **kwargs)
```

Initialize instrumentation overlay.

<a id="finn.templates.python_driver.driver.FINNInstrumentationOverlay.instrumentation_read"></a>

#### instrumentation\_read

```python
def instrumentation_read(name)
```

Read instrumentation register.

<a id="finn.templates.python_driver.driver.FINNInstrumentationOverlay.instrumentation_write"></a>

#### instrumentation\_write

```python
def instrumentation_write(name, value)
```

Write instrumentation register.

<a id="finn.templates.python_driver.driver.FINNInstrumentationOverlay.reset_accelerator"></a>

#### reset\_accelerator

```python
def reset_accelerator()
```

Reset the accelerator.

<a id="finn.templates.python_driver.driver.FINNInstrumentationOverlay.start_accelerator"></a>

#### start\_accelerator

```python
def start_accelerator(throttle_interval=0, avg_window_size=64)
```

Start the accelerator. Input is throttled to the specified interval (in cycles)
by pausing after each FM transmission. A throttle_interval of 0 means no throttling.

<a id="finn.templates.python_driver.driver.FINNInstrumentationOverlay.stop_accelerator"></a>

#### stop\_accelerator

```python
def stop_accelerator()
```

Stop the accelerator.

<a id="finn.templates.python_driver.driver.FINNInstrumentationOverlay.observe_instrumentation"></a>

#### observe\_instrumentation

```python
def observe_instrumentation(debug_print=True)
```

Read and report instrumentation metrics.

<a id="finn.templates.python_driver.driver.FINNInstrumentationOverlay.experiment_instrumentation"></a>

#### experiment\_instrumentation

```python
def experiment_instrumentation(*args, **kwargs)
```

Run instrumentation experiment and save report.

<a id="finn.templates.python_driver.driver.FINNInstrumentationOverlay.idle"></a>

#### idle

```python
def idle(*args, **kwargs)
```

Run idle for specified time.

<a id="finn.templates.python_driver.driver.FINNLiveFIFOOverlay"></a>

## FINNLiveFIFOOverlay Objects

```python
class FINNLiveFIFOOverlay(FINNInstrumentationOverlay)
```

FINN overlay for live FIFO sizing.

<a id="finn.templates.python_driver.driver.FINNLiveFIFOOverlay.__init__"></a>

#### \_\_init\_\_

```python
def __init__(bitfile_name,
             platform="zynq",
             fclk_mhz=100.0,
             device=None,
             download=True,
             seed=1,
             fifo_widths=dict(),
             folding_config_before_lfs=None,
             **kwargs)
```

Initialize live FIFO overlay.

<a id="finn.templates.python_driver.driver.FINNLiveFIFOOverlay.ctrl_read"></a>

#### ctrl\_read

```python
def ctrl_read(opcode=0x00, fifo_id=0x0000, check_success=False)
```

Read a value from the FIFO controller via AXI-Lite.

<a id="finn.templates.python_driver.driver.FINNLiveFIFOOverlay.ctrl_write"></a>

#### ctrl\_write

```python
def ctrl_write(opcode=0x00, fifo_id=0x0000, value=0x00000000)
```

Write a value to the FIFO controller via AXI-Lite.

<a id="finn.templates.python_driver.driver.FINNLiveFIFOOverlay.ctrl_set_depth"></a>

#### ctrl\_set\_depth

```python
def ctrl_set_depth(fifo_id, depth=2)
```

Set FIFO depth via WRITE_FILL instruction.

<a id="finn.templates.python_driver.driver.FINNLiveFIFOOverlay.configure_fifos_bounded"></a>

#### configure\_fifos\_bounded

```python
def configure_fifos_bounded(depths)
```

Configure all FIFOs with bounded depths.
Caller can supply a list of depths or a single depth for all FIFOs.

<a id="finn.templates.python_driver.driver.FINNLiveFIFOOverlay.run_detached"></a>

#### run\_detached

```python
def run_detached()
```

Run FIFOs in detached mode to determine bottleneck period.

<a id="finn.templates.python_driver.driver.FINNLiveFIFOOverlay.run_paced"></a>

#### run\_paced

```python
def run_paced(throttle_interval=0, runtime_s=1)
```

Run FIFOs in paced mode to determine bottleneck period.

<a id="finn.templates.python_driver.driver.FINNLiveFIFOOverlay.total_fifo_size"></a>

#### total\_fifo\_size

```python
def total_fifo_size(depths)
```

Calculate total FIFO size in kB.

<a id="finn.templates.python_driver.driver.FINNLiveFIFOOverlay.size_iteratively_binary_search"></a>

#### size\_iteratively\_binary\_search

```python
def size_iteratively_binary_search(start_depth,
                                   iteration_runtime,
                                   throttle_interval=0,
                                   fifo_order_strategy="largest_first",
                                   stop_condition="both",
                                   relaxation=0.0)
```

Iteratively reduce FIFO depths using binary search to find minimum for each FIFO.

Parameters
----------
start_depth : int or list
    Initial depth(s) for FIFOs
iteration_runtime : float
    Runtime for each test iteration in seconds
throttle_interval : int
    Throttle interval in cycles
fifo_order_strategy : str
    Strategy for ordering FIFO optimization. Options:
    - "forward": Topological order (FIFO 0 to N-1)
    - "reverse": Reverse topological order (FIFO N-1 to 0)
    - "largest_first": Sort by initial size (depth * width)
    - "deepest_first": Sort by initial depth
    - "alternating": Ping-pong between first and last FIFOs
    - "random": Random shuffle order
stop_condition : str
    Metric to use for determining if a FIFO depth is too small. Options:
    - "interval": Stop if interval degrades from target_interval
    - "latency": Stop if latency degrades from target_latency
    - "both": Stop if either interval or latency degrades
relaxation : float
    Allowed degradation tolerance (0.0 to 1.0, where 1.0 = 100% degradation allowed).
    Default 0.0 means no degradation allowed.

<a id="finn.templates.python_driver.driver.FINNLiveFIFOOverlay.generate_fifosizing_graph"></a>

#### generate\_fifosizing\_graph

```python
def generate_fifosizing_graph(log_total_fifo_size,
                              log_min_latency,
                              log_latency,
                              log_interval,
                              report_dir,
                              stop_condition="interval")
```

Generate and save FIFO sizing visualization graph.

<a id="finn.templates.python_driver.driver.FINNLiveFIFOOverlay.experiment_fifosizing"></a>

#### experiment\_fifosizing

```python
def experiment_fifosizing(*args, **kwargs)
```

Run live FIFO sizing experiment and save report.

<a id="finn.templates.python_driver.driver.FINNDMAInstrumentationOverlay"></a>

## FINNDMAInstrumentationOverlay Objects

```python
class FINNDMAInstrumentationOverlay(FINNDMAOverlay,
                                    FINNInstrumentationOverlay)
```

FINN overlay for DMA and instrumentation (with Switch Block).

<a id="finn.templates.python_driver.driver.FINNDMAInstrumentationOverlay.__init__"></a>

#### \_\_init\_\_

```python
def __init__(bitfile_name,
             io_shape_dict,
             platform="zynq",
             fclk_mhz=100.0,
             device=None,
             download=True,
             runtime_weight_dir="runtime_weights/",
             validation_dataset=None,
             batch_size=1,
             seed=1,
             **kwargs)
```

Initialize DMA instrumentation overlay.

<a id="finn.templates.python_driver.driver.FINNDMAInstrumentationOverlay.set_current_mode"></a>

#### set\_current\_mode

```python
def set_current_mode(mode)
```

Set accelerator mode ('dma' or 'instr').

<a id="finn.templates.python_driver.driver.FINNDMAInstrumentationOverlay.get_current_mode"></a>

#### get\_current\_mode

```python
def get_current_mode()
```

Get accelerator mode.

<a id="finn.templates.python_driver.driver.FINNDMAInstrumentationOverlay.throughput_test"></a>

#### throughput\_test

```python
def throughput_test(**kwargs)
```

Run throughput test (DMA mode).

<a id="finn.templates.python_driver.driver.FINNDMAInstrumentationOverlay.execute"></a>

#### execute

```python
def execute(input_npy)
```

Execute (DMA mode).

<a id="finn.templates.python_driver.driver.FINNDMAInstrumentationOverlay.experiment_instrumentation"></a>

#### experiment\_instrumentation

```python
def experiment_instrumentation(**kwargs)
```

Run instrumentation experiment (instrumentation mode).

<a id="finn.templates.python_driver.driver.FINNDMAInstrumentationOverlay.validate"></a>

#### validate

```python
def validate(*args, **kwargs)
```

Run validation in DMA mode.

<a id="finn.templates.python_driver.driver.parse_kv"></a>

#### parse\_kv

```python
def parse_kv(ctx, self, value)
```

Parse key-value pairs from CLI arguments.

<a id="finn.templates.python_driver.driver.driver_cli"></a>

#### driver\_cli

```python
@click.command("Example: python driver.py -b ../bitfile/finn-accel.bit "
               "-s ./settings.json -f experiment_instrumentation "
               "-ck seed=42 Int -fk runtime=10 Int "
               "-fk report_dir='./report_dir/' Str")
@click.option("--bitfile_name", "-b", help="Path to the Bitstream")
@click.option("--settings", "-s", help="Path to the settings.json")
@click.option("--function", "-f", help="Function to be executed")
@click.option(
    "--ckwarg",
    "-ck",
    multiple=True,
    callback=parse_kv,
    nargs=2,
    help=("Keyword argument for the class instance: "
          "... -ck key1=val1 TYPE -ck key2=val2 TYPE"),
)
@click.option(
    "--fkwarg",
    "-fk",
    multiple=True,
    callback=parse_kv,
    nargs=2,
    help=("Keyword argument for the called function: "
          "... -fk key1=val1 TYPE -fk key2=val2 TYPE"),
)
def driver_cli(bitfile_name, settings, function, ckwarg, fkwarg)
```

CLI tool to instantiate driver and execute functions.

Instantiates a driver class and executes a member function.
The instantiation implicitly loads a bitstream to the FPGA.
Requires FINN generated bitstream file and settings.json.
Driver class is inferred from settings.json, while the called
member function must be chosen via the function option.
Kwargs for class instantiation or function call can be input
via --ckwarg or --fkwarg options respectively.
Class Kwargs take precedence over settings.json Kwargs.

<a id="finn.custom_op.fpgadataflow.elementwise_binary"></a>

---

## finn.templates.validate.cifar.validate

Validation script for CIFAR-10/100 datasets.

<a id="finn.templates.validate.cifar.validate.validate"></a>

#### validate

```python
def validate(cls_inst, *args, **kwargs)
```

Run CIFAR dataset validation and report top-1 accuracy.

<a id="finn.templates.validate.cifar"></a>

---

## finn.templates.validate.imagenet.validate

Validation script for the ImageNet (ILSVRC2012) dataset.

<a id="finn.templates.validate.imagenet.validate.img_resize"></a>

#### img\_resize

```python
def img_resize(img, size)
```

Resize an image so its shorter side equals the given size.

<a id="finn.templates.validate.imagenet.validate.img_center_crop"></a>

#### img\_center\_crop

```python
def img_center_crop(img, size)
```

Center-crop an image to a square of the given size.

<a id="finn.templates.validate.imagenet.validate.pre_process"></a>

#### pre\_process

```python
def pre_process(img_np)
```

Resize and center-crop a numpy image array for ImageNet inference.

<a id="finn.templates.validate.imagenet.validate.setup_dataloader"></a>

#### setup\_dataloader

```python
def setup_dataloader(val_path,
                     label_file_path=None,
                     batch_size=100,
                     n_images=50000)
```

Create an image queue for streaming ImageNet validation images.

<a id="finn.templates.validate.imagenet.validate.validate"></a>

#### validate

```python
def validate(cls_inst, *args, **kwargs)
```

Run ImageNet validation and report top-1 accuracy.

<a id="finn.templates.validate.imagenet"></a>

---

## finn.templates.validate.mnist.validate

Validation script for the MNIST dataset.

<a id="finn.templates.validate.mnist.validate.validate"></a>

#### validate

```python
def validate(cls_inst, *args, **kwargs)
```

Run MNIST validation and report top-1 accuracy.

<a id="finn.templates.validate.mnist"></a>

---

## finn.templates.validate.radioml.validate

Validation script for the RadioML 2018.01A dataset.

<a id="finn.templates.validate.radioml.validate.quantize"></a>

#### quantize

```python
def quantize(data)
```

Quantize float data to int8 in the range [-2, 2].

<a id="finn.templates.validate.radioml.validate.validate"></a>

#### validate

```python
def validate(cls_inst, *args, **kwargs)
```

Run RadioML validation and report accuracy on high-SNR test samples.

<a id="finn.templates.validate.radioml"></a>

---

## finn.templates.validate.run\_validate

Entry point for dispatching dataset-specific validation scripts.

<a id="finn.templates.validate.run_validate.run_validate"></a>

#### run\_validate

```python
def run_validate(validation_dataset, cls_inst, *args, **kwargs)
```

Dispatch validation to the appropriate dataset-specific validate function.

<a id="finn.templates"></a>

---

## finn.templates.validate.unswnb15.validate

Validation script for the UNSW-NB15 intrusion detection dataset.

<a id="finn.templates.validate.unswnb15.validate.validate"></a>

#### validate

```python
def validate(cls_inst, *args, **kwargs)
```

Run UNSW-NB15 validation and report accuracy.

<a id="finn.templates.validate.unswnb15"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*