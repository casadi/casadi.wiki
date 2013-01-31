The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was efdb5359cb252127f00d9fdb63d3ebeff1ae2e54, changelist 47002c5, 1b16e91, 8820fd7, eccb6bb, b771984, e94fe5a, 4a8507c, 7f9992d, 441cfe6, 07c2a5b, 1e0c120, 7ff822b, 3efb700, 4f75f7a, 344cdf2, 917af11, d2c68bd, b978df5, dcd079c, 54cdf1e, a32fd64, 10d9e21, f46003e, 8c6ad60, 7d1bac7, 97e800c, 87bddd7, ff182cd, 83b7f96, 923958b, dd4f54e, 4672d49, 4184264, 7140705, 0d0b769, 2369de6, a4f0f93, 996c398, d6f7024, fb1f557, 9ab4178, a85f4de, c3156dc, 5f35e29, 2493d5a, 4780b31, 4b8467d, 54f8b31, 20d41cf, 2a296bf, 2d08017, aa36bfd, 9f38ada, 9074f57, a787e65, dd28b3c, 9449f53, 5a88e64, 5e34435, 43bc913, 39c495c, 5ff9944, aee799c, 3cfe6e2, ef59b2a, 14f9aad, ee27a04, 9d552d8, e0f713f, 5265854, 4c51b9e, e8deba6, affbf68, e53a701, 18f0dd6, 8e2cca4, 10e5ca5, 602e8b5, 2cbad44, d919fee, efdb535. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" # No memory checks
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. symbolic.py
07. sdp.py
08. implicitfunction.py
09. integration.py
10. simulator.py
11. typemaps_futurediv.py
12. matrix.py
13. ocp.py
14. mx.py
15. nlp.py
16. vectortools.py
17. fx.py
18. ad.py
19. sx.py
20. mx_jacobian_sparsity.py
Ran 20 tests, 0 fails.
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="memcheck-memcheck"
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. symbolic.py
07. sdp.py
08. implicitfunction.py
09. integration.py
10. simulator.py
11. typemaps_futurediv.py
12. matrix.py
13. ocp.py
14. mx.py
15. nlp.py
16. vectortools.py
17. fx.py
18. ad.py
19. sx.py
20. mx_jacobian_sparsity.py
Ran 20 tests, 0 fails.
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
16. dulmageMendelsohn.py
17. coloring.py
18. stronglyConnectedComponents.py
19. createParent.py
20. mapping.py
21. veccat.py
22. limitPrinting.py
23. printme.py
24. dotdraw.py
25. callback.py
26. KinsolSolver.py
27. exacthessian.py
28. ipopt.py
29. LinearSolver.py
30. minmax.py
31. minmax.py
Ran 31 tests, 0 fails.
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
python internal/test_py.py '../examples/python' -skipfiles="c_code_generation.py parametric_sensitivities.py reduced_hessian.py"
Running test in ../examples/python
01. accessing_sx_algorithm.py
02. vdp_multiple_shooting.py
03. vdp_collocation.py
04. dae_collocation.py
05. vdp_collocation2.py
06. sensitivity_analysis.py
07. lqr_control.py
08. simple_nlp.py
09. ipopt_nl.py
10. rosenbrock.py
11. biegler_10_1.py
12. vdp_indirect_single_shooting.py
13. vdp_single_shooting.py
14. rocket.py
15. vdp_indirect_muliple_shooting.py
16. dae_acado.py
17. dae_single_shooting_in_30_lines.py
18. thermodynamics_example.py
Ran 18 tests, 0 fails.
python internal/test_cppcmake.py '../examples/cplusplus' -skipfiles="test_liftopt.cpp casadi_error_handling.cpp parametric_sensitivities.cpp reduced_hessian.cpp"
Running test in ../examples/cplusplus
01. parametric_nlp.cpp
02. rocket_single_shooting.cpp
03. rocket_mx_and_sx.cpp
04. cstr.cpp
05. multiple_shooting_from_scratch.cpp
06. sensitivity_analysis.cpp
07. test_csparse_casadi.cpp
08. vdp_multiple_shooting.cpp
09. ipopt_nl.cpp
10. test_opencl.cpp
Traceback (most recent call last):
  File "internal/test_cppcmake.py", line 42, in <module>
    t.run()
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/internal/testsuite.py", line 193, in run
    self.test(root,name,self.command)
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/internal/testsuite.py", line 207, in test
    p=Popen(self.command(dir,fn,self.passoptions),cwd=self.workingdir(dir),stdout=PIPE, stderr=PIPE, stdin=PIPE)
  File "/usr/lib/python2.7/subprocess.py", line 679, in __init__
    errread, errwrite)
  File "/usr/lib/python2.7/subprocess.py", line 1249, in _execute_child
    raise child_exception
OSError: [Errno 2] No such file or directory
make: *** [examples_code_cpp] Error 1

```
