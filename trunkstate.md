The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was 5207dc743011d93e8baead06cd5adc0f3616f1e0, changelist f8be5ed, 228a377, f422061, 7494aec, 33d4c09, 4c96775, 5207dc7. 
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
In python, nlp.py failed:
==============================
returncode:  1
Will test IpoptSolver

Traceback (most recent call last):
  File "nlp.py", line 49, in <module>
    solvers.append(SQPMethod)
NameError: name 'SQPMethod' is not defined

==============================
16. vectortools.py
17. fx.py
18. ad.py
19. sx.py
20. mx_jacobian_sparsity.py
Ran 20 tests, 1 fails.
make: *** [unittests_py] Error 1

```
