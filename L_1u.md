
# Standard documentation for `symvar`,`OptiAdvanced.symvar`:
> 
>      Get symbols present in expression.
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.hpp#L497
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.cpp#L440-L446
> 
> 
> 
> 
>    
> 
>      Get symbols present in expression.
> 
>      symvar(self) -> [MX]
>      symvar(self, MX expr) -> [MX]
>      symvar(self, MX expr, casadi::VariableType type) -> [MX]
> 
> 
>    Returned vector is ordered according to the order of  variable()/parameter()
>     calls used to create the variables
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1u
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.hpp#L497
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.cpp#L440-L446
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
>    Get symbols present in expression.
> 
>    Returned vector is ordered according to the order of  variable()/parameter()
>     calls used to create the variables
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1u
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.hpp#L495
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
>      symvar(self, MX expr)
> 
> 
> 
>    Get symbols present in expression.
> 
>    Returned vector is ordered according to the order of  variable()/parameter()
>     calls used to create the variables
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1u
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.hpp#L496
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.cpp#L432-L438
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
>    Get symbols present in expression.
> 
>    Returned vector is ordered according to the order of  variable()/parameter()
>     calls used to create the variables
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1u
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.hpp#L497
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/optistack.cpp#L440-L446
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

