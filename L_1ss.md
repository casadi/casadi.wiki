
# Standard documentation for `simpleIRK`:
> 
>      [INTERNAL] 
> 
>    ::
> 
>      simpleIRK(Function f, int N, int order, str scheme, str solver, dict solver_options) -> Function
> 
>    Construct an implicit Runge-Kutta integrator using a collocation
> 
>    scheme.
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
>    scheme: 
>     Collocation scheme, as excepted by collocationPoints function.
> 
>    solver: 
>    Solver plugin
> 
>    solver_options: 
>    Options to be passed to the solver plugin
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1ss
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/integration_tools.hpp#L289
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/integration_tools.cpp#L289-L354
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

