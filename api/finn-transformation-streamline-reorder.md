# 📦 finn.transformation.streamline.reorder

---

<a id="finn.transformation.streamline.reorder.MoveAddPastMul"></a>

## MoveAddPastMul Objects

```python
class MoveAddPastMul(Transformation)
```

Move add operations past multiply operations on linear segments of the graph.
The aim is to have them next to each other such that they can be collapsed into
a single add.

<a id="finn.transformation.streamline.reorder.MoveScalarMulPastMatMul"></a>

## MoveScalarMulPastMatMul Objects

```python
class MoveScalarMulPastMatMul(Transformation)
```

Move scalar mul operations past matmul operations. We want to have muls
next to each other such that they can be collapsed into a single mul.

<a id="finn.transformation.streamline.reorder.MoveScalarAddPastMatMul"></a>

## MoveScalarAddPastMatMul Objects

```python
class MoveScalarAddPastMatMul(Transformation)
```

Move scalar add operations past matmul operations. We want to have adds
next to each other such that they can be collapsed into a single add.

<a id="finn.transformation.streamline.reorder.MoveAddPastConv"></a>

## MoveAddPastConv Objects

```python
class MoveAddPastConv(Transformation)
```

Move scalar and channelwise add operations past conv operations. We want to have adds
next to each other such that they can be collapsed into a single add.

<a id="finn.transformation.streamline.reorder.MoveScalarMulPastConv"></a>

## MoveScalarMulPastConv Objects

```python
class MoveScalarMulPastConv(Transformation)
```

Move scalar mul operations past conv operations. We want to have muls
next to each other such that they can be collapsed into a single mul.

<a id="finn.transformation.streamline.reorder.MoveScalarMulPastConvTranspose"></a>

## MoveScalarMulPastConvTranspose Objects

```python
class MoveScalarMulPastConvTranspose(Transformation)
```

Move scalar mul operations past ConvTranspose operations. We want to have muls
next to each other such that they can be collapsed into a single mul.

<a id="finn.transformation.streamline.reorder.MoveMulPastDWConv"></a>

## MoveMulPastDWConv Objects

```python
class MoveMulPastDWConv(Transformation)
```

Move channelwise mul operations past depthwise conv operations. We want to have muls
next to each other such that they can be collapsed into a single mul.

<a id="finn.transformation.streamline.reorder.MoveMulPastMaxPool"></a>

## MoveMulPastMaxPool Objects

```python
class MoveMulPastMaxPool(Transformation)
```

Move non-negative scalar or channelwise mul operations past max pool operations.
We want to have muls next to each other such that they can be collapsed into a
single mul.

<a id="finn.transformation.streamline.reorder.MoveLinearPastEltwiseAdd"></a>

## MoveLinearPastEltwiseAdd Objects

```python
class MoveLinearPastEltwiseAdd(Transformation)
```

Move linear operations (mul, add) past elementwise add operations where possible.
Specifically,matches and transforms the following patterns:
(x*C) + (y*C) -> (x + y) * C
(x+A) + (y+B) -> (x + y) + (A + B)
where x and y are dynamic inputs, A, B, C are constant tensors (in general).

<a id="finn.transformation.streamline.reorder.MoveScalarLinearPastInvariants"></a>

## MoveScalarLinearPastInvariants Objects

```python
class MoveScalarLinearPastInvariants(Transformation)
```

Move scalar linear operations (mul, add) past functions which are invariant
to them. Specifically, matches and transforms the following patterns:
f(x*C) -> f(x) * C
f(x+C) -> f(x) + C
where x is a dynamic input, C is a constant tensor.
Known f which obey this property are: Reshape, Flatten, Transpose,
GlobalAveragePool

<a id="finn.transformation.streamline.reorder.MakeMaxPoolNHWC"></a>

## MakeMaxPoolNHWC Objects

```python
class MakeMaxPoolNHWC(Transformation)
```

