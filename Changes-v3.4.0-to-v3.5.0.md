Sort changes vs new features



# Serialize/deserialize
 * CasADi Functions can be serialized now ([#308](https://github.com/casadi/casadi/issues/308)).
```
f.save('f.casadi')            % Dump any CasADi Function to a file
f = Function.load('f.casadi') % Loads back in
``
 * Pickling/Matlab saving of objects with CasADi Function members works transparently
 * Serialization means you can easily share models/solvers between Matlab/Python/C++
 * Serialization means that a new type of parallelization is now possible:

Python's `multiprocessing` (cfr [#1942](https://github.com/casadi/casadi/issues/1942)): 
```python
from casadi import *
from multiprocessing import Pool

x = MX.sym("x")
f = Function("f",[x],[x**2])

p = Pool(3)
print(p.map(f, [1, 2, 3]))
```
Matlab's `parfor` (cfr [#1736](https://github.com/casadi/casadi/issues/1736)): 
```matlab
import casadi.*

x = MX.sym('x');
f = Function('f',{x},{x^2});

y = zeros(5,1); 
parfor i=1:5
  y(i) = full(f(i));
end

y'
```

# Expressions
 * `MX` supports slicing with `MX` now (symbolic indexing).
 * Issue [#2364](https://github.com/casadi/casadi/issues/2364): 
   - **breaking**: `veccat` of an empty list now returns `0-by-1` instead of `0-by-0`.
   - `jtimes` output dimensions have changed when any of the arguments is empty.
   - NLP function object's 'lam_p' is now `0-by-1` in case of missing parameters.

# Interpolation functionality
 * Support for parametric (=changeable only, but not differentiable) grid and/or coefficients for linear/spline interpolation
   * for `interpolant`, new constructors where added that takes dimensions instead of concrete vectors
 * Support for symbolic grid and coefficients for linear interpolation (set `inline` option to true).

# CasADi Functions
 * Options `always_inline` and `never_inline` were added
 * Options `is_diff_in` and `is_diff_out`
 * `map` with reduce arguments now has an efficient implementation (no copying/repmat)
 * All CasADi Functions support timing information now (`print_time` default ON for QP and NLP solvers). Use `record_time` to make timings available through `f.stats()` without printing them.
 * Low-overhead Callback eval support was [changed](https://github.com/casadi/casadi/issues/2271) to `eval_buffer`
 * You can now evaluate CasADi Functions from C (example `c_api_usage.cpp`) without requiring code-generation. This makes it possible to embed CasADi computations in Fortran, Julia, FMI, ...
   

# Python specific
 * Overhead-less CasADi Function evaluation API [added](https://github.com/casadi/casadi/commit/3e9919e9195e8f057d09cd9bcc4f7fa59e6fc104#diff-ad1e1bf2c8d8bef2a0f3b3b85331ffd0R2491) through Python memoryviews
 * Similar functionality in Callbacks

# Matlab/Octave specific (!may affect your existing code)
  * `a(:)=b` now behaves like Matlab builtin matrices when `a` is a CasADi matrix. Before, only the first column of `a` would be touched by this statement. ([#2363](https://github.com/casadi/casadi/issues/2363))
  * Fixed bug where `MX` constructor treated a numeric row vector as column vector. Now `size(MX(ones(1,4)))` returns `(1,4)` as expected. ([#2366](https://github.com/casadi/casadi/issues/2366))
  * Can now use spy directly on `DM`,`MX`,`SX`
  * Fixed bug where `MX(a-matlab-row-vector)` produced a CasADi column vector

# Opti
 * Using Opti together with `max_iter` is more natural now: use `solve_limited()` to avoid exceptions to be raised when iterations or time runs out. No need to try/catch.
 * One can now easily obtain a parametric solution as a CasADi Function from an Opti instance:
```python
opti = Opti()
x = opti.variable()
y = opti.variable()
p = opti.parameter()
      
opti.minimize(y**2+sin(x-y-p)**2)
opti.subject_to(x+y>=1)
      
opti.solver(nlpsolver,nlpsolver_options)

F = opti.to_function("F",[x,p,opti.lam_g],[x,y])
      
r = F(0,0.1,0)
```
  * Opti supports conic problems now: `Opti('conic')`

# Code-generation
 * Codegen API has changes related to thread-local memory:
   * `void* mem` changed to `int mem`
   * `alloc_mem`, `init_mem`, `free_mem` have been purged. `checkout` and `release` replace them.
```
  int mem = checkout();
  eval(arg, res, iw, w, mem);
  release(mem);
```
 * Codegen 'CODEGEN_PREFIX' has been renamed to 'CASADI_CODEGEN_PREFIX'
 * QP solvers (QRQP, OSQP) and SqpMethod codegenerate now. This means that embedded MPC with CasADi is now more practical.
 * Runge-Kutta and Collocation Integrator objects can be inlined into code-generatable MX Function with the 'simplify' option.



# Solvers
 * WORHP was bumped to v1.13
 * SNOPT was bumped to v7.7
 * SuperSCS (conic solver) was added
 * OSQP (QP solver) was added
 * CBC (LP solver) was added
 * SQP Method
   * `regularize_margin` option was added
   * `regularize` (bool) option was removed. To get the effect of `regularize=true`, specify `convexify_strategy='regularize'`. Other strategies include clipping eigenvalues.
   * line search was reverted from a custom designed thing, to standard textbook L1
 * CPLEX and Gurobi got support for sos constraints
 * Conic/qpsol interface extended for semidefinite programming and SOCP 
   * Solvers supporting SOCP: `Gurobi`, `SuperSCS`, `CPLEX`

* CLP interface now accepts options.
* Sundials was patched to fully support multi-threading
* `FunctionInternal::finalize` no longer takes options dict.
* Newton Rootfinder now supports a `line_search` option (default ON) 
* Rootfinder now throws an exception by default ('error_on_fail' option true) when failing to converge


# Convenience tools
* Debugging facilities:
  - Function options `print_in`/`print_in` print inputs/outputs when numerically evaluating a function
  - Function option `dump_in`/`dump_out` dumps to the file system
  - Function option `dump` dumps the function itself (loadable with `Function.load`)
* `DM.from_file` and `DM.to_file` with a `MatrixMarket` and  `txt` support
* Helping interaction with codegen with `main=true`: `Function.generate_in`/`Function.nz_from_in`/`Function.nz_to_in` to help creating input text files.
* `Function.convert_in`/`Function.convert_out` to switch between list and dictionary arguments/results