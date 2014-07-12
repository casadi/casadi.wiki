The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [ed26e14b174c6bb023f413a22490af6030646807](https://github.com/casadi/casadi/commit/ed26e14b174c6bb023f413a22490af6030646807), changelist . 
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
22. lpsolver.py
23. ad.py
24. socpsolver.py
25. sx.py
26. mx_jacobian_sparsity.py
Ran 26 tests, 0 fails.
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="--ignore_memory_heavy --run_slow"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. control.py
05. misc.py
06. homotopynlp.py
07. qpsolver.py
In python, qpsolver.py failed:
==============================
returncode:  1
Badly scaled problem

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
 Ipopt is released as open source code under the Eclipse Public License (EPL).
         For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

NOTE: You are using Ipopt by default with the MUMPS linear solver.
      Other linear solvers might be more efficient (see Ipopt documentation).


This is Ipopt version 3.11.4, running with linear solver ma57.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:       50

Total number of variables............................:       50
                     variables with only lower bounds:        0
                variables with lower and upper bounds:       50
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 1.00e+02  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -7.7052359e+05 0.00e+00 5.49e-03  -1.0 4.90e+01    -  9.44e-01 1.00e+00f  1
   2 -7.7052500e+05 0.00e+00 8.25e-04  -1.0 4.80e-02    -  9.91e-01 1.00e+00f  1
   3 -7.7052500e+05 0.00e+00 1.82e-14  -1.7 3.48e-05    -  1.00e+00 1.00e+00f  1
   4 -7.7052500e+05 0.00e+00 2.01e-14  -3.8 9.55e-07    -  1.00e+00 1.00e+00f  1
   5 -7.7052500e+05 0.00e+00 1.25e-14  -5.7 7.15e-09    -  1.00e+00 1.00e+00f  1
   6 -7.7052500e+05 0.00e+00 8.30e-15  -8.6 8.87e-11    -  1.00e+00 1.00e+00f  1
   7 -7.7052500e+05 0.00e+00 1.85e-14 -12.9 1.24e-13    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -3.1449999999999996e+04   -7.7052500000000000e+05
Dual infeasibility......:   1.8549551132315421e-14    4.5446400274172791e-13
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544302826390351e-13    3.0733541924656363e-12
Overall NLP error.......:   1.2544302826390351e-13    3.0733541924656363e-12


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 6.9e-05 s. (8 calls, 0.008625 ms. average)
time spent in eval_grad_f: 9.5e-05 s. (9 calls, 0.0105556 ms. average)
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 1.8e-05 s. (2 calls, 0.009 ms. average)
time spent in main loop: 0.003587 s.
time spent in callback function: 0 s.
time spent in callback preparation: 2.7e-05 s.
 Opened license file /opt/worhp/worhp.lic
 This module 'worhp' is licensed for versions <= 2.0 to:
    Joris Gillis
    K.U.Leuven
    on host 'moinette' until 31.12.2014
 
 -------------------------------------------------------
       This is WORHP 1.6-1, the ESA NLP-solver.
   Usage of WORHP is subject to terms and conditions.
     Visit http://www.worhp.de for more information.
 -------------------------------------------------------
 
 Total number of variables ........................       50
                    variables with lower bound only        0
               variables with lower and upper bound       50
                    variables with upper bound only        0
 Total number of box constraints ..................      100
 Total number of other constraints ................        0
                               equality constraints        0
       inequality constraints with lower bound only        0
  inequality constraints with lower and upper bound        0
       inequality constraints with upper bound only        0
 
 Gradient (user)  50/50   = 100.000%
 Hessian  (user)  50/1275 =   3.922%
 
 NLP Method   Merit Function        QP Method     Interior-Point
 NLP MaxIter  500                   QP MaxIter    80
 LA solver    MA97 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   0]  0.0000000000E+00  0.0000000000E+00  2.4500000000E+03  Ufn  0.000E+00  0.000E+00  0.000E+00  0.000E+00
 [   1|   5] -7.7052500000E+05  0.0000000000E+00  8.5912113031E-12  Ufa  1.000E+00  0.000E+00  2.011E+02  0.000E+00
 [   2|   6] -7.7052500000E+05  0.0000000000E+00  4.7374329510E-22  Ufo  1.000E+00  0.000E+00  1.109E-08  0.000E+00
 
 Final values after iteration 2:
 Final objective value ............. -7.7052500000E+05
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  4.7374329510E-22
 Successful termination: Optimal Solution Found.
time spent in eval_f: 2e-05 s. (2 calls, 0.01 ms. average)
time spent in eval_grad_f: 1.5e-05 s. (2 calls, 0.0075 ms. average)
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 2.6e-05 s. (2 calls, 0.013 ms. average)
time spent in main loop: 0.00128 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.

         ==============================
               SQIC         (Jun 2013)
         ==============================
      Print level        1
      Summary level      1
      Print frequency    1
      Summary frequency  1
1

 Parameters
 ==========

 Files
 -----
 Solution file..........         0       Old basis file ........         0       Standard input.........         5
 Insert file............         0       New basis file ........         0       (Printer)..............         6
 Punch file.............         0       Backup basis file......         0       (Specs file)...........         0
 Load file..............         0       Dump file..............         0       Standard output........         6

 Frequencies
 -----------
 Print frequency........         1       Check frequency........        60       Save new basis map.....       100
 Summary frequency......         1       Factorization frequency        50       Expand frequency.......     10000

 LP/QP Parameters
 ----------------
 Minimize...............                 QPsolver genQP.........                 Cold start.............
 Scale tolerance........     0.900       Feasibility tolerance..  1.00E-06       Iteration limit........     10000
 Scale option...........         2       Optimality tolerance...  1.00E-06       Print level............         1
 Crash tolerance........     0.100       Pivot tolerance........  1.49E-08       Partial price..........         5
 Crash option...........         3       Elastic weight.........  1.00E+00       Prtl price section ( A)        10
 Elastic mode...........         1       Elastic objective......         1       Prtl price section (-I)         0

 QP objective
 ------------
 Objective variables....        50       Hessian columns........        50       Superbasics limit......      2000
 Nonlin Objective vars..        50       Unbounded step size....  1.00E+20
 Linear Objective vars..         0

 Miscellaneous
 -------------
 LU factor tolerance....      3.99       Integer precision..(ip)         4       Debug level............         0
 LU update tolerance....      3.99       Real    precision..(rp)         8       System information.....        No
 LU partial  pivoting...                 Machine precision (eps)  2.22E-16       Sticky parameters......        No
 LU singularity tol.....  3.25E-11                                               Timing level...........         3

 icQP parameters
 ---------------

 icQP mode..............     genQP       Allow switching........       Yes       LU factorization.......     LUSOL
 Inertia check itns.....   1000000       Debug level............         0       Restart iterations.....        20
 Block matrix...........  1.00E+16       Schur complement.......  1.00E+10       Iterative refinement...  1.00E+10
 Linear ind tolerance...  5.00E-09


 Matrix and scaling statistics
 -----------------------------
     Constraint matrix       1.00E+00   Hessian matrix          1.00E+00

     Ascale = [Sc Sr], A <--inv(Sr)*A* Sc

     Scaling option                 2   Max scaling iterations        10   Scaling tol limit       9.00E-01
     No. scaling iterations         2   Scaling tolerance       8.49E-01
     Max Sr value            4.95E+01   Min Sr value            4.95E+01
     Max Sc value            1.00E+00   Min Sc value            2.02E-02


 Problem name         QP
 Total constraints           1     Total variables         50

     Itn      rcj     +NB     -BS     SB      Step       pHp       Objective   nInf     sInf     nS  nonOpt    rgNorm   condHz
       0                                                                                         50                    4.9E+01
       1                                   1.0E+00   1.5E+06 -7.70525000E+05                     50           7.1E-15  4.9E+01  o
1

 SQIC   EXIT   0 -- finished successfully
 SQIC   INFO   1 -- optimality conditions satisfied

 Problem name                 QP

 No. of iterations                   1   No. of Hessian products             0
 Objective value     -7.7052500000E+05   Quadratic objective  7.7052500000E+05
                                         Objective row       -1.5410500000E+06
 No. of nonbasic vars                0   No. of superbasic vars             50
 No. of degenerate steps             0   Percentage                       0.00
 No. of LU factorizes                1
 No. of block factorizes             0   No. of artificial constr            0
 No. of optimal steps                0   No. of swaps                        0
 No. of removes                      0   No. of opposite bounds              0
 Max x                      50 4.9E+01   Max pi                      1 1.0E+00
 Max Primal infeas           0 0.0E+00   Max Dual infeas            41 4.5E-13
1

 Name                                    Objective Value     -7.7052500000E+05

 Status         Optimal Soln             Iteration      1    Superbasics    50

 Objective               (Min)
 RHS
 Ranges
 Bounds

 Section 1 - Rows

  Number  ...Row.. State  ...Activity...  Slack Activity  ..Lower Limit.  ..Upper Limit.  .Dual Activity    ..i

      51  r      1    BS  -1541050.00000  -1541050.00000           None            None         -1.0          1
1

 Section 2 - Columns

  Number  .Column. State  ...Activity...  .Obj Gradient.  ..Lower Limit.  ..Upper Limit.  Reduced Gradnt    m+j

       1  x      1   SBS          .               .          -1000.00000      1000.00000          .           2
       2  x      2   SBS         1.00000          .          -1000.00000      1000.00000          .           3
       3  x      3   SBS         2.00000          .          -1000.00000      1000.00000          .           4
       4  x      4   SBS         3.00000        -0.00000     -1000.00000      1000.00000        -0.00000      5
       5  x      5   SBS         4.00000          .          -1000.00000      1000.00000          .           6
       6  x      6   SBS         5.00000         0.00000     -1000.00000      1000.00000         0.00000      7
       7  x      7   SBS         6.00000        -0.00000     -1000.00000      1000.00000        -0.00000      8
       8  x      8   SBS         7.00000          .          -1000.00000      1000.00000          .           9
       9  x      9   SBS         8.00000          .          -1000.00000      1000.00000          .          10
      10  x     10   SBS         9.00000          .          -1000.00000      1000.00000          .          11
      11  x     11   SBS        10.00000          .          -1000.00000      1000.00000          .          12
      12  x     12   SBS        11.00000        -0.00000     -1000.00000      1000.00000        -0.00000     13
      13  x     13   SBS        12.00000        -0.00000     -1000.00000      1000.00000        -0.00000     14
      14  x     14   SBS        13.00000        -0.00000     -1000.00000      1000.00000        -0.00000     15
      15  x     15   SBS        14.00000          .          -1000.00000      1000.00000          .          16
      16  x     16   SBS        15.00000          .          -1000.00000      1000.00000          .          17
      17  x     17   SBS        16.00000          .          -1000.00000      1000.00000          .          18
      18  x     18   SBS        17.00000          .          -1000.00000      1000.00000          .          19
      19  x     19   SBS        18.00000        -0.00000     -1000.00000      1000.00000        -0.00000     20
      20  x     20   SBS        19.00000          .          -1000.00000      1000.00000          .          21
      21  x     21   SBS        20.00000          .          -1000.00000      1000.00000          .          22
      22  x     22   SBS        21.00000          .          -1000.00000      1000.00000          .          23
      23  x     23   SBS        22.00000        -0.00000     -1000.00000      1000.00000        -0.00000     24
      24  x     24   SBS        23.00000        -0.00000     -1000.00000      1000.00000        -0.00000     25
      25  x     25   SBS        24.00000         0.00000     -1000.00000      1000.00000         0.00000     26
      26  x     26   SBS        25.00000          .          -1000.00000      1000.00000          .          27
      27  x     27   SBS        26.00000          .          -1000.00000      1000.00000          .          28
      28  x     28   SBS        27.00000          .          -1000.00000      1000.00000          .          29
      29  x     29   SBS        28.00000          .          -1000.00000      1000.00000          .          30
      30  x     30   SBS        29.00000        -0.00000     -1000.00000      1000.00000        -0.00000     31
      31  x     31   SBS        30.00000          .          -1000.00000      1000.00000          .          32
      32  x     32   SBS        31.00000          .          -1000.00000      1000.00000          .          33
      33  x     33   SBS        32.00000        -0.00000     -1000.00000      1000.00000        -0.00000     34
      34  x     34   SBS        33.00000          .          -1000.00000      1000.00000          .          35
      35  x     35   SBS        34.00000          .          -1000.00000      1000.00000          .          36
      36  x     36   SBS        35.00000          .          -1000.00000      1000.00000          .          37
      37  x     37   SBS        36.00000        -0.00000     -1000.00000      1000.00000        -0.00000     38
      38  x     38   SBS        37.00000         0.00000     -1000.00000      1000.00000         0.00000     39
      39  x     39   SBS        38.00000          .          -1000.00000      1000.00000          .          40
      40  x     40   SBS        39.00000          .          -1000.00000      1000.00000          .          41
      41  x     41   SBS        40.00000        -0.00000     -1000.00000      1000.00000        -0.00000     42
      42  x     42   SBS        41.00000         0.00000     -1000.00000      1000.00000         0.00000     43
      43  x     43   SBS        42.00000         0.00000     -1000.00000      1000.00000         0.00000     44
      44  x     44   SBS        43.00000          .          -1000.00000      1000.00000          .          45
      45  x     45   SBS        44.00000         0.00000     -1000.00000      1000.00000         0.00000     46
      46  x     46   SBS        45.00000          .          -1000.00000      1000.00000          .          47
      47  x     47   SBS        46.00000        -0.00000     -1000.00000      1000.00000        -0.00000     48
      48  x     48   SBS        47.00000        -0.00000     -1000.00000      1000.00000        -0.00000     49
      49  x     49   SBS        48.00000        -0.00000     -1000.00000      1000.00000        -0.00000     50
      50  x     50   SBS        49.00000         0.00000     -1000.00000      1000.00000         0.00000     51

 Time for MPS input                             0.00 seconds
 Time for solving problem                       0.00 seconds
 Time for solution output                       0.00 seconds
 Time for constraint functions                  0.00 seconds
 Time for objective function                    0.00 seconds
 Time for SQIC subspace min                     0.00 seconds
 Time for SQIC factors                          0.00 seconds
 Time for total time                            0.00 seconds
Iter   PP Objective      DD Objective    PInfeas   DInfeas     Nu     StepLength   Pnrm
---------------------------------------------------------------------------------------
0     1.00000000e+10   -6.89821138e+06   2.0e+00   6.9e+01   6.9e+06  0.00  0.00   0.00 
1     1.00000000e+10   -3.20684125e+19   2.0e+00   3.2e+14   3.2e+19  0.36  1.00   2.95 
2     3.27097808e+21   -6.10384536e+19   1.8e+01   6.1e+14   3.8e+17  1.00  1.00   0.40 
3     3.84489438e+19   -3.00993001e+18   1.8e+01   3.0e+13   1.9e+16  1.00  1.00  15.53 
4     1.89043975e+18   -1.48425757e+17   1.8e+01   1.5e+12   9.1e+14  1.00  1.00  15.53 
5     9.32214206e+16   -7.31917526e+15   1.8e+01   7.3e+10   4.5e+13  1.00  1.00  15.53 
6     4.59693757e+15   -3.60923375e+14   1.8e+01   3.6e+09   2.2e+12  1.00  1.00  15.53 
7     2.26684464e+14   -1.77978539e+13   1.8e+01   1.8e+08   1.1e+11  1.00  1.00  15.53 
8     1.11784153e+13   -8.77638079e+11   1.8e+01   8.8e+06   5.4e+09  1.00  1.00  15.53 
9     5.51375151e+11   -4.31806767e+10   1.8e+01   4.3e+05   2.7e+08  1.00  1.00  15.50 
10    2.73436667e+10   -2.07949555e+09   1.8e+01   2.1e+04   1.4e+07  1.00  1.00  16.14 
11    2.73436667e+10   -3.21202583e+09   1.8e+01   3.2e+04   1.5e+07  0.73  1.00  10.78 
12    1.71473900e+09   -6.54527650e+08   1.6e+01   6.5e+03   4.5e+06  1.00  1.00  27.10 
13    6.53174472e+08   -2.02398348e+07   1.0e+01   1.2e+02   1.2e+06  1.00  1.00  33.10 
14    6.53174472e+08   -1.64684470e+07   1.0e+01   7.0e+01   6.2e+05  0.89  1.00  10.77 
15    1.43847577e+08   -9.77380110e+06   1.8e+00   3.2e+00   1.1e+05  1.00  1.00   3.28 
16    1.43847577e+08   -1.01871501e+07   1.8e+00   7.6e+00   3.6e+05  0.33  1.00   0.66 
17    8.17999822e+07   -9.33836494e+06   6.7e-01   7.0e+00   2.0e+05  1.00  1.00   0.56 
18    4.25975766e+07   -6.40712278e+06   6.6e-02   5.0e+00   1.5e+05  1.00  1.00   0.79 
19    3.16871581e+07   -1.79551324e+06   2.6e-02   1.8e+00   5.7e+04  1.00  1.00   4.43 
20    1.32146964e+07    5.90499872e+05   1.6e-03   1.5e+00   1.6e+04  1.00  1.00  14.47 
21    4.74452361e+06    7.40216072e+05   2.2e-04   6.0e-02   3.8e+03  1.00  1.00  13.20 
22    1.75523850e+06    7.64839770e+05   6.4e-05   4.6e-02   9.3e+02  1.00  1.00   6.73 
23    1.00770305e+06    7.69753159e+05   1.4e-05   8.8e-04   2.2e+02  1.00  1.00   3.62 
24    8.27240603e+05    7.70409254e+05   3.5e-06   8.4e-04   3.2e+01  1.00  1.00   1.95 
25    7.78800259e+05    7.70509352e+05   6.1e-02   1.4e-04   4.4e+00  1.00  1.00   6.13 
26    7.71643602e+05    7.70522526e+05   9.2e-03   6.5e-06   6.5e-01  1.00  1.00   2.17 
27    7.70691327e+05    7.70524659e+05   4.8e-06   1.4e-06   9.4e-02  1.00  1.00   5.52 
28    7.70549082e+05    7.70524940e+05   8.9e-05   3.2e-07   1.3e-02  1.00  1.00   9.08 
29    7.70528278e+05    7.70524994e+05   2.4e-05   2.4e-08   2.1e-03  1.00  1.00   8.68 
30    7.70525535e+05    7.70524999e+05   8.8e-07   8.8e-09   5.3e-04  1.00  0.18   6.43 
31    7.70525134e+05    7.70525000e+05   6.4e-07   4.4e-10   1.3e-04  1.00  0.17   5.61 
32    7.70525034e+05    7.70525000e+05   8.2e-07   4.0e-10   3.3e-05  1.00  0.25   3.86 
33    7.70525008e+05    7.70525000e+05   1.8e-08   2.0e-11   8.2e-06  1.00  0.24   3.88 
34    7.70525002e+05    7.70525000e+05   7.8e-08   2.0e-11   2.0e-06  1.00  0.32   2.92 
35    7.70525001e+05    7.70525000e+05   6.3e-11   1.0e-12   5.1e-07  1.00  0.32   2.96 
36    7.70525000e+05    7.70525000e+05   6.3e-09   1.1e-12   1.3e-07  1.00  0.40   2.39 
37    7.70525000e+05    7.70525000e+05   6.3e-09   1.9e-12   3.9e-07  0.24  1.00   1.19 
38    7.70525000e+05    7.70525000e+05   6.3e-09   2.5e-12   2.7e-07  0.47  1.00   0.90 
39    7.70525000e+05    7.70525000e+05   7.9e-11   1.2e-13   6.7e-08  1.00  0.36   2.65 
Degenerate hessian
degenerate hessian: <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>
This is Ipopt version 3.11.4, running with linear solver ma57.

Number of nonzeros in equality constraint Jacobian...:        3
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        3
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        3
                     variables with only upper bounds:        0
Total number of equality constraints.................:        1
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 5.00e-01 3.67e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.5475725e+01 1.78e-15 8.41e-01  -1.0 8.89e+00    -  5.27e-01 1.00e+00f  1
   2 -3.8346812e+01 0.00e+00 3.78e-01  -1.0 2.32e+00    -  9.31e-01 4.75e-01f  1
   3 -3.8256180e+01 0.00e+00 6.70e-16  -1.0 3.63e-02    -  1.00e+00 1.00e+00f  1
   4 -3.8372142e+01 0.00e+00 1.24e-15  -2.5 4.63e-02    -  1.00e+00 1.00e+00f  1
   5 -3.8374850e+01 1.78e-15 1.96e-15  -3.8 1.08e-03    -  1.00e+00 1.00e+00f  1
   6 -3.8374998e+01 0.00e+00 1.12e-15  -5.7 5.94e-05    -  1.00e+00 1.00e+00f  1
   7 -3.8375000e+01 1.78e-15 6.06e-17  -8.6 7.37e-07    -  1.00e+00 1.00e+00f  1
   8 -3.8375000e+01 1.78e-15 5.94e-16 -12.9 1.00e-09    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -3.8375000249999871e+01   -3.8375000249999871e+01
Dual infeasibility......:   5.9369901502520997e-16    5.9369901502520997e-16
Constraint violation....:   1.7763568394002505e-15    1.7763568394002505e-15
Complementarity.........:   1.2544336996410673e-13    1.2544336996410673e-13
Overall NLP error.......:   1.2544336996410673e-13    1.2544336996410673e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 9
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 1
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 2.2e-05 s. (9 calls, 0.00244444 ms. average)
time spent in eval_grad_f: 3.9e-05 s. (10 calls, 0.0039 ms. average)
time spent in eval_g: 5.3e-05 s. (9 calls, 0.00588889 ms. average)
time spent in eval_jac_g: 1.1e-05 s. (3 calls, 0.00366667 ms. average)
time spent in eval_h: 4e-06 s. (2 calls, 0.002 ms. average)
time spent in main loop: 0.002934 s.
time spent in callback function: 0 s.
time spent in callback preparation: 2.8e-05 s.
degenerate hessian: <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>
 
 -------------------------------------------------------
       This is WORHP 1.6-1, the ESA NLP-solver.
   Usage of WORHP is subject to terms and conditions.
     Visit http://www.worhp.de for more information.
 -------------------------------------------------------
 
 Total number of variables ........................        3
                    variables with lower bound only        0
               variables with lower and upper bound        3
                    variables with upper bound only        0
 Total number of box constraints ..................        6
 Total number of other constraints ................        1
                               equality constraints        1
       inequality constraints with lower bound only        0
  inequality constraints with lower and upper bound        0
       inequality constraints with upper bound only        0
 
 Gradient (user)  3/3 = 100.000%
 Jacobian (user)  3/3 = 100.000%
 Hessian  (user)  4/6 =  66.667%
 
 NLP Method   Merit Function        QP Method     Interior-Point
 NLP MaxIter  500                   QP MaxIter    80
 LA solver    MA97 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   4]  0.0000000000E+00  5.0000000000E-01  3.8334062308E+00  Uin  0.000E+00  1.000E+00  4.975E+00  0.000E+00
 [   1|   4] -3.4755017563E+01  2.8599345114E-13  4.4974432830E-01  Ufn  1.000E+00  1.000E+00  1.078E+01  0.000E+00
 [   2|  21] -3.8370696742E+01  1.7763568394E-15  4.8730243697E-02  Ufn  1.000E+00  1.000E+00  1.688E+00  0.000E+00
 [   3|   5] -3.8374909018E+01  1.7763568394E-15  1.3934442639E-05  Ufa  1.000E+00  1.100E+01  5.014E-02  4.000E-03
 [   4|   1] -3.8375000000E+01  0.0000000000E+00  4.4487316983E-09  Ufa  1.000E+00  9.723E+00  8.515E-03  4.000E-03
 [   5|   1] -3.8375000000E+01  0.0000000000E+00  3.7491402758E-13  Ufo  1.000E+00  9.282E+00  1.604E-05  4.000E-03
 
 Final values after iteration 5:
 Final objective value ............. -3.8375000000E+01
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  3.7491402758E-13
 Successful termination: Optimal Solution Found.
time spent in eval_f: 3.7e-05 s. (6 calls, 0.00616667 ms. average)
time spent in eval_grad_f: 2.1e-05 s. (7 calls, 0.003 ms. average)
time spent in eval_g: 1.2e-05 s. (6 calls, 0.002 ms. average)
time spent in eval_jac_g: 1.1e-05 s. (7 calls, 0.00157143 ms. average)
time spent in eval_h: 2.5e-05 s. (5 calls, 0.005 ms. average)
time spent in main loop: 0.001828 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
degenerate hessian: <class 'casadi.casadi_qpsolver_ooqp.OOQPSolver'>
degenerate hessian: <class 'casadi.casadi_qpsolver_qpoases.QPOasesSolver'>
degenerate hessian: <class 'casadi.casadi_qpsolver_cplex.CplexSolver'>
degenerate hessian: <class 'casadi.casadi_sqic_interface.SQICSolver'>

         ==============================
               SQIC         (Jun 2013)
         ==============================
      Print level        1
      Summary level      1
      Print frequency    1
      Summary frequency  1
