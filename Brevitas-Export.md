![image](img/brevitas-export.png)

# Preparing Your Model

FINN+ compiles **quantized** networks, and it needs the quantization to be explicit in the model.
[Brevitas](https://github.com/Xilinx/brevitas) is the quantization-aware training library that
produces such models, and its QONNX export is the entry point into FINN+.

## Exporting from Brevitas

```python
import torch
from brevitas.export import export_qonnx

model = YourBrevitasModel()
dummy_input = torch.randn(1, 3, 224, 224)   # adjust to your input shape

export_qonnx(model, dummy_input, "my_model.onnx")
```

Use `export_qonnx` — **not** a plain `torch.onnx.export`, which discards the quantization
information FINN+ needs.

FINN+ pins a specific Brevitas version; a model exported by a very different version may use
constructs the pinned QONNX cannot interpret.

> [!TIP]
> If you plan to use [Multi-Layer Offload](Multi-Layer-Offload), the export must also **preserve
> PyTorch module metadata**, since that is how the repeating block is identified.

## What FINN+ does with it

Your exported model is in **QONNX**, where quantization appears as explicit `Quant` nodes. FINN+
converts it into its own internal representation, in which quantized activations become threshold
operations and quantized weights become datatype-annotated tensors.

You do not normally need to think about this. It matters in exactly one situation, below.

### The bit-width limit

Thresholding represents a quantizer as an explicit table, and that table grows **exponentially** with
bit width — a 16-bit activation would need 65535 entries. FINN+ therefore refuses to convert above a
limit:

```yaml
max_multithreshold_bit_width: 8   # default
```

> [!WARNING]
> A quantizer above the limit is **left in the model** and only a warning is logged. The build
> continues, but the unconverted node survives into later stages where nothing knows how to map it to
> hardware — so the failure surfaces much later, and far from its cause.

If you see *"was not converted to a MultiThreshold node, because its bit width … is higher than the
configured maximum"*, you have two options: retrain that layer at lower precision, or raise the limit
deliberately and accept the threshold-storage cost.

## Checking the export

Before building anything, verify the imported model against your reference outputs:

```yaml
verify_steps: [finn_onnx_python]
verify_input_npy: input.npy
verify_expected_output_npy: expected_output.npy
```

This runs in seconds and is worth doing every time you touch the export. A failure here means the
problem is in export or import — not in the hardware flow, which is a far smaller search space.

Opening the model in [Netron](https://netron.app) after the import step is also informative: you
should see threshold operations where your activations were, and no remaining `Quant` nodes.

## Next

Once the model imports and verifies, continue with
[Building an Accelerator](Building-an-Accelerator).

## See also

* [How a Build Works](End-to-End-Flow) — where this fits in the flow
* [Functional Verification](Functional-Verification)
* [Example Models](Example-Models) — pre-exported models to start from
* [QONNX](https://github.com/fastmachinelearning/qonnx) — the format specification
* [Network Preparation Internals](Network-Preparation#qonnx-to-finn-onnx) — how the conversion is
  implemented
