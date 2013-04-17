## Changes from version 1.6.0beta to trunk
* A python tool was added that facilitates the creation of structured data. If you find yourself pondering over indices and ordering far too often, and writing code with magic numbers and interleaving slices, consider adopting the _structure_ tool: [tutorial](http://casadi.sourceforge.net/tutorials/tools/structure.pdf), [example](https://github.com/casadi/casadi/blob/develop/examples/python/vdp_collocation2.py).

* It is required now that the MX inputs to MXFunctions be symbolic primitives. Mappings of symbolics (such as obtained with vertcat) are no longer allowed. The 'structure' tool from the above bullet makes it easy to do it correct.

* The input/output signature of NLPSolver and derived classes has changed, see [#566](https://github.com/casadi/casadi/issues/566). You can use the conversion script located at `misc/update_nlp_solver_signature.sh` to update your existing code. To run it, issue `sh <path_to_casadi>/misc/update_nlp_solver_signature.sh` in the root of the directory that needs to be updated.

* The way inputs/outputs can be identified has been [extended](https://github.com/casadi/casadi/issues/625). The new preferred way to access inputs/outputs is with strings that can be found in the [scheme part of the documentation](http://casadi.sourceforge.net/api/html/d6/dff/group__scheme__DAEInput.html):
```
f = MXFunction(daeIn(x=x,p=p),daeOut(ode=f))
f.init()
f.setInput(x_value,"x") # instead of "f.setInput(x_value,DAE_X)"
f.setInput(p_value,"p") # instead of "f.setInput(p_value,DAE_P)"
```
Although the old syntax will continue to work, we changing to the new syntax will hopefully make your code more readable. You can use the conversion script located at `misc/update_ioscheme_names.sh` to update your existing code. To run it, issue `sh <path_to_casadi>/misc/update_ioscheme_names.sh` in the root of the directory that needs to be updated. Note that the signature of the NLP solver will only be updated if the script `update_nlp_solver_signature.sh` above already has been applied.