1

 Parameters
 ==========

 Files
 -----
 Solution file..........         0       Old basis file ........         0       Standard input.........         5
 Insert file............         0       New basis file ........         0       (Printer)..............         6
 Punch file.............         0       Backup basis file......         0       (Specs file)...........         0
 Load file..............         0       Dump file..............         0       Standard output........         6

 Frequencies
 -----------
 Print frequency........         1       Check frequency........        60       Save new basis map.....       100
 Summary frequency......         1       Factorization frequency        50       Expand frequency.......     10000

 LP/QP Parameters
 ----------------
 Minimize...............                 QPsolver genQP.........                 Cold start.............
 Scale tolerance........     0.900       Feasibility tolerance..  1.00E-06       Iteration limit........     10000
 Scale option...........         2       Optimality tolerance...  1.00E-06       Print level............         1
 Crash tolerance........     0.100       Pivot tolerance........  1.49E-08       Partial price..........         1
 Crash option...........         3       Elastic weight.........  1.00E+00       Prtl price section ( A)         3
 Elastic mode...........         1       Elastic objective......         1       Prtl price section (-I)         2

 QP objective
 ------------
 Objective variables....         3       Hessian columns........         3       Superbasics limit......      2000
 Nonlin Objective vars..         3       Unbounded step size....  1.00E+20
 Linear Objective vars..         0

 Miscellaneous
 -------------
 LU factor tolerance....      3.99       Integer precision..(ip)         4       Debug level............         0
 LU update tolerance....      3.99       Real    precision..(rp)         8       System information.....        No
 LU partial  pivoting...                 Machine precision (eps)  2.22E-16       Sticky parameters......        No
 LU singularity tol.....  3.25E-11                                               Timing level...........         3

 icQP parameters
 ---------------

 icQP mode..............     genQP       Allow switching........       Yes       LU factorization.......     LUSOL
 Inertia check itns.....   1000000       Debug level............         0       Restart iterations.....        20
 Block matrix...........  1.00E+16       Schur complement.......  1.00E+10       Iterative refinement...  1.00E+10
 Linear ind tolerance...  5.00E-09


 Matrix and scaling statistics
 -----------------------------
     Constraint matrix       1.53E+00   Hessian matrix          1.05E+00

     Ascale = [Sc Sr], A <--inv(Sr)*A* Sc

     Scaling option                 2   Max scaling iterations        10   Scaling tol limit       9.00E-01
     No. scaling iterations         2   Scaling tolerance       2.93E-01
     Max Sr value            2.45E+00   Min Sr value            1.00E+00
     Max Sc value            1.00E+00   Min Sc value            4.08E-01


 Problem name         QP
 Total constraints           2     Total variables          3

     Itn      rcj     +NB     -BS     SB      Step       pHp       Objective   nInf     sInf     nS  nonOpt    rgNorm   condHz
       0                                                     -8.75000000E-01                      2                    6.0E+00
       1                       3L          4.4E-01   1.1E+02 -3.76033951E+01                      1                    1.2E+00  b
       2                                   1.0E+00   1.5E+00 -3.83750000E+01                      1           6.7E-16  1.2E+00  o
1

 SQIC   EXIT   0 -- finished successfully
 SQIC   INFO   1 -- optimality conditions satisfied

 Problem name                 QP

 No. of iterations                   2   No. of Hessian products             0
 Objective value     -3.8375000000E+01   Quadratic objective  1.2625000000E+01
                                         Objective row       -5.1000000000E+01
 No. of nonbasic vars                2   No. of superbasic vars              1
 No. of degenerate steps             0   Percentage                       0.00
 No. of LU factorizes                2
 No. of block factorizes             0   No. of artificial constr            0
 No. of optimal steps                0   No. of swaps                        0
 No. of removes                      0   No. of opposite bounds              0
 Max x                       3 1.0E+01   Max pi                      1 1.5E+00
 Max Primal infeas           0 0.0E+00   Max Dual infeas             2 1.8E-15
1

 Name                                    Objective Value     -3.8375000000E+01

 Status         Optimal Soln             Iteration      2    Superbasics     1

 Objective               (Min)
 RHS
 Ranges
 Bounds

 Section 1 - Rows

  Number  ...Row.. State  ...Activity...  Slack Activity  ..Lower Limit.  ..Upper Limit.  .Dual Activity    ..i

       4  r      1    EQ         0.50000          .              0.50000         0.50000        -1.50000      1
       5  r      2    BS       -51.00000       -51.00000           None            None         -1.0          2
1

 Section 2 - Columns

  Number  .Column. State  ...Activity...  .Obj Gradient.  ..Lower Limit.  ..Upper Limit.  Reduced Gradnt    m+j

       1  x      1    BS         5.50000        -1.50000       -10.00000        10.00000        -0.00000      3
       2  x      2   SBS         5.00000        -1.50000       -10.00000        10.00000         0.00000      4
       3  x      3    LL       -10.00000         1.0           -10.00000        10.00000         2.50000      5

 Time for MPS input                             0.00 seconds
 Time for solving problem                       0.00 seconds
 Time for solution output                       0.00 seconds
 Time for constraint functions                  0.00 seconds
 Time for objective function                    0.00 seconds
 Time for SQIC subspace min                     0.00 seconds
 Time for SQIC factors                          0.00 seconds
 Time for total time                            0.00 seconds
degenerate hessian: <class 'casadi.casadi_qpsolver_qcqp.QCQPQPSolver'>
Regression 452 test: equality constraints give wrong multipliers
equality: <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>
This is Ipopt version 3.11.4, running with linear solver ma57.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        6
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        1
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        3

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0 -9.3989992e-01 0.00e+00 1.18e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -9.3990004e-01 0.00e+00 1.31e+00  -1.0 3.52e-01    -  1.51e-01 1.00e-07f  2
   2 -7.2422277e+00 0.00e+00 1.61e+00  -5.7 2.38e+00    -  8.32e-03 1.00e+00f  1
   3 -7.4374997e+00 0.00e+00 1.15e+00  -5.7 1.95e-01    -  1.00e+00 4.95e-01f  1
   4 -7.4374980e+00 0.00e+00 1.84e-11  -5.7 8.49e-07    -  1.00e+00 1.00e+00f  1
   5 -7.4375000e+00 0.00e+00 1.74e-07  -8.6 1.03e-06    -  9.89e-01 1.00e+00f  1
   6 -7.4375001e+00 0.00e+00 2.51e-14  -8.6 2.43e-08    -  1.00e+00 1.00e+00h  1
Reallocating memory for MA57: lfact (105)
   7 -7.4375001e+00 0.00e+00 2.76e-11 -12.9 1.25e-09    -  9.99e-01 1.00e+00h  1
   8 -7.4375001e+00 0.00e+00 4.54e-16 -12.9 3.24e-12    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -7.4375000874997479e+00   -7.4375000874997479e+00
Dual infeasibility......:   4.5383003364994632e-16    4.5383003364994632e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2551087854366493e-13    1.2551087854366493e-13
Overall NLP error.......:   1.2551087854366493e-13    1.2551087854366493e-13


Number of objective function evaluations             = 11
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 11
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 3.7e-05 s. (11 calls, 0.00336364 ms. average)
time spent in eval_grad_f: 4.6e-05 s. (10 calls, 0.0046 ms. average)
time spent in eval_g: 6.8e-05 s. (11 calls, 0.00618182 ms. average)
time spent in eval_jac_g: 7e-06 s. (3 calls, 0.00233333 ms. average)
time spent in eval_h: 6e-06 s. (2 calls, 0.003 ms. average)
time spent in main loop: 0.003658 s.
time spent in callback function: 0 s.
time spent in callback preparation: 3e-05 s.
This is Ipopt version 3.11.4, running with linear solver ma57.

Number of nonzeros in equality constraint Jacobian...:        2
Number of nonzeros in inequality constraint Jacobian.:        4
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        0
                     variables with only upper bounds:        0
Total number of equality constraints.................:        1
Total number of inequality constraints...............:        2
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 2.00e+00 1.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
Reallocating memory for MA57: lfact (101)
   1 -8.4000000e+00 0.00e+00 0.00e+00  -1.0 2.80e+00    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 1

                                   (scaled)                 (unscaled)
Objective...............:  -8.4000000000000021e+00   -8.4000000000000021e+00
Dual infeasibility......:   0.0000000000000000e+00    0.0000000000000000e+00
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   0.0000000000000000e+00    0.0000000000000000e+00
Overall NLP error.......:   0.0000000000000000e+00    0.0000000000000000e+00


Number of objective function evaluations             = 2
Number of objective gradient evaluations             = 2
Number of equality constraint evaluations            = 2
Number of inequality constraint evaluations          = 2
Number of equality constraint Jacobian evaluations   = 1
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 9e-06 s. (2 calls, 0.0045 ms. average)
time spent in eval_grad_f: 1.1e-05 s. (3 calls, 0.00366667 ms. average)
time spent in eval_g: 1.1e-05 s. (2 calls, 0.0055 ms. average)
time spent in eval_jac_g: 7e-06 s. (3 calls, 0.00233333 ms. average)
time spent in eval_h: 5e-06 s. (2 calls, 0.0025 ms. average)
time spent in main loop: 0.00103 s.
time spent in callback function: 0 s.
time spent in callback preparation: 6e-06 s.
equality: <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>
Convex dense QP with solvers: [<class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>, <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>, <class 'casadi.casadi_qpsolver_ooqp.OOQPSolver'>, <class 'casadi.casadi_qpsolver_qpoases.QPOasesSolver'>, <class 'casadi.casadi_qpsolver_cplex.CplexSolver'>, <class 'casadi.casadi_sqic_interface.SQICSolver'>, <class 'casadi.casadi_qpsolver_qcqp.QCQPQPSolver'>]
general_convex: <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>
This is Ipopt version 3.11.4, running with linear solver ma57.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        6
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        2
                variables with lower and upper bounds:        0
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        3

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0 -7.9949920e-02 0.00e+00 7.47e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.2096055e+00 0.00e+00 5.18e+00  -1.0 3.85e-01    -  1.61e-01 1.00e+00f  1
   2 -7.4588909e+00 0.00e+00 1.46e+00  -1.0 2.34e+00    -  2.86e-01 7.93e-01f  1
   3 -8.1779591e+00 0.00e+00 5.55e-01  -1.0 6.29e-01    -  1.00e+00 6.64e-01f  1
   4 -8.1668218e+00 0.00e+00 2.00e-07  -1.7 2.25e-02    -  1.00e+00 1.00e+00f  1
   5 -8.2204804e+00 0.00e+00 2.62e-04  -3.8 5.30e-02    -  9.92e-01 1.00e+00f  1
   6 -8.2222120e+00 0.00e+00 1.84e-11  -5.7 3.43e-03    -  1.00e+00 1.00e+00f  1
   7 -8.2222223e+00 0.00e+00 2.51e-14  -8.6 1.92e-05    -  1.00e+00 1.00e+00f  1
   8 -8.2222223e+00 0.00e+00 8.20e-16 -12.9 6.11e-09    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.2222222933330826e+00   -8.2222222933330826e+00
Dual infeasibility......:   8.2029897815907290e-16    8.2029897815907290e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2572658954328201e-13    1.2572658954328201e-13
Overall NLP error.......:   1.2572658954328201e-13    1.2572658954328201e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 9
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 2.8e-05 s. (9 calls, 0.00311111 ms. average)
time spent in eval_grad_f: 3.8e-05 s. (10 calls, 0.0038 ms. average)
time spent in eval_g: 5.1e-05 s. (9 calls, 0.00566667 ms. average)
time spent in eval_jac_g: 7e-06 s. (3 calls, 0.00233333 ms. average)
time spent in eval_h: 6e-06 s. (2 calls, 0.003 ms. average)
time spent in main loop: 0.003004 s.
time spent in callback function: 0 s.
time spent in callback preparation: 2.8e-05 s.
This is Ipopt version 3.11.4, running with linear solver ma57.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        6
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        2
                variables with lower and upper bounds:        0
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        3

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0 -7.9799920e-02 0.00e+00 7.38e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.1425397e+00 0.00e+00 4.65e+00  -1.0 3.81e-01    -  1.76e-01 1.00e+00f  1
   2 -4.9465066e+00 0.00e+00 1.39e+00  -1.0 1.78e+00    -  2.69e-01 1.00e+00f  1
   3 -5.8562944e+00 0.00e+00 1.00e-06  -1.0 6.72e-01    -  1.00e+00 1.00e+00f  1
   4 -5.9900633e+00 0.00e+00 1.55e-03  -2.5 1.04e-01    -  9.81e-01 9.71e-01f  1
   5 -5.9973603e+00 0.00e+00 1.46e-02  -3.8 4.49e-02    -  9.72e-01 1.00e+00f  1
   6 -5.9991364e+00 0.00e+00 1.50e-09  -3.8 2.31e-02    -  1.00e+00 1.00e+00f  1
   7 -5.9998052e+00 0.00e+00 7.77e-03  -5.7 1.22e-02    -  9.99e-01 9.40e-01f  1
Reallocating memory for MA57: lfact (105)
   8 -5.9999516e+00 0.00e+00 1.84e-11  -5.7 6.78e-03    -  1.00e+00 1.00e+00f  1
   9 -5.9999861e+00 0.00e+00 1.84e-11  -5.7 3.17e-03    -  1.00e+00 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -5.9999947e+00 0.00e+00 1.85e-11  -5.7 1.52e-03    -  1.00e+00 1.00e+00f  1
  11 -5.9999992e+00 0.00e+00 3.20e-05  -8.6 8.84e-04    -  1.00e+00 9.97e-01f  1
  12 -5.9999998e+00 0.00e+00 2.61e-14  -8.6 4.45e-04    -  1.00e+00 1.00e+00f  1
  13 -6.0000000e+00 0.00e+00 2.51e-14  -8.6 2.21e-04    -  1.00e+00 1.00e+00f  1
  14 -6.0000000e+00 0.00e+00 2.57e-14  -8.6 1.09e-04    -  1.00e+00 1.00e+00f  1
  15 -6.0000000e+00 0.00e+00 2.65e-14  -8.6 5.23e-05    -  1.00e+00 1.00e+00h  1
In iteration 15, 1 Slack too small, adjusting variable bound
  16 -6.0000000e+00 0.00e+00 3.84e-08 -12.9 3.11e-05    -  1.00e+00 1.00e+00f  1
  17 -6.0000000e+00 0.00e+00 1.12e-15 -12.9 1.55e-05    -  1.00e+00 1.00e+00h  1
  18 -6.0000000e+00 0.00e+00 2.21e-15 -12.9 7.77e-06    -  1.00e+00 1.00e+00f  1
  19 -6.0000000e+00 0.00e+00 1.12e-15 -12.9 3.88e-06    -  1.00e+00 1.00e+00h  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  20 -6.0000000e+00 0.00e+00 9.00e-16 -12.9 1.94e-06    -  1.00e+00 1.00e+00h  1
  21 -6.0000000e+00 0.00e+00 6.78e-16 -12.9 9.62e-07    -  1.00e+00 1.00e+00h  1
  22 -6.0000000e+00 0.00e+00 2.21e-15 -12.9 4.67e-07    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 22

                                   (scaled)                 (unscaled)
Objective...............:  -6.0000000399996907e+00   -6.0000000399996907e+00
Dual infeasibility......:   2.2082482464103191e-15    2.2082482464103191e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   6.0955943069096844e-13    6.0955943069096844e-13
Overall NLP error.......:   6.0955943069096844e-13    6.0955943069096844e-13


Number of objective function evaluations             = 23
Number of objective gradient evaluations             = 23
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 23
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 6.2e-05 s. (23 calls, 0.00269565 ms. average)
time spent in eval_grad_f: 9.1e-05 s. (24 calls, 0.00379167 ms. average)
time spent in eval_g: 0.000137 s. (23 calls, 0.00595652 ms. average)
time spent in eval_jac_g: 6e-06 s. (3 calls, 0.002 ms. average)
time spent in eval_h: 5e-06 s. (2 calls, 0.0025 ms. average)
time spent in main loop: 0.006917 s.
time spent in callback function: 0 s.
time spent in callback preparation: 6.6e-05 s.
This is Ipopt version 3.11.4, running with linear solver ma57.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        6
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        2
                variables with lower and upper bounds:        0
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        3

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0 -7.9999920e-02 0.00e+00 7.50e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.2340700e+00 0.00e+00 5.37e+00  -1.0 3.86e-01    -  1.56e-01 1.00e+00f  1
   2 -7.2571338e+00 0.00e+00 3.08e+00  -1.0 4.15e+00    -  4.57e-01 4.29e-01f  1
   3 -9.2426017e+00 0.00e+00 9.10e-01  -1.0 1.50e+00    -  1.00e+00 6.85e-01f  1
   4 -9.2855942e+00 0.00e+00 2.00e-07  -1.7 3.16e-02    -  1.00e+00 1.00e+00f  1
   5 -9.3330795e+00 0.00e+00 1.50e-09  -3.8 2.09e-02    -  1.00e+00 1.00e+00f  1
   6 -9.3333297e+00 0.00e+00 1.84e-11  -5.7 1.46e-04    -  1.00e+00 1.00e+00f  1
   7 -9.3333334e+00 0.00e+00 2.63e-14  -8.6 1.39e-06    -  1.00e+00 1.00e+00f  1
   8 -9.3333334e+00 0.00e+00 3.16e-16 -12.9 1.88e-09    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -9.3333334266664156e+00   -9.3333334266664156e+00
Dual infeasibility......:   3.1551527381687520e-16    3.1551527381687520e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2582527612416665e-13    1.2582527612416665e-13
Overall NLP error.......:   1.2582527612416665e-13    1.2582527612416665e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 9
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 2.7e-05 s. (9 calls, 0.003 ms. average)
time spent in eval_grad_f: 3.8e-05 s. (10 calls, 0.0038 ms. average)
time spent in eval_g: 5.2e-05 s. (9 calls, 0.00577778 ms. average)
time spent in eval_jac_g: 4e-06 s. (3 calls, 0.00133333 ms. average)
time spent in eval_h: 6e-06 s. (2 calls, 0.003 ms. average)
time spent in main loop: 0.002915 s.
time spent in callback function: 0 s.
time spent in callback preparation: 2.6e-05 s.
This is Ipopt version 3.11.4, running with linear solver ma57.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        6
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0 -7.9999920e-02 0.00e+00 1.50e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
Reallocating memory for MA57: lfact (129)
   1 -1.2759999e+00 0.00e+00 5.15e+00  -1.0 3.99e-01    -  1.42e-01 1.00e+00f  1
   2 -3.0174589e+01 0.00e+00 5.10e+00  -1.0 5.46e+01    -  9.44e-03 1.73e-01f  1
   3 -3.0885795e+01 0.00e+00 3.91e+00  -1.0 2.08e+00    -  2.32e-01 2.26e-01f  1
   4 -3.9811108e+01 0.00e+00 3.91e-31  -1.0 2.64e+01    -  1.00e+00 3.41e-01f  1
   5 -3.9957908e+01 0.00e+00 1.22e-29  -1.7 8.21e-02    -  1.00e+00 1.00e+00f  1
   6 -3.9999647e+01 0.00e+00 3.91e-31  -3.8 2.50e-02    -  1.00e+00 1.00e+00f  1
   7 -3.9999997e+01 0.00e+00 2.77e-30  -5.7 2.15e-04    -  1.00e+00 1.00e+00f  1
   8 -4.0000000e+01 0.00e+00 3.99e-31  -8.6 2.15e-06    -  1.00e+00 1.00e+00f  1
   9 -4.0000000e+01 0.00e+00 4.44e-16 -12.9 2.92e-09    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 9

                                   (scaled)                 (unscaled)
Objective...............:  -4.0000000399999742e+01   -4.0000000399999742e+01
Dual infeasibility......:   4.4408920985006262e-16    4.4408920985006262e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2789769243681856e-13    1.2789769243681856e-13
Overall NLP error.......:   1.2789769243681856e-13    1.2789769243681856e-13


Number of objective function evaluations             = 10
Number of objective gradient evaluations             = 10
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 10
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 2.9e-05 s. (10 calls, 0.0029 ms. average)
time spent in eval_grad_f: 4.3e-05 s. (11 calls, 0.00390909 ms. average)
time spent in eval_g: 5.9e-05 s. (10 calls, 0.0059 ms. average)
time spent in eval_jac_g: 6e-06 s. (3 calls, 0.002 ms. average)
time spent in eval_h: 5e-06 s. (2 calls, 0.0025 ms. average)
time spent in main loop: 0.003178 s.
time spent in callback function: 0 s.
time spent in callback preparation: 2.9e-05 s.
general_convex: <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>
 
 -------------------------------------------------------
       This is WORHP 1.6-1, the ESA NLP-solver.
   Usage of WORHP is subject to terms and conditions.
     Visit http://www.worhp.de for more information.
 -------------------------------------------------------
 
 Total number of variables ........................        2
                    variables with lower bound only        2
               variables with lower and upper bound        0
                    variables with upper bound only        0
 Total number of box constraints ..................        2
 Total number of other constraints ................        3
                               equality constraints        0
       inequality constraints with lower bound only        0
  inequality constraints with lower and upper bound        0
       inequality constraints with upper bound only        3
 
 Gradient (user)  2/2 = 100.000%
 Jacobian (user)  6/6 = 100.000%
 Hessian  (user)  3/3 = 100.000%
 
 NLP Method   Merit Function        QP Method     Interior-Point
 NLP MaxIter  500                   QP MaxIter    80
 LA solver    MA97 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   6]  0.0000000000E+00  0.0000000000E+00  1.3333513215E+00  Ufn  0.000E+00  1.732E+00  1.491E+00  0.000E+00
 [   1|   4] -8.2222222222E+00  0.0000000000E+00  4.5405405408E-02  Ufn  1.000E+00  1.814E+00  1.491E+00  0.000E+00
 [   2|  13] -8.2222222222E+00  0.0000000000E+00  2.9124570625E-12  Ufa  1.000E+00  1.559E+01  9.632E-12  0.000E+00
 [   3|   1] -8.2222222222E+00  0.0000000000E+00  2.9129371591E-12  Ufa  1.000E+00  1.559E+01  4.021E-15  0.000E+00
 Worhp: Search Direction Zero.
 [   3|   1] -8.2222222222E+00  0.0000000000E+00  2.9129371591E-12  Ufa  1.000E+00  1.559E+01  1.428E-16  0.000E+00
 
 Final values after iteration 3:
 Final objective value ............. -8.2222222222E+00
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  2.9129371591E-12
 Successful termination: Search direction zero, optimal solution found, maybe not to the requested accuracy.
time spent in eval_f: 2.6e-05 s. (4 calls, 0.0065 ms. average)
time spent in eval_grad_f: 1.6e-05 s. (5 calls, 0.0032 ms. average)
time spent in eval_g: 8e-06 s. (4 calls, 0.002 ms. average)
time spent in eval_jac_g: 1e-05 s. (5 calls, 0.002 ms. average)
time spent in eval_h: 1.9e-05 s. (4 calls, 0.00475 ms. average)
time spent in main loop: 0.001394 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
 
 -------------------------------------------------------
       This is WORHP 1.6-1, the ESA NLP-solver.
   Usage of WORHP is subject to terms and conditions.
     Visit http://www.worhp.de for more information.
 -------------------------------------------------------
 
 Total number of variables ........................        2
                    variables with lower bound only        2
               variables with lower and upper bound        0
                    variables with upper bound only        0
 Total number of box constraints ..................        2
 Total number of other constraints ................        3
                               equality constraints        0
       inequality constraints with lower bound only        0
  inequality constraints with lower and upper bound        0
       inequality constraints with upper bound only        3
 
 Gradient (user)  2/2 = 100.000%
 Jacobian (user)  6/6 = 100.000%
 Hessian  (user)  3/3 = 100.000%
 
 NLP Method   Merit Function        QP Method     Interior-Point
 NLP MaxIter  500                   QP MaxIter    80
 LA solver    MA97 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   6]  0.0000000000E+00  0.0000000000E+00  1.3333513215E+00  Ufn  0.000E+00  1.732E+00  1.491E+00  4.000E-03
 [   1|   7] -5.9999999973E+00  0.0000000000E+00  3.5001143658E-02  Ufn  1.000E+00  2.193E+00  1.414E+00  4.000E-03
 [   2|  20] -5.9999999993E+00  0.0000000000E+00  1.7643773452E-10  Ifa  5.069E-01s 1.563E+01  2.293E-05  4.000E-03
 [   3|   3] -1.0001452334E+00  7.0711194028E-01  6.4066856734E-05  Iia  1.375E+05f 1.562E+01  7.272E-06  4.000E-03
 [   4|   5] -5.9991437116E+00  9.2550173945E-03  1.1812052764E-02  Uin  1.000E+00  1.383E+01  9.869E-01  4.000E-03
 [   5|   8] -5.9999999466E+00  0.0000000000E+00  7.1867659586E-09  Ufa  1.000E+00  1.321E+01  1.319E-02  4.000E-03
 [   6|   1] -5.9999999452E+00  0.0000000000E+00  1.8259827147E-08  Ufa  1.000E+00n 1.562E+01  1.354E-06  4.000E-03
 [   7|   1] -5.9999999452E+00  0.0000000000E+00  1.8259828574E-08  Ufa  1.000E+00n 1.562E+01  1.218E-10  4.000E-03
 [   8|   1] -5.9999999452E+00  0.0000000000E+00  1.8259828574E-08  Ufa  2.570E-01  1.562E+01  3.363E-16  4.000E-03
 [   9|   1] -5.9999999452E+00  0.0000000000E+00  1.8259828574E-08  Ufa  2.570E-01  1.558E+01  3.147E-16  4.000E-03
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [  10|   1] -5.9999999452E+00  0.0000000000E+00  1.8259828574E-08  Ufa  2.570E-01  1.555E+01  3.363E-16  4.000E-03
 [  11|   1] -5.9999999452E+00  0.0000000000E+00  1.8259828574E-08  Ufa  2.570E-01  1.554E+01  3.358E-16  4.000E-03
 
 Final values after iteration 11:
 Final objective value ............. -5.9999999452E+00
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  1.8259828574E-08
 Successful termination: Optimal Solution Found by Low-Pass Filter.
time spent in eval_f: 0.000711 s. (358 calls, 0.00198603 ms. average)
time spent in eval_grad_f: 3.4e-05 s. (13 calls, 0.00261538 ms. average)
time spent in eval_g: 0.000575 s. (365 calls, 0.00157534 ms. average)
time spent in eval_jac_g: 2.1e-05 s. (13 calls, 0.00161538 ms. average)
time spent in eval_h: 5.9e-05 s. (12 calls, 0.00491667 ms. average)
time spent in main loop: 0.005505 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
 
 -------------------------------------------------------
       This is WORHP 1.6-1, the ESA NLP-solver.
   Usage of WORHP is subject to terms and conditions.
     Visit http://www.worhp.de for more information.
 -------------------------------------------------------
 
 Total number of variables ........................        2
                    variables with lower bound only        2
               variables with lower and upper bound        0
                    variables with upper bound only        0
 Total number of box constraints ..................        2
 Total number of other constraints ................        3
                               equality constraints        0
       inequality constraints with lower bound only        0
  inequality constraints with lower and upper bound        0
       inequality constraints with upper bound only        3
 
 Gradient (user)  2/2 = 100.000%
 Jacobian (user)  6/6 = 100.000%
 Hessian  (user)  3/3 = 100.000%
 
 NLP Method   Merit Function        QP Method     Interior-Point
 NLP MaxIter  500                   QP MaxIter    80
 LA solver    MA97 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   6]  0.0000000000E+00  0.0000000000E+00  1.3333513215E+00  Ufn  0.000E+00  1.732E+00  1.491E+00  0.000E+00
 [   1|   4] -9.3333333333E+00  0.0000000000E+00  4.0000000003E-02  Ufn  1.000E+00  6.498E+00  1.491E+00  0.000E+00
 [   2|  13] -9.3333333333E+00  0.0000000000E+00  2.0542298021E-12  Ufa  1.000E+00  1.559E+01  1.932E-12  0.000E+00
 Worhp: Search Direction Small.
 [   2|   1] -9.3333333333E+00  0.0000000000E+00  2.0542298021E-12  Ufa  1.000E+00  1.559E+01  7.148E-16  0.000E+00
 
 Final values after iteration 2:
 Final objective value ............. -9.3333333333E+00
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  2.0542298021E-12
 Successful termination: Search direction small, optimal solution found, maybe not to the requested accuracy.