Convert (MaxPool, NHWCTranspose) into (NHWCTranspose, MaxPoolNHWC)
and (NCHWTranspose, MaxPool) into (MaxPoolNHWC, NCHWTranspose).

<a id="finn.transformation.streamline.reorder.MakeScaleResizeNHWC"></a>

## MakeScaleResizeNHWC Objects

```python
class MakeScaleResizeNHWC(Transformation)
```

Converts the inputs and outputs for all scales Resize and Upsample nodes
from NCHW to NHWC.

<a id="finn.transformation.streamline.reorder.MoveOpPastFork"></a>

## MoveOpPastFork Objects

```python
class MoveOpPastFork(Transformation)
```

Move node operations past graph forks. Used when a node before a fork
can be merged with nodes in the branches

<a id="finn.transformation.streamline.reorder.MoveScalarLinearPastSplit"></a>

## MoveScalarLinearPastSplit Objects

```python
class MoveScalarLinearPastSplit(Transformation)
```

Move scalar Mul and Add nodes past channel split operation.

<a id="finn.transformation.streamline.reorder.MoveMaxPoolPastMultiThreshold"></a>

## MoveMaxPoolPastMultiThreshold Objects

```python
class MoveMaxPoolPastMultiThreshold(Transformation)
```

Move MaxPool nodes past MultiThreshold nodes on linear segments of the graph.

<a id="finn.transformation.streamline.reorder.MoveFlattenPastTopK"></a>

## MoveFlattenPastTopK Objects

```python
class MoveFlattenPastTopK(Transformation)
```

Move flatten node past a succeeding topk node, if the "axis" attribute in topk
is set to -1 and the data layout before the flatten is NHWC with H=W=1

<a id="finn.transformation.streamline.reorder.MoveFlattenPastAffine"></a>

## MoveFlattenPastAffine Objects

```python
class MoveFlattenPastAffine(Transformation)
```

Moves a node that implements a (1, -1) reshape past a MatMul, Mul or Add node.

<a id="finn.transformation.streamline.reorder.MoveTransposePastScalarMul"></a>

## MoveTransposePastScalarMul Objects

```python
class MoveTransposePastScalarMul(Transformation)
```

Moves a Transpose node past a scalar Mul node

<a id="finn.transformation.streamline.reorder.MoveIdenticalOpPastJoinOp"></a>

## MoveIdenticalOpPastJoinOp Objects

```python
class MoveIdenticalOpPastJoinOp(Transformation)
```

Move multiple identical operations on different branches past the common join node.
It assumes the shape to be preserved by the join op in the default move_node() method

<a id="finn.transformation.streamline.reorder.MoveIdenticalOpPastJoinOp.move_node"></a>

#### move\_node

```python
def move_node(model, n, producers)
```

Should be overwritten for some operations

**Returns**:

- `bool` - whether moving the node was successful

<a id="finn.transformation.streamline.reorder.MoveIdenticalOpPastJoinOp.are_producers_identical"></a>

#### are\_producers\_identical

```python
def are_producers_identical(model, producers)
```

Checks only op_types
Should be overwritten for additional checks

<a id="finn.transformation.streamline.reorder.MoveAddPastJoinAdd"></a>

## MoveAddPastJoinAdd Objects

```python
class MoveAddPastJoinAdd(MoveIdenticalOpPastJoinOp)
```

<a id="finn.transformation.streamline.reorder.MoveAddPastJoinAdd.move_node"></a>

#### move\_node

```python
def move_node(model, n, producers)
```

We use the base move_node method to move the first producer
past the join node (and delete the rest)

<a id="finn.transformation.streamline.reorder.MoveAffinePastJoinConcat"></a>

## MoveAffinePastJoinConcat Objects

```python
class MoveAffinePastJoinConcat(MoveIdenticalOpPastJoinOp)
```

Applies to scalar linear or channelwise affine ops with the same parameter value

<a id="finn.transformation.streamline.remove"></a>

---

📚 **Navigation**: [← Back to API Documentation](API-Documentation)

*This page was generated automatically from source code documentation.*