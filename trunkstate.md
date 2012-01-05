The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was eaac3aeb73159ec773cf600459fccb7d918c4f08 -\> e3013ada91661379dea476524a89f99d657b8fb1. 
Here's the log file: 
```
== Testing started Thu, 05 Jan 2012 22:01:50 +0000 ==
make unittests_py in /test 
Error occured during 'make unittests_py' in /test.
=== begin STDERR ===
make: *** [unittests_py] Error 1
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
In python, ocp.py failed:
==============================
returncode:  1
CasADi multiple shooting class: simple example

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
Ipopt is released as open source code under the Eclipse Public License (EPL).
For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

This is Ipopt version 3.10.1, running with linear solver ma57.

Starting derivative checker for first derivatives.

* jac_g [    0,    1] =  3.0901699742479971e-01 v  ~  3.0454087029951893e-01  [ 4.476e-03]
* jac_g [    1,    1] =  9.5105651506085220e-01 v  ~  9.5462642235588646e-01  [ 3.570e-03]
* jac_g [    2,    1] = -1.6054830526796501e-02 v  ~ -1.4883827503808789e-02  [ 1.171e-03]

Derivative checker detected 3 error(s).

Number of nonzeros in equality constraint Jacobian...:      291
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        0

Total number of variables............................:       80
variables with only lower bounds:        0
variables with lower and upper bounds:       20
variables with only upper bounds:        0
Total number of equality constraints.................:       60
Total number of inequality constraints...............:        0
inequality constraints with only lower bounds:        0
inequality constraints with lower and upper bounds:        0
inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
0 -0.0000000e+00 9.51e-01 1.06e-01   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
1 -1.9449045e-02 3.05e-08 2.40e-01  -6.0 1.00e+00    -  9.31e-01 1.00e+00h  1
2 -2.2831151e-01 1.72e-08 2.17e-01  -2.0 2.15e-01    -  9.29e-01 1.00e+00f  1
3 -3.0854432e+00 1.51e-08 1.64e-01  -1.0 3.12e+01    -  2.42e-01 9.14e-02f  1
4 -3.6573257e+00 1.31e-08 2.87e-02  -1.8 1.66e+00    -  8.25e-01 3.44e-01f  1
5 -3.9723498e+00 1.48e-08 2.02e-04  -2.7 6.30e-01    -  9.93e-01 9.43e-01f  1
6 -3.9928031e+00 2.93e-10 2.04e-02  -8.8 2.06e-02    -  9.87e-01 1.00e+00f  1
7 -3.9985294e+00 4.39e-10 2.17e-09  -6.0 4.34e-02    -  1.00e+00 4.85e-01f  1
8 -4.0000000e+00 6.90e-12 1.13e-10 -10.4 1.47e-03    -  9.99e-01 1.00e+00f  1
9 -4.0000003e+00 9.66e-15 1.79e-12 -11.0 2.85e-07    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 9

                                   (scaled)                 (unscaled)
Objective...............:  -4.0000002721777443e+00   -4.0000002721777443e+00
Dual infeasibility......:   1.7859642327011810e-12    1.7859642327011810e-12
Constraint violation....:   9.6589403142388619e-15    9.6589403142388619e-15
Complementarity.........:   1.0000032046631714e-11    1.0000032046631714e-11
Overall NLP error.......:   1.0000032046631714e-11    1.0000032046631714e-11


Number of objective function evaluations             = 10
Number of objective gradient evaluations             = 10
Number of equality constraint evaluations            = 10
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 10
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.160
Total CPU secs in NLP function evaluations           =      0.060

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0.21 s.
time spent in eval_jac_g: 0.04 s.
time spent in eval_h: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
CasADi multiple shooting class
JModelica XML parsing
Parsing XML ...
Adding binding equations.
WARNING: addIntegrandObjectiveFunctionNo integrand objective function
... parsing complete after 0 seconds
eliminateDependent ...
... eliminateDependent complete after 0 seconds.
Sorting DAE
['__class__', '__copy__', '__deepcopy__', '__delattr__', '__deref__', '__dict__', '__doc__', '__format__', '__getattr__', '__getattribute__', '__hash__', '__init__', '__module__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__str__', '__subclasshook__', '__swig_destroy__', '__swig_getmethods__', '__swig_setmethods__', '__weakref__', '_s', 'addVariable', 'alg', 'assertInit', 'checkNode', 'copyOptions', 'dae', 'daeArg', 'daeFcn', 'dep', 'dictionary', 'eliminateDependent', 'eliminateInterdependencies', 'generateMuscodDatFile', 'getDescription', 'getOption', 'getOptionAllowed', 'getOptionDefault', 'getOptionDescription', 'getOptionNames', 'getOptionType', 'getOptionTypeName', 'getRepresentation', 'hasOption', 'hasSetOption', 'init', 'initial', 'isInit', 'isNull', 'lterm', 'makeAlgebraic', 'makeExplicit', 'makeUnique', 'mterm', 'ode', 'p', 'parse', 'path', 'path_max', 'path_min', 'printOptions', 'q', 'quad', 'setOption', 'set_t0', 'set_t0_free', 'set_tf', 'set_tf_free', 'sortDAE', 'substituteDependents', 't', 't0', 't0_free', 'tf', 'tf_free', 'this', 'u', 'variable', 'x', 'x_all', 'xa', 'xd', 'y']
[3]((cstr.c-956.271);
INSERT INTO `wiki` VALUES (cstr.T-250.052),cost)
cstr.c cstr.T cost
Single shooting
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0.05 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
Single shooting 2
This is Ipopt version 3.10.1, running with linear solver ma27.

Starting derivative checker for first derivatives.


No errors detected by derivative checker.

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

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
0 -4.0821995e-02 0.00e+00 6.94e-01   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
1 -1.1433152e-01 0.00e+00 1.22e-01  -1.4 1.05e-01    -  9.29e-01 1.00e+00f  1
2 -2.4569006e-01 0.00e+00 1.19e-01  -2.2 1.29e-01    -  1.00e+00 9.60e-01f  1
3 -2.5717918e-01 0.00e+00 9.32e-03  -4.0 1.34e-02    -  1.00e+00 8.50e-01f  1
4 -2.5735191e-01 0.00e+00 1.18e-04  -5.4 1.72e-04    -  1.00e+00 1.00e+00f  1
5 -2.5735839e-01 0.00e+00 5.46e-06 -11.4 6.15e-06    -  1.00e+00 1.00e+00f  1
6 -2.5735839e-01 0.00e+00 6.81e-10 -12.3 7.64e-10    -  1.00e+00 1.00e+00h  1
7 -2.5735839e-01 0.00e+00 2.07e-14 -12.3 6.38e-15    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -2.5735839336984229e-01   -2.5735839336984229e-01
Dual infeasibility......:   2.0650148258027912e-14    2.0650148258027912e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   5.0001332669271790e-13    5.0001332669271790e-13
Overall NLP error.......:   5.0001332669271790e-13    5.0001332669271790e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 8
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.020
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.01 s.
time spent in eval_grad_f: 0.01 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
Linear-quadratic problem, discrete, using IPOPT
time spent in eval_f: 0.01 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0.01 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.

......F
======================================================================
FAIL: testdiscrete (__main__.OCPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
File "ocp.py", line 52, in testdiscrete
self.assertAlmostEqual(ocp_sol,exact_sol,10,"Linear-quadratic problem solution using IPOPT")
AssertionError: Linear-quadratic problem solution using IPOPT

----------------------------------------------------------------------
Ran 7 tests in 2.144s

FAILED (failures=1)

==============================
07. qpsolver.py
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
== Testing ended Thu, 05 Jan 2012 22:54:27 +0000 ==

