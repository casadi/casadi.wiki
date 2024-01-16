# Learning by example

A good step towards setting a custom Hessian is first querying what input/output scheme the solver is expecting. Indeed this may change between solver plugins. After solving the problem in a normal fashion, find a Function name in the time printout (print_time True option) that looks like a Hessian, e.g. `nlp_hess_l`. Then, inspect `solver.get_function('nlp_hess_l')` or `opti.debug.casadi_solver.get_function('nlp_hess_l')` to get a first idea.

The input scheme of a custom Hessian could look like:
 * `x`: the decision variables
 * `p`: fixed parameters of the problem
 * `lam_f`: a scalar quantity that scales the contribution of the objective into the Hessian of the Lagrangian
 * `lam_g`: multipliers associated with constraints

The output of a custom Hessian is solver-specific. For Ipopt, only a triangular part is needed (hence `triu` in the above example), while for `sqpmethod`, the full Hessian is required.

A custom Hessian that does the same as the default one would be:
`hessian(lam_f*f + dot(lam_g, g), x)`


# Gauss-Newton example

In practice, you may want to use e.g. a Gauss-Newton Hessian approximation that will reduce the computational burden if calculating the exact Hessian is too expensive in your use case. 

You can find an example on how to do that here:

https://github.com/casadi/casadi/blob/master/docs/examples/matlab/sysid_gauss_newton.m 

This function is called from:

https://github.com/casadi/casadi/blob/master/docs/examples/matlab/sysid.m

The key thing here is:

In this case we have a least squares objective, where `e` contains the residuals. `V` contains all the decision variables. Our objective was previously defined as `0.5*sumsqr(e)`. Then the Hessian approximation is defined like this:

```matlab
J = jacobian(e,V);
H = triu(J'*J);
sigma = casadi.MX.sym('sigma');
  
io = struct;
io.x = V;
io.lam_f = sigma;
io.hess_gamma_x_x = sigma*H;
  
opts = struct;
hessLag = casadi.Function('nlp_hess_l',io,{'x','p','lam_f','lam_g'}, {'hess_gamma_x_x'},opts);
opts.hess_lag = hessLag;
solver = casadi.nlpsol('solver','ipopt', nlp, opts);
```

