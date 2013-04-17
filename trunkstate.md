The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was d663c795dd2fcbb4c6505b0d6d5f1328c8d03983, changelist . 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" # No memory checks
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
In python, qpsolver.py failed:
==============================
returncode:  -11
Badly scaled problem

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
 Ipopt is released as open source code under the Eclipse Public License (EPL).
         For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

This is Ipopt version 3.10.1, running with linear solver ma27.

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
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
Degenerate hessian
degenerate hessian: <class 'casadi.casadi.NLPQPSolver'>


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
.
==============================
04. typemaps.py
In python, typemaps.py failed:
==============================
returncode:  -11
Generic type
Generic type 2
Generic type 3
Typemap array -> DMatrix
DMatrix -> DMatrix
crs_matrix -> DMatrix
Casting DMatrix to MX
Casting DMatrix to MX
Casting DMatrix to SXMatrix
Casting DMatrix to SXMatrix

..........
==============================
05. sparsity.py
06. symbolic.py
In python, symbolic.py failed:
==============================
returncode:  -11


==============================
07. sdp.py
08. implicitfunction.py
09. integration.py
In python, integration.py failed:
==============================
returncode:  -11
Will test these integrators:
CVodesIntegrator  :  ['ode']
IdasIntegrator  :  ['dae', 'ode']
CollocationIntegrator  :  ['dae', 'ode']
Extensive integrator tests
CVodesIntegrator


==============================
10. simulator.py
In python, simulator.py failed:
==============================
returncode:  -11
ControlSimulator: inputs
CVodes integration: outputs
Simulator inputs

...
==============================
11. typemaps_futurediv.py
In python, typemaps_futurediv.py failed:
==============================
returncode:  -11
Auto conversion DMatrix
Auto conversion MX

.
==============================
12. matrix.py
In python, matrix.py failed:
==============================
returncode:  -11
IMatrix IMatrix index
IMatrix IMatrix index assignment
IMatrix combined with slice
IMatrix combined with slice assignment
IMatrix
IMatrix operations
blkdiag

........
==============================
13. ocp.py
In python, ocp.py failed:
==============================
returncode:  -11
CasADi multiple shooting class: simple example

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
 Ipopt is released as open source code under the Eclipse Public License (EPL).
         For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

This is Ipopt version 3.10.1, running with linear solver ma57.

Starting derivative checker for first derivatives.

* jac_g [    0,    1] =  3.0901699719426801e-01 v  ~  3.0452611543552166e-01  [ 4.491e-03]
* jac_g [    1,    1] =  9.5105651582657824e-01 v  ~  9.5461079041569974e-01  [ 3.554e-03]
* jac_g [    2,    1] = -1.6054830275616917e-02 v  ~ -1.4888890120801079e-02  [ 1.166e-03]

Derivative checker detected 3 error(s).

Number of nonzeros in equality constraint Jacobian...:      291
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        0

Total number of variables............................:       80
                     variables with only lower bounds:        0
                variables with lower and upper bounds:       20
                     variables with only upper bounds:        0
Total number of equality constraints.................:       60
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0 -0.0000000e+00 9.51e-01 1.06e-01   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.9449045e-02 3.17e-08 2.40e-01  -6.0 1.00e+00    -  9.31e-01 1.00e+00h  1
   2 -2.2831152e-01 1.99e-08 2.17e-01  -2.0 2.15e-01    -  9.29e-01 1.00e+00f  1
   3 -3.0854450e+00 1.74e-08 1.64e-01  -1.0 3.12e+01    -  2.42e-01 9.15e-02f  1
   4 -3.6573240e+00 1.30e-08 2.87e-02  -1.8 1.66e+00    -  8.25e-01 3.44e-01f  1
   5 -3.9723497e+00 1.47e-08 2.02e-04  -2.7 6.30e-01    -  9.93e-01 9.43e-01f  1
   6 -3.9928031e+00 3.43e-10 2.04e-02  -8.8 2.06e-02    -  9.87e-01 1.00e+00f  1
   7 -3.9985294e+00 5.33e-10 2.17e-09  -6.0 4.34e-02    -  1.00e+00 4.85e-01f  1
   8 -4.0000000e+00 7.91e-12 1.38e-10 -10.4 1.47e-03    -  9.99e-01 1.00e+00f  1
   9 -4.0000003e+00 9.99e-15 2.04e-12 -11.0 2.85e-07    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 9

                                   (scaled)                 (unscaled)
Objective...............:  -4.0000002696594796e+00   -4.0000002696594796e+00
Dual infeasibility......:   2.0365861774784833e-12    2.0365861774784833e-12
Constraint violation....:   9.9920072216264089e-15    9.9920072216264089e-15
Complementarity.........:   1.0000034549767129e-11    1.0000034549767129e-11
Overall NLP error.......:   1.0000034549767129e-11    1.0000034549767129e-11