time spent in eval_f: 1.8e-05 s. (3 calls, 0.006 ms. average)
time spent in eval_grad_f: 1.4e-05 s. (4 calls, 0.0035 ms. average)
time spent in eval_g: 5e-06 s. (3 calls, 0.00166667 ms. average)
time spent in eval_jac_g: 7e-06 s. (4 calls, 0.00175 ms. average)
time spent in eval_h: 1.5e-05 s. (3 calls, 0.005 ms. average)
time spent in main loop: 0.001078 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
Convex sparse QP with solvers: [<class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>, <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>, <class 'casadi.casadi_qpsolver_ooqp.OOQPSolver'>, <class 'casadi.casadi_qpsolver_qpoases.QPOasesSolver'>, <class 'casadi.casadi_qpsolver_cplex.CplexSolver'>, <class 'casadi.casadi_sqic_interface.SQICSolver'>, <class 'casadi.casadi_qpsolver_qcqp.QCQPQPSolver'>]
general_convex: <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>
This is Ipopt version 3.11.4, running with linear solver ma57.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        9
Number of nonzeros in Lagrangian Hessian.............:        6

Total number of variables............................:        5
                     variables with only lower bounds:        5
                variables with lower and upper bounds:        0
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        2
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        2

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0 -6.9729931e-02 0.00e+00 5.25e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.0739794e+00 0.00e+00 5.09e+00  -1.0 6.30e-01    -  1.63e-01 1.00e+00f  1
   2 -3.5062738e+00 0.00e+00 4.32e+00  -1.0 2.71e+00    -  4.05e-01 1.71e-01f  1
   3 -5.9305692e+00 0.00e+00 1.82e+00  -1.0 1.44e+00    -  8.13e-01 5.81e-01f  1
   4 -5.8926123e+00 0.00e+00 1.00e-06  -1.0 1.78e-01    -  1.00e+00 1.00e+00f  1
   5 -6.2246232e+00 0.00e+00 2.83e-08  -2.5 2.00e-01    -  1.00e+00 1.00e+00f  1
   6 -6.2604715e+00 0.00e+00 1.50e-09  -3.8 5.93e-02    -  1.00e+00 1.00e+00f  1
   7 -6.2638774e+00 0.00e+00 1.50e-09  -3.8 1.26e-02    -  1.00e+00 1.00e+00f  1
   8 -6.2646598e+00 0.00e+00 1.85e-11  -5.7 1.33e-03    -  1.00e+00 1.00e+00f  1
   9 -6.2646693e+00 0.00e+00 2.53e-14  -8.6 1.57e-05    -  1.00e+00 1.00e+00f  1
Reallocating memory for MA57: lfact (93)
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -6.2646693e+00 0.00e+00 6.11e-16 -12.9 1.11e-08    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 10

                                   (scaled)                 (unscaled)
Objective...............:  -6.2646693207685358e+00   -6.2646693207685358e+00
Dual infeasibility......:   6.1129053744221754e-16    6.1129053744221754e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2557975820069511e-13    1.2557975820069511e-13
Overall NLP error.......:   1.2557975820069511e-13    1.2557975820069511e-13


Number of objective function evaluations             = 11
Number of objective gradient evaluations             = 11
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 11
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 5.9e-05 s. (11 calls, 0.00536364 ms. average)
time spent in eval_grad_f: 8.8e-05 s. (12 calls, 0.00733333 ms. average)
time spent in eval_g: 8.9e-05 s. (11 calls, 0.00809091 ms. average)
time spent in eval_jac_g: 1.1e-05 s. (3 calls, 0.00366667 ms. average)
time spent in eval_h: 9e-06 s. (2 calls, 0.0045 ms. average)
time spent in main loop: 0.005266 s.
time spent in callback function: 0 s.
time spent in callback preparation: 5.2e-05 s.
general_convex: <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>
 
 -------------------------------------------------------
       This is WORHP 1.6-1, the ESA NLP-solver.
   Usage of WORHP is subject to terms and conditions.
     Visit http://www.worhp.de for more information.
 -------------------------------------------------------
 
 Total number of variables ........................        5
                    variables with lower bound only        5
               variables with lower and upper bound        0
                    variables with upper bound only        0
 Total number of box constraints ..................        5
 Total number of other constraints ................        2
                               equality constraints        0
       inequality constraints with lower bound only        0
  inequality constraints with lower and upper bound        0
       inequality constraints with upper bound only        2
 
 Gradient (user)  5/5  = 100.000%
 Jacobian (user)  9/10 =  90.000%
 Hessian  (user)  6/15 =  40.000%
 
 NLP Method   Merit Function        QP Method     Interior-Point
 NLP MaxIter  500                   QP MaxIter    80
 LA solver    MA97 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   6]  0.0000000000E+00  0.0000000000E+00  1.7456379582E+00  Ufn  0.000E+00  1.414E+00  1.969E+00  4.000E-03
 [   1|   7] -6.2646691635E+00  0.0000000000E+00  2.2228527546E-12  Ufa  1.000E+00  1.414E+00  1.295E+00  4.000E-03
 [   2|  10] -6.2646691635E+00  0.0000000000E+00  2.7519238305E-12  Ufa  1.000E+00  1.414E+00  2.330E-11  4.000E-03
 Worhp: Search Direction Zero.
 [   2|   1] -6.2646691635E+00  0.0000000000E+00  2.7519238305E-12  Ufa  1.000E+00  1.414E+00  7.433E-17  4.000E-03
 
 Final values after iteration 2:
 Final objective value ............. -6.2646691635E+00
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  2.7519238305E-12
 Successful termination: Search direction zero, optimal solution found, maybe not to the requested accuracy.
time spent in eval_f: 2e-05 s. (3 calls, 0.00666667 ms. average)
time spent in eval_grad_f: 1.6e-05 s. (4 calls, 0.004 ms. average)
time spent in eval_g: 7e-06 s. (3 calls, 0.00233333 ms. average)
time spent in eval_jac_g: 8e-06 s. (4 calls, 0.002 ms. average)
time spent in eval_h: 2.6e-05 s. (3 calls, 0.00866667 ms. average)
time spent in main loop: 0.001161 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
general_convex: <class 'casadi.casadi_qpsolver_ooqp.OOQPSolver'>
general_convex: <class 'casadi.casadi_qpsolver_qpoases.QPOasesSolver'>
general_convex: <class 'casadi.casadi_qpsolver_cplex.CplexSolver'>
general_convex: <class 'casadi.casadi_sqic_interface.SQICSolver'>

         ==============================
               SQIC         (Jun 2013)
         ==============================
      Print level        1
      Summary level      1
      Print frequency    1
      Summary frequency  1
1

 Parameters
 ==========

 Files
 -----
 Solution file..........         0       Old basis file ........         0       Standard input.........         5
 Insert file............         0       New basis file ........         0       (Printer)..............         6
 Punch file.............         0       Backup basis file......         0       (Specs file)...........         0
 Load file..............         0       Dump file..............         0       Standard output........         6

 Frequencies
 -----------
 Print frequency........         1       Check frequency........        60       Save new basis map.....       100
 Summary frequency......         1       Factorization frequency        50       Expand frequency.......     10000

 LP/QP Parameters
 ----------------
 Minimize...............                 QPsolver genQP.........                 Cold start.............
 Scale tolerance........     0.900       Feasibility tolerance..  1.00E-06       Iteration limit........     10000
 Scale option...........         2       Optimality tolerance...  1.00E-06       Print level............         1
 Crash tolerance........     0.100       Pivot tolerance........  1.49E-08       Partial price..........         1
 Crash option...........         3       Elastic weight.........  1.00E+00       Prtl price section ( A)         5
 Elastic mode...........         1       Elastic objective......         1       Prtl price section (-I)         3

 QP objective
 ------------
 Objective variables....         5       Hessian columns........         5       Superbasics limit......      2000
 Nonlin Objective vars..         5       Unbounded step size....  1.00E+20
 Linear Objective vars..         0

 Miscellaneous
 -------------
 LU factor tolerance....      3.99       Integer precision..(ip)         4       Debug level............         0
 LU update tolerance....      3.99       Real    precision..(rp)         8       System information.....        No
 LU partial  pivoting...                 Machine precision (eps)  2.22E-16       Sticky parameters......        No
 LU singularity tol.....  3.25E-11                                               Timing level...........         3

 icQP parameters
 ---------------

 icQP mode..............     genQP       Allow switching........       Yes       LU factorization.......     LUSOL
 Inertia check itns.....   1000000       Debug level............         0       Restart iterations.....        20
 Block matrix...........  1.00E+16       Schur complement.......  1.00E+10       Iterative refinement...  1.00E+10
 Linear ind tolerance...  5.00E-09


 Matrix and scaling statistics
 -----------------------------
     Constraint matrix       1.41E+00   Hessian matrix          1.00E+00

     Ascale = [Sc Sr], A <--inv(Sr)*A* Sc

     Scaling option                 2   Max scaling iterations        10   Scaling tol limit       9.00E-01
     No. scaling iterations         2   Scaling tolerance       5.92E-01
     Max Sr value            2.45E+00   Min Sr value            9.37E-01
     Max Sc value            1.57E+00   Min Sc value            4.08E-01


 Problem name         QP
 Total constraints           3     Total variables          5

     Itn      rcj     +NB     -BS     SB      Step       pHp       Objective   nInf     sInf     nS  nonOpt    rgNorm   condHz
       0                                                                                          0
       1                                   1.0E+00                                                0       2                     o
       2 -2.4E+00      2L      7U          2.4E+00   1.7E-01 -5.50000000E+00                      0       1   5.6E-17           s
       3 -1.2E+00      1L                  1.2E+00   1.0E+00 -6.26466916E+00                      1           2.2E-16  1.0E+00  o
1

 SQIC   EXIT   0 -- finished successfully
 SQIC   INFO   1 -- optimality conditions satisfied

 Problem name                 QP

 No. of iterations                   3   No. of Hessian products             0
 Objective value     -6.2646691635E+00   Quadratic objective  1.2209737828E+00
                                         Objective row       -7.4856429463E+00
 No. of nonbasic vars                4   No. of superbasic vars              1
 No. of degenerate steps             0   Percentage                       0.00
 No. of LU factorizes                1
 No. of block factorizes             0   No. of artificial constr            0
 No. of optimal steps                1   No. of swaps                        1
 No. of removes                      0   No. of opposite bounds              0
 Max x                       2 9.6E-01   Max pi                      2 2.5E+00
 Max Primal infeas           0 0.0E+00   Max Dual infeas             2 7.8E-16
1

 Name                                    Objective Value     -6.2646691635E+00

 Status         Optimal Soln             Iteration      3    Superbasics     1

 Objective               (Min)
 RHS
 Ranges
 Bounds

 Section 1 - Rows

  Number  ...Row.. State  ...Activity...  Slack Activity  ..Lower Limit.  ..Upper Limit.  .Dual Activity    ..i

       6  r      1    BS         0.87391        -1.12609           None          2.00000          .           1
       7  r      2    UL         2.00000          .                None          2.00000        -2.52185      2
       8  r      3    BS        -7.48564        -7.48564           None            None         -1.0          3
1

 Section 2 - Columns

  Number  .Column. State  ...Activity...  .Obj Gradient.  ..Lower Limit.  ..Upper Limit.  Reduced Gradnt    m+j

       1  x      1   SBS         0.87391        -0.25218          .                None         -0.00000      4
       2  x      2    BS         0.95630        -5.04370          .                None          0.00000      5
       3  x      3    LL          .              1.09563          .                None          0.33908      6
       4  x      4    LL          .               .               .                None         10.08739      7
       5  x      5    LL          .               .               .                None          0.25218      8

 Time for MPS input                             0.00 seconds
 Time for solving problem                       0.00 seconds
 Time for solution output                       0.00 seconds
 Time for constraint functions                  0.00 seconds
 Time for objective function                    0.00 seconds
 Time for SQIC subspace min                     0.00 seconds
 Time for SQIC factors                          0.00 seconds
 Time for total time                            0.00 seconds
general_convex: <class 'casadi.casadi_qpsolver_qcqp.QCQPQPSolver'>
Iter   PP Objective      DD Objective    PInfeas   DInfeas     Nu     StepLength   Pnrm
---------------------------------------------------------------------------------------
0     1.00000000e+10   -2.47487373e-09   2.0e+00   2.5e-14   2.5e-09  0.00  0.00   0.00 
1     1.00000000e+10   -1.00000000e+23   2.0e+00   1.0e+18   1.0e+23  0.97  1.00   1.23 
2     1.40000000e+24   -1.45704722e+23   1.7e+04   1.5e+18   6.1e+21  1.00  1.00   0.50 
3     8.52892562e+22   -7.01740554e+21   1.7e+04   7.0e+16   2.8e+20  1.00  1.00  15.63 
4     3.97376538e+21   -3.37971068e+20   1.7e+04   3.4e+15   1.4e+19  1.00  1.00  15.63 
5     1.91383799e+20   -1.62773040e+19   1.7e+04   1.6e+14   6.6e+17  1.00  1.00  15.63 
6     9.21739332e+18   -7.83944690e+17   1.7e+04   7.8e+12   3.2e+16  1.00  1.00  15.63 
7     4.43926498e+17   -3.77562082e+16   1.7e+04   3.8e+11   1.5e+15  1.00  1.00  15.63 
8     2.13803110e+16   -1.81840797e+15   1.7e+04   1.8e+10   7.4e+13  1.00  1.00  15.63 
9     1.02971489e+15   -8.75785582e+13   1.7e+04   8.8e+08   3.5e+12  1.00  1.00  15.63 
10    4.95944859e+13   -4.23381603e+12   1.7e+04   4.2e+07   1.7e+11  1.00  1.00  15.53 
11    2.41652423e+12   -4.95523722e+11   1.1e+04   5.0e+06   2.0e+10  1.00  1.00   6.90 
12    2.96804863e+11   -1.39643322e+11   3.2e+03   1.4e+06   5.1e+09  1.00  1.00  10.13 
13    9.04294771e+10   -1.82591282e+10   2.3e+03   1.8e+05   1.4e+09  1.00  1.00  13.51 
14    9.04294771e+10   -1.60402971e+10   2.3e+03   1.6e+05   1.3e+09  0.80  1.00   1.14 
15    2.51767994e+10   -5.05611377e+09   8.5e+02   5.0e+04   2.4e+08  1.00  1.00   8.12 
16    5.20590257e+09   -5.88371147e+08   2.1e+02   5.8e+03   6.1e+07  1.00  1.00  11.39 
17    1.29965169e+09   -2.00699833e+08   5.0e+01   1.9e+03   9.7e+06  1.00  1.00   8.45 
18    2.11892928e+08   -3.15100204e+07   8.5e+00   2.3e+02   2.5e+06  1.00  1.00  11.13 
19    4.86187312e+07   -1.22096368e+07   1.6e+00   4.6e+01   3.2e+05  1.00  1.00   7.94 
20    4.86187312e+07   -1.45883841e+07   1.6e+00   8.5e+01   7.5e+05  0.33  1.00   0.82 
21    1.15246400e+07   -3.68092104e+06   1.4e-01   1.8e+01   1.5e+05  1.00  1.00   4.85 
22    2.37245670e+06   -1.00445474e+06   3.4e-03   4.5e+00   3.6e+04  1.00  1.00  14.54 
23    6.38007244e+05   -3.45838718e+05   7.6e-05   1.7e+00   9.8e+03  1.00  1.00  14.11 
24    6.38007244e+05   -1.38447874e+05   7.6e-05   7.6e-02   5.3e+03  0.92  1.00   3.36 
25    6.38007244e+05   -1.39333802e+05   7.6e-05   1.7e-01   1.0e+04  0.50  1.00   0.76 
26    6.38007244e+05   -1.25683327e+05   7.6e-05   2.3e-01   9.3e+03  0.92  1.00   0.69 
27    2.11242677e+05   -7.48040485e+04   1.7e-05   8.4e-02   6.8e+03  1.00  1.00   0.83 
28    1.66364099e+05   -3.89479125e+04   8.8e-06   4.7e-02   3.2e+03  1.00  1.00   1.15 
29    7.92518397e+04   -1.49718467e+04   1.9e-06   1.1e-02   9.8e+02  1.00  1.00   2.62 
30    7.92518397e+04   -1.03171675e+04   1.9e-06   1.1e-02   9.7e+02  0.89  1.00   0.67 
31    2.46222263e+04   -3.71244946e+03   1.7e-03   2.5e-03   2.6e+02  1.00  1.00   2.56 
32    2.46222263e+04   -2.61459186e+03   1.7e-03   2.6e-03   2.5e+02  0.93  1.00   0.67 
33    6.32441201e+03   -1.06476069e+03   6.6e-05   8.1e-04   8.2e+01  1.00  1.00   1.80 
34    2.02837650e+03   -4.99872053e+02   3.1e-06   4.7e-04   5.7e+01  1.00  1.00   0.88 
35    1.48244020e+03   -2.48191408e+02   2.1e-05   2.4e-04   2.4e+01  1.00  1.00   1.04 
36    6.34136925e+02   -1.04033688e+02   5.8e-08   1.1e-04   1.0e+01  1.00  1.00   1.56 
37    2.75179543e+02   -4.77382143e+01   3.2e-07   6.2e-05   6.2e+00  1.00  1.00   1.00 
38    1.78939983e+02   -1.72069504e+01   4.4e-09   3.1e-05   2.7e+00  1.00  1.00   1.45 
39    8.44250675e+01   -4.16805781e+00   1.1e-08   1.5e-05   1.4e+00  1.00  1.00   1.20 
40    4.82336621e+01    2.72790131e+00   5.2e-10   4.7e-06   3.8e-01  1.00  1.00   3.73 
41    1.74479637e+01    5.09559521e+00   1.4e-09   1.8e-06   7.9e-02  1.00  1.00  10.07 
42    8.61456929e+00    5.91921981e+00   1.3e-09   4.7e-08   2.7e-02  1.00  1.00  11.03 
43    7.08174850e+00    6.12440062e+00   3.5e-09   4.8e-08   8.1e-03  1.00  0.05  21.68 
44    7.08174850e+00    6.21053208e+00   3.5e-09   7.2e-08   1.5e-02  0.62  0.75   2.27 
45    6.71513229e+00    6.24803077e+00   4.0e-10   4.9e-08   3.6e-03  1.00  0.33   4.87 
46    6.37313487e+00    6.25862668e+00   2.3e-11   2.4e-09   8.7e-04  1.00  0.21   6.78 
47    6.29073701e+00    6.26318478e+00   5.6e-11   2.4e-09   2.2e-04  1.00  0.16  10.25 
48    6.27134807e+00    6.26417551e+00   4.0e-13   1.3e-09   5.7e-05  1.00  0.14  10.22 
49    6.26637575e+00    6.26452208e+00   8.1e-13   6.6e-11   1.5e-05  1.00  0.12  12.48 
50    6.26512755e+00    6.26462125e+00   5.1e-13   6.2e-11   4.2e-06  1.00  0.12  13.22 
51    6.26479530e+00    6.26465870e+00   3.3e-14   3.3e-11   1.2e-06  1.00  0.11  15.40 
52    6.26470542e+00    6.26466601e+00   1.9e-14   1.6e-12   3.2e-07  1.00  0.10  13.76 
53    6.26467890e+00    6.26466806e+00   8.0e-15   1.5e-12   8.9e-08  1.00  0.10  14.19 
54    6.26467185e+00    6.26466887e+00   9.1e-16   7.8e-13   2.6e-08  1.00  0.10  16.26 
55    6.26466995e+00    6.26466909e+00   4.4e-16   3.9e-14   7.5e-09  1.00  0.10  16.01 
56    6.26466939e+00    6.26466913e+00   1.8e-16   3.6e-14   2.1e-09  1.00  0.10  14.02 
57    6.26466923e+00    6.26466916e+00   2.2e-17   1.9e-14   6.3e-10  1.00  0.10  17.54 
58    6.26466918e+00    6.26466916e+00   1.0e-17   9.3e-16   1.7e-10  1.00  0.10  13.41 
59    6.26466917e+00    6.26466916e+00   3.7e-18   8.5e-16   5.2e-11  1.00  0.10  17.33 
60    6.26466917e+00    6.26466916e+00   5.1e-19   4.4e-16   1.4e-11  1.00  0.10  14.88 
61    6.26466916e+00    6.26466916e+00   2.4e-19   2.2e-17   3.9e-12  1.00  0.09  14.65 
Non convex dense QP with solvers: [<class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>, <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>, <class 'casadi.casadi_qpsolver_ooqp.OOQPSolver'>, <class 'casadi.casadi_qpsolver_qpoases.QPOasesSolver'>, <class 'casadi.casadi_qpsolver_cplex.CplexSolver'>, <class 'casadi.casadi_sqic_interface.SQICSolver'>, <class 'casadi.casadi_qpsolver_qcqp.QCQPQPSolver'>]
general_nonconvex: <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>
general_nonconvex: <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>
general_nonconvex: <class 'casadi.casadi_qpsolver_ooqp.OOQPSolver'>
general_nonconvex: <class 'casadi.casadi_qpsolver_qpoases.QPOasesSolver'>
general_nonconvex: <class 'casadi.casadi_qpsolver_cplex.CplexSolver'>
general_nonconvex: <class 'casadi.casadi_sqic_interface.SQICSolver'>
general_nonconvex: <class 'casadi.casadi_qpsolver_qcqp.QCQPQPSolver'>
This is Ipopt version 3.11.4, running with linear solver ma57.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        6
Number of nonzeros in Lagrangian Hessian.............:        0

Total number of variables............................:        2
                     variables with only lower bounds:        1
                variables with lower and upper bounds:        0
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        1
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        2

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  9.9999900e-03 1.99e+00 6.25e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  3.9129225e+00 0.00e+00 5.52e+00  -1.0 1.87e+00    -  1.52e-01 1.00e+00h  1
   2  3.5773393e+00 0.00e+00 3.99e-01  -1.0 1.16e+00    -  6.93e-01 1.00e+00f  1
   3  2.7499039e+00 0.00e+00 4.49e-01  -1.7 2.20e+00    -  4.55e-01 9.69e-01f  1
   4  2.5148659e+00 0.00e+00 1.73e-01  -1.7 1.19e+00    -  1.00e+00 6.24e-01f  1
   5  2.5055966e+00 0.00e+00 2.83e-08  -2.5 6.40e-03    -  1.00e+00 1.00e+00f  1
   6  2.5003070e+00 0.00e+00 1.50e-09  -3.8 7.09e-03    -  1.00e+00 1.00e+00f  1
   7  2.5000037e+00 0.00e+00 1.84e-11  -5.7 4.21e-04    -  1.00e+00 1.00e+00f  1
   8  2.5000000e+00 0.00e+00 2.51e-14  -8.6 4.99e-06    -  1.00e+00 1.00e+00f  1
Reallocating memory for MA57: lfact (101)
   9  2.5000000e+00 0.00e+00 2.22e-16 -12.9 6.69e-09    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 9

                                   (scaled)                 (unscaled)
Objective...............:   2.4999999650002507e+00    2.4999999650002507e+00
Dual infeasibility......:   2.2204460492503131e-16    2.2204460492503131e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2556622408510089e-13    1.2556622408510089e-13
Overall NLP error.......:   1.2556622408510089e-13    1.2556622408510089e-13


Number of objective function evaluations             = 10
Number of objective gradient evaluations             = 10
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 10
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 3e-05 s. (10 calls, 0.003 ms. average)
time spent in eval_grad_f: 4.1e-05 s. (11 calls, 0.00372727 ms. average)
time spent in eval_g: 5.5e-05 s. (10 calls, 0.0055 ms. average)
time spent in eval_jac_g: 6e-06 s. (3 calls, 0.002 ms. average)
time spent in eval_h: 4e-06 s. (2 calls, 0.002 ms. average)
time spent in main loop: 0.003306 s.
time spent in callback function: 0 s.
time spent in callback preparation: 2.9e-05 s.
 
 -------------------------------------------------------
       This is WORHP 1.6-1, the ESA NLP-solver.
   Usage of WORHP is subject to terms and conditions.
     Visit http://www.worhp.de for more information.
 -------------------------------------------------------
 
 Total number of variables ........................        2
                    variables with lower bound only        1
               variables with lower and upper bound        0
                    variables with upper bound only        0
 Total number of box constraints ..................        1
 Total number of other constraints ................        3
                               equality constraints        0
       inequality constraints with lower bound only        1
  inequality constraints with lower and upper bound        0
       inequality constraints with upper bound only        2
 
 Gradient (user)  2/2 = 100.000%
 Jacobian (user)  6/6 = 100.000%
 Hessian  (user)  2/3 =  66.667%
 
 NLP Method   Merit Function        QP Method     Interior-Point
 NLP MaxIter  500                   QP MaxIter    80
 LA solver    MA97 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   7]  0.0000000000E+00  2.0000000000E+00  5.0000364056E-01  Uin  0.000E+00  1.732E+00  6.795E-01  0.000E+00
 [   1|  15]  9.0186913388E-01  1.0654205787E+00  1.5061951142E+00  Uin  1.000E+00  1.028E+01  9.678E-01  4.000E-03
 [   2|   4]  2.0649434099E+00  2.9003772623E-01  2.0912274347E-01  Uin  1.000E+00  5.641E+00  5.483E-01  4.000E-03
 [   3|   1]  2.4682130454E+00  2.1191303239E-02  1.2352412428E-02  Uin  1.000E+00  5.106E+00  1.901E-01  4.000E-03
 [   4|   2]  2.4998314973E+00  1.1233513070E-04  6.3655060881E-05  Uaa  1.000E+00  1.200E+01  1.491E-02  4.000E-03
 [   5|   1]  2.5000000054E+00  0.0000000000E+00  2.0367316178E-09  Ufa  1.000E+00  1.199E+01  7.944E-05  4.000E-03
 [   6|   1]  2.5000000102E+00  0.0000000000E+00  4.0834008011E-09  Ufa  1.000E+00n 1.198E+01  2.285E-09  4.000E-03
 Worhp: Search Direction Small.
 [   6|   1]  2.5000000102E+00  0.0000000000E+00  4.0834008016E-09  Ufa  1.000E+00  1.198E+01  3.023E-14  4.000E-03
 
 Final values after iteration 6:
 Final objective value .............  2.5000000102E+00
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  4.0834008016E-09
 Successful termination: Search direction small, optimal solution found, maybe not to the requested accuracy.
