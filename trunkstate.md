The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [65e4de95e35f76a8bf39161c1679fa79558f457c](https://github.com/casadi/casadi/commit/65e4de95e35f76a8bf39161c1679fa79558f457c), changelist 0cafef1, 6a3d156, d197cf6, 2ffa308, 1a0a9e8, f87e058, 4fe507b, 74cb180, 353cf31, 65e4de9. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -passoptions="--ignore_memory_light"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. misc.py
05. qpsolver.py
06. typemaps.py
07. sparsity.py
08. symbolic.py
09. sdp.py
10. implicitfunction.py
11. integration.py
12. simulator.py
13. typemaps_futurediv.py
14. matrix.py
15. ocp.py
16. mx.py
17. nlp.py
18. vectortools.py
19. fx.py
20. lpsolver.py
21. ad.py
22. socpsolver.py
23. sx.py
24. mx_jacobian_sparsity.py
Ran 24 tests, 0 fails.
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="--ignore_memory_heavy"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. misc.py
05. qpsolver.py
06. typemaps.py
07. sparsity.py
08. symbolic.py
09. sdp.py
10. implicitfunction.py
11. integration.py
12. simulator.py
13. typemaps_futurediv.py
14. matrix.py
15. ocp.py
16. mx.py
17. nlp.py
18. vectortools.py
19. fx.py
20. lpsolver.py
21. ad.py
22. socpsolver.py
23. sx.py
24. mx_jacobian_sparsity.py
Ran 24 tests, 0 fails.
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
In ../examples/python, lqr_control.py failed:
==============================
returncode:  1
Open-loop eigenvalues:  [ 0.10258786+1.37515644j  0.10258786-1.37515644j -0.10517572+0.j        ]
it. 01 - deviation from steady state: 2.50e+00
it. 02 - deviation from steady state: 5.68e-01
it. 03 - deviation from steady state: 6.81e-02
it. 04 - deviation from steady state: 3.57e-03
it. 05 - deviation from steady state: 3.29e-04
it. 06 - deviation from steady state: 1.91e-05
it. 07 - deviation from steady state: 1.43e-06
it. 08 - deviation from steady state: 9.05e-08
it. 09 - deviation from steady state: 8.22e-09
it. 10 - deviation from steady state: 4.22e-09
it. 11 - deviation from steady state: 1.83e-09
it. 12 - deviation from steady state: 3.96e-10
it. 13 - deviation from steady state: 4.41e-10
it. 14 - deviation from steady state: 3.55e-10
it. 15 - deviation from steady state: 1.65e-10
it. 16 - deviation from steady state: 6.86e-11
it. 17 - deviation from steady state: 5.83e-12
P= Matrix<double>(rows = 3, cols = 3):
[[0.821813,  0.00580903,  -0.395281 ]
 [0.00580903,  0.526474,  0.628187 ]
 [-0.395281,  0.628187,  3.14344 ]]

(positive definite)
1.17807319455e-10
feedback matrix=  Matrix<double>(rows = 2, cols = 3):
[[0.426532,  0.633996,  2.74816 ]
 [0.827622,  0.532283,  0.232906 ]]

Open-loop eigenvalues:  [-1.32819299+1.79446764j -1.32819299-1.79446764j -1.77821117+0.j        ]

Traceback (most recent call last):
  File "lqr_control.py", line 357, in <module>
    integrator.init()
  File "/home/casadibot/slaves/linuxbot/full/source/build/python/casadi/casadi.py", line 4738, in init
    return _casadi.SharedObject_init(self, allow_reinit)
RuntimeError: The assertion "f_.output(DAE_ODE).shape()==input(INTEGRATOR_X0).shape()" on line 135 of file "/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/integrator_internal.cpp" failed. 
Inconsistent dimensions. Expecting DAE_ODE output of shape Matrix<double>([0,0,0,0,0,0,0,0,0]), but got (3,3) instead.


==============================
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
Ran 20 tests, 1 fails.
make: *** [examples_code_py] Error 1

```
