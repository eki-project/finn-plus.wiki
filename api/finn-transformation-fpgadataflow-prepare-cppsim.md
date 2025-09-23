# 📦 finn.transformation.fpgadataflow.prepare\_cppsim

---

<a id="finn.transformation.fpgadataflow.prepare_cppsim.PrepareCppSim"></a>

## PrepareCppSim Objects

```python
class PrepareCppSim(Transformation)
```

Call custom implementation to generate code for single custom node
and create folder that contains all the generated files.
All nodes in the graph must have the fpgadataflow backend attribute.

Outcome if succesful: Node attribute "code_gen_dir_cppsim" contains path to folder
that contains generated C++ code that can be used to simulate node using cppsim.
The subsequent transformation is CompileCppSim

<a id="finn.transformation.fpgadataflow.set_exec_mode"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*