time spent in eval_f: 0.000124 s. (48 calls, 0.00258333 ms. average)
time spent in eval_grad_f: 2.5e-05 s. (8 calls, 0.003125 ms. average)
time spent in eval_g: 8e-05 s. (49 calls, 0.00163265 ms. average)
time spent in eval_jac_g: 1.5e-05 s. (8 calls, 0.001875 ms. average)
time spent in eval_h: 3.4e-05 s. (7 calls, 0.00485714 ms. average)
time spent in main loop: 0.002482 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.

         ==============================
               SQIC         (Jun 2013)
         ==============================
      Print level        1
      Summary level      1
      Print frequency    1
      Summary frequency  1
1

 Parameters
 ==========

 Files
 -----
 Solution file..........         0       Old basis file ........         0       Standard input.........         5
 Insert file............         0       New basis file ........         0       (Printer)..............         6
 Punch file.............         0       Backup basis file......         0       (Specs file)...........         0
 Load file..............         0       Dump file..............         0       Standard output........         6

 Frequencies
 -----------
 Print frequency........         1       Check frequency........        60       Save new basis map.....       100
 Summary frequency......         1       Factorization frequency        50       Expand frequency.......     10000

 LP/QP Parameters
 ----------------
 Minimize...............                 QPsolver genQP.........                 Cold start.............
 Scale tolerance........     0.900       Feasibility tolerance..  1.00E-06       Iteration limit........     10000
 Scale option...........         2       Optimality tolerance...  1.00E-06       Print level............         1
 Crash tolerance........     0.100       Pivot tolerance........  1.49E-08       Partial price..........         1
 Crash option...........         3       Elastic weight.........  1.00E+00       Prtl price section ( A)         2
 Elastic mode...........         1       Elastic objective......         1       Prtl price section (-I)         4

 QP objective
 ------------
 Objective variables....         2       Hessian columns........         2       Superbasics limit......      2000
 Nonlin Objective vars..         2       Unbounded step size....  1.00E+20
 Linear Objective vars..         0

 Miscellaneous
 -------------
 LU factor tolerance....      3.99       Integer precision..(ip)         4       Debug level............         0
 LU update tolerance....      3.99       Real    precision..(rp)         8       System information.....        No
 LU partial  pivoting...                 Machine precision (eps)  2.22E-16       Sticky parameters......        No
 LU singularity tol.....  3.25E-11                                               Timing level...........         3

 icQP parameters
 ---------------

 icQP mode..............     genQP       Allow switching........       Yes       LU factorization.......     LUSOL
 Inertia check itns.....   1000000       Debug level............         0       Restart iterations.....        20
 Block matrix...........  1.00E+16       Schur complement.......  1.00E+10       Iterative refinement...  1.00E+10
 Linear ind tolerance...  5.00E-09


 Matrix and scaling statistics
 -----------------------------
     Constraint matrix       3.18E+00   Hessian matrix          1.00E+00

     Ascale = [Sc Sr], A <--inv(Sr)*A* Sc

     Scaling option                 2   Max scaling iterations        10   Scaling tol limit       9.00E-01
     No. scaling iterations         2   Scaling tolerance       2.93E-01
     Max Sr value            1.41E+00   Min Sr value            8.41E-01
     Max Sc value            7.07E-01   Min Sc value            7.07E-01


 Problem name         QP
 Total constraints           4     Total variables          2

     Itn      rcj     +NB     -BS     SB      Step       pHp       Objective   nInf     sInf     nS  nonOpt    rgNorm   condHz
       0                                                      4.00000000E+00                      0
       1                                   1.0E+00            4.00000000E+00                      0       1                     o
       2 -7.1E-01      2L      3U          2.1E+00            2.50000000E+00                      0           1.1E-16           s
1

 SQIC   EXIT   0 -- finished successfully
 SQIC   INFO   1 -- optimality conditions satisfied

 Problem name                 QP

 No. of iterations                   2   No. of Hessian products             0
 Objective value      2.5000000000E+00   Quadratic objective  0.0000000000E+00
                                         Objective row        2.5000000000E+00
 No. of nonbasic vars                2   No. of superbasic vars              0
 No. of degenerate steps             0   Percentage                       0.00
 No. of LU factorizes                1
 No. of block factorizes             0   No. of artificial constr            0
 No. of optimal steps                0   No. of swaps                        1
 No. of removes                      0   No. of opposite bounds              0
 Max x                       2 1.5E+00   Max pi                      2 1.5E+00
 Max Primal infeas           0 0.0E+00   Max Dual infeas             0 0.0E+00
1

 Name                                    Objective Value      2.5000000000E+00

 Status         Optimal Soln             Iteration      2    Superbasics     0

 Objective               (Min)
 RHS
 Ranges
 Bounds

 Section 1 - Rows

  Number  ...Row.. State  ...Activity...  Slack Activity  ..Lower Limit.  ..Upper Limit.  .Dual Activity    ..i

       3  r      1    UL         1.00000          .                None          1.00000        -0.50000      1
       4  r      2    LL         2.00000          .              2.00000           None          1.50000      2
       5  r      3    BS        -2.50000        -6.50000           None          4.00000          .           3
       6  r      4    BS         2.50000         2.50000           None            None         -1.0          4
1

 Section 2 - Columns

  Number  .Column. State  ...Activity...  .Obj Gradient.  ..Lower Limit.  ..Upper Limit.  Reduced Gradnt    m+j

       1  x      1    BS         0.50000         2.00000           None            None           .           5
       2  x      2    BS         1.50000         1.0              .                None           .           6

 Time for MPS input                             0.00 seconds
 Time for solving problem                       0.00 seconds
 Time for solution output                       0.00 seconds
 Time for constraint functions                  0.00 seconds
 Time for objective function                    0.00 seconds
 Time for SQIC subspace min                     0.00 seconds
 Time for SQIC factors                          0.00 seconds
 Time for total time                            0.00 seconds

         ==============================
               SQIC         (Jun 2013)
         ==============================
      Print level        1
      Summary level      1
      Print frequency    1
      Summary frequency  1
1

 Parameters
 ==========

 Files
 -----
 Solution file..........         0       Old basis file ........         0       Standard input.........         5
 Insert file............         0       New basis file ........         0       (Printer)..............         6
 Punch file.............         0       Backup basis file......         0       (Specs file)...........         0
 Load file..............         0       Dump file..............         0       Standard output........         6

 Frequencies
 -----------
 Print frequency........         1       Check frequency........        60       Save new basis map.....       100
 Summary frequency......         1       Factorization frequency        50       Expand frequency.......     10000

 LP/QP Parameters
 ----------------
 Minimize...............                 QPsolver genQP.........                 Cold start.............
 Scale tolerance........     0.900       Feasibility tolerance..  1.00E-06       Iteration limit........     10000
 Scale option...........         2       Optimality tolerance...  1.00E-06       Print level............         1
 Crash tolerance........     0.100       Pivot tolerance........  1.49E-08       Partial price..........         1
 Crash option...........         3       Elastic weight.........  1.00E+00       Prtl price section ( A)         2
 Elastic mode...........         1       Elastic objective......         1       Prtl price section (-I)         4

 QP objective
 ------------
 Objective variables....         2       Hessian columns........         2       Superbasics limit......      2000
 Nonlin Objective vars..         2       Unbounded step size....  1.00E+20
 Linear Objective vars..         0

 Miscellaneous
 -------------
 LU factor tolerance....      3.99       Integer precision..(ip)         4       Debug level............         0
 LU update tolerance....      3.99       Real    precision..(rp)         8       System information.....        No
 LU partial  pivoting...                 Machine precision (eps)  2.22E-16       Sticky parameters......        No
 LU singularity tol.....  3.25E-11                                               Timing level...........         3

 icQP parameters
 ---------------

 icQP mode..............     genQP       Allow switching........       Yes       LU factorization.......     LUSOL
 Inertia check itns.....   1000000       Debug level............         0       Restart iterations.....        20
 Block matrix...........  1.00E+16       Schur complement.......  1.00E+10       Iterative refinement...  1.00E+10
 Linear ind tolerance...  5.00E-09


 Matrix and scaling statistics
 -----------------------------
     Constraint matrix       3.18E+00   Hessian matrix          1.00E+00

     Ascale = [Sc Sr], A <--inv(Sr)*A* Sc

     Scaling option                 2   Max scaling iterations        10   Scaling tol limit       9.00E-01
     No. scaling iterations         2   Scaling tolerance       2.93E-01
     Max Sr value            1.41E+00   Min Sr value            8.41E-01
     Max Sc value            7.07E-01   Min Sc value            7.07E-01


 Problem name         QP
 Total constraints           4     Total variables          2

     Itn      rcj     +NB     -BS     SB      Step       pHp       Objective   nInf     sInf     nS  nonOpt    rgNorm   condHz
       0                                                      7.00000000E+00                      0
       1                                   1.0E+00            7.00000000E+00                      0                             o
1

 SQIC   EXIT   0 -- finished successfully
 SQIC   INFO   1 -- optimality conditions satisfied

 Problem name                 QP

 No. of iterations                   1   No. of Hessian products             0
 Objective value      7.0000000000E+00   Quadratic objective  0.0000000000E+00
                                         Objective row        7.0000000000E+00
 No. of nonbasic vars                2   No. of superbasic vars              0
 No. of degenerate steps             0   Percentage                       0.00
 No. of LU factorizes                1
 No. of block factorizes             0   No. of artificial constr            0
 No. of optimal steps                0   No. of swaps                        0
 No. of removes                      0   No. of opposite bounds              0
 Max x                       2 3.0E+00   Max pi                      1 2.0E+00
 Max Primal infeas           0 0.0E+00   Max Dual infeas             0 0.0E+00
1

 Name                                    Objective Value      7.0000000000E+00

 Status         Optimal Soln             Iteration      1    Superbasics     0

 Objective               (Min)
 RHS
 Ranges
 Bounds

 Section 1 - Rows

  Number  ...Row.. State  ...Activity...  Slack Activity  ..Lower Limit.  ..Upper Limit.  .Dual Activity    ..i

       3  r      1    UL         1.00000          .                None          1.00000        -2.00000      1
       4  r      2    BS         5.00000         3.00000         2.00000           None           .           2
       5  r      3    BS        -4.00000        -8.00000           None          4.00000          .           3
       6  r      4    BS         7.00000         7.00000           None            None         -1.0          4
1

 Section 2 - Columns

  Number  .Column. State  ...Activity...  .Obj Gradient.  ..Lower Limit.  ..Upper Limit.  Reduced Gradnt    m+j

       1  x      1    BS         2.00000         2.00000           None            None           .           5
       2  x      2    EQ         3.00000         1.0             3.00000         3.00000         3.00000      6

 Time for MPS input                             0.00 seconds
 Time for solving problem                       0.00 seconds
 Time for solution output                       0.00 seconds
 Time for constraint functions                  0.00 seconds
 Time for objective function                    0.00 seconds
 Time for SQIC subspace min                     0.00 seconds
 Time for SQIC factors                          0.00 seconds
 Time for total time                            0.00 seconds
No A present
no A: <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>
This is Ipopt version 3.11.4, running with linear solver ma57.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 6.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.0339084e+01 0.00e+00 4.95e-01  -1.0 6.34e+00    -  6.10e-01 1.00e+00f  1
   2 -3.3537058e+01 0.00e+00 1.72e-15  -1.0 2.33e+00    -  1.00e+00 1.00e+00f  1
   3 -3.3899075e+01 0.00e+00 2.07e-15  -1.7 6.97e-01    -  1.00e+00 1.00e+00f  1
   4 -3.3975918e+01 0.00e+00 1.56e-15  -2.5 3.23e-01    -  1.00e+00 1.00e+00f  1
   5 -3.3993309e+01 0.00e+00 9.16e-16  -2.5 1.47e-01    -  1.00e+00 1.00e+00f  1
   6 -3.3998299e+01 0.00e+00 2.50e-16  -3.8 8.11e-02    -  1.00e+00 1.00e+00f  1
   7 -3.3999536e+01 0.00e+00 8.72e-16  -3.8 3.94e-02    -  1.00e+00 1.00e+00f  1
   8 -3.3999884e+01 0.00e+00 9.64e-16  -5.7 2.15e-02    -  1.00e+00 1.00e+00f  1
   9 -3.3999970e+01 0.00e+00 7.13e-16  -5.7 1.07e-02    -  1.00e+00 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -3.3999992e+01 0.00e+00 4.16e-16  -5.7 5.26e-03    -  1.00e+00 1.00e+00f  1
  11 -3.3999998e+01 0.00e+00 7.68e-16  -8.6 2.80e-03    -  1.00e+00 1.00e+00f  1
  12 -3.4000000e+01 0.00e+00 2.16e-15  -8.6 1.40e-03    -  1.00e+00 1.00e+00f  1
  13 -3.4000000e+01 0.00e+00 9.55e-16  -8.6 6.99e-04    -  1.00e+00 1.00e+00f  1
  14 -3.4000000e+01 0.00e+00 6.79e-16  -8.6 3.48e-04    -  1.00e+00 1.00e+00f  1
  15 -3.4000000e+01 0.00e+00 8.02e-17  -8.6 1.70e-04    -  1.00e+00 1.00e+00f  1
  16 -3.4000000e+01 0.00e+00 6.34e-16 -12.9 9.23e-05    -  1.00e+00 1.00e+00f  1
  17 -3.4000000e+01 0.00e+00 1.57e-15 -12.9 4.61e-05    -  1.00e+00 1.00e+00f  1
  18 -3.4000000e+01 0.00e+00 1.09e-15 -12.9 2.31e-05    -  1.00e+00 1.00e+00f  1
  19 -3.4000000e+01 0.00e+00 7.05e-16 -12.9 1.15e-05    -  1.00e+00 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  20 -3.4000000e+01 0.00e+00 4.71e-16 -12.9 5.76e-06    -  1.00e+00 1.00e+00f  1
  21 -3.4000000e+01 0.00e+00 2.46e-15 -12.9 2.87e-06    -  1.00e+00 1.00e+00f  1
  22 -3.4000000e+01 0.00e+00 1.98e-15 -12.9 1.41e-06    -  1.00e+00 1.00e+00f  1
  23 -3.4000000e+01 0.00e+00 1.32e-15 -13.0 6.89e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 23

                                   (scaled)                 (unscaled)
Objective...............:  -3.3999999999999858e+01   -3.3999999999999858e+01
Dual infeasibility......:   1.3241819419873700e-15    1.3241819419873700e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   3.2797549756967466e-13    3.2797549756967466e-13
Overall NLP error.......:   3.2797549756967466e-13    3.2797549756967466e-13


Number of objective function evaluations             = 24
Number of objective gradient evaluations             = 24
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.008
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.000159 s. (24 calls, 0.006625 ms. average)
time spent in eval_grad_f: 0.000109 s. (25 calls, 0.00436 ms. average)
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 6e-06 s. (2 calls, 0.003 ms. average)
time spent in main loop: 0.00786 s.
time spent in callback function: 0 s.
time spent in callback preparation: 7.9e-05 s.
no A: <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>
 
 -------------------------------------------------------
       This is WORHP 1.6-1, the ESA NLP-solver.
   Usage of WORHP is subject to terms and conditions.
     Visit http://www.worhp.de for more information.
 -------------------------------------------------------
 
 Total number of variables ........................        2
                    variables with lower bound only        0
               variables with lower and upper bound        2
                    variables with upper bound only        0
 Total number of box constraints ..................        4
 Total number of other constraints ................        0
                               equality constraints        0
       inequality constraints with lower bound only        0
  inequality constraints with lower and upper bound        0
       inequality constraints with upper bound only        0
 
 Gradient (user)  2/2 = 100.000%
 Hessian  (user)  3/3 = 100.000%
 
 NLP Method   Merit Function        QP Method     Interior-Point
 NLP MaxIter  500                   QP MaxIter    80
 LA solver    MA97 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   0]  0.0000000000E+00  0.0000000000E+00  6.0000000000E+00  Ufn  0.000E+00  0.000E+00  0.000E+00  0.000E+00
 [   1|   6] -3.0098592248E+01  0.0000000000E+00  2.7029981990E-01  Ufn  1.000E+00  0.000E+00  8.327E+00  0.000E+00
 [   2|  10] -3.3955559205E+01  0.0000000000E+00  1.5269154259E-02  Ufn  1.000E+00  0.000E+00  4.029E+00  0.000E+00
 [   3|   1] -3.3999991374E+01  0.0000000000E+00  2.5865077264E-05  Ufa  1.000E+00  0.000E+00  4.756E-01  0.000E+00
 [   4|   1] -3.4000000000E+01  0.0000000000E+00  7.2032412517E-11  Ufa  1.000E+00  0.000E+00  6.711E-03  0.000E+00
 [   5|   1] -3.4000000000E+01  0.0000000000E+00  8.7735693247E-13  Ufo  1.000E+00  0.000E+00  1.340E-06  0.000E+00
 
 Final values after iteration 5:
 Final objective value ............. -3.4000000000E+01
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  8.7735693247E-13
 Successful termination: Optimal Solution Found.
time spent in eval_f: 3.4e-05 s. (6 calls, 0.00566667 ms. average)
time spent in eval_grad_f: 1.6e-05 s. (6 calls, 0.00266667 ms. average)
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 2.7e-05 s. (5 calls, 0.0054 ms. average)
time spent in main loop: 0.001037 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
no A: <class 'casadi.casadi_qpsolver_ooqp.OOQPSolver'>
no A: <class 'casadi.casadi_qpsolver_qpoases.QPOasesSolver'>
no A: <class 'casadi.casadi_sqic_interface.SQICSolver'>

         ==============================
               SQIC         (Jun 2013)
         ==============================
      Print level        1
      Summary level      1
      Print frequency    1
      Summary frequency  1
1

 Parameters
 ==========

 Files
 -----
 Solution file..........         0       Old basis file ........         0       Standard input.........         5
 Insert file............         0       New basis file ........         0       (Printer)..............         6
 Punch file.............         0       Backup basis file......         0       (Specs file)...........         0
 Load file..............         0       Dump file..............         0       Standard output........         6

 Frequencies
 -----------
 Print frequency........         1       Check frequency........        60       Save new basis map.....       100
 Summary frequency......         1       Factorization frequency        50       Expand frequency.......     10000

 LP/QP Parameters
 ----------------
 Minimize...............                 QPsolver genQP.........                 Cold start.............
 Scale tolerance........     0.900       Feasibility tolerance..  1.00E-06       Iteration limit........     10000
 Scale option...........         2       Optimality tolerance...  1.00E-06       Print level............         1
 Crash tolerance........     0.100       Pivot tolerance........  1.49E-08       Partial price..........         1
 Crash option...........         3       Elastic weight.........  1.00E+00       Prtl price section ( A)         2
 Elastic mode...........         1       Elastic objective......         1       Prtl price section (-I)         1

 QP objective
 ------------
 Objective variables....         2       Hessian columns........         2       Superbasics limit......      2000
 Nonlin Objective vars..         2       Unbounded step size....  1.00E+20
 Linear Objective vars..         0

 Miscellaneous
 -------------
 LU factor tolerance....      3.99       Integer precision..(ip)         4       Debug level............         0
 LU update tolerance....      3.99       Real    precision..(rp)         8       System information.....        No
 LU partial  pivoting...                 Machine precision (eps)  2.22E-16       Sticky parameters......        No
 LU singularity tol.....  3.25E-11                                               Timing level...........         3

 icQP parameters
 ---------------

 icQP mode..............     genQP       Allow switching........       Yes       LU factorization.......     LUSOL
 Inertia check itns.....   1000000       Debug level............         0       Restart iterations.....        20
 Block matrix...........  1.00E+16       Schur complement.......  1.00E+10       Iterative refinement...  1.00E+10
 Linear ind tolerance...  5.00E-09


 Matrix and scaling statistics
 -----------------------------
     Constraint matrix       1.00E+00   Hessian matrix          1.25E+00

     Ascale = [Sc Sr], A <--inv(Sr)*A* Sc

     Scaling option                 2   Max scaling iterations        10   Scaling tol limit       9.00E-01
     No. scaling iterations         2   Scaling tolerance       4.23E-01
     Max Sr value            2.45E+00   Min Sr value            2.45E+00
     Max Sc value            9.31E-01   Min Sc value            4.08E-01


 Problem name         QP
 Total constraints           1     Total variables          2

     Itn      rcj     +NB     -BS     SB      Step       pHp       Objective   nInf     sInf     nS  nonOpt    rgNorm   condHz
       0                                                                                          2                    5.2E+00
       1                       1U          1.0E+00   6.8E+01 -3.40000000E+01                      1                    3.0E+00  b
       2                                   1.0E+00           -3.40000000E+01                      1           8.9E-16  3.0E+00  o
1

 SQIC   EXIT   0 -- finished successfully
 SQIC   INFO   1 -- optimality conditions satisfied

 Problem name                 QP

 No. of iterations                   2   No. of Hessian products             0
 Objective value     -3.4000000000E+01   Quadratic objective  3.4000000000E+01
                                         Objective row       -6.8000000000E+01
 No. of nonbasic vars                1   No. of superbasic vars              1
 No. of degenerate steps             0   Percentage                       0.00
 No. of LU factorizes                1
 No. of block factorizes             0   No. of artificial constr            0
 No. of optimal steps                0   No. of swaps                        0
 No. of removes                      0   No. of opposite bounds              0
 Max x                       1 1.0E+01   Max pi                      1 1.0E+00
 Max Primal infeas           0 0.0E+00   Max Dual infeas             2 8.9E-16
1

 Name                                    Objective Value     -3.4000000000E+01

 Status         Optimal Soln             Iteration      2    Superbasics     1

 Objective               (Min)
 RHS
 Ranges
 Bounds

 Section 1 - Rows

  Number  ...Row.. State  ...Activity...  Slack Activity  ..Lower Limit.  ..Upper Limit.  .Dual Activity    ..i

       3  r      1    BS       -68.00000       -68.00000           None            None         -1.00000      1
1

 Section 2 - Columns

  Number  .Column. State  ...Activity...  .Obj Gradient.  ..Lower Limit.  ..Upper Limit.  Reduced Gradnt    m+j

       1  x      1 A  UL        10.00000        -0.00000       -10.00000        10.00000        -0.00000      2
       2  x      2   SBS         8.00000        -0.00000       -10.00000        10.00000         0.00000      3

 Time for MPS input                             0.00 seconds
 Time for solving problem                       0.00 seconds
 Time for solution output                       0.00 seconds
 Time for constraint functions                  0.00 seconds
 Time for objective function                    0.00 seconds
 Time for SQIC subspace min                     0.00 seconds
 Time for SQIC factors                          0.00 seconds
 Time for total time                            0.00 seconds
no A: <class 'casadi.casadi_qpsolver_qcqp.QCQPQPSolver'>
Iter   PP Objective      DD Objective    PInfeas   DInfeas     Nu     StepLength   Pnrm
---------------------------------------------------------------------------------------
0     1.00000000e+10   -5.11262318e+06   2.0e+00   5.1e+01   5.1e+06  0.00  0.00   0.00 
1     1.00000000e+10   -8.18565074e+17   2.0e+00   8.2e+12   8.2e+17  0.90  1.00   0.89 
2     4.91139044e+18   -7.36486840e+17   3.1e+03   7.4e+12   6.7e+16  1.00  1.00   0.72 
3     4.01338342e+17   -3.48542865e+16   3.1e+03   3.5e+11   2.7e+15  1.00  1.00  16.09 
4     1.61653361e+16   -1.64948131e+15   3.1e+03   1.6e+10   1.3e+14  1.00  1.00  16.09 
5     7.65025555e+14   -7.80618045e+13   3.1e+03   7.8e+08   6.0e+12  1.00  1.00  16.09 
6     3.62048935e+13   -3.69423212e+12   3.1e+03   3.7e+07   2.9e+11  1.00  1.00  16.09 
7     1.71361246e+12   -1.74119269e+11   3.1e+03   1.7e+06   1.4e+10  1.00  1.00  15.97 
8     8.42732444e+10   -8.22897731e+09   2.1e+03   8.2e+04   8.4e+08  1.00  1.00  12.90 
9     7.34400687e+09   -3.96786497e+08   3.0e+02   3.9e+03   4.1e+07  1.00  1.00  13.71 
10    3.62991487e+08   -2.60719716e+07   1.5e+01   1.8e+02   2.0e+06  1.00  1.00  13.36 
11    1.07196227e+07   -5.75971656e+06   4.3e-02   5.7e+00   1.5e+05  1.00  1.00  13.69 
12    1.07196227e+07   -1.96566215e+06   4.3e-02   1.3e+01   1.9e+05  0.12  1.00   2.54 
13    1.64456651e+06   -1.87382617e+05   2.2e-03   5.3e-01   2.8e+04  1.00  1.00   7.05 
14    3.36039307e+05   -7.92984466e+03   3.1e-05   5.9e-03   2.3e+03  1.00  1.00  15.71 
15    2.96746814e+04   -9.08783540e+02   3.1e-07   5.8e-03   1.1e+02  1.00  1.00   8.22 
16    1.49613751e+03   -2.89936469e+02   6.4e-10   2.3e-04   2.6e+01  1.00  1.00   6.90 
17    3.72837907e+02   -2.49355072e+01   3.4e-10   2.0e-04   7.8e+00  1.00  1.00   5.70 
18    1.29650164e+02    1.98716243e+01   4.4e-12   7.5e-05   1.5e+00  1.00  1.00  13.10 
19    1.29650164e+02    2.75142806e+01   4.4e-12   3.1e-06   3.2e-01  0.77  1.00   6.97 
20    1.29650164e+02    2.74442042e+01   4.4e-12   7.3e-06   3.3e+00  0.22  1.00   0.64 
21    7.89285585e+01    3.06305042e+01   1.9e-12   1.1e-05   1.0e+00  1.00  1.00   0.83 
22    4.78818457e+01    3.35144788e+01   6.5e-13   1.4e-06   9.1e-02  1.00  1.00   8.71 
23    4.78818457e+01    3.35842233e+01   6.5e-13   1.7e-06   1.7e-01  0.83  1.00   0.43 
24    3.63762008e+01    3.39401634e+01   1.1e-13   1.5e-07   1.1e-02  1.00  1.00  11.41 
25    3.63762008e+01    3.39392171e+01   1.1e-13   2.4e-07   2.5e-02  0.93  1.00   0.39 
26    3.43644481e+01    3.39928261e+01   1.6e-10   2.1e-08   1.5e-03  1.00  1.00   8.51 
27    3.43644481e+01    3.39917579e+01   1.6e-10   3.4e-08   3.4e-03  0.94  1.00   0.41 
28    3.40490877e+01    3.39990043e+01   4.1e-12   2.1e-09   2.0e-04  1.00  1.00  10.32 
29    3.40490877e+01    3.39989105e+01   4.1e-12   3.9e-09   4.8e-04  0.90  1.00   0.43 
30    3.40069472e+01    3.39998814e+01   1.4e-11   5.2e-11   3.2e-05  1.00  1.00   9.92 
31    3.40004429e+01    3.39999787e+01   2.2e-11   6.5e-11   3.8e-06  1.00  1.00   6.30 
32    3.40004429e+01    3.39999821e+01   2.2e-11   7.6e-11   7.3e-06  0.77  1.00   0.46 
33    3.40001044e+01    3.39999966e+01   4.5e-14   3.8e-12   1.9e-06  1.00  0.32   4.19 
34    3.40000276e+01    3.39999992e+01   1.1e-12   4.3e-12   5.7e-07  1.00  0.40   2.91 
35    3.40000083e+01    3.39999997e+01   2.5e-14   2.2e-13   1.5e-07  1.00  0.49   2.29 
36    3.40000021e+01    3.39999999e+01   1.2e-13   3.4e-13   8.2e-08  1.00  0.81   1.86 
37    3.40000012e+01    3.40000000e+01   1.5e-14   5.3e-14   1.9e-08  1.00  1.00   1.27 
38    3.40000003e+01    3.40000000e+01   6.4e-15   5.5e-14   5.8e-09  1.00  0.50   2.42 
39    3.40000001e+01    3.40000000e+01   3.5e-17   2.8e-15   1.4e-09  1.00  0.31   3.26 
40    3.40000000e+01    3.40000000e+01   7.3e-16   4.7e-15   9.2e-10  1.00  1.00   1.67 
41    3.40000000e+01    3.40000000e+01   1.2e-16   3.3e-15   2.1e-10  1.00  0.23   1.52 
42    3.40000000e+01    3.40000000e+01   1.1e-17   1.7e-16   1.2e-10  1.00  0.53   2.27 
No inequalities present
no inequality: <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>
This is Ipopt version 3.11.4, running with linear solver ma57.

