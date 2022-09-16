
# Standard documentation for `Sparsity.postfix_dim`:
> 
>      Dimension string as a postfix to a name.
> 
>      postfix_dim(self) -> str
> 
> 
>    Rules:
>    Dense and scalar: ""
> 
>    0-by-0: "[]"
> 
>    Dense column vector: "[5]"
> 
>    Dense matrix: "[5x10]"
> 
>    Otherwise: "[5x10,3nz]"
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_dg
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/sparsity.hpp#L1005
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/sparsity.cpp#L567-L581
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

