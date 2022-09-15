
# Standard documentation for `DaeBuilder.create`:
> 
>      Load a function from an FMU DLL, standard IO conforming with 
> 
>      create(self, str name, dict opts) -> Function
>      create(self, str name, [str] name_in, [str] name_out, dict opts) -> Function
>      create(self, str fname, [str] name_in, [str] name_out, bool sx, bool lifted_calls) -> Function
> 
>    simulator.
> 
>    Parameters:
>    -----------
> 
>    name: 
>    Name assigned to the resulting function object
> 
>    opts: 
>    Optional settings
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_6f
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/dae_builder.hpp#L456
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/dae_builder.cpp#L719-L726
> 
> 
> 
>    .......
> 
>    ::
> 
>      create(self, str name, [str] name_in, [str] name_out, dict opts)
> 
> 
> 
>    Construct a function object, names provided.
> 
>    Parameters:
>    -----------
> 
>    name: 
>    Name assigned to the resulting function object
> 
>    name_in: 
>    Names of all the inputs
> 
>    name_out: 
>    Names of all the outputs
> 
>    opts: 
>    Optional settings
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_6e
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/dae_builder.hpp#L444
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/dae_builder.cpp#L708-L717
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
>      create(self, str fname, [str] name_in, [str] name_out, bool sx, bool lifted_calls)
> 
> 
> 
>    Construct a function object, legacy syntax.
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/dae_builder.hpp#L432
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/dae_builder.cpp#L697-L706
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
>      create(self, str name, dict opts)
> 
> 
> 
>    Load a function from an FMU DLL, standard IO conforming with 
>    simulator.
> 
>    Parameters:
>    -----------
> 
>    name: 
>    Name assigned to the resulting function object
> 
>    opts: 
>    Optional settings
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_6f
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/dae_builder.hpp#L456
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/dae_builder.cpp#L719-L726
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