Number of nonzeros in equality constraint Jacobian...:        2
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        1
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 5.00e-01 2.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.3672840e+00 0.00e+00 1.65e-02  -1.0 9.44e-01    -  9.13e-01 1.00e+00f  1
   2 -3.3749975e+00 1.11e-16 5.00e-16  -1.0 5.46e-02    -  1.00e+00 1.00e+00f  1
   3 -3.3750000e+00 0.00e+00 3.40e-16  -2.5 9.85e-04    -  1.00e+00 1.00e+00f  1
   4 -3.3750000e+00 5.55e-17 1.31e-16  -3.8 1.70e-05    -  1.00e+00 1.00e+00f  1
   5 -3.3750000e+00 5.55e-17 1.87e-16  -5.7 8.99e-07    -  1.00e+00 1.00e+00h  1
   6 -3.3750000e+00 0.00e+00 5.71e-16  -8.6 1.11e-08    -  1.00e+00 1.00e+00h  1
   7 -3.3750000e+00 0.00e+00 5.19e-16 -12.9 1.51e-11    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -3.3750000000000004e+00   -3.3750000000000004e+00
Dual infeasibility......:   5.1878188156732677e-16    5.1878188156732677e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544303248067093e-13    1.2544303248067093e-13
Overall NLP error.......:   1.2544303248067093e-13    1.2544303248067093e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 8
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 1
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 2.1e-05 s. (8 calls, 0.002625 ms. average)
time spent in eval_grad_f: 3.5e-05 s. (9 calls, 0.00388889 ms. average)
time spent in eval_g: 4.6e-05 s. (8 calls, 0.00575 ms. average)
time spent in eval_jac_g: 6e-06 s. (3 calls, 0.002 ms. average)
time spent in eval_h: 6e-06 s. (2 calls, 0.003 ms. average)
time spent in main loop: 0.002591 s.
time spent in callback function: 0 s.
time spent in callback preparation: 2.3e-05 s.
no inequality: <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>
 
 -------------------------------------------------------
       This is WORHP 1.6-1, the ESA NLP-solver.
   Usage of WORHP is subject to terms and conditions.
     Visit http://www.worhp.de for more information.
 -------------------------------------------------------
 
 Total number of variables ........................        2
                    variables with lower bound only        0
               variables with lower and upper bound        2
                    variables with upper bound only        0
 Total number of box constraints ..................        4
 Total number of other constraints ................        1
                               equality constraints        1
       inequality constraints with lower bound only        0
  inequality constraints with lower and upper bound        0
       inequality constraints with upper bound only        0
 
 Gradient (user)  2/2 = 100.000%
 Jacobian (user)  2/2 = 100.000%
 Hessian  (user)  3/3 = 100.000%
 
 NLP Method   Merit Function        QP Method     Interior-Point
 NLP MaxIter  500                   QP MaxIter    80
 LA solver    MA97 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   4]  0.0000000000E+00  5.0000000000E-01  2.2501215746E+00  Uin  0.000E+00  1.000E+00  2.850E+00  0.000E+00
 [   1|   4] -3.3665557216E+00  5.0071058411E-14  5.5338375686E-02  Ufn  1.000E+00  1.000E+00  1.040E+00  0.000E+00
 [   2|   4] -3.3749995463E+00  5.5511151231E-17  1.8204880075E-05  Ufa  1.000E+00  1.000E+00  8.159E-02  0.000E+00
 [   3|   1] -3.3750000000E+00  5.5511151231E-17  5.3439540801E-12  Ufa  1.000E+00  1.000E+00  6.024E-04  0.000E+00
 [   4|   1] -3.3750000000E+00  0.0000000000E+00  8.8915192239E-22  Ufo  1.000E+00  1.000E+00  2.395E-08  0.000E+00
 
 Final values after iteration 4:
 Final objective value ............. -3.3750000000E+00
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  8.8915192239E-22
 Successful termination: Optimal Solution Found.
time spent in eval_f: 3e-05 s. (5 calls, 0.006 ms. average)
time spent in eval_grad_f: 1.9e-05 s. (6 calls, 0.00316667 ms. average)
time spent in eval_g: 1e-05 s. (5 calls, 0.002 ms. average)
time spent in eval_jac_g: 1e-05 s. (6 calls, 0.00166667 ms. average)
time spent in eval_h: 1.9e-05 s. (4 calls, 0.00475 ms. average)
time spent in main loop: 0.001064 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
no inequality: <class 'casadi.casadi_qpsolver_ooqp.OOQPSolver'>
no inequality: <class 'casadi.casadi_qpsolver_qpoases.QPOasesSolver'>
no inequality: <class 'casadi.casadi_qpsolver_cplex.CplexSolver'>
no inequality: <class 'casadi.casadi_sqic_interface.SQICSolver'>

         ==============================
               SQIC         (Jun 2013)
         ==============================
      Print level        1
      Summary level      1
      Print frequency    1
      Summary frequency  1
1

 Parameters
 ==========

 Files
 -----
 Solution file..........         0       Old basis file ........         0       Standard input.........         5
 Insert file............         0       New basis file ........         0       (Printer)..............         6
 Punch file.............         0       Backup basis file......         0       (Specs file)...........         0
 Load file..............         0       Dump file..............         0       Standard output........         6

 Frequencies
 -----------
 Print frequency........         1       Check frequency........        60       Save new basis map.....       100
 Summary frequency......         1       Factorization frequency        50       Expand frequency.......     10000

 LP/QP Parameters
 ----------------
 Minimize...............                 QPsolver genQP.........                 Cold start.............
 Scale tolerance........     0.900       Feasibility tolerance..  1.00E-06       Iteration limit........     10000
 Scale option...........         2       Optimality tolerance...  1.00E-06       Print level............         1
 Crash tolerance........     0.100       Pivot tolerance........  1.49E-08       Partial price..........         1
 Crash option...........         3       Elastic weight.........  1.00E+00       Prtl price section ( A)         2
 Elastic mode...........         1       Elastic objective......         1       Prtl price section (-I)         2

 QP objective
 ------------
 Objective variables....         2       Hessian columns........         2       Superbasics limit......      2000
 Nonlin Objective vars..         2       Unbounded step size....  1.00E+20
 Linear Objective vars..         0

 Miscellaneous
 -------------
 LU factor tolerance....      3.99       Integer precision..(ip)         4       Debug level............         0
 LU update tolerance....      3.99       Real    precision..(rp)         8       System information.....        No
 LU partial  pivoting...                 Machine precision (eps)  2.22E-16       Sticky parameters......        No
 LU singularity tol.....  3.25E-11                                               Timing level...........         3

 icQP parameters
 ---------------

 icQP mode..............     genQP       Allow switching........       Yes       LU factorization.......     LUSOL
 Inertia check itns.....   1000000       Debug level............         0       Restart iterations.....        20
 Block matrix...........  1.00E+16       Schur complement.......  1.00E+10       Iterative refinement...  1.00E+10
 Linear ind tolerance...  5.00E-09


 Matrix and scaling statistics
 -----------------------------
     Constraint matrix       1.69E+00   Hessian matrix          1.05E+00

     Ascale = [Sc Sr], A <--inv(Sr)*A* Sc

     Scaling option                 2   Max scaling iterations        10   Scaling tol limit       9.00E-01
     No. scaling iterations         2   Scaling tolerance       2.93E-01
     Max Sr value            2.45E+00   Min Sr value            8.41E-01
     Max Sc value            8.41E-01   Min Sc value            4.08E-01


 Problem name         QP
 Total constraints           2     Total variables          2

     Itn      rcj     +NB     -BS     SB      Step       pHp       Objective   nInf     sInf     nS  nonOpt    rgNorm   condHz
       0                                                     -8.75000000E-01                      1                    1.2E+00
       1                                   1.0E+00   5.0E+00 -3.37500000E+00                      1           2.2E-16  1.2E+00  o
1

 SQIC   EXIT   0 -- finished successfully
 SQIC   INFO   1 -- optimality conditions satisfied

 Problem name                 QP

 No. of iterations                   1   No. of Hessian products             0
 Objective value     -3.3750000000E+00   Quadratic objective  1.6250000000E+00
                                         Objective row       -5.0000000000E+00
 No. of nonbasic vars                1   No. of superbasic vars              1
 No. of degenerate steps             0   Percentage                       0.00
 No. of LU factorizes                2
 No. of block factorizes             0   No. of artificial constr            0
 No. of optimal steps                0   No. of swaps                        0
 No. of removes                      0   No. of opposite bounds              0
 Max x                       2 1.0E+00   Max pi                      1 3.5E+00
 Max Primal infeas           0 0.0E+00   Max Dual infeas             2 8.9E-16
1

 Name                                    Objective Value     -3.3750000000E+00

 Status         Optimal Soln             Iteration      1    Superbasics     1

 Objective               (Min)
 RHS
 Ranges
 Bounds

 Section 1 - Rows

  Number  ...Row.. State  ...Activity...  Slack Activity  ..Lower Limit.  ..Upper Limit.  .Dual Activity    ..i

       3  r      1    EQ         0.50000          .              0.50000         0.50000        -3.50000      1
       4  r      2    BS        -5.00000        -5.00000           None            None         -1.0          2
1

 Section 2 - Columns

  Number  .Column. State  ...Activity...  .Obj Gradient.  ..Lower Limit.  ..Upper Limit.  Reduced Gradnt    m+j

       1  x      1    BS        -0.50000        -3.50000       -10.00000        10.00000         0.00000      3
       2  x      2   SBS         1.0            -3.50000       -10.00000        10.00000         0.00000      4

 Time for MPS input                             0.00 seconds
 Time for solving problem                       0.00 seconds
 Time for solution output                       0.00 seconds
 Time for constraint functions                  0.00 seconds
 Time for objective function                    0.00 seconds
 Time for SQIC subspace min                     0.00 seconds
 Time for SQIC factors                          0.00 seconds
 Time for total time                            0.00 seconds
no inequality: <class 'casadi.casadi_qpsolver_qcqp.QCQPQPSolver'>
Iter   PP Objective      DD Objective    PInfeas   DInfeas     Nu     StepLength   Pnrm
---------------------------------------------------------------------------------------
0     1.00000000e+10   -4.78937723e+06   2.0e+00   4.8e+01   4.8e+06  0.00  0.00   0.00 
1     1.00000000e+10   -6.81880152e+17   2.0e+00   6.8e+12   6.8e+17  0.89  1.00   0.90 
2     4.09128091e+18   -6.59980835e+17   2.6e+03   6.6e+12   5.0e+16  1.00  1.00   0.71 
3     2.98182158e+17   -3.13291342e+16   2.6e+03   3.1e+11   2.1e+15  1.00  1.00  16.54 
4     1.23882650e+16   -1.48718659e+15   2.6e+03   1.5e+10   9.8e+13  1.00  1.00  16.54 
5     5.88068010e+14   -7.05963926e+13   2.6e+03   7.1e+08   4.7e+12  1.00  1.00  16.54 
6     2.79154589e+13   -3.35115121e+12   2.6e+03   3.4e+07   2.2e+11  1.00  1.00  16.54 
7     1.32533489e+12   -1.58483837e+11   2.6e+03   1.6e+06   1.1e+10  1.00  1.00  16.43 
8     6.55860434e+10   -7.51800294e+09   1.6e+03   7.5e+04   6.3e+08  1.00  1.00  13.85 
9     5.44664893e+09   -3.64394669e+08   2.2e+02   3.6e+03   3.1e+07  1.00  1.00  14.50 
10    2.65581314e+08   -2.46672341e+07   1.1e+01   1.7e+02   1.5e+06  1.00  1.00  14.14 
11    2.65581314e+08   -3.13545041e+07   1.1e+01   2.5e+02   2.4e+06  0.80  1.00   0.57 
12    1.63671418e+07   -3.69003711e+06   3.3e-01   7.9e+00   1.5e+05  1.00  1.00  16.47 
13    1.63671418e+07   -2.82966395e+06   3.3e-01   1.6e+01   3.5e+05  0.46  1.00   1.27 
14    2.54173190e+06   -5.94250831e+05   7.1e-03   2.1e+00   2.6e+04  1.00  1.00  20.31 
15    3.11155396e+05   -4.00137327e+04   5.7e-04   2.8e-01   6.3e+03  1.00  1.00  14.89 
16    7.96298049e+04   -9.86478873e+03   2.1e-06   3.3e-02   8.6e+02  1.00  1.00   7.19 
17    1.12236454e+04   -5.51681561e+02   6.3e-08   1.2e-03   1.3e+02  1.00  1.00  14.15 
18    1.68740791e+03   -1.25163788e+02   7.8e-10   1.1e-03   1.2e+01  1.00  1.00   5.14 
19    1.81807247e+02   -1.94648196e+01   3.3e-12   1.1e-04   2.7e+00  1.00  1.00  10.95 
20    4.49189177e+01   -8.97356679e-01   1.5e-12   4.1e-05   5.8e-01  1.00  1.00   8.31 
21    1.21060065e+01    2.90269055e+00   3.6e-14   3.3e-06   8.7e-02  1.00  1.00   9.65 
22    4.67846430e+00    3.27937917e+00   5.8e-15   7.6e-07   1.1e-02  1.00  1.00  12.62 
23    3.54268751e+00    3.36358834e+00   8.2e-11   1.1e-07   2.4e-03  1.00  1.00   8.15 
24    3.41097187e+00    3.37351956e+00   1.5e-11   9.8e-09   3.0e-04  1.00  1.00   9.23 
25    3.37951716e+00    3.37480426e+00   1.7e-12   1.7e-09   3.1e-05  1.00  1.00   9.83 
26    3.37545890e+00    3.37496966e+00   2.0e-13   2.0e-10   4.9e-06  1.00  1.00   9.51 
27    3.37507311e+00    3.37499606e+00   3.2e-14   3.2e-11   6.9e-07  1.00  1.00  10.74 
28    3.37501037e+00    3.37499934e+00   4.2e-15   3.5e-12   1.9e-07  1.00  0.19   8.58 
29    3.37500282e+00    3.37499975e+00   5.4e-08   2.4e-12   4.6e-08  1.00  0.17   6.61 
30    3.37500069e+00    3.37499993e+00   1.6e-07   5.4e-13   1.2e-08  1.00  0.13   9.70 
31    3.37500019e+00    3.37499998e+00   1.6e-07   9.7e-14   3.3e-09  1.00  0.14   9.65 
32    3.37500005e+00    3.37499999e+00   1.2e-07   5.8e-14   8.9e-10  1.00  0.12   9.29 
33    3.37500001e+00    3.37500000e+00   1.8e-07   1.2e-14   2.6e-10  1.00  0.11  11.65 
34    3.37500000e+00    3.37500000e+00   1.7e-07   2.2e-15   7.2e-11  1.00  0.13  10.64 
35    3.37500000e+00    3.37500000e+00   1.3e-07   1.3e-15   1.9e-11  1.00  0.12   9.76 
36    3.37500000e+00    3.37500000e+00   1.8e-07   2.6e-16   5.7e-12  1.00  0.11  11.93 
Redundant constraints
This is Ipopt version 3.11.4, running with linear solver ma57.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        9
Number of nonzeros in Lagrangian Hessian.............:        6

Total number of variables............................:        3
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        3
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        3
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 3.76e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.7685894e+00 0.00e+00 8.71e+00  -1.0 1.34e+00    -  1.42e-01 1.00e+00f  1
   2 -5.3759540e+00 0.00e+00 3.43e+00  -1.0 7.85e-01    -  1.94e-01 4.76e-01f  1
   3 -5.3508986e+00 0.00e+00 7.20e-01  -1.0 2.04e-01    -  7.39e-01 1.00e+00f  1
   4 -5.6683017e+00 0.00e+00 7.77e-16  -1.0 6.37e-02    -  1.00e+00 1.00e+00f  1
   5 -5.8023065e+00 0.00e+00 7.43e-03  -2.5 7.38e-02    -  8.86e-01 1.00e+00f  1
   6 -5.8498101e+00 0.00e+00 7.93e-16  -3.8 3.48e-02    -  1.00e+00 1.00e+00f  1
   7 -5.8503790e+00 0.00e+00 3.49e-16  -5.7 3.14e-04    -  1.00e+00 1.00e+00f  1
   8 -5.8503847e+00 0.00e+00 3.61e-07  -8.6 3.13e-06    -  1.00e+00 1.00e+00f  1
   9 -5.8503847e+00 0.00e+00 5.57e-16  -8.6 3.90e-09    -  1.00e+00 1.00e+00f  1
In iteration 9, 1 Slack too small, adjusting variable bound
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -5.8503847e+00 0.00e+00 5.40e-04 -12.9 3.96e-09    -  1.00e+00 9.85e-01f  1
  11 -5.8503847e+00 0.00e+00 3.53e-16 -12.9 9.64e-12    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 11

                                   (scaled)                 (unscaled)
Objective...............:  -5.8503846663460291e+00   -5.8503846663460291e+00
Dual infeasibility......:   3.5310957273323581e-16    3.5310957273323581e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2545885761238224e-13    1.2545885761238224e-13
Overall NLP error.......:   1.2545885761238224e-13    1.2545885761238224e-13


Number of objective function evaluations             = 12
Number of objective gradient evaluations             = 12
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 12
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 4e-05 s. (12 calls, 0.00333333 ms. average)
time spent in eval_grad_f: 6.1e-05 s. (13 calls, 0.00469231 ms. average)
time spent in eval_g: 7.7e-05 s. (12 calls, 0.00641667 ms. average)
time spent in eval_jac_g: 9e-06 s. (3 calls, 0.003 ms. average)
time spent in eval_h: 7e-06 s. (2 calls, 0.0035 ms. average)
time spent in main loop: 0.004153 s.
time spent in callback function: 0 s.
time spent in callback preparation: 4.1e-05 s.
 
 -------------------------------------------------------
       This is WORHP 1.6-1, the ESA NLP-solver.
   Usage of WORHP is subject to terms and conditions.
     Visit http://www.worhp.de for more information.
 -------------------------------------------------------
 
 Total number of variables ........................        3
                    variables with lower bound only        0
               variables with lower and upper bound        3
                    variables with upper bound only        0
 Total number of box constraints ..................        6
 Total number of other constraints ................        6
                               equality constraints        0
       inequality constraints with lower bound only        0
  inequality constraints with lower and upper bound        3
       inequality constraints with upper bound only        0
 
 Gradient (user)  3/3 = 100.000%
 Jacobian (user)  9/9 = 100.000%
 Hessian  (user)  6/6 = 100.000%
 
 NLP Method   Merit Function        QP Method     Interior-Point
 NLP MaxIter  500                   QP MaxIter    80
 LA solver    MA97 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   9]  0.0000000000E+00  0.0000000000E+00  3.2666791955E+00  Ufn  0.000E+00  1.732E+00  3.720E+00  0.000E+00
 [   1|   4] -5.8248766127E+00  0.0000000000E+00  8.7661085481E-02  Ufn  1.000E+00  1.732E+00  1.687E+00  0.000E+00
 [   2|   4] -5.8503822537E+00  6.7524874581E-12  5.5400001350E-05  Ufa  1.000E+00  3.360E+00  1.520E-01  0.000E+00
 [   3|   2] -5.8503846154E+00  0.0000000000E+00  4.1677209609E-11  Ufa  1.000E+00  1.583E+01  1.476E-03  0.000E+00
 [   4|   1] -5.8503846154E+00  0.0000000000E+00  3.0628094744E-14  Ufo  1.000E+00  1.583E+01  1.144E-07  0.000E+00
 
 Final values after iteration 4:
 Final objective value ............. -5.8503846154E+00
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  3.0628094744E-14
 Successful termination: Optimal Solution Found.
time spent in eval_f: 3.3e-05 s. (5 calls, 0.0066 ms. average)
time spent in eval_grad_f: 2.3e-05 s. (6 calls, 0.00383333 ms. average)
time spent in eval_g: 1.2e-05 s. (5 calls, 0.0024 ms. average)
time spent in eval_jac_g: 1.2e-05 s. (6 calls, 0.002 ms. average)
time spent in eval_h: 2.2e-05 s. (4 calls, 0.0055 ms. average)
time spent in main loop: 0.001371 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.

         ==============================
               SQIC         (Jun 2013)
         ==============================
      Print level        1
      Summary level      1
      Print frequency    1
      Summary frequency  1
1

 Parameters
 ==========

 Files
 -----
 Solution file..........         0       Old basis file ........         0       Standard input.........         5
 Insert file............         0       New basis file ........         0       (Printer)..............         6
 Punch file.............         0       Backup basis file......         0       (Specs file)...........         0
 Load file..............         0       Dump file..............         0       Standard output........         6

 Frequencies
 -----------
 Print frequency........         1       Check frequency........        60       Save new basis map.....       100
 Summary frequency......         1       Factorization frequency        50       Expand frequency.......     10000

 LP/QP Parameters
 ----------------
 Minimize...............                 QPsolver genQP.........                 Cold start.............
 Scale tolerance........     0.900       Feasibility tolerance..  1.00E-06       Iteration limit........     10000
 Scale option...........         2       Optimality tolerance...  1.00E-06       Print level............         1
 Crash tolerance........     0.100       Pivot tolerance........  1.49E-08       Partial price..........         1
 Crash option...........         3       Elastic weight.........  1.00E+00       Prtl price section ( A)         3
 Elastic mode...........         1       Elastic objective......         1       Prtl price section (-I)         4

 QP objective
 ------------
 Objective variables....         3       Hessian columns........         3       Superbasics limit......      2000
 Nonlin Objective vars..         3       Unbounded step size....  1.00E+20
 Linear Objective vars..         0

 Miscellaneous
 -------------
 LU factor tolerance....      3.99       Integer precision..(ip)         4       Debug level............         0
 LU update tolerance....      3.99       Real    precision..(rp)         8       System information.....        No
 LU partial  pivoting...                 Machine precision (eps)  2.22E-16       Sticky parameters......        No
 LU singularity tol.....  3.25E-11                                               Timing level...........         3

 icQP parameters
 ---------------

 icQP mode..............     genQP       Allow switching........       Yes       LU factorization.......     LUSOL
 Inertia check itns.....   1000000       Debug level............         0       Restart iterations.....        20
 Block matrix...........  1.00E+16       Schur complement.......  1.00E+10       Iterative refinement...  1.00E+10
 Linear ind tolerance...  5.00E-09


 Matrix and scaling statistics
 -----------------------------
     Constraint matrix       2.64E+00   Hessian matrix          1.05E+00

     Ascale = [Sc Sr], A <--inv(Sr)*A* Sc

     Scaling option                 2   Max scaling iterations        10   Scaling tol limit       9.00E-01
     No. scaling iterations         2   Scaling tolerance       2.93E-01
     Max Sr value            2.45E+00   Min Sr value            8.41E-01
     Max Sc value            8.41E-01   Min Sc value            4.08E-01


 Problem name         QP
 Total constraints           4     Total variables          3

     Itn      rcj     +NB     -BS     SB      Step       pHp       Objective   nInf     sInf     nS  nonOpt    rgNorm   condHz
       0                                                                                          1                    3.2E+00
       1                                   1.0E+00   6.2E+00 -3.11538462E+00                      1       2   4.4E-16  3.2E+00  o
       2 -3.4E+00      4L      4U          5.9E-01   2.2E-01 -5.11538462E+00                      1       1   4.4E-16  3.2E+00  n
       3 -2.5E+00      6L      6U          3.0E-01   7.7E-02 -5.85038462E+00                      1           4.4E-16  3.2E+00  n
