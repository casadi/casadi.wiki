The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [e183d21, eabdbfb, dad7d53, 9c549bd, 92b4d4d, cd1b589, 1a7f3a5, e9bc100, 995743e, c04b623, 20f6bf4, 7146788, 3f02582, f93f832]. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py symbolic.py" -memcheck
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
In python, qpsolver.py failed:
==============================
returncode:  1
Badly scaled problem

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
 Ipopt is released as open source code under the Eclipse Public License (EPL).
         For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:       50

Total number of variables............................:       50
                     variables with only lower bounds:        0
                variables with lower and upper bounds:       50
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 1.00e+02  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -7.7052359e+05 0.00e+00 5.49e-03  -1.0 4.90e+01    -  9.44e-01 1.00e+00f  1
   2 -7.7052500e+05 0.00e+00 8.25e-04  -1.0 4.80e-02    -  9.91e-01 1.00e+00f  1
   3 -7.7052500e+05 0.00e+00 1.82e-14  -1.7 3.48e-05    -  1.00e+00 1.00e+00f  1
   4 -7.7052500e+05 0.00e+00 2.01e-14  -3.8 9.55e-07    -  1.00e+00 1.00e+00f  1
   5 -7.7052500e+05 0.00e+00 1.25e-14  -5.7 7.15e-09    -  1.00e+00 1.00e+00f  1
   6 -7.7052500e+05 0.00e+00 8.30e-15  -8.6 8.87e-11    -  1.00e+00 1.00e+00f  1
   7 -7.7052500e+05 0.00e+00 1.85e-14 -12.9 1.24e-13    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -3.1449999999999996e+04   -7.7052500000000000e+05
Dual infeasibility......:   1.8549551132315421e-14    4.5446400274172791e-13
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544302826390351e-13    3.0733541924656363e-12
Overall NLP error.......:   1.2544302826390351e-13    3.0733541924656363e-12


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
Degenerate hessian
degenerate hessian: <class 'casadi.casadi.NLPQPSolver'>
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        3
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        3
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        3
                     variables with only upper bounds:        0
Total number of equality constraints.................:        1
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 5.00e-01 3.67e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.5475725e+01 1.78e-15 8.41e-01  -1.0 8.89e+00    -  5.27e-01 1.00e+00f  1
   2 -3.8346812e+01 0.00e+00 3.78e-01  -1.0 2.32e+00    -  9.31e-01 4.75e-01f  1
   3 -3.8256180e+01 0.00e+00 6.70e-16  -1.0 3.63e-02    -  1.00e+00 1.00e+00f  1
   4 -3.8372142e+01 0.00e+00 3.50e-16  -2.5 4.63e-02    -  1.00e+00 1.00e+00f  1
   5 -3.8374850e+01 0.00e+00 9.30e-16  -3.8 1.08e-03    -  1.00e+00 1.00e+00f  1
   6 -3.8374998e+01 1.78e-15 3.49e-16  -5.7 5.94e-05    -  1.00e+00 1.00e+00f  1
   7 -3.8375000e+01 1.78e-15 6.06e-17  -8.6 7.37e-07    -  1.00e+00 1.00e+00f  1
   8 -3.8375000e+01 1.78e-15 2.94e-16 -12.9 1.00e-09    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -3.8375000249999871e+01   -3.8375000249999871e+01
Dual infeasibility......:   2.9447940467491527e-16    2.9447940467491527e-16
Constraint violation....:   1.7763568394002505e-15    1.7763568394002505e-15
Complementarity.........:   1.2544336996410673e-13    1.2544336996410673e-13
Overall NLP error.......:   1.2544336996410673e-13    1.2544336996410673e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 9
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 1
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
degenerate hessian: <class 'casadi.casadi.NLPQPSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
Regression 452 test: equality constraints give wrong multipliers
equality: <class 'casadi.casadi.NLPQPSolver'>
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        6
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        1
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        3

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0 -9.3989992e-01 0.00e+00 1.18e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -9.3990004e-01 0.00e+00 1.31e+00  -1.0 3.52e-01    -  1.51e-01 1.00e-07f  2
   2 -7.2422277e+00 0.00e+00 1.61e+00  -5.7 2.38e+00    -  8.32e-03 1.00e+00f  1
   3 -7.4374997e+00 0.00e+00 1.15e+00  -5.7 1.95e-01    -  1.00e+00 4.95e-01f  1
   4 -7.4374980e+00 0.00e+00 1.84e-11  -5.7 8.49e-07    -  1.00e+00 1.00e+00f  1
   5 -7.4375000e+00 0.00e+00 1.74e-07  -8.6 1.03e-06    -  9.89e-01 1.00e+00f  1
   6 -7.4375001e+00 0.00e+00 2.51e-14  -8.6 2.43e-08    -  1.00e+00 1.00e+00h  1
   7 -7.4375001e+00 0.00e+00 2.76e-11 -12.9 1.25e-09    -  9.99e-01 1.00e+00h  1
   8 -7.4375001e+00 0.00e+00 8.88e-16 -12.9 3.24e-12    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -7.4375000874997479e+00   -7.4375000874997479e+00
