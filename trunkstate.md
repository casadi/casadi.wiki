The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was []. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py symbolic.py" -memcheck
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
In python, qpsolver.py failed:
==============================
returncode:  1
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
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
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
 Opened license file /opt/worhp/worhp.lic
 This module 'worhp' is licensed for versions <= 2.0 to:
   Attila Kozma
   KU Leuven, ESAT
   on host 'moinette' until 28.02.2013

 LICENSED FOR NON-PROFIT, ACADEMIC OR INSTRUCTIONAL USE.
 YOU ARE NOT PERMITTED TO USE THIS LICENSE COMMERCIALLY.

 
 -------------------------------------------------------
     This is WORHP 1.0-r1853, the ESA NLP-solver,
   developed by University of Bremen and UniBW Munich.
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
 LA solver    MA57 (Refine 10)      LA tolerance  1.00E-12
 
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
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
Degenerate hessian
degenerate hessian: <class 'casadi.casadi.NLPQPSolver'>
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   4 -3.8372142e+01 0.00e+00 3.50e-16  -2.5 4.63e-02    -  1.00e+00 1.00e+00f  1
   5 -3.8374850e+01 0.00e+00 9.30e-16  -3.8 1.08e-03    -  1.00e+00 1.00e+00f  1
   6 -3.8374998e+01 1.78e-15 3.49e-16  -5.7 5.94e-05    -  1.00e+00 1.00e+00f  1
   7 -3.8375000e+01 1.78e-15 6.06e-17  -8.6 7.37e-07    -  1.00e+00 1.00e+00f  1
   8 -3.8375000e+01 1.78e-15 2.94e-16 -12.9 1.00e-09    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -3.8375000249999871e+01   -3.8375000249999871e+01
Dual infeasibility......:   2.9447940467491527e-16    2.9447940467491527e-16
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
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
degenerate hessian: <class 'casadi.casadi.NLPQPSolver'>
 Opened license file /opt/worhp/worhp.lic
 This module 'worhp' is licensed for versions <= 2.0 to:
   Attila Kozma
   KU Leuven, ESAT
   on host 'moinette' until 28.02.2013

 LICENSED FOR NON-PROFIT, ACADEMIC OR INSTRUCTIONAL USE.
 YOU ARE NOT PERMITTED TO USE THIS LICENSE COMMERCIALLY.

 
 -------------------------------------------------------
     This is WORHP 1.0-r1853, the ESA NLP-solver,
   developed by University of Bremen and UniBW Munich.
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
 LA solver    MA57 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   4]  0.0000000000E+00  5.0000000000E-01  3.8334062308E+00  Uin  0.000E+00  1.000E+00  4.975E+00  0.000E+00
 [   1|   4] -3.4755017563E+01  2.8599345114E-13  4.4974432830E-01  Ufn  1.000E+00  1.000E+00  1.078E+01  0.000E+00
 [   2|  21] -3.8370696742E+01  1.7763568394E-15  4.8730243698E-02  Ufn  1.000E+00  1.000E+00  1.688E+00  0.000E+00
 [   3|   5] -3.8374909018E+01  1.7763568394E-15  1.3934442639E-05  Ufa  1.000E+00  1.100E+01  5.014E-02  4.000E-03
 [   4|   1] -3.8375000000E+01  0.0000000000E+00  4.4487316982E-09  Ufa  1.000E+00  9.723E+00  8.515E-03  4.000E-03
 [   5|   1] -3.8375000000E+01  0.0000000000E+00  3.7491402738E-13  Ufo  1.000E+00  9.282E+00  1.604E-05  4.000E-03
 
 Final values after iteration 5:
 Final objective value ............. -3.8375000000E+01
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  3.7491402738E-13
 Successful termination: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
degenerate hessian: <class 'casadi.casadi.OOQPSolver'>
degenerate hessian: <class 'casadi.casadi.QPOasesSolver'>
degenerate hessian: <class 'casadi.casadi.CplexSolver'>
Regression 452 test: equality constraints give wrong multipliers
equality: <class 'casadi.casadi.NLPQPSolver'>
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   7 -7.4375001e+00 0.00e+00 2.76e-11 -12.9 1.25e-09    -  9.99e-01 1.00e+00h  1
   8 -7.4375001e+00 0.00e+00 8.88e-16 -12.9 3.24e-12    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -7.4375000874997479e+00   -7.4375000874997479e+00
Dual infeasibility......:   8.8817841970012523e-16    8.8817841970012523e-16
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
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   1 -8.4000000e+00 0.00e+00 4.44e-16  -1.0 2.80e+00    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 1

                                   (scaled)                 (unscaled)