1

 SQIC   EXIT   0 -- finished successfully
 SQIC   INFO   1 -- optimality conditions satisfied

 Problem name                 QP

 No. of iterations                   3   No. of Hessian products             0
 Objective value     -5.8503846154E+00   Quadratic objective  3.1803846154E+00
                                         Objective row       -9.0307692308E+00
 No. of nonbasic vars                2   No. of superbasic vars              1
 No. of degenerate steps             0   Percentage                       0.00
 No. of LU factorizes                1
 No. of block factorizes             0   No. of artificial constr            0
 No. of optimal steps                0   No. of swaps                        0
 No. of removes                      0   No. of opposite bounds              2
 Max x                       2 1.7E+00   Max pi                      1 3.9E+00
 Max Primal infeas           0 0.0E+00   Max Dual infeas             3 8.9E-16
1

 Name                                    Objective Value     -5.8503846154E+00

 Status         Optimal Soln             Iteration      3    Superbasics     1

 Objective               (Min)
 RHS
 Ranges
 Bounds

 Section 1 - Rows

  Number  ...Row.. State  ...Activity...  Slack Activity  ..Lower Limit.  ..Upper Limit.  .Dual Activity    ..i

       4  r      1    UL         0.50000          .               .              0.50000        -3.87692      1
       5  r      2 D  BS         0.30000        -0.00000          .              0.30000          .           2
       6  r      3    UL         0.60000          .               .              0.60000        -1.21923      3
       7  r      4    BS        -9.03077        -9.03077           None            None         -1.0          4
1

 Section 2 - Columns

  Number  .Column. State  ...Activity...  .Obj Gradient.  ..Lower Limit.  ..Upper Limit.  Reduced Gradnt    m+j

       1  x      1    BS        -0.19231        -3.87692       -10.00000        10.00000         0.00000      5
       2  x      2    BS         1.68462        -2.43846       -10.00000        10.00000         0.00000      6
       3  x      3   SBS         0.69231         1.0           -10.00000        10.00000         0.00000      7

 Time for MPS input                             0.00 seconds
 Time for solving problem                       0.00 seconds
 Time for solution output                       0.00 seconds
 Time for constraint functions                  0.00 seconds
 Time for objective function                    0.00 seconds
 Time for SQIC subspace min                     0.00 seconds
 Time for SQIC factors                          0.00 seconds
 Time for total time                            0.00 seconds
This is Ipopt version 3.11.4, running with linear solver ma57.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        9
Number of nonzeros in Lagrangian Hessian.............:        6

Total number of variables............................:        3
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        3
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        3
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 3.55e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.6471237e+00 0.00e+00 6.99e+00  -1.0 1.33e+00    -  1.15e-01 1.00e+00f  1
   2 -4.9972634e+00 0.00e+00 2.87e+00  -1.0 3.82e-01    -  3.16e-01 1.00e+00f  1
   3 -5.6464334e+00 0.00e+00 8.51e-01  -1.0 3.60e-01    -  9.79e-01 4.63e-01f  1
   4 -5.7654495e+00 0.00e+00 3.14e-02  -1.7 5.87e-02    -  9.30e-01 1.00e+00f  1
   5 -5.8411163e+00 0.00e+00 4.65e-16  -2.5 2.70e-02    -  1.00e+00 1.00e+00f  1
   6 -5.8499023e+00 0.00e+00 2.18e-16  -3.8 2.95e-03    -  1.00e+00 1.00e+00f  1
   7 -5.8503790e+00 0.00e+00 7.00e-16  -5.7 1.65e-04    -  1.00e+00 1.00e+00f  1
   8 -5.8503847e+00 0.00e+00 4.62e-06  -8.6 1.93e-06    -  1.00e+00 9.99e-01f  1
   9 -5.8503846e+00 0.00e+00 6.14e-02  -8.6 2.46e-09    -  9.51e-01 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -5.8503846e+00 0.00e+00 3.31e-16  -8.6 8.76e-10    -  1.00e+00 1.00e+00h  1
In iteration 10, 1 Slack too small, adjusting variable bound
  11 -5.8503847e+00 0.00e+00 2.56e-02 -12.9 1.38e-09    -  1.00e+00 8.97e-01h  1
  12 -5.8503847e+00 0.00e+00 1.84e-04 -12.9 3.15e-10    -  9.71e-01 1.00e+00h  1
  13 -5.8503847e+00 0.00e+00 4.06e-16 -12.9 1.36e-12    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 13

                                   (scaled)                 (unscaled)
Objective...............:  -5.8503846541537357e+00   -5.8503846541537357e+00
Dual infeasibility......:   4.0552676760456617e-16    4.0552676760456617e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2546012820300045e-13    1.2546012820300045e-13
Overall NLP error.......:   1.2546012820300045e-13    1.2546012820300045e-13


Number of objective function evaluations             = 14
Number of objective gradient evaluations             = 14
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 14
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 4.8e-05 s. (14 calls, 0.00342857 ms. average)
time spent in eval_grad_f: 7.1e-05 s. (15 calls, 0.00473333 ms. average)
time spent in eval_g: 9.4e-05 s. (14 calls, 0.00671429 ms. average)
time spent in eval_jac_g: 8e-06 s. (3 calls, 0.00266667 ms. average)
time spent in eval_h: 6e-06 s. (2 calls, 0.003 ms. average)
time spent in main loop: 0.004923 s.
time spent in callback function: 0 s.
time spent in callback preparation: 4.7e-05 s.
 
 -------------------------------------------------------
       This is WORHP 1.6-1, the ESA NLP-solver.
   Usage of WORHP is subject to terms and conditions.
     Visit http://www.worhp.de for more information.
 -------------------------------------------------------
 
 Total number of variables ........................        3
                    variables with lower bound only        0
               variables with lower and upper bound        3
                    variables with upper bound only        0
 Total number of box constraints ..................        6
 Total number of other constraints ................        6
                               equality constraints        0
       inequality constraints with lower bound only        0
  inequality constraints with lower and upper bound        3
       inequality constraints with upper bound only        0
 
 Gradient (user)  3/3 = 100.000%
 Jacobian (user)  9/9 = 100.000%
 Hessian  (user)  6/6 = 100.000%
 
 NLP Method   Merit Function        QP Method     Interior-Point
 NLP MaxIter  500                   QP MaxIter    80
 LA solver    MA97 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   9]  0.0000000000E+00  0.0000000000E+00  3.2666628104E+00  Ufn  0.000E+00  1.732E+00  3.720E+00  4.000E-03
 [   1|   4] -5.8248766127E+00  0.0000000000E+00  8.7661085483E-02  Ufn  1.000E+00  1.732E+00  1.687E+00  4.000E-03
 [   2|   4] -5.8503822537E+00  9.5032870462E-12  5.5400274974E-05  Ufa  1.000E+00  2.306E+00  1.520E-01  4.000E-03
 [   3|   2] -5.8503846154E+00  0.0000000000E+00  4.1679270778E-11  Ufa  1.000E+00  1.905E+01  1.476E-03  4.000E-03
 [   4|   1] -5.8503846154E+00  0.0000000000E+00  3.0983935853E-14  Ufo  1.000E+00  1.905E+01  1.144E-07  4.000E-03
 
 Final values after iteration 4:
 Final objective value ............. -5.8503846154E+00
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  3.0983935853E-14
 Successful termination: Optimal Solution Found.
time spent in eval_f: 3.5e-05 s. (5 calls, 0.007 ms. average)
time spent in eval_grad_f: 2.4e-05 s. (6 calls, 0.004 ms. average)
time spent in eval_g: 1.2e-05 s. (5 calls, 0.0024 ms. average)
time spent in eval_jac_g: 1.3e-05 s. (6 calls, 0.00216667 ms. average)
time spent in eval_h: 2.4e-05 s. (4 calls, 0.006 ms. average)
time spent in main loop: 0.001392 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.

         ==============================
               SQIC         (Jun 2013)
         ==============================
      Print level        1
      Summary level      1
      Print frequency    1
      Summary frequency  1
1

 Parameters
 ==========

 Files
 -----
 Solution file..........         0       Old basis file ........         0       Standard input.........         5
 Insert file............         0       New basis file ........         0       (Printer)..............         6
 Punch file.............         0       Backup basis file......         0       (Specs file)...........         0
 Load file..............         0       Dump file..............         0       Standard output........         6

 Frequencies
 -----------
 Print frequency........         1       Check frequency........        60       Save new basis map.....       100
 Summary frequency......         1       Factorization frequency        50       Expand frequency.......     10000

 LP/QP Parameters
 ----------------
 Minimize...............                 QPsolver genQP.........                 Cold start.............
 Scale tolerance........     0.900       Feasibility tolerance..  1.00E-06       Iteration limit........     10000
 Scale option...........         2       Optimality tolerance...  1.00E-06       Print level............         1
 Crash tolerance........     0.100       Pivot tolerance........  1.49E-08       Partial price..........         1
 Crash option...........         3       Elastic weight.........  1.00E+00       Prtl price section ( A)         3
 Elastic mode...........         1       Elastic objective......         1       Prtl price section (-I)         4

 QP objective
 ------------
 Objective variables....         3       Hessian columns........         3       Superbasics limit......      2000
 Nonlin Objective vars..         3       Unbounded step size....  1.00E+20
 Linear Objective vars..         0

 Miscellaneous
 -------------
 LU factor tolerance....      3.99       Integer precision..(ip)         4       Debug level............         0
 LU update tolerance....      3.99       Real    precision..(rp)         8       System information.....        No
 LU partial  pivoting...                 Machine precision (eps)  2.22E-16       Sticky parameters......        No
 LU singularity tol.....  3.25E-11                                               Timing level...........         3

 icQP parameters
 ---------------

 icQP mode..............     genQP       Allow switching........       Yes       LU factorization.......     LUSOL
 Inertia check itns.....   1000000       Debug level............         0       Restart iterations.....        20
 Block matrix...........  1.00E+16       Schur complement.......  1.00E+10       Iterative refinement...  1.00E+10
 Linear ind tolerance...  5.00E-09


 Matrix and scaling statistics
 -----------------------------
     Constraint matrix       2.97E+00   Hessian matrix          1.05E+00

     Ascale = [Sc Sr], A <--inv(Sr)*A* Sc

     Scaling option                 2   Max scaling iterations        10   Scaling tol limit       9.00E-01
     No. scaling iterations         2   Scaling tolerance       2.93E-01
     Max Sr value            2.45E+00   Min Sr value            8.41E-01
     Max Sc value            8.41E-01   Min Sc value            4.08E-01


 Problem name         QP
 Total constraints           4     Total variables          3

     Itn      rcj     +NB     -BS     SB      Step       pHp       Objective   nInf     sInf     nS  nonOpt    rgNorm   condHz
       0                                                                                          1                    6.5E+00
       1                                   1.0E+00   6.2E+00 -3.11538462E+00                      1       2   5.6E-16  6.5E+00  o
       2 -3.6E+00      5L      5U          2.1E-01   1.5E-01 -3.87346154E+00                      1       1   2.2E-16  6.5E+00  n
       3 -3.4E+00      4L      6U      4   5.9E-01   2.2E-01 -5.85038462E+00                      1       1   7.8E-16  6.5E+00  s
       4  2.0E+00      5U      4U      5   2.9E-11   1.5E-01 -5.85038462E+00                      1           5.6E-16  6.5E+00  s
       4 -1.2E+00      4L      4U      5   2.9E-11   1.5E-01 -5.85038462E+00                      1           5.6E-16  6.5E+00  s
1

 SQIC   EXIT   0 -- finished successfully
 SQIC   INFO   1 -- optimality conditions satisfied

 Problem name                 QP

 No. of iterations                   4   No. of Hessian products             0
 Objective value     -5.8503846154E+00   Quadratic objective  3.1803846154E+00
                                         Objective row       -9.0307692308E+00
 No. of nonbasic vars                2   No. of superbasic vars              1
 No. of degenerate steps             1   Percentage                      25.00
 No. of LU factorizes                1
 No. of block factorizes             0   No. of artificial constr            0
 No. of optimal steps                0   No. of swaps                        2
 No. of removes                      0   No. of opposite bounds              1
 Max x                       2 1.7E+00   Max pi                      3 2.4E+00
 Max Primal infeas           0 0.0E+00   Max Dual infeas             2 1.8E-15
1

 Name                                    Objective Value     -5.8503846154E+00

 Status         Optimal Soln             Iteration      4    Superbasics     1

 Objective               (Min)
 RHS
 Ranges
 Bounds

 Section 1 - Rows

  Number  ...Row.. State  ...Activity...  Slack Activity  ..Lower Limit.  ..Upper Limit.  .Dual Activity    ..i

       4  r      1    UL         0.50000          .               .              0.50000        -1.43846      1
       5  r      2 D  BS         0.30000        -0.00000          .              0.30000          .           2
       6  r      3    UL         0.80000          .               .              0.80000        -2.43846      3
       7  r      4    BS        -9.03077        -9.03077           None            None         -1.0          4
1

 Section 2 - Columns

  Number  .Column. State  ...Activity...  .Obj Gradient.  ..Lower Limit.  ..Upper Limit.  Reduced Gradnt    m+j

       1  x      1    BS        -0.19231        -3.87692       -10.00000        10.00000          .           5
       2  x      2    BS         1.68462        -2.43846       -10.00000        10.00000         0.00000      6
       3  x      3   SBS         0.69231         1.0           -10.00000        10.00000        -0.00000      7

 Time for MPS input                             0.00 seconds
 Time for solving problem                       0.00 seconds
 Time for solution output                       0.00 seconds
 Time for constraint functions                  0.00 seconds
 Time for objective function                    0.00 seconds
 Time for SQIC subspace min                     0.00 seconds
 Time for SQIC factors                          0.00 seconds
 Time for total time                            0.00 seconds
This is Ipopt version 3.11.4, running with linear solver ma57.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        9
Number of nonzeros in Lagrangian Hessian.............:        6

Total number of variables............................:        3
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        3
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        3
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 4.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.9068178e+00 0.00e+00 5.78e+00  -1.0 1.35e+00    -  1.44e-01 1.00e+00f  1
   2 -5.4803438e+00 0.00e+00 3.00e+00  -1.0 8.47e-01    -  2.16e-01 4.37e-01f  1
   3 -5.5233072e+00 0.00e+00 2.16e+00  -1.0 1.41e-01    -  9.97e-01 4.99e-01f  2
   4 -5.6050121e+00 0.00e+00 4.72e-16  -1.0 4.63e-02    -  1.00e+00 1.00e+00f  1
   5 -5.7981018e+00 0.00e+00 5.72e-03  -2.5 4.19e-02    -  8.70e-01 1.00e+00f  1
   6 -5.8496460e+00 0.00e+00 3.32e-05  -3.8 1.77e-02    -  9.94e-01 1.00e+00f  1
   7 -5.8503790e+00 0.00e+00 3.22e-16  -5.7 2.10e-04    -  1.00e+00 1.00e+00f  1
   8 -5.8503847e+00 0.00e+00 6.72e-07  -8.6 1.51e-06    -  1.00e+00 1.00e+00f  1
   9 -5.8503847e+00 0.00e+00 3.31e-16  -8.6 1.97e-09    -  1.00e+00 1.00e+00f  1
In iteration 9, 1 Slack too small, adjusting variable bound
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -5.8503847e+00 0.00e+00 6.35e-04 -12.9 2.00e-09    -  1.00e+00 9.87e-01h  1
  11 -5.8503847e+00 0.00e+00 4.75e-16 -12.9 7.22e-12    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 11

                                   (scaled)                 (unscaled)
Objective...............:  -5.8503846785383544e+00   -5.8503846785383544e+00
Dual infeasibility......:   4.7517772426883597e-16    4.7517772426883597e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.4094841468799850e-13    1.4094841468799850e-13
Overall NLP error.......:   1.4094841468799850e-13    1.4094841468799850e-13


Number of objective function evaluations             = 13
Number of objective gradient evaluations             = 12
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 13
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 4.5e-05 s. (13 calls, 0.00346154 ms. average)
time spent in eval_grad_f: 6.6e-05 s. (13 calls, 0.00507692 ms. average)
time spent in eval_g: 8.3e-05 s. (13 calls, 0.00638462 ms. average)
time spent in eval_jac_g: 8e-06 s. (3 calls, 0.00266667 ms. average)
time spent in eval_h: 8e-06 s. (2 calls, 0.004 ms. average)
time spent in main loop: 0.004232 s.
time spent in callback function: 0 s.
time spent in callback preparation: 3.9e-05 s.
 
 -------------------------------------------------------
       This is WORHP 1.6-1, the ESA NLP-solver.
   Usage of WORHP is subject to terms and conditions.
     Visit http://www.worhp.de for more information.
 -------------------------------------------------------
 
 Total number of variables ........................        3
                    variables with lower bound only        0
               variables with lower and upper bound        3
                    variables with upper bound only        0
 Total number of box constraints ..................        6
 Total number of other constraints ................        6
                               equality constraints        0
       inequality constraints with lower bound only        0
  inequality constraints with lower and upper bound        3
       inequality constraints with upper bound only        0
 
 Gradient (user)  3/3 = 100.000%
 Jacobian (user)  9/9 = 100.000%
 Hessian  (user)  6/6 = 100.000%
 
 NLP Method   Merit Function        QP Method     Interior-Point
 NLP MaxIter  500                   QP MaxIter    80
 LA solver    MA97 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   8]  0.0000000000E+00  0.0000000000E+00  3.2666636112E+00  Ufn  0.000E+00  1.732E+00  3.720E+00  0.000E+00
 [   1|   4] -5.8248766127E+00  0.0000000000E+00  8.7661085477E-02  Ufn  1.000E+00  1.732E+00  1.687E+00  0.000E+00
 [   2|   4] -5.8503822537E+00  5.9704463595E-12  5.5400260519E-05  Ufa  1.000E+00  3.314E+00  1.520E-01  0.000E+00
 [   3|   2] -5.8503846154E+00  0.0000000000E+00  4.1674663484E-11  Ufa  1.000E+00  1.774E+01  1.476E-03  0.000E+00
 [   4|   1] -5.8503846154E+00  0.0000000000E+00  2.5251253725E-14  Ufo  1.000E+00  1.905E+01  1.144E-07  0.000E+00
 
 Final values after iteration 4:
 Final objective value ............. -5.8503846154E+00
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  2.5251253725E-14
 Successful termination: Optimal Solution Found.
time spent in eval_f: 3.2e-05 s. (5 calls, 0.0064 ms. average)
time spent in eval_grad_f: 2e-05 s. (6 calls, 0.00333333 ms. average)
time spent in eval_g: 1.2e-05 s. (5 calls, 0.0024 ms. average)
time spent in eval_jac_g: 1.2e-05 s. (6 calls, 0.002 ms. average)
time spent in eval_h: 2.2e-05 s. (4 calls, 0.0055 ms. average)
time spent in main loop: 0.0013 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.

         ==============================
               SQIC         (Jun 2013)
         ==============================
      Print level        1
      Summary level      1
      Print frequency    1
      Summary frequency  1
1

 Parameters
 ==========

 Files
 -----
 Solution file..........         0       Old basis file ........         0       Standard input.........         5
 Insert file............         0       New basis file ........         0       (Printer)..............         6
 Punch file.............         0       Backup basis file......         0       (Specs file)...........         0
 Load file..............         0       Dump file..............         0       Standard output........         6

 Frequencies
 -----------
 Print frequency........         1       Check frequency........        60       Save new basis map.....       100
 Summary frequency......         1       Factorization frequency        50       Expand frequency.......     10000

 LP/QP Parameters
 ----------------
 Minimize...............                 QPsolver genQP.........                 Cold start.............
 Scale tolerance........     0.900       Feasibility tolerance..  1.00E-06       Iteration limit........     10000
 Scale option...........         2       Optimality tolerance...  1.00E-06       Print level............         1
 Crash tolerance........     0.100       Pivot tolerance........  1.49E-08       Partial price..........         1
 Crash option...........         3       Elastic weight.........  1.00E+00       Prtl price section ( A)         3
 Elastic mode...........         1       Elastic objective......         1       Prtl price section (-I)         4

 QP objective
 ------------
 Objective variables....         3       Hessian columns........         3       Superbasics limit......      2000
 Nonlin Objective vars..         3       Unbounded step size....  1.00E+20
 Linear Objective vars..         0

 Miscellaneous
 -------------
 LU factor tolerance....      3.99       Integer precision..(ip)         4       Debug level............         0
 LU update tolerance....      3.99       Real    precision..(rp)         8       System information.....        No
 LU partial  pivoting...                 Machine precision (eps)  2.22E-16       Sticky parameters......        No
 LU singularity tol.....  3.25E-11                                               Timing level...........         3

 icQP parameters
 ---------------

 icQP mode..............     genQP       Allow switching........       Yes       LU factorization.......     LUSOL
 Inertia check itns.....   1000000       Debug level............         0       Restart iterations.....        20
 Block matrix...........  1.00E+16       Schur complement.......  1.00E+10       Iterative refinement...  1.00E+10
 Linear ind tolerance...  5.00E-09


 Matrix and scaling statistics
 -----------------------------
     Constraint matrix       2.99E+00   Hessian matrix          1.05E+00

     Ascale = [Sc Sr], A <--inv(Sr)*A* Sc

     Scaling option                 2   Max scaling iterations        10   Scaling tol limit       9.00E-01
     No. scaling iterations         2   Scaling tolerance       2.93E-01
     Max Sr value            2.45E+00   Min Sr value            8.41E-01
     Max Sc value            8.41E-01   Min Sc value            4.08E-01


 Problem name         QP
 Total constraints           4     Total variables          3

     Itn      rcj     +NB     -BS     SB      Step       pHp       Objective   nInf     sInf     nS  nonOpt    rgNorm   condHz
       0                                                                                          1                    6.5E+00
       1                                   1.0E+00   6.2E+00 -3.11538462E+00                      1       2   5.6E-16  6.5E+00  o
       2 -3.6E+00      5L      5U          2.1E-01   1.5E-01 -3.87346154E+00                      1       1   2.2E-16  6.5E+00  n
       3 -3.4E+00      4L      4U          5.9E-01   2.2E-01 -5.85038462E+00                      1           5.6E-16  6.5E+00  n
1

 SQIC   EXIT   0 -- finished successfully
 SQIC   INFO   1 -- optimality conditions satisfied

 Problem name                 QP

 No. of iterations                   3   No. of Hessian products             0
 Objective value     -5.8503846154E+00   Quadratic objective  3.1803846154E+00
                                         Objective row       -9.0307692308E+00
 No. of nonbasic vars                2   No. of superbasic vars              1
 No. of degenerate steps             0   Percentage                       0.00
 No. of LU factorizes                1
 No. of block factorizes             0   No. of artificial constr            0
 No. of optimal steps                0   No. of swaps                        0
 No. of removes                      0   No. of opposite bounds              2
 Max x                       2 1.7E+00   Max pi                      1 3.9E+00
 Max Primal infeas           0 0.0E+00   Max Dual infeas             2 1.3E-15
1

 Name                                    Objective Value     -5.8503846154E+00

 Status         Optimal Soln             Iteration      3    Superbasics     1

 Objective               (Min)
 RHS
 Ranges
 Bounds

 Section 1 - Rows

  Number  ...Row.. State  ...Activity...  Slack Activity  ..Lower Limit.  ..Upper Limit.  .Dual Activity    ..i

       4  r      1    UL         0.50000          .               .              0.50000        -3.87692      1
       5  r      2    UL         0.30000          .               .              0.30000        -2.43846      2
       6  r      3 D  BS         0.23000          .               .              0.23000          .           3
       7  r      4    BS        -9.03077        -9.03077           None            None         -1.0          4
1

 Section 2 - Columns

  Number  .Column. State  ...Activity...  .Obj Gradient.  ..Lower Limit.  ..Upper Limit.  Reduced Gradnt    m+j

       1  x      1    BS        -0.19231        -3.87692       -10.00000        10.00000         0.00000      5
       2  x      2    BS         1.68462        -2.43846       -10.00000        10.00000         0.00000      6
       3  x      3   SBS         0.69231         1.0           -10.00000        10.00000         0.00000      7

 Time for MPS input                             0.00 seconds
 Time for solving problem                       0.00 seconds
 Time for solution output                       0.00 seconds
 Time for constraint functions                  0.00 seconds
 Time for objective function                    0.00 seconds
 Time for SQIC subspace min                     0.00 seconds
 Time for SQIC factors                          0.00 seconds
 Time for total time                            0.00 seconds
general_convex: <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>
This is Ipopt version 3.11.4, running with linear solver ma57.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        1
Number of nonzeros in Lagrangian Hessian.............:        1

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 4.00e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.7500000e-01 0.00e+00 1.83e-02  -1.0 1.00e+00    -  9.08e-01 1.00e+00f  1
   2 -4.9854815e-01 0.00e+00 4.86e-17  -1.0 8.92e-01    -  1.00e+00 1.00e+00f  1
   3 -4.9999556e-01 0.00e+00 3.04e-17  -1.7 1.02e-01    -  1.00e+00 1.00e+00f  1
   4 -5.0000000e-01 0.00e+00 1.97e-17  -3.8 5.92e-03    -  1.00e+00 1.00e+00f  1
   5 -5.0000000e-01 0.00e+00 2.47e-17  -5.7 4.47e-05    -  1.00e+00 1.00e+00f  1
   6 -5.0000000e-01 0.00e+00 1.18e-17  -8.6 3.82e-07    -  1.00e+00 1.00e+00f  1
   7 -5.0000000e-01 0.00e+00 1.75e-18 -12.9 5.19e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -5.0000000000000000e-01   -5.0000000000000000e-01
