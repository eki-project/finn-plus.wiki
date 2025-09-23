# 📦 finn.transformation.fpgadataflow.annotate\_resources

---

<a id="finn.transformation.fpgadataflow.annotate_resources.AnnotateResources"></a>

## AnnotateResources Objects

```python
class AnnotateResources(Transformation)
```

Annotate the amount of FPGA resources taken by each fpgadataflow
node as an attribute on the node, depending on the mode parameter:
* 'estimate' -- use the analytical estimation model
* 'hls' -- use results from the HLS synthesis report
* 'synth' -- use post-synthesis (Vivado or Vitis) report

No annotations can be provided unless the relevant transformation for the
chosen mode (e.g. HLSSynthIP for hls) was previously run.

<a id="finn.transformation.fpgadataflow.templates"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*