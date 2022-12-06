## Solvers
* nlpsol/Opti.solver can now take an option 'detect_simple_bounds' (default False) that will promote general constraints to simple bounds (lbx/ubx).

## Operations
* Added Common Subexpression Elimination [#1540](https://github.com/casadi/casadi/issues/1540) for MX and SX.
  CasADi can now efficiently eliminate redundant computation by inspecting an expression graph and removing redundant nodes.


Added SX/MX/DM operations [#1595](https://github.com/casadi/casadi/issues/1595):
* `hypot(x,y) = sqrt(x*x+y*y)`
* `log1p(x) = log(1+x)`
* `expm1(x) = exp(x-1)`

* AD rule of `fmin/`fmax` is now symmetric:
```jacobian(fmin(x,y),vertcat(x,y))``` used to be [1 0] for x==y. Now yields [0.5 0.5].
* Added codegeneration and AD rules for `mmin`/`mmax`

* Added `logsumexp` which behaves like `log(sum(exp(x)))` but is numerically more accurate (and no overflow issues).

## Function::factory

* Hessian blocks are now symmetric by default instead of returning only the upper triangular part. Prefix with `:triu` to get the old behavior.
* Multiple Jacobian and/or Hessian blocks can now be calculated more efficiently. Rather than calculating the blocks separately, calculation is done for multiple blocks at once, whenever possible.

Cf. [#2696](https://github.com/casadi/casadi/issues/2696).

## DaeBuilder

* The dependent parameters `d` and local dependent variables `w` have been replaced by the single dependent variables `v`.
* The DaeBuilder::create function has been reimplemented and now uses the updated Function::factory support (above).


## Triangular solve triangular solve nodes in MX

MX how has atomic support for solving upper and lower triangular linear systems without allocating any linear solver instance. The operation handles the case with unity diagonal separately for efficiency and supports C code generation. To use the feature, call `casadi.solve(A, b)` (Python or MATLAB/Octave)
```python
# Python
import casadi
A = casadi.MX.sym('A', casadi.Sparsity.upper(2))
b = casadi.MX.sym('b', 2)
x = casadi.solve(A, b)
```
```c++
// C++
casadi::MX A = casadi::MX::sym("A", casadi::Sparsity::upper(2));
casadi::MX b = casadi::MX::sym("b", 2);
casadi::MX x = solve(A, b);  // for argument-dependent lookup, alternatively casadi::MX::solve(A, b) for static function
```
Cf. [#2688](https://github.com/casadi/casadi/issues/2688).

## DAE index reduction support (Pantelides structural algorithm)
See https://github.com/casadi/casadi/blob/3.6.0/docs/examples/python/dae_reduced_index.py

## Bugfixes
 * Eigen-reflect/eigen-clip incorrect [#2896](https://github.com/casadi/casadi/issues/2896)
 * Avoid truncation in printing [#2452](https://github.com/casadi/casadi/issues/2452)

# Plugin versions
| software        | version  | library | license env | build env  |
| ------------- |:-------------:| -----:|---:| -----:|
| osqp      | 0.6.2 | shipped | / | / |
| HPIPM     | b140f36 | shipped | / | / |
| BLASFEO     | edf92b3 | shipped | / | / |