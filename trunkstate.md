The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [51cb7e3c3879f93dee173dbe9e20172a3a24ddc4](https://github.com/casadi/casadi/commit/51cb7e3c3879f93dee173dbe9e20172a3a24ddc4), changelist 1fb5906, 0403511, c9b89ae, a03c339, 4975d9c, bcdeb09, 8024fb2, 5258d97, 47003cd, f554724, f7582a1, 368623b, 0c1c518, 7106a4e, 56f5f38, 51cb7e3. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -passoptions="--ignore_memory_light"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. misc.py
05. qpsolver.py
06. typemaps.py
07. sparsity.py
08. symbolic.py
09. sdp.py
10. implicitfunction.py
11. integration.py
12. simulator.py
13. typemaps_futurediv.py
14. matrix.py
15. ocp.py
16. mx.py
17. nlp.py
18. vectortools.py
19. fx.py
20. lpsolver.py
21. ad.py
22. socpsolver.py
23. sx.py
24. mx_jacobian_sparsity.py
Ran 24 tests, 0 fails.
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="--ignore_memory_heavy"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. misc.py
05. qpsolver.py
06. typemaps.py
07. sparsity.py
08. symbolic.py
09. sdp.py
10. implicitfunction.py
11. integration.py
12. simulator.py
13. typemaps_futurediv.py
14. matrix.py
15. ocp.py
16. mx.py
17. nlp.py
18. vectortools.py
19. fx.py
In python, fx.py failed:
==============================
returncode:  1
<function test_jacobians at 0x33cea28>
<function test_hessians at 0x33ceaa0>
MXFunctionSeed
Parallelizer
Parallelizer
MX parallel call
regression test for #304
setter, wrong sparsity
input(0): [0.1,0.7,1.3]
input(1): [7.1,2.9]
output(0): [0.01,0.49,1.69]
output(1): [7.1,2.9]
output(2): [0.71,4.97,9.23]
output(0): [0.01,0.49,1.69]
output(1): [7.1,2.9]
output(2): [0.71,4.97,9.23]
fwdSeed(0)[0]=1 => fwdSens(0): [0.34,0,0]
fwdSeed(0)[0]=1 => fwdSens(1): [0,0]
fwdSeed(0)[0]=1 => fwdSens(2): [12.07,0,0]
fwdSeed(0)[1]=1 => fwdSens(0): [0,2.38,0]
fwdSeed(0)[1]=1 => fwdSens(1): [0,0]
fwdSeed(0)[1]=1 => fwdSens(2): [0,12.07,0]
fwdSeed(0)[2]=1 => fwdSens(0): [0,0,4.42]
fwdSeed(0)[2]=1 => fwdSens(1): [0,0]
fwdSeed(0)[2]=1 => fwdSens(2): [0,0,12.07]
fwdSeed(1)[0]=1 => fwdSens(0): [0,0,0]
fwdSeed(1)[0]=1 => fwdSens(1): [1.7,0]
fwdSeed(1)[0]=1 => fwdSens(2): [0.17,1.19,2.21]
fwdSeed(1)[1]=1 => fwdSens(0): [0,0,0]
fwdSeed(1)[1]=1 => fwdSens(1): [0,1.7]
fwdSeed(1)[1]=1 => fwdSens(2): [0,0,0]
adjSeed(0)[0]=1 => adjSens(0): [0.34,0,0]
adjSeed(0)[0]=1 => adjSens(1): [0,0]
adjSeed(0)[1]=1 => adjSens(0): [0,2.38,0]
adjSeed(0)[1]=1 => adjSens(1): [0,0]
adjSeed(0)[2]=1 => adjSens(0): [0,0,4.42]
adjSeed(0)[2]=1 => adjSens(1): [0,0]
adjSeed(1)[0]=1 => adjSens(0): [0,0,0]
adjSeed(1)[0]=1 => adjSens(1): [1.7,0]
adjSeed(1)[1]=1 => adjSens(0): [0,0,0]
adjSeed(1)[1]=1 => adjSens(1): [0,1.7]
adjSeed(2)[0]=1 => adjSens(0): [12.07,0,0]
adjSeed(2)[0]=1 => adjSens(1): [0.17,0]
adjSeed(2)[1]=1 => adjSens(0): [0,12.07,0]
adjSeed(2)[1]=1 => adjSens(1): [1.19,0]
adjSeed(2)[2]=1 => adjSens(0): [0,0,12.07]
adjSeed(2)[2]=1 => adjSens(1): [2.21,0]
input(0): [0.1,0.7,1.3]
input(1): [7.1,2.9]
output(0): Matrix<double>(rows = 3, cols = 3, nnz = 3):
[0,0] -> 0.2
[1,1] -> 1.4
[2,2] -> 2.6

output(1): [0.01,0.49,1.69]
output(2): [7.1,2.9]
output(3): [0.71,4.97,9.23]
output(0): Matrix<double>(rows = 3, cols = 3, nnz = 3):
[0,0] -> 0.2
[1,1] -> 1.4
[2,2] -> 2.6

output(1): [0.01,0.49,1.69]
output(2): [7.1,2.9]
output(3): [0.71,4.97,9.23]
input(0): [0.1,0.7,1.3]
input(1): [7.1,2.9]
output(0): Matrix<double>(rows = 2, cols = 3, nnz = 0)
output(1): [0.01,0.49,1.69]
output(2): [7.1,2.9]
output(3): [0.71,4.97,9.23]
output(0): Matrix<double>(rows = 2, cols = 3, nnz = 0)
output(1): [0.01,0.49,1.69]
output(2): [7.1,2.9]
output(3): [0.71,4.97,9.23]
input(0): [0.1,0.7,1.3]
input(1): [7.1,2.9]
output(0): Matrix<double>(rows = 3, cols = 3, nnz = 3):
[0,0] -> 7.1
[1,1] -> 7.1
[2,2] -> 7.1

output(1): [0.01,0.49,1.69]
output(2): [7.1,2.9]
output(3): [0.71,4.97,9.23]
output(0): Matrix<double>(rows = 3, cols = 3, nnz = 3):
[0,0] -> 7.1
[1,1] -> 7.1
[2,2] -> 7.1

output(1): [0.01,0.49,1.69]
output(2): [7.1,2.9]
output(3): [0.71,4.97,9.23]
input(0): [0.1,0.7,1.3]
input(1): [7.1,2.9]
output(0): Matrix<double>(rows = 3, cols = 2, nnz = 0)
output(1): [0.01,0.49,1.69]
output(2): [7.1,2.9]
output(3): [0.71,4.97,9.23]
output(0): Matrix<double>(rows = 3, cols = 2, nnz = 0)
output(1): [0.01,0.49,1.69]
output(2): [7.1,2.9]
output(3): [0.71,4.97,9.23]
input(0): [0.1,0.7,1.3]
input(1): [7.1,2.9]
output(0): Matrix<double>(rows = 2, cols = 2, nnz = 2):
[0,0] -> 1
[1,1] -> 1

output(1): [0.01,0.49,1.69]
output(2): [7.1,2.9]
output(3): [0.71,4.97,9.23]
output(0): Matrix<double>(rows = 2, cols = 2, nnz = 2):
[0,0] -> 1
[1,1] -> 1

output(1): [0.01,0.49,1.69]
output(2): [7.1,2.9]
output(3): [0.71,4.97,9.23]
input(0): [0.1,0.7,1.3]
input(1): [7.1,2.9]
output(0): Matrix<double>(rows = 3, cols = 2, nnz = 3):
[0,0] -> 0.1
[1,0] -> 0.7
[2,0] -> 1.3

output(1): [0.01,0.49,1.69]
output(2): [7.1,2.9]
output(3): [0.71,4.97,9.23]
output(0): Matrix<double>(rows = 3, cols = 2, nnz = 3):
[0,0] -> 0.1
[1,0] -> 0.7
[2,0] -> 1.3

output(1): [0.01,0.49,1.69]
output(2): [7.1,2.9]
output(3): [0.71,4.97,9.23]

test_MXFunctionSeed (__main__.FXtests) ... ok
test_Parallelizer (__main__.FXtests) ... CasADi warning: "OpenMP parallelization is not available, switching to serial mode. Recompile CasADi setting the option WITH_OPENMP to ON." issued  on line 56 of file "/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/parallelizer_internal.cpp". 
ok
test_Parallelizer2 (__main__.FXtests) ... CasADi warning: "OpenMP parallelization is not available, switching to serial mode. Recompile CasADi setting the option WITH_OPENMP to ON." issued  on line 56 of file "/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/parallelizer_internal.cpp". 
ok
test_ParallelizerMXCall (__main__.FXtests) ... ok
test_call_empty (__main__.FXtests) ... ok
test_customIO (__main__.FXtests) ... ok
test_getOutput (__main__.FXtests) ... ok
test_hessians (__main__.FXtests) ... skipped 'Ignoring memory_heavy tests (--ignore_memory_heavy)'
test_issue304 (__main__.FXtests) ... ok
test_jacobian (__main__.FXtests) ... ok
test_jacobians (__main__.FXtests) ... skipped 'Ignoring memory_heavy tests (--ignore_memory_heavy)'
test_set_wrong (__main__.FXtests) ... ok
test_xfunction (__main__.FXtests) ... ERROR

======================================================================
ERROR: test_xfunction (__main__.FXtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "fx.py", line 311, in test_xfunction
    self.checkfx(f,F,sens_der=False)
  File "/home/casadibot/slaves/linuxbot/full/source/test/python/helpers.py", line 451, in checkfx
    res,fwdsens,adjsens = f.eval(inputss,fseeds,aseeds)
  File "/home/casadibot/slaves/linuxbot/full/source/build/python/casadi/casadi.py", line 20465, in eval
    return _casadi.FX_eval(self, *args)
RuntimeError:  on line 1405 of file "/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_internal.cpp"
FXInternal::evalMX not defined for class N6CasADi18SXFunctionInternalE


----------------------------------------------------------------------
Ran 13 tests in 0.117s

FAILED (errors=1, skipped=2)

==============================
20. lpsolver.py
21. ad.py
22. socpsolver.py
23. sx.py
24. mx_jacobian_sparsity.py
Ran 24 tests, 1 fails.
make: *** [unittests_py] Error 1

```
