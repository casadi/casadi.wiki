
# Standard documentation for `Callback.has_reverse`,`Callback.get_reverse`:
> 
>      Return function that calculates adjoint derivatives.
> 
>      has_reverse(self, int nadj) -> bool
> 
> 
>    reverse(nadj) returns a cached instance if available, and calls   Function 
>    get_reverse(casadi_int nadj) if no cached version is available.
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_oj
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/callback.hpp#L198
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/callback.cpp#L126-L128
> 
> 
> 
> 
>    
> 
>      Return function that calculates adjoint derivatives.
> 
>      get_reverse(self, int nadj, str name, [str] inames, [str] onames, dict opts) -> Function
> 
> 
>    reverse(nadj) returns a cached instance if available, and calls   Function 
>    get_reverse(casadi_int nadj) if no cached version is available.
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_oj
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/callback.hpp#L199
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/callback.cpp#L119-L124
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

