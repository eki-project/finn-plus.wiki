# finn.transformation.fpgadataflow.minimize\_accumulator\_width

<a id="finn.transformation.fpgadataflow.minimize_accumulator_width.MinimizeAccumulatorWidth"></a>

## MinimizeAccumulatorWidth Objects

```python
class MinimizeAccumulatorWidth(Transformation)
```

For relevant nodes, call the accumulator width minimization
functions to save on resources. May alter tensor DataType for
certain nodes if they produce an accumulator as result.

<a id="finn.transformation.fpgadataflow.minimize_weight_bit_width"></a>