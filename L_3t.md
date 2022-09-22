
# Standard documentation for `diagsplit`:
> 
>      split diagonally, retaining fixed-sized matrices
> 
>      diagsplit(Sparsity x, int incr) -> [Sparsity]
>      diagsplit(DM x, int incr) -> [DM]
>      diagsplit(SX x, int incr) -> [SX]
>      diagsplit(MX x, int incr) -> [MX]
>      diagsplit(Sparsity x, [int] output_offset) -> [Sparsity]
>      diagsplit(DM x, [int] output_offset) -> [DM]
>      diagsplit(SX x, [int] output_offset) -> [SX]
>      diagsplit(MX x, [int] output_offset) -> [MX]
>      diagsplit(Sparsity x, int incr1, int incr2) -> [Sparsity]
>      diagsplit(Sparsity x, [int] output_offset1, [int] output_offset2) -> [Sparsity]
>      diagsplit(DM x, int incr1, int incr2) -> [DM]
>      diagsplit(DM x, [int] output_offset1, [int] output_offset2) -> [DM]
>      diagsplit(SX x, int incr1, int incr2) -> [SX]
>      diagsplit(SX x, [int] output_offset1, [int] output_offset2) -> [SX]
>      diagsplit(MX x, int incr1, int incr2) -> [MX]
>      diagsplit(MX x, [int] output_offset1, [int] output_offset2) -> [MX]
> 
> 
>    Parameters:
>    -----------
> 
>    incr1: 
>    Row dimension of each matrix
> 
>    incr2: 
>    Column dimension of each matrix
> 
>    diagsplit(diagsplit(x, ...)) = x
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_3t
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/sparsity_interface.hpp#L287
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/sparsity_interface.hpp#L287-L289
> 
> 
> 
> 
>    

# Extra documentation

# Example
```python
import casadi as cs
a = cs.DM(list(list(10 * j + i + 1 for i in range(10)) for j in range(10)))
```
a is given as:
```
DM([[1, 2, 3, 4, 5, 6, 7, 8, 9, 10], 
 [11, 12, 13, 14, 15, 16, 17, 18, 19, 20], 
 [21, 22, 23, 24, 25, 26, 27, 28, 29, 30], 
 [31, 32, 33, 34, 35, 36, 37, 38, 39, 40], 
 [41, 42, 43, 44, 45, 46, 47, 48, 49, 50], 
 [51, 52, 53, 54, 55, 56, 57, 58, 59, 60], 
 [61, 62, 63, 64, 65, 66, 67, 68, 69, 70], 
 [71, 72, 73, 74, 75, 76, 77, 78, 79, 80], 
 [81, 82, 83, 84, 85, 86, 87, 88, 89, 90], 
 [91, 92, 93, 94, 95, 96, 97, 98, 99, 100]])
```

Split the matrix into two matrices with size 5 x 5:
```python
cs.diagsplit(a, 5)
```
```
[DM([[1, 2, 3, 4, 5], 
 [11, 12, 13, 14, 15], 
 [21, 22, 23, 24, 25], 
 [31, 32, 33, 34, 35], 
 [41, 42, 43, 44, 45]]),
DM(
[[56, 57, 58, 59, 60], 
 [66, 67, 68, 69, 70], 
 [76, 77, 78, 79, 80], 
 [86, 87, 88, 89, 90], 
 [96, 97, 98, 99, 100]])]
```

Split the matrix into three matrices with size 3 x 3:
```python
cs.diagsplit(a, 3)
```
```
[DM([[1, 2, 3], 
    [11, 12, 13], 
    [21, 22, 23]]),
 DM([[34, 35, 36], 
     [44, 45, 46], 
     [54, 55, 56]]),
 DM([[67, 68, 69], 
     [77, 78, 79], 
     [87, 88, 89]]),
 DM(100)]
```
_Note: there is a remainder matrix with a size 1x1._

Split the matrix into matrices of size 3x2:
```python
cs.diagsplit(a, 3, 2)
```
```
[DM([[1, 2], 
    [11, 12], 
    [21, 22]]),
 DM([[33, 34], 
     [43, 44], 
     [53, 54]]),
 DM([[65, 66], 
     [75, 76], 
     [85, 86]]),
 DM([[97, 98]])]
```

_To edit, see [writing tips](Extra-doc-tips)_.
