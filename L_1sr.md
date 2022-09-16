
# Standard documentation for `simpleRK`:
> 
>      Construct an explicit Runge-Kutta integrator.
> 
>      simpleRK(Function f, int N, int order) -> Function
> 
> 
>    The constructed function has three inputs, corresponding to initial 
>    state 
>    (x0), parameter (p) and integration time (h) and one output, 
>    corresponding 
>    to final state (xf).
> 
>    Parameters:
>    -----------
> 
>    f: 
>    ODE function with two inputs (x and p) and one output (xdot)
> 
>    N: 
>    Number of integrator steps
> 
>    order: 
>    Order of interpolating polynomials
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1sr
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/integration_tools.hpp#L132
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/integration_tools.cpp#L132-L191
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

