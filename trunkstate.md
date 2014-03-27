The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [a3496e4b8ad46feb2944b3a0bcd42c994f250068](https://github.com/casadi/casadi/commit/a3496e4b8ad46feb2944b3a0bcd42c994f250068), changelist 9a9aa89, abd42a5, 53b14d9, 7e02799, 3236dbc, 6cade68, 666db37, 2a0252e, 99028b9, 9bc2f43, 77435e4, c16f5b9, fab3dd1, 619c455, a3496e4. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -passoptions="--ignore_memory_light --run_slow"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. control.py
05. misc.py
06. qpsolver.py
07. typemaps.py
08. sparsity.py
09. symbolic.py
10. sdp.py
11. implicitfunction.py
12. integration.py
13. simulator.py
14. typemaps_futurediv.py
15. matrix.py
16. ocp.py
17. mx.py
18. nlp.py
19. vectortools.py
20. fx.py
21. lpsolver.py
22. ad.py
23. socpsolver.py
24. sx.py
25. mx_jacobian_sparsity.py
Ran 25 tests, 0 fails.
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="--ignore_memory_heavy --run_slow"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
In python, linearsolver.py failed:
==============================
returncode:  1
[(<class 'casadi.casadi.CSparse'>, {}), (<class 'casadi.casadi.LapackLUDense'>, {}), (<class 'casadi.casadi.LapackQRDense'>, {}), (<class 'casadi.casadi.SymbolicQR'>, {})]
slow <function test_simple_solve_node at 0x2eef410>
slow <function test_simple_solve_node_sparseA at 0x2eef488>
slow <function test_simple_solve_node_sparseB at 0x2eef500>
**********
**********
**********
**********
**********
**********
**********
**********
**********
**********

[[1.5,00,00,00,00,00,00,00,00,00],
 [0,3,00,00,00,00,00,00,00,00],
 [0,0,4.5,00,00,00,00,00,00,00],
 [0,0,0,6,00,00,00,00,00,00],
 [0,-1.16515,-1.53624,1.89589,7.5,00,00,00,00,00],
 [0,0.900826,0,0,0,10.0545,00,00,00,00],
 [0,0.465662,1.48825,0,0,0,10.5,00,00,00],
 [0,0,0,0,-0.179925,0,0.356366,13.7859,00,00],
 [0,0,0,0,0,0,0,0,13.5,00],
 [0,0,0,0,0,0,0.706573,0.126912,0,13.8269]]
*.........
**........
***.......
****......
*****.....
******....
*******...
********..
*********.
**********

[[1,00,00,00,00,00,00,00,00,00],
 [00,2,00,00,00,00,00,00,00,00],
 [00,00,3,00,00,00,00,00,00,00],
 [00,00,00,4,00,00,00,00,00,00],
 [00,00,00,00,5,00,00,00,00,00],
 [00,00,00,00,00,6,00,00,00,00],
 [00,00,00,00,00,00,7,00,00,00],
 [00,00,00,00,00,00,00,8,00,00],
 [00,00,00,00,00,00,00,00,9,00],
 [00,00,00,00,00,00,00,00,00,10]]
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
<built-in function CSparse_creator>
[[ 0.35239251  0.46306042]
 [ 0.46306042  1.61898138]]
here: 
[[-3.74344e-07,2.23518e-07,-1.56552e-07,-1.44823e-07],
 [2.23518e-07,-4.49047e-08,1.52182e-08,-6.51982e-08],
 [-1.56552e-07,1.52182e-08,-1.00917e-07,9.57701e-08],
 [-1.44823e-07,-6.51982e-08,9.57701e-08,2.03413e-07]]
[[ 0.10781854]]
here: 
[[-2.87816e-08,2.22946e-10,4.47002e-09],
 [2.22946e-10,1.06208e-09,2.42602e-09],
 [4.47002e-09,2.42602e-09,4.99735e-09]]
[[ 1.34157758  0.86168529  1.00402212]
 [ 0.86168529  0.80295917  0.74763122]
 [ 1.00402212  0.74763122  1.94760416]]
here: 
[[-5.75857e-07,-7.85156e-08,2.41648e-07,3.6836e-07,5.94819e-07],
 [-7.85156e-08,-1.9977e-07,3.94148e-07,3.63819e-07,6.45664e-07],
 [2.41648e-07,3.94148e-07,-4.70701e-08,-3.52815e-07,-9.56064e-07],
 [3.6836e-07,3.63819e-07,-3.52815e-07,-5.3654e-07,-1.13309e-06],
 [5.94819e-07,6.45664e-07,-9.56064e-07,-1.13309e-06,-1.97284e-06]]
[[ 1.18502374  1.22857539]
 [ 1.22857539  1.81927105]]
here: 
[[0,9.97664e-08,0,1.53723e-07],
 [9.97664e-08,-1.78305e-06,3.10732e-07,4.24168e-07],
 [0,3.10732e-07,0,-3.01564e-08],
 [1.53723e-07,4.24168e-07,-3.01564e-08,1.27422e-06]]
[[ 1.59923052]]
here: 
[[-5.74813e-23,-2.37003e-24,-1.3513e-07,5.00481e-07,-3.18488e-07],
 [-2.37003e-24,-6.93391e-26,-2.56899e-09,9.51477e-09,-6.05485e-09],
 [-1.3513e-07,-2.56899e-09,-4.28891e-07,8.05736e-07,-4.32074e-07],
 [5.00481e-07,9.51477e-09,8.05736e-07,-8.51382e-08,-2.44586e-07],
 [-3.18488e-07,-6.05485e-09,-4.32074e-07,-2.44586e-07,3.45769e-07]]
<built-in function CSparse_creator>
<built-in function LapackLUDense_creator>
<built-in function LapackQRDense_creator>
<built-in function SymbolicQR_creator>
<built-in function CSparse_creator>
<built-in function LapackLUDense_creator>
<built-in function LapackQRDense_creator>
<built-in function SymbolicQR_creator>
<class 'casadi.casadi.CSparse'>
<class 'casadi.casadi.LapackLUDense'>
<class 'casadi.casadi.LapackQRDense'>
<class 'casadi.casadi.SymbolicQR'>
<class 'casadi.casadi.CSparse'>
<class 'casadi.casadi.LapackLUDense'>
<class 'casadi.casadi.LapackQRDense'>
<class 'casadi.casadi.SymbolicQR'>
<class 'casadi.casadi.CSparse'>
<class 'casadi.casadi.LapackLUDense'>
<class 'casadi.casadi.LapackQRDense'>
<class 'casadi.casadi.SymbolicQR'>
<built-in function CSparse_creator>
<built-in function LapackLUDense_creator>
<built-in function LapackQRDense_creator>
<built-in function SymbolicQR_creator>
<built-in function CSparse_creator>
<class 'casadi.casadi.CSparse'>
<class 'casadi.casadi.LapackLUDense'>
<class 'casadi.casadi.LapackQRDense'>
<class 'casadi.casadi.SymbolicQR'>
3 3
<class 'casadi.casadi.CSparse'>
<class 'casadi.casadi.LapackLUDense'>
<class 'casadi.casadi.LapackQRDense'>
<class 'casadi.casadi.SymbolicQR'>
<class 'casadi.casadi.CSparse'>
<class 'casadi.casadi.LapackLUDense'>
<class 'casadi.casadi.LapackQRDense'>
<class 'casadi.casadi.SymbolicQR'>

test_cholesky (__main__.LinearSolverTests) ... FAIL
test_cholesky2 (__main__.LinearSolverTests) ... ok
test_large_sparse (__main__.LinearSolverTests) ... FAIL
test_nullspace (__main__.LinearSolverTests) ... ok
test_pseudo_inverse (__main__.LinearSolverTests) ... ok
test_simple (__main__.LinearSolverTests) ... ok
test_simple_fx_direct (__main__.LinearSolverTests) ... ok
test_simple_fx_indirect (__main__.LinearSolverTests) ... ok
test_simple_solve (__main__.LinearSolverTests) ... ok
test_simple_solve_dmatrix (__main__.LinearSolverTests) ... FAIL
test_simple_solve_node (__main__.LinearSolverTests) ... ok
test_simple_solve_node_sparseA (__main__.LinearSolverTests) ... ok
test_simple_solve_node_sparseB (__main__.LinearSolverTests) ... ok
test_simple_trans (__main__.LinearSolverTests) ... ok

======================================================================
FAIL: test_cholesky (__main__.LinearSolverTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "linearsolver.py", line 502, in test_cholesky
    self.checkarray(mul(M,C),b)
  File "/home/casadibot/slaves/linuxbot/full/source/test/python/helpers.py", line 186, in checkarray
    self.assertTrue(isEqual(zt[i,j],zr[i,j]),"Expressions (%s,%s) are not equal \n %s <-> \n %s at elem(%d,%d): %s <-> %s" % (type(zt),type(zr),str(zt),str(zr),i,j,str(zt[i,j]),str(zr[i,j])))
AssertionError: Expressions (<class 'casadi.casadi.DMatrix'>,<class 'casadi.casadi.MX'>) are not equal 
 [1.94362,-0.413619,-0.747455,1.92294,1.48051,1.86756,0.906045,-0.861226,1.91006,-0.268003] <-> 
 (Const<0>(10x1: dense)+mul(
[[2.25,0,0,0,0,0,0,0,0,0],
 [0,9,0,0,-3.49545,2.70248,1.39699,0,0,0],
 [0,0,20.25,0,-6.9131,0,6.69713,0,0,0],
 [0,0,0,36,11.3753,0,0,0,0,0],
 [0,-3.49545,-6.9131,11.3753,63.562,-1.0496,-2.82888,-1.34944,0,0],
 [0,2.70248,0,0,-1.0496,101.903,0.419481,0,0,0],
 [0,1.39699,6.69713,0,-2.82888,0.419481,112.682,3.74185,0,7.41902],
 [0,0,0,0,-1.34944,0,3.74185,190.21,0,2.00139],
 [0,0,0,0,0,0,0,0,182.25,0],
 [0,0,0,0,0,0,7.41902,2.00139,0,191.698]]'',(
[[2.25,0,0,0,0,0,0,0,0,0],
 [0,9,0,0,-3.49545,2.70248,1.39699,0,0,0],
 [0,0,20.25,0,-6.9131,0,6.69713,0,0,0],
 [0,0,0,36,11.3753,0,0,0,0,0],
 [0,-3.49545,-6.9131,11.3753,63.562,-1.0496,-2.82888,-1.34944,0,0],
 [0,2.70248,0,0,-1.0496,101.903,0.419481,0,0,0],
 [0,1.39699,6.69713,0,-2.82888,0.419481,112.682,3.74185,0,7.41902],
 [0,0,0,0,-1.34944,0,3.74185,190.21,0,2.00139],
 [0,0,0,0,0,0,0,0,182.25,0],
 [0,0,0,0,0,0,7.41902,2.00139,0,191.698]]\[1.94362,-0.413619,-0.747455,1.92294,1.48051,1.86756,0.906045,-0.861226,1.91006,-0.268003]))) at elem(0,0): 1.94362 <-> (Const<0>(10x1: dense)+mul(
[[2.25,0,0,0,0,0,0,0,0,0],
 [0,9,0,0,-3.49545,2.70248,1.39699,0,0,0],
 [0,0,20.25,0,-6.9131,0,6.69713,0,0,0],
 [0,0,0,36,11.3753,0,0,0,0,0],
 [0,-3.49545,-6.9131,11.3753,63.562,-1.0496,-2.82888,-1.34944,0,0],
 [0,2.70248,0,0,-1.0496,101.903,0.419481,0,0,0],
 [0,1.39699,6.69713,0,-2.82888,0.419481,112.682,3.74185,0,7.41902],
 [0,0,0,0,-1.34944,0,3.74185,190.21,0,2.00139],
 [0,0,0,0,0,0,0,0,182.25,0],
 [0,0,0,0,0,0,7.41902,2.00139,0,191.698]]'',(
[[2.25,0,0,0,0,0,0,0,0,0],
 [0,9,0,0,-3.49545,2.70248,1.39699,0,0,0],
 [0,0,20.25,0,-6.9131,0,6.69713,0,0,0],
 [0,0,0,36,11.3753,0,0,0,0,0],
 [0,-3.49545,-6.9131,11.3753,63.562,-1.0496,-2.82888,-1.34944,0,0],
 [0,2.70248,0,0,-1.0496,101.903,0.419481,0,0,0],
 [0,1.39699,6.69713,0,-2.82888,0.419481,112.682,3.74185,0,7.41902],
 [0,0,0,0,-1.34944,0,3.74185,190.21,0,2.00139],
 [0,0,0,0,0,0,0,0,182.25,0],
 [0,0,0,0,0,0,7.41902,2.00139,0,191.698]]\[1.94362,-0.413619,-0.747455,1.92294,1.48051,1.86756,0.906045,-0.861226,1.91006,-0.268003])))[0]

======================================================================
FAIL: test_large_sparse (__main__.LinearSolverTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "linearsolver.py", line 558, in test_large_sparse
    self.checkarray(mul(A,C),b)
  File "/home/casadibot/slaves/linuxbot/full/source/test/python/helpers.py", line 186, in checkarray
    self.assertTrue(isEqual(zt[i,j],zr[i,j]),"Expressions (%s,%s) are not equal \n %s <-> \n %s at elem(%d,%d): %s <-> %s" % (type(zt),type(zr),str(zt),str(zr),i,j,str(zt[i,j]),str(zr[i,j])))
AssertionError: Expressions (<class 'casadi.casadi.DMatrix'>,<class 'casadi.casadi.MX'>) are not equal 
 
[[1.23616,-0.623531,0.137701],
 [1.62765,0.520576,0.0778211],
 [0.338012,-1.14434,0.61838],
 [-1.19927,0.801861,0.232495],
 [0.863345,0.0465673,0.682551],
 [-0.18092,-0.18657,-0.310117],
 [-0.603921,-0.101746,-2.43484],
 [-1.23006,0.868886,1.03882],
 [0.550537,0.750412,2.18698],
 [0.792807,0.529465,0.441364]] <-> 
 (Const<0>(10x3: dense)+mul(
[[0.315635,0.186561,00,-0.375285,00,0.403492,-0.266219,00,00,-0.024617],
 [00,00,00,-0.63873,00,00,0.0326145,0.846161,00,00],
 [-2.0222,0.410052,0.121821,00,-0.343854,0.593579,00,-0.859516,00,-0.775162],
 [-0.306204,00,00,00,00,-1.09491,-1.37312,00,-1.61577,00],
 [0.827975,0.1983,00,00,0.0435969,0.169382,0.315159,0.350546,1.12142,1.27376],
 [0.230095,00,00,0.423494,-0.620001,0.740556,00,-1.31228,00,1.9671],
 [0.762011,0.119009,1.12948,00,00,00,00,00,0.408901,00],
 [-0.222328,00,1.19892,00,0.698032,-0.953701,00,-0.0386955,00,00],
 [-0.200758,-0.670662,0.185156,0.0773401,-0.447129,00,00,00,00,-1.85798],
 [00,0.377564,00,00,1.22451,00,00,00,00,00]]'',(
[[0.315635,0.186561,00,-0.375285,00,0.403492,-0.266219,00,00,-0.024617],
 [00,00,00,-0.63873,00,00,0.0326145,0.846161,00,00],
 [-2.0222,0.410052,0.121821,00,-0.343854,0.593579,00,-0.859516,00,-0.775162],
 [-0.306204,00,00,00,00,-1.09491,-1.37312,00,-1.61577,00],
 [0.827975,0.1983,00,00,0.0435969,0.169382,0.315159,0.350546,1.12142,1.27376],
 [0.230095,00,00,0.423494,-0.620001,0.740556,00,-1.31228,00,1.9671],
 [0.762011,0.119009,1.12948,00,00,00,00,00,0.408901,00],
 [-0.222328,00,1.19892,00,0.698032,-0.953701,00,-0.0386955,00,00],
 [-0.200758,-0.670662,0.185156,0.0773401,-0.447129,00,00,00,00,-1.85798],
 [00,0.377564,00,00,1.22451,00,00,00,00,00]]\
[[1.23616,-0.623531,0.137701],
 [1.62765,0.520576,0.0778211],
 [0.338012,-1.14434,0.61838],
 [-1.19927,0.801861,0.232495],
 [0.863345,0.0465673,0.682551],
 [-0.18092,-0.18657,-0.310117],
 [-0.603921,-0.101746,-2.43484],
 [-1.23006,0.868886,1.03882],
 [0.550537,0.750412,2.18698],
 [0.792807,0.529465,0.441364]]))) at elem(0,0): 1.23616 <-> (Const<0>(10x3: dense)+mul(
[[0.315635,0.186561,00,-0.375285,00,0.403492,-0.266219,00,00,-0.024617],
 [00,00,00,-0.63873,00,00,0.0326145,0.846161,00,00],
 [-2.0222,0.410052,0.121821,00,-0.343854,0.593579,00,-0.859516,00,-0.775162],
 [-0.306204,00,00,00,00,-1.09491,-1.37312,00,-1.61577,00],
 [0.827975,0.1983,00,00,0.0435969,0.169382,0.315159,0.350546,1.12142,1.27376],
 [0.230095,00,00,0.423494,-0.620001,0.740556,00,-1.31228,00,1.9671],
 [0.762011,0.119009,1.12948,00,00,00,00,00,0.408901,00],
 [-0.222328,00,1.19892,00,0.698032,-0.953701,00,-0.0386955,00,00],
 [-0.200758,-0.670662,0.185156,0.0773401,-0.447129,00,00,00,00,-1.85798],
 [00,0.377564,00,00,1.22451,00,00,00,00,00]]'',(
[[0.315635,0.186561,00,-0.375285,00,0.403492,-0.266219,00,00,-0.024617],
 [00,00,00,-0.63873,00,00,0.0326145,0.846161,00,00],
 [-2.0222,0.410052,0.121821,00,-0.343854,0.593579,00,-0.859516,00,-0.775162],
 [-0.306204,00,00,00,00,-1.09491,-1.37312,00,-1.61577,00],
 [0.827975,0.1983,00,00,0.0435969,0.169382,0.315159,0.350546,1.12142,1.27376],
 [0.230095,00,00,0.423494,-0.620001,0.740556,00,-1.31228,00,1.9671],
 [0.762011,0.119009,1.12948,00,00,00,00,00,0.408901,00],
 [-0.222328,00,1.19892,00,0.698032,-0.953701,00,-0.0386955,00,00],
 [-0.200758,-0.670662,0.185156,0.0773401,-0.447129,00,00,00,00,-1.85798],
 [00,0.377564,00,00,1.22451,00,00,00,00,00]]\
[[1.23616,-0.623531,0.137701],
 [1.62765,0.520576,0.0778211],
 [0.338012,-1.14434,0.61838],
 [-1.19927,0.801861,0.232495],
 [0.863345,0.0465673,0.682551],
 [-0.18092,-0.18657,-0.310117],
 [-0.603921,-0.101746,-2.43484],
 [-1.23006,0.868886,1.03882],
 [0.550537,0.750412,2.18698],
 [0.792807,0.529465,0.441364]])))[0]

======================================================================
FAIL: test_simple_solve_dmatrix (__main__.LinearSolverTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "linearsolver.py", line 240, in test_simple_solve_dmatrix
    self.checkarray(C,DMatrix([1.5,-0.5]))
  File "/home/casadibot/slaves/linuxbot/full/source/test/python/helpers.py", line 186, in checkarray
    self.assertTrue(isEqual(zt[i,j],zr[i,j]),"Expressions (%s,%s) are not equal \n %s <-> \n %s at elem(%d,%d): %s <-> %s" % (type(zt),type(zr),str(zt),str(zr),i,j,str(zt[i,j]),str(zr[i,j])))
AssertionError: Expressions (<class 'casadi.casadi.DMatrix'>,<class 'casadi.casadi.MX'>) are not equal 
 [1.5,-0.5] <-> 
 (
[[3,7],
 [1,2]]\[1,0.5]) at elem(0,0): 1.5 <-> (
[[3,7],
 [1,2]]\[1,0.5])[0]

----------------------------------------------------------------------
Ran 14 tests in 2.164s

FAILED (failures=3)

==============================
04. control.py
05. misc.py
06. qpsolver.py
07. typemaps.py
08. sparsity.py
09. symbolic.py
10. sdp.py
11. implicitfunction.py
12. integration.py
13. simulator.py
14. typemaps_futurediv.py
15. matrix.py
16. ocp.py
17. mx.py
18. nlp.py
19. vectortools.py
20. fx.py
21. lpsolver.py
22. ad.py
23. socpsolver.py
24. sx.py
25. mx_jacobian_sparsity.py
Ran 25 tests, 1 fails.
make: *** [unittests_py] Error 1

```
