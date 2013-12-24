## Changes from version 1.7.0beta to trunk

### Safer callback mechanism (#883)

Callbacks for nlps are now made as follows in Python:
```python
@pycallback
def simplecallback(f):
  print "====Hey, I'm an iteration===="
  print "X_OPT = ", f.getOutput("x")
  print f.getStat("iteration")

solver = IpoptSolver(nlp)
solver.setOption("iteration_callback",simplecallback)
```
In C++, `solver.setOption("iteration_callback",c)` with `c` a function pointer:
`typedef int (*CallbackCPtr)(FX &f, void* user_data);`

`CFunction` is replaced by `CustomFunction`. `PyFunction` is dropped but its functionality is preserved as follows:
```python
@pyevaluate
def sq(f,nfwd,nadj):
  x = f.getInput()
  f.setOutput(x**2)

c = CustomFunction( sq, [sp_dense(1,1)], [sp_dense(1,1)] )
```
In C++, `CustomFunction` takes a function pointer as first argument:
`typedef void (*CustomEvaluateCPtr)(CustomFunction &f, int nfdir, int nadir, void* user_data);`

By default, CustomFunction will return an error if derivatives are requested. To enable derivatives, set the `max_number_of_fwd_dir` and/or `max_number_of_adj_dir` option to a non-zero value.

Check the [in-doc examples](docs.casadi.org/api/html/examples.html).
### Call/eval arguments are more strict now. Previously, one could call `call` or `eval` on `FX` with a vector of size smaller than the number of inputs of the function. This has been removed. You are strongly encouraged to use IOScheme helpers syntax in all cases.

e.g.

Do not use:
```python
integrator.call([x0,p])
```
But use:
```python
integrator.call(integratorIn(x0=x0,p=p))
```
### Custom IOscheme helpers, improved
There is now a cleaner mechanism to define your own IOScheme helpers:
```python
from casadi import *
farmIn = IOScheme(["sheep","wolves"])

x = ssym("x")
y = ssym("y")

f = SXFunction(farmIn(sheep=x,wolves=y),[x/y])
f.init()

f.setInput(12,"sheep")

```
