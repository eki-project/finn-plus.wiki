# 📦 finn.transformation.fpgadataflow.hlssynth\_ip

---

<a id="finn.transformation.fpgadataflow.hlssynth_ip.HLSSynthIP"></a>

## HLSSynthIP Objects

```python
class HLSSynthIP(NodeLocalTransformation)
```

For each HLS node: generate IP block from code in folder
that is referenced in node attribute "code_gen_dir_ipgen"
and save path of generated project in node attribute "ipgen_path".
All nodes in the graph must have the fpgadataflow backend attribute.
Any nodes that already have a ipgen_path attribute pointing to a valid path
will be skipped.

This transformation calls Vitis HLS for synthesis, so it will run for
some time (minutes to hours depending on configuration).

* num_workers (int or None) number of parallel workers, see documentation in
  NodeLocalTransformation for more details.

<a id="finn.transformation.fpgadataflow.infer_pixel_padding_deconv"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*