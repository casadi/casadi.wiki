## Function::factory

* Hessian blocks are now symmetric by default instead of returning only the upper triangular part. Prefix with `:triu` to get the old behavior. Cf. [#2696](https://github.com/casadi/casadi/issues/2696).

## DaeBuilder

The dependent parameters `d` and local dependent variables `w` have been replaced by the single dependent variables `v`.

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