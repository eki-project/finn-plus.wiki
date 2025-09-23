# 📦 finn.transformation.fpgadataflow.insert\_iodma

---

<a id="finn.transformation.fpgadataflow.insert_iodma.InsertIODMA"></a>

## InsertIODMA Objects

```python
class InsertIODMA(Transformation)
```

Insert DMA nodes on inputs and outputs, or as specified by filters in
the constructor.

<a id="finn.transformation.fpgadataflow.insert_iodma.InsertIODMA.get_mem_init"></a>

#### get\_mem\_init

```python
def get_mem_init(weights, pe, simd)
```

Returns matrix ready for pack_innermost_dim_as_hex_string with
reverse=False (finn.util.data_packing) to return the memory init file
little endian packed.
That is, get_mem_init returns:
elem(pe,simd)
addr = 0: [(pe-1,simd-1),(pe-1,simd-2),...(0,1),(0,0)]
addr = 1: [(pe-1,simd*2-1),.......(0,simd+1),(0,simd)]
.

<a id="finn.transformation.fpgadataflow.annotate_resources"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*