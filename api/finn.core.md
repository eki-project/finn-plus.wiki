This page contains the complete API reference for all modules in the `finn.core` package.

## Table of Contents

- [finn.core.onnx\_exec](#finncoreonnx_exec)
- [finn.core.rtlsim\_exec](#finncorertlsim_exec)
- [finn.core.throughput\_test](#finncorethroughput_test)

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
def execute_onnx(model,
                 input_dict,
                 return_full_exec_context=False,
                 start_node=None,
                 end_node=None)
```

Executes given ONNX ModelWrapper with given named inputs.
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
def execute_onnx_and_make_model(model, input_dict)
```

Executes given ONNX ModelWrapper with given named inputs and return a new
ModelWrapper where an initializer is provided for each tensor as taken from
the execution. This new model is useful for debugging, since it contains
all the intermediate activation values.

<a id="finn.core.onnx_exec.compare_execution"></a>

#### compare\_execution

```python
def compare_execution(
    model_a,
    model_b,
    input_dict,
    compare_fxn=lambda x, y: np.isclose(x, y, atol=1e-3).all())
```

Executes two ONNX models and compare their outputs using given function.

compare_fxn should take in two tensors and return a Boolean

<a id="finn.core.rtlsim_exec"></a>

---

## finn.core.rtlsim\_exec

Manage execution of RTL based simulation.

<a id="finn.core.rtlsim_exec.prep_rtlsim_io_dict"></a>

#### prep\_rtlsim\_io\_dict

```python
def prep_rtlsim_io_dict(model, execution_context)
```

Prepare the input/output dictionary for RTLSim execution.

<a id="finn.core.rtlsim_exec.file_to_basename"></a>

#### file\_to\_basename

```python
def file_to_basename(x: str | Path) -> str
```

Given a path return it's name (basename), without any symlinks.

<a id="finn.core.rtlsim_exec.rtlsim_exec_cppxsi"></a>

#### rtlsim\_exec\_cppxsi

```python
def rtlsim_exec_cppxsi(model,
                       execution_context,
                       dummy_data_mode=False,
                       timeout_cycles=None,
                       throttle_cycles=0)
```

Use XSI C++ rtl simulation to execute given model with stitched IP.
The dummy_data_mode flag controls whether the simulation is driven by
dummy data or real data. The execution_context parameter must be formatted
according to whether dummy or real data is used.
Example with dummy_data = True:
    execution_context = {
        "inputs" : {"<name_of_input_stream>" : <number_of_transactions>},
        "outputs" : {"<name_of_output_stream>" : <number_of_transactions>},
    }
Example with dummy_data = False:
    execution_context = {
        "<tensor_name>" : <np.ndarray>
    }

If timeout_cycles is not None, the default value from get_liveness_threshold_cycles
will be used.
throttle_cycles will be used to pause the input stream every time an input frame is finished.

<a id="finn.core.rtlsim_exec.rtlsim_exec_finnxsi"></a>

#### rtlsim\_exec\_finnxsi

```python
def rtlsim_exec_finnxsi(model,
                        execution_context,
                        pre_hook=None,
                        post_hook=None)
```

Use finnxsi to execute given model with stitched IP. The execution
context contains the input values. Hook functions can be optionally
specified to observe/alter the state of the circuit
- pre_hook : hook function to be called before sim start (after reset)
- post_hook : hook function to be called after sim end

<a id="finn.core.rtlsim_exec.rtlsim_exec"></a>

#### rtlsim\_exec

```python
def rtlsim_exec(model, execution_context, pre_hook=None, post_hook=None)
```

Use XSI to execute given model with stitched IP. The execution
context contains the input values. Hook functions can be optionally
specified to observe/alter the state of the circuit, receiving the
sim object as their first argument:
- pre_hook : hook function to be called before sim start (after reset)
- post_hook : hook function to be called after sim end

<a id="finn.custom_op.fpgadataflow.matrixvectoractivation"></a>

---

## finn.core.throughput\_test

<a id="finn.core.throughput_test.throughput_test_rtlsim"></a>

#### throughput\_test\_rtlsim

```python
def throughput_test_rtlsim(model, clk_ns, batchsize=100)
```

Runs a throughput test for the given IP-stitched model. When combined
with tracing, useful to determine bottlenecks and required FIFO sizes.

<a id="finn.core"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*