Objective...............:  -8.4000000000000004e+00   -8.4000000000000004e+00
Dual infeasibility......:   4.4408920985006262e-16    4.4408920985006262e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   0.0000000000000000e+00    0.0000000000000000e+00
Overall NLP error.......:   4.4408920985006262e-16    4.4408920985006262e-16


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
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
equality: <class 'casadi.casadi.NLPQPSolver'>
 Opened license file /opt/worhp/worhp.lic
 This module 'worhp' is licensed for versions <= 2.0 to:
   Attila Kozma
   KU Leuven, ESAT
   on host 'moinette' until 28.02.2013

 LICENSED FOR NON-PROFIT, ACADEMIC OR INSTRUCTIONAL USE.
 YOU ARE NOT PERMITTED TO USE THIS LICENSE COMMERCIALLY.

 Warning (CheckInput): Initial guess violated the box constraints.
 
 -------------------------------------------------------
     This is WORHP 1.0-r1853, the ESA NLP-solver,
   developed by University of Bremen and UniBW Munich.
   Usage of WORHP is subject to terms and conditions.
     Visit http://www.worhp.de for more information.
 -------------------------------------------------------
 
 Total number of variables ........................        2
                    variables with lower bound only        1
               variables with lower and upper bound        1
                    variables with upper bound only        0
 Total number of box constraints ..................        3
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
 LA solver    MA57 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   6] -8.7500000000E-01  0.0000000000E+00  1.2501313183E+00  Ufn  0.000E+00  1.732E+00  1.250E+00  4.001E-03
 [   1|   4] -7.4375000000E+00  0.0000000000E+00  4.4117647067E-02  Ufn  1.000E+00  1.732E+00  1.250E+00  4.001E-03
 [   2|  14] -7.4375000000E+00  0.0000000000E+00  9.6586044483E-13  Ufo  1.000E+00  1.109E+01  1.936E-12  4.001E-03
 
 Final values after iteration 2:
 Final objective value ............. -7.4375000000E+00
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  9.6586044483E-13
 Successful termination: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
 Opened license file /opt/worhp/worhp.lic
 This module 'worhp' is licensed for versions <= 2.0 to:
   Attila Kozma
   KU Leuven, ESAT
   on host 'moinette' until 28.02.2013

 LICENSED FOR NON-PROFIT, ACADEMIC OR INSTRUCTIONAL USE.
 YOU ARE NOT PERMITTED TO USE THIS LICENSE COMMERCIALLY.

 
 -------------------------------------------------------
     This is WORHP 1.0-r1853, the ESA NLP-solver,
   developed by University of Bremen and UniBW Munich.
   Usage of WORHP is subject to terms and conditions.
     Visit http://www.worhp.de for more information.
 -------------------------------------------------------
 
 Total number of variables ........................        2
                    variables with lower bound only        0
               variables with lower and upper bound        0
                    variables with upper bound only        0
 Total number of box constraints ..................        0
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
 LA solver    MA57 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   4]  0.0000000000E+00  2.0000000000E+00  2.9999129006E+00  Uin  0.000E+00  1.000E+00  3.162E+00  0.000E+00
 [   1|   3] -8.3945956618E+00  2.0006218904E-13  6.0373328792E-02  Ufn  1.000E+00  1.000E+00  1.616E+00  0.000E+00
 [   2|   3] -8.3999675479E+00  0.0000000000E+00  4.5992353174E-05  Ufa  1.000E+00  7.134E+00  6.066E-02  0.000E+00
 [   3|   1] -8.3999999998E+00  0.0000000000E+00  8.9184543082E-09  Ufa  1.000E+00  6.041E+00  5.083E-03  0.000E+00
 [   4|   1] -8.4000000000E+00  0.0000000000E+00  1.1099291358E-16  Ufo  1.000E+00  5.778E+00  1.179E-05  4.000E-03
 
 Final values after iteration 4:
 Final objective value ............. -8.4000000000E+00
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  1.1099291358E-16
 Successful termination: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
equality: <class 'casadi.casadi.OOQPSolver'>
Convex dense QP with solvers: [<class 'casadi.casadi.NLPQPSolver'>, <class 'casadi.casadi.NLPQPSolver'>, <class 'casadi.casadi.OOQPSolver'>, <class 'casadi.casadi.QPOasesSolver'>, <class 'casadi.casadi.CplexSolver'>]
general_convex: <class 'casadi.casadi.NLPQPSolver'>
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   8 -8.2222223e+00 0.00e+00 1.21e-16 -12.9 6.11e-09    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.2222222933330826e+00   -8.2222222933330826e+00
Dual infeasibility......:   1.2073935938147919e-16    1.2073935938147919e-16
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
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   8 -5.9999516e+00 0.00e+00 1.84e-11  -5.7 6.78e-03    -  1.00e+00 1.00e+00f  1
   9 -5.9999861e+00 0.00e+00 1.84e-11  -5.7 3.17e-03    -  1.00e+00 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -5.9999947e+00 0.00e+00 1.84e-11  -5.7 1.52e-03    -  1.00e+00 1.00e+00f  1
  11 -5.9999992e+00 0.00e+00 3.20e-05  -8.6 8.84e-04    -  1.00e+00 9.97e-01f  1
  12 -5.9999998e+00 0.00e+00 2.52e-14  -8.6 4.45e-04    -  1.00e+00 1.00e+00f  1
  13 -6.0000000e+00 0.00e+00 2.53e-14  -8.6 2.21e-04    -  1.00e+00 1.00e+00f  1
  14 -6.0000000e+00 0.00e+00 2.55e-14  -8.6 1.09e-04    -  1.00e+00 1.00e+00f  1
  15 -6.0000000e+00 0.00e+00 2.54e-14  -8.6 5.23e-05    -  1.00e+00 1.00e+00h  1
In iteration 15, 1 Slack too small, adjusting variable bound
  16 -6.0000000e+00 0.00e+00 3.84e-08 -12.9 3.11e-05    -  1.00e+00 1.00e+00f  1
  17 -6.0000000e+00 0.00e+00 1.34e-15 -12.9 1.55e-05    -  1.00e+00 1.00e+00h  1
  18 -6.0000000e+00 0.00e+00 8.76e-16 -12.9 7.77e-06    -  1.00e+00 1.00e+00h  1
  19 -6.0000000e+00 0.00e+00 6.54e-16 -12.9 3.88e-06    -  1.00e+00 1.00e+00h  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  20 -6.0000000e+00 0.00e+00 6.78e-16 -12.9 1.94e-06    -  1.00e+00 1.00e+00h  1
  21 -6.0000000e+00 0.00e+00 1.10e-15 -12.9 9.62e-07    -  1.00e+00 1.00e+00f  1
  22 -6.0000000e+00 0.00e+00 1.12e-15 -12.9 4.67e-07    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 22

                                   (scaled)                 (unscaled)
