
# Standard documentation for `Callback.has_forward`,`Callback.get_forward`:
> 
>      Return function that calculates forward derivatives.
> 
>      has_forward(self, int nfwd) -> bool
> 
> 
>    forward(nfwd) returns a cached instance if available, and calls   Function 
>    get_forward(casadi_int nfwd) if no cached version is available.
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_oi
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/callback.hpp#L183
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/callback.cpp#L114-L116
> 
> 
> 
> 
>    
> 
>      Return function that calculates forward derivatives.
> 
>      get_forward(self, int nfwd, str name, [str] inames, [str] onames, dict opts) -> Function
> 
> 
>    forward(nfwd) returns a cached instance if available, and calls   Function 
>    get_forward(casadi_int nfwd) if no cached version is available.
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_oi
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/callback.hpp#L184
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/callback.cpp#L107-L112
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

