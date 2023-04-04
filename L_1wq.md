
# Standard documentation for `Function.forward`:
> 
>      [INTERNAL] 
> 
>    ::
> 
>      forward(self, int nfwd) -> Function
> 
>    Get a function that calculates  nfwd forward derivatives.
> 
> 
> 
>    ::
> 
>         Returns a function with <tt>n_in + n_out + n_in</tt> inputs
>         and <tt>nfwd</tt> outputs.
>         The first <tt>n_in</tt> inputs correspond to nondifferentiated inputs.
>         The next <tt>n_out</tt> inputs correspond to nondifferentiated outputs.
>         and the last <tt>n_in</tt> inputs correspond to forward seeds,
>         stacked horizontally
>         The  <tt>n_out</tt> outputs correspond to forward sensitivities,
>         stacked horizontally.     *
>         <tt>(n_in = n_in(), n_out = n_out())</tt>
> 
>        The functions returned are cached, meaning that if called multiple timed
>        with the same value, then multiple references to the same function will be returned.
> 
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1wq
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/function.hpp#L800
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/function.cpp#L1079-L1085
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

