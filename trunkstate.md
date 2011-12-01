The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was ab1884cb222737dfbeb8e7289f92e5220a98b025 -\> 1cca7f711bd6d449f30fe37146c9bc3e3e2628e4. 
Here's the log file: 
```
== Testing started Thu, 01 Dec 2011 03:07:14 +0000 ==
make unittests_py in /test 
make unittests_oct in /test 
make examples_indoc_py in /test 
make examples_indoc_oct in /test 
make examples_indoc_cpp in /test 
make tutorials in /test 
make examples_code_py in /test 
Error occured during 'make examples_code_py' in /test.
=== begin STDERR ===
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py '../examples/python' -skipfiles="c_code_generation.py"
Running test in ../examples/python
01. simple_dae.py
02. sundials_testing.py
03. biegler_10_1.py
04. vdp_single_shooting.py
05. vdp_multiple_shooting.py
06. vdp_indirect_single_shooting.py
In ../examples/python, vdp_indirect_single_shooting.py failed:
==============================
returncode:  1
Hamiltonian:  (((lam_0*((((1-(x1*x1))*x0)-x1)+u))+(lam_1*x0))+(((x0*x0)+(x1*x1))+(u*u)))
optimal control:  fmax(fmin(((-lam_0)/2),1),-0.75)

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
Ipopt is released as open source code under the Eclipse Public License (EPL).
For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

This is Ipopt version 3.9.3, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        4
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
variables with only lower bounds:        0
variables with lower and upper bounds:        0
variables with only upper bounds:        0
Total number of equality constraints.................:        2
Total number of inequality constraints...............:        0
inequality constraints with only lower bounds:        0
inequality constraints with lower and upper bounds:        0
inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
0  0.0000000e+00 1.19e+02 0.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
1  2.2420255e+01 1.18e+02 2.52e+01  -1.0 3.84e+00    -  1.00e+00 1.00e+00h  1
2  2.6224763e+01 6.91e-01 3.30e+01  -1.0 8.83e+00    -  1.00e+00 1.00e+00h  1
3  2.6080419e+01 1.76e-01 1.83e+01  -1.0 1.18e-01    -  1.00e+00 1.00e+00h  1
4  2.5644992e+01 4.18e-02 3.06e+01  -1.0 8.70e-02    -  1.00e+00 1.00e+00h  1
5  2.5208130e+01 1.34e-02 1.31e+01  -1.0 6.31e-02    -  1.00e+00 1.00e+00f  1
6  2.4997454e+01 3.51e-03 2.99e+01  -1.0 4.01e-02    -  1.00e+00 1.00e+00f  1
7  2.4929397e+01 8.73e-04 2.34e+01  -1.0 1.83e-02    -  1.00e+00 1.00e+00h  1
8  2.4814992e+01 1.87e-04 1.03e+01  -1.7 1.40e-02    -  1.00e+00 1.00e+00f  1
9  2.4712475e+01 4.29e-05 1.55e+02  -2.5 9.06e-03    -  1.00e+00 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
10  2.4765870e+01 3.15e-05 1.42e+03  -2.5 5.44e-03    -  1.00e+00 1.00e+00h  1
11  2.4683290e+01 2.12e-05 5.39e+02  -2.5 7.47e-03    -  1.00e+00 1.00e+00f  1
12  2.4664101e+01 4.90e-06 6.13e+02  -2.5 1.95e-03    -  1.00e+00 1.00e+00f  1
13  2.4673733e+01 2.63e-07 5.75e+01  -2.5 8.45e-04    -  1.00e+00 1.00e+00h  1
14  2.4674484e+01 3.83e-09 7.03e-02  -2.5 7.28e-05    -  1.00e+00 1.00e+00h  1
15  2.4674494e+01 3.03e-10 4.55e-04  -3.8 9.77e-07    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 15

                                   (scaled)                 (unscaled)
Objective...............:   2.4674493578852282e+01    2.4674493578852282e+01
Dual infeasibility......:   4.4408920985006262e-16    4.4408920985006262e-16
Constraint violation....:   3.0298076954533758e-10    3.8649481636634630e-05
Complementarity.........:   0.0000000000000000e+00    0.0000000000000000e+00
Overall NLP error.......:   3.0298076954533758e-10    3.8649481636634630e-05


Number of objective function evaluations             = 16
Number of objective gradient evaluations             = 16
Number of equality constraint evaluations            = 16
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 16
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 15
Total CPU secs in IPOPT (w/o function evaluations)   =      0.040
Total CPU secs in NLP function evaluations           =      0.480

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0.01 s.
time spent in eval_jac_g: 0.08 s.
time spent in eval_h: 0.45 s.

CasADi warning: "Exact Hessian calculation for MX is still experimental" issued  on line 242 of file "/home/jg/programs/casadi/trunktester/testbed/casadi/fx/nlp_solver_internal.cpp". 
Traceback (most recent call last):
File "vdp_indirect_single_shooting.py", line 123, in <module>
simulator.evaluate()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 10567, in evaluate
return _casadi.FX_evaluate(self, nfdir, nadir)
RuntimeError: The assertion "len==size()" on line 1586 of file "/home/jg/programs/casadi/trunktester/testbed/./casadi/matrix/matrix.hpp" failed. 
Matrix<T>::setArray: Dimension mismatch.
I am a matrix of shape 0 x 1 = 0 ready to be filled up with 0 non-zero elements,
but you supplied something with 4 non-zero elements.


==============================
07. vdp_collocation.py
08. thermodynamics_example.py
Ran 8 tests, 1 fails.
=== end STDOUT ===
make examples_code_cpp in /test 
== Testing ended Thu, 01 Dec 2011 03:48:06 +0000 ==