Dual infeasibility......:   1.7492781841437722e-18    1.7492781841437722e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544319081586538e-13    1.2544319081586538e-13
Overall NLP error.......:   1.2544319081586538e-13    1.2544319081586538e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 2e-05 s. (8 calls, 0.0025 ms. average)
time spent in eval_grad_f: 3e-05 s. (9 calls, 0.00333333 ms. average)
time spent in eval_g: 4.4e-05 s. (8 calls, 0.0055 ms. average)
time spent in eval_jac_g: 5e-06 s. (3 calls, 0.00166667 ms. average)
time spent in eval_h: 5e-06 s. (2 calls, 0.0025 ms. average)
time spent in main loop: 0.002598 s.
time spent in callback function: 0 s.
time spent in callback preparation: 2.4e-05 s.
general_convex: <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>
 
 -------------------------------------------------------
       This is WORHP 1.6-1, the ESA NLP-solver.
   Usage of WORHP is subject to terms and conditions.
     Visit http://www.worhp.de for more information.
 -------------------------------------------------------
 
 Total number of variables ........................        1
                    variables with lower bound only        0
               variables with lower and upper bound        1
                    variables with upper bound only        0
 Total number of box constraints ..................        2
 Total number of other constraints ................        2
                               equality constraints        0
       inequality constraints with lower bound only        0
  inequality constraints with lower and upper bound        1
       inequality constraints with upper bound only        0
 
 Gradient (user)  1/1 = 100.000%
 Jacobian (user)  1/1 = 100.000%
 Hessian  (user)  1/1 = 100.000%
 
 NLP Method   Merit Function        QP Method     Interior-Point
 NLP MaxIter  500                   QP MaxIter    80
 LA solver    MA97 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   4]  0.0000000000E+00  0.0000000000E+00  1.0000000000E+00  Ufn  0.000E+00  1.000E+00  9.998E-01  0.000E+00
 [   1|   3] -5.0000000000E-01  0.0000000000E+00  6.8556382788E-11  Ufa  1.000E+00  1.000E+00  1.000E+00  0.000E+00
 [   2|   5] -5.0000000000E-01  0.0000000000E+00  4.6046197409E-21  Ufo  1.000E+00  1.000E+00  6.717E-11  0.000E+00
 
 Final values after iteration 2:
 Final objective value ............. -5.0000000000E-01
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  4.6046197409E-21
 Successful termination: Optimal Solution Found.
time spent in eval_f: 1.2e-05 s. (2 calls, 0.006 ms. average)
time spent in eval_grad_f: 1e-05 s. (3 calls, 0.00333333 ms. average)
time spent in eval_g: 4e-06 s. (2 calls, 0.002 ms. average)
time spent in eval_jac_g: 3e-06 s. (3 calls, 0.001 ms. average)
time spent in eval_h: 8e-06 s. (2 calls, 0.004 ms. average)
time spent in main loop: 0.000729 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
general_convex: <class 'casadi.casadi_qpsolver_ooqp.OOQPSolver'>
general_convex: <class 'casadi.casadi_qpsolver_qpoases.QPOasesSolver'>
general_convex: <class 'casadi.casadi_qpsolver_cplex.CplexSolver'>
general_convex: <class 'casadi.casadi_sqic_interface.SQICSolver'>

         ==============================
               SQIC         (Jun 2013)
         ==============================
      Print level        1
      Summary level      1
      Print frequency    1
      Summary frequency  1
1

 Parameters
 ==========

 Files
 -----
 Solution file..........         0       Old basis file ........         0       Standard input.........         5
 Insert file............         0       New basis file ........         0       (Printer)..............         6
 Punch file.............         0       Backup basis file......         0       (Specs file)...........         0
 Load file..............         0       Dump file..............         0       Standard output........         6

 Frequencies
 -----------
 Print frequency........         1       Check frequency........        60       Save new basis map.....       100
 Summary frequency......         1       Factorization frequency        50       Expand frequency.......     10000

 LP/QP Parameters
 ----------------
 Minimize...............                 QPsolver genQP.........                 Cold start.............
 Scale tolerance........     0.900       Feasibility tolerance..  1.00E-06       Iteration limit........     10000
 Scale option...........         2       Optimality tolerance...  1.00E-06       Print level............         1
 Crash tolerance........     0.100       Pivot tolerance........  1.49E-08       Partial price..........         1
 Crash option...........         3       Elastic weight.........  1.00E+00       Prtl price section ( A)         1
 Elastic mode...........         1       Elastic objective......         1       Prtl price section (-I)         2

 QP objective
 ------------
 Objective variables....         1       Hessian columns........         1       Superbasics limit......      2000
 Nonlin Objective vars..         1       Unbounded step size....  1.00E+20
 Linear Objective vars..         0

 Miscellaneous
 -------------
 LU factor tolerance....      3.99       Integer precision..(ip)         4       Debug level............         0
 LU update tolerance....      3.99       Real    precision..(rp)         8       System information.....        No
 LU partial  pivoting...                 Machine precision (eps)  2.22E-16       Sticky parameters......        No
 LU singularity tol.....  3.25E-11                                               Timing level...........         3

 icQP parameters
 ---------------

 icQP mode..............     genQP       Allow switching........       Yes       LU factorization.......     LUSOL
 Inertia check itns.....   1000000       Debug level............         0       Restart iterations.....        20
 Block matrix...........  1.00E+16       Schur complement.......  1.00E+10       Iterative refinement...  1.00E+10
 Linear ind tolerance...  5.00E-09


 Matrix and scaling statistics
 -----------------------------
     Constraint matrix       1.84E+00   Hessian matrix          1.00E+00

     Ascale = [Sc Sr], A <--inv(Sr)*A* Sc

     Scaling option                 2   Max scaling iterations        10   Scaling tol limit       9.00E-01
     No. scaling iterations         2   Scaling tolerance       2.93E-01
     Max Sr value            1.41E+00   Min Sr value            8.41E-01
     Max Sc value            7.07E-01   Min Sc value            7.07E-01


 Problem name         QP
 Total constraints           2     Total variables          1

     Itn      rcj     +NB     -BS     SB      Step       pHp       Objective   nInf     sInf     nS  nonOpt    rgNorm   condHz
       0                                                                                          1                    2.0E+00
       1                                   1.0E+00   1.0E+00 -5.00000000E-01                      1           1.1E-16  2.0E+00  o
1

 SQIC   EXIT   0 -- finished successfully
 SQIC   INFO   1 -- optimality conditions satisfied

 Problem name                 QP

 No. of iterations                   1   No. of Hessian products             0
 Objective value     -5.0000000000E-01   Quadratic objective  5.0000000000E-01
                                         Objective row       -1.0000000000E+00
 No. of nonbasic vars                0   No. of superbasic vars              1
 No. of degenerate steps             0   Percentage                       0.00
 No. of LU factorizes                1
 No. of block factorizes             0   No. of artificial constr            0
 No. of optimal steps                0   No. of swaps                        0
 No. of removes                      0   No. of opposite bounds              0
 Max x                       1 1.0E+00   Max pi                      2 1.0E+00
 Max Primal infeas           0 0.0E+00   Max Dual infeas             0 0.0E+00
1

 Name                                    Objective Value     -5.0000000000E-01

 Status         Optimal Soln             Iteration      1    Superbasics     1

 Objective               (Min)
 RHS
 Ranges
 Bounds

 Section 1 - Rows

  Number  ...Row.. State  ...Activity...  Slack Activity  ..Lower Limit.  ..Upper Limit.  .Dual Activity    ..i

       2  r      1    BS        -2.00000         8.00000       -10.00000        10.00000          .           1
       3  r      2    BS        -1.00000        -1.00000           None            None         -1.0          2
1

 Section 2 - Columns

  Number  .Column. State  ...Activity...  .Obj Gradient.  ..Lower Limit.  ..Upper Limit.  Reduced Gradnt    m+j

       1  x      1   SBS        -1.00000          .            -10.00000        10.00000          .           3

 Time for MPS input                             0.00 seconds
 Time for solving problem                       0.00 seconds
 Time for solution output                       0.00 seconds
 Time for constraint functions                  0.00 seconds
 Time for objective function                    0.00 seconds
 Time for SQIC subspace min                     0.00 seconds
 Time for SQIC factors                          0.00 seconds
 Time for total time                            0.00 seconds
general_convex: <class 'casadi.casadi_qpsolver_qcqp.QCQPQPSolver'>
Iter   PP Objective      DD Objective    PInfeas   DInfeas     Nu     StepLength   Pnrm
---------------------------------------------------------------------------------------
0     1.00000000e+10   -3.14560058e+06   2.0e+00   3.1e+01   3.1e+06  0.00  0.00   0.00 
1     1.00000000e+10   -5.10850019e+17   2.0e+00   5.1e+12   5.1e+17  0.96  1.00   0.77 
2     2.04340008e+18   -2.94399823e+17   2.1e+04   2.9e+12   3.5e+16  1.00  1.00   0.96 
3     1.41895925e+17   -1.38522075e+16   2.1e+04   1.4e+11   1.2e+15  1.00  1.00  16.90 
4     4.64623763e+15   -6.51779043e+14   2.1e+04   6.5e+09   5.5e+13  1.00  1.00  16.90 
5     2.18616496e+14   -3.06674867e+13   2.1e+04   3.1e+08   2.6e+12  1.00  1.00  16.90 
6     1.02874429e+13   -1.43897946e+12   2.1e+04   1.4e+07   1.2e+11  1.00  1.00  16.82 
7     4.99439332e+11   -6.76053134e+10   1.4e+04   6.8e+05   6.9e+09  1.00  1.00  14.40 
8     4.00402347e+10   -3.18683659e+09   1.8e+03   3.2e+04   3.3e+08  1.00  1.00  15.12 
9     1.98128511e+09   -1.56167532e+08   9.2e+01   1.5e+03   1.6e+07  1.00  1.00  15.07 
10    8.82621262e+07   -1.32567853e+07   3.7e+00   6.9e+01   7.9e+05  1.00  1.00  14.40 
11    8.82621262e+07   -1.67786356e+07   3.7e+00   1.4e+02   2.0e+06  0.39  1.00   0.85 
12    9.16768140e+06   -1.05748791e+06   1.6e-01   4.9e+00   1.1e+05  1.00  1.00  14.42 
13    7.88093176e+05   -8.14099979e+04   6.3e-04   1.6e-01   1.5e+04  1.00  1.00  14.26 
14    1.51278722e+05   -1.35397760e+04   4.4e-06   1.1e-01   1.4e+03  1.00  1.00  10.20 
15    1.77813874e+04   -2.99873606e+03   7.9e-08   5.0e-03   4.3e+02  1.00  1.00   5.72 
16    4.68255211e+03   -4.46359096e+02   2.0e-08   3.4e-03   5.3e+01  1.00  1.00   9.66 
17    5.82900678e+02   -1.11197349e+02   1.1e-10   1.5e-04   1.4e+01  1.00  1.00   6.03 
18    1.52268644e+02   -1.57289385e+01   4.0e-11   1.2e-04   2.1e+00  1.00  1.00   8.27 
19    2.40076409e+01   -3.85412381e+00   1.5e-13   5.1e-06   4.9e-01  1.00  1.00   6.57 
20    5.94745869e+00   -1.19142643e-01   9.1e-14   4.3e-06   1.2e-01  1.00  1.00   5.70 
21    1.91391060e+00    3.64741113e-01   2.4e-15   1.6e-07   1.9e-02  1.00  1.00   7.94 
22    7.37666719e-01    4.80075675e-01   5.8e-16   1.4e-07   4.7e-03  1.00  1.00   5.51 
23    5.56609379e-01    4.95796751e-01   1.3e-11   5.4e-09   6.3e-04  1.00  1.00   7.81 
24    5.07615194e-01    4.99342006e-01   4.7e-13   4.9e-09   1.5e-04  1.00  1.00   5.63 
25    5.01758641e-01    4.99859760e-01   4.1e-13   2.0e-10   2.1e-05  1.00  1.00   7.41 
26    5.00252970e-01    4.99976869e-01   6.0e-15   1.8e-10   4.8e-06  1.00  1.00   5.73 
27    5.00058074e-01    4.99995117e-01   1.4e-14   7.4e-12   7.5e-07  1.00  1.00   7.08 
28    5.00008961e-01    4.99999160e-01   3.1e-17   6.5e-12   1.7e-07  1.00  1.00   5.83 
29    5.00002004e-01    4.99999819e-01   5.0e-16   3.2e-13   5.1e-08  1.00  0.08  12.09 
30    5.00000609e-01    4.99999964e-01   1.2e-16   2.8e-13   1.4e-08  1.00  0.10   9.61 
31    5.00000169e-01    4.99999992e-01   2.8e-17   1.4e-14   3.7e-09  1.00  0.14   6.79 
32    5.00000044e-01    4.99999998e-01   2.3e-17   1.3e-14   9.2e-10  1.00  0.16   5.90 
33    5.00000011e-01    5.00000000e-01   1.1e-18   6.5e-16   2.3e-10  1.00  0.20   4.72 
34    5.00000003e-01    5.00000000e-01   2.3e-18   6.2e-16   5.5e-11  1.00  0.22   4.31 
35    5.00000001e-01    5.00000000e-01   2.5e-20   3.1e-17   1.3e-11  1.00  0.26   3.73 
36    5.00000000e-01    5.00000000e-01   1.7e-19   3.1e-17   3.1e-12  1.00  0.27   3.54 
37    5.00000000e-01    5.00000000e-01   6.0e-23   1.6e-18   7.4e-13  1.00  0.30   3.22 
This is Ipopt version 3.11.4, running with linear solver ma57.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        2
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        1

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 3.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -4.3852946e+00 0.00e+00 1.73e+00  -1.0 2.71e+00    -  8.43e-01 3.66e-01f  1
   2 -4.9769508e+00 0.00e+00 1.88e-02  -1.0 5.30e-01    -  9.79e-01 1.00e+00f  1
   3 -5.0803015e+00 0.00e+00 2.00e-07  -1.7 3.03e-02    -  1.00e+00 1.00e+00f  1
   4 -5.0998441e+00 0.00e+00 1.50e-09  -3.8 5.75e-03    -  1.00e+00 1.00e+00f  1
   5 -5.0999982e+00 0.00e+00 1.84e-11  -5.7 4.53e-05    -  1.00e+00 1.00e+00f  1
   6 -5.1000000e+00 0.00e+00 2.53e-14  -8.6 5.42e-07    -  1.00e+00 1.00e+00f  1
   7 -5.1000000e+00 0.00e+00 5.79e-17 -12.9 7.37e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -5.1000000339998746e+00   -5.1000000339998746e+00
Dual infeasibility......:   5.7862192247493234e-17    5.7862192247493234e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544313340913013e-13    1.2544313340913013e-13
Overall NLP error.......:   1.2544313340913013e-13    1.2544313340913013e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 2.6e-05 s. (8 calls, 0.00325 ms. average)
time spent in eval_grad_f: 3.6e-05 s. (9 calls, 0.004 ms. average)
time spent in eval_g: 4.9e-05 s. (8 calls, 0.006125 ms. average)
time spent in eval_jac_g: 6e-06 s. (3 calls, 0.002 ms. average)
time spent in eval_h: 5e-06 s. (2 calls, 0.0025 ms. average)
time spent in main loop: 0.002927 s.
time spent in callback function: 0 s.
time spent in callback preparation: 2.9e-05 s.
 
 -------------------------------------------------------
       This is WORHP 1.6-1, the ESA NLP-solver.
   Usage of WORHP is subject to terms and conditions.
     Visit http://www.worhp.de for more information.
 -------------------------------------------------------
 
 Total number of variables ........................        2
                    variables with lower bound only        0
               variables with lower and upper bound        2
                    variables with upper bound only        0
 Total number of box constraints ..................        4
 Total number of other constraints ................        1
                               equality constraints        0
       inequality constraints with lower bound only        0
  inequality constraints with lower and upper bound        0
       inequality constraints with upper bound only        1
 
 Gradient (user)  2/2 = 100.000%
 Jacobian (user)  2/2 = 100.000%
 Hessian  (user)  3/3 = 100.000%
 
 NLP Method   Merit Function        QP Method     Interior-Point
 NLP MaxIter  500                   QP MaxIter    80
 LA solver    MA97 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   5]  0.0000000000E+00  0.0000000000E+00  2.5000007185E+00  Ufn  0.000E+00  1.000E+00  2.915E+00  0.000E+00
 [   1|   4] -5.0926440952E+00  0.0000000000E+00  5.4132813022E-02  Ufn  1.000E+00  1.000E+00  1.155E+00  0.000E+00
 [   2|   4] -5.0999995269E+00  2.9358737663E-12  1.1474210426E-05  Ufa  1.000E+00  1.000E+00  7.610E-02  0.000E+00
 [   3|   2] -5.1000000000E+00  0.0000000000E+00  3.3875503254E-12  Ufa  1.000E+00  1.000E+00  6.152E-04  0.000E+00
 [   4|   1] -5.1000000000E+00  0.0000000000E+00  1.9984014429E-15  Ufo  1.000E+00  1.000E+00  2.248E-08  0.000E+00
 
 Final values after iteration 4:
 Final objective value ............. -5.1000000000E+00
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  1.9984014429E-15
 Successful termination: Optimal Solution Found.
time spent in eval_f: 3.1e-05 s. (5 calls, 0.0062 ms. average)
time spent in eval_grad_f: 1.7e-05 s. (6 calls, 0.00283333 ms. average)
time spent in eval_g: 1e-05 s. (5 calls, 0.002 ms. average)
time spent in eval_jac_g: 8e-06 s. (6 calls, 0.00133333 ms. average)
time spent in eval_h: 1.9e-05 s. (4 calls, 0.00475 ms. average)
time spent in main loop: 0.001085 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.

         ==============================
               SQIC         (Jun 2013)
         ==============================
      Print level        1
      Summary level      1
      Print frequency    1
      Summary frequency  1
1

 Parameters
 ==========

 Files
 -----
 Solution file..........         0       Old basis file ........         0       Standard input.........         5
 Insert file............         0       New basis file ........         0       (Printer)..............         6
 Punch file.............         0       Backup basis file......         0       (Specs file)...........         0
 Load file..............         0       Dump file..............         0       Standard output........         6

 Frequencies
 -----------
 Print frequency........         1       Check frequency........        60       Save new basis map.....       100
 Summary frequency......         1       Factorization frequency        50       Expand frequency.......     10000

 LP/QP Parameters
 ----------------
 Minimize...............                 QPsolver genQP.........                 Cold start.............
 Scale tolerance........     0.900       Feasibility tolerance..  1.00E-06       Iteration limit........     10000
 Scale option...........         2       Optimality tolerance...  1.00E-06       Print level............         1
 Crash tolerance........     0.100       Pivot tolerance........  1.49E-08       Partial price..........         1
 Crash option...........         3       Elastic weight.........  1.00E+00       Prtl price section ( A)         2
 Elastic mode...........         1       Elastic objective......         1       Prtl price section (-I)         2

 QP objective
 ------------
 Objective variables....         2       Hessian columns........         2       Superbasics limit......      2000
 Nonlin Objective vars..         2       Unbounded step size....  1.00E+20
 Linear Objective vars..         0

 Miscellaneous
 -------------
 LU factor tolerance....      3.99       Integer precision..(ip)         4       Debug level............         0
 LU update tolerance....      3.99       Real    precision..(rp)         8       System information.....        No
 LU partial  pivoting...                 Machine precision (eps)  2.22E-16       Sticky parameters......        No
 LU singularity tol.....  3.25E-11                                               Timing level...........         3

 icQP parameters
 ---------------

 icQP mode..............     genQP       Allow switching........       Yes       LU factorization.......     LUSOL
 Inertia check itns.....   1000000       Debug level............         0       Restart iterations.....        20
 Block matrix...........  1.00E+16       Schur complement.......  1.00E+10       Iterative refinement...  1.00E+10
 Linear ind tolerance...  5.00E-09


 Matrix and scaling statistics
 -----------------------------
     Constraint matrix       1.69E+00   Hessian matrix          1.05E+00

     Ascale = [Sc Sr], A <--inv(Sr)*A* Sc

     Scaling option                 2   Max scaling iterations        10   Scaling tol limit       9.00E-01
     No. scaling iterations         2   Scaling tolerance       2.93E-01
     Max Sr value            2.45E+00   Min Sr value            8.41E-01
     Max Sc value            8.41E-01   Min Sc value            4.08E-01


 Problem name         QP
 Total constraints           2     Total variables          2

     Itn      rcj     +NB     -BS     SB      Step       pHp       Objective   nInf     sInf     nS  nonOpt    rgNorm   condHz
       0                                                                                          2                    4.2E+00
       1                       3U      2   5.6E-02   6.8E+01 -3.67283951E+00                      1                    3.5E+00  b
       2                                   1.0E+00   2.9E+00 -5.10000000E+00                      1           6.7E-16  3.5E+00  o
1

 SQIC   EXIT   0 -- finished successfully
 SQIC   INFO   1 -- optimality conditions satisfied

 Problem name                 QP

 No. of iterations                   2   No. of Hessian products             0
 Objective value     -5.1000000000E+00   Quadratic objective  1.7000000000E+00
                                         Objective row       -6.8000000000E+00
 No. of nonbasic vars                1   No. of superbasic vars              1
 No. of degenerate steps             0   Percentage                       0.00
 No. of LU factorizes                1
 No. of block factorizes             0   No. of artificial constr            0
 No. of optimal steps                0   No. of swaps                        0
 No. of removes                      0   No. of opposite bounds              0
 Max x                       2 1.2E+00   Max pi                      1 3.4E+00
 Max Primal infeas           0 0.0E+00   Max Dual infeas             1 1.3E-15
1

 Name                                    Objective Value     -5.1000000000E+00

 Status         Optimal Soln             Iteration      2    Superbasics     1

 Objective               (Min)
 RHS
 Ranges
 Bounds

 Section 1 - Rows

  Number  ...Row.. State  ...Activity...  Slack Activity  ..Lower Limit.  ..Upper Limit.  .Dual Activity    ..i

       3  r      1    UL         1.00000          .                None          1.00000        -3.40000      1
       4  r      2    BS        -6.80000        -6.80000           None            None         -1.0          2
1

 Section 2 - Columns

  Number  .Column. State  ...Activity...  .Obj Gradient.  ..Lower Limit.  ..Upper Limit.  Reduced Gradnt    m+j

       1  x      1   SBS        -0.20000        -3.40000       -10.00000        10.00000         0.00000      3
       2  x      2    BS         1.20000        -3.40000       -10.00000        10.00000         0.00000      4

 Time for MPS input                             0.00 seconds
 Time for solving problem                       0.00 seconds
 Time for solution output                       0.00 seconds
 Time for constraint functions                  0.00 seconds
 Time for objective function                    0.00 seconds
 Time for SQIC subspace min                     0.00 seconds
 Time for SQIC factors                          0.00 seconds
 Time for total time                            0.00 seconds
Iter   PP Objective      DD Objective    PInfeas   DInfeas     Nu     StepLength   Pnrm
---------------------------------------------------------------------------------------
0     1.00000000e+10   -1.80000000e-09   2.0e+00   1.8e-14   1.8e-09  0.00  0.00   0.00 
1     1.00000000e+10   -1.00000000e+23   2.0e+00   1.0e+18   1.0e+23  0.00  1.00   0.71 
2     7.00000000e+23   -1.01847204e+23   8.3e+03   1.0e+18   8.2e+21  1.00  1.00   0.66 
3     5.73330153e+22   -4.83466267e+21   8.3e+03   4.8e+16   3.5e+20  1.00  1.00  15.89 
4     2.41622386e+21   -2.29500293e+20   8.3e+03   2.3e+15   1.6e+19  1.00  1.00  15.89 
5     1.14697575e+20   -1.08943246e+19   8.3e+03   1.1e+14   7.8e+17  1.00  1.00  15.89 
6     5.44466672e+18   -5.17151010e+17   8.3e+03   5.2e+12   3.7e+16  1.00  1.00  15.89 
7     2.58457041e+17   -2.45490361e+16   8.3e+03   2.5e+11   1.8e+15  1.00  1.00  15.89 
8     1.22688946e+16   -1.16533694e+15   8.3e+03   1.2e+10   8.3e+13  1.00  1.00  15.89 
9     5.82401542e+14   -5.53185095e+13   8.3e+03   5.5e+08   3.9e+12  1.00  1.00  15.89 
10    2.76469625e+13   -2.63145292e+12   8.3e+03   2.6e+07   1.9e+11  1.00  1.00  15.82 
11    1.32197347e+12   -2.69283120e+11   6.5e+03   2.7e+06   1.8e+10  1.00  1.00   9.01 
12    1.29532300e+11   -4.49054252e+10   2.4e+03   4.5e+05   3.2e+09  1.00  1.00   7.81 
13    1.29532300e+11   -1.17023652e+10   2.4e+03   1.2e+05   5.6e+08  0.96  1.00   7.13 
14    5.69495386e+09   -1.86069962e+09   2.3e+02   1.9e+04   1.3e+08  1.00  1.00   6.54 
15    1.28150158e+09   -2.83032453e+08   4.9e+01   2.8e+03   2.3e+07  1.00  1.00   9.00 
16    2.25785820e+08   -4.97408462e+07   8.2e+00   4.2e+02   3.4e+06  1.00  1.00   6.53 
17    2.70306780e+07   -1.65398570e+07   5.4e-01   9.8e+01   7.6e+05  1.00  1.00   5.65 
18    2.70306780e+07   -1.32931131e+07   5.4e-01   1.0e+02   1.2e+06  0.46  1.00   0.75 
19    9.53711738e+06   -5.67361819e+05   9.3e-02   5.1e+00   1.1e+05  1.00  1.00  13.52 
20    1.14866327e+06   -8.29587526e+04   2.3e-04   2.3e-01   1.3e+04  1.00  1.00   4.12 
21    1.85467653e+05   -4.82778269e+03   7.8e-06   1.1e-02   1.0e+03  1.00  1.00   7.89 
22    1.50586298e+04   -3.75009282e+02   6.1e-08   1.4e-03   8.1e+01  1.00  1.00   8.95 
23    1.17906103e+03   -1.16731402e+02   3.1e-05   5.5e-04   9.4e+00  1.00  1.00  12.21 
24    1.17906103e+03   -6.30383614e+01   3.1e-05   1.1e-04   1.2e+01  0.62  1.00   1.36 
25    1.17906103e+03   -3.80012393e+01   3.1e-05   1.4e-04   1.4e+01  0.89  1.00   0.58 
26    2.15952197e+02   -1.50364776e+00   5.9e-08   2.0e-05   1.1e+00  1.00  1.00  12.77 
27    2.27656545e+01    4.12916847e+00   1.2e-08   3.8e-07   1.9e-01  1.00  1.00  10.39 
28    8.11148109e+00    5.00139482e+00   1.7e-08   3.9e-07   3.0e-02  1.00  1.00   9.47 
29    5.58556519e+00    5.07653410e+00   1.3e-10   1.3e-07   7.7e-03  1.00  0.16   7.04 
30    5.22297339e+00    5.09297572e+00   6.5e-11   6.5e-09   1.9e-03  1.00  0.16   6.55 
31    5.13082845e+00    5.09806320e+00   7.6e-11   6.3e-09   5.0e-04  1.00  0.14   7.91 
32    5.10796893e+00    5.09943440e+00   2.1e-12   3.3e-09   1.3e-04  1.00  0.13   8.47 
33    5.10208541e+00    5.09983695e+00   1.6e-12   1.6e-10   3.5e-05  1.00  0.11   9.40 
34    5.10055811e+00    5.09995281e+00   8.1e-13   1.5e-10   9.5e-06  1.00  0.11  10.06 
35    5.10015182e+00    5.09998641e+00   7.2e-14   7.9e-11   2.6e-06  1.00  0.10  10.61 
36    5.10004190e+00    5.09999610e+00   3.6e-14   3.9e-12   7.3e-07  1.00  0.10  11.00 
37    5.10001168e+00    5.09999888e+00   1.3e-14   3.6e-12   2.1e-07  1.00  0.10  11.26 
38    5.10000328e+00    5.09999968e+00   1.8e-15   1.8e-12   5.8e-08  1.00  0.09  11.43 
39    5.10000093e+00    5.09999991e+00   8.1e-16   9.2e-14   1.6e-08  1.00  0.09  11.55 
40    5.10000026e+00    5.09999997e+00   2.6e-16   8.4e-14   4.6e-09  1.00  0.09  11.62 
41    5.10000007e+00    5.09999999e+00   4.2e-17   4.3e-14   1.3e-09  1.00  0.09  11.67 
42    5.10000002e+00    5.10000000e+00   1.9e-17   2.1e-15   3.7e-10  1.00  0.09  11.69 
43    5.10000001e+00    5.10000000e+00   5.8e-18   1.9e-15   1.1e-10  1.00  0.09  11.71 
44    5.10000000e+00    5.10000000e+00   9.7e-19   9.8e-16   3.0e-11  1.00  0.09  11.72 
45    5.10000000e+00    5.10000000e+00   4.3e-19   4.9e-17   8.6e-12  1.00  0.09  11.73 
general_convex: <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>
general_convex: <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>
general_convex: <class 'casadi.casadi_qpsolver_ooqp.OOQPSolver'>
general_convex: <class 'casadi.casadi_qpsolver_qpoases.QPOasesSolver'>
general_convex: <class 'casadi.casadi_qpsolver_cplex.CplexSolver'>
general_convex: <class 'casadi.casadi_sqic_interface.SQICSolver'>

         ==============================
               SQIC         (Jun 2013)
         ==============================
      Print level        1
      Summary level      1
      Print frequency    1
      Summary frequency  1
