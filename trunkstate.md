The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [5cfd4b275edb9a1e1b45f5fd744ef53176cca507](https://github.com/casadi/casadi/commit/5cfd4b275edb9a1e1b45f5fd744ef53176cca507), changelist 9ede3d4, dd94bdc, eacb23e, 243b361, 09218dd, edea3c6, b25f949, c3d653a, 60420e0, 1283477, 9ac98ee, 2195cb0, 1305d80, 4e24bd8, 4f7b7a7, 1fb652e, 3676a00, 5cfd4b2. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -passoptions="--ignore_memory_light"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. control.py
05. misc.py
06. qpsolver.py
07. typemaps.py
08. sparsity.py
09. symbolic.py
10. sdp.py
11. implicitfunction.py
12. integration.py
13. simulator.py
14. typemaps_futurediv.py
15. matrix.py
16. ocp.py
17. mx.py
18. nlp.py
19. vectortools.py
20. fx.py
21. lpsolver.py
22. ad.py
23. socpsolver.py
24. sx.py
25. mx_jacobian_sparsity.py
Ran 25 tests, 0 fails.
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="--ignore_memory_heavy"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. control.py
05. misc.py
06. qpsolver.py
07. typemaps.py
08. sparsity.py
09. symbolic.py
10. sdp.py
11. implicitfunction.py
12. integration.py
13. simulator.py
14. typemaps_futurediv.py
15. matrix.py
16. ocp.py
17. mx.py
18. nlp.py
19. vectortools.py
20. fx.py
21. lpsolver.py
22. ad.py
23. socpsolver.py
24. sx.py
25. mx_jacobian_sparsity.py
Ran 25 tests, 0 fails.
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
In ../documentation/examples/MX, createParent.py failed:
==============================
returncode:  1
A  =  [[ 1.]
 [ 1.]]
B  =  [[ 1.  1.]]
C  =  [[ 1.]]
D  =  [[ 1.  0.  0.  0.]
 [ 1.  1.  0.  0.]
 [ 1.  1.  1.  0.]
 [ 1.  1.  1.  1.]]

Traceback (most recent call last):
  File "createParent.py", line 38, in <module>
    V, (A,B,C,D) = createParent(L)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py", line 16545, in createParent
    return _casadi.createParent(*args)
RuntimeError: The assertion "sp.isReshape(x.sparsity())" on line 242 of file "/home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx_tools.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


==============================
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
Ran 32 tests, 1 fails.
make: *** [examples_indoc_py] Error 1

```