Objective...............:  -6.0000000399996907e+00   -6.0000000399996907e+00
Dual infeasibility......:   1.1224208274651505e-15    1.1224208274651505e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   6.0955943061149579e-13    6.0955943061149579e-13
Overall NLP error.......:   6.0955943061149579e-13    6.0955943061149579e-13


Number of objective function evaluations             = 23
Number of objective gradient evaluations             = 23
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 23
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.012
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0.03 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   6 -9.3333297e+00 0.00e+00 1.85e-11  -5.7 1.46e-04    -  1.00e+00 1.00e+00f  1
   7 -9.3333334e+00 0.00e+00 2.54e-14  -8.6 1.39e-06    -  1.00e+00 1.00e+00f  1
   8 -9.3333334e+00 0.00e+00 9.54e-16 -12.9 1.88e-09    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -9.3333334266664156e+00   -9.3333334266664156e+00
Dual infeasibility......:   9.5405721905059966e-16    9.5405721905059966e-16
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
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   1 -1.2759999e+00 0.00e+00 5.15e+00  -1.0 3.99e-01    -  1.42e-01 1.00e+00f  1
   2 -3.0174589e+01 0.00e+00 5.10e+00  -1.0 5.46e+01    -  9.44e-03 1.73e-01f  1
   3 -3.0885795e+01 0.00e+00 3.91e+00  -1.0 2.08e+00    -  2.32e-01 2.26e-01f  1
   4 -3.9811108e+01 0.00e+00 0.00e+00  -1.0 2.64e+01    -  1.00e+00 3.41e-01f  1
   5 -3.9957908e+01 0.00e+00 0.00e+00  -1.7 8.21e-02    -  1.00e+00 1.00e+00f  1
   6 -3.9999647e+01 0.00e+00 0.00e+00  -3.8 2.50e-02    -  1.00e+00 1.00e+00f  1
   7 -3.9999997e+01 0.00e+00 0.00e+00  -5.7 2.15e-04    -  1.00e+00 1.00e+00f  1
   8 -4.0000000e+01 0.00e+00 0.00e+00  -8.6 2.15e-06    -  1.00e+00 1.00e+00f  1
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
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
general_convex: <class 'casadi.casadi.NLPQPSolver'>
 Opened license file /opt/worhp/worhp.lic
 This module 'worhp' is licensed for versions <= 2.0 to:
   Attila Kozma
   KU Leuven, ESAT
   on host 'moinette' until 28.02.2013

 LICENSED FOR NON-PROFIT, ACADEMIC OR INSTRUCTIONAL USE.
 YOU ARE NOT PERMITTED TO USE THIS LICENSE COMMERCIALLY.

 
 -------------------------------------------------------
     This is WORHP 1.0-r1853, the ESA NLP-solver,
   developed by University of Bremen and UniBW Munich.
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
 LA solver    MA57 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   6]  0.0000000000E+00  0.0000000000E+00  1.3333513215E+00  Ufn  0.000E+00  1.732E+00  1.491E+00  0.000E+00
 [   1|   4] -8.2222222222E+00  0.0000000000E+00  4.5405405408E-02  Ufn  1.000E+00  1.814E+00  1.491E+00  0.000E+00
 [   2|  13] -8.2222222222E+00  0.0000000000E+00  2.9124570625E-12  Ufa  1.000E+00  1.559E+01  9.632E-12  0.000E+00
 [   3|   1] -8.2222222222E+00  0.0000000000E+00  2.9130331780E-12  Ufa  1.000E+00  1.559E+01  4.010E-15  0.000E+00
 Warning (Worhp): Search Direction Zero.
 [   3|   1] -8.2222222222E+00  0.0000000000E+00  2.9130331780E-12  Ufa  1.000E+00  1.559E+01  2.066E-16  0.000E+00
 
 Final values after iteration 3:
 Final objective value ............. -8.2222222222E+00
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  2.9130331780E-12
 Successful termination: Search direction zero, optimal solution found, maybe not to the requested accuracy.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
 Opened license file /opt/worhp/worhp.lic
 This module 'worhp' is licensed for versions <= 2.0 to:
   Attila Kozma
   KU Leuven, ESAT
   on host 'moinette' until 28.02.2013

 LICENSED FOR NON-PROFIT, ACADEMIC OR INSTRUCTIONAL USE.
 YOU ARE NOT PERMITTED TO USE THIS LICENSE COMMERCIALLY.

 
 -------------------------------------------------------
     This is WORHP 1.0-r1853, the ESA NLP-solver,
   developed by University of Bremen and UniBW Munich.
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
 LA solver    MA57 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   6]  0.0000000000E+00  0.0000000000E+00  1.3333513215E+00  Ufn  0.000E+00  1.732E+00  1.491E+00  4.000E-03
 [   1|   7] -5.9999999973E+00  0.0000000000E+00  3.5001143658E-02  Ufn  1.000E+00  2.193E+00  1.414E+00  4.000E-03
 [   2|  20] -5.9999999993E+00  0.0000000000E+00  1.7643773453E-10  Ifa  5.069E-01s 1.563E+01  2.293E-05  8.000E-03
 [   3|   3] -1.0001452333E+00  7.0711194024E-01  6.4066856725E-05  Iia  1.375E+05f 1.194E+01  7.272E-06  1.200E-02
 [   4|   3] -5.9999549537E+00  2.1237066543E-03  2.7382458249E-03  Uin  1.000E+00  1.102E+01  9.970E-01  1.200E-02
 [   5|   2] -5.9999999878E+00  2.4189539261E-12  3.9837123658E-09  Ufa  1.000E+00  1.071E+01  3.053E-03  1.200E-02
 [   6|   1] -5.9999999877E+00  0.0000000000E+00  4.1055956968E-09  Ufa  1.000E+00  1.562E+01  3.249E-07  1.200E-02
 [   7|   1] -5.9999999877E+00  0.0000000000E+00  4.1055956604E-09  Ufa  1.000E+00n 1.562E+01  1.247E-12  1.200E-02
 Warning (Worhp): Search Direction Zero.
 [   7|   1] -5.9999999877E+00  0.0000000000E+00  4.1055956603E-09  Ufa  1.000E+00  1.562E+01  1.247E-16  1.200E-02
 
 Final values after iteration 7:
 Final objective value ............. -5.9999999877E+00
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  4.1055956603E-09
 Successful termination: Search direction zero, optimal solution found, maybe not to the requested accuracy.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0.01 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0.02 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
 Opened license file /opt/worhp/worhp.lic
 This module 'worhp' is licensed for versions <= 2.0 to:
   Attila Kozma
   KU Leuven, ESAT
   on host 'moinette' until 28.02.2013

 LICENSED FOR NON-PROFIT, ACADEMIC OR INSTRUCTIONAL USE.
 YOU ARE NOT PERMITTED TO USE THIS LICENSE COMMERCIALLY.

 
 -------------------------------------------------------
     This is WORHP 1.0-r1853, the ESA NLP-solver,
   developed by University of Bremen and UniBW Munich.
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
 LA solver    MA57 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   6]  0.0000000000E+00  0.0000000000E+00  1.3333513215E+00  Ufn  0.000E+00  1.732E+00  1.491E+00  0.000E+00
 [   1|   4] -9.3333333333E+00  0.0000000000E+00  4.0000000003E-02  Ufn  1.000E+00  6.498E+00  1.491E+00  4.000E-03
 [   2|  13] -9.3333333333E+00  0.0000000000E+00  2.0542298021E-12  Ufa  1.000E+00  1.559E+01  1.932E-12  4.000E-03
 Warning (Worhp): Search Direction Small.
 [   2|   1] -9.3333333333E+00  0.0000000000E+00  2.0542298021E-12  Ufa  1.000E+00  1.559E+01  7.148E-16  4.000E-03
 
 Final values after iteration 2:
 Final objective value ............. -9.3333333333E+00
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  2.0542298021E-12
 Successful termination: Search direction small, optimal solution found, maybe not to the requested accuracy.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
 Opened license file /opt/worhp/worhp.lic
 This module 'worhp' is licensed for versions <= 2.0 to:
   Attila Kozma
   KU Leuven, ESAT
   on host 'moinette' until 28.02.2013

 LICENSED FOR NON-PROFIT, ACADEMIC OR INSTRUCTIONAL USE.
 YOU ARE NOT PERMITTED TO USE THIS LICENSE COMMERCIALLY.

 
 -------------------------------------------------------
     This is WORHP 1.0-r1853, the ESA NLP-solver,
   developed by University of Bremen and UniBW Munich.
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
 LA solver    MA57 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   0]  0.0000000000E+00  0.0000000000E+00  6.0000000000E+00  Ufn  0.000E+00  0.000E+00  0.000E+00  0.000E+00
 [   1|   9] -4.0000000000E+01  0.0000000000E+00  1.3125000023E-01  Ufn  1.000E+00  0.000E+00  7.071E+00  0.000E+00
 [   2|   3] -4.0000000000E+01  0.0000000000E+00  8.2333104390E-14  Ufo  1.000E+00  0.000E+00  6.523E-09  0.000E+00
 
 Final values after iteration 2:
 Final objective value ............. -4.0000000000E+01
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  8.2333104390E-14
 Successful termination: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
