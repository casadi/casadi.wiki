The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [1b2e4d50d6db96ca0025c84974be68bce0578905](https://github.com/casadi/casadi/commit/1b2e4d50d6db96ca0025c84974be68bce0578905), changelist 57e3982, 7bbee57, 2ae1881, e15cd6e, e49da66, 79c7c93, 11084fb, 9ab3d95, 59ffebd, 0755a93, 39287bb, 00d596e, 7871593, 47e967b, 560ab65, ce9cb18, afa9837, c5bad38, 97e7ba2, 0483ff1, 25a174e, 1b2e4d5. 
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
In ../docs/api/examples/SX, generateCode.py failed:
==============================
returncode:  1
function("unnamed_sx_function")
 Inputs (2):
  0. 1-by-1 (dense)
  1. 1-by-1 (dense)
 Output: 1-by-1 (dense)
@0 = input[0][0];
@1 = input[1][0];
@0 = (@0*@1);
@2 = 2;
@2 = (@2*@1);
@0 = (@0+@2);
@2 = 4;
@2 = (@2*@0);
@0 = (@0+@2);
output[0][0] = @0;


Traceback (most recent call last):
  File "generateCode.py", line 50, in <module>
    print file('generateCode.txt').read()
IOError: [Errno 2] No such file or directory: 'generateCode.txt'

==============================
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
Ran 32 tests, 1 fails.
make: *** [examples_indoc_py] Error 1

```
