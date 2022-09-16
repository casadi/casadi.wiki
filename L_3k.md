
# Standard documentation for `vertsplit`:
> 
>      split vertically, retaining fixed-sized groups of rows
> 
>      vertsplit(Sparsity v, int incr) -> [Sparsity]
>      vertsplit(DM v, int incr) -> [DM]
>      vertsplit(SX v, int incr) -> [SX]
>      vertsplit(MX v, int incr) -> [MX]
>      vertsplit(Sparsity v, [int] offset) -> [Sparsity]
>      vertsplit(DM v, [int] offset) -> [DM]
>      vertsplit(SX v, [int] offset) -> [SX]
>      vertsplit(MX v, [int] offset) -> [MX]
> 
> 
>    Parameters:
>    -----------
> 
>    incr: 
>    Size of each group of rows
> 
>    vertcat(vertsplit(x, ...)) = x
> 
> 
> 
>    ::
> 
>    >>> print vertsplit(SX.sym("a",4))
> 
>    ::
> 
>      [SX(a_0), SX(a_1), SX(a_2), SX(a_3)]
> 
> 
> 
> 
> 
> 
>    ::
> 
>    >>> print vertsplit(SX.sym("a",4),2)
> 
>    ::
> 
>      [SX([a_0, a_1]), SX([a_2, a_3])]
> 
> 
> 
> 
>    If the number of rows is not a multiple of  incr, the last entry returned 
>    will have a size smaller than  incr.
> 
> 
> 
>    ::
> 
>    >>> print vertsplit(DM([0,1,2,3,4]),2)
> 
>    ::
> 
>      [DM([0, 1]), DM([2, 3]), DM(4)]
> 
> 
> 
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_3k
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/sparsity_interface.hpp#L182
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/sparsity_interface.hpp#L182-L184
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

