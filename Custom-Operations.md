# Custom Operations

ONNX only defines a fixed set of operators. FINN+ needs many more: quantization primitives that
standard ONNX cannot express, and hardware layers that map onto HLS functions or RTL modules.
Both are realized as **custom ops**.

A custom op is an ONNX node whose `domain` field points at a Python module, plus a Python class
that provides the behavior for it. Nothing about the mechanism is FPGA-specific — a custom op can
provide arbitrary Python, C, C++ or HDL execution and code-generation paths.

This page covers the generic `CustomOp` machinery first, then how FINN+ builds its hardware
layers on top of it.

---

# Part 1: The `CustomOp` base class

`CustomOp` lives in QONNX:
[`qonnx/custom_op/base.py`](https://github.com/fastmachinelearning/qonnx/blob/main/src/qonnx/custom_op/base.py).

Three things to internalize before writing one:

1. **`CustomOp` instances hold no data.** All state lives in the ONNX protobuf. Each instance has
   `self.onnx_node` (the `NodeProto`) and reads/writes everything through it. Instances are created
   on demand and thrown away; never cache state on `self` and expect it to survive.
2. **The domain is a Python module path.** A node with `domain="qonnx.custom_op.general"` is looked
   up in the module `qonnx.custom_op.general`. Class name must match `op_type`.
3. **Attributes go through the node-attribute system**, declared in `get_nodeattr_types()` and
   accessed with `get_nodeattr()` / `set_nodeattr()`. They are stored in the node's
   `AttributeProto` container, so they survive save/load.

## Methods you must implement

| Method | Purpose |
|---|---|
| `get_nodeattr_types()` | Declare the node's attributes (see below) |
| `make_shape_compatible_op(model)` | Return a standard ONNX node with the same shape-inference behavior, so ONNX shape inference works on graphs containing your op |
| `infer_node_datatype(model)` | Set the FINN `DataType` of the output tensors given the inputs |
| `execute_node(context, graph)` | Compute the node's outputs; `context` is the dict of named tensors, used for both input and output |
| `verify_node()` | Optional sanity check of the node's properties; called by the `verify_nodes` [analysis pass](Analysis-Passes) |

For `make_shape_compatible_op` there are two common tricks: return a standard ONNX node with
matching shape semantics (e.g. `Relu` when input shape equals output shape), or use the
`make_const_shape_op(shape)` helper on the base class to produce a `Constant` of the desired shape.

## Declaring attributes

`get_nodeattr_types()` returns `{name: (dtype, required, default)}` or
`{name: (dtype, required, default, allowed_values)}`. The `dtype` string follows the ONNX
attribute protobuf: `"i"` int, `"f"` float, `"s"` string, `"ints"` / `"floats"` / `"strings"`
lists, `"t"` tensor.

```python
def get_nodeattr_types(self):
    return {
        # which integer power to raise the input to
        "exponent": ("i", True, 0),
        # execution mode: python or c++
        "exec_mode": ("s", True, "python", {"python", "c++"}),
    }
```

The optional fourth element restricts the allowed values — both `get_nodeattr` and
`set_nodeattr` validate against it, which catches typos in folding configs early. Types are
also checked on `set_nodeattr` (passing an `int` where `"f"` is declared raises `TypeError`),
so mind that `2` and `2.0` are not interchangeable.

> [!TIP]
> Document what each attribute means directly in `get_nodeattr_types()`, as a comment above the
> entry. That dict is the de-facto reference for anyone writing a folding config for your layer.

## A worked example

A custom op that raises its input to an integer power:

```python
import numpy as np
from onnx import helper
from qonnx.custom_op.base import CustomOp

class MyPythonPowerOp(CustomOp):
    def get_nodeattr_types(self):
        return {
            "exponent": ("i", True, 0),
            "exec_mode": ("s", True, "python"),
        }

    def make_shape_compatible_op(self, model):
        # in shape == out shape, so borrow Relu's shape inference
        node = self.onnx_node
        return helper.make_node("Relu", [node.input[0]], [node.output[0]])

    def infer_node_datatype(self, model):
        # datatype is unchanged by this op
        node = self.onnx_node
        dtype = model.get_tensor_datatype(node.input[0])
        model.set_tensor_datatype(node.output[0], dtype)

    def execute_node(self, context, graph):
        node = self.onnx_node
        i_tensor = context[node.input[0]]
        expnt = self.get_nodeattr("exponent")
        context[node.output[0]] = np.power(i_tensor, expnt)

    def verify_node(self):
        pass
```

Note that `make_shape_compatible_op` and `infer_node_datatype` both receive the whole
`ModelWrapper`, so they can base their decision on anything in the graph, not just the node.

## Registration and lookup

For ops that ship as part of a module, registration is implicit: the registry imports the module
named by the node's domain and finds the class by name (using `__all__` when present, otherwise a
legacy `custom_op` dict, otherwise a full module scan).

