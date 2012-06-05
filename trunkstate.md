The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 3e401a2b48a92ad0c81aaeadcd926e4954d96ae3, 2752]. 
Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. integration.py
07. simulator.py
08. matrix.py
09. ocp.py
10. mx.py
11. nlp.py
12. vectortools.py
13. fx.py
14. ad.py
15. sx.py
16. mx_jacobian_sparsity.py
Ran 16 tests, 0 fails.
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
In ../documentation/examples/SX, generateCode.py failed:
==============================
returncode:  -11


==============================
07. SXFunction_constr_py.py
08. symbolicsubstitution.py
09. countNodes.py
10. tolerance.py
11. simulator.py
12. controlsimulator.py
13. monodromy.py
14. idas.py
15. jacobian.py
16. createParent.py
17. mapping.py
18. veccat.py
19. limitPrinting.py
20. printme.py
21. dotdraw.py
22. callback.py
23. KinsolSolver.py
24. exacthessian.py
25. ipopt.py
26. LinearSolver.py
27. minmax.py
28. minmax.py
Ran 28 tests, 1 fails.
make: *** [examples_indoc_py] Error 1

