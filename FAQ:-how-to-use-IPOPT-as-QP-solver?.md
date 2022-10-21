useful options:

```
opts.jit = true;
opts.compiler = 'shell';
opts.jit_options.compiler = 'gcc';
opts.jit_options.flags = {'-O0'};
opts.qpsol = 'nlpsol';
opts.qpsol_options.nlpsol = 'ipopt';
opts.qpsol_options.nlpsol_options.ipopt.tol = 1e-7;
opts.qpsol_options.nlpsol_options.ipopt.tiny_step_tol = 1e-20;
opts.qpsol_options.nlpsol_options.ipopt.fixed_variable_treatment = 'make_constraint';
opts.qpsol_options.nlpsol_options.ipopt.hessian_constant = 'yes';
opts.qpsol_options.nlpsol_options.ipopt.jac_c_constant = 'yes';
opts.qpsol_options.nlpsol_options.ipopt.jac_d_constant = 'yes';
opts.qpsol_options.nlpsol_options.ipopt.accept_every_trial_step = 'yes';
opts.qpsol_options.nlpsol_options.ipopt.mu_init = 1e-3;

opts.qpsol_options.nlpsol_options.ipopt.print_level = 0;
%opts.qpsol_options.nlpsol_options.print_time = false;
opts.qpsol_options.nlpsol_options.ipopt.linear_solver = 'ma27';
opts.qpsol_options.print_time = true;
```

But see also: [[FAQ: Ipopt is for nonlinear programming (NLP). Can I use it also for LLS, NLS, QP, etc. problems?]]
