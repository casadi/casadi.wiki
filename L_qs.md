
# Standard documentation for `MX.has_duplicates`:
> 
>      [INTERNAL] 
> 
>      has_duplicates(self) -> bool
> 
>    Detect duplicate symbolic expressions.
> 
>    If there are symbolic primitives appearing more than once, the 
>    function 
>    will return true and the names of the duplicate expressions 
>    will be passed 
>    to casadi_warning. Note: Will mark the node using  MX::set_temp. Make sure 
>    to call  reset_input() after usage.
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_qs
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/mx.hpp#L328
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/mx.cpp#L930-L932
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

