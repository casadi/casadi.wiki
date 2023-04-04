
# Standard documentation for `Opti.solver`:
> 
>      [INTERNAL] 
> 
>    ::
> 
>      solver(self, str solver, dict plugin_options, dict solver_options)
> 
>    Set a solver.
> 
>    Parameters:
>    -----------
> 
>    solver: 
>    any of the nlpsol plugins can be used here In practice, not all 
>    nlpsol
>     plugins may be supported yet
> 
>    options: 
>    passed on to nlpsol plugin No stability can be guaranteed about 
>    this 
>    part of the API
> 
>    options: 
>    to be passed to nlpsol solver No stability can be guaranteed about
> 
>    this part of the API
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1c
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.hpp#L178
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.cpp#L111-L119
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

