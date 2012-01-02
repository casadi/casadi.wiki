The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 85a0300b1bfc639bc45ca81b880db8286076baa0 -\> 3fb6ca3d27193161dfac89284dc33059d87cc23f. 
Here's the log file: 
```
== Testing started Mon, 02 Jan 2012 03:07:09 +0000 ==
make unittests_py in /test 
Error occured during 'make unittests_py' in /test.
=== begin STDERR ===
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck
Running test in python
01. matrix.py
02. nlp.py
03. misc.py
04. integration.py
05. mx.py
06. ocp.py
07. qpsolver.py
In python, qpsolver.py failed:
==============================
returncode:  1
IPOPT QP
Warning: IPOPT QP is highly experimental
okay
okay
okay there
okay here
(2x1=2|2)
okay everyzhere
okay 123
okay 4
okay 5
okay
okay

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
Ipopt is released as open source code under the Eclipse Public License (EPL).
For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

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
0 -3.0000000e+01 2.70e+01 1.20e+01   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
1 -2.2975084e+00 0.00e+00 1.47e+00   0.6 2.63e+01    -  1.00e+00 9.01e-01h  1
2 -1.1989831e+00 0.00e+00 2.91e-06  -0.5 4.25e+00    -  1.00e+00 1.00e+00h  1
3 -3.9381657e+00 0.00e+00 1.80e+00  -0.2 7.16e-01    -  6.80e-01 1.00e+00f  1
4 -8.1217025e+00 0.00e+00 1.95e-01  -1.4 1.46e+00    -  9.11e-01 9.97e-01f  1
5 -8.1752795e+00 0.00e+00 2.23e-01  -3.8 1.02e-01    -  8.77e-01 1.00e+00f  1
6 -8.2215035e+00 0.00e+00 2.30e-03  -6.5 4.50e-02    -  9.86e-01 9.90e-01f  1
7 -8.2222206e+00 0.00e+00 5.30e-06 -11.0 1.03e-03    -  9.98e-01 9.98e-01f  1
8 -8.2222223e+00 0.00e+00 2.16e-16 -11.0 2.37e-06    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.2222222933133313e+00   -8.2222222933133313e+00
Dual infeasibility......:   2.1599869550576693e-16    2.1599869550576693e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.0000099506625583e-11    1.0000099506625583e-11
Overall NLP error.......:   1.0000099506625583e-11    1.0000099506625583e-11


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 10
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.010
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
[0.666667,1.33333]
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
0  1.2000000e+02 2.70e+01 2.40e+01   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
1 -1.2766555e+00 0.00e+00 1.81e+00   0.4 2.55e+01    -  1.00e+00 9.09e-01f  1
2 -8.9923712e-01 0.00e+00 3.04e-06  -0.5 4.41e+00    -  1.00e+00 1.00e+00h  1
3 -3.5007658e+00 0.00e+00 6.38e-06  -0.2 8.24e-01    -  1.00e+00 1.00e+00f  1
4 -5.8832478e+00 0.00e+00 1.96e-07  -1.7 1.45e+00    -  1.00e+00 1.00e+00f  1
5 -5.9922690e+00 0.00e+00 2.42e-02  -4.7 9.34e-02    -  9.84e-01 8.77e-01f  1
6 -5.9988544e+00 0.00e+00 5.95e-10  -4.2 4.71e-02    -  1.00e+00 1.00e+00f  1
7 -5.9998516e+00 0.00e+00 6.49e-11  -5.2 1.86e-02    -  1.00e+00 1.00e+00f  1
8 -5.9999789e+00 0.00e+00 8.48e-12  -6.1 7.07e-03    -  1.00e+00 1.00e+00f  1
9 -5.9999971e+00 0.00e+00 1.13e-12  -6.9 2.66e-03    -  1.00e+00 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
10 -5.9999996e+00 0.00e+00 1.57e-13  -7.8 1.00e-03    -  1.00e+00 1.00e+00f  1
11 -6.0000000e+00 0.00e+00 2.22e-14  -8.7 3.77e-04    -  1.00e+00 1.00e+00f  1
12 -6.0000000e+00 0.00e+00 3.70e-15  -9.5 1.42e-04    -  1.00e+00 1.00e+00f  1
13 -6.0000000e+00 0.00e+00 5.20e-16 -10.4 5.35e-05    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 13

                                   (scaled)                 (unscaled)
Objective...............:  -6.0000000387991559e+00   -6.0000000387991559e+00
Dual infeasibility......:   5.2034026497425951e-16    5.2034026497425951e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   2.3130801382154160e-09    2.3130801382154160e-09
Overall NLP error.......:   2.3130801382154160e-09    2.3130801382154160e-09


Number of objective function evaluations             = 14
Number of objective gradient evaluations             = 14
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 15
Number of equality constraint Jacobian evaluations   = 0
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
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
OOQP
QPOases not tested

.CasADi warning: "nan in decision variables. You probably need to do a solver.reInit() call before evaluate()." issued  on line 150 of file "/home/jg/programs/casadi/trunktester/testbed/interfaces/ooqp/ooqp_internal.cpp". 
CasADi warning: "Module "Solve" returned flag "MAX_ITS_EXCEEDED". Consult OOQP documentation." issued  on line 359 of file "/home/jg/programs/casadi/trunktester/testbed/interfaces/ooqp/ooqp_internal.cpp". 
F.
======================================================================
FAIL: test_OOQPsmall (__main__.QPSolverTests)
----------------------------------------------------------------------
Traceback (most recent call last):
File "qpsolver.py", line 56, in test_OOQPsmall
self.assertRaises(Exception,lambda : solver.evaluate())
AssertionError: Exception not raised

----------------------------------------------------------------------
Ran 3 tests in 0.079s

FAILED (failures=1)

==============================
08. ad.py
09. typemaps.py
10. sx.py
11. tools.py
12. fx.py
13. sparsity.py
14. mx_jacobian_sparsity.py
Ran 14 tests, 1 fails.
=== end STDOUT ===
make unittests_oct in /test 
make examples_indoc_py in /test 
make examples_indoc_oct in /test 
make examples_indoc_cpp in /test 
make tutorials in /test 
make examples_code_py in /test 
make examples_code_cpp in /test 
== Testing ended Mon, 02 Jan 2012 03:41:20 +0000 ==

