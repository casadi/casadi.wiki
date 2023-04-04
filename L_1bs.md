
# Standard documentation for `logsumexp`:
> 
>      Scaled version of logsumexp.
> 
>    ::
> 
>      logsumexp(DM a) -> DM
>      logsumexp(SX a) -> SX
>      logsumexp(MX a) -> MX
>      logsumexp(DM a, DM margin) -> DM
>      logsumexp(SX a, SX margin) -> SX
>      logsumexp(MX a, MX margin) -> MX
> 
> 
>    Scaled such that max(x) <= logsumexp(x, margin) <= max(x)+margin
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1bs
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L451
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L451-L454
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

