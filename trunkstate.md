The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 43231165ebcbb891919bf2bb435e0cc5df21f7a2, 3248]. 
Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py symbolic.py" -memcheck
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
In python, qpsolver.py failed:
==============================
returncode:  -6
Degenerate hessian
degenerate hessian: <class 'casadi.casadi.NLPQPSolver'>

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
Ipopt is released as open source code under the Eclipse Public License (EPL).
For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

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
0 -1.1527778e+00 0.00e+00 5.83e+00   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
1 -1.4511700e+01 4.44e-16 2.93e-01  -0.8 2.80e+00    -  8.90e-01 1.00e+00f  1
2 -3.8189543e+01 0.00e+00 2.26e-02  -0.7 7.44e+00    -  1.00e+00 9.81e-01f  1
3 -3.8370054e+01 1.78e-15 4.89e-03  -6.0 7.17e-02    -  9.89e-01 1.00e+00f  1
4 -3.8374951e+01 0.00e+00 4.89e-05 -12.3 1.98e-03    -  9.90e-01 9.90e-01f  1
5 -3.8375000e+01 0.00e+00 9.88e-09 -12.3 1.98e-05    -  1.00e+00 1.00e+00f  1
6 -3.8375000e+01 0.00e+00 7.19e-16 -12.3 3.99e-09    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:  -3.8375000249999495e+01   -3.8375000249999495e+01
Dual infeasibility......:   7.1941796718531721e-16    7.1941796718531721e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   5.0182080311600253e-13    5.0182080311600253e-13
Overall NLP error.......:   5.0182080311600253e-13    5.0182080311600253e-13


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 8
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
time spent in main loop: 0 s.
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
Optimality  (sKKT)   1.00E-06 (1.0E-03)   IP ComTol    2.00E-07
Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
Complementarity      1.00E-03
 
Timeout               300.000  seconds
 
ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   4]  0.0000000000E+00  5.0000000000E-01  3.8334062308E+00  Uin  0.000E+00  1.000E+00  4.975E+00  0.000E+00
 [   1|   4] -3.4755017563E+01  2.8599345114E-13  4.4974432830E-01  Ufn  1.000E+00  1.000E+00  1.078E+01  0.000E+00
 [   2|  21] -3.8370696742E+01  1.7763568394E-15  4.8730243698E-02  Ufn  1.000E+00  1.000E+00  1.688E+00  4.000E-03
 [   3|   5] -3.8374909018E+01  1.7763568394E-15  1.3934442639E-05  Ufa  1.000E+00  1.100E+01  5.014E-02  4.000E-03
 [   4|   1] -3.8375000000E+01  0.0000000000E+00  4.4487316982E-09  Ufo  1.000E+00  9.723E+00  8.515E-03  4.000E-03
 
Final values after iteration 4:
Final objective value ............. -3.8375000000E+01
Final constraint violation ........  0.0000000000E+00
Final KKT conditions ..............  4.4487316982E-09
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
0  3.4125000e+01 1.75e+01 1.15e+01   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
1  3.4124996e+01 1.75e+01 3.05e+01   1.0 2.79e+01    -  1.00e+00 2.76e-08h  1
2 -3.0625246e+00 0.00e+00 2.75e-02  -1.5 2.84e+01    -  9.93e-01 1.00e+00f  1
3 -4.0840417e+00 0.00e+00 3.33e+00  -1.4 3.64e-01    -  8.30e-01 1.00e+00f  1
4 -7.4366218e+00 0.00e+00 3.10e-01  -1.8 1.57e+00    -  1.00e+00 9.08e-01f  1
5 -7.4371205e+00 0.00e+00 2.78e-03  -9.9 2.49e-04    -  9.99e-01 1.00e+00f  1
6 -7.4374998e+00 0.00e+00 2.70e-06 -12.3 1.90e-04    -  9.98e-01 9.99e-01f  1
7 -7.4375001e+00 0.00e+00 5.33e-15  -9.3 1.32e-07    -  1.00e+00 1.00e+00f  1
8 -7.4375001e+00 0.00e+00 8.88e-16 -12.3 4.29e-10    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -7.4375000874990080e+00   -7.4375000874990080e+00
Dual infeasibility......:   8.8817841970012523e-16    8.8817841970012523e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   5.0820466713046797e-13    5.0820466713046797e-13
Overall NLP error.......:   5.0820466713046797e-13    5.0820466713046797e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 10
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
0 -7.5000000e+00 0.00e+00 5.00e+00   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
1 -8.4000000e+00 0.00e+00 4.44e-16 -12.3 1.80e+00    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 1

                                   (scaled)                 (unscaled)
