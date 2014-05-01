The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [aac51cc91dce92d62a19599746209427ae6d2930](https://github.com/casadi/casadi/commit/aac51cc91dce92d62a19599746209427ae6d2930), changelist 0f3f269, d66195d, aac51cc. 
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
In ../docs/examples/python, lqr_control.py failed:
==============================
returncode:  1
Couldn't import dot_parser, loading of dot files will not be possible.
Open-loop eigenvalues:  [ 0.10258786+1.37515644j  0.10258786-1.37515644j -0.10517572+0.j        ]

Traceback (most recent call last):
  File "lqr_control.py", line 230, in <module>
    e = max(fabs(eAt_-scipy.linalg.expm(A*te)))/max(fabs(eAt_))
  File "/usr/lib/python2.7/dist-packages/scipy/linalg/matfuncs.py", line 105, in expm
    return scipy.sparse.linalg.expm(A)
  File "/usr/lib/python2.7/dist-packages/scipy/sparse/linalg/matfuncs.py", line 299, in expm
    ident = _ident_like(A)
  File "/usr/lib/python2.7/dist-packages/scipy/sparse/linalg/matfuncs.py", line 80, in _ident_like
    return np.eye(A.shape[0], A.shape[1], dtype=A.dtype)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi_core.py", line 8245, in <lambda>
    __getattr__ = lambda self, name: _swig_getattr(self, DMatrix, name)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi_core.py", line 57, in _swig_getattr
    raise AttributeError(name)
AttributeError: dtype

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
