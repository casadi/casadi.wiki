* MX and SX Functions, Nlpsol can be serialized now (https://github.com/casadi/casadi/issues/308).

A consequence is that serialization-based parallelization is now possible:

Python's `multiprocessing` (cfr https://github.com/casadi/casadi/issues/1942): 
```python
from casadi import *
from multiprocessing import Pool

x = MX.sym("x")
f = Function("f",[x],[x**2])

p = Pool(3)
print(p.map(f, [1, 2, 3]))
```
Matlab's `parfor` (cfr https://github.com/casadi/casadi/issues/1736): 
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
  
* Conic/qpsol interface extended for semidefinite programming and SOCP 
  * Supported solvers: Gurobi
* CLP interface now accepts options.
* QRQP solver codegenerates now. This means that embedded MPC with CasADi is now more practical.

`FunctionInternal::finalize` no longer takes options dict.