general_convex: <class 'casadi.casadi.OOQPSolver'>
general_convex: <class 'casadi.casadi.QPOasesSolver'>
general_convex: <class 'casadi.casadi.CplexSolver'>
Convex sparse QP with solvers: [<class 'casadi.casadi.NLPQPSolver'>, <class 'casadi.casadi.NLPQPSolver'>, <class 'casadi.casadi.OOQPSolver'>, <class 'casadi.casadi.QPOasesSolver'>, <class 'casadi.casadi.CplexSolver'>]
general_convex: <class 'casadi.casadi.NLPQPSolver'>
This is Ipopt version 3.10.1, running with linear solver ma27.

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
Total CPU secs in IPOPT (w/o function evaluations)   =      0.008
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
general_convex: <class 'casadi.casadi.NLPQPSolver'>
 Opened license file /opt/worhp/worhp.lic
 This module 'worhp' is licensed for versions <= 2.0 to:
   Attila Kozma
   KU Leuven, ESAT
   on host 'moinette' until 28.02.2013

 LICENSED FOR NON-PROFIT, ACADEMIC OR INSTRUCTIONAL USE.
 YOU ARE NOT PERMITTED TO USE THIS LICENSE COMMERCIALLY.

 
 -------------------------------------------------------
     This is WORHP 1.0-r1853, the ESA NLP-solver,
   developed by University of Bremen and UniBW Munich.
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
 LA solver    MA57 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   6]  0.0000000000E+00  0.0000000000E+00  1.7456379582E+00  Ufn  0.000E+00  1.414E+00  1.969E+00  0.000E+00
 [   1|   7] -6.2646691635E+00  0.0000000000E+00  2.2228527546E-12  Ufa  1.000E+00  1.414E+00  1.295E+00  0.000E+00
 [   2|  10] -6.2646691635E+00  0.0000000000E+00  2.7519238305E-12  Ufa  1.000E+00  1.414E+00  2.330E-11  0.000E+00
 Warning (Worhp): Search Direction Zero.
 [   2|   1] -6.2646691635E+00  0.0000000000E+00  2.7519238305E-12  Ufa  1.000E+00  1.414E+00  7.780E-17  0.000E+00
 
 Final values after iteration 2:
 Final objective value ............. -6.2646691635E+00
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  2.7519238305E-12
 Successful termination: Search direction zero, optimal solution found, maybe not to the requested accuracy.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
