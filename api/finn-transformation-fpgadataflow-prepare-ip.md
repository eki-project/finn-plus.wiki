# 📦 finn.transformation.fpgadataflow.prepare\_ip

---

<a id="finn.transformation.fpgadataflow.prepare_ip.PrepareIP"></a>

## PrepareIP Objects

```python
class PrepareIP(Transformation)
```

Call custom implementation to generate code for single custom node
and create folder that contains all the generated files.
All nodes in the graph must have the fpgadataflow backend attribute and
transformation gets additional arguments:

* fpgapart (string)

* clk in ns (int)

Any nodes that already have a code_gen_dir_ipgen attribute pointing to a valid path
will be skipped.

Outcome if succesful: Node attribute "code_gen_dir_ipgen" contains path to folder
that contains:

* For HLS layers: generated C++ code that can be used to generate a Vivado IP block.
  The necessary subsequent transformation is HLSSynthIP.

* For RTL layers: filled template verilog files that can be used to instantiate as
  module during IP stitching.

<a id="finn.transformation.fpgadataflow.make_driver"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*