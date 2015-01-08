The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [8259fc279793f2fb5eaeaf340eb1c006e6a47e57](https://github.com/casadi/casadi/commit/8259fc279793f2fb5eaeaf340eb1c006e6a47e57), changelist . 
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
In python, linearsolver.py failed:
==============================
returncode:  1
[('csparse', {}), ('lapacklu', {}), ('lapackqr', {}), ('symbolicqr', {})]
**********
**********
**********
**********
**********
**********
**********
**********
**********
**********

[[1.5, 00, 00, 00, 00, 00, 00, 00, 00, 00], 
 [0, 3, 00, 00, 00, 00, 00, 00, 00, 00], 
 [0, 0, 4.5, 00, 00, 00, 00, 00, 00, 00], 
 [0, 0, 0, 6, 00, 00, 00, 00, 00, 00], 
 [0, -1.16515, -1.53624, 1.89589, 7.5, 00, 00, 00, 00, 00], 
 [0, 0.900826, 0, 0, 0, 10.0545, 00, 00, 00, 00], 
 [0, 0.465662, 1.48825, 0, 0, 0, 10.5, 00, 00, 00], 
 [0, 0, 0, 0, -0.179925, 0, 0.356366, 13.7859, 00, 00], 
 [0, 0, 0, 0, 0, 0, 0, 0, 13.5, 00], 
 [0, 0, 0, 0, 0, 0, 0.706573, 0.126912, 0, 13.8269]]
*.........
**........
***.......
****......
*****.....
******....
*******...
********..
*********.
**********

[[1, 00, 00, 00, 00, 00, 00, 00, 00, 00], 
 [00, 2, 00, 00, 00, 00, 00, 00, 00, 00], 
 [00, 00, 3, 00, 00, 00, 00, 00, 00, 00], 
 [00, 00, 00, 4, 00, 00, 00, 00, 00, 00], 
 [00, 00, 00, 00, 5, 00, 00, 00, 00, 00], 
 [00, 00, 00, 00, 00, 6, 00, 00, 00, 00], 
 [00, 00, 00, 00, 00, 00, 7, 00, 00, 00], 
 [00, 00, 00, 00, 00, 00, 00, 8, 00, 00], 
 [00, 00, 00, 00, 00, 00, 00, 00, 9, 00], 
 [00, 00, 00, 00, 00, 00, 00, 00, 00, 10]]
*.........
.*........
..*.......
...*......
....*.....
.....*....
......*...
.......*..
........*.
.........*
csparse
[[ 0.35239251  0.46306042]
 [ 0.46306042  1.61898138]]
here: 
[[-3.74344e-07, 2.23518e-07, -1.56552e-07, -1.44823e-07], 
 [2.23518e-07, -4.49047e-08, 1.52182e-08, -6.51982e-08], 
 [-1.56552e-07, 1.52182e-08, -1.00917e-07, 9.57701e-08], 
 [-1.44823e-07, -6.51982e-08, 9.57701e-08, 2.03413e-07]]
[[ 0.10781854]]
here: 
[[-2.87816e-08, 2.22946e-10, 4.47002e-09], 
 [2.22946e-10, 1.06208e-09, 2.42602e-09], 
 [4.47002e-09, 2.42602e-09, 4.99735e-09]]
[[ 1.34157758  0.86168529  1.00402212]
 [ 0.86168529  0.80295917  0.74763122]
 [ 1.00402212  0.74763122  1.94760416]]
here: 
[[-5.75857e-07, -7.85156e-08, 2.41648e-07, 3.6836e-07, 5.94819e-07], 
 [-7.85156e-08, -1.9977e-07, 3.94148e-07, 3.63819e-07, 6.45664e-07], 
 [2.41648e-07, 3.94148e-07, -4.70701e-08, -3.52815e-07, -9.56064e-07], 
 [3.6836e-07, 3.63819e-07, -3.52815e-07, -5.3654e-07, -1.13309e-06], 
 [5.94819e-07, 6.45664e-07, -9.56064e-07, -1.13309e-06, -1.97284e-06]]
[[ 1.18502374  1.22857539]
 [ 1.22857539  1.81927105]]
here: 
[[0, 9.97664e-08, 0, 1.53723e-07], 
 [9.97664e-08, -1.78305e-06, 3.10732e-07, 4.24168e-07], 
 [0, 3.10732e-07, 0, -3.01564e-08], 
 [1.53723e-07, 4.24168e-07, -3.01564e-08, 1.27422e-06]]
[[ 1.59923052]]
here: 
[[-5.74813e-23, -2.37003e-24, -1.3513e-07, 5.00481e-07, -3.18488e-07], 
 [-2.37003e-24, -6.93391e-26, -2.56899e-09, 9.51477e-09, -6.05485e-09], 
 [-1.3513e-07, -2.56899e-09, -4.28891e-07, 8.05736e-07, -4.32074e-07], 
 [5.00481e-07, 9.51477e-09, 8.05736e-07, -8.51382e-08, -2.44586e-07], 
 [-3.18488e-07, -6.05485e-09, -4.32074e-07, -2.44586e-07, 3.45769e-07]]
csparse
lapacklu
lapackqr
symbolicqr
csparse
lapacklu
lapackqr
symbolicqr
csparse
lapacklu
lapackqr
symbolicqr
csparse
lapacklu
lapackqr
symbolicqr
csparse
lapacklu
lapackqr
symbolicqr
csparse
lapacklu
lapackqr
symbolicqr
csparse
lapacklu
lapackqr
symbolicqr
csparse
lapacklu
lapackqr
symbolicqr
csparse
lapacklu
lapackqr
symbolicqr
csparse
lapacklu
lapackqr
symbolicqr

CasADi warning: "PluginInterface: Solver csparsecholesky is already in use. Ignored." issued  on line 118 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/function/plugin_interface.hpp". 
test_cholesky (__main__.LinearSolverTests) ... ok
test_cholesky2 (__main__.LinearSolverTests) ... ok
test_large_sparse (__main__.LinearSolverTests) ... ERROR
test_nullspace (__main__.LinearSolverTests) ... ok
test_pseudo_inverse (__main__.LinearSolverTests) ... ok
test_simple (__main__.LinearSolverTests) ... ok
test_simple_function_direct (__main__.LinearSolverTests) ... ok
test_simple_function_indirect (__main__.LinearSolverTests) ... ok
test_simple_solve (__main__.LinearSolverTests) ... ok
test_simple_solve_dmatrix (__main__.LinearSolverTests) ... ok
test_simple_solve_node (__main__.LinearSolverTests) ... ok
test_simple_trans (__main__.LinearSolverTests) ... ok

======================================================================
ERROR: test_large_sparse (__main__.LinearSolverTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "linearsolver.py", line 497, in test_large_sparse
    for As_,A_ in [(As,A),(dense(As),dense(A)),(dense(As).T,dense(A).T),(dense(As.T),dense(A.T)),(As.T,A.T)]:
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py", line 15953, in dense
    return _casadi.dense(*args)
NotImplementedError: Wrong number or type of arguments for overloaded function 'dense'.
  Possible Python usages are:
    dense(array(int) )
    dense(array(double) )
    dense(SX)
You have: dense(MX)


----------------------------------------------------------------------
Ran 12 tests in 3.369s

FAILED (errors=1)

==============================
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
In python, mx.py failed:
==============================
returncode:  1
<function test_MX_shapes at 0x2b26564772a8>
slow <function test_MX_shapes at 0x2b26564772a8>
<function test_MXConstant at 0x2b2656477320>
MX constructor
MXFunction single input, single output
MX(1,1) unary operation, jacobian
SX(1,1) unary operation, jacobian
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
:MX:^1
:MX:^1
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
:MX:fmin
:MX:fmin
:MX:fmax
:MX:fmax
:MX:mul(Matrix,Matrix.T)
:MX:mul(Matrix,Matrix.T)
:MX:arctan2
:MX:arctan2
:MX:mul(Matrix,Matrix.T)
:MX:mul(Matrix,Matrix.T)
SX binary operations
:MX:Matrix+Matrix
:MX:Matrix+Matrix
:MX:Matrix-Matrix
:MX:Matrix-Matrix
:MX:Matrix*Matrix
:MX:Matrix*Matrix
:MX:fmin
:MX:fmin
:MX:fmax
:MX:fmax
:MX:mul(Matrix,Matrix.T)
:MX:mul(Matrix,Matrix.T)
:MX:arctan2
:MX:arctan2
:MX:mul(Matrix,Matrix.T)
:MX:mul(Matrix,Matrix.T)
bool
compositions of vec, trans, reshape with vertcat
compositions of vec, trans, reshape with horzcat
compositions of vec, trans, reshape with vertcat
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
vertcat: [MX(horzsplit(horzsplit(x){0}){0}), MX(horzsplit(horzsplit(x){0}){1}), MX(y), MX(horzsplit(horzsplit(x){1}){0}), MX(horzsplit(horzsplit(x){1}){1}), MX(y), MX(horzsplit(horzsplit(x){2}){0}), MX(horzsplit(horzsplit(x){2}){1}), MX(y), MX(horzsplit(horzsplit(x){3}){0}), MX(horzsplit(horzsplit(x){3}){1}), MX(y), MX(horzsplit(horzsplit(x){4}){0}), MX(horzsplit(horzsplit(x){4}){1}), MX(y)]
result: horzcat(horzsplit(horzsplit(x){0}){0}, horzsplit(horzsplit(x){0}){1}, y, horzsplit(horzsplit(x){1}){0}, horzsplit(horzsplit(x){1}){1}, y, horzsplit(horzsplit(x){2}){0}, horzsplit(horzsplit(x){2}){1}, y, horzsplit(horzsplit(x){3}){0}, horzsplit(horzsplit(x){3}){1}, y, horzsplit(horzsplit(x){4}){0}, horzsplit(horzsplit(x){4}){1}, y)
vertcat: [MX(horzsplit(horzsplit(x){0}){0}), MX(horzsplit(horzsplit(x){0}){1}), MX(horzsplit(horzsplit(x){1}){0}), MX(horzsplit(horzsplit(x){1}){1}), MX(horzsplit(horzsplit(x){2}){0}), MX(horzsplit(horzsplit(x){2}){1}), MX(horzsplit(horzsplit(x){3}){0}), MX(horzsplit(horzsplit(x){3}){1}), MX(horzsplit(horzsplit(x){4}){0}), MX(horzsplit(horzsplit(x){4}){1})]
result: horzcat(horzsplit(horzsplit(x){0}){0}, horzsplit(horzsplit(x){0}){1}, horzsplit(horzsplit(x){1}){0}, horzsplit(horzsplit(x){1}){1}, horzsplit(horzsplit(x){2}){0}, horzsplit(horzsplit(x){2}){1}, horzsplit(horzsplit(x){3}){0}, horzsplit(horzsplit(x){3}){1}, horzsplit(horzsplit(x){4}){0}, horzsplit(horzsplit(x){4}){1}, y)
[MX(y), MX(a), MX(b), MX(c), MX(d), MX(e), MX(z)]
[MX(horzsplit(horzcat(y, a, b, c, d, e, z)){0}), MX(horzsplit(horzcat(y, a, b, c, d, e, z)){1}), MX(horzsplit(horzcat(y, a, b, c, d, e, z)){2}), MX(z)]
[MX(horzsplit(horzcat(y, zz, z, zz)){0}), MX(horzsplit(horzcat(y, zz, z, zz)){1}), MX(zz)]
[MX(horzsplit(horzcat(y, zz, z, zz)){0}), MX(horzsplit(horzcat(y, zz, z, zz)){1})]
[MX(zz), MX(zz)]
[MX(horzsplit(horzcat(zz, a, b, c, d, e)){0}), MX(horzsplit(horzcat(zz, a, b, c, d, e)){1}), MX(a), MX(b), MX(c), MX(d), MX(e)]
[MX(horzsplit(horzcat(a, b, c, d, e, aa)){0}), MX(aa)]
[MX(horzsplit(horzcat(a, b, c, d, e, aa)){0}), MX(horzsplit(horzcat(a, b, c, d, e, aa)){1}), MX(horzsplit(horzcat(a, b, c, d, e, aa)){2})]
[MX(horzsplit(horzcat(a, b, c, d, e, aa)){0}), MX(horzsplit(horzcat(a, b, c, d, e, aa)){1})]
identity MXFunction
identity SXFunction
IMatrix indexing
Indexing out of bounds
Limits of indexing
Regression test for issue 107: +=
Regression test issue #184
jacobian
((a+b)*c) function("expand_unnamed_mx_function").call([a, b, c]){0} function("expand_unnamed_mx_function").call([(a+b), c]){0}
[DMatrix(
[[10.89, 10.89], 
 [10.89, 10.89]]), DMatrix(
[[10.89, 10.89], 
 [10.89, 10.89]]), DMatrix(
[[10.89, 10.89], 
 [10.89, 10.89]])]
MXFunction null
printLimiting
regression #491
reshape

[[0, 00, 00], 
 [1, 3, 00], 
 [2, 4, 5]]
[0, 1, 3, 2, 4, 5]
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
sparsity
Check subscripted assignment
Check if non-symbolic inputs are caught
trans
Truth values
unite operation
vertcat
vertcat: [MX(vertsplit(vertsplit(x){0}){0}), MX(vertsplit(vertsplit(x){0}){1}), MX(y), MX(vertsplit(vertsplit(x){1}){0}), MX(vertsplit(vertsplit(x){1}){1}), MX(y), MX(vertsplit(vertsplit(x){2}){0}), MX(vertsplit(vertsplit(x){2}){1}), MX(y), MX(vertsplit(vertsplit(x){3}){0}), MX(vertsplit(vertsplit(x){3}){1}), MX(y), MX(vertsplit(vertsplit(x){4}){0}), MX(vertsplit(vertsplit(x){4}){1}), MX(y)]
result: vertcat(vertsplit(vertsplit(x){0}){0}, vertsplit(vertsplit(x){0}){1}, y, vertsplit(vertsplit(x){1}){0}, vertsplit(vertsplit(x){1}){1}, y, vertsplit(vertsplit(x){2}){0}, vertsplit(vertsplit(x){2}){1}, y, vertsplit(vertsplit(x){3}){0}, vertsplit(vertsplit(x){3}){1}, y, vertsplit(vertsplit(x){4}){0}, vertsplit(vertsplit(x){4}){1}, y)
vertcat: [MX(vertsplit(vertsplit(x){0}){0}), MX(vertsplit(vertsplit(x){0}){1}), MX(vertsplit(vertsplit(x){1}){0}), MX(vertsplit(vertsplit(x){1}){1}), MX(vertsplit(vertsplit(x){2}){0}), MX(vertsplit(vertsplit(x){2}){1}), MX(vertsplit(vertsplit(x){3}){0}), MX(vertsplit(vertsplit(x){3}){1}), MX(vertsplit(vertsplit(x){4}){0}), MX(vertsplit(vertsplit(x){4}){1})]
result: vertcat(vertsplit(vertsplit(x){0}){0}, vertsplit(vertsplit(x){0}){1}, vertsplit(vertsplit(x){1}){0}, vertsplit(vertsplit(x){1}){1}, vertsplit(vertsplit(x){2}){0}, vertsplit(vertsplit(x){2}){1}, vertsplit(vertsplit(x){3}){0}, vertsplit(vertsplit(x){3}){1}, vertsplit(vertsplit(x){4}){0}, vertsplit(vertsplit(x){4}){1}, y)
[MX(y), MX(a), MX(b), MX(c), MX(d), MX(e), MX(z)]
[MX(vertsplit(vertcat(y, a, b, c, d, e, z)){0}), MX(vertsplit(vertcat(y, a, b, c, d, e, z)){1}), MX(vertsplit(vertcat(y, a, b, c, d, e, z)){2}), MX(z)]
[MX(vertsplit(vertcat(y, zz, z, zz)){0}), MX(vertsplit(vertcat(y, zz, z, zz)){1}), MX(zz)]
[MX(vertsplit(vertcat(y, zz, z, zz)){0}), MX(vertsplit(vertcat(y, zz, z, zz)){1})]
[MX(zz), MX(zz)]
[MX(vertsplit(vertcat(zz, a, b, c, d, e)){0}), MX(vertsplit(vertcat(zz, a, b, c, d, e)){1}), MX(a), MX(b), MX(c), MX(d), MX(e)]
[MX(vertsplit(vertcat(a, b, c, d, e, aa)){0}), MX(aa)]
[MX(vertsplit(vertcat(a, b, c, d, e, aa)){0}), MX(vertsplit(vertcat(a, b, c, d, e, aa)){1}), MX(vertsplit(vertcat(a, b, c, d, e, aa)){2})]
[MX(vertsplit(vertcat(a, b, c, d, e, aa)){0}), MX(vertsplit(vertcat(a, b, c, d, e, aa)){1})]

test_MX1 (__main__.MXtests) ... ok
test_MXConstant (__main__.MXtests) ... skipped 'Ignoring memory_heavy tests (--ignore_memory_heavy)'
test_MXFunction1 (__main__.MXtests) ... ok
test_MXJacobian (__main__.MXtests) ... ok
test_MXJacobians (__main__.MXtests) ... ok
test_MXSparse (__main__.MXtests) ... ok
test_MX_const_sp (__main__.MXtests) ... ok
test_MX_shapes (__main__.MXtests) ... skipped 'Ignoring memory_heavy tests (--ignore_memory_heavy)'
test_MXalgebraDense (__main__.MXtests) ... ok
test_MXalgebraSparse (__main__.MXtests) ... ok
test_MXalgebraSparseSparse (__main__.MXtests) ... ok
test_MXbinary (__main__.MXtests) ... ok
test_MXbinarySparse (__main__.MXtests) ... ok
test_MXbool (__main__.MXtests) ... ok
test_MXcompose (__main__.MXtests) ... ok
test_MXcompose2 (__main__.MXtests) ... ok
test_MXcompose3 (__main__.MXtests) ... ok
test_MXcompose4 (__main__.MXtests) ... ok
test_MXd_mapping (__main__.MXtests) ... ok
test_MXd_substractionl (__main__.MXtests) ... ok
test_MXd_trivial (__main__.MXtests) ... ok
test_MXfunction2 (__main__.MXtests) ... ok
test_MXfunction3 (__main__.MXtests) ... ok
test_MXfunction3b (__main__.MXtests) ... ok
test_MXfunction4 (__main__.MXtests) ... ok
test_MXfunction5 (__main__.MXtests) ... ok
test_MXineq (__main__.MXtests) ... ok
test_MXorder (__main__.MXtests) ... ok
test_MXreshape (__main__.MXtests) ... ok
test_MXslicingnew (__main__.MXtests) ... ok
test_MXtrans (__main__.MXtests) ... ok
test_MXvec (__main__.MXtests) ... ok
test_MXvecNZ (__main__.MXtests) ... ok
test_MXvertcat (__main__.MXtests) ... ok
test_MatrixAlgebraTableDense (__main__.MXtests) ... ok
test_bizarre_bug (__main__.MXtests) ... ERROR
test_blockcat (__main__.MXtests) ... ok
test_blocksplit (__main__.MXtests) ... ok
test_bug_1042 (__main__.MXtests) ... ok
test_bug_1042bis (__main__.MXtests) ... ok
test_bug_1042tris (__main__.MXtests) ... ok
test_bug_1046 (__main__.MXtests) ... ok
test_chaining (__main__.MXtests) ... ok
test_constmxmul (__main__.MXtests) ... ok
test_dependsOn (__main__.MXtests) ... ok
test_diagcat (__main__.MXtests) ... ok
test_empty_symm_jac (__main__.MXtests) ... ok
test_erase (__main__.MXtests) ... ok
test_getSymbols (__main__.MXtests) ... ok
test_getinputExpr (__main__.MXtests) ... ok
test_graph_substitute (__main__.MXtests) ... ok
test_horzcat_simp (__main__.MXtests) ... ok
test_horzsplit (__main__.MXtests) ... ok
test_horzsplit_simp (__main__.MXtests) ... ok
test_identityMX (__main__.MXtests) ... ok
test_identitySX (__main__.MXtests) ... ok
test_if_else (__main__.MXtests) ... ok
test_if_else_zero (__main__.MXtests) ... ok
test_imatrix_index (__main__.MXtests) ... ok
test_indexingOutOfBounds (__main__.MXtests) ... ok
test_indexinglimits (__main__.MXtests) ... ok
test_isRegular (__main__.MXtests) ... ok
test_issue1041 (__main__.MXtests) ... ok
test_issue107 (__main__.MXtests) ... ok
test_issue184 (__main__.MXtests) ... ok
test_issue83 (__main__.MXtests) ... ok
test_iter (__main__.MXtests) ... ok
test_jacobian_empty (__main__.MXtests) ... ok
test_jacobian_tools (__main__.MXtests) ... ok
test_kron (__main__.MXtests) ... ok
test_matrix_expand (__main__.MXtests) ... ok
test_mul (__main__.MXtests) ... ok
test_mul_sparsity (__main__.MXtests) ... ok
test_mul_zero_wrong (__main__.MXtests) ... ok
test_mxnull (__main__.MXtests) ... ok
test_mxnullop (__main__.MXtests) ... ok
test_mxnulloutput (__main__.MXtests) ... ok
test_null (__main__.MXtests) ... ok
test_printLimiting (__main__.MXtests) ... ok
test_regression491 (__main__.MXtests) ... ok
test_repmat (__main__.MXtests) ... ok
test_reshape (__main__.MXtests) ... ok
test_reshape_sp (__main__.MXtests) ... ok
test_scalarMX (__main__.MXtests) ... ok
test_setSparse (__main__.MXtests) ... ok
test_singularcat (__main__.MXtests) ... ok
test_sparsity_indexing (__main__.MXtests) ... ok
test_subsass (__main__.MXtests) ... ok
test_symbolcheck (__main__.MXtests) ... ok
test_ticket (__main__.MXtests) ... ok
test_trans (__main__.MXtests) ... ok
test_transpose_bug (__main__.MXtests) ... ERROR
test_tril2symm (__main__.MXtests) ... ok
test_truth (__main__.MXtests) ... ok
test_unite (__main__.MXtests) ... ok
test_veccats (__main__.MXtests) ... ok
test_vertcat (__main__.MXtests) ... ok
test_vertcat_empty (__main__.MXtests) ... skipped 'known bug (run with --known_bugs to include it)'
test_vertcat_simp (__main__.MXtests) ... ok
test_vertsplit (__main__.MXtests) ... ok
test_vertsplit_derivative (__main__.MXtests) ... ok
test_vertsplit_simp (__main__.MXtests) ... ok

======================================================================
ERROR: test_bizarre_bug (__main__.MXtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "mx.py", line 2221, in test_bizarre_bug
    R= MXFunction([As,Bs],[solve(dense(Ast),Bs,"csparse")])
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py", line 15953, in dense
    return _casadi.dense(*args)
NotImplementedError: Wrong number or type of arguments for overloaded function 'dense'.
  Possible Python usages are:
    dense(array(int) )
    dense(array(double) )
    dense(SX)
You have: dense(MX)


======================================================================
ERROR: test_transpose_bug (__main__.MXtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "mx.py", line 2177, in test_transpose_bug
    f = MXFunction([As],[dense(As.T),dense(As).T,As.T,As,dense(As)])
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py", line 15953, in dense
    return _casadi.dense(*args)
NotImplementedError: Wrong number or type of arguments for overloaded function 'dense'.
  Possible Python usages are:
    dense(array(int) )
    dense(array(double) )
    dense(SX)
You have: dense(MX)


----------------------------------------------------------------------
Ran 102 tests in 3.004s

FAILED (errors=2, skipped=3)

==============================
19. nlp.py
20. vectortools.py
21. function.py
22. lpsolver.py
23. ad.py
24. socpsolver.py
25. sx.py
26. mx_jacobian_sparsity.py
Ran 26 tests, 2 fails.
make: *** [unittests_py] Error 1

```