Objective...............:  -8.4000000000000021e+00   -8.4000000000000021e+00
Dual infeasibility......:   4.4408920985006262e-16    4.4408920985006262e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   0.0000000000000000e+00    0.0000000000000000e+00
Overall NLP error.......:   4.4408920985006262e-16    4.4408920985006262e-16


Number of objective function evaluations             = 2
Number of objective gradient evaluations             = 2
Number of equality constraint evaluations            = 3
Number of inequality constraint evaluations          = 3
Number of equality constraint Jacobian evaluations   = 1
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
Optimality  (sKKT)   1.00E-06 (1.0E-03)   IP ComTol    2.00E-07
Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
Complementarity      1.00E-03
 
Timeout               300.000  seconds
 
ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   6] -8.7500000000E-01  0.0000000000E+00  1.2501313183E+00  Ufn  0.000E+00  1.732E+00  1.250E+00  0.000E+00
 [   1|   4] -7.4375000000E+00  0.0000000000E+00  4.4117647067E-02  Ufn  1.000E+00  1.732E+00  1.250E+00  0.000E+00
 [   2|  14] -7.4375000000E+00  0.0000000000E+00  2.0068354074E-12  Ufo  1.000E+00  1.732E+00  1.936E-12  0.000E+00
 
Final values after iteration 2:
Final objective value ............. -7.4375000000E+00
Final constraint violation ........  0.0000000000E+00
Final KKT conditions ..............  2.0068354074E-12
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
Optimality  (sKKT)   1.00E-06 (1.0E-03)   IP ComTol    2.00E-07
Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
Complementarity      1.00E-03
 
Timeout               300.000  seconds
 
ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   4]  0.0000000000E+00  2.0000000000E+00  2.9999129006E+00  Uin  0.000E+00  1.000E+00  3.162E+00  4.000E-03
 [   1|   3] -8.3945956618E+00  2.0006218904E-13  6.0373328792E-02  Ufn  1.000E+00  1.000E+00  1.616E+00  4.000E-03
 [   2|   3] -8.3999675479E+00  0.0000000000E+00  4.5992353174E-05  Ufa  1.000E+00  7.134E+00  6.066E-02  4.000E-03
 [   3|   1] -8.3999999998E+00  0.0000000000E+00  8.9184543082E-09  Ufo  1.000E+00  6.041E+00  5.083E-03  4.000E-03
 
Final values after iteration 3:
Final objective value ............. -8.3999999998E+00
Final constraint violation ........  0.0000000000E+00
Final KKT conditions ..............  8.9184543082E-09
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
equality: <class 'casadi.casadi.QPOasesSolver'>
Convex dense QP with solvers: [<class 'casadi.casadi.NLPQPSolver'>, <class 'casadi.casadi.NLPQPSolver'>, <class 'casadi.casadi.OOQPSolver'>, <class 'casadi.casadi.QPOasesSolver'>]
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
0 -3.0000000e+01 2.70e+01 1.20e+01   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
1 -2.2975084e+00 0.00e+00 1.47e+00   0.6 2.63e+01    -  1.00e+00 9.01e-01h  1
2 -1.1989831e+00 0.00e+00 2.91e-06  -0.5 4.25e+00    -  1.00e+00 1.00e+00h  1
3 -3.9381657e+00 0.00e+00 1.80e+00  -0.2 7.16e-01    -  6.80e-01 1.00e+00f  1
4 -8.1217025e+00 0.00e+00 1.95e-01  -1.4 1.46e+00    -  9.11e-01 9.97e-01f  1
5 -8.1752795e+00 0.00e+00 2.23e-01  -3.8 1.02e-01    -  8.77e-01 1.00e+00f  1
6 -8.2215035e+00 0.00e+00 2.30e-03  -6.5 4.50e-02    -  9.86e-01 9.90e-01f  1
7 -8.2222206e+00 0.00e+00 5.30e-06 -12.3 1.03e-03    -  9.98e-01 9.98e-01f  1
8 -8.2222223e+00 0.00e+00 2.54e-11 -12.3 2.37e-06    -  1.00e+00 1.00e+00f  1
9 -8.2222223e+00 0.00e+00 6.99e-16 -12.3 1.15e-11    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 9

                                   (scaled)                 (unscaled)
