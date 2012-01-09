The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was ed339783fa86e2bb017b242ce380065fb62f0f8c -\> a817a7488e65b4fa463eb150206a6b2a78b0d32f. 
Here's the log file: 
```
== Testing started Mon, 09 Jan 2012 20:25:01 +0000 ==
make unittests_py in /test 
make unittests_oct in /test 
make examples_indoc_py in /test 
Error occured during 'make examples_indoc_py' in /test.
=== begin STDERR ===
make: *** [examples_indoc_py] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py '../documentation/examples'
Running test in ../documentation/examples
01. _temp.py
02. expand.py
03. pyfunction.py
04. parallelizer.py
05. printme.py
06. limitPrinting.py
07. dotdraw.py
08. tolerance.py
09. jacobian.py
10. simulator.py
11. controlsimulator.py
12. idas.py
13. createParent.py
14. veccat.py
15. mapping.py
16. symbolicsubstitution.py
17. ssym.py
18. jacSparsity.py
19. SXFunction_constr_py.py
20. generateCode.py
21. countNodes.py
22. callback.py
In ../documentation/examples/solvers, callback.py failed:
==============================
returncode:  1

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
Ipopt is released as open source code under the Eclipse Public License (EPL).
For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        2
Number of nonzeros in Lagrangian Hessian.............:        0

Total number of variables............................:        2
variables with only lower bounds:        0
variables with lower and upper bounds:        2
variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
inequality constraints with only lower bounds:        0
inequality constraints with lower and upper bounds:        1
inequality constraints with only upper bounds:        0

====Hey, I'm an iteration====
X_OPT =  [0,0]
{'ls_trials': 0, 'alpha_pr': 0.0, 'iter': 0, 'd_norm': 0.0, 'inf_pr': 0.0, 'mu': 1.0, 'alpha_du': 0.0, 'regularization_size': 0.0, 'inf_du': 1.3333333333333335}
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
0  1.0000000e+00 0.00e+00 1.33e+00   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
====Hey, I'm an iteration====
X_OPT =  [0.0911458,-0.0130208]
{'ls_trials': 5, 'alpha_pr': 0.0625, 'iter': 1, 'd_norm': 1.4583333370659721, 'inf_pr': 0.0, 'mu': 1.0000000099999999e-05, 'alpha_du': 0.8640007548552049, 'regularization_size': 0.0, 'inf_du': 2.533082680648201}
1  8.7150594e-01 0.00e+00 2.53e+00  -5.0 1.46e+00    -  8.64e-01 6.25e-02f  5
====Hey, I'm an iteration====
X_OPT =  [0.313197,0.034908]
{'ls_trials': 3, 'alpha_pr': 0.25, 'iter': 2, 'd_norm': 1.079921628645075, 'inf_pr': 5.551115123125783e-17, 'mu': 0.046144763897465566, 'alpha_du': 1.0, 'regularization_size': 0.0, 'inf_du': 10.600115499916955}
2  8.7092715e-01 0.00e+00 1.06e+01  -1.3 1.08e+00    -  1.00e+00 2.50e-01f  3
====Hey, I'm an iteration====
X_OPT =  [0.243811,0.073235]
{'ls_trials': 1, 'alpha_pr': 1.0, 'iter': 3, 'd_norm': 0.06938674504225457, 'inf_pr': 5.551115123125783e-17, 'mu': 0.005011223846659817, 'alpha_du': 1.0, 'regularization_size': 0.0, 'inf_du': 2.8245042702597303}
3  5.9084251e-01 0.00e+00 2.82e+00  -2.3 6.94e-02    -  1.00e+00 1.00e+00f  1
====Hey, I'm an iteration====
X_OPT =  [0.30945,0.0935659]
{'ls_trials': 1, 'alpha_pr': 1.0, 'iter': 4, 'd_norm': 0.08597059055104965, 'inf_pr': 5.551115123125783e-17, 'mu': 9.705762196786824e-05, 'alpha_du': 1.0, 'regularization_size': 0.0, 'inf_du': 0.5934740289524413}
4  4.7734004e-01 0.00e+00 5.93e-01  -4.0 8.60e-02    -  1.00e+00 1.00e+00f  1
====Hey, I'm an iteration====
X_OPT =  [0.376383,0.123765]
{'ls_trials': 3, 'alpha_pr': 0.25, 'iter': 5, 'd_norm': 0.3885265266033985, 'inf_pr': 0.0, 'mu': 2.733214067594861e-06, 'alpha_du': 1.0, 'regularization_size': 0.0, 'inf_du': 2.869035343533705}
5 Iterations, that is quite enough!
5  4.2093574e-01 0.00e+00 2.87e+00  -5.6 3.89e-01    -  1.00e+00 2.50e-01f  3

Number of Iterations....: 5

                                   (scaled)                 (unscaled)
Objective...............:   4.2093574022862934e-01    4.2093574022862934e-01
Dual infeasibility......:   2.8690353435337048e+00    2.8690353435337048e+00
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   7.9904915826230810e-06    7.9904915826230810e-06
Overall NLP error.......:   2.8690353435337048e+00    2.8690353435337048e+00


Number of objective function evaluations             = 16
Number of objective gradient evaluations             = 6
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 16
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 6
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.020
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Stopping optimization at current point as requested by user.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.

Traceback (most recent call last):
File "callback.py", line 57, in <module>
from pylab import figure, subplot, contourf, colorbar, draw, show, plot, title
ImportError: cannot import name subplot

==============================
23. ipopt.py
24. exacthessian.py
25. KinsolSolver.py
26. LinearSolver.py
27. minmax.py
28. minmax.py
Ran 28 tests, 1 fails.
=== end STDOUT ===
make examples_indoc_oct in /test 
make examples_indoc_cpp in /test 
make tutorials in /test 
make examples_code_py in /test 
make examples_code_cpp in /test 
== Testing ended Mon, 09 Jan 2012 21:11:54 +0000 ==

