The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 8013d3c65318c140e593df1ac8e961497352e8c5 -\> [2303]. 
Here's the log file: 
```
== Testing started Mon, 16 Jan 2012 21:19:03 +0000 ==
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
File "qpsolver.py", line 131, in test_IPOPTsmall
solver.solve()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 11502, in solve
return _casadi.FX_solve(self)
RuntimeError: The assertion "0" on line 216 of file "/home/jg/programs/casadi/trunktester/testbed/interfaces/ipopt/ipopt_qp_internal.cpp" failed. 
Please notify the CasADi developers.


----------------------------------------------------------------------
Ran 3 tests in 0.222s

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
Error occured during 'make examples_indoc_py' in /test.
=== begin STDERR ===
make: *** [examples_indoc_py] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py '../documentation/examples'
Running test in ../documentation/examples
01. _temp.py
02. expand.py
03. pyfunction.py
04. parallelizer.py
05. printme.py
06. limitPrinting.py
07. dotdraw.py
In ../documentation/examples/misc, dotdraw.py failed:
==============================
returncode:  1
(sin(((a*((a*a)*(a*a)))+b))-(b/sqrt(fabs(sin(((a*((a*a)*(a*a)))+b))))))
casadi.tools.graph.dotdraw: no pylab detected, will not show drawing on screen.
casadi.tools.graph.dotdraw: no pylab detected, will not show drawing on screen.

Traceback (most recent call last):
File "dotdraw.py", line 31, in <module>
dotdraw(z)
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/tools/graph/graph.py", line 499, in dotdraw
dotgraph(s,direction=direction).write_ps("temp.ps")
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/tools/graph/graph.py", line 457, in dotgraph
artist.draw()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/tools/graph/graph.py", line 127, in draw
depind = s.getDepInd()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 9354, in <lambda>
__getattr__ = lambda self, name: _swig_getattr(self, MX, name)
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 54, in _swig_getattr
raise AttributeError(name)
AttributeError: getDepInd

==============================
08. tolerance.py
09. jacobian.py
10. simulator.py
11. controlsimulator.py
12. idas.py
13. createParent.py
In ../documentation/examples/MX, createParent.py failed:
==============================
returncode:  1
A  =  [[ 1.]
 [ 1.]]
B  =  [[ 1.  1.]]
C  =  [[ 1.]]
D  =  [[ 1.  0.  0.  0.]
 [ 1.  1.  0.  0.]
 [ 1.  1.  1.  0.]
 [ 1.  1.  1.  1.]]

Traceback (most recent call last):
File "createParent.py", line 19, in <module>
print V[A.mapping()]
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 9354, in <lambda>
__getattr__ = lambda self, name: _swig_getattr(self, MX, name)
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 54, in _swig_getattr
raise AttributeError(name)
AttributeError: mapping

==============================
14. veccat.py
15. mapping.py
In ../documentation/examples/MX, mapping.py failed:
==============================
returncode:  1
A =  mapping(dense 2-by-1 matrix, dependencies: [V], nonzeros: [0,1,])
A.mapping() = 

Traceback (most recent call last):
File "mapping.py", line 15, in <module>
print "A.mapping() = ", A.mapping()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 9354, in <lambda>
__getattr__ = lambda self, name: _swig_getattr(self, MX, name)
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 54, in _swig_getattr
raise AttributeError(name)
AttributeError: mapping

==============================
16. symbolicsubstitution.py
17. ssym.py
18. jacSparsity.py
19. SXFunction_constr_py.py
20. generateCode.py
21. countNodes.py
22. callback.py
23. ipopt.py
24. exacthessian.py
25. KinsolSolver.py
26. LinearSolver.py
27. minmax.py
28. minmax.py
Ran 28 tests, 3 fails.
=== end STDOUT ===
make examples_indoc_oct in /test 
make examples_indoc_cpp in /test 
make tutorials in /test 
make examples_code_py in /test 
make examples_code_cpp in /test 
== Testing ended Mon, 16 Jan 2012 22:55:54 +0000 ==

