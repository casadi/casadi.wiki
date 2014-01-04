The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [72ad54b61c19e1f4df0bdf3529d82bcb262ec3c8](https://github.com/casadi/casadi/commit/72ad54b61c19e1f4df0bdf3529d82bcb262ec3c8), changelist 2add980, 53c3e5f, d35696a, e787fd0, 3469a85, d05e26e, 85f218e, 777098c, d7552b3, 72ad54b. 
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
In python, linearsolver.py failed:
==============================
returncode:  1
[(<class 'casadi.casadi.CSparse'>, {}), (<class 'casadi.casadi.LapackLUDense'>, {}), (<class 'casadi.casadi.LapackQRDense'>, {})]
*.........
.*........
.**.......
...*......
.**.*.....
.**.**....
*..*..*...
.*******..
.**.**.**.
.*********
Matrix<int>(rows = 10, cols = 10, nnz = 10):
[0,0] -> 0
[1,1] -> 1
[2,2] -> 2
[3,3] -> 3
[4,4] -> 4
[5,5] -> 5
[6,6] -> 6
[7,7] -> 7
[8,8] -> 8
[9,9] -> 9

*.........
.*........
..*.......
...*......
....*.....
.....*....
......*...
.......*..
........*.
.........*
<class 'casadi.casadi.CSparse'>
<class 'casadi.casadi.LapackLUDense'>
<class 'casadi.casadi.LapackQRDense'>
<class 'casadi.casadi.CSparse'>
<class 'casadi.casadi.LapackLUDense'>
<class 'casadi.casadi.LapackQRDense'>
<class 'casadi.casadi.CSparse'>
<class 'casadi.casadi.LapackLUDense'>
<class 'casadi.casadi.LapackQRDense'>
<built-in function CSparse_creator>
<class 'casadi.casadi.CSparse'>
<class 'casadi.casadi.LapackLUDense'>
<class 'casadi.casadi.LapackQRDense'>
3 3
<class 'casadi.casadi.CSparse'>
<class 'casadi.casadi.LapackLUDense'>
<class 'casadi.casadi.LapackQRDense'>
<class 'casadi.casadi.CSparse'>
<class 'casadi.casadi.LapackLUDense'>
<class 'casadi.casadi.LapackQRDense'>

test_cholesky (__main__.LinearSolverTests) ... ok
test_cholesky2 (__main__.LinearSolverTests) ... ok
test_simple (__main__.LinearSolverTests) ... ok
test_simple_fx_direct (__main__.LinearSolverTests) ... ok
test_simple_fx_indirect (__main__.LinearSolverTests) ... ok
test_simple_solve (__main__.LinearSolverTests) ... ERROR
test_simple_solve_node (__main__.LinearSolverTests) ... ok
test_simple_solve_node_sparseA (__main__.LinearSolverTests) ... ok
test_simple_solve_node_sparseB (__main__.LinearSolverTests) ... ok
test_simple_trans (__main__.LinearSolverTests) ... ok

======================================================================
ERROR: test_simple_solve (__main__.LinearSolverTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "linearsolver.py", line 66, in test_simple_solve
    C = solve(A,b,Solver,options)
  File "/home/casadibot/slaves/linuxbot/full/source/build/python/casadi/casadi.py", line 19311, in solve
    return _casadi.solve(*args)
NotImplementedError: Wrong number or type of arguments for overloaded function 'solve'.
  Possible C/C++ prototypes are:
    CasADi::solve< int >(CasADi::Matrix< int > const &,CasADi::Matrix< int > const &)
    CasADi::solve< double >(CasADi::Matrix< double > const &,CasADi::Matrix< double > const &)
    CasADi::solve< CasADi::SX >(CasADi::Matrix< CasADi::SX > const &,CasADi::Matrix< CasADi::SX > const &)
    CasADi::solve(CasADi::MX const &,CasADi::MX const &,CasADi::linearSolverCreator,CasADi::Dictionary const &)
    CasADi::solve(CasADi::MX const &,CasADi::MX const &,CasADi::linearSolverCreator)


----------------------------------------------------------------------
Ran 10 tests in 1.323s

FAILED (errors=1)

==============================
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
Ran 24 tests, 1 fails.
make: *** [unittests_py] Error 1

```