For experiments and unit tests you can register a class at runtime:

```python
from qonnx.custom_op.registry import add_op_to_domain, get_ops_in_domain

add_op_to_domain("qonnx.custom_op.general", MyPythonPowerOp)
get_ops_in_domain("qonnx.custom_op.general")   # list of (op_type, class) tuples
```

To get the wrapper for an existing node:

```python
from qonnx.custom_op.registry import getCustomOp

inst = getCustomOp(node)                    # uses the highest available version
inst = model.get_customop_wrapper(node)     # preferred: respects the model's opset_import
```

Prefer `ModelWrapper.get_customop_wrapper()` over the bare `getCustomOp()` when you have a model
at hand — it looks up the opset version the model actually declares for that domain instead of
silently picking the newest implementation.

## Op versioning

The registry uses ONNX-style **"since version"** semantics, encoded in the class name:

| Class name | Version | Covers |
|---|---|---|
| `IntQuant` | 1 | opset 1 … 1 (until a higher version exists) |
| `IntQuant_v2` | 2 | opset 2 … 3 |
| `IntQuant_v4` | 4 | opset 4 and up |

Given a requested opset, the registry selects the **highest version ≤ requested**; with no
requested version it takes the highest available. This is how a breaking change to an op's
semantics is introduced without invalidating older models: add a new `_vN` class and leave the
old one in place.

`add_domain_alias(domain, module_path)` additionally lets a domain name resolve to a different
module — used for backward compatibility with legacy domain names.

## Adding a non-Python execution path

`execute_node` is ordinary Python, so it can shell out to anything. The standard pattern for a
compiled backend is:

1. Add a node attribute holding a generated-code directory, e.g. `"codegen_dir": ("s", False, "")`.
2. Add a method that writes the source into a fresh build directory and compiles it. Use
   [`make_build_dir()`](../blob/main/src/finn/util/basic.py) so the artifacts land under
   `FINN_BUILD_DIR`, and `CppBuilder` to assemble the compiler invocation.
