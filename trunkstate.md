The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 8271c843a07733f34fd4b2a2f03a414a731357f3. 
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
12. fx.py
13. ad.py
14. sx.py
15. mx_jacobian_sparsity.py
Ran 15 tests, 0 fails.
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
08. ipopt.py
Ran 8 tests, 0 fails.
python internal/test_py.py '../examples/python' -skipfiles="c_code_generation.py"
Running test in ../examples/python
01. sundials_testing.py
02. simple_dae.py
03. vdp_multiple_shooting.py
In ../examples/python, vdp_multiple_shooting.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "vdp_multiple_shooting.py", line 38, in <module>
f_d.init()
File "/home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/casadi.py", line 4367, in init
return _casadi.SharedObject_init(self)
RuntimeError: When trying to check the assertion "fq_.getNumOutputs()==DAE_NUM_OUT" on line 66 of file "/home/casadibot/slaves/trunktesterbot/full/source/integration/collocation_integrator_internal.cpp", caught: 
The assertion "!isNull()" on line 103 of file "/home/casadibot/slaves/trunktesterbot/full/source/casadi/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


==============================
04. vdp_collocation.py
05. dae_collocation.py
06. lqr_control.py
07. ipopt_nl.py
08. biegler_10_1.py
09. vdp_indirect_single_shooting.py
10. vdp_single_shooting.py
11. thermodynamics_example.py
Ran 11 tests, 1 fails.
make: *** [examples_code_py] Error 1

