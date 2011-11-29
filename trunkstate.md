The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was cd0a8fb1b09f5f9d5f06aaf573e87783e332cc69 -\> c0aab4bd191e137de3b5e800a2a072ef1e1b4aa4. 
Here's the log file: 
```
== Testing started Tue, 29 Nov 2011 03:07:13 +0000 ==
make unittests_py in /test 
Error occured during 'make unittests_py' in /test.
=== begin STDERR ===
make: *** [unittests_py] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck
Running test in python
01. matrix.py
02. nlp.py
03. misc.py
04. integration.py
05. mx.py
06. ocp.py
07. qpsolver.py
08. ad.py
09. typemaps.py
10. sx.py
11. fx.py
In python, fx.py failed:
==============================
returncode:  1
Parallelizer
setter, wrong sparsity

E.
======================================================================
ERROR: test_Parallelizer (__main__.FXtests)
----------------------------------------------------------------------
Traceback (most recent call last):
File "fx.py", line 39, in test_Parallelizer
p.evaluate(1,1)
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 10464, in evaluate
return _casadi.FX_evaluate(self, nfdir, nadir)
RuntimeError: ParallelizerInternal::evaluate: OPENMP support was not available during CasADi compilation

----------------------------------------------------------------------
Ran 2 tests in 0.079s

FAILED (errors=1)

==============================
12. sparsity.py
13. mx_jacobian_sparsity.py
Ran 13 tests, 1 fails.
=== end STDOUT ===
make unittests_oct in /test 
make examples_indoc_py in /test 
Error occured during 'make examples_indoc_py' in /test.
=== begin STDERR ===
make: *** [examples_indoc_py] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py '../documentation/examples'
Running test in ../documentation/examples
01. expand.py
02. pyfunction.py
03. parallelizer.py
In ../documentation/examples/FX, parallelizer.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "parallelizer.py", line 27, in <module>
p.evaluate(1,1)
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 10464, in evaluate
return _casadi.FX_evaluate(self, nfdir, nadir)
RuntimeError: ParallelizerInternal::evaluate: OPENMP support was not available during CasADi compilation

==============================
04. printme.py
05. limitPrinting.py
06. dotdraw.py
07. tolerance.py
08. jacobian.py
09. simulator.py
10. idas.py
11. createParent.py
12. veccat.py
13. mapping.py
14. symbolicsubstitution.py
15. ssym.py
16. jacSparsity.py
17. SXFunction_constr_py.py
18. generateCode.py
19. countNodes.py
20. ipopt.py
21. exacthessian.py
22. KinsolSolver.py
23. LinearSolver.py
24. minmax.py
25. minmax.py
Ran 25 tests, 1 fails.
=== end STDOUT ===
make examples_indoc_oct in /test 
make examples_indoc_cpp in /test 
make tutorials in /test 
make examples_code_py in /test 
make examples_code_cpp in /test 
== Testing ended Tue, 29 Nov 2011 03:49:08 +0000 ==

```