3. Add a [`NodeLocalTransformation`](Writing-your-own-FINN-transformations-and-steps#parallel-transformations-nodelocaltransformation)
   that calls that method for every node of your op type — code generation is embarrassingly
   parallel, so this is worth doing.
4. Branch on an `exec_mode` attribute in `execute_node`: write the input tensor out, run the
   compiled program, read the output back, reshape, and store it into `context`.

```python
class MyNodeLocalCodeGen(NodeLocalTransformation):
    def applyNodeLocal(self, node):
        modified_graph = False
        if node.op_type == "MyMixedPowerOp":
            op_inst = self.ref_input_model.get_customop_wrapper(node)
            if not os.path.isdir(op_inst.get_nodeattr("codegen_dir")):
                op_inst.my_custom_cpp_gen()   # sets the codegen_dir attribute
                modified_graph = True
        return (node, modified_graph)
```

> [!IMPORTANT]
> There is **no magic** in how FINN+ executes a compiled custom op — it writes a text file, runs a
> program, and reads a text file back. When something goes wrong, go to the `codegen_dir`, inspect
> the generated source, run the executable by hand on hand-written input, and attach `gdb` to it if
> needed. This is the fastest route to diagnosing a broken layer, and it is exactly what
> `execute_node` does internally.

Once registered, execution through FINN+'s ONNX runtime dispatches to your handler automatically:

```python
from finn.core.onnx_exec import execute_onnx

ret = execute_onnx(model, {"inp": random_input})
```

---

# Part 2: Hardware custom ops in FINN+

FINN+'s dataflow layers are `CustomOp` subclasses with two extra layers of abstraction on top.
They live in [`src/finn/custom_op/fpgadataflow`](../blob/main/src/finn/custom_op/fpgadataflow).

## The three-domain structure

| Domain | Module | Contents |
|---|---|---|
| `finn.custom_op.fpgadataflow` | [`fpgadataflow/`](../blob/main/src/finn/custom_op/fpgadataflow) | Abstract hardware layers: `MVAU`, `VVAU`, `Thresholding`, `ConvolutionInputGenerator`, `StreamingDataWidthConverter`, … |
| `finn.custom_op.fpgadataflow.hls` | [`fpgadataflow/hls/`](../blob/main/src/finn/custom_op/fpgadataflow/hls) | HLS implementations: `MVAU_hls`, `Thresholding_hls`, … |
| `finn.custom_op.fpgadataflow.rtl` | [`fpgadataflow/rtl/`](../blob/main/src/finn/custom_op/fpgadataflow/rtl) | RTL implementations: `MVAU_rtl`, `ConvolutionInputGenerator_rtl`, … |

The naming convention is strict and load-bearing: an abstract layer `X` has variants `X_hls`
and/or `X_rtl`.
[`SpecializeLayers`](../blob/main/src/finn/transformation/fpgadataflow/specialize_layers.py)
rewrites each abstract node into one of its variants, guided by the node's
`preferred_impl_style` attribute (`""`, `"hls"` or `"rtl"`) and by what the target FPGA and the
layer's parameters actually allow. Not every abstract layer has both variants — which is why
`preferred_impl_style` is a *preference*, not a guarantee.

## Class hierarchy

```
CustomOp                 (qonnx)  — attributes, shape inference, execution
  └── HWCustomOp                  — dataflow layer: shapes, stream widths, cost models
        ├── HLSBackend            — Vitis HLS C++ code generation
        └── RTLBackend            — finn-rtllib Verilog/SystemVerilog generation
```

[`HWCustomOp`](../blob/main/src/finn/custom_op/fpgadataflow/hwcustomop.py) is what makes a node a
dataflow layer. It contributes a large set of common attributes (`backend`,
`preferred_impl_style`, `exec_mode`, `code_gen_dir_ipgen`, `ipgen_path`, `inFIFODepths`,
`outFIFODepths`, `slr`, `partition_id`, …) and defines the interface the rest of the compiler
relies on:

* **Shapes**: `get_normal_input_shape()` / `get_normal_output_shape()` (the logical tensor shape)
  versus `get_folded_input_shape()` / `get_folded_output_shape()` (reshaped according to the
  parallelization parameters).
* **Streams**: `get_instream_width()` / `get_outstream_width()`, and their `_padded` variants.
  These determine where [DataWidthConverters](Folding-Internals#datawidthconverter-insertion) get
  inserted.
* **Datatypes**: `get_input_datatype()` / `get_output_datatype()`.
* **Cost models**: `get_exp_cycles()`, `lut_estimation()`, `bram_estimation()`,
  `uram_estimation()`, `dsp_estimation()`, aggregated by `node_res_estimation(fpgapart)`. These
  are exactly what the [`exp_cycles_per_layer` and `res_estimation` analysis passes](Analysis-Passes#what-already-exists)
  call, and therefore what the whole [folding](Folding) workflow is built on.
* **Simulation**: `get_rtlsim()`, `reset_rtlsim()`, `rtlsim_multi_io()`, `close_rtlsim()`.

[`HLSBackend`](../blob/main/src/finn/custom_op/fpgadataflow/hlsbackend.py) adds the C++ code
generation contract. A concrete HLS layer fills in the template methods
`global_includes()`, `defines()`, `read_npy_data()`, `strm_decl()`, `docompute()`,
`dataoutstrm()`, `save_as_npy()`, `blackboxfunction()` and `pragmas()`; the base class assembles
them into a compilable top function for both cppsim and IP generation.

[`RTLBackend`](../blob/main/src/finn/custom_op/fpgadataflow/rtlbackend.py) is the equivalent for
RTL layers: implement `generate_hdl()`, `get_rtl_file_list()` and `code_generation_ipi()`.

## Registering a hardware layer

Each of the three modules keeps a `custom_op` dict. Register either with the decorator or by
assigning into the dict — both patterns are in use in
[`fpgadataflow/__init__.py`](../blob/main/src/finn/custom_op/fpgadataflow/__init__.py):

```python
from finn.custom_op.fpgadataflow import register_custom_op

@register_custom_op
class MyLayer(HWCustomOp):
    ...
```

```python
# or, in the module's __init__.py
custom_op["MyLayer"] = MyLayer
```

`register_custom_op` asserts that the class subclasses `HWCustomOp`. Note the ordering comment in
`__init__.py`: the decorator must be defined before any op implementation is imported, or you get
a partially-initialized-module error.

## Adding a new hardware layer: the shape of the work

1. **Abstract layer** in `fpgadataflow/`, subclassing `HWCustomOp`: attributes (including the
   parallelization parameters), shapes, stream widths, datatype inference, a Python
   `execute_node` for functional verification, and the cost models.
2. **One or both variants** in `fpgadataflow/hls/` and/or `fpgadataflow/rtl/`, subclassing the
   abstract layer plus `HLSBackend` / `RTLBackend`.
3. **Register** all of them in the respective `__init__.py`.
4. **A conversion transformation** that turns the corresponding ONNX pattern into your abstract
   node — see [`transformation/fpgadataflow/`](../blob/main/src/finn/transformation/fpgadataflow)
   for the existing `Convert*ToHW` passes — and wire it into `step_convert_to_hw`.
5. **Teach `SpecializeLayers`** which variant to pick, if the default name-based mapping and
   `preferred_impl_style` handling is not sufficient.
6. **Folding support**: if the layer has PE/SIMD-style parameters, add it to
   [`SetFolding`](../blob/main/src/finn/transformation/fpgadataflow/set_folding.py) and document
   its constraints in the [folding constraint table](Internals#constraints-to-folding-factors-per-layer).
7. **Tests**: functional (Python execution vs. cppsim vs. rtlsim), and an end-to-end test if the
   layer is part of a realistic flow.

## Checklist for a new custom op

- [ ] Class name matches `op_type`; module path matches the node's `domain`
- [ ] All attributes declared in `get_nodeattr_types()` with a comment each
- [ ] `make_shape_compatible_op` and `infer_node_datatype` implemented
- [ ] Python `execute_node` available for functional verification
- [ ] Registered in the domain module (`__all__` or `custom_op` dict / `register_custom_op`)
- [ ] For hardware layers: shapes, stream widths and cost models implemented on `HWCustomOp`
- [ ] Unit test building a small graph with the node and executing it
- [ ] If op semantics change later: add a `_vN` class rather than editing the existing one

## See also

* [Writing Custom Transformations and Steps](Writing-your-own-FINN-transformations-and-steps)
* [Analysis Passes](Analysis-Passes)
* [Folding](Folding)
* [Implementation Details](Internals#custom-operationsnodes) — including the `mem_mode` discussion
  for MVAU and the RTL ConvolutionInputGenerator
* [`finn.custom_op` API documentation](finn.custom_op)
