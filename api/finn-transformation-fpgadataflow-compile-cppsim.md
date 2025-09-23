# 📦 finn.transformation.fpgadataflow.compile\_cppsim

---

<a id="finn.transformation.fpgadataflow.compile_cppsim.CompileCppSim"></a>

## CompileCppSim Objects

```python
class CompileCppSim(NodeLocalTransformation)
```

For every node: compile C++ code in node attribute "code_gen_dir_cppsim"
and save path to executables in node attribute "executable_path".
All nodes in the graph must have the fpgadataflow backend attribute.

To use these executables, exec_mode must be set to "cppsim" (using transformation
SetExecMode) and the model has to be executed using execute_onnx() from
finn.core.onnx_exec

* num_workers (int or None) number of parallel workers, see documentation in
  NodeLocalTransformation for more details.

<a id="finn.transformation.fpgadataflow.insert_iodma"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*