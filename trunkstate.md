The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 401b226d980dd908bebff72f61c80889a0587464 -\> 45bd465b44ce33a7e17780dbf23fdb1eb0c185f3. 
Here's the log file: 
```
== Testing started Sun, 13 Nov 2011 03:07:09 +0000 ==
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
07. qpsolver.py
08. ad.py
09. typemaps.py
10. sx.py
In python, sx.py failed:
==============================
returncode:  1
SXFunction evaluation
SXFunction jacobian evaluation
SXFunction evalution + forward and adjoint seeds
SXFunction constructors
SXmatrix typemaps constructors
:SX
:number
:list(SX)
:list(SX,number)
:list(list(SX,number))
:tuple(SX)
:tuple(SX,number)
:SXMatrix
:numpy.ndarray1D(SX)
:numpy.ndarray(SX)
:numpy.ndarray(SX,number)
vector(SXmatrix) typemaps constructors
SXMatrix unary operations
:SXMatrix:sqrt
:SXMatrix:sqrt
:SXMatrix:sin
:SXMatrix:sin
:SXMatrix:cos
:SXMatrix:cos
:SXMatrix:tan
:SXMatrix:tan
:SXMatrix:arctan
:SXMatrix:arctan
:SXMatrix:arcsin
:SXMatrix:arcsin
:SXMatrix:arccos
:SXMatrix:arccos
:SXMatrix:exp
:SXMatrix:exp
:SXMatrix:log
:SXMatrix:log
:SXMatrix:x^0
:SXMatrix:x^0
:SXMatrix:^1
:SXMatrix:^1
:SXMatrix:^-2
:SXMatrix:^-2
:SXMatrix:^0.3
:SXMatrix:^0.3
:SXMatrix:floor
:SXMatrix:floor
:SXMatrix:ceil
:SXMatrix:ceil
:det(SXMatrix)
:det(SXMatrix)
:inv(SXMatrix)
:inv(SXMatrix)
SXMatrix(1,1) unary operation, jac
:SXMatrix unary operations, jac:sqrt
:SXMatrix unary operations, jac:sqrt
:SXMatrix unary operations, jac:sin
:SXMatrix unary operations, jac:sin
:SXMatrix unary operations, jac:cos
:SXMatrix unary operations, jac:cos
:SXMatrix unary operations, jac:tan
:SXMatrix unary operations, jac:tan
:SXMatrix unary operations, jac:arctan
:SXMatrix unary operations, jac:arctan
:SXMatrix unary operations, jac:arcsin
:SXMatrix unary operations, jac:arcsin
:SXMatrix unary operations, jac:arccos
:SXMatrix unary operations, jac:arccos
:SXMatrix unary operations, jac:exp
:SXMatrix unary operations, jac:exp
:SXMatrix unary operations, jac:log
:SXMatrix unary operations, jac:log
:SXMatrix unary operations, jac:x^0
:SXMatrix unary operations, jac:x^0
:SXMatrix unary operations, jac:^1
:SXMatrix unary operations, jac:^1
:SXMatrix unary operations, jac:^-2
:SXMatrix unary operations, jac:^-2
:SXMatrix unary operations, jac:^0.3
:SXMatrix unary operations, jac:^0.3
SXMatrix(1,1) unary operation, jacobian
:SXMatrix unary operations, jacobian:sqrt
:SXMatrix unary operations, jacobian:sqrt
:SXMatrix unary operations, jacobian:sin
:SXMatrix unary operations, jacobian:sin
:SXMatrix unary operations, jacobian:cos
:SXMatrix unary operations, jacobian:cos
:SXMatrix unary operations, jacobian:tan
:SXMatrix unary operations, jacobian:tan
:SXMatrix unary operations, jacobian:arctan
:SXMatrix unary operations, jacobian:arctan
:SXMatrix unary operations, jacobian:arcsin
:SXMatrix unary operations, jacobian:arcsin
:SXMatrix unary operations, jacobian:arccos
:SXMatrix unary operations, jacobian:arccos
:SXMatrix unary operations, jacobian:exp
:SXMatrix unary operations, jacobian:exp
:SXMatrix unary operations, jacobian:log
:SXMatrix unary operations, jacobian:log
:SXMatrix unary operations, jacobian:x^0
:SXMatrix unary operations, jacobian:x^0
:SXMatrix unary operations, jacobian:^1
:SXMatrix unary operations, jacobian:^1
:SXMatrix unary operations, jacobian:^-2
:SXMatrix unary operations, jacobian:^-2
:SXMatrix unary operations, jacobian:^0.3
:SXMatrix unary operations, jacobian:^0.3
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
SXMatrix(3,1) unary operation, jacobian
:SXMatrix unary operations, jacobian:sqrt
:SXMatrix unary operations, jacobian:sqrt
:SXMatrix unary operations, jacobian:sin
:SXMatrix unary operations, jacobian:sin
:SXMatrix unary operations, jacobian:cos
:SXMatrix unary operations, jacobian:cos
:SXMatrix unary operations, jacobian:tan
:SXMatrix unary operations, jacobian:tan
:SXMatrix unary operations, jacobian:arctan
:SXMatrix unary operations, jacobian:arctan
:SXMatrix unary operations, jacobian:arcsin
:SXMatrix unary operations, jacobian:arcsin
:SXMatrix unary operations, jacobian:arccos
:SXMatrix unary operations, jacobian:arccos
:SXMatrix unary operations, jacobian:exp
:SXMatrix unary operations, jacobian:exp
:SXMatrix unary operations, jacobian:log
:SXMatrix unary operations, jacobian:log
:SXMatrix unary operations, jacobian:x^0
:SXMatrix unary operations, jacobian:x^0
:SXMatrix unary operations, jacobian:^1
:SXMatrix unary operations, jacobian:^1
:SXMatrix unary operations, jacobian:^-2
:SXMatrix unary operations, jacobian:^-2
:SXMatrix unary operations, jacobian:^0.3
:SXMatrix unary operations, jacobian:^0.3
SXMatrix(1,3) unary operation, jacobian
:SXMatrix unary operations, jacobian:sqrt
:SXMatrix unary operations, jacobian:sqrt
:SXMatrix unary operations, jacobian:sin
:SXMatrix unary operations, jacobian:sin
:SXMatrix unary operations, jacobian:cos
:SXMatrix unary operations, jacobian:cos
:SXMatrix unary operations, jacobian:tan
:SXMatrix unary operations, jacobian:tan
:SXMatrix unary operations, jacobian:arctan
:SXMatrix unary operations, jacobian:arctan
:SXMatrix unary operations, jacobian:arcsin
:SXMatrix unary operations, jacobian:arcsin
:SXMatrix unary operations, jacobian:arccos
:SXMatrix unary operations, jacobian:arccos
:SXMatrix unary operations, jacobian:exp
:SXMatrix unary operations, jacobian:exp
:SXMatrix unary operations, jacobian:log
:SXMatrix unary operations, jacobian:log
:SXMatrix unary operations, jacobian:x^0
:SXMatrix unary operations, jacobian:x^0
:SXMatrix unary operations, jacobian:^1
:SXMatrix unary operations, jacobian:^1
:SXMatrix unary operations, jacobian:^-2
:SXMatrix unary operations, jacobian:^-2
:SXMatrix unary operations, jacobian:^0.3
:SXMatrix unary operations, jacobian:^0.3
SXMatrix unary operations, sparse
:SXMatrix:sqrt
:SXMatrix:sqrt
:SXMatrix:sin
:SXMatrix:sin
:SXMatrix:cos
:SXMatrix:cos
:SXMatrix:tan
:SXMatrix:tan
:SXMatrix:arctan
:SXMatrix:arctan
:SXMatrix:arcsin
:SXMatrix:arcsin
:SXMatrix:arccos
:SXMatrix:arccos
:SXMatrix:exp
:SXMatrix:exp
:SXMatrix:log
:SXMatrix:log
:SXMatrix:x^0
:SXMatrix:x^0
:SXMatrix:^1
:SXMatrix:^1
:SXMatrix:^-2
:SXMatrix:^-2
:SXMatrix:^0.3
:SXMatrix:^0.3
:SXMatrix:floor
:SXMatrix:floor
:SXMatrix:ceil
:SXMatrix:ceil
SXMatrix binary operations
:SXMatrix:Matrix+Matrix
:SXMatrix:Matrix+Matrix
:SXMatrix:Matrix-Matrix
:SXMatrix:Matrix-Matrix
:SXMatrix:Matrix*Matrix
:SXMatrix:Matrix*Matrix
:SXMatrix:dot(Matrix,Matrix.T)
:SXMatrix:dot(Matrix,Matrix.T)
SXMatrix binary operations
:SXMatrix:Matrix+Matrix
:SXMatrix:Matrix+Matrix
:SXMatrix:Matrix-Matrix
:SXMatrix:Matrix-Matrix
:SXMatrix:Matrix*Matrix
:SXMatrix:Matrix*Matrix
:SXMatrix:dot(Matrix,Matrix.T)
:SXMatrix:dot(Matrix,Matrix.T)
SXmatrix constructors
:SX
:number
:list(SX)
:list(SX,number)
:list(list(SX,number))
:tuple(SX)
:tuple(SX,number)
:SXMatrix
:numpy.ndarray1D(SX)
:numpy.ndarray(SX)
:numpy.ndarray(SX,number)
SXMatrix slicing/indexing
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
Conversions from and to SXMatrix
Test (in)equality operators
:x SXMatrix, y SX
::x>=y
::x<y
::x!=y
::x>y
::x==y
::x<=y
:x SX, y SXMatrix
::x>=y
::x<y
::x!=y
::x>y
::x==y
::x<=y
:x SXMatrix, y SXMatrix
::x>=y
::x<y
::x!=y
::x>y
::x==y
::x<=y
:x SX, y SX
::x>=y
::x<y
::x!=y
::x>y
::x==y
::x<=y
Dictionary constructor for SXFunction
SXFunction eval
eval fail test
jacobian of SX**number
:jacobian
:recursive jacobian
jacobian of SX**SX
:jacobian
:jacobian
Limits of indexing
regression test #104
Regression test for issue 107: +=
Regression test #181
multivariate taylor expansions
Primitive functions
:sign
:heaviside
:ramp
:rectangle
:triangle
:scalarSX:sqrt
:scalarSX:sqrt
:scalarSX:sin
:scalarSX:sin
:scalarSX:cos
:scalarSX:cos
:scalarSX:tan
:scalarSX:tan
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

.F........Warning: divide by zero encountered in log
Warning: divide by zero encountered in power
.........................
======================================================================
FAIL: test_SX2 (__main__.SXtests)
----------------------------------------------------------------------
Traceback (most recent call last):
File "sx.py", line 319, in test_SX2
self.assertEqual(repr(fcn),'f','SX representation is wrong') # @Joris - this is broken, repr(fcn) translates to function("f")
AssertionError: SX representation is wrong

----------------------------------------------------------------------
Ran 35 tests in 1.044s

FAILED (failures=1)

==============================
11. sparsity.py
12. mx_jacobian_sparsity.py
Ran 12 tests, 1 fails.
=== end STDOUT ===
make unittests_oct in /test 
make examples_indoc_py in /test 
make examples_indoc_oct in /test 
make examples_indoc_cpp in /test 
make tutorials in /test 
Error occured during 'make tutorials' in /test.
=== begin STDERR ===
make: *** [tutorials] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py '../documentation/tutorials/python/src' -memcheck
Running test in ../documentation/tutorials/python/src
01. ipopt.py
02. sundials.py
In ../documentation/tutorials/python/src/integration, sundials.py failed:
==============================
returncode:  1
True
3 -> 2
0.0

Traceback (most recent call last):
File "sundials.py", line 177, in <module>
w=integrator({'NUM': INTEGRATOR_NUM_IN, INTEGRATOR_X0: MX([1,0]), INTEGRATOR_P: u})
TypeError: 'CVodesIntegrator' object is not callable

==============================
03. matrix.py
04. sx_advanced.py
05. mx.py
06. sxfunction.py
07. sx.py
08. withnumpy.py
Ran 8 tests, 1 fails.
=== end STDOUT ===
make examples_code_py in /test 
make examples_code_cpp in /test 
== Testing ended Sun, 13 Nov 2011 03:54:13 +0000 ==

```