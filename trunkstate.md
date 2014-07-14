The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [de2adacfcff319e6a22274a2311d33e8fba0bd62](https://github.com/casadi/casadi/commit/de2adacfcff319e6a22274a2311d33e8fba0bd62), changelist . 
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
In ../docs/api/examples/Function, expand.py failed:
==============================
returncode:  1
Expression =  (zeros(2x1, dense)+mul(x'', y))
Expanded expression =  [((y_0*x_0)+(y_1*x_2)), ((y_0*x_1)+(y_1*x_3))]

Traceback (most recent call last):
  File "expand.py", line 51, in <module>
    linear_solver = CSparse(x.sparsity())
NameError: name 'CSparse' is not defined

==============================
20. customfunction.py
21. parallelizer.py
22. limitPrinting.py
23. assertion.py
24. printme.py
25. dotdraw.py
26. callback.py
27. KinsolSolver.py
28. NewtonImplicitSolver.py
In ../docs/api/examples/solvers, NewtonImplicitSolver.py failed:
==============================
returncode:  1

Traceback (most recent call last):
  File "NewtonImplicitSolver.py", line 62, in <module>
    s=NewtonImplicitSolver(f)
NameError: name 'NewtonImplicitSolver' is not defined

==============================
29. NLPImplicitSolver.py
30. exacthessian.py
31. ipopt.py
32. LinearSolver.py
In ../docs/api/examples/algebra, LinearSolver.py failed:
==============================
returncode:  1

Traceback (most recent call last):
  File "LinearSolver.py", line 40, in <module>
    s = CSparse(A.sparsity())
NameError: name 'CSparse' is not defined

==============================
Ran 32 tests, 3 fails.
make: *** [examples_indoc_py] Error 1

```