general_convex: <class 'casadi.casadi.OOQPSolver'>
general_convex: <class 'casadi.casadi.QPOasesSolver'>
general_convex: <class 'casadi.casadi.CplexSolver'>
Non convex dense QP with solvers: [<class 'casadi.casadi.NLPQPSolver'>, <class 'casadi.casadi.NLPQPSolver'>, <class 'casadi.casadi.OOQPSolver'>, <class 'casadi.casadi.QPOasesSolver'>, <class 'casadi.casadi.CplexSolver'>]
general_nonconvex: <class 'casadi.casadi.NLPQPSolver'>
general_nonconvex: <class 'casadi.casadi.NLPQPSolver'>
general_nonconvex: <class 'casadi.casadi.OOQPSolver'>
general_nonconvex: <class 'casadi.casadi.QPOasesSolver'>
general_nonconvex: <class 'casadi.casadi.CplexSolver'>
No A present
no A: <class 'casadi.casadi.NLPQPSolver'>
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   2 -3.3537058e+01 0.00e+00 9.99e-16  -1.0 2.33e+00    -  1.00e+00 1.00e+00f  1
   3 -3.3899075e+01 0.00e+00 2.22e-16  -1.7 6.97e-01    -  1.00e+00 1.00e+00f  1
   4 -3.3975918e+01 0.00e+00 6.69e-16  -2.5 3.23e-01    -  1.00e+00 1.00e+00f  1
   5 -3.3993309e+01 0.00e+00 1.35e-15  -2.5 1.47e-01    -  1.00e+00 1.00e+00f  1
   6 -3.3998299e+01 0.00e+00 4.72e-16  -3.8 8.11e-02    -  1.00e+00 1.00e+00f  1
   7 -3.3999536e+01 0.00e+00 9.04e-16  -3.8 3.94e-02    -  1.00e+00 1.00e+00f  1
   8 -3.3999884e+01 0.00e+00 9.64e-16  -5.7 2.15e-02    -  1.00e+00 1.00e+00f  1
   9 -3.3999970e+01 0.00e+00 2.58e-16  -5.7 1.07e-02    -  1.00e+00 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -3.3999992e+01 0.00e+00 5.19e-16  -5.7 5.26e-03    -  1.00e+00 1.00e+00f  1
  11 -3.3999998e+01 0.00e+00 4.91e-16  -8.6 2.80e-03    -  1.00e+00 1.00e+00f  1
  12 -3.4000000e+01 0.00e+00 5.02e-16  -8.6 1.40e-03    -  1.00e+00 1.00e+00f  1
  13 -3.4000000e+01 0.00e+00 8.22e-16  -8.6 6.99e-04    -  1.00e+00 1.00e+00f  1
  14 -3.4000000e+01 0.00e+00 6.79e-16  -8.6 3.48e-04    -  1.00e+00 1.00e+00f  1
  15 -3.4000000e+01 0.00e+00 8.02e-17  -8.6 1.70e-04    -  1.00e+00 1.00e+00f  1
  16 -3.4000000e+01 0.00e+00 2.55e-16 -12.9 9.23e-05    -  1.00e+00 1.00e+00f  1
  17 -3.4000000e+01 0.00e+00 1.09e-15 -12.9 4.61e-05    -  1.00e+00 1.00e+00f  1
  18 -3.4000000e+01 0.00e+00 6.85e-16 -12.9 2.31e-05    -  1.00e+00 1.00e+00f  1
  19 -3.4000000e+01 0.00e+00 6.91e-16 -12.9 1.15e-05    -  1.00e+00 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  20 -3.4000000e+01 0.00e+00 6.85e-16 -12.9 5.76e-06    -  1.00e+00 1.00e+00f  1
  21 -3.4000000e+01 0.00e+00 6.85e-16 -12.9 2.87e-06    -  1.00e+00 1.00e+00f  1
  22 -3.4000000e+01 0.00e+00 1.09e-15 -12.9 1.41e-06    -  1.00e+00 1.00e+00f  1
  23 -3.4000000e+01 0.00e+00 5.25e-16 -13.0 6.89e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 23

                                   (scaled)                 (unscaled)
Objective...............:  -3.3999999999999858e+01   -3.3999999999999858e+01
Dual infeasibility......:   5.2545122429637045e-16    5.2545122429637045e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   3.2797549738219218e-13    3.2797549738219218e-13
Overall NLP error.......:   3.2797549738219218e-13    3.2797549738219218e-13


Number of objective function evaluations             = 24
Number of objective gradient evaluations             = 24
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.012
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
no A: <class 'casadi.casadi.NLPQPSolver'>
 Opened license file /opt/worhp/worhp.lic
 This module 'worhp' is licensed for versions <= 2.0 to:
   Attila Kozma
   KU Leuven, ESAT
   on host 'moinette' until 28.02.2013

 LICENSED FOR NON-PROFIT, ACADEMIC OR INSTRUCTIONAL USE.
 YOU ARE NOT PERMITTED TO USE THIS LICENSE COMMERCIALLY.

 
 -------------------------------------------------------
     This is WORHP 1.0-r1853, the ESA NLP-solver,
   developed by University of Bremen and UniBW Munich.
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
 LA solver    MA57 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   0]  0.0000000000E+00  0.0000000000E+00  6.0000000000E+00  Ufn  0.000E+00  0.000E+00  0.000E+00  0.000E+00
 [   1|   6] -3.0098592248E+01  0.0000000000E+00  2.7029981990E-01  Ufn  1.000E+00  0.000E+00  8.327E+00  0.000E+00
 [   2|  10] -3.3955559205E+01  0.0000000000E+00  1.5269154259E-02  Ufn  1.000E+00  0.000E+00  4.029E+00  0.000E+00
 [   3|   1] -3.3999991374E+01  0.0000000000E+00  2.5865077264E-05  Ufa  1.000E+00  0.000E+00  4.756E-01  4.000E-03
 [   4|   1] -3.4000000000E+01  0.0000000000E+00  7.2032412517E-11  Ufa  1.000E+00  0.000E+00  6.711E-03  4.000E-03
 [   5|   1] -3.4000000000E+01  0.0000000000E+00  8.7735693241E-13  Ufo  1.000E+00  0.000E+00  1.340E-06  4.000E-03
 
 Final values after iteration 5:
 Final objective value ............. -3.4000000000E+01
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  8.7735693241E-13
 Successful termination: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0.01 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
