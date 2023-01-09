## Solvers
* nlpsol/Opti.solver can now take an option 'detect_simple_bounds' (default False) that will promote general constraints to simple bounds (lbx/ubx).

## Operations
* Added Common Subexpression Elimination [#1540](https://github.com/casadi/casadi/issues/1540) for MX and SX.
  CasADi can now efficiently eliminate redundant computation by inspecting an expression graph and removing redundant nodes.

Before, CasADi internals would avoid introducing redundant nodes during operations on a given expression, but the user was responsible to avoid duplication when constructing that expression.

There is a function `cse()` that you may apply to expressions:
```python
x = MX.sym('x')

# User responsibility
sx = sin(x)
y = sqrt(sx)+sx # MX(@1=sin(x), (sqrt(@1)+@1))

# cse
y = sqrt(sin(x))+sin(x) # MX((sqrt(sin(x))+sin(x)))
y = cse(y) # MX(@1=sin(x), (sqrt(@1)+@1))
```
There is a boolean option `cse` that may be used when constructing a `Function`:
```python
x = MX.sym('x')

f = Function('f',[x],[sqrt(sin(x))+sin(x)],{"cse":True})
f.disp(True)
```

```
f:(i0)->(o0) MXFunction
Algorithm:
@0 = input[0][0]
@0 = sin(@0)
@1 = sqrt(@0)
@1 = (@1+@0)
output[0][0] = @1
```

The technique scales favorably for large graphs.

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