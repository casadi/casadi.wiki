The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was []. 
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
11. mx.py
In python, mx.py failed:
==============================
returncode:  1
IMatrix IMatrix index
IMatrix combined with slice
MX constructor
MXFunction single input, single output
MX(1,1) unary operation, jacobian
SXMatrix(1,1) unary operation, jacobian
MX(3,1) unary operation, jacobian
:MX unary operations, jacobian:sqrt
:MX unary operations, jacobian:sqrt
:MX unary operations, jacobian:sin
:MX unary operations, jacobian:sin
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
MX unary operations, sparse
:MX:sqrt
:MX:sqrt
:MX:sin
:MX:sin
:MX:cos
:MX:cos
:MX:tan
:MX:tan
:MX:arctan
:MX:arctan
:MX:arcsin
:MX:arcsin
:MX:arccos
:MX:arccos
:MX:exp
:MX:exp
:MX:log
:MX:log
:MX:x^0
:MX:x^0
:MX:^1
:MX:^1
:MX:^-2
:MX:^-2
:MX:^0.3
:MX:^0.3
:MX:floor
:MX:floor
:MX:ceil
:MX:ceil
Test some dense algebraic properties of matrices
Test some sparse algebraic properties of matrices
Test some sparse algebraic properties of matrices
MX binary operations
:MX:Matrix+Matrix
:MX:Matrix+Matrix
:MX:Matrix-Matrix
:MX:Matrix-Matrix
:MX:Matrix*Matrix
:MX:Matrix*Matrix
:MX:mul(Matrix,Matrix.T)
:MX:mul(Matrix,Matrix.T)
SXMatrix binary operations
:MX:Matrix+Matrix
:MX:Matrix+Matrix
:MX:Matrix-Matrix
:MX:Matrix-Matrix
:MX:Matrix*Matrix
:MX:Matrix*Matrix
:MX:mul(Matrix,Matrix.T)
:MX:mul(Matrix,Matrix.T)
bool
compositions of flatten, trans, reshape with vertcat
compositions of flatten, trans, reshape with horzcat
compositions of flatten, trans, reshape with vertcat
compositions of horzcat + vertcat
mapping jac
substraction jac
symbolic variables and constants jac
MXFunction multi input, multi output
MXFunction single input, multi output (1)
MXFunction single input, multi output (2)
MXFunction single input, single output , using vertcat
MXFunction single input, single output , using horzcat
SX ineq
MXFunction order of non-zero elements
reshape(MX)
MX slicing new
:dense
:x[1,0]
:x[1,0]
:x[0,1]
:x[0,1]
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
:x[1] on dense matrix
:x[1] on dense matrix
:x[-1] on dense matrix
:x[-1] on dense matrix
:x[:,0:1]
:x[:,0:1]
:x[0:1,:]
:x[0:1,:]
:sparse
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
trans(MX)
MX vertcat
Table of derivatives https://ccrma.stanford.edu/~dattorro/matrixcalc.pdf
Chaining SX and MX together
Erase function
:dense
:sparse
outputExpr/inputExpr
identity MXFunction
identity SXFunction
IMatrix indexing
Indexing out of bounds
Limits of indexing
MXFunction indirection
:simple indirection
:double output flipover
:double input flipover
input(0): [0.7,8.1,1.3]
output(0): [0.91,10.53]
fwdSeed(0)[0]=1 => fwdSens(0): [2.21,0]
fwdSeed(0)[1]=1 => fwdSens(0): [0,2.21]
fwdSeed(0)[2]=1 => fwdSens(0): [1.19,13.77]
adjSeed(0)[0]=1 => adjSens(0): [2.21,0,1.19]
adjSeed(0)[1]=1 => adjSens(0): [0,2.21,13.77]
input(0): [0.7,8.1,1.3]
regression test #104
[-2,0]
Regression test for issue 107: +=
Test issue #134
Regression test issue #184
mapping
MXFunction null
printLimiting
regression #491
:scalarMX:sqrt
:scalarMX:sqrt
:scalarMX:sin
:scalarMX:sin
:scalarMX:cos
:scalarMX:cos
:scalarMX:tan
:scalarMX:tan
:scalarMX:arctan
:scalarMX:arctan
:scalarMX:arcsin
:scalarMX:arcsin
:scalarMX:arccos
:scalarMX:arccos
:scalarMX:exp
:scalarMX:exp
:scalarMX:log
:scalarMX:log
:scalarMX:x^0
:scalarMX:x^0
:scalarMX:^1
:scalarMX:^1
:scalarMX:^-2
:scalarMX:^-2
:scalarMX:^0.3
:scalarMX:^0.3
:scalarMX:floor
:scalarMX:floor
:scalarMX:ceil
:scalarMX:ceil
Check subscripted assignment
:fwdSeed
Check if non-symbolic inputs are caught
trans
Truth values
unite operation

....../home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py:191: RuntimeWarning: divide by zero encountered in log
  frx=fr(x0)
mx.py:100: RuntimeWarning: divide by zero encountered in power
  self.pool.append(lambda x: x[0]**(-2),lambda x : x**(-2),"^-2")
.......................................E.................
======================================================================
ERROR: test_inputmapping (__main__.MXtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "mx.py", line 754, in test_inputmapping
    self.checkfx(f,g)
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 303, in checkfx
    self.checkfx(trialjac,solutionjac,fwd=fwd if sens_der else False,adj=adj if sens_der else False,jacobian=False,gradient=False,hessian=False,digits=digits,failmessage="(%s).jacobian(%d,%d)" % (failmessage,i,j),allow_empty=allow_empty,verbose=verbose)
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 219, in checkfx
    raise Exception(str(e) + "\nThis occured for simple evaluate(%d,%d) for: %s" % (fwd,adj,failmessage) )
Exception: The assertion "nfdir==0" on line 94 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/fx/derivative_internal.cpp" failed. 
Not implemeted

This occured for simple evaluate(1,1) for: ().jacobian(0,0)

----------------------------------------------------------------------
Ran 63 tests in 1.291s

FAILED (errors=1)

==============================
12. nlp.py
13. vectortools.py
14. fx.py
15. ad.py
16. sx.py
17. mx_jacobian_sparsity.py
Ran 17 tests, 1 fails.
make: *** [unittests_py] Error 1

```
