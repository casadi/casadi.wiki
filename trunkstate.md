The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [ee0f816c1e9ba8c0955b164c2b812e262e07c37c](https://github.com/casadi/casadi/commit/ee0f816c1e9ba8c0955b164c2b812e262e07c37c), changelist a1c4ba7, 6fac19a, 1ca38a0, 8580b3e, e099685, 6e8e4cd, fb7de3c, ad5b07c, fbf8134, a28bf74, 4a7b18f, 0493e8a, 286517f, 572ccbe, eea41fe, ee0f816. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -passoptions="--ignore_memory_light"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. control.py
05. misc.py
06. qpsolver.py
07. typemaps.py
08. sparsity.py
09. symbolic.py
10. sdp.py
11. implicitfunction.py
12. integration.py
13. simulator.py
14. typemaps_futurediv.py
15. matrix.py
16. ocp.py
17. mx.py
18. nlp.py
19. vectortools.py
20. fx.py
21. lpsolver.py
22. ad.py
23. socpsolver.py
24. sx.py
25. mx_jacobian_sparsity.py
Ran 25 tests, 0 fails.
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="--ignore_memory_heavy"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. control.py
05. misc.py
06. qpsolver.py
07. typemaps.py
08. sparsity.py
09. symbolic.py
10. sdp.py
11. implicitfunction.py
12. integration.py
13. simulator.py
14. typemaps_futurediv.py
15. matrix.py
16. ocp.py
17. mx.py
18. nlp.py
19. vectortools.py
20. fx.py
21. lpsolver.py
22. ad.py
23. socpsolver.py
24. sx.py
25. mx_jacobian_sparsity.py
Ran 25 tests, 0 fails.
python internal/test_oct.py octave
Running test in octave
01. concat.m
02. test.m
Ran 2 tests, 0 fails.
python internal/test_py.py '../documentation/examples'
Running test in ../documentation/examples
01. expand.py
02. customfunction.py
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
16. dulmageMendelsohn.py
17. coloring.py
18. stronglyConnectedComponents.py
19. createParent.py
20. matrix_expand.py
21. veccat.py
22. limitPrinting.py
23. assertion.py
24. printme.py
25. dotdraw.py
26. callback.py
27. KinsolSolver.py
28. NewtonImplicitSolver.py
29. NLPImplicitSolver.py
30. exacthessian.py
31. ipopt.py
32. LinearSolver.py
Ran 32 tests, 0 fails.
python internal/test_oct.py '../documentation/examples'
Running test in ../documentation/examples
01. SXFunction_constr_oct.m
Ran 1 tests, 0 fails.
python internal/test_cpp.py '../documentation/examples' -memcheck
Running test in ../documentation/examples
01. customfunction_c.run
02. SXaddition.run
03. limitPrinting_c.run
04. range.run
05. all.run
Ran 5 tests, 0 fails.
python internal/test_py.py '../documentation/tutorials/python/src' -memcheck
Running test in ../documentation/tutorials/python/src
01. withnumpy.py
02. matrix.py
03. mx.py
04. sxfunction.py
05. sx_advanced.py
06. sx.py
07. sundials.py
08. structure.py
09. ipopt.py
stdout_trigger 'deprecated' was raised.
Ran 9 tests, 0 fails.
python internal/test_py.py '../examples/python' -skipfiles="c_code_generation.py parametric_sensitivities.py reduced_hessian.py"
Running test in ../examples/python
01. accessing_sx_algorithm.py
02. vdp_multiple_shooting.py
03. vdp_collocation.py
04. dae_collocation.py
05. mhe_spring_damper.py
06. simulation.py
07. vdp_collocation2.py
08. sensitivity_analysis.py
09. lqr_control.py
10. simple_nlp.py
11. ipopt_nl.py
12. rosenbrock.py
13. implicit_runge-kutta.py
14. biegler_10_1.py
15. vdp_indirect_single_shooting.py
16. vdp_indirect_multiple_shooting.py
17. vdp_single_shooting.py
18. rocket.py
19. dae_single_shooting_in_30_lines.py
20. thermodynamics_example.py
Ran 20 tests, 0 fails.
python internal/test_cppcmake.py '../examples/cplusplus' -skipfiles="test_liftopt.cpp casadi_error_handling.cpp parametric_sensitivities.cpp reduced_hessian.cpp test_opencl.cpp nlp_codegen.cpp codegen_usage.cpp stabilized_sqpmethod_nl.cpp"
Running test in ../examples/cplusplus
01. parametric_nlp.cpp
02. rocket_single_shooting.cpp
03. sqpmethod_nl.cpp
04. knitro_nl.cpp
stdout_trigger 'deprecated' was raised.
05. rocket_mx_and_sx.cpp
06. cstr.cpp
07. multiple_shooting_from_scratch.cpp
In ../examples/cplusplus, multiple_shooting_from_scratch.cpp failed:
==============================
returncode:  -6

terminate called after throwing an instance of 'CasADi::CasadiException'
  what():  The assertion "!isNull()" on line 110 of file "/home/casadibot/slaves/linuxbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


==============================
08. sensitivity_analysis.cpp
09. test_csparse_casadi.cpp
10. vdp_multiple_shooting.cpp
11. ipopt_nl.cpp
12. propagating_sparsity.cpp
13. implicit_runge-kutta.cpp
14. worhp_nl.cpp
15. rocket_ipopt.cpp
Ran 15 tests, 1 fails.
make: *** [examples_code_cpp] Error 1

```