Dual infeasibility......:   8.8817841970012523e-16    8.8817841970012523e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2551087854366493e-13    1.2551087854366493e-13
Overall NLP error.......:   1.2551087854366493e-13    1.2551087854366493e-13


Number of objective function evaluations             = 11
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 11
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        2
Number of nonzeros in inequality constraint Jacobian.:        4
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        0
                     variables with only upper bounds:        0
Total number of equality constraints.................:        1
Total number of inequality constraints...............:        2
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 2.00e+00 1.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -8.4000000e+00 0.00e+00 4.44e-16  -1.0 2.80e+00    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 1

                                   (scaled)                 (unscaled)
Objective...............:  -8.4000000000000004e+00   -8.4000000000000004e+00
Dual infeasibility......:   4.4408920985006262e-16    4.4408920985006262e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   0.0000000000000000e+00    0.0000000000000000e+00
Overall NLP error.......:   4.4408920985006262e-16    4.4408920985006262e-16


Number of objective function evaluations             = 2
Number of objective gradient evaluations             = 2
Number of equality constraint evaluations            = 2
Number of inequality constraint evaluations          = 2
Number of equality constraint Jacobian evaluations   = 1
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
equality: <class 'casadi.casadi.NLPQPSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
Convex dense QP with solvers: [<class 'casadi.casadi.NLPQPSolver'>, <class 'casadi.casadi.NLPQPSolver'>, <class 'casadi.casadi.OOQPSolver'>, <class 'casadi.casadi.QPOasesSolver'>, <class 'casadi.casadi.CplexSolver'>]
general_convex: <class 'casadi.casadi.NLPQPSolver'>
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        6
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        2
                variables with lower and upper bounds:        0
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        3

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0 -7.9949920e-02 0.00e+00 7.47e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.2096055e+00 0.00e+00 5.18e+00  -1.0 3.85e-01    -  1.61e-01 1.00e+00f  1
   2 -7.4588909e+00 0.00e+00 1.46e+00  -1.0 2.34e+00    -  2.86e-01 7.93e-01f  1
   3 -8.1779591e+00 0.00e+00 5.55e-01  -1.0 6.29e-01    -  1.00e+00 6.64e-01f  1
   4 -8.1668218e+00 0.00e+00 2.00e-07  -1.7 2.25e-02    -  1.00e+00 1.00e+00f  1
   5 -8.2204804e+00 0.00e+00 2.62e-04  -3.8 5.30e-02    -  9.92e-01 1.00e+00f  1
   6 -8.2222120e+00 0.00e+00 1.84e-11  -5.7 3.43e-03    -  1.00e+00 1.00e+00f  1
   7 -8.2222223e+00 0.00e+00 2.51e-14  -8.6 1.92e-05    -  1.00e+00 1.00e+00f  1
   8 -8.2222223e+00 0.00e+00 1.21e-16 -12.9 6.11e-09    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.2222222933330826e+00   -8.2222222933330826e+00
Dual infeasibility......:   1.2073935938147919e-16    1.2073935938147919e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2572658954328201e-13    1.2572658954328201e-13
Overall NLP error.......:   1.2572658954328201e-13    1.2572658954328201e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 9
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        6
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        2
                variables with lower and upper bounds:        0
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        3

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0 -7.9799920e-02 0.00e+00 7.38e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.1425397e+00 0.00e+00 4.65e+00  -1.0 3.81e-01    -  1.76e-01 1.00e+00f  1
   2 -4.9465066e+00 0.00e+00 1.39e+00  -1.0 1.78e+00    -  2.69e-01 1.00e+00f  1
   3 -5.8562944e+00 0.00e+00 1.00e-06  -1.0 6.72e-01    -  1.00e+00 1.00e+00f  1
   4 -5.9900633e+00 0.00e+00 1.55e-03  -2.5 1.04e-01    -  9.81e-01 9.71e-01f  1
   5 -5.9973603e+00 0.00e+00 1.46e-02  -3.8 4.49e-02    -  9.72e-01 1.00e+00f  1
   6 -5.9991364e+00 0.00e+00 1.50e-09  -3.8 2.31e-02    -  1.00e+00 1.00e+00f  1
   7 -5.9998052e+00 0.00e+00 7.77e-03  -5.7 1.22e-02    -  9.99e-01 9.40e-01f  1
   8 -5.9999516e+00 0.00e+00 1.84e-11  -5.7 6.78e-03    -  1.00e+00 1.00e+00f  1
   9 -5.9999861e+00 0.00e+00 1.84e-11  -5.7 3.17e-03    -  1.00e+00 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -5.9999947e+00 0.00e+00 1.84e-11  -5.7 1.52e-03    -  1.00e+00 1.00e+00f  1
  11 -5.9999992e+00 0.00e+00 3.20e-05  -8.6 8.84e-04    -  1.00e+00 9.97e-01f  1
  12 -5.9999998e+00 0.00e+00 2.52e-14  -8.6 4.45e-04    -  1.00e+00 1.00e+00f  1
  13 -6.0000000e+00 0.00e+00 2.53e-14  -8.6 2.21e-04    -  1.00e+00 1.00e+00f  1
  14 -6.0000000e+00 0.00e+00 2.55e-14  -8.6 1.09e-04    -  1.00e+00 1.00e+00f  1
  15 -6.0000000e+00 0.00e+00 2.54e-14  -8.6 5.23e-05    -  1.00e+00 1.00e+00h  1
