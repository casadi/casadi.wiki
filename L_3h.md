
# Standard documentation for `horzsplit`:
> 
>      split horizontally, retaining fixed-sized groups of columns
> 
>    ::
> 
>      horzsplit(Sparsity v, int incr) -> [Sparsity]
>      horzsplit(DM v, int incr) -> [DM]
>      horzsplit(SX v, int incr) -> [SX]
>      horzsplit(MX v, int incr) -> [MX]
>      horzsplit(Sparsity v, [int] offset) -> [Sparsity]
>      horzsplit(DM v, [int] offset) -> [DM]
>      horzsplit(SX v, [int] offset) -> [SX]
>      horzsplit(MX v, [int] offset) -> [MX]
> 
> 
>    Parameters:
>    -----------
> 
>    incr: 
>    Size of each group of columns
> 
>    horzcat(horzsplit(x, ...)) = x
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_3h
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/sparsity_interface.hpp#L130
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/sparsity_interface.hpp#L130-L132
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

