# 📦 finn.transformation.fpgadataflow.insert\_fifo

---

<a id="finn.transformation.fpgadataflow.insert_fifo.InsertFIFO"></a>

## InsertFIFO Objects

```python
class InsertFIFO(Transformation)
```

Inserting FIFOs in the beginning and end of the graph as well as

between fpgadataflow nodes.

Takes the setting for the depth from the surrounding nodes by extracting
node attribute 'outFIFODepths' of the previous and node attribute 'inFIFODepths'
of the subsequent node. max() of these two values sets the FIFO depth.

Constructor arguments:

**Arguments**:

- `max_qsrl_depth`: FIFOs deeper than this will use Vivado IP
instead of Verilog FIFOs (Q_srl.v)
- `vivado_ram_style`: the StreamingFIFO.ram_style attribute
to be used for large FIFOs implemented by Vivado
- `create_shallow_fifos`: Normally, shallow-depth (<=2) FIFOs
won't be created since HLS streaming interfaces
    already have a degree of buffering.
    Override with this parameter.


The other node attributes necessary to create a FIFO node are taken from the
node the FIFO node is inserted after: 'folded_shape' and 'dtype'

<a id="finn.transformation.fpgadataflow.hlssynth_ip"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*