In iteration 15, 1 Slack too small, adjusting variable bound
  16 -6.0000000e+00 0.00e+00 3.84e-08 -12.9 3.11e-05    -  1.00e+00 1.00e+00f  1
  17 -6.0000000e+00 0.00e+00 1.34e-15 -12.9 1.55e-05    -  1.00e+00 1.00e+00h  1
  18 -6.0000000e+00 0.00e+00 8.76e-16 -12.9 7.77e-06    -  1.00e+00 1.00e+00h  1
  19 -6.0000000e+00 0.00e+00 6.54e-16 -12.9 3.88e-06    -  1.00e+00 1.00e+00h  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  20 -6.0000000e+00 0.00e+00 6.78e-16 -12.9 1.94e-06    -  1.00e+00 1.00e+00h  1
  21 -6.0000000e+00 0.00e+00 1.10e-15 -12.9 9.62e-07    -  1.00e+00 1.00e+00f  1
  22 -6.0000000e+00 0.00e+00 1.12e-15 -12.9 4.67e-07    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 22

                                   (scaled)                 (unscaled)
Objective...............:  -6.0000000399996907e+00   -6.0000000399996907e+00
Dual infeasibility......:   1.1224208274651505e-15    1.1224208274651505e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   6.0955943061149579e-13    6.0955943061149579e-13
Overall NLP error.......:   6.0955943061149579e-13    6.0955943061149579e-13


Number of objective function evaluations             = 23
Number of objective gradient evaluations             = 23
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 23
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.008
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        6
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        2
                variables with lower and upper bounds:        0
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        3

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0 -7.9999920e-02 0.00e+00 7.50e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.2340700e+00 0.00e+00 5.37e+00  -1.0 3.86e-01    -  1.56e-01 1.00e+00f  1
   2 -7.2571338e+00 0.00e+00 3.08e+00  -1.0 4.15e+00    -  4.57e-01 4.29e-01f  1
   3 -9.2426017e+00 0.00e+00 9.10e-01  -1.0 1.50e+00    -  1.00e+00 6.85e-01f  1
   4 -9.2855942e+00 0.00e+00 2.00e-07  -1.7 3.16e-02    -  1.00e+00 1.00e+00f  1
   5 -9.3330795e+00 0.00e+00 1.50e-09  -3.8 2.09e-02    -  1.00e+00 1.00e+00f  1
   6 -9.3333297e+00 0.00e+00 1.85e-11  -5.7 1.46e-04    -  1.00e+00 1.00e+00f  1
   7 -9.3333334e+00 0.00e+00 2.54e-14  -8.6 1.39e-06    -  1.00e+00 1.00e+00f  1
   8 -9.3333334e+00 0.00e+00 9.54e-16 -12.9 1.88e-09    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -9.3333334266664156e+00   -9.3333334266664156e+00
Dual infeasibility......:   9.5405721905059966e-16    9.5405721905059966e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2582527612416665e-13    1.2582527612416665e-13
Overall NLP error.......:   1.2582527612416665e-13    1.2582527612416665e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 9
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        6
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0 -7.9999920e-02 0.00e+00 1.50e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.2759999e+00 0.00e+00 5.15e+00  -1.0 3.99e-01    -  1.42e-01 1.00e+00f  1
   2 -3.0174589e+01 0.00e+00 5.10e+00  -1.0 5.46e+01    -  9.44e-03 1.73e-01f  1
   3 -3.0885795e+01 0.00e+00 3.91e+00  -1.0 2.08e+00    -  2.32e-01 2.26e-01f  1
   4 -3.9811108e+01 0.00e+00 0.00e+00  -1.0 2.64e+01    -  1.00e+00 3.41e-01f  1
   5 -3.9957908e+01 0.00e+00 0.00e+00  -1.7 8.21e-02    -  1.00e+00 1.00e+00f  1
   6 -3.9999647e+01 0.00e+00 0.00e+00  -3.8 2.50e-02    -  1.00e+00 1.00e+00f  1
   7 -3.9999997e+01 0.00e+00 0.00e+00  -5.7 2.15e-04    -  1.00e+00 1.00e+00f  1
   8 -4.0000000e+01 0.00e+00 0.00e+00  -8.6 2.15e-06    -  1.00e+00 1.00e+00f  1
   9 -4.0000000e+01 0.00e+00 4.44e-16 -12.9 2.92e-09    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 9

                                   (scaled)                 (unscaled)
