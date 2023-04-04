
# Standard documentation for `soc`:
> 
>      Construct second-order-convex.
> 
>    ::
> 
>      soc(DM x, DM y) -> DM
>      soc(SX x, SX y) -> SX
>      soc(MX x, MX y) -> MX
> 
> 
>    Parameters:
>    -----------
> 
>    x: 
>    vector expression of size n
> 
>    y: 
>    scalar expression
> 
>    soc(x,y) computes [y*eye(n) x; x' y]
> 
>    soc(x,y) positive semi definite <=> || x ||_2 <= y
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1bj
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L334
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L334-L336
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

