The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was 637c5dc24c7f78a9fdce14a7883a3c2d0de1fbfd, changelist . 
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
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="--ignore_memory_heavy"
Running test in python
01. tools.py
Traceback (most recent call last):
  File "internal/test_py.py", line 55, in <module>
    t.run()
  File "/home/casadibot/slaves/linuxbot/full/source/test/internal/testsuite.py", line 205, in run
    self.test(root,name,self.command)
  File "/home/casadibot/slaves/linuxbot/full/source/test/internal/testsuite.py", line 230, in test
    killProcess(p.pid)
  File "/home/casadibot/slaves/linuxbot/full/source/test/internal/testsuite.py", line 89, in killProcess
    if kill_tree:
NameError: global name 'kill_tree' is not defined
make: *** [unittests_py] Error 1

```
