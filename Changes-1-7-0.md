## Changes from version 1.6.0beta to trunk

* The input/output signature of NLPSolver and derived classes has changed, see [#566](https://github.com/casadi/casadi/issues/566), you can use the conversion script located at `misc/update_nlp_solver_signature.sh` to update your existing code. To run it, issue `sh <path_to_casadi>/misc/update_nlp_solver_signature.sh` in the root of the directory that needs to be updated.

* The way inputs/outputs can be identified has been [extended](https://github.com/casadi/casadi/issues/625). The new preferred way to access inputs/outputs is with strings that can be found in the [scheme part of the documentation](http://casadi.sourceforge.net/api/html/d6/dff/group__scheme__DAEInput.html):
```
f = MXFunction(daeIn(x=x,p=p),daeOut(ode=f))
f.init()
f.setInput(x_value,"x") # instead of "f.setInput(x_value,DAE_X)"
f.setInput(p_value,"p") # instead of "f.setInput(p_value,DAE_P)"
```