Objective...............:  -8.2222222933323330e+00   -8.2222222933323330e+00
Dual infeasibility......:   6.9947809351037781e-16    6.9947809351037781e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   5.0014313642468744e-13    5.0014313642468744e-13
Overall NLP error.......:   5.0014313642468744e-13    5.0014313642468744e-13


Number of objective function evaluations             = 10
Number of objective gradient evaluations             = 10
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 11
Number of equality constraint Jacobian evaluations   = 0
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
time spent in main loop: 0.01 s.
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
0  1.2000000e+02 2.70e+01 2.40e+01   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
1 -1.2766555e+00 0.00e+00 1.81e+00   0.4 2.55e+01    -  1.00e+00 9.09e-01f  1
2 -8.9923712e-01 0.00e+00 3.04e-06  -0.5 4.41e+00    -  1.00e+00 1.00e+00h  1
3 -3.5007658e+00 0.00e+00 6.38e-06  -0.2 8.24e-01    -  1.00e+00 1.00e+00f  1
4 -5.8832478e+00 0.00e+00 1.96e-07  -1.7 1.45e+00    -  1.00e+00 1.00e+00f  1
5 -5.9922690e+00 0.00e+00 2.42e-02  -4.7 9.34e-02    -  9.84e-01 8.77e-01f  1
6 -5.9988544e+00 0.00e+00 5.95e-10  -4.2 4.71e-02    -  1.00e+00 1.00e+00f  1
7 -5.9998516e+00 0.00e+00 6.49e-11  -5.2 1.86e-02    -  1.00e+00 1.00e+00f  1
8 -5.9999789e+00 0.00e+00 8.48e-12  -6.1 7.07e-03    -  1.00e+00 1.00e+00f  1
9 -5.9999971e+00 0.00e+00 1.13e-12  -6.9 2.66e-03    -  1.00e+00 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
10 -5.9999996e+00 0.00e+00 1.57e-13  -7.8 1.00e-03    -  1.00e+00 1.00e+00f  1
11 -6.0000000e+00 0.00e+00 2.22e-14  -8.7 3.77e-04    -  1.00e+00 1.00e+00f  1
12 -6.0000000e+00 0.00e+00 3.70e-15  -9.5 1.42e-04    -  1.00e+00 1.00e+00f  1
13 -6.0000000e+00 0.00e+00 5.20e-16 -10.4 5.35e-05    -  1.00e+00 1.00e+00f  1
14 -6.0000000e+00 0.00e+00 5.36e-16 -11.2 2.01e-05    -  1.00e+00 1.00e+00h  1
15 -6.0000000e+00 0.00e+00 7.54e-16 -12.1 7.57e-06    -  1.00e+00 1.00e+00h  1
16 -6.0000000e+00 0.00e+00 4.89e-16 -12.3 2.83e-06    -  1.00e+00 1.00e+00h  1
17 -6.0000000e+00 0.00e+00 9.33e-16 -12.3 1.02e-06    -  1.00e+00 1.00e+00h  1
18 -6.0000000e+00 0.00e+00 6.22e-16 -12.3 2.91e-07    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 18

                                   (scaled)                 (unscaled)
Objective...............:  -6.0000000399992945e+00   -6.0000000399992945e+00
Dual infeasibility......:   6.2154335785462771e-16    6.2154335785462771e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   5.0004330293628675e-13    5.0004330293628675e-13
Overall NLP error.......:   5.0004330293628675e-13    5.0004330293628675e-13


