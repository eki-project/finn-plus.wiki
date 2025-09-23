# 📦 finn.util.test

---

<a id="finn.util.test.get_test_model"></a>

#### get\_test\_model

```python
def get_test_model(netname, wbits, abits, pretrained)
```

Returns the model specified by input arguments from the Brevitas BNN-PYNQ
test networks. Pretrained weights loaded if pretrained is True.

<a id="finn.util.test.get_test_model_trained"></a>

#### get\_test\_model\_trained

```python
def get_test_model_trained(netname, wbits, abits)
```

get_test_model with pretrained=True

<a id="finn.util.test.get_test_model_untrained"></a>

#### get\_test\_model\_untrained

```python
def get_test_model_untrained(netname, wbits, abits)
```

get_test_model with pretrained=False

<a id="finn.util.test.get_topk"></a>

#### get\_topk

```python
def get_topk(vec, k)
```

Return indices of the top-k values in given array vec (treated as 1D).

<a id="finn.util.test.soft_verify_topk"></a>

#### soft\_verify\_topk

```python
def soft_verify_topk(invec, idxvec, k)
```

Check that the topK indices provided actually point to the topK largest
values in the input vector

<a id="finn.util.test.load_test_checkpoint_or_skip"></a>

#### load\_test\_checkpoint\_or\_skip

```python
def load_test_checkpoint_or_skip(filename)
```

Try to load given .onnx and return ModelWrapper, else skip current test.

<a id="finn.util.test.get_build_env"></a>

#### get\_build\_env

```python
def get_build_env(board, target_clk_ns)
```

Get board-related build environment for testing.
- board = any from pynq_part_map or alveo_part_map

<a id="finn.util.test.get_example_input"></a>

#### get\_example\_input

```python
def get_example_input(topology)
```

Get example numpy input tensor for given topology.

<a id="finn.util.test.get_trained_network_and_ishape"></a>

#### get\_trained\_network\_and\_ishape

```python
def get_trained_network_and_ishape(topology, wbits, abits)
```

Return (trained_model, shape) for given BNN-PYNQ test config.

<a id="finn.util.test.execute_parent"></a>

#### execute\_parent

```python
def execute_parent(parent_path,
                   child_path,
                   input_tensor_npy,
                   return_full_ctx=False)
```

Execute parent model containing a single StreamingDataflowPartition by
replacing it with the model at child_path and return result.

<a id="finn.util.test.resize_smaller_side"></a>

#### resize\_smaller\_side

```python
def resize_smaller_side(target_pixels, img)
```

Resizes smallest side of image to target pixels and resizes larger side with
same ratio. Expects a PIL image.

<a id="finn.util.test.crop_center"></a>

#### crop\_center

```python
def crop_center(size, img)
```

Crop central size*size window out of a PIL image.

<a id="finn.util.fpgadataflow"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*