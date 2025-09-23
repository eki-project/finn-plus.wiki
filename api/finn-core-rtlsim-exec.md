# 📦 finn.core.rtlsim\_exec

---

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

<a id="finn.core.onnx_exec"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*