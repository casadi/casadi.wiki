The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [00cbc0b6dfb4556968cba4924398fa7c6335e2f0](https://github.com/casadi/casadi/commit/00cbc0b6dfb4556968cba4924398fa7c6335e2f0), changelist eb9799e, e6af0a3, 0b89aa2, c375061, 00cbc0b. 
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
<function test_large_hessian at 0x2b516be31a28>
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

[[1,2,5],
 [00,3,6],
 [00,4,7]]
[[1,2,4],
 [00,3,5],
 [00,00,6]]SXFunction eval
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
test_SX2 (__main__.SXtests) ... ok
test_SXFunctionc (__main__.SXtests) ... ok
test_SXFunctionc2 (__main__.SXtests) ... ERROR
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
test_SXsimplifications (__main__.SXtests) ... ok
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
test_printLimiting (__main__.SXtests) ... ok
test_scalarSXElement (__main__.SXtests) ... ok
test_sparseconstr (__main__.SXtests) ... ok
test_subsassignment (__main__.SXtests) ... ok
test_substitute (__main__.SXtests) ... ok
test_symbolcheck (__main__.SXtests) ... ok
test_taylor (__main__.SXtests) ... ok
test_truth (__main__.SXtests) ... ok

======================================================================
ERROR: test_SXFunctionc2 (__main__.SXtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "sx.py", line 438, in test_SXFunctionc2
    simplify(SXElement.sym("x"))
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi_symbolic.py", line 16175, in simplify
    return _casadi_symbolic.simplify(*args)
SyntaxWarning: This function (casadi::simplify(casadi::SXElement &)) is not part of the public API. Use at your own risk.

----------------------------------------------------------------------
Ran 57 tests in 0.954s

FAILED (errors=1, skipped=1)

==============================
26. mx_jacobian_sparsity.py
Ran 26 tests, 1 fails.
make: *** [unittests_py] Error 1

```
