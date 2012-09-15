The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was []. 
Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. integration.py
07. simulator.py
08. matrix.py
09. ocp.py
10. mx.py
11. nlp.py
12. vectortools.py
13. fx.py
14. ad.py
15. sx.py
16. mx_jacobian_sparsity.py
Ran 16 tests, 0 fails.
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
05. sx_advanced.py
06. sx.py
07. sundials.py
In ../documentation/tutorials/python/src/integration, sundials.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "sundials.py", line 38, in <module>
fmod=SXFunction(daeIn(x=f.inputSX(0),p=f.inputSX(1)),daeOut(f.outputSX(0)))
File "/home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/casadi.py", line 30048, in daeOut
if(len(dummy)>0): raise Exception("Error in daeOut: syntax has become more strict. You must use keyword arguments now, for your own safety.\
daeOut(my_ode, my_alg, my_quad)\
must be written\
daeOut(ode=my_ode, alg=my_alg, quad=my_quad)\
where any keyword is optional.")
Exception: Error in daeOut: syntax has become more strict. You must use keyword arguments now, for your own safety.
daeOut(my_ode, my_alg, my_quad)
must be written
daeOut(ode=my_ode, alg=my_alg, quad=my_quad)
where any keyword is optional.

==============================
08. ipopt.py
Ran 8 tests, 1 fails.
make: *** [tutorials] Error 1

