
# Standard documentation for `is_equal`:
> 
>      Check if two nodes are equivalent up to a given depth.
> 
>    ::
> 
>      is_equal(float x, float y, int depth) -> bool
>      is_equal(DM x, DM y, int depth) -> bool
>      is_equal(SX x, SX y, int depth) -> bool
>      is_equal(MX x, MX y, int depth) -> bool
> 
> 
>    Depth=0 checks if the expressions are identical, i.e. points to the 
>    same 
>    node.
> 
>    a = x*x b = x*x
> 
>    is_equal(a,b,0) will return false, but a.is_equal(a,b,1) will return 
>    true
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_pv
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_expression.hpp#L703
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_expression.hpp#L703-L705
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

