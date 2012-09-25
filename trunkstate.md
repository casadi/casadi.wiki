The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was []. 
Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck
Running test in python
01. tools.py
In python, tools.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "tools.py", line 28, in <module>
from casadi.tools import *
ImportError: No module named tools

==============================
02. misc.py
In python, misc.py failed:
==============================
returncode:  1
Shallow copy for non-refcounted classes
Shallow copy for refcounted classes
Shallow copy for refcounted classes - lazy
Copy constructor for non-refcounted classes
Copy constructor for refcounted classes
Copy constructor for refcounted classes - lazy
Deep copy for non-refcounted classes
Deep copy for refcounted classes
Deep copy for refcounted classes - lazy
Regression test #179 (A)
[1]((2*x))
Regression test #179 (B)
monotonicity tests
options introspection
Segfault regression check
regression test for segfaukt when printing
"Option name" [type] = value
> "ad_mode"          [OT_STRING] = automatic
     "How to calculate the Jacobians: "forward" (only forward mode) "reverse" (only adjoint mode) or "automatic" (a heuristic decides which is more appropriate)"
Allowed values:  'forward' 'reverse' 'automatic'
> "control_endpoint"          [OT_BOOLEAN] = 0
     "Include a control value at the end of the simulation domain. Used for interpolation."
> "control_interpolation"          [OT_STRING] = none
     "none|nearest|linear"
> "integrator"          [OT_INTEGRATOR] (not set)
     "An integrator creator function"
> "integrator_options"          [OT_DICTIONARY] = {"abstol": 0.0001}
     "Options to be passed to the integrator"
> "jac_for_sens"          [OT_BOOLEAN] = 0
     "Create the a Jacobian function and use this to calculate forward sensitivities"
> "jacobian_generator"          [OT_JACOBIANGENERATOR] (not set)
     "Function pointer that returns a Jacobian function given a set of desired Jacobian blocks, overrides internal routines"
> "minor_grid"          [OT_INTEGERVECTOR] (not set)
     "The local grid used on each major interval, with time normalized to 1. By default, option 'nf' is used to construct a linearly spaced grid."
> "monitor"          [OT_STRINGVECTOR] (not set)
     "Monitors to be activated"
Allowed values:  'inputs' 'outputs'
> "name"          [OT_STRING] = unnamed controlsimulator
> "nf"          [OT_INTEGER] = 1
     "Number of minor grained integration steps per major interval. nf>0 must hold. This option is not used when 'minor_grid' is provided."
> "number_of_adj_dir"          [OT_INTEGER] = 1
     "number of adjoint derivatives to be calculated simultanously"
> "number_of_fwd_dir"          [OT_INTEGER] = 1
     "number of forward derivatives to be calculated simultanously"
> "numeric_hessian"          [OT_BOOLEAN] = 0
     "Calculate Hessians numerically (using directional derivatives) rather than with the built-in method"
> "numeric_jacobian"          [OT_BOOLEAN] = 0
     "Calculate Jacobians numerically (using directional derivatives) rather than with the built-in method"
> "simulator_options"          [OT_DICTIONARY] (not set)
     "Options to be passed to the simulator"
> "sparse"          [OT_BOOLEAN] = 1
     "function is sparse"
> "sparsity_generator"          [OT_SPARSITYGENERATOR] (not set)
     "Function that provides sparsity for a given input output block, overrides internal routines"
> "store_jacobians"          [OT_BOOLEAN] = 0
     "keep references to generated Jacobians in order to avoid generating identical Jacobians multiple times"
> "user_data"          [OT_VOIDPTR] (not set)
     "A user-defined field that can be used to identify the function or pass additional information"
> "verbose"          [OT_BOOLEAN] = 0
     "verbose evaluation -- for debugging"

option errors
IpoptSolver

..........E......
======================================================================
ERROR: test_issue179B (__main__.Misctests)
----------------------------------------------------------------------
Traceback (most recent call last):
File "misc.py", line 58, in test_issue179B
print_sparsity()
File "misc.py", line 55, in print_sparsity
sparsity = calc_sparsity()
File "misc.py", line 49, in calc_sparsity
x = casadi.SX("x")
NameError: global name 'casadi' is not defined

----------------------------------------------------------------------
Ran 17 tests in 0.015s

FAILED (errors=1)

