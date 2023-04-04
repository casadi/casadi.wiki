
# Standard documentation for `symvar`,`OptiAdvanced.symvar`:
> 
>      Get symbols present in expression.
> 
>    ::
> 
>      symvar(DM x) -> [DM]
>      symvar(SX x) -> [SX]
>      symvar(MX x) -> [MX]
> 
> 
>    Returned vector is ordered according to the order of  variable()/parameter()
>     calls used to create the variables
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1u
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.hpp#L525
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.cpp#L432-L438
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
>      symvar(self) -> [MX]
>      symvar(self, MX expr) -> [MX]
>      symvar(self, MX expr, casadi::VariableType type) -> [MX]
> 
>    Get symbols present in expression.
> 
>    Returned vector is ordered according to the order of  variable()/parameter()
>     calls used to create the variables
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1u
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.hpp#L525
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.cpp#L432-L438
> 
> 
> 
>    .......
> 
>    ::
> 
>      symvar(self)
> 
> 
> 
>    [INTERNAL] 
>    Get symbols present in expression.
> 
>    Returned vector is ordered according to the order of  variable()/parameter()
>     calls used to create the variables
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1u
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.hpp#L523
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.cpp#L416-L422
> 
> 
> 
>    .............
> 
> 
>    .......
> 
>    ::
> 
>      symvar(self, MX expr)
> 
> 
> 
>    [INTERNAL] 
>    Get symbols present in expression.
> 
>    Returned vector is ordered according to the order of  variable()/parameter()
>     calls used to create the variables
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1u
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.hpp#L524
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.cpp#L424-L430
> 
> 
> 
>    .............
> 
> 
>    .......
> 
>    ::
> 
>      symvar(self, MX expr, casadi::VariableType type)
> 
> 
> 
>    [INTERNAL] 
>    Get symbols present in expression.
> 
>    Returned vector is ordered according to the order of  variable()/parameter()
>     calls used to create the variables
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1u
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.hpp#L525
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.cpp#L432-L438
> 
> 
> 
>    .............
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

