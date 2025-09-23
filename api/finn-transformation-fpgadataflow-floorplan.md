# 📦 finn.transformation.fpgadataflow.floorplan

---

<a id="finn.transformation.fpgadataflow.floorplan.Floorplan"></a>

## Floorplan Objects

```python
class Floorplan(Transformation)
```

Perform Floorplanning of the dataflow design:

floorplan: path to a JSON containing a dictionary with SLR assignments
           for each node in the ONNX graph. Must be parse-able by
           the ApplyConfig transform.

The transform applies the properties in the supplied JSON then:
-Separates DMAs into their own partitions IDs,
-If not explicitly assigned, assigns DWCs to SLRs to minimize SLLs required
-If not explicitly assigned, assigns FIFOs to the SLR of the upstream node

<a id="finn.transformation.fpgadataflow.insert_hook"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*