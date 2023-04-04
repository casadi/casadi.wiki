
# Standard documentation for `pinv`:
> 
>      Computes the Moore-Penrose pseudo-inverse.
> 
>    ::
> 
>      pinv(DM A) -> DM
>      pinv(SX A) -> SX
>      pinv(MX A) -> MX
>      pinv(DM A, str lsolver, dict opts) -> DM
>      pinv(SX A, str lsolver, dict opts) -> SX
>      pinv(MX A, str lsolver, dict opts) -> MX
> 
> 
>    If the matrix A is fat (size1>size2), mul(A, pinv(A)) is unity. If the
> 
>    matrix A is slender (size2<size1), mul(pinv(A), A) is unity.
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1cu
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L767
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L767-L770
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

