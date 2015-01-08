The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [d8021ca57e8ad7a0b37ec5e14f18b8246b57a770](https://github.com/casadi/casadi/commit/d8021ca57e8ad7a0b37ec5e14f18b8246b57a770), changelist 2600b09, 71c1780, df76c11, 070b24a, 6d1e9c0, 17dee4d, 8db23cf, 3198dfe, e65b7d1, e0d5083, b5d7b35, 7c6af96, 96704fc, 40acf37, 357c7d1, c4337ec, d8021ca. 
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
In ../docs/api/examples/matrix, dulmageMendelsohn.py failed:
==============================
returncode:  1

Traceback (most recent call last):
  File "dulmageMendelsohn.py", line 30, in <module>
    A = blkdiag([1,b1,b2,15])
NameError: name 'blkdiag' is not defined

==============================
14. coloring.py
15. stronglyConnectedComponents.py
In ../docs/api/examples/matrix, stronglyConnectedComponents.py failed:
==============================
returncode:  1

Traceback (most recent call last):
  File "stronglyConnectedComponents.py", line 28, in <module>
    A = blkdiag([1,DMatrix([[2,3],[3,4]]),DMatrix([[5,6,7],[6,8,9],[7,9,10]]),11])
NameError: name 'blkdiag' is not defined

==============================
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
Ran 32 tests, 2 fails.
make: *** [examples_indoc_py] Error 1

```