==============================
03. qpsolver.py
04. typemaps.py
05. sparsity.py
In python, sparsity.py failed:
==============================
returncode:  1
NZ constructor
diag
enlarge
:dense
:sparse
getNZDense
CCS format
[7](0,2,0,3,2,3,2) [6](0,2,4,4,6,7)
[6](0,2,4,4,6,7) [7](0,2,0,3,2,3,2)
Sparsity intersection
Reshape
rowcol constructor
sparsity indexing
[[ 0.  1.  1.  0.]
 [ 0.  0.  0.  0.]
 [ 0.  1.  0.  0.]]
[[ 0.  0.  0.  0.]
 [ 0.  0.  0.  0.]
 [ 0.  1.  0.  0.]]
(2,)
Sparsity union
vec MXFunction
vec SXFunction

.......E.......
======================================================================
ERROR: test_reshape (__main__.Sparsitytests)
----------------------------------------------------------------------
Traceback (most recent call last):
File "sparsity.py", line 189, in test_reshape
B=self.tomatrix(casadi.reshape(a,2,10)).toArray()
NameError: global name 'casadi' is not defined

----------------------------------------------------------------------
Ran 15 tests in 0.032s

FAILED (errors=1)

==============================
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
Dictionary constructor for MXFunction
Erase function
:dense
:sparse
outputMX/inputMX
identity MXFunction
identity SXFunction
IMatrix indexing
Indexing out of bounds
Limits of indexing
MXFunction indirection
:simple indirection
:double output flipover
:double input flipover
regression test #104
[-2,0]
Regression test for issue 107: +=
Test issue #134
Regression test issue #184
mapping
MXFunction null
printLimiting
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

....../home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py:181: RuntimeWarning: divide by zero encountered in log
frx=fr(x0)
mx.py:100: RuntimeWarning: divide by zero encountered in power
self.pool.append(lambda x: x[0]**(-2),lambda x : x**(-2),"^-2")
..................................E................
======================================================================
ERROR: test_indexinglimits (__main__.MXtests)
----------------------------------------------------------------------
Traceback (most recent call last):
File "mx.py", line 1748, in test_indexinglimits
y = casadi.MX("y", 3)
NameError: global name 'casadi' is not defined

----------------------------------------------------------------------
Ran 57 tests in 1.650s

FAILED (errors=1)

==============================
12. nlp.py
13. vectortools.py
In python, vectortools.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "vectortools.py", line 28, in <module>
from casadi.tools import *
ImportError: No module named tools

==============================
14. fx.py
15. ad.py
16. sx.py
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
:SXMatrix:fabs
:SXMatrix:fabs
:SXMatrix:sign
:SXMatrix:sign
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
:SXMatrix unary operations, jac:fabs
:SXMatrix unary operations, jac:fabs
:SXMatrix unary operations, jac:fabs
:SXMatrix unary operations, jac:fabs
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
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:fabs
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
SXMatrix(3,1) unary operation, jacobian
:SXMatrix unary operations, jacobian:sqrt
:SXMatrix unary operations, jacobian:sqrt
:SXMatrix unary operations, jacobian:sin
:SXMatrix unary operations, jacobian:sin
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:fabs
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
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:fabs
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
:SXMatrix:fabs
:SXMatrix:fabs
:SXMatrix:sign
:SXMatrix:sign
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
simplifications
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
equivalent
regression test #104
Regression test for issue 107: +=
Regression test #181
multivariate taylor expansions
SXFunction null
Primitive functions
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

........../home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py:181: RuntimeWarning: divide by zero encountered in log
frx=fr(x0)
sx.py:52: RuntimeWarning: divide by zero encountered in power
self.pool.append(lambda x: x[0]**(-2),lambda x : x**(-2),"^-2")
................E......E........
======================================================================
ERROR: test_indexinglimits (__main__.SXtests)
----------------------------------------------------------------------
Traceback (most recent call last):
File "sx.py", line 811, in test_indexinglimits
y = casadi.ssym("y", 3)
NameError: global name 'casadi' is not defined

======================================================================
ERROR: test_primitivefunctions (__main__.SXtests)
----------------------------------------------------------------------
Traceback (most recent call last):
File "sx.py", line 618, in test_primitivefunctions
test(casadi.sign,"sign",nums,[-1,-1,-1,-1,-1,0,1,1,1,1,1])
NameError: global name 'casadi' is not defined

----------------------------------------------------------------------
Ran 42 tests in 0.523s

FAILED (errors=2)

==============================
17. mx_jacobian_sparsity.py
Ran 17 tests, 6 fails.
make: *** [unittests_py] Error 1

