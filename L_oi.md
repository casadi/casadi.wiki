
# Standard documentation for `Callback.has_forward`,`Callback.get_forward`:
> 
>      [INTERNAL] 
> 
>    ::
> 
>      has_forward(self, int nfwd) -> bool
> 
>    Return function that calculates forward derivatives.
> 
>    forward(nfwd) returns a cached instance if available, and calls   Function 
>    get_forward(casadi_int nfwd) if no cached version is available.
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_oi
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/callback.hpp#L190
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/callback.cpp#L112-L114
> 
> 
> 
> 
>    
> 
>      [INTERNAL] 
> 
>    ::
> 
>      get_forward(self, int nfwd, str name, [str] inames, [str] onames, dict opts) -> Function
> 
>    Return function that calculates forward derivatives.
> 
>    forward(nfwd) returns a cached instance if available, and calls   Function 
>    get_forward(casadi_int nfwd) if no cached version is available.
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_oi
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/callback.hpp#L191
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/callback.cpp#L105-L110
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