Number of objective function evaluations             = 19
Number of objective gradient evaluations             = 19
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 20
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
0 -8.0000000e+01 2.70e+01 1.60e+01   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
1 -2.5865945e+00 0.00e+00 1.98e+00   0.7 2.67e+01    -  1.00e+00 9.21e-01h  1
2 -1.3378823e+00 0.00e+00 2.97e-06  -0.5 3.38e+00    -  1.00e+00 1.00e+00h  1
3 -5.4381736e+00 0.00e+00 1.31e+00  -0.2 1.08e+00    -  6.82e-01 1.00e+00f  1
4 -9.2869387e+00 0.00e+00 2.73e-01  -1.6 1.23e+00    -  8.65e-01 9.79e-01f  1
5 -9.3191020e+00 0.00e+00 8.55e-02  -4.5 1.15e-02    -  9.44e-01 1.00e+00f  1
6 -9.3331910e+00 0.00e+00 8.60e-04  -9.6 6.45e-03    -  9.90e-01 9.90e-01f  1
7 -9.3333333e+00 0.00e+00 7.40e-07 -12.3 6.45e-05    -  9.99e-01 9.99e-01f  1
8 -9.3333334e+00 0.00e+00 3.77e-16 -12.3 5.55e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -9.3333334266656660e+00   -9.3333334266656660e+00
Dual infeasibility......:   3.7741829200524975e-16    3.7741829200524975e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   5.0034050976412240e-13    5.0034050976412240e-13
Overall NLP error.......:   5.0034050976412240e-13    5.0034050976412240e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 10
Number of equality constraint Jacobian evaluations   = 0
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
0 -8.0000000e+00 0.00e+00 6.00e+00   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
1 -1.5808036e+01 0.00e+00 1.74e+00  -0.2 1.97e+00    -  7.10e-01 1.00e+00f  1
2 -3.6388935e+01 0.00e+00 4.65e-01  -0.6 6.74e+00    -  7.33e-01 9.79e-01f  1
3 -3.9960604e+01 0.00e+00 3.91e-03  -2.6 3.49e+00    -  9.92e-01 9.85e-01f  1
4 -3.9999606e+01 0.00e+00 3.91e-05  -9.9 3.52e-02    -  9.90e-01 9.90e-01f  1
5 -4.0000000e+01 0.00e+00 1.52e-08 -12.3 3.52e-04    -  1.00e+00 1.00e+00f  1
6 -4.0000000e+01 0.00e+00 8.88e-16 -12.3 1.37e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:  -4.0000000399998996e+01   -4.0000000399998996e+01
Dual infeasibility......:   8.8817841970012523e-16    8.8817841970012523e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   5.0093262871087891e-13    5.0093262871087891e-13
Overall NLP error.......:   5.0093262871087891e-13    5.0093262871087891e-13


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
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
Optimality  (sKKT)   1.00E-06 (1.0E-03)   IP ComTol    2.00E-07
Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
Complementarity      1.00E-03
 
Timeout               300.000  seconds
 
ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   6]  0.0000000000E+00  0.0000000000E+00  1.3333513215E+00  Ufn  0.000E+00  1.732E+00  1.491E+00  0.000E+00
 [   1|   4] -8.2222222222E+00  0.0000000000E+00  4.5405405408E-02  Ufn  1.000E+00  1.814E+00  1.491E+00  0.000E+00
 [   2|  13] -8.2222222222E+00  0.0000000000E+00  1.7531441765E-12  Ufo  1.000E+00  1.814E+00  9.632E-12  0.000E+00
 
Final values after iteration 2:
Final objective value ............. -8.2222222222E+00
Final constraint violation ........  0.0000000000E+00
Final KKT conditions ..............  1.7531441765E-12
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
Optimality  (sKKT)   1.00E-06 (1.0E-03)   IP ComTol    2.00E-07
Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
Complementarity      1.00E-03
 
Timeout               300.000  seconds
 
ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   6]  0.0000000000E+00  0.0000000000E+00  1.3333513215E+00  Ufn  0.000E+00  1.732E+00  1.491E+00  0.000E+00
 [   1|   7] -5.9999999973E+00  0.0000000000E+00  3.5001143658E-02  Ufn  1.000E+00  2.193E+00  1.414E+00  0.000E+00
 [   2|  20] -5.9999999993E+00  0.0000000000E+00  1.7643773453E-10  Ifo  5.069E-01s 1.563E+01  2.293E-05  0.000E+00
 