Objective...............:  -4.0000000399999742e+01   -4.0000000399999742e+01
Dual infeasibility......:   4.4408920985006262e-16    4.4408920985006262e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2789769243681856e-13    1.2789769243681856e-13
Overall NLP error.......:   1.2789769243681856e-13    1.2789769243681856e-13


Number of objective function evaluations             = 10
Number of objective gradient evaluations             = 10
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 10
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
general_convex: <class 'casadi.casadi.NLPQPSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
Convex sparse QP with solvers: [<class 'casadi.casadi.NLPQPSolver'>, <class 'casadi.casadi.NLPQPSolver'>, <class 'casadi.casadi.OOQPSolver'>, <class 'casadi.casadi.QPOasesSolver'>, <class 'casadi.casadi.CplexSolver'>]
general_convex: <class 'casadi.casadi.NLPQPSolver'>
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        9
Number of nonzeros in Lagrangian Hessian.............:        6

Total number of variables............................:        5
                     variables with only lower bounds:        5
                variables with lower and upper bounds:        0
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        2
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        2

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0 -6.9729931e-02 0.00e+00 5.25e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.0739794e+00 0.00e+00 5.09e+00  -1.0 6.30e-01    -  1.63e-01 1.00e+00f  1
   2 -3.5062738e+00 0.00e+00 4.32e+00  -1.0 2.71e+00    -  4.05e-01 1.71e-01f  1
   3 -5.9305692e+00 0.00e+00 1.82e+00  -1.0 1.44e+00    -  8.13e-01 5.81e-01f  1
   4 -5.8926123e+00 0.00e+00 1.00e-06  -1.0 1.78e-01    -  1.00e+00 1.00e+00f  1
   5 -6.2246232e+00 0.00e+00 2.83e-08  -2.5 2.00e-01    -  1.00e+00 1.00e+00f  1
   6 -6.2604715e+00 0.00e+00 1.50e-09  -3.8 5.93e-02    -  1.00e+00 1.00e+00f  1
   7 -6.2638774e+00 0.00e+00 1.50e-09  -3.8 1.26e-02    -  1.00e+00 1.00e+00f  1
   8 -6.2646598e+00 0.00e+00 1.85e-11  -5.7 1.33e-03    -  1.00e+00 1.00e+00f  1
   9 -6.2646693e+00 0.00e+00 2.53e-14  -8.6 1.57e-05    -  1.00e+00 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -6.2646693e+00 0.00e+00 6.11e-16 -12.9 1.11e-08    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 10

                                   (scaled)                 (unscaled)
Objective...............:  -6.2646693207685358e+00   -6.2646693207685358e+00
Dual infeasibility......:   6.1129053744221754e-16    6.1129053744221754e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2557975820069511e-13    1.2557975820069511e-13
Overall NLP error.......:   1.2557975820069511e-13    1.2557975820069511e-13