no A: <class 'casadi.casadi.OOQPSolver'>
no A: <class 'casadi.casadi.QPOasesSolver'>
No inequalities present
no inequality: <class 'casadi.casadi.NLPQPSolver'>
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   2 -3.3749975e+00 1.11e-16 3.89e-16  -1.0 5.46e-02    -  1.00e+00 1.00e+00f  1
   3 -3.3750000e+00 0.00e+00 2.39e-16  -2.5 9.85e-04    -  1.00e+00 1.00e+00f  1
   4 -3.3750000e+00 0.00e+00 4.31e-16  -3.8 1.70e-05    -  1.00e+00 1.00e+00f  1
   5 -3.3750000e+00 0.00e+00 1.87e-16  -5.7 8.99e-07    -  1.00e+00 1.00e+00f  1
   6 -3.3750000e+00 5.55e-17 1.27e-16  -8.6 1.11e-08    -  1.00e+00 1.00e+00f  1
   7 -3.3750000e+00 0.00e+00 1.30e-16 -12.9 1.51e-11    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -3.3750000000000000e+00   -3.3750000000000000e+00
Dual infeasibility......:   1.3033193678519177e-16    1.3033193678519177e-16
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
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
no inequality: <class 'casadi.casadi.NLPQPSolver'>
 Opened license file /opt/worhp/worhp.lic
 This module 'worhp' is licensed for versions <= 2.0 to:
   Attila Kozma
   KU Leuven, ESAT
   on host 'moinette' until 28.02.2013

 LICENSED FOR NON-PROFIT, ACADEMIC OR INSTRUCTIONAL USE.
 YOU ARE NOT PERMITTED TO USE THIS LICENSE COMMERCIALLY.

 
 -------------------------------------------------------
     This is WORHP 1.0-r1853, the ESA NLP-solver,
   developed by University of Bremen and UniBW Munich.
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
 LA solver    MA57 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   4]  0.0000000000E+00  5.0000000000E-01  2.2501215746E+00  Uin  0.000E+00  1.000E+00  2.850E+00  4.001E-03
 [   1|   4] -3.3665557216E+00  5.0071058411E-14  5.5338375686E-02  Ufn  1.000E+00  1.000E+00  1.040E+00  4.001E-03
 [   2|   4] -3.3749995463E+00  5.5511151231E-17  1.8204880075E-05  Ufa  1.000E+00  1.000E+00  8.159E-02  4.001E-03
 [   3|   1] -3.3750000000E+00  0.0000000000E+00  5.3439540801E-12  Ufa  1.000E+00  1.000E+00  6.024E-04  4.001E-03
 [   4|   1] -3.3750000000E+00  0.0000000000E+00  8.9138037296E-22  Ufo  1.000E+00  1.000E+00  2.395E-08  4.001E-03
 
 Final values after iteration 4:
 Final objective value ............. -3.3750000000E+00
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  8.9138037296E-22
 Successful termination: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
no inequality: <class 'casadi.casadi.OOQPSolver'>
no inequality: <class 'casadi.casadi.QPOasesSolver'>
no inequality: <class 'casadi.casadi.CplexSolver'>
Redundant constraints
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   4 -5.6683017e+00 0.00e+00 3.33e-16  -1.0 6.37e-02    -  1.00e+00 1.00e+00f  1
   5 -5.8023065e+00 0.00e+00 7.43e-03  -2.5 7.38e-02    -  8.86e-01 1.00e+00f  1
   6 -5.8498101e+00 0.00e+00 4.44e-16  -3.8 3.48e-02    -  1.00e+00 1.00e+00f  1
   7 -5.8503790e+00 0.00e+00 4.44e-16  -5.7 3.14e-04    -  1.00e+00 1.00e+00f  1
   8 -5.8503847e+00 0.00e+00 3.61e-07  -8.6 3.13e-06    -  1.00e+00 1.00e+00f  1
   9 -5.8503847e+00 0.00e+00 5.57e-16  -8.6 3.90e-09    -  1.00e+00 1.00e+00f  1
In iteration 9, 1 Slack too small, adjusting variable bound
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -5.8503847e+00 0.00e+00 5.40e-04 -12.9 3.96e-09    -  1.00e+00 9.85e-01h  1
  11 -5.8503847e+00 0.00e+00 2.22e-16 -12.9 9.64e-12    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 11

                                   (scaled)                 (unscaled)
Objective...............:  -5.8503846663460291e+00   -5.8503846663460291e+00
Dual infeasibility......:   2.2204460492503131e-16    2.2204460492503131e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2545885761239090e-13    1.2545885761239090e-13
Overall NLP error.......:   1.2545885761239090e-13    1.2545885761239090e-13


