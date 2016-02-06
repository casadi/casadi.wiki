## Interfaces:
 * An interface to the GUROBI for solving mixed-integer QPs has been added
 * The CPLEX interface now supports mixed-integer QPs
 * qpOASES has been updated to latest version, 3.2

## Fewer Function classes:
Functions inheriting from the `Function` base class have been removed from the public API. Only the `Function` itself remains. Instead of calling the constructors of these classes, the user needs to call a function which returns a `Function` instance. [#1585](https://github.com/casadi/casadi/issues/1585). Classes affected:
 * `SXFunction`: Call the constructor of the `Function` class instead. In practice this means renaming `SXFunction` -> `Function`
 * `MXFunction`: Call the constructor of the `Function` class instead. In practice this means renaming `MXFunction` -> `Function`
 * `NlpSolver` -> `nlpsol` (function that returns a `Function` instance)
 * `Integrator` -> `integrator` (function that returns a `Function` instance)
 * `ImplicitFunction` -> `rootfinder` (function that returns a `Function` instance)
 * `QpSolver` -> `qpsol` (function that returns a `Function` instance)