Final values after iteration 2:
Final objective value ............. -5.9999999993E+00
Final constraint violation ........  0.0000000000E+00
Final KKT conditions ..............  1.7643773453E-10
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
Optimality  (sKKT)   1.00E-06 (1.0E-03)   IP ComTol    2.00E-07
Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
Complementarity      1.00E-03
 
Timeout               300.000  seconds
 
ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   6]  0.0000000000E+00  0.0000000000E+00  1.3333513215E+00  Ufn  0.000E+00  1.732E+00  1.491E+00  4.000E-03
 [   1|   4] -9.3333333333E+00  0.0000000000E+00  4.0000000003E-02  Ufn  1.000E+00  6.498E+00  1.491E+00  4.000E-03
 [   2|  13] -9.3333333333E+00  0.0000000000E+00  1.5300459312E-12  Ufo  1.000E+00  6.498E+00  1.932E-12  4.000E-03
 
Final values after iteration 2:
Final objective value ............. -9.3333333333E+00
Final constraint violation ........  0.0000000000E+00
Final KKT conditions ..............  1.5300459312E-12
Successful termination: Optimal Solution Found.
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
Optimality  (sKKT)   1.00E-06 (1.0E-03)   IP ComTol    2.00E-07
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
Convex sparse QP with solvers: [<class 'casadi.casadi.NLPQPSolver'>, <class 'casadi.casadi.NLPQPSolver'>, <class 'casadi.casadi.OOQPSolver'>, <class 'casadi.casadi.QPOasesSolver'>]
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
0  2.0000000e+02 5.70e+01 1.00e+01   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
1  2.8877431e+01 4.53e+00 2.16e+00   0.4 1.38e+01    -  1.00e+00 8.18e-01f  1
2  6.2916733e-01 0.00e+00 1.29e-06  -0.9 8.90e+00    -  1.00e+00 1.00e+00f  1
3 -5.5493180e+00 0.00e+00 2.99e-01  -1.8 2.34e+00    -  9.57e-01 1.00e+00f  1
4 -6.2130335e+00 0.00e+00 8.75e-03  -3.2 4.32e-01    -  9.72e-01 9.91e-01f  1
5 -6.2617917e+00 0.00e+00 4.36e-05  -4.6 1.20e-01    -  9.95e-01 9.95e-01f  1
6 -6.2646515e+00 0.00e+00 4.21e-06  -7.8 1.09e-02    -  9.98e-01 9.97e-01f  1
7 -6.2646693e+00 0.00e+00 6.42e-11 -12.3 7.05e-05    -  1.00e+00 1.00e+00f  1
8 -6.2646693e+00 0.00e+00 2.91e-16 -12.3 1.22e-09    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -6.2646693207670401e+00   -6.2646693207670401e+00
Dual infeasibility......:   2.9115747366069271e-16    2.9115747366069271e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   5.0000000002930290e-13    5.0000000002930290e-13
Overall NLP error.......:   5.0000000002930290e-13    5.0000000002930290e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 10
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
Optimality  (sKKT)   1.00E-06 (1.0E-03)   IP ComTol    2.00E-07
Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
Complementarity      1.00E-03
 
Timeout               300.000  seconds
 
ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   6]  0.0000000000E+00  0.0000000000E+00  1.7456379582E+00  Ufn  0.000E+00  1.414E+00  1.969E+00  4.001E-03
 [   1|   7] -6.2646691635E+00  0.0000000000E+00  2.2228527546E-12  Ufo  1.000E+00  1.414E+00  1.295E+00  4.001E-03
 
