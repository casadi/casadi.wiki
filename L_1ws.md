
# Standard documentation for `Function.jac_sparsity`:
> 
>      Get, if necessary generate, the sparsity of a single Jacobian block.
> 
>      jac_sparsity(self, bool compact) -> [Sparsity]
>      jac_sparsity(self, int oind, int iind, bool compact) -> Sparsity
> 
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1wt
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/function.hpp#L830
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/function.cpp#L909-L915
> 
> 
> 
>    .......
> 
>    ::
> 
>      jac_sparsity(self, bool compact)
> 
> 
> 
>    Get, if necessary generate, the sparsity of all Jacobian blocks.
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1ws
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/function.hpp#L825
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/function.cpp#L898-L907
> 
> 
> 
>    .............
> 
> 
>    .......
> 
>    ::
> 
>      jac_sparsity(self, int oind, int iind, bool compact)
> 
> 
> 
>    Get, if necessary generate, the sparsity of a single Jacobian block.
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1wt
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/function.hpp#L830
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/function.cpp#L909-L915
> 
> 
> 
>    .............
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

