The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [2f70e037941e305aed1c9725c8aa693131f37e0c](https://github.com/casadi/casadi/commit/2f70e037941e305aed1c9725c8aa693131f37e0c), changelist . 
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
In ../docs/examples/python, sensitivity_analysis.py failed:
==============================
returncode:  1
Testing sensitivity analysis in CasADi
******
Testing ODE example
========
Integrator:  cvodes
========
                             Unperturbed solution: xf  =  [0.0500917, 0.200468, 0.992] , qf  =  2.7841
                  Finite difference approximation: d(xf)/d(p) =  [0.125798, 0.504365, -0.04005] , d(qf)/d(p) =  -2.34729
                            Forward sensitivities: d(xf)/d(p) =  [0.125795, 0.504352, -0.04] , d(qf)/d(p) =  -2.34758
                            Adjoint sensitivities: d(qf)/d(x0) =  [0, 0.0200198, -0.00302191] , d(qf)/d(p) =  -2.34758
                      FD of adjoint sensitivities: d2(qf)/d(x0)d(p) =  [0, 0.100572, -0.0228922] , d2(qf)/d(p)d(p) =  1.03872
               Forward over adjoint sensitivities: d2(qf)/d(x0)d(p) =  [0, 0.100447, -0.0228157] , d2(qf)/d(p)d(p) =  1.03846
               Adjoint over adjoint sensitivities: d2(qf)/d(x0)d(p) =  [0, 0.100447, -0.0228157] , d2(qf)/d(p)d(p) =  1.03846
========
Integrator:  rk
========
                             Unperturbed solution: xf  =  [0.0500919, 0.200468, 0.992] , qf  =  2.78407
                  Finite difference approximation: d(xf)/d(p) =  [0.125797, 0.504365, -0.04005] , d(qf)/d(p) =  -2.34706
                            Forward sensitivities: d(xf)/d(p) =  [0.125795, 0.504352, -0.04] , d(qf)/d(p) =  -2.34758
                            Adjoint sensitivities: d(qf)/d(x0) =  [0, 0.0200197, -0.00302183] , d(qf)/d(p) =  -2.34758
                      FD of adjoint sensitivities: d2(qf)/d(x0)d(p) =  [0, 0.100575, -0.0228736] , d2(qf)/d(p)d(p) =  1.03851
               Forward over adjoint sensitivities: d2(qf)/d(x0)d(p) =  [0, 0.100448, -0.0228155] , d2(qf)/d(p)d(p) =  1.03846
               Adjoint over adjoint sensitivities: d2(qf)/d(x0)d(p) =  [0, 0.100448, -0.0228155] , d2(qf)/d(p)d(p) =  1.03846
========
Integrator:  idas
========
                             Unperturbed solution: xf  =  [0.0500918, 0.200468, 0.992] , qf  =  2.78408
                  Finite difference approximation: d(xf)/d(p) =  [0.125797, 0.504365, -0.04005] , d(qf)/d(p) =  -2.34713
                            Forward sensitivities: d(xf)/d(p) =  [0.125795, 0.504352, -0.04] , d(qf)/d(p) =  -2.34758
                            Adjoint sensitivities: d(qf)/d(x0) =  [0, 0.0200197, -0.00302188] , d(qf)/d(p) =  -2.34758
                      FD of adjoint sensitivities: d2(qf)/d(x0)d(p) =  [0, 0.100576, -0.0228642] , d2(qf)/d(p)d(p) =  1.0385
               Forward over adjoint sensitivities: d2(qf)/d(x0)d(p) =  [0, 0.100448, -0.0228155] , d2(qf)/d(p)d(p) =  1.03846
               Adjoint over adjoint sensitivities: d2(qf)/d(x0)d(p) =  [0, 0.100448, -0.0228155] , d2(qf)/d(p)d(p) =  1.03846
========
Integrator:  collocation
========

Traceback (most recent call last):
  File "sensitivity_analysis.py", line 119, in <module>
    I.setOption("implicit_solver_options",{"linear_solver":CSparse})
NameError: name 'CSparse' is not defined

==============================
09. lqr_control.py
10. simple_nlp.py
11. ipopt_nl.py
12. rosenbrock.py
13. implicit_runge-kutta.py
In ../docs/examples/python, implicit_runge-kutta.py failed:
==============================
returncode:  1

Traceback (most recent call last):
  File "implicit_runge-kutta.py", line 125, in <module>
    ifcn = NewtonImplicitSolver(vfcn_sx)
NameError: name 'NewtonImplicitSolver' is not defined

==============================
14. biegler_10_1.py
15. vdp_indirect_single_shooting.py
16. vdp_indirect_multiple_shooting.py
17. vdp_single_shooting.py
18. rocket.py
19. dae_single_shooting_in_30_lines.py
20. thermodynamics_example.py
Ran 20 tests, 2 fails.
make: *** [examples_code_py] Error 1

```
