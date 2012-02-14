The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was ebf913269b9cce65082d9d62c1594e14be620831 -\> 3c76d6990c04e4b799965c11ef39d381064c084c. 
Here's the log file: 
```
== Testing started Tue, 14 Feb 2012 20:00:53 +0000 ==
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
01. _temp.py
02. expand.py
03. pyfunction.py
04. parallelizer.py
05. printme.py
06. limitPrinting.py
07. dotdraw.py
08. monodromy.py
09. tolerance.py
In ../documentation/examples/integrators, tolerance.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "tolerance.py", line 30, in <module>
sim.init()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 4021, in init
return _casadi.SharedObject_init(self)
RuntimeError: vector::_M_fill_insert

==============================
10. jacobian.py
11. simulator.py
In ../documentation/examples/integrators, simulator.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "simulator.py", line 35, in <module>
sim.init()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 4021, in init
return _casadi.SharedObject_init(self)
RuntimeError: vector::_M_fill_insert

==============================
12. controlsimulator.py
13. idas.py
14. createParent.py
15. veccat.py
16. mapping.py
17. symbolicsubstitution.py
18. ssym.py
19. jacSparsity.py
20. SXFunction_constr_py.py
21. generateCode.py
22. countNodes.py
23. callback.py
24. ipopt.py
25. exacthessian.py
26. KinsolSolver.py
27. LinearSolver.py
28. minmax.py
29. minmax.py
Ran 29 tests, 2 fails.
=== end STDOUT ===
make examples_indoc_oct in /test 
make examples_indoc_cpp in /test 
make tutorials in /test 
make examples_code_py in /test 
make examples_code_cpp in /test 
== Testing ended Tue, 14 Feb 2012 22:15:43 +0000 ==