Number of objective function evaluations             = 10
Number of objective gradient evaluations             = 10
Number of equality constraint evaluations            = 10
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 10
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.576
Total CPU secs in NLP function evaluations           =      0.224

EXIT: Optimal Solution Found.
time spent in eval_f: 0.01 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0.63 s.
time spent in eval_jac_g: 0.24 s.
time spent in eval_h: 0 s.
time spent in main loop: 0.9 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
CasADi multiple shooting class
JModelica XML parsing
Warning: Skipped TiXmlNode::DECLARATION

...
==============================
14. mx.py
15. nlp.py
In python, nlp.py failed:
==============================
returncode:  -11
Will test IpoptSolver
Will test SQPMethod
trivial <class 'casadi.casadi.IpoptSolver'>

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
 Ipopt is released as open source code under the Eclipse Public License (EPL).
         For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
trivial <class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               1
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         1
Number of nonzeros in Lagrangian Hessian:          1

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 2.00e+00 0.00e+00      -  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   0  0.0000000e+00 0.00e+00 1.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.8367347e+00 0.00e+00 3.60e-02  -1.0 1.43e+00    -  8.74e-01 1.00e+00f  1
   2 -1.9992385e+00 0.00e+00 2.78e-17  -1.0 5.32e-01    -  1.00e+00 1.00e+00f  1
   3 -1.9999981e+00 0.00e+00 4.68e-17  -1.7 3.71e-02    -  1.00e+00 1.00e+00f  1
   4 -2.0000000e+00 0.00e+00 3.74e-17  -3.8 1.93e-03    -  1.00e+00 1.00e+00f  1
   5 -2.0000000e+00 0.00e+00 3.20e-17  -5.7 1.42e-05    -  1.00e+00 1.00e+00f  1
   6 -2.0000000e+00 0.00e+00 1.18e-17  -8.6 1.54e-07    -  1.00e+00 1.00e+00f  1
   7 -2.0000000e+00 0.00e+00 1.75e-17 -12.9 2.09e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -2.0000000000000000e+00   -2.0000000000000000e+00
Dual infeasibility......:   1.7512659663641619e-17    1.7512659663641619e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544309367384073e-13    1.2544309367384073e-13
Overall NLP error.......:   1.2544309367384073e-13    1.2544309367384073e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   1  3.600000e-01 0.00e+00 1.20e+00 2.00e+00      -  2 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   0  0.0000000e+00 0.00e+00 6.00e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.5010870e-01 0.00e+00 5.48e-03  -1.0 5.01e-01    -  9.45e-01 1.00e+00f  1
   2 -3.5999863e-01 0.00e+00 4.34e-17  -1.0 1.01e-01    -  1.00e+00 1.00e+00f  1
   3 -3.6000000e-01 0.00e+00 1.01e-16  -2.5 1.11e-03    -  1.00e+00 1.00e+00f  1
   4 -3.6000000e-01 0.00e+00 1.02e-17  -3.8 5.64e-05    -  1.00e+00 1.00e+00f  1
   5 -3.6000000e-01 0.00e+00 5.72e-17  -5.7 3.00e-06    -  1.00e+00 1.00e+00f  1
   6 -3.6000000e-01 0.00e+00 4.01e-18  -8.6 3.72e-08    -  1.00e+00 1.00e+00f  1
   7 -3.6000000e-01 0.00e+00 3.86e-17 -12.9 5.06e-11    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -3.5999999999998994e-01   -3.5999999999998994e-01
Dual infeasibility......:   3.8615521723972523e-17    3.8615521723972523e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544304235769161e-13    1.2544304235769161e-13
Overall NLP error.......:   1.2544304235769161e-13    1.2544304235769161e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2  6.520428e-30 0.00e+00 3.86e-17 6.00e-01      -  1 

CasADi::SQPMethod: Convergence achieved after 2 iterations.
trivial <class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
trivial <class 'casadi.casadi.SQPMethod'>

CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 

==============================
16. vectortools.py
17. fx.py
In python, fx.py failed:
==============================
returncode:  -11
MXFunctionSeed
Parallelizer
Parallelizer
MX parallel call

.CasADi warning: "OpenMP parallelization is not available, switching to serial mode. Recompile CasADi setting the option WITH_OPENMP to ON." issued  on line 58 of file "/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/parallelizer_internal.cpp". 
.CasADi warning: "OpenMP parallelization is not available, switching to serial mode. Recompile CasADi setting the option WITH_OPENMP to ON." issued  on line 58 of file "/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/parallelizer_internal.cpp". 
...
==============================
18. ad.py
In python, ad.py failed:
==============================
returncode:  -11


==============================
19. sx.py
In python, sx.py failed:
==============================
returncode:  -11
SXFunction evaluation
SXFunction jacobian evaluation
SXFunction evalution + forward and adjoint seeds

.
==============================
20. mx_jacobian_sparsity.py
Ran 20 tests, 12 fails.
make: *** [unittests_py] Error 1

```
