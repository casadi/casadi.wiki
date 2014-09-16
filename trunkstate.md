The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [ed30e601693a87ebae2a26d0c92afd942854752f](https://github.com/casadi/casadi/commit/ed30e601693a87ebae2a26d0c92afd942854752f), changelist ed30e60. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -passoptions="--ignore_memory_light --run_slow"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. control.py
05. misc.py
06. homotopynlp.py
07. qpsolver.py
08. typemaps.py
09. sparsity.py
10. symbolic.py
11. sdp.py
12. implicitfunction.py
13. integration.py
14. simulator.py
15. typemaps_futurediv.py
16. matrix.py
17. ocp.py
18. mx.py
19. nlp.py
20. vectortools.py
21. function.py
22. lpsolver.py
23. ad.py
24. socpsolver.py
25. sx.py
26. mx_jacobian_sparsity.py
Ran 26 tests, 0 fails.
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="--ignore_memory_heavy --run_slow"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. control.py
05. misc.py
06. homotopynlp.py
07. qpsolver.py
08. typemaps.py
09. sparsity.py
10. symbolic.py
11. sdp.py
12. implicitfunction.py
13. integration.py
14. simulator.py
15. typemaps_futurediv.py
16. matrix.py
17. ocp.py
18. mx.py
19. nlp.py
20. vectortools.py
21. function.py
22. lpsolver.py
23. ad.py
24. socpsolver.py
25. sx.py
26. mx_jacobian_sparsity.py
Ran 26 tests, 0 fails.
python internal/test_py.py '../docs/api/examples'
Running test in ../docs/api/examples
01. ssym.py
02. jacSparsity.py
03. generateCode.py
04. SXFunction_constr_py.py
05. symbolicsubstitution.py
06. countNodes.py
07. tolerance.py
08. simulator.py
09. controlsimulator.py
10. monodromy.py
11. idas.py
12. jacobian.py
13. dulmageMendelsohn.py
14. coloring.py
15. stronglyConnectedComponents.py
16. createParent.py
17. matrix_expand.py
18. veccat.py
19. expand.py
20. customfunction.py
21. parallelizer.py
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
python internal/test_cpp.py '../docs/api/examples' -memcheck
Running test in ../docs/api/examples
01. SXaddition.run
02. customfunction_c.run
03. limitPrinting_c.run
04. range.run
05. all.run
Ran 5 tests, 0 fails.
python internal/test_py.py '../docs/tutorials/python/src' -memcheck
Running test in ../docs/tutorials/python/src
01. withnumpy.py
02. matrix.py
03. mx.py
04. sxfunction.py
05. sx_advanced.py
06. sx.py
07. sundials.py
08. modelica_ms.py
09. structure.py
10. ipopt.py
Ran 10 tests, 0 fails.
python internal/test_py.py '../docs/examples/python' -skipfiles="c_code_generation.py parametric_sensitivities.py reduced_hessian.py"
Running test in ../docs/examples/python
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
16. vdp_dynamic_programming.py
17. vdp_indirect_multiple_shooting.py
18. vdp_single_shooting.py
19. rocket.py
20. dae_single_shooting_in_30_lines.py
21. thermodynamics_example.py
Ran 21 tests, 0 fails.
python internal/test_cppcmake.py '../docs/examples/cplusplus' -skipfiles="test_liftopt.cpp casadi_error_handling.cpp parametric_sensitivities.cpp reduced_hessian.cpp test_opencl.cpp nlp_codegen.cpp codegen_usage.cpp stabilized_sqpmethod_nl.cpp"
Running test in ../docs/examples/cplusplus
01. parametric_nlp.cpp
02. rocket_snopt.cpp
03. rocket_single_shooting.cpp
04. sqpmethod_nl.cpp
05. knitro_nl.cpp
stdout_trigger 'deprecated' was raised.
In ../docs/examples/cplusplus, knitro_nl.cpp failed:
==============================
returncode:  127
WARNING:  Option 'initpt' deprecated, please use 'bar_initpt'.
WARNING:  Option 'shiftinit' deprecated, please use 'honorbnds'.
WARNING:  Detected an illegal value for a user option.
          Changing 'lpsolver' from 0 to 1.

======================================
       Commercial Ziena License
             KNITRO 9.0.1
          Ziena Optimization
======================================

WARNING: KNITRO termination test changed in version 9.0.
         Setting feastol_abs=0, enforces a zero feasibility error tolerance.

WARNING: KNITRO termination test changed in version 9.0.
         Setting opttol_abs=0, enforces a zero optimality error tolerance.


./bin/knitro_nl: symbol lookup error: /opt/knitro/lib/libknitro.so.9: undefined symbol: omp_set_dynamic

==============================
06. rocket_mx_and_sx.cpp
07. snopt_nl.cpp
08. multiple_shooting_from_scratch.cpp
09. sensitivity_analysis.cpp
10. test_csparse_casadi.cpp
11. ipopt_nl.cpp
12. propagating_sparsity.cpp
13. implicit_runge-kutta.cpp
14. worhp_nl.cpp
15. rocket_ipopt.cpp
Ran 15 tests, 1 fails.
make: *** [examples_code_cpp] Error 1

```
