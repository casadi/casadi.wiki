The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 67d055d67e6823cea24594c55a4a33b447aff9aa -\> 15c0d00638fdc6aa15353d6e775ad751152c34d3. 
Here's the log file: 
```
== Testing started Tue, 06 Sep 2011 02:07:14 +0000 ==
make unittests_py in /test 
make unittests_oct in /test 
make examples_indoc_py in /test 
Error occured during 'make examples_indoc_py' in /test.
=== begin STDERR ===
make: *** [examples_indoc_py] Error 1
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
12. SXFunction_constr_py.py
13. generateCode.py
14. countNodes.py
In ../documentation/examples/SX, countNodes.py failed:
==============================
returncode:  1
3  nodes in  1-by-1 matrix:
[[((x*y)+(2*y)) ]]


Traceback (most recent call last):
File "countNodes.py", line 11, in <module>
dotdraw(z)
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/tools/graph/graph.py", line 110, in dotdraw
from pylab import imread, imshow,show,figure, axes
ImportError: cannot import name imread

==============================
15. ipopt.py
16. exacthessian.py
17. KinsolSolver.py
18. LinearSolver.py
19. minmax.py
20. minmax.py
Ran 20 tests, 1 fails.
=== end STDOUT ===
make examples_indoc_oct in /test 
make examples_indoc_cpp in /test 
make tutorials in /test 
make examples_code_py in /test 
make examples_code_cpp in /test 
== Testing ended Tue, 06 Sep 2011 02:47:57 +0000 ==

