The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [6c5cda0f7013b7d00d60e07dbf4d6f129b24a286](https://github.com/casadi/casadi/commit/6c5cda0f7013b7d00d60e07dbf4d6f129b24a286), changelist d19c093, ba135d8, 7a3dde5, d63399a, f50fd49, c01f24d, 61bf532, 4debbf4, 6c5cda0. 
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
20. veccat.py
21. limitPrinting.py
22. printme.py
23. dotdraw.py
24. callback.py
25. KinsolSolver.py
26. NewtonImplicitSolver.py
27. NLPImplicitSolver.py
28. exacthessian.py
29. ipopt.py
30. LinearSolver.py
31. minmax.py
32. minmax.py
Ran 32 tests, 0 fails.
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
19. dae_acado.py
20. dae_single_shooting_in_30_lines.py
21. thermodynamics_example.py
In ../examples/python/modelica/fritzson_application_examples, thermodynamics_example.py failed:
==============================
returncode:  1
No jmodelica installation, falling back to precompiled XML-files
Warning: Skipped TiXmlNode::DECLARATION
number of steps taken by CVODES:          5
number of calls to the user's f function: 9
   step calculation:                      9
   linear solver:                         0
number of calls made to the linear solver setup function: 5
number of error test failures: 0
method order used on the last internal step: 1
method order to be used on the next internal step: 1
actual value of initial step size: 3.46693e-07
step size taken on the last internal step: 0.615171
step size to be attempted on the next internal step: 6.15171
current internal time reached: 1

number of checkpoints stored: 0

Time spent in the ODE residual: 0 s.
Time spent in the forward sensitivity residual: 0 s.
Time spent in the jacobian function or jacobian times vector function: 0 s.
Time spent in the linear solver solve function: 0 s.
Time spent to generate the jacobian in the linear solver setup function: 0 s.
Time spent to factorize the jacobian in the linear solver setup function: 0 s.


Traceback (most recent call last):
  File "thermodynamics_example.py", line 113, in <module>
    plt.plot(grid,simulator.getOutput())
  File "/usr/lib/pymodules/python2.7/matplotlib/pyplot.py", line 2467, in plot
    ret = ax.plot(*args, **kwargs)
  File "/usr/lib/pymodules/python2.7/matplotlib/axes.py", line 3893, in plot
    for line in self._get_lines(*args, **kwargs):
  File "/usr/lib/pymodules/python2.7/matplotlib/axes.py", line 322, in _grab_next_args
    for seg in self._plot_args(remaining, kwargs):
  File "/usr/lib/pymodules/python2.7/matplotlib/axes.py", line 281, in _plot_args
    linestyle, marker, color = _process_plot_format(tup[-1])
  File "/usr/lib/pymodules/python2.7/matplotlib/axes.py", line 76, in _process_plot_format
    color = mcolors.colorConverter.to_rgb(fmt)
  File "/usr/lib/pymodules/python2.7/matplotlib/colors.py", line 285, in to_rgb
    argl = arg.lower()
  File "/home/casadibot/slaves/linuxbot/full/source/build/python/casadi/casadi.py", line 10475, in <lambda>
    __getattr__ = lambda self, name: _swig_getattr(self, DMatrix, name)
  File "/home/casadibot/slaves/linuxbot/full/source/build/python/casadi/casadi.py", line 55, in _swig_getattr
    raise AttributeError(name)
AttributeError: lower

==============================
Ran 21 tests, 1 fails.
make: *** [examples_code_py] Error 1

```
