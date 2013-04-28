The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was 72d6617522d50867380df2e2072fe7977b926c6b, changelist 16a05e4, 773ad80, 9c2ee81, 0d0c508, d1466bd, f1a5a5e, 592c19b, 72d6617. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -passoptions="--ignore_memory_light"
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. symbolic.py
In python, symbolic.py failed:
==============================
returncode:  1
<function test_in_place_simplification at 0x267e668>
In place simplification
<class 'casadi.casadi.SXFunction'>
<class 'casadi.casadi.MXFunction'>

test_in_place_simplification (__main__.Symbolictests) ... FAIL

======================================================================
FAIL: test_in_place_simplification (__main__.Symbolictests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "symbolic.py", line 72, in test_in_place_simplification
    self.assertTrue(numpy.isnan(r.at(0)) or numpy.isinf(r.at(0)))
AssertionError: False is not true

----------------------------------------------------------------------
Ran 1 test in 62.880s

FAILED (failures=1)

==============================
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
Ran 20 tests, 1 fails.
make: *** [unittests_py] Error 1

```
