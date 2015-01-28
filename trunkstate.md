The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [0657ec8a6ea849758c703f92819aa20113ec4b39](https://github.com/casadi/casadi/commit/0657ec8a6ea849758c703f92819aa20113ec4b39), changelist . 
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
In python, function.py failed:
==============================
returncode:  1
<function test_jacobians at 0x2b9ccb8b4de8>
<function test_hessians at 0x2b9ccb8b4e60>

test_CustomFunction (__main__.Functiontests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_CustomFunctionHard (__main__.Functiontests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_MXFunctionSeed (__main__.Functiontests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_Parallelizer (__main__.Functiontests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_Parallelizer2 (__main__.Functiontests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_ParallelizerMXCall (__main__.Functiontests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_assert_derivatives (__main__.Functiontests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_call_empty (__main__.Functiontests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_customIO (__main__.Functiontests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_derivative_simplifications (__main__.Functiontests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_getOutput (__main__.Functiontests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_hessians (__main__.Functiontests) ... ERROR
test_issue304 (__main__.Functiontests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_jacobian (__main__.Functiontests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_jacobians (__main__.Functiontests) ... ERROR
test_set_wrong (__main__.Functiontests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_setjacobian (__main__.Functiontests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_setjacsparsity (__main__.Functiontests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_simple_scheme_call (__main__.Functiontests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_unknown_options (__main__.Functiontests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_xfunction (__main__.Functiontests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'

======================================================================
ERROR: test_hessians (__main__.Functiontests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "function.py", line 364, in test_hessians
    test(C)
  File "function.py", line 357, in test
    self.checkarray(sp.row(),sp2.row())
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py", line 3064, in row
    return _casadi.Sparsity_row(self, *args)
SyntaxWarning: This CasADi function (casadi::Sparsity::getRow() const) is not part of the public API. Use at your own risk.

======================================================================
ERROR: test_jacobians (__main__.Functiontests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "function.py", line 266, in test_jacobians
    test(Sparsity.lower(i))
  File "function.py", line 262, in test
    self.checkarray(sp.row(),sp2.row());
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py", line 3064, in row
    return _casadi.Sparsity_row(self, *args)
SyntaxWarning: This CasADi function (casadi::Sparsity::getRow() const) is not part of the public API. Use at your own risk.

----------------------------------------------------------------------
Ran 21 tests in 0.009s

FAILED (errors=2, skipped=19)

==============================
22. lpsolver.py
23. ad.py
24. socpsolver.py
25. sx.py
26. mx_jacobian_sparsity.py
Ran 26 tests, 1 fails.
make: *** [unittests_py] Error 1

```
