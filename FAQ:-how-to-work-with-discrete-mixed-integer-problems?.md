Use the `discrete` option to specify which of your decision variables is discrete.
As value of the option, use a vector of booleans (Matlab) or list of booleans (Python).
This list/vector needs to be as long as there are (scalarized) decision variables.

For example, to have a binary variable $x$, set constraints $0 <= x <= 1$ and make the corresponding entry of 'discrete' true. 

Supported plugins, as of 3.5.1:

Nlpsol:

* Bonmin
* Knitro

Conic/qpsol:

* Cplex
* Gurobi
* Mosek
* CbC

Python example:
```python
from casadi import*

x = MX.sym("x")
y = MX.sym("y")

solver = nlpsol("solver", "bonmin", {"x": vertcat(x,y), "f": (x-1.3)**2+(y-1.4)**2},{"discrete": [True,False]})
res = solver(x0=0)
print(res["x"])
```

Matlab example:

```matlab
import casadi.*

x = MX.sym('x');
y = MX.sym('y');

prob = struct;
prob.x = [x;y];
prob.f = (x-1.3)^2+(y-1.4)^2;

opts = struct;
opts.discrete = [true false];

solver = nlpsol('solver', 'bonmin', prob, opts);

res = solver('x0',0);
res.x
```

The 'discrete' option can be automatically constructed using a cell array of discrete variables as input:
```
discrete = {x};
opts.discrete = which_depends(vertcat(discrete{:}),opti.x); % veccat would be more appropriate but is currently only available in Python
```

For more elaborate examples, see:
 * https://github.com/casadi/casadi/blob/3.5.3/docs/examples/python/lotka_volterra_minlp.py
 * https://github.com/casadi/casadi/blob/master/docs/examples/matlab/lotka_volterra_minlp.m


If you use `opti` (as of CasADi 3.6.6, you can let the `discrete` option be generated automatically, by calling `opti.set_domain(x, 'integer')`.
Prior to this version, construct and pass the `discrete` option. Pass it in the option struct/dictionary when declaring 'opti.solver'.
The decision variables passed on to nlpsol/qpsol internally are in the order of `opti.variable` declarations.


Set membership constraints like $s \in p$ can be encoded with the help of a binary vector $b$ of the same length of $p$, a constraint $\sum b=1$, and an inner product $s=b.p$. Some solvers interfaces support a more efficient way to encode a binary vector that sums to one: special ordered sets of type 1. E.g. bonmin interface has `sos1_groups` option. CBC, CPLEX, Gurobi interfaces have `sos_groups` options.
