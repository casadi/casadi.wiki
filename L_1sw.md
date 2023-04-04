
# Standard documentation for `detect_simple_bounds`:
> 
>      [INTERNAL] 
> 
>    ::
> 
>      detect_simple_bounds(SX xX, SX p, SX g, SX lbg, SX ubg) -> ([int] OUTPUT, SX OUTPUT, SX OUTPUT, Function OUTPUT, Function OUTPUT)
>      detect_simple_bounds(MX xX, MX p, MX g, MX lbg, MX ubg) -> ([int] OUTPUT, MX OUTPUT, MX OUTPUT, Function OUTPUT, Function OUTPUT)
> 
> 
>    .......
> 
>    ::
> 
>      detect_simple_bounds(SX xX, SX p, SX g, SX lbg, SX ubg)
> 
> 
> 
>    [INTERNAL] 
>    Detect simple bounds from general constraints.
> 
>    Given parametric constraints:
> 
>    ::
> 
>      *   subject to lbg(p) <= g(x,p) <= ubg(p)
>      * 
> 
> 
> 
>    Returns an equivalent set
> 
>    ::
> 
>      *   subject to  lbg(p)(gi) <= g(x,p)(gi) <= ubg(p)(gi)
>      *               lbx(p) <= x                 <= ubx(p)
>      * 
> 
> 
> 
>    Parameters:
>    -----------
> 
>    lam_forward: 
>    (lam_g,p)->(lam_sg,lam_x)
> 
>    lam_backward: 
>    (lam_sg,lam_x,p)->(lam_g)
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1sw
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/nlp_tools.hpp#L207
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/nlp_tools.cpp#L207-L215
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
>      detect_simple_bounds(MX xX, MX p, MX g, MX lbg, MX ubg)
> 
> 
> 
>    [INTERNAL] 
> 
>    .............
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

