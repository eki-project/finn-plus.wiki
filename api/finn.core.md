This page contains the complete API reference for all modules in the `finn.core` package.

## Table of Contents

- [finn.core.onnx\_exec](#finncoreonnx_exec)
- [finn.core.rtlsim\_exec](#finncorertlsim_exec)

---

## finn.core.onnx\_exec

ONNX model execution utilities for FINN.

This module provides enhanced ONNX model execution capabilities that extend
the base QONNX execution functionality with FINN-specific features, including
RTL simulation support and model debugging utilities.

Key Functions:
- execute_onnx: Enhanced ONNX execution with RTL simulation support
- execute_onnx_and_make_model: Create debug models with intermediate activations
- compare_execution: Compare outputs between two models

<a id="finn.core.onnx_exec.execute_onnx"></a>

#### execute\_onnx

```python
def execute_onnx(
    model: "ModelWrapper",
    input_dict: dict[str, np.ndarray],
    return_full_exec_context: bool = False,
    start_node: NodeProto | None = None,
    end_node: NodeProto | None = None,
    pre_hook: Callable[["SimEngine"], None] | None = None,
    post_hook: Callable[["SimEngine"], None] | None = None
) -> dict[str, np.ndarray]
```

Execute given ONNX ModelWrapper with given named inputs.
If return_full_exec_context is False, a dict of named outputs is returned
as indicated by the model.graph.output.
If return return_full_exec_context is True, the full set of tensors used by
the execution (including inputs, weights, activations and final outputs)
will be returned as a dict.
When start_node and end_node are set to None, the whole graph is executed.
If they are set to particular ONNX nodes, only the subgraph between (and
including) those nodes is executed.

<a id="finn.core.onnx_exec.execute_onnx_and_make_model"></a>

#### execute\_onnx\_and\_make\_model

```python
def execute_onnx_and_make_model(
        model: "ModelWrapper", input_dict: dict[str,
                                                np.ndarray]) -> ModelWrapper
```

Execute given ONNX ModelWrapper with given named inputs and return a new
ModelWrapper where an initializer is provided for each tensor as taken from
the execution. This new model is useful for debugging, since it contains
all the intermediate activation values.

<a id="finn.core.onnx_exec.compare_execution"></a>

#### compare\_execution

```python
def compare_execution(
    model_a: "ModelWrapper",
    model_b: "ModelWrapper",
    input_dict: dict[str, np.ndarray],
    compare_fxn: Callable[[list | np.ndarray, list | np.ndarray],
                          bool | np.bool_] = lambda x, y:
    (np.isclose(x, y, atol=1e-3).all())
) -> bool | np.bool_
```

Execute two ONNX models and compare their outputs using given function.

compare_fxn should take in two tensors and return a Boolean

<a id="finn.core.rtlsim_exec"></a>

---

## finn.core.rtlsim\_exec

Manage execution of RTL based simulation.

<a id="finn.core.rtlsim_exec.has_s_axis_port"></a>

#### has\_s\_axis\_port

```python
def has_s_axis_port(node_onnx: NodeProto, node_inp_ind: int) -> bool
```

Whether input ``node_inp_ind`` of ``node_onnx`` is backed by an s_axis port.

Mirrors the skip rule in CreateStitchedIP.connect_s_axis_external: an input
beyond the node's declared s_axis interfaces gets no external port and does
not consume an s_axis_<n> index. Requant_rtl in MLO mode is such a case, as
it packs its bias (input[2]) into the input[1] parameter memstream.

<a id="finn.core.rtlsim_exec.prep_rtlsim_io_dict"></a>

#### prep\_rtlsim\_io\_dict

```python
def prep_rtlsim_io_dict(
    model: "ModelWrapper", execution_context: dict[str, np.ndarray]
) -> tuple[
        dict[str, dict[str, list[int]]],
        dict[str, list[tuple[str, int]] | list[str]],
        dict[str, int] | int,
        list[tuple[int, "BaseDataType", tuple[int, ...], tuple[int, ...]]],
        int,
]
```

Prepare the input/output dictionary for RTLSim execution.

<a id="finn.core.rtlsim_exec.rtlsim_exec_finnxsi"></a>

#### rtlsim\_exec\_finnxsi

```python
def rtlsim_exec_finnxsi(
        model: "ModelWrapper",
        execution_context: dict[str, np.ndarray],
        pre_hook: Callable[["SimEngine"], None] | None = None,
        post_hook: Callable[["SimEngine"], None] | None = None) -> None
```

Use finnxsi to execute given model with stitched IP. The execution
context contains the input values. Hook functions can be optionally
specified to observe/alter the state of the circuit
- pre_hook : hook function to be called before sim start (after reset)
- post_hook : hook function to be called after sim end.

<a id="finn.core.rtlsim_exec.rtlsim_exec"></a>

#### rtlsim\_exec

```python
def rtlsim_exec(
        model: "ModelWrapper",
        execution_context: dict[str, np.ndarray],
        pre_hook: Callable[["SimEngine"], None] | None = None,
        post_hook: Callable[["SimEngine"], None] | None = None) -> None
```

Use XSI to execute given model with stitched IP. The execution
context contains the input values. Hook functions can be optionally
specified to observe/alter the state of the circuit, receiving the
sim object as their first argument:
- pre_hook : hook function to be called before sim start (after reset)
- post_hook : hook function to be called after sim end.

<a id="finn.core"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*