general_convex: <class 'casadi.casadi_qpsolver_qcqp.QCQPQPSolver'>
general_convex: <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>
general_convex: <class 'casadi.casadi_qpsolver_nlp.NLPQPSolver'>
general_convex: <class 'casadi.casadi_qpsolver_ooqp.OOQPSolver'>
general_convex: <class 'casadi.casadi_qpsolver_qpoases.QPOasesSolver'>
general_convex: <class 'casadi.casadi_qpsolver_cplex.CplexSolver'>
general_convex: <class 'casadi.casadi_sqic_interface.SQICSolver'>

         ==============================
               SQIC         (Jun 2013)
         ==============================
      Print level        1
      Summary level      1
      Print frequency    1
      Summary frequency  1
general_convex: <class 'casadi.casadi_qpsolver_qcqp.QCQPQPSolver'>

test_badscaling (__main__.QPSolverTests) ... 
qpOASES -- An Implementation of the Online Active Set Strategy.
Copyright (C) 2007-2012 by Hans Joachim Ferreau, Andreas Potschka,
Christian Kirches et al. All rights reserved.

qpOASES is distributed under the terms of the 
GNU Lesser General Public License 2.1 in the hope that it will be 
useful, but WITHOUT ANY WARRANTY; without even the implied warranty 
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
See the GNU Lesser General Public License for more details.

WARNING:   Stepsize is 0.000000e+00


#################   qpOASES  --  QP NO.   1   ##################

    Iter   |    StepLength    |       Info       |   nFX    
 ----------+------------------+------------------+--------- 
       0   |   0.000000e+00   |   REM BND    0   |    49   
       1   |   1.906541e-05   |   REM BND   49   |    48   
       2   |   2.089487e-07   |   REM BND   48   |    47   
       3   |   2.173036e-07   |   REM BND   47   |    46   
       4   |   2.261907e-07   |   REM BND   46   |    45   
       5   |   2.356564e-07   |   REM BND   45   |    44   
       6   |   2.457520e-07   |   REM BND   44   |    43   
       7   |   2.565349e-07   |   REM BND   43   |    42   
       8   |   2.680688e-07   |   REM BND   42   |    41   
       9   |   2.804255e-07   |   REM BND   41   |    40   
      10   |   2.936851e-07   |   REM BND   40   |    39   
      11   |   3.079379e-07   |   REM BND   39   |    38   
      12   |   3.232859e-07   |   REM BND   38   |    37   
      13   |   3.398441e-07   |   REM BND   37   |    36   
      14   |   3.577436e-07   |   REM BND   36   |    35   
      15   |   3.771332e-07   |   REM BND   35   |    34   
      16   |   3.981834e-07   |   REM BND   34   |    33   
      17   |   4.210895e-07   |   REM BND   33   |    32   
      18   |   4.460763e-07   |   REM BND   32   |    31   
      19   |   4.734040e-07   |   REM BND   31   |    30   
      20   |   5.033747e-07   |   REM BND   30   |    29   
      21   |   5.363407e-07   |   REM BND   29   |    28   
      22   |   5.727152e-07   |   REM BND   28   |    27   
      23   |   6.129850e-07   |   REM BND   27   |    26   
      24   |   6.577273e-07   |   REM BND   26   |    25   
      25   |   7.076301e-07   |   REM BND   25   |    24   
      26   |   7.635190e-07   |   REM BND   24   |    23   
      27   |   8.263918e-07   |   REM BND   23   |    22   
      28   |   8.974630e-07   |   REM BND   22   |    21   
      29   |   9.782232e-07   |   REM BND   21   |    20   
      30   |   1.070518e-06   |   REM BND   20   |    19   
      31   |   1.176654e-06   |   REM BND   19   |    18   
      32   |   1.299545e-06   |   REM BND   18   |    17   
      33   |   1.442915e-06   |   REM BND   17   |    16   
      34   |   1.611582e-06   |   REM BND   16   |    15   
      35   |   1.811869e-06   |   REM BND   15   |    14   
      36   |   2.052211e-06   |   REM BND   14   |    13   
      37   |   2.344048e-06   |   REM BND   13   |    12   
      38   |   2.703228e-06   |   REM BND   12   |    11   
      39   |   3.152195e-06   |   REM BND   11   |    10   
      40   |   3.723601e-06   |   REM BND   10   |     9   
      41   |   4.466417e-06   |   REM BND    9   |     8   
      42   |   5.456825e-06   |   REM BND    8   |     7   
      43   |   6.818617e-06   |   REM BND    7   |     6   
      44   |   8.764001e-06   |   REM BND    6   |     5   
      45   |   1.168202e-05   |   REM BND    5   |     4   
      46   |   1.635074e-05   |   REM BND    4   |     3   
      47   |   2.452071e-05   |   REM BND    3   |     2   
      48   |   4.085978e-05   |   REM BND    2   |     1   
      49   |   8.170323e-05   |   REM BND    1   |     0   
      50   |   1.000000e+00   |    QP SOLVED     |     0   
ok
test_degenerate_hessian (__main__.QPSolverTests) ... 
qpOASES -- An Implementation of the Online Active Set Strategy.
Copyright (C) 2007-2012 by Hans Joachim Ferreau, Andreas Potschka,
Christian Kirches et al. All rights reserved.

qpOASES is distributed under the terms of the 
GNU Lesser General Public License 2.1 in the hope that it will be 
useful, but WITHOUT ANY WARRANTY; without even the implied warranty 
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
See the GNU Lesser General Public License for more details.



####################   qpOASES  --  QP NO.   1   #####################

    Iter   |    StepLength    |       Info       |   nFX   |   nAC    
 ----------+------------------+------------------+---------+--------- 
       0   |   2.288330e-02   |   ADD CON    0   |     2   |     1   
       1   |   3.222768e-03   |   REM BND    0   |     1   |     1   
       2   |   3.133347e-01   |   REM CON    0   |     1   |     0   
       3   |   1.129944e-01   |   ADD CON    0   |     1   |     1   
       4   |   1.000000e+00   |    QP SOLVED     |     1   |     1   
ok
test_equality (__main__.QPSolverTests) ... ERROR
test_general_convex_dense (__main__.QPSolverTests) ... ERROR
test_general_convex_sparse (__main__.QPSolverTests) ... 
qpOASES -- An Implementation of the Online Active Set Strategy.
Copyright (C) 2007-2012 by Hans Joachim Ferreau, Andreas Potschka,
Christian Kirches et al. All rights reserved.

qpOASES is distributed under the terms of the 
GNU Lesser General Public License 2.1 in the hope that it will be 
useful, but WITHOUT ANY WARRANTY; without even the implied warranty 
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
See the GNU Lesser General Public License for more details.



####################   qpOASES  --  QP NO.   1   #####################

    Iter   |    StepLength    |       Info       |   nFX   |   nAC    
 ----------+------------------+------------------+---------+--------- 
       0   |   1.284916e-01   |   REM BND    1   |     4   |     0   
       1   |   8.205128e-02   |   ADD CON    1   |     4   |     1   
       2   |   1.366224e-01   |   REM BND    0   |     3   |     1   
       3   |   1.000000e+00   |    QP SOLVED     |     3   |     1   
ok
test_general_nonconvex_dense (__main__.QPSolverTests) ... ok
test_linear (__main__.QPSolverTests) ... 
qpOASES -- An Implementation of the Online Active Set Strategy.
Copyright (C) 2007-2012 by Hans Joachim Ferreau, Andreas Potschka,
Christian Kirches et al. All rights reserved.

qpOASES is distributed under the terms of the 
GNU Lesser General Public License 2.1 in the hope that it will be 
useful, but WITHOUT ANY WARRANTY; without even the implied warranty 
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
See the GNU Lesser General Public License for more details.



####################   qpOASES  --  QP NO.   1   #####################

    Iter   |    StepLength    |       Info       |   nFX   |   nAC    
 ----------+------------------+------------------+---------+--------- 
       0   |   5.432101e-07   |   ADD CON    0   |     1   |     1   
       1   |   1.818128e-02   |   ADD CON    1   |     1   |     1   
       2   |   3.508772e-02   |   REM BND    1   |     0   |     1   
WARNING:   Stepsize is 0.0000000000000000e+00
       3   |   0.000000e+00   |   ADD CON    0   |     0   |     2   
       4   |   1.000000e+00   |    LP SOLVED     |     0   |     2   
ok
test_linear2 (__main__.QPSolverTests) ... 
qpOASES -- An Implementation of the Online Active Set Strategy.
Copyright (C) 2007-2012 by Hans Joachim Ferreau, Andreas Potschka,
Christian Kirches et al. All rights reserved.

qpOASES is distributed under the terms of the 
GNU Lesser General Public License 2.1 in the hope that it will be 
useful, but WITHOUT ANY WARRANTY; without even the implied warranty 
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
See the GNU Lesser General Public License for more details.



####################   qpOASES  --  QP NO.   1   #####################

    Iter   |    StepLength    |       Info       |   nFX   |   nAC    
 ----------+------------------+------------------+---------+--------- 
       0   |   5.432086e-07   |   ADD CON    0   |     1   |     1   
       1   |   1.000000e+00   |    LP SOLVED     |     1   |     1   
ok
test_no_A (__main__.QPSolverTests) ... 
qpOASES -- An Implementation of the Online Active Set Strategy.
Copyright (C) 2007-2012 by Hans Joachim Ferreau, Andreas Potschka,
Christian Kirches et al. All rights reserved.

qpOASES is distributed under the terms of the 
GNU Lesser General Public License 2.1 in the hope that it will be 
useful, but WITHOUT ANY WARRANTY; without even the implied warranty 
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
See the GNU Lesser General Public License for more details.

WARNING:   Stepsize is 0.000000e+00


#################   qpOASES  --  QP NO.   1   ##################

    Iter   |    StepLength    |       Info       |   nFX    
 ----------+------------------+------------------+--------- 
       0   |   0.000000e+00   |   REM BND    0   |     1   
       1   |   5.263158e-02   |   REM BND    1   |     0   
       2   |   1.000000e+00   |   ADD BND    0   |     0   
ok
test_no_inequality (__main__.QPSolverTests) ... 
qpOASES -- An Implementation of the Online Active Set Strategy.
Copyright (C) 2007-2012 by Hans Joachim Ferreau, Andreas Potschka,
Christian Kirches et al. All rights reserved.

qpOASES is distributed under the terms of the 
GNU Lesser General Public License 2.1 in the hope that it will be 
useful, but WITHOUT ANY WARRANTY; without even the implied warranty 
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
See the GNU Lesser General Public License for more details.



####################   qpOASES  --  QP NO.   1   #####################

    Iter   |    StepLength    |       Info       |   nFX   |   nAC    
 ----------+------------------+------------------+---------+--------- 
       0   |   3.301887e-02   |   ADD CON    0   |     1   |     1   
       1   |   7.637349e-03   |   REM BND    0   |     0   |     1   
       2   |   1.517748e-01   |   REM CON    0   |     0   |     0   
       3   |   6.113537e-02   |   ADD CON    0   |     0   |     1   
       4   |   1.000000e+00   |    QP SOLVED     |     0   |     1   
ok
test_redundant (__main__.QPSolverTests) ... 
qpOASES -- An Implementation of the Online Active Set Strategy.
Copyright (C) 2007-2012 by Hans Joachim Ferreau, Andreas Potschka,
Christian Kirches et al. All rights reserved.

qpOASES is distributed under the terms of the 
GNU Lesser General Public License 2.1 in the hope that it will be 
useful, but WITHOUT ANY WARRANTY; without even the implied warranty 
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
See the GNU Lesser General Public License for more details.



####################   qpOASES  --  QP NO.   1   #####################

    Iter   |    StepLength    |       Info       |   nFX   |   nAC    
 ----------+------------------+------------------+---------+--------- 
       0   |   3.083700e-02   |   ADD CON    0   |     2   |     1   
       1   |   5.465221e-03   |   ADD CON    2   |     1   |     2   
       2   |   7.086937e-03   |   REM CON    2   |     1   |     1   
       3   |   5.367687e-04   |   REM BND    1   |     0   |     1   
       4   |   3.987241e-04   |   ADD CON    2   |     0   |     2   
       5   |   1.987768e-01   |   REM CON    0   |     0   |     1   
       6   |   7.975274e-02   |   ADD CON    0   |     0   |     2   
       7   |   1.000000e+00   |   ADD CON    1   |     0   |     2   

qpOASES -- An Implementation of the Online Active Set Strategy.
Copyright (C) 2007-2012 by Hans Joachim Ferreau, Andreas Potschka,
Christian Kirches et al. All rights reserved.

qpOASES is distributed under the terms of the 
GNU Lesser General Public License 2.1 in the hope that it will be 
useful, but WITHOUT ANY WARRANTY; without even the implied warranty 
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
See the GNU Lesser General Public License for more details.



####################   qpOASES  --  QP NO.   1   #####################

    Iter   |    StepLength    |       Info       |   nFX   |   nAC    
 ----------+------------------+------------------+---------+--------- 
       0   |   3.083700e-02   |   ADD CON    0   |     2   |     1   
       1   |   1.051282e-02   |   REM BND    2   |     1   |     1   
       2   |   2.557545e-03   |   REM BND    1   |     0   |     1   
       3   |   9.612852e-03   |   ADD CON    1   |     0   |     2   
       4   |   1.987768e-01   |   REM CON    0   |     0   |     1   
       5   |   4.819486e-02   |   ADD CON    2   |     0   |     2   
       6   |   2.579365e-01   |   REM CON    1   |     0   |     1   
       7   |   1.665812e-02   |   ADD CON    0   |     0   |     2   
       8   |   1.000000e+00   |   ADD CON    1   |     0   |     2   

qpOASES -- An Implementation of the Online Active Set Strategy.
Copyright (C) 2007-2012 by Hans Joachim Ferreau, Andreas Potschka,
Christian Kirches et al. All rights reserved.

qpOASES is distributed under the terms of the 
GNU Lesser General Public License 2.1 in the hope that it will be 
useful, but WITHOUT ANY WARRANTY; without even the implied warranty 
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
See the GNU Lesser General Public License for more details.



####################   qpOASES  --  QP NO.   1   #####################

    Iter   |    StepLength    |       Info       |   nFX   |   nAC    
 ----------+------------------+------------------+---------+--------- 
       0   |   3.083700e-02   |   ADD CON    0   |     2   |     1   
       1   |   1.051282e-02   |   REM BND    2   |     1   |     1   
       2   |   2.557545e-03   |   REM BND    1   |     0   |     1   
       3   |   9.612852e-03   |   ADD CON    1   |     0   |     2   
       4   |   1.987768e-01   |   REM CON    0   |     0   |     1   
       5   |   7.938585e-02   |   ADD CON    0   |     0   |     2   
       6   |   1.000000e+00   |   ADD CON    2   |     0   |     2   
ok
test_scalar (__main__.QPSolverTests) ... 
qpOASES -- An Implementation of the Online Active Set Strategy.
Copyright (C) 2007-2012 by Hans Joachim Ferreau, Andreas Potschka,
Christian Kirches et al. All rights reserved.

qpOASES is distributed under the terms of the 
GNU Lesser General Public License 2.1 in the hope that it will be 
useful, but WITHOUT ANY WARRANTY; without even the implied warranty 
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
See the GNU Lesser General Public License for more details.



####################   qpOASES  --  QP NO.   1   #####################

    Iter   |    StepLength    |       Info       |   nFX   |   nAC    
 ----------+------------------+------------------+---------+--------- 
       0   |   6.250000e-02   |   ADD CON    0   |     0   |     1   
       1   |   8.571429e-02   |   REM CON    0   |     0   |     0   
       2   |   1.000000e+00   |    QP SOLVED     |     0   |     0   
ok
test_standard_form (__main__.QPSolverTests) ... 
qpOASES -- An Implementation of the Online Active Set Strategy.
Copyright (C) 2007-2012 by Hans Joachim Ferreau, Andreas Potschka,
Christian Kirches et al. All rights reserved.

qpOASES is distributed under the terms of the 
GNU Lesser General Public License 2.1 in the hope that it will be 
useful, but WITHOUT ANY WARRANTY; without even the implied warranty 
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
See the GNU Lesser General Public License for more details.



####################   qpOASES  --  QP NO.   1   #####################

    Iter   |    StepLength    |       Info       |   nFX   |   nAC    
 ----------+------------------+------------------+---------+--------- 
       0   |   5.882353e-02   |   REM BND    1   |     1   |     0   
       1   |   6.798246e-02   |   REM BND    0   |     0   |     0   
       2   |   1.348214e-01   |   ADD CON    0   |     0   |     1   
       3   |   1.000000e+00   |    QP SOLVED     |     0   |     1   
ok
testboundsviol (__main__.QPSolverTests) ... 
qpOASES -- An Implementation of the Online Active Set Strategy.
Copyright (C) 2007-2012 by Hans Joachim Ferreau, Andreas Potschka,
Christian Kirches et al. All rights reserved.

qpOASES is distributed under the terms of the 
GNU Lesser General Public License 2.1 in the hope that it will be 
useful, but WITHOUT ANY WARRANTY; without even the implied warranty 
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
See the GNU Lesser General Public License for more details.


qpOASES -- An Implementation of the Online Active Set Strategy.
Copyright (C) 2007-2012 by Hans Joachim Ferreau, Andreas Potschka,
Christian Kirches et al. All rights reserved.

qpOASES is distributed under the terms of the 
GNU Lesser General Public License 2.1 in the hope that it will be 
useful, but WITHOUT ANY WARRANTY; without even the implied warranty 
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
See the GNU Lesser General Public License for more details.

ok

======================================================================
ERROR: test_equality (__main__.QPSolverTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "qpsolver.py", line 386, in test_equality
    solver.evaluate()
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi_core.py", line 17968, in evaluate
    return _casadi_core.Function_evaluate(self, *args)
RuntimeError: The assertion "lbx.at(i)!=ubx.at(i)" on line 478 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/worhp/worhp_internal.cpp" failed. 
WorhpSolver::evaluate: Worhp cannot handle the case when LBX == UBX.You have that case at non-zero 0 , which has value 0.5.Reformulate your problem by using a parameter for the corresponding variable.


======================================================================
ERROR: test_general_convex_dense (__main__.QPSolverTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "qpsolver.py", line 253, in test_general_convex_dense
    solver.evaluate()
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi_core.py", line 17968, in evaluate
    return _casadi_core.Function_evaluate(self, *args)
RuntimeError: The assertion "!(lbg.at(i)==-inf && ubg.at(i) == inf)" on line 485 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/worhp/worhp_internal.cpp" failed. 
WorhpSolver::evaluate: Worhp cannot handle the case when both LBG and UBG are infinite.You have that case at non-zero 0.Reformulate your problem eliminating the corresponding constraint.


----------------------------------------------------------------------
Ran 14 tests in 0.862s

FAILED (errors=2)

==============================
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
22. lpsolver.py
Memory leak: lost 88 bytes
==============================

==30573==    by 0x5B94E9: PyImport_ExecCodeModuleEx (import.c:709)
==30573==    by 0x5B4A4E: load_source_module.39191 (import.c:1099)
==30573==    by 0x55DF0E: import_submodule.39245 (import.c:2700)
==30573==    by 0x4C0EE4: ensure_fromlist.39250 (import.c:2606)
==30573==    by 0x55ED4F: PyImport_ImportModuleLevel (import.c:2269)
==30573==    by 0x568236: builtin___import__.32994 (bltinmodule.c:49)
==30573==    by 0x4E9A8A: PyEval_CallObjectWithKeywords (abstract.c:2529)
==30573==  Address 0x82df020 is 0 bytes inside a block of size 96 free'd
==30573==    at 0x4C2870C: free (vg_replace_malloc.c:468)
==30573==    by 0x53A2B4: list_dealloc.16843 (listobject.c:311)
==30573==    by 0x508952: PyEval_EvalFrameEx (ceval.c:1137)
==30573==    by 0x576210: PyEval_EvalCodeEx (ceval.c:3252)
==30573==    by 0x508C52: PyEval_EvalFrameEx (ceval.c:4116)
==30573==    by 0x576F9B: PyEval_EvalCode (ceval.c:3252)
==30573==    by 0x5B94E9: PyImport_ExecCodeModuleEx (import.c:709)
==30573==    by 0x5B4A4E: load_source_module.39191 (import.c:1099)
==30573==    by 0x55DF0E: import_submodule.39245 (import.c:2700)
==30573==    by 0x4C0EE4: ensure_fromlist.39250 (import.c:2606)
==30573==    by 0x55ED4F: PyImport_ImportModuleLevel (import.c:2269)
==30573==    by 0x568236: builtin___import__.32994 (bltinmodule.c:49)
==30573== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   fun:do_string_format.23051
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCode
   fun:PyImport_ExecCodeModuleEx
   fun:load_source_module.39191
   fun:import_submodule.39245
   fun:ensure_fromlist.39250
   fun:PyImport_ImportModuleLevel
   fun:builtin___import__.32994
   fun:PyEval_CallObjectWithKeywords
}
test_all (__main__.LPSolverTests) ... ok
test_bounds (__main__.LPSolverTests) ... ok
testboundsviol (__main__.LPSolverTests) ... ok

----------------------------------------------------------------------
Ran 3 tests in 4.310s

OK
==30573== 
==30573== HEAP SUMMARY:
==30573==     in use at exit: 9,115,353 bytes in 6,209 blocks
==30573==   total heap usage: 67,345 allocs, 61,136 frees, 56,120,886 bytes allocated
==30573== 
==30573== 88 bytes in 1 blocks are definitely lost in loss record 1,272 of 1,746
==30573==    at 0x4C274A0: malloc (vg_replace_malloc.c:291)
==30573==    by 0x400C991: _dl_map_object_deps (dl-deps.c:599)
==30573==    by 0x40129CB: dl_open_worker (dl-open.c:272)
==30573==    by 0x400E7B3: _dl_catch_error (dl-error.c:177)
==30573==    by 0x401238A: _dl_open (dl-open.c:661)
==30573==    by 0x505002A: dlopen_doit (dlopen.c:66)
==30573==    by 0x400E7B3: _dl_catch_error (dl-error.c:177)
==30573==    by 0x50505DC: _dlerror_run (dlerror.c:163)
==30573==    by 0x50500C0: dlopen@@GLIBC_2.2.5 (dlopen.c:87)
==30573==    by 0xC997550: casadi::PluginInterface<casadi::QPSolverInternal>::loadPlugin(std::string const&) (plugin_interface.hpp:101)
==30573==    by 0xC997D6F: casadi::PluginInterface<casadi::QPSolverInternal>::getPlugin(std::string const&) (plugin_interface.hpp:145)
==30573==    by 0xC995C86: casadi::QPSolver::QPSolver(std::string const&, casadi::QPStructIOSchemeVector<casadi::Sparsity> const&) (qp_solver.cpp:60)
==30573== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   match-leak-kinds: definite
   fun:malloc
   fun:_dl_map_object_deps
   fun:dl_open_worker
   fun:_dl_catch_error
   fun:_dl_open
   fun:dlopen_doit
   fun:_dl_catch_error
   fun:_dlerror_run
   fun:dlopen@@GLIBC_2.2.5
   fun:_ZN6casadi15PluginInterfaceINS_16QPSolverInternalEE10loadPluginERKSs
   fun:_ZN6casadi15PluginInterfaceINS_16QPSolverInternalEE9getPluginERKSs
   fun:_ZN6casadi8QPSolverC1ERKSsRKNS_22QPStructIOSchemeVectorINS_8SparsityEEE
}
==30573== LEAK SUMMARY:
==30573==    definitely lost: 88 bytes in 1 blocks
==30573==    indirectly lost: 0 bytes in 0 blocks
==30573==      possibly lost: 169,866 bytes in 114 blocks
==30573==    still reachable: 8,889,927 bytes in 4,938 blocks
==30573==         suppressed: 55,472 bytes in 1,156 blocks
==30573== Reachable blocks (those to which a pointer was found) are not shown.
==30573== To see them, rerun with: --leak-check=full --show-leak-kinds=all
==30573== 
==30573== For counts of detected and suppressed errors, rerun with: -v
==30573== ERROR SUMMARY: 31 errors from 28 contexts (suppressed: 3026 from 1136)

==============================
23. ad.py
24. socpsolver.py
25. sx.py
26. mx_jacobian_sparsity.py
Ran 26 tests, 2 fails.
make: *** [unittests_py] Error 1

```
