The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was 6a10b6692b2f6836c99b930a892ea70d608afeba, changelist . 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" # No memory checks
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
In python, sparsity.py failed:
==============================
returncode:  1
NZ constructor
diag
Dulmage-Mendelsohn
enlarge
:dense
:sparse
getNZDense
CCS format
[7](0,2,0,3,2,3,2) [6](0,2,4,4,6,7)
[6](0,2,4,4,6,7) [7](0,2,0,3,2,3,2)
Sparsity intersection
Reshape
rowcol constructor
stronglyConnectedComponents
sparsity indexing
[[ 0.  1.  1.  0.]
 [ 0.  0.  0.  0.]
 [ 0.  1.  0.  0.]]
[[ 0.  0.  0.  0.]
 [ 0.  0.  0.  0.]
 [ 0.  1.  0.  0.]]
(2,)
Sparsity union
vec MXFunction
vec SXFunction

..........E......
======================================================================
ERROR: test_scc_blkdiag_sparse (__main__.Sparsitytests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "sparsity.py", line 461, in test_scc_blkdiag_sparse
    n = AP.sparsity().stronglyConnectedComponents(p,r)
TypeError: stronglyConnectedComponents() takes exactly 1 argument (3 given)

----------------------------------------------------------------------
Ran 17 tests in 0.085s

FAILED (errors=1)

==============================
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
Ran 20 tests, 1 fails.
make: *** [unittests_py] Error 1

```
