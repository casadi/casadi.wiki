Parameters are symbols in your formulas (like `MX.sym` or `SX.sym`), but they are not optimized. They have a fixed value during optimization, so they are not decision variables.

Then what for, why don't we just put there a constant, like 2.3? 

We use them if we want to solve an optimization problem multiple times, but we want to change some numbers in the problem formulation in between running the optimization again and again.  

An alternative would be to specify the equations every time again with different constants, but then CasADi would need to rebuild (and possibly JIT compile again) the flowgraph for the formulas. That takes time, and we want to avoid wasting the CPU time for that.   

## Examples

Parameters can be used, e.g., with the `nlpsol` interface:

```
parameters_symbolic = MX.sym('p',3) 
parameters_actual_values = DM([1, 2, 3])
nlpsol_problem_definition = {'f': objective, 'x': decision_variables, 'p': parameters_symbolic}
solver = nlpsol('solver', 'ipopt', nlpsol_problem_definition)
solver(p=parameters_actual_values)   
```

Or the `Opti` interface:

```
r = opti.parameter();
# ... 
opti.set_value(r,3.0) #we set the value of the parameter to 3.0
sol = opti.solve(); #that will be taken account during the solution
```

The full Opti example is available [here](https://web.casadi.org/blog/opti/). 

Note: even though the examples above don't show this yet, the whole parameter thing only makes sense if you want to solve the problem again and again. Like:
```
for my_parameter in [1,2,3]:
   solver(p=my_parameter)
```

## Concrete applications

For example, in MPC you can make the initial state of the system a `parameter` that you input based on the measurements from the actual system, or from state estimation. 


