The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was []. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py symbolic.py" -memcheck
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. integration.py
07. simulator.py
08. typemaps_futurediv.py
09. matrix.py
10. ocp.py
11. mx.py
12. nlp.py
13. vectortools.py
14. fx.py
15. ad.py
16. sx.py
17. mx_jacobian_sparsity.py
Ran 17 tests, 0 fails.
python internal/test_py.py python -skipfiles="ad.py alltests.py complexity.py fx.py helpers.py integration.py matrix.py misc.py mx.py nlp.py ocp.py qpsolver.py simulator.py sparsity.py sx.py tools.py typemaps_futurediv.py typemaps.py vectortools.py complexity.py speed.py mx_jacobian_sparsity.py"
Running test in python
01. symbolic.py
Ran 1 tests, 0 fails.
python internal/test_oct.py octave
Running test in octave
01. concat.m
02. test.m
Ran 2 tests, 0 fails.
python internal/test_py.py '../documentation/examples'
Running test in ../documentation/examples
01. expand.py
02. pyfunction.py
03. parallelizer.py
04. ssym.py
05. jacSparsity.py
06. generateCode.py
07. SXFunction_constr_py.py
08. symbolicsubstitution.py
09. countNodes.py
10. tolerance.py
11. simulator.py
12. controlsimulator.py
13. monodromy.py
14. idas.py
15. jacobian.py
16. createParent.py
17. mapping.py
18. veccat.py
19. limitPrinting.py
20. printme.py
21. dotdraw.py
22. callback.py
23. KinsolSolver.py
24. exacthessian.py
25. ipopt.py
26. LinearSolver.py
27. minmax.py
28. minmax.py
Ran 28 tests, 0 fails.
python internal/test_oct.py '../documentation/examples'
Running test in ../documentation/examples
01. SXFunction_constr_oct.m
Ran 1 tests, 0 fails.
python internal/test_cpp.py '../documentation/examples' -memcheck
Running test in ../documentation/examples
01. SXaddition.run
02. limitPrinting_c.run
03. range.run
04. all.run
Ran 4 tests, 0 fails.
python internal/test_py.py '../documentation/tutorials/python/src' -memcheck
Running test in ../documentation/tutorials/python/src
01. withnumpy.py
02. matrix.py
03. mx.py
04. sxfunction.py
In ../documentation/tutorials/python/src/symbolics, sxfunction.py failed:
==============================
returncode:  1
(sin((x*x))+(x*x))
1 -> 1

Traceback (most recent call last):
  File "sxfunction.py", line 65, in <module>
    print f.inputSX(), type(f.inputSX())
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 15458, in <lambda>
    __getattr__ = lambda self, name: _swig_getattr(self, SXFunction, name)
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 55, in _swig_getattr
    raise AttributeError(name)
AttributeError: inputSX

==============================
05. sx_advanced.py
06. sx.py
07. sundials.py
In ../documentation/tutorials/python/src/integration, sundials.py failed:
==============================
returncode:  1

Traceback (most recent call last):
  File "sundials.py", line 38, in <module>
    fmod=SXFunction(daeIn(x=f.inputSX(0),p=f.inputSX(1)),daeOut(ode=f.outputSX(0)))
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 15458, in <lambda>
    __getattr__ = lambda self, name: _swig_getattr(self, SXFunction, name)
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 55, in _swig_getattr
    raise AttributeError(name)
AttributeError: inputSX

==============================
08. ipopt.py
Ran 8 tests, 2 fails.
make: *** [tutorials] Error 1

```
