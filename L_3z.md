
# Standard documentation for `vec`:
> 
>      make a vector
> 
>    ::
> 
>      vec(Sparsity a) -> Sparsity
>      vec(DM a) -> DM
>      vec(SX a) -> SX
>      vec(MX a) -> MX
> 
> 
>    Reshapes/vectorizes the matrix such that the shape becomes 
>    (expr.numel(), 
>    1). Columns are stacked on top of each other. Same as 
>    reshape(expr, 
>    expr.numel(), 1)
> 
>    a c 
>    b d 
>     turns into
> 
>    a 
>    b 
>    c 
>    d 
>     Extra doc: https://github.com/casadi/casadi/wiki/L_3z
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/sparsity_interface.hpp#L349
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/sparsity_interface.hpp#L349-L351
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

