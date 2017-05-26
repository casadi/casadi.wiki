## Bugfixes to SUNDIALS interface
CasADi 3.1 included a refactored support for ODE/DAE sensitivity analysis. While more efficient, this also exposed some bugs that have now been fixed in the CasADi 3.2 release, including:
 * A bug affecting second order sensitivity analysis using CVODES was fixed. Cf. [#1924](https://github.com/casadi/casadi/issues/1924).
 * Segfault in IDAS Cf. [#1911](https://github.com/casadi/casadi/issues/1911).

## New features
 * Introduced differentiable exponential matrix node `expm` (requires slicot)
 * Introduced differentiable N-dimensional lookup tables: `interpolant` with 'bspline' solver.

## Changes
 * The `if_else` and `conditional` operations are now non-short-circuiting by default for both SX and MX. This means that `if_else(c,x,y)` is now equivalent to `if_else(c,x,y,False)` and not `if_else(c,x,y,True)` as before. Also note that `if_else(c,x,y,True)` is only supported for MX. Cf. [#1968](https://github.com/casadi/casadi/issues/1968).

## Improvements to C code generation
 * The generated code now follows stricter coding standards. It should now be possible to compile the code with the GCC flags `-Wall -Werror`. Cf. [#1741](https://github.com/casadi/casadi/issues/1741).