The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was 8538a162a547bb880ceea7598f418f5f0105fe54, changelist . 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py symbolic.py" -memcheck
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. integration.py
Traceback (most recent call last):
  File "internal/test_py.py", line 55, in <module>
    t.run()
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/internal/testsuite.py", line 189, in run
    self.test(root,name,self.command)
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/internal/testsuite.py", line 265, in test
    killProcess(p.pid)
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/internal/testsuite.py", line 78, in killProcess
    if kill_tree:
NameError: global name 'kill_tree' is not defined
make: *** [unittests_py] Error 1
grep: write error

```
