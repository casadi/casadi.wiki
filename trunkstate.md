The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was []. 
Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py symbolic.py" -memcheck
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. integration.py
07. simulator.py
08. typemaps_futurediv.py
09. matrix.py
10. ocp.py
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

* jac_g [    0,    1] =  3.0901699742478667e-01 v  ~  3.0454084809505844e-01  [ 4.476e-03]
* jac_g [    1,    1] =  9.5105651506084810e-01 v  ~  9.5462642235588646e-01  [ 3.570e-03]
* jac_g [    2,    1] = -1.6054830526797775e-02 v  ~ -1.4883827503808789e-02  [ 1.171e-03]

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
9 -4.0000003e+00 9.77e-15 1.79e-12 -11.0 2.85e-07    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 9

                                   (scaled)                 (unscaled)
Objective...............:  -4.0000002721777532e+00   -4.0000002721777532e+00
Dual infeasibility......:   1.7863181162902802e-12    1.7863181162902802e-12
Constraint violation....:   9.7699626167013776e-15    9.7699626167013776e-15
Complementarity.........:   1.0000032046631705e-11    1.0000032046631705e-11
Overall NLP error.......:   1.0000032046631705e-11    1.0000032046631705e-11


Number of objective function evaluations             = 10
Number of objective gradient evaluations             = 10
Number of equality constraint evaluations            = 10
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 10
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.180
Total CPU secs in NLP function evaluations           =      0.060

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0.25 s.
time spent in eval_jac_g: 0.02 s.
time spent in eval_h: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
CasADi multiple shooting class
JModelica XML parsing
Warning: Skipped TiXmlNode::DECLARATION
[0,2)
[2,4)
[4,5)
[5,7)
[7,9)
[9,11)
[11,13)
[13,15)
[15,16)
[16,18)
[18,20)
[20,22)
[22,23)
[23,24)
[24,26)
[26,28)
[28,30)
[30,32)
[32,33)
[33,34)
[34,36)
[36,38)
['__class__', '__copy__', '__deepcopy__', '__delattr__', '__dict__', '__doc__', '__format__', '__getattr__', '__getattribute__', '__hash__', '__init__', '__module__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__str__', '__subclasshook__', '__swig_destroy__', '__swig_getmethods__', '__swig_setmethods__', '__weakref__', '_s', 'addVariable', 'alg', 'cd', 'ci', 'dep', 'eliminateAlgebraic', 'eliminateDependent', 'eliminateInterdependencies', 'eliminateLagrangeTerms', 'eliminateQuadratureStates', 'generateMuscodDatFile', 'getDescription', 'getRepresentation', 'initial', 'lterm', 'makeAlgebraic', 'makeExplicit', 'mterm', 'ode', 'parseFMI', 'path', 'path_max', 'path_min', 'pd', 'pf', 'pi', 'point', 'point_max', 'point_min', 'q', 'quad', 'qualifiedName', 'readExpr', 'readVariable', 'scaleEquations', 'scaleVariables', 'sortALG', 'sortDependentParameters', 'sortODE', 'substituteDependents', 't', 't0', 't0_free', 't0_guess', 'tf', 'tf_free', 'tf_guess', 'this', 'tp', 'u', 'variable', 'variableByType', 'varmap_', 'x', 'y', 'z']
[cost,(cstr.c-1000);
INSERT INTO `wiki` VALUES (cstr.T-350)]
cstr.c cstr.T cost
Single shooting
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0.02 s.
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
1 -1.1434313e-01 0.00e+00 1.22e-01  -1.4 1.05e-01    -  9.29e-01 1.00e+00f  1
2 -2.4569276e-01 0.00e+00 1.19e-01  -2.2 1.29e-01    -  1.00e+00 9.60e-01f  1
3 -2.5717952e-01 0.00e+00 9.31e-03  -4.0 1.34e-02    -  1.00e+00 8.50e-01f  1
4 -2.5735191e-01 0.00e+00 1.18e-04  -5.4 1.72e-04    -  1.00e+00 1.00e+00f  1
5 -2.5735839e-01 0.00e+00 5.46e-06 -11.4 6.15e-06    -  1.00e+00 1.00e+00f  1
6 -2.5735839e-01 0.00e+00 6.79e-10 -12.3 7.62e-10    -  1.00e+00 1.00e+00h  1
7 -2.5735839e-01 0.00e+00 3.16e-15 -12.3 6.38e-15    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -2.5735839336984223e-01   -2.5735839336984223e-01
Dual infeasibility......:   3.1641366106857481e-15    3.1641366106857481e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   5.0001332669271244e-13    5.0001332669271244e-13
Overall NLP error.......:   5.0001332669271244e-13    5.0001332669271244e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 8
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.012
Total CPU secs in NLP function evaluations           =      0.008

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0.02 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
Linear-quadratic problem, discrete, using IPOPT
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.

..E....
======================================================================
ERROR: testMSclass_prim (__main__.OCPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
File "ocp.py", line 316, in testMSclass_prim
cfcn = SXFunction({DAE_T : t, DAE_X: x0, DAE_P: p, DAE_XDOT: xp0},[x0[:nh,0]])
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 15100, in __init__
this = _casadi.new_SXFunction(*args)
NotImplementedError: Wrong number or type of arguments for overloaded function 'new_SXFunction'.
Possible C/C++ prototypes are:
CasADi::SXFunction::SXFunction()
CasADi::SXFunction::SXFunction(CasADi::MXFunction const &)
CasADi::SXFunction::SXFunction(CasADi::FX const &)
CasADi::SXFunction::SXFunction(std::vector< CasADi::SXMatrix,std::allocator< CasADi::SXMatrix > > const &,std::vector< CasADi::SXMatrix,std::allocator< CasADi::SXMatrix > > const &)
CasADi::SXFunction::SXFunction(CasADi::SXFunction const &)


----------------------------------------------------------------------
Ran 7 tests in 0.477s

FAILED (errors=1)

==============================
11. mx.py
12. nlp.py
13. vectortools.py
14. fx.py
15. ad.py
16. sx.py
17. mx_jacobian_sparsity.py
Ran 17 tests, 1 fails.
make: *** [unittests_py] Error 1

```