Number of objective function evaluations             = 11
Number of objective gradient evaluations             = 11
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 11
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
general_convex: <class 'casadi.casadi.NLPQPSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
Non convex dense QP with solvers: [<class 'casadi.casadi.NLPQPSolver'>, <class 'casadi.casadi.NLPQPSolver'>, <class 'casadi.casadi.OOQPSolver'>, <class 'casadi.casadi.QPOasesSolver'>, <class 'casadi.casadi.CplexSolver'>]
general_nonconvex: <class 'casadi.casadi.NLPQPSolver'>
general_nonconvex: <class 'casadi.casadi.NLPQPSolver'>
general_nonconvex: <class 'casadi.casadi.OOQPSolver'>
general_nonconvex: <class 'casadi.casadi.QPOasesSolver'>
general_nonconvex: <class 'casadi.casadi.CplexSolver'>
No A present
no A: <class 'casadi.casadi.NLPQPSolver'>
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 6.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.0339084e+01 0.00e+00 4.95e-01  -1.0 6.34e+00    -  6.10e-01 1.00e+00f  1
   2 -3.3537058e+01 0.00e+00 9.99e-16  -1.0 2.33e+00    -  1.00e+00 1.00e+00f  1
   3 -3.3899075e+01 0.00e+00 2.22e-16  -1.7 6.97e-01    -  1.00e+00 1.00e+00f  1
   4 -3.3975918e+01 0.00e+00 6.69e-16  -2.5 3.23e-01    -  1.00e+00 1.00e+00f  1
   5 -3.3993309e+01 0.00e+00 1.35e-15  -2.5 1.47e-01    -  1.00e+00 1.00e+00f  1
   6 -3.3998299e+01 0.00e+00 4.72e-16  -3.8 8.11e-02    -  1.00e+00 1.00e+00f  1
   7 -3.3999536e+01 0.00e+00 9.04e-16  -3.8 3.94e-02    -  1.00e+00 1.00e+00f  1
   8 -3.3999884e+01 0.00e+00 9.64e-16  -5.7 2.15e-02    -  1.00e+00 1.00e+00f  1
   9 -3.3999970e+01 0.00e+00 2.58e-16  -5.7 1.07e-02    -  1.00e+00 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -3.3999992e+01 0.00e+00 5.19e-16  -5.7 5.26e-03    -  1.00e+00 1.00e+00f  1
  11 -3.3999998e+01 0.00e+00 4.91e-16  -8.6 2.80e-03    -  1.00e+00 1.00e+00f  1
  12 -3.4000000e+01 0.00e+00 5.02e-16  -8.6 1.40e-03    -  1.00e+00 1.00e+00f  1
  13 -3.4000000e+01 0.00e+00 8.22e-16  -8.6 6.99e-04    -  1.00e+00 1.00e+00f  1
  14 -3.4000000e+01 0.00e+00 6.79e-16  -8.6 3.48e-04    -  1.00e+00 1.00e+00f  1
  15 -3.4000000e+01 0.00e+00 8.02e-17  -8.6 1.70e-04    -  1.00e+00 1.00e+00f  1
  16 -3.4000000e+01 0.00e+00 2.55e-16 -12.9 9.23e-05    -  1.00e+00 1.00e+00f  1
  17 -3.4000000e+01 0.00e+00 1.09e-15 -12.9 4.61e-05    -  1.00e+00 1.00e+00f  1
  18 -3.4000000e+01 0.00e+00 6.85e-16 -12.9 2.31e-05    -  1.00e+00 1.00e+00f  1
  19 -3.4000000e+01 0.00e+00 6.91e-16 -12.9 1.15e-05    -  1.00e+00 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  20 -3.4000000e+01 0.00e+00 6.85e-16 -12.9 5.76e-06    -  1.00e+00 1.00e+00f  1
  21 -3.4000000e+01 0.00e+00 6.85e-16 -12.9 2.87e-06    -  1.00e+00 1.00e+00f  1
  22 -3.4000000e+01 0.00e+00 1.09e-15 -12.9 1.41e-06    -  1.00e+00 1.00e+00f  1
  23 -3.4000000e+01 0.00e+00 5.25e-16 -13.0 6.89e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 23

                                   (scaled)                 (unscaled)
Objective...............:  -3.3999999999999858e+01   -3.3999999999999858e+01
Dual infeasibility......:   5.2545122429637045e-16    5.2545122429637045e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   3.2797549738219218e-13    3.2797549738219218e-13
Overall NLP error.......:   3.2797549738219218e-13    3.2797549738219218e-13


Number of objective function evaluations             = 24
Number of objective gradient evaluations             = 24
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
no A: <class 'casadi.casadi.NLPQPSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
No inequalities present
no inequality: <class 'casadi.casadi.NLPQPSolver'>
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        2
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        1
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 5.00e-01 2.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.3672840e+00 0.00e+00 1.65e-02  -1.0 9.44e-01    -  9.13e-01 1.00e+00f  1
   2 -3.3749975e+00 1.11e-16 3.89e-16  -1.0 5.46e-02    -  1.00e+00 1.00e+00f  1
   3 -3.3750000e+00 0.00e+00 2.39e-16  -2.5 9.85e-04    -  1.00e+00 1.00e+00f  1
   4 -3.3750000e+00 0.00e+00 4.31e-16  -3.8 1.70e-05    -  1.00e+00 1.00e+00f  1
   5 -3.3750000e+00 0.00e+00 1.87e-16  -5.7 8.99e-07    -  1.00e+00 1.00e+00f  1
   6 -3.3750000e+00 5.55e-17 1.27e-16  -8.6 1.11e-08    -  1.00e+00 1.00e+00f  1
   7 -3.3750000e+00 0.00e+00 1.30e-16 -12.9 1.51e-11    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -3.3750000000000000e+00   -3.3750000000000000e+00
Dual infeasibility......:   1.3033193678519177e-16    1.3033193678519177e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544303248067093e-13    1.2544303248067093e-13
Overall NLP error.......:   1.2544303248067093e-13    1.2544303248067093e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 8
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 1
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
no inequality: <class 'casadi.casadi.NLPQPSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
Redundant constraints
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        9
Number of nonzeros in Lagrangian Hessian.............:        6

