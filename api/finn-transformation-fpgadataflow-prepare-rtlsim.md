# 📦 finn.transformation.fpgadataflow.prepare\_rtlsim

---

<a id="finn.transformation.fpgadataflow.prepare_rtlsim.PrepareRTLSim"></a>

## PrepareRTLSim Objects

```python
class PrepareRTLSim(NodeLocalTransformation)
```

For a graph with generated RTL sources (after HLSSynthIP), create an
emulation library for each node to prepare for rtlsim
execution and set the rtlsim_so property to the path to the generated
emulation library.

To use these libraries, exec_mode must be set to "rtlsim" (using
SetExecMode) and the model has to be executed using execute_onnx() from
finn.core.onnx_exec

* num_workers (int or None) number of parallel workers, see documentation in
  NodeLocalTransformation for more details.

<a id="finn.transformation.fpgadataflow.insert_fifo"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*