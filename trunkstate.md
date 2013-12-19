The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [38b3c8b4ae3a68656df1c839bfe7e1ab1e813f47](https://github.com/casadi/casadi/commit/38b3c8b4ae3a68656df1c839bfe7e1ab1e813f47), changelist a214a74, fc299b7, 4ebeb3d, d8f22c9, 35e82bc, 2439211, 34dac0d, 6cca527, 4541ac8, a080781, a8f5a83, e38cd6f, 9ea1ae7, 0d976b4, 38b3c8b. 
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
In ../documentation/examples/algebra, LinearSolver.py failed:
==============================
returncode:  1

Traceback (most recent call last):
  File "LinearSolver.py", line 52, in <module>
    s.setInput(False,"T")
  File "/home/casadibot/slaves/linuxbot/full/source/build/python/casadi/casadi.py", line 19616, in setInput
    return _casadi.IOInterfaceFX_setInput(self, *args)
RuntimeError:  on line 1431 of file "/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/schemes_metadata.cpp"
getSchemeEntryEnum: Scheme 'LinsolInput' has no entry named 'T'. Available entries are: A, B.


==============================
33. minmax.py
34. minmax.py
Ran 34 tests, 1 fails.
make: *** [examples_indoc_py] Error 1

```