Number of objective function evaluations             = 12
Number of objective gradient evaluations             = 12
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 12
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.008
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
 Opened license file /opt/worhp/worhp.lic
 This module 'worhp' is licensed for versions <= 2.0 to:
   Attila Kozma
   KU Leuven, ESAT
   on host 'moinette' until 28.02.2013

 LICENSED FOR NON-PROFIT, ACADEMIC OR INSTRUCTIONAL USE.
 YOU ARE NOT PERMITTED TO USE THIS LICENSE COMMERCIALLY.

 
 -------------------------------------------------------
     This is WORHP 1.0-r1853, the ESA NLP-solver,
   developed by University of Bremen and UniBW Munich.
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
 LA solver    MA57 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   9]  0.0000000000E+00  0.0000000000E+00  3.2666791955E+00  Ufn  0.000E+00  1.732E+00  3.720E+00  0.000E+00
 [   1|   4] -5.8248766127E+00  0.0000000000E+00  8.7661085481E-02  Ufn  1.000E+00  1.732E+00  1.687E+00  0.000E+00
 [   2|   4] -5.8503822537E+00  6.7529315473E-12  5.5400001350E-05  Ufa  1.000E+00  3.360E+00  1.520E-01  0.000E+00
 [   3|   2] -5.8503846154E+00  0.0000000000E+00  4.1677451344E-11  Ufa  1.000E+00  1.583E+01  1.476E-03  0.000E+00
 [   4|   1] -5.8503846154E+00  0.0000000000E+00  3.0599584099E-14  Ufo  1.000E+00  1.583E+01  1.144E-07  0.000E+00
 
 Final values after iteration 4:
 Final objective value ............. -5.8503846154E+00
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  3.0599584099E-14
 Successful termination: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   5 -5.8411163e+00 0.00e+00 4.44e-16  -2.5 2.70e-02    -  1.00e+00 1.00e+00f  1
   6 -5.8499023e+00 0.00e+00 2.22e-16  -3.8 2.95e-03    -  1.00e+00 1.00e+00f  1
   7 -5.8503790e+00 0.00e+00 4.61e-16  -5.7 1.65e-04    -  1.00e+00 1.00e+00f  1
   8 -5.8503847e+00 0.00e+00 4.62e-06  -8.6 1.93e-06    -  1.00e+00 9.99e-01f  1
   9 -5.8503846e+00 0.00e+00 6.14e-02  -8.6 2.46e-09    -  9.51e-01 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -5.8503846e+00 0.00e+00 4.09e-16  -8.6 8.76e-10    -  1.00e+00 1.00e+00h  1
In iteration 10, 1 Slack too small, adjusting variable bound
  11 -5.8503847e+00 0.00e+00 2.56e-02 -12.9 1.38e-09    -  1.00e+00 8.97e-01h  1
  12 -5.8503847e+00 0.00e+00 1.84e-04 -12.9 3.15e-10    -  9.71e-01 1.00e+00h  1
  13 -5.8503847e+00 0.00e+00 3.53e-16 -12.9 1.36e-12    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 13

                                   (scaled)                 (unscaled)
Objective...............:  -5.8503846541537357e+00   -5.8503846541537357e+00
Dual infeasibility......:   3.5310956957978327e-16    3.5310956957978327e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2546012541701018e-13    1.2546012541701018e-13
Overall NLP error.......:   1.2546012541701018e-13    1.2546012541701018e-13


Number of objective function evaluations             = 14
Number of objective gradient evaluations             = 14
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 14
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
 Opened license file /opt/worhp/worhp.lic
 This module 'worhp' is licensed for versions <= 2.0 to:
   Attila Kozma
   KU Leuven, ESAT
   on host 'moinette' until 28.02.2013

 LICENSED FOR NON-PROFIT, ACADEMIC OR INSTRUCTIONAL USE.
 YOU ARE NOT PERMITTED TO USE THIS LICENSE COMMERCIALLY.

 
 -------------------------------------------------------
     This is WORHP 1.0-r1853, the ESA NLP-solver,
   developed by University of Bremen and UniBW Munich.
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
 LA solver    MA57 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   9]  0.0000000000E+00  0.0000000000E+00  3.2666628104E+00  Ufn  0.000E+00  1.732E+00  3.720E+00  0.000E+00
 [   1|   4] -5.8248766127E+00  0.0000000000E+00  8.7661085483E-02  Ufn  1.000E+00  1.732E+00  1.687E+00  0.000E+00
 [   2|   4] -5.8503822537E+00  9.5032870462E-12  5.5400274974E-05  Ufa  1.000E+00  2.306E+00  1.520E-01  0.000E+00
 [   3|   2] -5.8503846154E+00  0.0000000000E+00  4.1676983276E-11  Ufa  1.000E+00  1.905E+01  1.476E-03  0.000E+00
 [   4|   1] -5.8503846154E+00  0.0000000000E+00  3.0985373957E-14  Ufo  1.000E+00  1.905E+01  1.144E-07  0.000E+00
 
 Final values after iteration 4:
 Final objective value ............. -5.8503846154E+00
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  3.0985373957E-14
 Successful termination: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   4 -5.6050121e+00 0.00e+00 5.24e-16  -1.0 4.63e-02    -  1.00e+00 1.00e+00f  1
   5 -5.7981018e+00 0.00e+00 5.72e-03  -2.5 4.19e-02    -  8.70e-01 1.00e+00f  1
   6 -5.8496460e+00 0.00e+00 3.32e-05  -3.8 1.77e-02    -  9.94e-01 1.00e+00f  1
   7 -5.8503790e+00 0.00e+00 2.22e-16  -5.7 2.10e-04    -  1.00e+00 1.00e+00f  1
   8 -5.8503847e+00 0.00e+00 6.72e-07  -8.6 1.51e-06    -  1.00e+00 1.00e+00f  1
   9 -5.8503847e+00 0.00e+00 1.22e-15  -8.6 1.97e-09    -  1.00e+00 1.00e+00f  1
