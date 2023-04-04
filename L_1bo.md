
# Standard documentation for `bilin`:
> 
>      Calculate bilinear/quadratic form x^T A y.
> 
>    ::
> 
>      bilin(DM A, DM x) -> DM
>      bilin(SX A, SX x) -> SX
>      bilin(MX A, MX x) -> MX
>      bilin(DM A, DM x, DM y) -> DM
>      bilin(SX A, SX x, SX y) -> SX
>      bilin(MX A, MX x, MX y) -> MX
> 
> 
>    Parameters:
>    -----------
> 
>    y: 
>    can be omitted, in which case x^T A x is calculated
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1bo
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L409
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

