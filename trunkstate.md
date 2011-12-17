The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 6dac04153a6ac8c0fd6515419654c430d39779a9 -\> d811e9ab6b18a6ad4faa0dd8df5f9cdb8418ac79. 
Here's the log file: 
```
== Testing started Sat, 17 Dec 2011 03:07:14 +0000 ==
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
In python, integration.py failed:
==============================
returncode:  1
Bug that appears when rhs contains repeats
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 544
number of calls to the user's f function: 677
number of calls made to the linear solver setup function: 52
number of error test failures: 8
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 1.55513e-08
step size taken on the last internal step: 0.000520739
step size to be attempted on the next internal step: 0.000520739
current internal time reached: 0.40018

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 543
number of calls to the user's f function: 614
number of calls made to the linear solver setup function: 51
number of error test failures: 7
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 1.55513e-08
step size taken on the last internal step: 0.000532102
step size to be attempted on the next internal step: 0.000532102
current internal time reached: 0.400421

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 543
number of calls to the user's f function: 614
number of calls made to the linear solver setup function: 51
number of error test failures: 7
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 1.55513e-08
step size taken on the last internal step: 0.000532102
step size to be attempted on the next internal step: 0.000532102
current internal time reached: 0.400421

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 526
number of calls to the user's f function: 659
number of calls made to the linear solver setup function: 51
number of error test failures: 8
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 1.55513e-08
step size taken on the last internal step: 0.000635916
step size to be attempted on the next internal step: 0.000635916
current internal time reached: 0.400291

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 528
number of calls to the user's f function: 600
number of calls made to the linear solver setup function: 49
number of error test failures: 6
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 1.55513e-08
step size taken on the last internal step: 0.000607056
step size to be attempted on the next internal step: 0.000607056
current internal time reached: 0.400477

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 528
number of calls to the user's f function: 600
number of calls made to the linear solver setup function: 49
number of error test failures: 6
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 1.55513e-08
step size taken on the last internal step: 0.000607056
step size to be attempted on the next internal step: 0.000607056
current internal time reached: 0.400477

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

[[ -3.05044878e-12   0.00000000e+00   0.00000000e+00]
 [ -5.25246513e-13   0.00000000e+00   0.00000000e+00]
 [ -2.66038658e-09   0.00000000e+00   0.00000000e+00]]
CVodes integration: evaluation
CVodes integration: evaluation with MXFunction indirection
CVodes integration: evaluation time offset
former glibc error
CVodes integration: hessian to p: fwd-over-adjoint on integrator
CVodes integration: hessian to p: Jacobian of integrator.jacobian
CVodes integration: hessian to p: Jacobian of integrator.jacobian indirect
CVodes integration: hessian to p in an MX tree
-54.6937
CVodes integration: hessian to p in an MX tree
hessian
regression check for issue 92
jac= 6.17629e-07
regression check for issue 92
[2.71829,1.71829]
[2.71831,0]
regression check for issue 92
[2.71828,2.71828]
[2.71828,0]
CVodes integration: jacobian to q0
CVodes integration: jacobian to p
Linear ODE
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 2472
number of calls to the user's f function: 2498
number of calls made to the linear solver setup function: 147
number of error test failures: 4
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 2.09596e-09
step size taken on the last internal step: 0.000289238
step size to be attempted on the next internal step: 0.000289238
current internal time reached: 0.700232

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 2156
number of calls to the user's f function: 2249
number of calls made to the linear solver setup function: 130
number of error test failures: 1
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 1.60951e-15
step size taken on the last internal step: 0.000331861
step size to be attempted on the next internal step: 0.000331861
current internal time reached: 0.700164

Time spent in the ODE residual: 0.01 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 2156
number of calls to the user's f function: 2249
number of calls made to the linear solver setup function: 130
number of error test failures: 1
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 1.60951e-15
step size taken on the last internal step: 0.000331861
step size to be attempted on the next internal step: 0.000331861
current internal time reached: 0.700164

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

Mathieu ODE
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 520
number of calls to the user's f function: 542
number of calls made to the linear solver setup function: 46
number of error test failures: 3
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 1.69443e-08
step size taken on the last internal step: 0.00147306
step size to be attempted on the next internal step: 0.00147306
current internal time reached: 0.70051

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

[[ 0.62528701]
 [-0.43405208]]
Nonlinear ODE sys
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 261
number of calls to the user's f function: 302
number of calls made to the linear solver setup function: 34
number of error test failures: 4
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 3.41445e-08
step size taken on the last internal step: 0.00157577
step size to be attempted on the next internal step: 0.00157577
current internal time reached: 0.401146

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

1.1368
0.607234
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 360
number of calls to the user's f function: 379
number of calls made to the linear solver setup function: 41
number of error test failures: 1
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 2.98023e-15
step size taken on the last internal step: 0.00127145
step size to be attempted on the next internal step: 0.00127145
current internal time reached: 0.400989

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 261
number of calls to the user's f function: 302
number of calls made to the linear solver setup function: 34
number of error test failures: 4
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 3.41445e-08
step size taken on the last internal step: 0.00157577
step size to be attempted on the next internal step: 0.00157577
current internal time reached: 0.401146

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 264
number of calls to the user's f function: 323
number of calls made to the linear solver setup function: 34
number of error test failures: 3
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 3.41445e-08
step size taken on the last internal step: 0.00183277
step size to be attempted on the next internal step: 0.00183277
current internal time reached: 0.40051

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 261
number of calls to the user's f function: 302
number of calls made to the linear solver setup function: 34
number of error test failures: 4
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 3.41445e-08
step size taken on the last internal step: 0.00157577
step size to be attempted on the next internal step: 0.00157577
current internal time reached: 0.401146

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 264
number of calls to the user's f function: 323
number of calls made to the linear solver setup function: 34
number of error test failures: 3
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 3.41445e-08
step size taken on the last internal step: 0.00183277
step size to be attempted on the next internal step: 0.00183277
current internal time reached: 0.40051

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 261
number of calls to the user's f function: 324
number of calls made to the linear solver setup function: 34
number of error test failures: 4
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 3.41445e-08
step size taken on the last internal step: 0.00157828
step size to be attempted on the next internal step: 0.00157828
current internal time reached: 0.401218

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 261
number of calls to the user's f function: 324
number of calls made to the linear solver setup function: 34
number of error test failures: 4
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 3.41445e-08
step size taken on the last internal step: 0.00157828
step size to be attempted on the next internal step: 0.00157828
current internal time reached: 0.401218

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 302
number of calls to the user's f function: 340
number of calls made to the linear solver setup function: 38
number of error test failures: 1
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 2.98023e-15
step size taken on the last internal step: 0.00141574
step size to be attempted on the next internal step: 0.00141574
current internal time reached: 0.400529

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 302
number of calls to the user's f function: 340
number of calls made to the linear solver setup function: 38
number of error test failures: 1
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 2.98023e-15
step size taken on the last internal step: 0.00141574
step size to be attempted on the next internal step: 0.00141574
current internal time reached: 0.400529

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
number of steps taken by CVODES: 302
number of calls to the user's f function: 367
number of calls made to the linear solver setup function: 38
number of error test failures: 1
method order used on the last internal step: 5
method order to be used on the next internal step: 5
actual value of initial step size: 2.98023e-15
step size taken on the last internal step: 0.00141564
step size to be attempted on the next internal step: 0.00141564
current internal time reached: 0.400599

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.

[[ 0.          0.02704959]
 [ 0.          0.23082395]]
[[ 0.          0.        ]
 [ 0.          0.19488495]
 [ 0.          0.        ]
 [ 0.          1.1346571 ]]
parametrizeTime
CVodes integration: simulator
CVodes integration: simulator time offset

..........E............
======================================================================
ERROR: test_hessian2D (__main__.Integrationtests)
----------------------------------------------------------------------
Traceback (most recent call last):
File "integration.py", line 831, in test_hessian2D
I.input(INTEGRATOR_P).set(A_)
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 6182, in set
return _casadi.DMatrix_set(self, *args)
RuntimeError: The assertion "size1()==val.size1() && size2()==val.size2()" on line 1650 of file "/home/jg/programs/casadi/trunktester/testbed/./casadi/matrix/matrix.hpp" failed. 
Matrix<T>::set(Imatrix): shape mismatch. lhs is matrix of shape (4 x 1 dense), while rhs is shape (2 x 2 = 4 dense).


----------------------------------------------------------------------
Ran 23 tests in 1.202s

FAILED (errors=1)

==============================
05. mx.py
06. ocp.py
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
== Testing ended Sat, 17 Dec 2011 03:44:03 +0000 ==