Final values after iteration 1:
Final objective value ............. -6.2646691635E+00
Final constraint violation ........  0.0000000000E+00
Final KKT conditions ..............  2.2228527546E-12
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
Non convex dense QP with solvers: [<class 'casadi.casadi.NLPQPSolver'>, <class 'casadi.casadi.NLPQPSolver'>, <class 'casadi.casadi.OOQPSolver'>, <class 'casadi.casadi.QPOasesSolver'>]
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
0 -2.3000000e+02 2.70e+01 4.60e+01   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
1 -9.3169862e+01 1.07e+01 1.52e+01   0.2 3.61e+01    -  1.00e+00 7.83e-01h  1
2 -1.1286932e+01 0.00e+00 2.54e-06  -0.6 4.60e+00    -  1.00e+00 1.00e+00h  1
3 -1.1607118e+01 0.00e+00 4.93e-01  -4.2 7.43e-02    -  9.77e-01 1.00e+00f  1
4 -1.1775425e+01 0.00e+00 1.80e-02  -4.9 3.15e-02    -  9.77e-01 9.99e-01f  1
5 -1.1777754e+01 0.00e+00 1.80e-04 -12.3 6.10e-04    -  9.90e-01 9.90e-01f  1
6 -1.1777778e+01 0.00e+00 3.26e-08 -12.3 6.10e-06    -  1.00e+00 1.00e+00f  1
7 -1.1777778e+01 0.00e+00 1.97e-15 -12.3 1.10e-09    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -1.1777777919999000e+01   -1.1777777919999000e+01
Dual infeasibility......:   1.9650583860945878e-15    1.9650583860945878e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   5.0034051176584314e-13    5.0034051176584314e-13
Overall NLP error.......:   5.0034051176584314e-13    5.0034051176584314e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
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
Optimality  (sKKT)   1.00E-06 (1.0E-03)   IP ComTol    2.00E-07
Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
Complementarity      1.00E-03
 
Timeout               300.000  seconds
 
ITER           OBJ               CON              sKKT        FLAGS   ALPHA       PEN       |DX|       TIME
 [   0|   6]  0.0000000000E+00  0.0000000000E+00  1.3333513215E+00  Ufn  0.000E+00  1.732E+00  1.491E+00  0.000E+00
 [   1|   4] -1.1777777778E+01  0.0000000000E+00  1.2679245283E-01  Ufn  1.000E+00  6.054E+00  1.491E+00  0.000E+00
 [   2|  14] -1.1777777778E+01  0.0000000000E+00  1.7691005893E-12  Ufo  1.000E+00  6.054E+00  3.311E-12  0.000E+00
 
Final values after iteration 2:
Final objective value ............. -1.1777777778E+01
Final constraint violation ........  0.0000000000E+00
Final KKT conditions ..............  1.7691005893E-12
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
No A present
no A: <class 'casadi.casadi.NLPQPSolver'>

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
0   |   1.333333e-01   |   REM BND    1   |     1   |     0   
1   |   1.152121e-01   |   REM BND    0   |     0   |     0   
2   |   2.517923e-02   |   ADD CON    2   |     0   |     1   
3   |   4.633663e-02   |   ADD CON    0   |     0   |     2   
4   |   2.884615e-02   |   REM CON    2   |     0   |     1   
5   |   1.612903e-01   |   ADD CON    1   |     0   |     2   
6   |   4.038462e-01   |   ADD BND    0   |     1   |     1   
7   |   1.000000e+00   |    QP SOLVED     |     1   |     1   


####################   qpOASES  --  QP NO.   2   #####################

Iter   |    StepLength    |       Info       |   nFX   |   nAC    
 ----------+------------------+------------------+---------+--------- 
0   |   1.025642e-07   |   ADD CON    0   |     0   |     2   
1   |   4.307699e-07   |   REM CON    1   |     0   |     1   
2   |   1.000000e+00   |    QP SOLVED     |     0   |     1   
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
0   |   1.428571e-01   |   REM BND    1   |     2   |     0   
1   |   4.285717e-07   |   ADD CON    1   |     1   |     1   
2   |   1.238098e-07   |   ADD CON    2   |     0   |     2   
3   |   4.545402e-02   |   ADD CON    0   |     0   |     2   
4   |   1.000000e+00   |    QP SOLVED     |     0   |     2   
.terminate called after throwing an instance of 'CasADi::CasadiException'
what():  The assertion "iind < ndep()" on line 556 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/mx/mapping.cpp" failed. 
Mapping::mapping(int): first argument (0) must be smaller than ndep (0).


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

