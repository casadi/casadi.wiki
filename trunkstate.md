The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [02a0798f87be9d0496cb192dbc6d98a1bc9fd633](https://github.com/casadi/casadi/commit/02a0798f87be9d0496cb192dbc6d98a1bc9fd633), changelist 03b6bac, fcb2b53, 02a0798. 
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
In ../docs/api/examples/solvers, callback.py failed:
==============================
returncode:  1

Traceback (most recent call last):
  File "callback.py", line 64, in <module>
    solver.solve()
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi_ipopt_interface.py", line 4034, in <lambda>
    __getattr__ = lambda self, name: _swig_getattr(self, IpoptSolver, name)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi_ipopt_interface.py", line 57, in _swig_getattr
    raise AttributeError(name)
AttributeError: solve

==============================
27. KinsolSolver.py
28. NewtonImplicitSolver.py
29. NLPImplicitSolver.py
30. exacthessian.py
In ../docs/api/examples/solvers, exacthessian.py failed:
==============================
returncode:  1

Traceback (most recent call last):
  File "exacthessian.py", line 58, in <module>
    solver.solve()
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi_ipopt_interface.py", line 4034, in <lambda>
    __getattr__ = lambda self, name: _swig_getattr(self, IpoptSolver, name)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi_ipopt_interface.py", line 57, in _swig_getattr
    raise AttributeError(name)
AttributeError: solve

==============================
31. ipopt.py
In ../docs/api/examples/solvers, ipopt.py failed:
==============================
returncode:  1

Traceback (most recent call last):
  File "ipopt.py", line 43, in <module>
    solver.solve()
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi_ipopt_interface.py", line 4034, in <lambda>
    __getattr__ = lambda self, name: _swig_getattr(self, IpoptSolver, name)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi_ipopt_interface.py", line 57, in _swig_getattr
    raise AttributeError(name)
AttributeError: solve

==============================
32. LinearSolver.py
Ran 32 tests, 3 fails.
make: *** [examples_indoc_py] Error 1

```