Total number of variables............................:        3
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        3
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        3
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 3.76e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.7685894e+00 0.00e+00 8.71e+00  -1.0 1.34e+00    -  1.42e-01 1.00e+00f  1
   2 -5.3759540e+00 0.00e+00 3.43e+00  -1.0 7.85e-01    -  1.94e-01 4.76e-01f  1
   3 -5.3508986e+00 0.00e+00 7.20e-01  -1.0 2.04e-01    -  7.39e-01 1.00e+00f  1
   4 -5.6683017e+00 0.00e+00 3.33e-16  -1.0 6.37e-02    -  1.00e+00 1.00e+00f  1
   5 -5.8023065e+00 0.00e+00 7.43e-03  -2.5 7.38e-02    -  8.86e-01 1.00e+00f  1
   6 -5.8498101e+00 0.00e+00 4.44e-16  -3.8 3.48e-02    -  1.00e+00 1.00e+00f  1
   7 -5.8503790e+00 0.00e+00 4.44e-16  -5.7 3.14e-04    -  1.00e+00 1.00e+00f  1
   8 -5.8503847e+00 0.00e+00 3.61e-07  -8.6 3.13e-06    -  1.00e+00 1.00e+00f  1
   9 -5.8503847e+00 0.00e+00 5.57e-16  -8.6 3.90e-09    -  1.00e+00 1.00e+00f  1
In iteration 9, 1 Slack too small, adjusting variable bound
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -5.8503847e+00 0.00e+00 5.40e-04 -12.9 3.96e-09    -  1.00e+00 9.85e-01h  1
  11 -5.8503847e+00 0.00e+00 2.22e-16 -12.9 9.64e-12    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 11

                                   (scaled)                 (unscaled)
Objective...............:  -5.8503846663460291e+00   -5.8503846663460291e+00
Dual infeasibility......:   2.2204460492503131e-16    2.2204460492503131e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2545885761239090e-13    1.2545885761239090e-13
Overall NLP error.......:   1.2545885761239090e-13    1.2545885761239090e-13


Number of objective function evaluations             = 12
Number of objective gradient evaluations             = 12
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 12
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.

 Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E. Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E
