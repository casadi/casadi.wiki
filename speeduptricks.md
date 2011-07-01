This page lists some tricks that can speed up your algorithms written with CasADi.


## Matrix multiplication 
The current implementation of general sparse matrix multiplication is rather slow. The bottleneck here is the product of sparsity pattern. Instead of using DMatrix multiplication inside a loop, write an XFunction outside the loop and evaluate . This way, the sparsity pattern has only to be computed once. 

Before:

```py

A = huge sparse DMatrix
B = huge sparse DMatrix


loop: 
C = dot(A,B)
```

After:

```py

A = huge sparse DMatrix
B = huge sparse DMatrix

f = MXFunction([A,B],[prod(A,B)])
f.init()
loop: 
f.evaluate()
C = f.output()
```

It is not unusual to see a speed-up of factor 1000.

## Automatic typecasting 

Numbers, numpy arrays/matrices, octave arrays all get automatically converted to numeric SX and MX nodes if necessary. Each conversion will create unique nodes in the trees. To avoid excessive growth of the tree when looping, pre-convert the numerics to SX or MX.


Before:

```py

A = numpy array
B = SXMatrix

C = 0
loop:
C += dot(A,B)

```

After:

```py

A = numpy array
B = SXMatrix

A = SXMatrix(A)

C = 0
loop:
C += dot(A,B)


```

You can inspect the size of trees with the countNodes method.

## Avoiding DMatrix for numerics 
DMatrix is not intended to be used as the datatype in a loop, since  it is not optimized for speed.

In python, use the scipy datatypes instead. Conversion from a DMatrix `A` to a scipy sparse matrix `B` is easy with `B = A.toCsr_matrix()`. Conversion in the other way is done with the DMatrix constructor `A = DMatrix(B)` or implicitely.

In Octave, use the native sparse matrix format.

