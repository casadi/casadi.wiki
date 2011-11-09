The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was cc9bd4fa90f2041d404d5260d58193695bed83fc -\> c872b16d359d38a59301bb96dbb52abeafa88d5b. 
Here's the log file: 
```
== Testing started Wed, 09 Nov 2011 16:06:23 +0000 ==
make unittests_py in /test 
make unittests_oct in /test 
make examples_indoc_py in /test 
Error occured during 'make examples_indoc_py' in /test.
=== begin STDERR ===
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py '../documentation/examples'
Running test in ../documentation/examples
01. expand.py
02. pyfunction.py
03. printme.py
04. tolerance.py
05. simulator.py
06. idas.py
07. createParent.py
08. veccat.py
09. mapping.py
10. symbolicsubstitution.py
11. jacSparsity.py
In ../documentation/examples/SX, jacSparsity.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "jacSparsity.py", line 9, in <module>
x = symbolic("x",40)
NameError: name 'symbolic' is not defined

==============================
12. SXFunction_constr_py.py
In ../documentation/examples/SX, SXFunction_constr_py.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "SXFunction_constr_py.py", line 6, in <module>
y = symbolic("y",2,1) # A matrix symbolic
NameError: name 'symbolic' is not defined

==============================
13. generateCode.py
14. countNodes.py
15. ipopt.py
In ../documentation/examples/solvers, ipopt.py failed:
==============================
returncode:  1

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
Ipopt is released as open source code under the Eclipse Public License (EPL).
For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

This is Ipopt version 3.9.3, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        0

Total number of variables............................:        1
variables with only lower bounds:        0
variables with lower and upper bounds:        1
variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
inequality constraints with only lower bounds:        0
inequality constraints with lower and upper bounds:        0
inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
0  1.0000000e+00 0.00e+00 2.00e+00   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
1  4.4444445e-01 0.00e+00 1.62e+00  -5.0 1.67e+00    -  8.49e-01 1.00e+00f  1
2  1.0294554e-04 0.00e+00 1.43e-02  -1.0 6.57e-01    -  9.53e-01 1.00e+00f  1
3  4.1837062e-13 0.00e+00 2.42e-05  -3.3 1.01e-02    -  9.96e-01 1.00e+00f  1
4  8.7456296e-24 0.00e+00 2.51e-08  -9.1 6.47e-07    -  9.99e-01 1.00e+00f  1
5  3.8913290e-17 0.00e+00 2.44e-17  -6.2 6.24e-09    -  1.00e+00 1.00e+00f  1
6  8.4323185e-23 0.00e+00 2.04e-17  -9.0 6.23e-09    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:   8.4323185147689726e-23    8.4323185147689726e-23
Dual infeasibility......:   2.0387037484116742e-17    2.0387037484116742e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   9.0909133587782574e-10    9.0909133587782574e-10
Overall NLP error.......:   9.0909133587782574e-10    9.0909133587782574e-10


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.010
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
1-by-1 matrix:
[[1 ]]


Traceback (most recent call last):
File "ipopt.py", line 40, in <module>
x=symbolic("x",n)
NameError: name 'symbolic' is not defined

==============================
16. exacthessian.py
17. KinsolSolver.py
18. LinearSolver.py
19. minmax.py
20. minmax.py
Ran 20 tests, 3 fails.
=== end STDOUT ===
make examples_indoc_oct in /test 
Error occured during 'make examples_indoc_oct' in /test.
=== begin STDERR ===
=== end STDERR ===
=== begin STDOUT ===
python internal/test_oct.py '../documentation/examples'
Running test in ../documentation/examples
01. SXFunction_constr_oct.m
In ../documentation/examples/SX, SXFunction_constr_oct.m failed:
==============================
returncode:  127
GNU Octave, version 3.2.4
Copyright (C) 2009 John W. Eaton and others.
This is free software; see the source code for copying conditions.
There is ABSOLUTELY NO WARRANTY; not even for MERCHANTABILITY or
FITNESS FOR A PARTICULAR PURPOSE.  For details, type `warranty'.

Octave was configured for "x86_64-pc-linux-gnu".

Additional information about Octave is available at http://www.octave.org.

Please contribute if you find this software useful.
For more information, visit http://www.octave.org/help-wanted.html

Report bugs to <bug@octave.org> (but first, please read
http://www.octave.org/bugs.html to learn how to write a helpful report).

For information about changes from previous versions, type `news'.


error: `symbolic' undefined near line 5 column 5
error: called from:
error:   SXFunction_constr_oct.m at line 5, column 3

==============================
Ran 1 tests, 1 fails.
=== end STDOUT ===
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
03. matrix.py
04. sx_advanced.py
In ../documentation/tutorials/python/src/symbolics, sx_advanced.py failed:
==============================
returncode:  1
((w*w),)
((w*w),)
((w*w),)

Traceback (most recent call last):
File "sx_advanced.py", line 25, in <module>
k=symbolic("d",2,2)
NameError: name 'symbolic' is not defined

==============================
05. mx.py
06. sxfunction.py
In ../documentation/tutorials/python/src/symbolics, sxfunction.py failed:
==============================
returncode:  1
1-by-1 matrix:
[[(sin((x*x))+(x*x)) ]]

1 -> 1
1-by-1 matrix:
[[x ]]
 <class 'casadi.casadi.SXMatrix'>
1-by-1 matrix:
[[(sin((x*x))+(x*x)) ]]
 <class 'casadi.casadi.SXMatrix'>
1-by-1 matrix:
[[3.2432 ]]

<class 'casadi.casadi.DMatrix'>
1-by-1 matrix:
[[9.41212 ]]

((sin(((x*x)*(x*x)))+((x*x)*(x*x))),)
((sin((2*2))+(2*2)),)
1-by-1 matrix:
[[((cos((x*x))*(x+x))+(x+x)) ]]


Traceback (most recent call last):
File "sxfunction.py", line 64, in <module>
x = symbolic("x") # 1 by 1 matrix serves as scalar
NameError: name 'symbolic' is not defined

==============================
07. sx.py
In ../documentation/tutorials/python/src/symbolics, sx.py failed:
==============================
returncode:  1
<class 'casadi.casadi.SX'>
z
5
<class 'casadi.casadi.SXMatrix'>
1-by-1 matrix:
[[(x+y) ]]

1-by-1 matrix:
[[(((x+y)*2)+x) ]]

1-by-1 matrix:
[[((((x+y)*2)+x)-x) ]]

None
1-by-1 matrix:
[[(5+7) ]]

1-by-1 matrix:
[[0 ]]

1-by-1 matrix:
[[x ]]

object address before: 36655440
1-by-1 matrix:
[[((((x+y)*2)+x)-x) ]]

object address after: 34651664
1-by-1 matrix:
[[(x*2) ]]

1-by-1 matrix:
[[(x+y) ]]

1-by-1 matrix:
[[((x*2)+y) ]]


Traceback (most recent call last):
File "sx.py", line 50, in <module>
x=symbolic("x")
NameError: name 'symbolic' is not defined

==============================
08. withnumpy.py
In ../documentation/tutorials/python/src/symbolics, withnumpy.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "withnumpy.py", line 8, in <module>
X=symbolic('X',2,2)
NameError: name 'symbolic' is not defined

==============================
Ran 8 tests, 4 fails.
=== end STDOUT ===
make examples_code_py in /test 
make examples_code_cpp in /test 
== Testing ended Wed, 09 Nov 2011 16:46:51 +0000 ==

