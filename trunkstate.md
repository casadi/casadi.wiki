The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 5684d9ff8b2c01c4eee712c1e6691ac8433a8252 -\> 59c326ab303f45d9c3a55835afd541784eaaacdc. 
Here's the log file: 
```
== Testing started Wed, 01 Feb 2012 03:07:14 +0000 ==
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
In python, qpsolver.py failed:
==============================
returncode:  1
IPOPT QP
(2x1=2|2)
This NLP is parametric 1
OOQP
QPOases

ECasADi warning: "nan in decision variables. You probably need to do a solver.reInit() call before evaluate()." issued  on line 150 of file "/home/jg/programs/casadi/trunktester/testbed/interfaces/ooqp/ooqp_internal.cpp". 
.
qpOASES -- An Implementation of the Online Active Set Strategy.
Copyright (C) 2007-2011 by Hans Joachim Ferreau, Andreas Potschka,
Christian Kirches et al. All rights reserved.

qpOASES is distributed under the terms of the 
GNU Lesser General Public License 2.1 in the hope that it will be 
useful, but WITHOUT ANY WARRANTY; without even the implied warranty 
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
See the GNU Lesser General Public License for more details.



####################   qpOASES  --  QP NO.   1   #####################

Iter   |    StepLength    |       Info       |   nFX   |   nAC    
 ----------+------------------+------------------+---------+--------- 
0   |   9.433962e-02   |   REM BND    1   |     1   |     0   
1   |   5.017921e-02   |   REM BND    0   |     0   |     0   
2   |   9.971023e-01   |   ADD CON    2   |     0   |     1   
3   |   9.097587e-01   |   ADD CON    1   |     0   |     2   
4   |   5.554861e-01   |   ADD CON    0   |     0   |     2   
5   |   4.166233e-06   |   REM CON    2   |     0   |     1   
6   |   5.207764e-06   |   ADD CON    1   |     0   |     2   
7   |   1.000000e+00   |    QP SOLVED     |     0   |     2   


####################   qpOASES  --  QP NO.   2   #####################

Iter   |    StepLength    |       Info       |   nFX   |   nAC    
 ----------+------------------+------------------+---------+--------- 
0   |   1.666667e-01   |   REM CON    1   |     0   |     1   
1   |   1.000000e+00   |    QP SOLVED     |     0   |     1   
ERROR:  Division by zero
->ERROR:  Abnormal termination due to Cholesky factorisation
  ->ERROR:  Determination of step direction failed
    ->ERROR:  Abnormal termination due to Cholesky factorisation
.
======================================================================
ERROR: test_IPOPTsmall (__main__.QPSolverTests)
----------------------------------------------------------------------
Traceback (most recent call last):
File "qpsolver.py", line 121, in test_IPOPTsmall
solver.init()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 4021, in init
return _casadi.SharedObject_init(self)
RuntimeError: The assertion "sp_p == H_->input(H_->getNumInputs()-1).sparsity()" on line 368 of file "/home/jg/programs/casadi/trunktester/testbed/casadi/fx/nlp_solver_internal.cpp" failed. 
Parametric NLP has inconsistent parameter dimensions. F has got (12x1=12|12) as dimensions, while H has got (12 x 1 dense)


----------------------------------------------------------------------
Ran 3 tests in 0.178s

FAILED (errors=1)

==============================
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
== Testing ended Wed, 01 Feb 2012 04:09:01 +0000 ==

```