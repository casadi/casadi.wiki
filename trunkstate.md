The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 45107906a94b21b770f474f0538e5b7434e188b4, 3118, 3119, 3120, 3121, 3122, 3123]. 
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
07. simulator.py
08. typemaps_futurediv.py
09. matrix.py
10. ocp.py
11. mx.py
12. nlp.py
13. vectortools.py
14. fx.py
15. ad.py
16. sx.py
17. mx_jacobian_sparsity.py
Ran 17 tests, 0 fails.
python internal/test_py.py python -skipfiles=`ls *.py | grep -v symbolic.py`
ls: cannot access *.py: No such file or directory
Running test in python
01. tools.py
02. helpers.py
03. misc.py
04. qpsolver.py
05. typemaps.py
06. sparsity.py
07. alltests.py
08. symbolic.py
09. integration.py
10. simulator.py
11. typemaps_futurediv.py
12. matrix.py
13. complexity.py
In python, complexity.py failed:
==============================
returncode:  1
DMatrix add column vectors
1...
DMatrix add rows vectors
1...
DMatrix inner dot vectors
1...MXFunction sparse product
1...MXFunction prod
1...SXFunction prod sparse
1...
.EEE.E.
======================================================================
ERROR: test_DMatrixdot (__main__.ComplexityTests)
----------------------------------------------------------------------
Traceback (most recent call last):
File "complexity.py", line 255, in test_DMatrixdot
self.complexity(setupfun,fun, 1)
File "complexity.py", line 131, in complexity
fun(self,N,p) # Run the function
File "complexity.py", line 253, in fun
c.dot(setup['A'],setup['B'])
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 5003, in dot
raise Exception("'dot' is not supported anymore in CasADi. Use 'mul' to do matrix multiplication.")
Exception: 'dot' is not supported anymore in CasADi. Use 'mul' to do matrix multiplication.

======================================================================
ERROR: test_MXFunctionprodsparse (__main__.ComplexityTests)
----------------------------------------------------------------------
Traceback (most recent call last):
File "complexity.py", line 234, in test_MXFunctionprodsparse
self.complexity(setupfun,fun, 2)  # 1
File "complexity.py", line 128, in complexity
p = setupfun(self,N) # Setup
File "complexity.py", line 226, in setupfun
s[-1,0]=1
TypeError: 'CRSSparsity' object does not support item assignment

======================================================================
ERROR: test_MXFunctionprodvec (__main__.ComplexityTests)
----------------------------------------------------------------------
Traceback (most recent call last):
File "complexity.py", line 220, in test_MXFunctionprodvec
self.complexity(setupfun,fun, 1)
File "complexity.py", line 128, in complexity
p = setupfun(self,N) # Setup
File "complexity.py", line 215, in setupfun
f = MXFunction([G,X],[c.prod(G.T,X)])
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 5001, in prod
raise Exception("'prod' is not supported anymore in CasADi. Use 'mul' to do matrix multiplication.")
Exception: 'prod' is not supported anymore in CasADi. Use 'mul' to do matrix multiplication.

======================================================================
ERROR: test_SXFunctionprodsparse (__main__.ComplexityTests)
----------------------------------------------------------------------
Traceback (most recent call last):
File "complexity.py", line 207, in test_SXFunctionprodsparse
self.complexity(setupfun,fun, 1)
File "complexity.py", line 128, in complexity
p = setupfun(self,N) # Setup
File "complexity.py", line 201, in setupfun
f = SXFunction([A,B],[c.dot(A,B)])
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 5003, in dot
raise Exception("'dot' is not supported anymore in CasADi. Use 'mul' to do matrix multiplication.")
Exception: 'dot' is not supported anymore in CasADi. Use 'mul' to do matrix multiplication.

----------------------------------------------------------------------
Ran 7 tests in 0.008s

FAILED (errors=4)

==============================
14. ocp.py
15. mx.py
16. nlp.py
17. vectortools.py
18. fx.py
19. ad.py
20. sx.py
21. mx_jacobian_sparsity.py
22. speed.py
In python/unsorted, speed.py failed:
==============================
returncode:  1
testing  scipy
durations to build:                       [0.68431520462036133, 0.56013107299804688, 0.69026899337768555, 0.73147892951965332]
durations for converting back and forth:  [0.29588484764099121, 0.36768484115600586, 0.38482403755187988, 0.33181405067443848]
durations for operations:                 [5.0067901611328125e-06, 0.015845060348510742, 0.01591181755065918, 0.0157928466796875]
number of non-zeros for the last matrix:  39791
testing  casadi

Traceback (most recent call last):
File "speed.py", line 122, in <module>
M2_C = dot(CM[0],CM[1])
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 5003, in dot
raise Exception("'dot' is not supported anymore in CasADi. Use 'mul' to do matrix multiplication.")
Exception: 'dot' is not supported anymore in CasADi. Use 'mul' to do matrix multiplication.

==============================
Ran 22 tests, 2 fails.
make: *** [unittests_py] Error 1

