# 📦 finn.transformation.streamline.absorb

---

<a id="finn.transformation.streamline.absorb.AbsorbSignBiasIntoMultiThreshold"></a>

## AbsorbSignBiasIntoMultiThreshold Objects

```python
class AbsorbSignBiasIntoMultiThreshold(Transformation)
```

Absorb scalar bias originating from signed int export back into
MultiThreshold and re-evaluate the output datatype.

<a id="finn.transformation.streamline.absorb.AbsorbAddIntoMultiThreshold"></a>

## AbsorbAddIntoMultiThreshold Objects

```python
class AbsorbAddIntoMultiThreshold(Transformation)
```

Absorb preceding Add ops into MultiThreshold by updating the threshold
values. Only scalar/1D add vectors can be absorbed.

<a id="finn.transformation.streamline.absorb.AbsorbMulIntoMultiThreshold"></a>

## AbsorbMulIntoMultiThreshold Objects

```python
class AbsorbMulIntoMultiThreshold(Transformation)
```

Absorb preceding Mul ops into MultiThreshold by updating the threshold
values. Only *positive* scalar/1D mul vectors can be absorbed.

<a id="finn.transformation.streamline.absorb.FactorOutMulSignMagnitude"></a>

## FactorOutMulSignMagnitude Objects

```python
class FactorOutMulSignMagnitude(Transformation)
```

Split multiply-by-constant nodes into two multiply-by-constant nodes,
where the first node is a bipolar vector (of signs) and the second is a
vector of magnitudes.

<a id="finn.transformation.streamline.absorb.Absorb1BitMulIntoMatMul"></a>

## Absorb1BitMulIntoMatMul Objects

```python
class Absorb1BitMulIntoMatMul(Transformation)
```

Absorb bipolar or binary multiplications into the preceding matrix
multiply.

<a id="finn.transformation.streamline.absorb.Absorb1BitMulIntoConv"></a>

## Absorb1BitMulIntoConv Objects

```python
class Absorb1BitMulIntoConv(Transformation)
```

Absorb bipolar or binary multiplications into the preceding convolution.

<a id="finn.transformation.streamline.absorb.AbsorbTransposeIntoMultiThreshold"></a>

## AbsorbTransposeIntoMultiThreshold Objects

```python
class AbsorbTransposeIntoMultiThreshold(Transformation)
```

For (NCHWTranspose -> MultiThreshold) move Transpose past MultiThreshold
and set its data_layout mode to NHWC.

<a id="finn.transformation.streamline.absorb.AbsorbTransposeIntoFlatten"></a>

## AbsorbTransposeIntoFlatten Objects

```python
class AbsorbTransposeIntoFlatten(Transformation)
```

Absorb transpose node into succeeding flatten node, if H=W=1 and the first
dimension stays the same. Can also be applied if flatten is implemented implicitly
by a reshape node with shape [1, -1] and the first input dimension is 1

<a id="finn.transformation.streamline.absorb.AbsorbScalarMulAddIntoTopK"></a>

## AbsorbScalarMulAddIntoTopK Objects

```python
class AbsorbScalarMulAddIntoTopK(Transformation)
```

Remove mul/add node prior to topk node if the op is scalar. Note that
the TopK output probabilities will change, but the indices won't.

<a id="finn.transformation.streamline.absorb.AbsorbConsecutiveTransposes"></a>

## AbsorbConsecutiveTransposes Objects

```python
class AbsorbConsecutiveTransposes(Transformation)
```

Remove (Transpose -> Transpose) patterns when the input and output
of the pattern have the same layout.

<a id="finn.transformation.streamline.absorb.AbsorbTransposeIntoResize"></a>

## AbsorbTransposeIntoResize Objects

```python
class AbsorbTransposeIntoResize(Transformation)
```

For (NCHWTranspose -> Resize) move Transpose past Resize and
change the Resize node's attributes accordingly.

<a id="finn.transformation.streamline"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*