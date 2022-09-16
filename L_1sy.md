
# Standard documentation for `nlpsol_in`:
> 
>      Get NLP solver input scheme name by index.
> 
>      nlpsol_in() -> [str]
>      nlpsol_in(int ind) -> str
> 
> 
>    >Input scheme: casadi::NlpsolInput (NLPSOL_NUM_IN = 8)
> 
>    +---------------+--------+-------------------------------------------------+
>    |   Full name   | Short  |                   Description                   |
>    +===============+========+=================================================+
>    | NLPSOL_X0     | x0     | Decision variables, initial guess (nx x 1)      |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_P      | p      | Value of fixed parameters (np x 1)              |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_LBX    | lbx    | Decision variables lower bound (nx x 1),        |
>    |               |        | default -inf.                                   |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_UBX    | ubx    | Decision variables upper bound (nx x 1),        |
>    |               |        | default +inf.                                   |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_LBG    | lbg    | Constraints lower bound (ng x 1), default -inf. |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_UBG    | ubg    | Constraints upper bound (ng x 1), default +inf. |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_LAM_X0 | lam_x0 | Lagrange multipliers for bounds on X, initial   |
>    |               |        | guess (nx x 1)                                  |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_LAM_G0 | lam_g0 | Lagrange multipliers for bounds on G, initial   |
>    |               |        | guess (ng x 1)                                  |
>    +---------------+--------+-------------------------------------------------+
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1t0
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/nlpsol.hpp#L159
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/nlpsol.cpp#L159-L172
> 
> 
> 
>    .......
> 
>    ::
> 
>      nlpsol_in(int ind)
> 
> 
> 
>    Get NLP solver input scheme name by index.
> 
>    >Input scheme: casadi::NlpsolInput (NLPSOL_NUM_IN = 8)
> 
>    +---------------+--------+-------------------------------------------------+
>    |   Full name   | Short  |                   Description                   |
>    +===============+========+=================================================+
>    | NLPSOL_X0     | x0     | Decision variables, initial guess (nx x 1)      |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_P      | p      | Value of fixed parameters (np x 1)              |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_LBX    | lbx    | Decision variables lower bound (nx x 1),        |
>    |               |        | default -inf.                                   |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_UBX    | ubx    | Decision variables upper bound (nx x 1),        |
>    |               |        | default +inf.                                   |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_LBG    | lbg    | Constraints lower bound (ng x 1), default -inf. |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_UBG    | ubg    | Constraints upper bound (ng x 1), default +inf. |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_LAM_X0 | lam_x0 | Lagrange multipliers for bounds on X, initial   |
>    |               |        | guess (nx x 1)                                  |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_LAM_G0 | lam_g0 | Lagrange multipliers for bounds on G, initial   |
>    |               |        | guess (ng x 1)                                  |
>    +---------------+--------+-------------------------------------------------+
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1t0
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/nlpsol.hpp#L159
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/nlpsol.cpp#L159-L172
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
>      nlpsol_in()
> 
> 
> 
>    Get input scheme of NLP solvers.
> 
>    >Input scheme: casadi::NlpsolInput (NLPSOL_NUM_IN = 8)
> 
>    +---------------+--------+-------------------------------------------------+
>    |   Full name   | Short  |                   Description                   |
>    +===============+========+=================================================+
>    | NLPSOL_X0     | x0     | Decision variables, initial guess (nx x 1)      |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_P      | p      | Value of fixed parameters (np x 1)              |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_LBX    | lbx    | Decision variables lower bound (nx x 1),        |
>    |               |        | default -inf.                                   |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_UBX    | ubx    | Decision variables upper bound (nx x 1),        |
>    |               |        | default +inf.                                   |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_LBG    | lbg    | Constraints lower bound (ng x 1), default -inf. |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_UBG    | ubg    | Constraints upper bound (ng x 1), default +inf. |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_LAM_X0 | lam_x0 | Lagrange multipliers for bounds on X, initial   |
>    |               |        | guess (nx x 1)                                  |
>    +---------------+--------+-------------------------------------------------+
>    | NLPSOL_LAM_G0 | lam_g0 | Lagrange multipliers for bounds on G, initial   |
>    |               |        | guess (ng x 1)                                  |
>    +---------------+--------+-------------------------------------------------+
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1sy
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/nlpsol.hpp#L128
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/nlpsol.cpp#L128-L132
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