In iteration 9, 1 Slack too small, adjusting variable bound
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -5.8503847e+00 0.00e+00 6.35e-04 -12.9 2.00e-09    -  1.00e+00 9.87e-01h  1
  11 -5.8503847e+00 0.00e+00 4.44e-16 -12.9 7.22e-12    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 11

                                   (scaled)                 (unscaled)
Objective...............:  -5.8503846785383544e+00   -5.8503846785383544e+00
Dual infeasibility......:   4.4408920985006262e-16    4.4408920985006262e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.4094839474164731e-13    1.4094839474164731e-13
Overall NLP error.......:   1.4094839474164731e-13    1.4094839474164731e-13


Number of objective function evaluations             = 13
Number of objective gradient evaluations             = 12
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 13
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0.01 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
 Opened license file /opt/worhp/worhp.lic
 This module 'worhp' is licensed for versions <= 2.0 to:
   Attila Kozma
   KU Leuven, ESAT
   on host 'moinette' until 28.02.2013

 LICENSED FOR NON-PROFIT, ACADEMIC OR INSTRUCTIONAL USE.
 YOU ARE NOT PERMITTED TO USE THIS LICENSE COMMERCIALLY.

 
 -------------------------------------------------------
     This is WORHP 1.0-r1853, the ESA NLP-solver,
   developed by University of Bremen and UniBW Munich.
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
 LA solver    MA57 (Refine 10)      LA tolerance  1.00E-12
 
 Tolerances:
 Optimality  (sKKT)   1.00E-12 (1.0E-03)   IP ComTol    2.00E-07
 Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
 Complementarity      1.00E-03
 
 Timeout               300.000  seconds
 
     ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   8]  0.0000000000E+00  0.0000000000E+00  3.2666636112E+00  Ufn  0.000E+00  1.732E+00  3.720E+00  0.000E+00
 [   1|   4] -5.8248766127E+00  0.0000000000E+00  8.7661085477E-02  Ufn  1.000E+00  1.732E+00  1.687E+00  0.000E+00
 [   2|   4] -5.8503822537E+00  5.9704463595E-12  5.5400260519E-05  Ufa  1.000E+00  3.314E+00  1.520E-01  0.000E+00
 [   3|   2] -5.8503846154E+00  0.0000000000E+00  4.1683723481E-11  Ufa  1.000E+00  1.905E+01  1.476E-03  0.000E+00
 [   4|   1] -5.8503846154E+00  0.0000000000E+00  2.5240015806E-14  Ufo  1.000E+00  1.905E+01  1.144E-07  0.000E+00
 
 Final values after iteration 4:
 Final objective value ............. -5.8503846154E+00
 Final constraint violation ........  0.0000000000E+00
 Final KKT conditions ..............  2.5240015806E-14
 Successful termination: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.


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
.E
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
       0   |   1.428571e-01   |   REM BND    1   |     1   |     0   
       1   |   9.482759e-02   |   REM BND    0   |     0   |     0   
       2   |   3.654485e-02   |   ADD CON    2   |     0   |     1   
       3   |   4.633663e-02   |   ADD CON    0   |     0   |     2   
       4   |   2.884615e-02   |   REM CON    2   |     0   |     1   
       5   |   1.612903e-01   |   ADD CON    1   |     0   |     2   
       6   |   1.000000e+00   |    QP SOLVED     |     0   |     2   


####################   qpOASES  --  QP NO.   2   #####################

    Iter   |    StepLength    |       Info       |   nFX   |   nAC    
 ----------+------------------+------------------+---------+--------- 
       0   |   1.666667e-01   |   REM CON    1   |     0   |     1   
       1   |   1.000000e+00   |   ADD CON    2   |     0   |     1   
ERROR:  Cholesky decomposition of (unregularised) zero Hessian matrix
->WARNING:   Stepsize is 0.0000000000000000e+00



####################   qpOASES  --  QP NO.   3   #####################

    Iter   |    StepLength    |       Info       |   nFX   |   nAC    
 ----------+------------------+------------------+---------+--------- 
       0   |   0.000000e+00   |   REM BND    1   |     1   |     0   
       1   |   3.341782e-14   |   ADD CON    1   |     1   |     1   
       2   |   1.666667e-01   |   REM BND    0   |     0   |     1   
WARNING:   Stepsize is 0.0000000000000000e+00
       3   |   0.000000e+00   |   ADD CON    0   |     0   |     2   
       4   |   1.000000e+00   |    LP SOLVED     |     0   |     2   


####################   qpOASES  --  QP NO.   4   #####################

    Iter   |    StepLength    |       Info       |   nFX   |   nAC    
 ----------+------------------+------------------+---------+--------- 
       0   |   5.853672e-01   |   ADD BND    1   |     1   |     1   
       1   |   2.282375e-01   |   ADD BND    0   |     2   |     0   
       2   |   1.000000e+00   |    LP SOLVED     |     2   |     0   
.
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
..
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
.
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
.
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
.
======================================================================
ERROR: test_equality (__main__.QPSolverTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "qpsolver.py", line 253, in test_equality
    solver.solve()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 14519, in solve
    return _casadi.FX_solve(self)
RuntimeError:  on line 287 of file "/home/casadibot/slaves/trunktesterbot/full/source/interfaces/ooqp/ooqp_internal.cpp"
Module "Solve" returned flag "UNKNOWN". Consult OOQP documentation.


----------------------------------------------------------------------
Ran 9 tests in 1.120s

FAILED (errors=1)

==============================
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
Ran 17 tests, 1 fails.
make: *** [unittests_py] Error 1

```
