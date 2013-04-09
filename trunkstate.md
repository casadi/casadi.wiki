The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was 7576e29d778d9a4187e4b31140a5189acab5232a, changelist . 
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
20. veccat.py
21. limitPrinting.py
22. printme.py
23. dotdraw.py
24. callback.py
In ../documentation/examples/solvers, callback.py failed:
==============================
returncode:  1

Traceback (most recent call last):
  File "callback.py", line 63, in <module>
    c = PyFunction( mycallback, nlpsolverOut(x_opt=sp_dense(nd,1), cost=sp_dense(1,1), lambda_x=sp_dense(nd,1), lambda_g = sp_dense(nc,1), lambda_p = sp_dense(np,1), g = sp_dense(nc,1) ), [sp_dense(1,1)] )
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 15249, in nlpsolverOut
    raise Exception("Keyword error in nlpsolverOut: '%s' is not recognized. Available keywords are: x, f, g, lam_x, lam_g, lam_p" % k )
Exception: Keyword error in nlpsolverOut: 'lambda_p' is not recognized. Available keywords are: x, f, g, lam_x, lam_g, lam_p

==============================
25. KinsolSolver.py
26. exacthessian.py
27. ipopt.py
28. LinearSolver.py
29. minmax.py
30. minmax.py
Ran 30 tests, 1 fails.
make: *** [examples_indoc_py] Error 1

```
