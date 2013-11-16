## Changes from version 1.7.0beta to trunk

- Safer callback mechanism (#883)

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
```
@pyevaluate
def sq(f,nfwd,nadj):
  x = f.getInput()
  f.setOutput(x**2)

c = CustomFunction( sq, [sp_dense(1,1)], [sp_dense(1,1)] )
```
In C++, `CustomFunction` takes a function pointer as first argument:
`typedef void (*CustomEvaluateCPtr)(CustomFunction &f, int nfdir, int nadir, void* user_data);`

By default, CustomFunction will return an error if derivatives are requested. To enable derivatives, set the `max_number_of_fwd_dir` and/or `max_number_of_adj_dir` option to a non-zero value.

Check the [docs.casadi.org/api/html/examples.html in-doc example section] for examples.