======================================================================
ERROR: test_badscaling (__main__.QPSolverTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "qpsolver.py", line 476, in test_badscaling
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: test_degenerate_hessian (__main__.QPSolverTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "qpsolver.py", line 332, in test_degenerate_hessian
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: test_equality (__main__.QPSolverTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "qpsolver.py", line 255, in test_equality
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: test_general_convex_dense (__main__.QPSolverTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "qpsolver.py", line 86, in test_general_convex_dense
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: test_general_convex_sparse (__main__.QPSolverTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "qpsolver.py", line 174, in test_general_convex_sparse
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: test_no_A (__main__.QPSolverTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "qpsolver.py", line 429, in test_no_A
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: test_no_inequality (__main__.QPSolverTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "qpsolver.py", line 380, in test_no_inequality
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: test_redundant (__main__.QPSolverTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "qpsolver.py", line 517, in test_redundant
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


----------------------------------------------------------------------
Ran 9 tests in 0.181s

FAILED (errors=8)

==============================
04. typemaps.py
05. sparsity.py
06. integration.py
07. simulator.py
08. typemaps_futurediv.py
09. matrix.py
10. ocp.py
11. mx.py
12. nlp.py
In python, nlp.py failed:
==============================
returncode:  1
Will test WorhpSolver
Will test IpoptSolver
Will test SQPMethod
trivial <class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
trivial <class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
trivial, overconstrained
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
trivial2, overconstrained
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
trivial , overconstrained, using MX
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
degenerate optimization IPOPT
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
degenerate optimization IPOPT, overconstrained
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
trivial IPOPT, infinity bounds
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
trivial IPOPT, using MX
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
trivial IPOPT, no constraints
<class 'casadi.casadi.WorhpSolver'>

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
 Ipopt is released as open source code under the Eclipse Public License (EPL).
         For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        0

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  1.0000000e+00 0.00e+00 2.00e+00   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  4.4444445e-01 0.00e+00 1.62e+00  -5.0 1.67e+00    -  8.49e-01 1.00e+00f  1
   2  1.0294554e-04 0.00e+00 1.43e-02  -1.0 6.57e-01    -  9.53e-01 1.00e+00f  1
   3  4.1837062e-13 0.00e+00 2.42e-05  -3.3 1.01e-02    -  9.96e-01 1.00e+00f  1
   4  8.7456296e-24 0.00e+00 2.51e-08  -9.1 6.47e-07    -  9.99e-01 1.00e+00f  1
   5  3.8913290e-17 0.00e+00 2.44e-17  -6.2 6.24e-09    -  1.00e+00 1.00e+00f  1
   6  8.4323185e-23 0.00e+00 2.04e-17  -9.0 6.23e-09    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:   8.4323185147689726e-23    8.4323185147689726e-23
Dual infeasibility......:   2.0387037484116742e-17    2.0387037484116742e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   9.0909133587782574e-10    9.0909133587782574e-10
Overall NLP error.......:   9.0909133587782574e-10    9.0909133587782574e-10


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
<class 'casadi.casadi.IpoptSolver'>
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        0

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  1.0000000e+00 0.00e+00 2.00e+00   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  4.4444445e-01 0.00e+00 1.62e+00  -5.0 1.67e+00    -  8.49e-01 1.00e+00f  1
   2  1.0294554e-04 0.00e+00 1.43e-02  -1.0 6.57e-01    -  9.53e-01 1.00e+00f  1
   3  4.1837062e-13 0.00e+00 2.42e-05  -3.3 1.01e-02    -  9.96e-01 1.00e+00f  1
   4  8.7456296e-24 0.00e+00 2.51e-08  -9.1 6.47e-07    -  9.99e-01 1.00e+00f  1
   5  3.8913290e-17 0.00e+00 2.44e-17  -6.2 6.24e-09    -  1.00e+00 1.00e+00f  1
   6  8.4323185e-23 0.00e+00 2.04e-17  -9.0 6.23e-09    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:   8.4323185147689726e-23    8.4323185147689726e-23
Dual infeasibility......:   2.0387037484116742e-17    2.0387037484116742e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   9.0909133587782574e-10    9.0909133587782574e-10
Overall NLP error.......:   9.0909133587782574e-10    9.0909133587782574e-10


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
<class 'casadi.casadi.SQPMethod'>
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        0

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  1.0000000e+00 0.00e+00 2.00e+00   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  4.4444445e-01 0.00e+00 1.62e+00  -5.0 1.67e+00    -  8.49e-01 1.00e+00f  1
   2  1.0294554e-04 0.00e+00 1.43e-02  -1.0 6.57e-01    -  9.53e-01 1.00e+00f  1
   3  4.1837062e-13 0.00e+00 2.42e-05  -3.3 1.01e-02    -  9.96e-01 1.00e+00f  1
   4  8.7456296e-24 0.00e+00 2.51e-08  -9.1 6.47e-07    -  9.99e-01 1.00e+00f  1
   5  3.8913290e-17 0.00e+00 2.44e-17  -6.2 6.24e-09    -  1.00e+00 1.00e+00f  1
   6  8.4323185e-23 0.00e+00 2.04e-17  -9.0 6.23e-09    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:   8.4323185147689726e-23    8.4323185147689726e-23
Dual infeasibility......:   2.0387037484116742e-17    2.0387037484116742e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   9.0909133587782574e-10    9.0909133587782574e-10
Overall NLP error.......:   9.0909133587782574e-10    9.0909133587782574e-10


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.008
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
IPOPT min ||x||^2_2
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
rosenbrock, limited-memory hessian approx
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
rosenbrock, limited-memory hessian approx
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
rosenbrock fixed, limited-memory hessian approx
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
rosenbrock, exact hessian
<class 'casadi.casadi.WorhpSolver'>
CasADi log message: Objective function initialized
CasADi log message: Hessian function initialized
CasADi log message: WorhpInternal::evaluate
CasADi log message: WorhpInternal::checkinit - # decision vars: 2 (2 free - 0 nonfree).
CasADi log message: WorhpInternal::checkinit - # constraints:   2 (0 free - 0 nonfree).
CasADi log message: Allocating space for 3 hessian entries

 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
rosenbrock, exact hessian, constrained
Matrix<double>(rows = 2, cols = 2):
[[22,  -200 ]
 [-200,  120 ]]

<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
rosenbrock, exact hessian generated, constrained
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
rosenbrock, exact hessian generated, constrained, parametric
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
rosenbrock, exact hessian, constrained, 
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
rosenbrock, exact hessian generated
<class 'casadi.casadi.WorhpSolver'>
CasADi log message: Objective function initialized
CasADi log message: generating hessian
CasADi log message: Unconstrained Hessian function generated
CasADi log message: Hessian function initialized
CasADi log message: WorhpInternal::evaluate
CasADi log message: WorhpInternal::checkinit - # decision vars: 2 (2 free - 0 nonfree).
CasADi log message: WorhpInternal::checkinit - # constraints:   2 (0 free - 0 nonfree).
CasADi log message: Allocating space for 3 hessian entries

 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
rosenbrock, exact hessian generated, parametric
<class 'casadi.casadi.WorhpSolver'>
CasADi log message: Objective function initialized
CasADi log message: generating hessian
CasADi log message: Unconstrained Hessian function generated
CasADi log message: Hessian function initialized
CasADi log message: WorhpInternal::evaluate
CasADi log message: WorhpInternal::checkinit - # decision vars: 2 (2 free - 0 nonfree).
CasADi log message: WorhpInternal::checkinit - # constraints:   2 (0 free - 0 nonfree).
CasADi log message: Allocating space for 3 hessian entries

 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
rosenbrock, exact hessian generated, non-free x
<class 'casadi.casadi.WorhpSolver'>
CasADi log message: Objective function initialized
CasADi log message: generating hessian
CasADi log message: Unconstrained Hessian function generated
CasADi log message: Hessian function initialized
CasADi log message: WorhpInternal::evaluate
CasADi log message: WorhpInternal::checkinit - # decision vars: 2 (2 free - 0 nonfree).
CasADi log message: WorhpInternal::checkinit - # constraints:   2 (0 free - 0 nonfree).
CasADi log message: Allocating space for 3 hessian entries

 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
rosenbrock, exact hessian, parametric
<class 'casadi.casadi.WorhpSolver'>
CasADi log message: Objective function initialized
CasADi log message: Hessian function initialized
CasADi log message: WorhpInternal::evaluate
CasADi log message: WorhpInternal::checkinit - # decision vars: 2 (2 free - 0 nonfree).
CasADi log message: WorhpInternal::checkinit - # constraints:   2 (0 free - 0 nonfree).
CasADi log message: Allocating space for 3 hessian entries

 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
Scalar KINSol problem, n=0
Scalar KINSol problem, n=0, constraint
{'max_number_of_adj_dir': 64, 'number_of_adj_dir': 1, 'verbose': False, 'numeric_hessian': False, 'exact_jacobian': True, 'max_number_of_fwd_dir': 64, 'linear_solver': 'dense', 'use_preconditioner': False, 'strategy': 'none', 'store_jacobians': False, 'max_krylov': 0, 'disable_internal_warnings': False, 'numeric_jacobian': False, 'regularity_check': True, 'number_of_fwd_dir': 1, 'iterative_solver': 'gmres', 'abstol': 1e-06, 'name': 'unnamed_function', 'pretype': 'none', 'ad_mode': 'automatic', 'sparse': True, 'constraints': (-1,)}
Scalar KINSol problem, n=1
Change in X settings
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
QP
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
active LBG
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
active LBX
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
active UBG
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.
active UBX
<class 'casadi.casadi.WorhpSolver'>
 Error (WorhpInit): Could not obtain license.
 
 Unsuccessful termination: License error.

 Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
ECasADi warning: "The SQP method is under development" issued  on line 41 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
. Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E... Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E. Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E Error (License): Could not open license file.
E
======================================================================
ERROR: testIPOPT (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 74, in testIPOPT
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPT_par (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 100, in testIPOPT_par
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPTc (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 632, in testIPOPTc
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPTc2 (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 653, in testIPOPTc2
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPTcmx (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 674, in testIPOPTcmx
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPTdeg (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 696, in testIPOPTdeg
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPTdegc (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 718, in testIPOPTdegc
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPTinf (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 123, in testIPOPTinf
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPTmx (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 611, in testIPOPTmx
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPTnorm (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 567, in testIPOPTnorm
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPTrb (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 145, in testIPOPTrb
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPTrb2 (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 170, in testIPOPTrb2
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPTrbf (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 200, in testIPOPTrbf
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPTrhb (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 423, in testIPOPTrhb
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPTrhb2 (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 242, in testIPOPTrhb2
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPTrhb2_gen (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 306, in testIPOPTrhb2_gen
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPTrhb2_gen_par (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 391, in testIPOPTrhb2_gen_par
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPTrhb2_par (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 348, in testIPOPTrhb2_par
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPTrhb_gen (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 451, in testIPOPTrhb_gen
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPTrhb_gen_par (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 541, in testIPOPTrhb_gen_par
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPTrhb_gen_xnonfree (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 479, in testIPOPTrhb_gen_xnonfree
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testIPOPTrhb_par (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 510, in testIPOPTrhb_par
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testXfreeChange (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 784, in testXfreeChange
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: test_QP (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 923, in test_QP
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: test_QP2 (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 999, in test_QP2
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: test_QP2_unconvex (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 1062, in test_QP2_unconvex
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testactiveLBG (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 841, in testactiveLBG
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testactiveLBX (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 814, in testactiveLBX
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testactiveUBG (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 868, in testactiveUBG
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


======================================================================
ERROR: testactiveUBX (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 895, in testactiveUBX
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14528, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 632 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/worhp/worhp_internal.cpp"
Main: Initialisation failed. Status: LicenseError. Please set the WORHP_LICENSE_FILE environmental variable with the full path to the license file


----------------------------------------------------------------------
Ran 35 tests in 0.218s

FAILED (errors=30)

==============================
13. vectortools.py
14. fx.py
15. ad.py
16. sx.py
17. mx_jacobian_sparsity.py
Ran 17 tests, 2 fails.
make: *** [unittests_py] Error 1

```
