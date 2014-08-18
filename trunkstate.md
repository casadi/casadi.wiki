The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [eba401dbae335de19682d1c29fb85c83b8e1f922](https://github.com/casadi/casadi/commit/eba401dbae335de19682d1c29fb85c83b8e1f922), changelist f25c473, eba401d. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -passoptions="--ignore_memory_light --run_slow"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. control.py
05. misc.py
06. homotopynlp.py
07. qpsolver.py
08. typemaps.py
09. sparsity.py
10. symbolic.py
11. sdp.py
12. implicitfunction.py
13. integration.py
14. simulator.py
15. typemaps_futurediv.py
16. matrix.py
17. ocp.py
18. mx.py
19. nlp.py
20. vectortools.py
21. function.py
22. lpsolver.py
23. ad.py
24. socpsolver.py
25. sx.py
26. mx_jacobian_sparsity.py
Ran 26 tests, 0 fails.
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="--ignore_memory_heavy --run_slow"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. control.py
05. misc.py
06. homotopynlp.py
07. qpsolver.py
08. typemaps.py
09. sparsity.py
10. symbolic.py
11. sdp.py
12. implicitfunction.py
13. integration.py
14. simulator.py
15. typemaps_futurediv.py
16. matrix.py
17. ocp.py
In python, ocp.py failed:
==============================
returncode:  1
JModelica XML parsing
Warning: Skipped TiXmlNode::DECLARATION
Single shooting

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
 Ipopt is released as open source code under the Eclipse Public License (EPL).
         For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

NOTE: You are using Ipopt by default with the MUMPS linear solver.
      Other linear solvers might be more efficient (see Ipopt documentation).


time spent in eval_f: 0.0069 s. (14 calls, 0.492857 ms. average)
time spent in eval_grad_f: 0.030841 s. (13 calls, 2.37238 ms. average)
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0.045083 s.
time spent in callback function: 0 s.
time spent in callback preparation: 4.4e-05 s.
Single shooting 2
This is Ipopt version 3.11.4, running with linear solver ma57.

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
   1 -1.1434351e-01 0.00e+00 1.22e-01  -1.4 1.05e-01    -  9.29e-01 1.00e+00f  1
   2 -2.4569285e-01 0.00e+00 1.19e-01  -2.2 1.29e-01    -  1.00e+00 9.60e-01f  1
   3 -2.5717954e-01 0.00e+00 9.31e-03  -4.0 1.34e-02    -  1.00e+00 8.50e-01f  1
   4 -2.5735191e-01 0.00e+00 1.18e-04  -5.4 1.72e-04    -  1.00e+00 1.00e+00f  1
   5 -2.5735839e-01 0.00e+00 5.46e-06 -11.4 6.15e-06    -  1.00e+00 1.00e+00f  1
   6 -2.5735839e-01 0.00e+00 6.79e-10 -12.3 7.62e-10    -  1.00e+00 1.00e+00h  1
   7 -2.5735839e-01 0.00e+00 6.11e-15 -12.3 6.38e-15    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -2.5735839336984218e-01   -2.5735839336984218e-01
Dual infeasibility......:   6.1062266354383610e-15    6.1062266354383610e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   5.0001332669271063e-13    5.0001332669271063e-13
Overall NLP error.......:   5.0001332669271063e-13    5.0001332669271063e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 8
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.020
Total CPU secs in NLP function evaluations           =      0.028

EXIT: Optimal Solution Found.
time spent in eval_f: 0.006431 s. (11 calls, 0.584636 ms. average)
time spent in eval_grad_f: 0.027885 s. (10 calls, 2.7885 ms. average)
time spent in eval_g: 0.006554 s. (11 calls, 0.595818 ms. average)
time spent in eval_jac_g: 0.005797 s. (12 calls, 0.483083 ms. average)
time spent in eval_h: 0 s.
time spent in main loop: 0.051344 s.
time spent in callback function: 0 s.
time spent in callback preparation: 2.5e-05 s.
Linear-quadratic problem, discrete, using IPOPT
time spent in eval_f: 6.7e-05 s. (9 calls, 0.00744444 ms. average)
time spent in eval_grad_f: 0.000103 s. (10 calls, 0.0103 ms. average)
time spent in eval_g: 9.9e-05 s. (9 calls, 0.011 ms. average)
time spent in eval_jac_g: 0.000118 s. (11 calls, 0.0107273 ms. average)
time spent in eval_h: 0 s.
time spent in main loop: 0.009618 s.
time spent in callback function: 0 s.
time spent in callback preparation: 4.4e-05 s.

CasADi warning: "PluginInterface: Solver ipopt is already in use. Ignored." issued  on line 85 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
CasADi warning: "PluginInterface: Solver ipopt is already in use. Ignored." issued  on line 85 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
test_XML (__main__.OCPtests) ... FAIL
test_singleshooting (__main__.OCPtests) ... ok
test_singleshooting2 (__main__.OCPtests) ... ok
testdiscrete (__main__.OCPtests) ... ok

======================================================================
FAIL: test_XML (__main__.OCPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "ocp.py", line 215, in test_XML
    self.assertEquals(str(m),'cost')
AssertionError: 'SX(cost)' != 'cost'

----------------------------------------------------------------------
Ran 4 tests in 0.192s

FAILED (failures=1)

==============================
18. mx.py
19. nlp.py
20. vectortools.py
21. function.py
22. lpsolver.py
23. ad.py
24. socpsolver.py
25. sx.py
In python, sx.py failed:
==============================
returncode:  1
<function test_large_hessian at 0x2b5ba38ff320>
Not available isSmooth, skipping unittests
SX unary operations
:SX:sqrt
:SX:sqrt
:SX:sin
:SX:sin
:SX:cos
:SX:cos
:SX:tan
:SX:tan
:SX:fabs
:SX:fabs
:SX:sign
:SX:sign
:SX:arctan
:SX:arctan
:SX:arcsin
:SX:arcsin
:SX:arccos
:SX:arccos
:SX:exp
:SX:exp
:SX:log
:SX:log
:SX:x^0
:SX:x^0
:SX:^1
:SX:^1
:SX:^-2
:SX:^-2
:SX:^0.3
:SX:^0.3
:SX:floor
:SX:floor
:SX:ceil
:SX:ceil
:det(SX)
:det(SX)
:inv(SX)
:inv(SX)
SXFunction evaluation
SXFunction jacobian evaluation
SXFunction evalution 2
SXFunction constructors
SXmatrix typemaps constructors
:SXElement
:number
:SX
:numpy.ndarray1D(SXElement)
:numpy.ndarray(SXElement)
:numpy.ndarray(SX,number)
vector(SXmatrix) typemaps constructors
SX(1,1) unary operation, jac
:SX unary operations, jac:sqrt
:SX unary operations, jac:sqrt
:SX unary operations, jac:sin
:SX unary operations, jac:sin
:SX unary operations, jac:fabs
:SX unary operations, jac:fabs
:SX unary operations, jac:fabs
:SX unary operations, jac:fabs
:SX unary operations, jac:cos
:SX unary operations, jac:cos
:SX unary operations, jac:tan
:SX unary operations, jac:tan
:SX unary operations, jac:arctan
:SX unary operations, jac:arctan
:SX unary operations, jac:arcsin
:SX unary operations, jac:arcsin
:SX unary operations, jac:arccos
:SX unary operations, jac:arccos
:SX unary operations, jac:exp
:SX unary operations, jac:exp
:SX unary operations, jac:log
:SX unary operations, jac:log
:SX unary operations, jac:x^0
:SX unary operations, jac:x^0
:SX unary operations, jac:^1
:SX unary operations, jac:^1
:SX unary operations, jac:^-2
:SX unary operations, jac:^-2
:SX unary operations, jac:^0.3
:SX unary operations, jac:^0.3
SX(1,1) unary operation, jacobian
:SX unary operations, jacobian:sqrt
:SX unary operations, jacobian:sqrt
:SX unary operations, jacobian:sin
:SX unary operations, jacobian:sin
:SX unary operations, jacobian:fabs
:SX unary operations, jacobian:fabs
:SX unary operations, jacobian:fabs
:SX unary operations, jacobian:fabs
:SX unary operations, jacobian:cos
:SX unary operations, jacobian:cos
:SX unary operations, jacobian:tan
:SX unary operations, jacobian:tan
:SX unary operations, jacobian:arctan
:SX unary operations, jacobian:arctan
:SX unary operations, jacobian:arcsin
:SX unary operations, jacobian:arcsin
:SX unary operations, jacobian:arccos
:SX unary operations, jacobian:arccos
:SX unary operations, jacobian:exp
:SX unary operations, jacobian:exp
:SX unary operations, jacobian:log
:SX unary operations, jacobian:log
:SX unary operations, jacobian:x^0
:SX unary operations, jacobian:x^0
:SX unary operations, jacobian:^1
:SX unary operations, jacobian:^1
:SX unary operations, jacobian:^-2
:SX unary operations, jacobian:^-2
:SX unary operations, jacobian:^0.3
:SX unary operations, jacobian:^0.3
:MX unary operations, jacobian:sqrt
:MX unary operations, jacobian:sqrt
:MX unary operations, jacobian:sin
:MX unary operations, jacobian:sin
:MX unary operations, jacobian:fabs
:MX unary operations, jacobian:fabs
:MX unary operations, jacobian:fabs
:MX unary operations, jacobian:fabs
:MX unary operations, jacobian:cos
:MX unary operations, jacobian:cos
:MX unary operations, jacobian:tan
:MX unary operations, jacobian:tan
:MX unary operations, jacobian:arctan
:MX unary operations, jacobian:arctan
:MX unary operations, jacobian:arcsin
:MX unary operations, jacobian:arcsin
:MX unary operations, jacobian:arccos
:MX unary operations, jacobian:arccos
:MX unary operations, jacobian:exp
:MX unary operations, jacobian:exp
:MX unary operations, jacobian:log
:MX unary operations, jacobian:log
:MX unary operations, jacobian:x^0
:MX unary operations, jacobian:x^0
:MX unary operations, jacobian:^1
:MX unary operations, jacobian:^1
:MX unary operations, jacobian:^-2
:MX unary operations, jacobian:^-2
:MX unary operations, jacobian:^0.3
:MX unary operations, jacobian:^0.3
:MX unary operations, jacobian:sqrt
:MX unary operations, jacobian:sqrt
:MX unary operations, jacobian:sin
:MX unary operations, jacobian:sin
:MX unary operations, jacobian:fabs
:MX unary operations, jacobian:fabs
:MX unary operations, jacobian:fabs
:MX unary operations, jacobian:fabs
:MX unary operations, jacobian:cos
:MX unary operations, jacobian:cos
:MX unary operations, jacobian:tan
:MX unary operations, jacobian:tan
:MX unary operations, jacobian:arctan
:MX unary operations, jacobian:arctan
:MX unary operations, jacobian:arcsin
:MX unary operations, jacobian:arcsin
:MX unary operations, jacobian:arccos
:MX unary operations, jacobian:arccos
:MX unary operations, jacobian:exp
:MX unary operations, jacobian:exp
:MX unary operations, jacobian:log
:MX unary operations, jacobian:log
:MX unary operations, jacobian:x^0
:MX unary operations, jacobian:x^0
:MX unary operations, jacobian:^1
:MX unary operations, jacobian:^1
:MX unary operations, jacobian:^-2
:MX unary operations, jacobian:^-2
:MX unary operations, jacobian:^0.3
:MX unary operations, jacobian:^0.3
SX(3,1) unary operation, jacobian
:SX unary operations, jacobian:sqrt
:SX unary operations, jacobian:sqrt
:SX unary operations, jacobian:sin
:SX unary operations, jacobian:sin
:SX unary operations, jacobian:fabs
:SX unary operations, jacobian:fabs
:SX unary operations, jacobian:fabs
:SX unary operations, jacobian:fabs
:SX unary operations, jacobian:cos
:SX unary operations, jacobian:cos
:SX unary operations, jacobian:tan
:SX unary operations, jacobian:tan
:SX unary operations, jacobian:arctan
:SX unary operations, jacobian:arctan
:SX unary operations, jacobian:arcsin
:SX unary operations, jacobian:arcsin
:SX unary operations, jacobian:arccos
:SX unary operations, jacobian:arccos
:SX unary operations, jacobian:exp
:SX unary operations, jacobian:exp
:SX unary operations, jacobian:log
:SX unary operations, jacobian:log
:SX unary operations, jacobian:x^0
:SX unary operations, jacobian:x^0
:SX unary operations, jacobian:^1
:SX unary operations, jacobian:^1
:SX unary operations, jacobian:^-2
:SX unary operations, jacobian:^-2
:SX unary operations, jacobian:^0.3
:SX unary operations, jacobian:^0.3
SX(1,3) unary operation, jacobian
:SX unary operations, jacobian:sqrt
:SX unary operations, jacobian:sqrt
:SX unary operations, jacobian:sin
:SX unary operations, jacobian:sin
:SX unary operations, jacobian:fabs
:SX unary operations, jacobian:fabs
:SX unary operations, jacobian:fabs
:SX unary operations, jacobian:fabs
:SX unary operations, jacobian:cos
:SX unary operations, jacobian:cos
:SX unary operations, jacobian:tan
:SX unary operations, jacobian:tan
:SX unary operations, jacobian:arctan
:SX unary operations, jacobian:arctan
:SX unary operations, jacobian:arcsin
:SX unary operations, jacobian:arcsin
:SX unary operations, jacobian:arccos
:SX unary operations, jacobian:arccos
:SX unary operations, jacobian:exp
:SX unary operations, jacobian:exp
:SX unary operations, jacobian:log
:SX unary operations, jacobian:log
:SX unary operations, jacobian:x^0
:SX unary operations, jacobian:x^0
:SX unary operations, jacobian:^1
:SX unary operations, jacobian:^1
:SX unary operations, jacobian:^-2
:SX unary operations, jacobian:^-2
:SX unary operations, jacobian:^0.3
:SX unary operations, jacobian:^0.3
SX unary operations, sparse
:SX:sqrt
:SX:sqrt
:SX:sin
:SX:sin
:SX:cos
:SX:cos
:SX:tan
:SX:tan
:SX:fabs
:SX:fabs
:SX:sign
:SX:sign
:SX:arctan
:SX:arctan
:SX:arcsin
:SX:arcsin
:SX:arccos
:SX:arccos
:SX:exp
:SX:exp
:SX:log
:SX:log
:SX:^1
:SX:^1
:SX:^0.3
:SX:^0.3
:SX:floor
:SX:floor
:SX:ceil
:SX:ceil
SX binary operations
:SX:Matrix+Matrix
:SX:Matrix+Matrix
:SX:Matrix-Matrix
:SX:Matrix-Matrix
:SX:Matrix*Matrix
:SX:Matrix*Matrix
:SX:dot(Matrix,Matrix.T)
:SX:dot(Matrix,Matrix.T)
SX binary operations
:SX:Matrix+Matrix
:SX:Matrix+Matrix
:SX:Matrix-Matrix
:SX:Matrix-Matrix
:SX:Matrix*Matrix
:SX:Matrix*Matrix
:SX:dot(Matrix,Matrix.T)
:SX:dot(Matrix,Matrix.T)
bool
SXmatrix constructors
:SXElement
:number
:list(SXElement)
:list(SX,number)
:list(list(SX,number))
:tuple(SXElement)
:tuple(SX,number)
:SX
:numpy.ndarray1D(SXElement)
:numpy.ndarray(SXElement)
:numpy.ndarray(SX,number)
Conversions from and to SX
SX ineq
simplifications
SX slicing/indexing
:dense
:x[0,0]
:x[0,0]
:x[1,0]
:x[1,0]
:x[1,0]
:x[1,0]
:x[0,-1]
:x[0,-1]
:x[:,0]
:x[:,0]
:x[:,1]
:x[:,1]
:x[1,:]
:x[1,:]
:x[0,:]
:x[0,:]
:x[-1,:]
:x[-1,:]
:x[:,-2]
:x[:,-2]
:x[0:-2,0:-1]
:x[0:-2,0:-1]
:x[0:2,0:2]
:x[0:2,0:2]
:x[[0,1],0:2]
:x[[0,1],0:2]
:x[[0,2,3]]
:x[[0,2,3]]
:x[0:2] on dense matrix
:x[0:2] on dense matrix
:x[1]
:x[1]
:x[-1]
:x[-1]
:sparse
:x[0,0]
:x[0,0]
:x[0,0]
:x[0,0]
:x[1,0]
:x[1,0]
:x[1,0]
:x[1,0]
:x[0,-1]
:x[0,-1]
:x[:,0]
:x[:,0]
:x[:,1]
:x[:,1]
:x[1,:]
:x[1,:]
:x[0,:]
:x[0,:]
:x[-1,:]
:x[-1,:]
:x[:,-2]
:x[:,-2]
:x[0:-2,0:-1]
:x[0:-2,0:-1]
:x[0:2,0:2]
:x[0:2,0:2]
:x[[0,1],0:2]
:x[[0,1],0:2]
:x[[2,1]]
:x[[2,1]]
:x[0:2] on dense matrix
:x[0:2] on dense matrix
:x[1]
:x[1]
:x[-1]
:x[-1]

[[1, 2, 5], 
 [00, 3, 6], 
 [00, 4, 7]]
[[1, 2, 4], 
 [00, 3, 5], 
 [00, 00, 6]]SXFunction eval
eval fail test
jacobian of SX**number
:jacobian
:recursive jacobian
jacobian of SX**SX
:jacobian
:jacobian
Limits of indexing
equivalent
Regression test for issue 107: +=
Regression test #181
multivariate taylor expansions
SXFunction null
Primitive functions
:sign
:heaviside
:ramp
:rectangle
:triangle
printLimiting
:scalarSX:sqrt
:scalarSX:sqrt
:scalarSX:sin
:scalarSX:sin
:scalarSX:cos
:scalarSX:cos
:scalarSX:tan
:scalarSX:tan
:scalarSX:fabs
:scalarSX:fabs
:scalarSX:sign
:scalarSX:sign
:scalarSX:arctan
:scalarSX:arctan
:scalarSX:arcsin
:scalarSX:arcsin
:scalarSX:arccos
:scalarSX:arccos
:scalarSX:exp
:scalarSX:exp
:scalarSX:log
:scalarSX:log
:scalarSX:x^0
:scalarSX:x^0
:scalarSX:^1
:scalarSX:^1
:scalarSX:^-2
:scalarSX:^-2
:scalarSX:^0.3
:scalarSX:^0.3
:scalarSX:floor
:scalarSX:floor
:scalarSX:ceil
:scalarSX:ceil
Check sparsity constructors
Check subscripted assignment
Basic symbolic algebra: substitute
Check if non-symbolic inputs are caught
univariate taylor expansion
Truth values

test_SX (__main__.SXtests) ... ok
test_SX1 (__main__.SXtests) ... ok
test_SX2 (__main__.SXtests) ... FAIL
test_SXFunctionc (__main__.SXtests) ... ok
test_SXFunctionc2 (__main__.SXtests) ... ok
test_SXFunctionc3 (__main__.SXtests) ... ok
test_SXJac (__main__.SXtests) ... ok
test_SXJacobian (__main__.SXtests) ... ok
test_SXJacobians (__main__.SXtests) ... ok
test_SXJacobians2 (__main__.SXtests) ... ok
test_SXSparse (__main__.SXtests) ... /home/casadibot/slaves/linuxbot/full/source/test/python/helpers.py:256: RuntimeWarning: divide by zero encountered in log
  frx=fr(x0)
ok
test_SXbinary (__main__.SXtests) ... ok
test_SXbinarySparse (__main__.SXtests) ... ok
test_SXbool (__main__.SXtests) ... ok
test_SXconstr (__main__.SXtests) ... ok
test_SXconversion (__main__.SXtests) ... ok
test_SXineq (__main__.SXtests) ... ok
test_SXsimplifications (__main__.SXtests) ... FAIL
test_SXslicing (__main__.SXtests) ... ok
test_copysign (__main__.SXtests) ... ok
test_dependsOn (__main__.SXtests) ... ok
test_eig_symbolic (__main__.SXtests) ... ok
test_empty_SX (__main__.SXtests) ... ok
test_eval (__main__.SXtests) ... ok
test_evalchecking (__main__.SXtests) ... ok
test_evalf (__main__.SXtests) ... ok
test_evalfail (__main__.SXtests) ... ok
test_evalfs (__main__.SXtests) ... ok
test_getSymbols (__main__.SXtests) ... ok
test_gradient (__main__.SXtests) ... ok
test_gradient2 (__main__.SXtests) ... ok
test_if_else (__main__.SXtests) ... ok
test_indexinglimits (__main__.SXtests) ... ok
test_isEqual (__main__.SXtests) ... ok
test_isRegular (__main__.SXtests) ... ok
test_issue107 (__main__.SXtests) ... ok
test_issue181 (__main__.SXtests) ... ok
test_issue548 (__main__.SXtests) ... ok
test_jacobian_empty (__main__.SXtests) ... ok
test_large_hessian (__main__.SXtests) ... skipped 'Ignoring memory_heavy tests (--ignore_memory_heavy)'
test_mtaylor (__main__.SXtests) ... ok
test_mul_sparsity (__main__.SXtests) ... ok
test_mxnull (__main__.SXtests) ... ok
test_mxnullop (__main__.SXtests) ... ok
test_mxnulloutput (__main__.SXtests) ... ok
test_null (__main__.SXtests) ... ok
test_poly_coeff (__main__.SXtests) ... ok
test_poly_roots (__main__.SXtests) ... ok
test_primitivefunctions (__main__.SXtests) ... ok
test_printLimiting (__main__.SXtests) ... FAIL
test_scalarSXElement (__main__.SXtests) ... ok
test_sparseconstr (__main__.SXtests) ... ok
test_subsassignment (__main__.SXtests) ... ok
test_substitute (__main__.SXtests) ... ok
test_symbolcheck (__main__.SXtests) ... ok
test_taylor (__main__.SXtests) ... ok
test_truth (__main__.SXtests) ... ok

======================================================================
FAIL: test_SX2 (__main__.SXtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "sx.py", line 339, in test_SX2
    self.assertEqual(str(f),'[((3-sin(sq(x)))-y), (sqrt(y)*x)]','SX representation is wrong')
AssertionError: SX representation is wrong

======================================================================
FAIL: test_SXsimplifications (__main__.SXtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "sx.py", line 844, in test_SXsimplifications
    self.assertEqual(str(y),"x")
AssertionError: "<casadi.casadi_core.SXElement; proxy of <Swig Object of type 'casadi::SXElement *' at 0x2b5ba38fb870> >" != 'x'

======================================================================
FAIL: test_printLimiting (__main__.SXtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "sx.py", line 745, in test_printLimiting
    self.assertTrue(len(str(x)) <  100)
AssertionError: False is not true

----------------------------------------------------------------------
Ran 57 tests in 0.888s

FAILED (failures=3, skipped=1)

==============================
26. mx_jacobian_sparsity.py
Ran 26 tests, 2 fails.
make: *** [unittests_py] Error 1

```
