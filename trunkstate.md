The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was []. 
Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. integration.py
07. simulator.py
08. matrix.py
09. ocp.py
10. mx.py
11. nlp.py
In python, nlp.py failed:
==============================
returncode:  -11
Will test IpoptSolver
Will test WorhpSolver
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
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
trivial <class 'casadi.casadi.WorhpSolver'>
This module 'worhp' is licensed for versions <= 2.0 to:
Attila Kozma
KU Leuven, ESAT
on host 'moinette' until 28.02.2013

LICENSED FOR NON-PROFIT, ACADEMIC OR INSTRUCTIONAL USE.
YOU ARE NOT PERMITTED TO USE THIS LICENSE COMMERCIALLY.

Error (CheckCS): Matrix HM: row 1 is empty.
Error (CheckCS): Matrix HM: col 1 is empty.
Error (CheckCS): LT-Matrix HM is missing a diagonal element at index 1.
Error (Init stage): Structural error in HM
 
 -------------------------------------------------------
This is WORHP 1.0-r1853, the ESA NLP-solver,
developed by University of Bremen and UniBW Munich.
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
Hessian  (user)  0/1 =   0.000%
 
NLP Method   Merit Function        QP Method     Interior-Point
NLP MaxIter  500                   QP MaxIter    80
LA solver    MA57 (Refine 10)      LA tolerance  1.00E-12
 
Tolerances:
Optimality  (sKKT)   1.00E-06 (1.0E-03)   IP ComTol    2.00E-07
Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
Complementarity      1.00E-03
 
Timeout               300.000  seconds
 
 
Unsuccessful termination: Error in Worhp data.
trivial <class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
trivial <class 'casadi.casadi.WorhpSolver'>
This module 'worhp' is licensed for versions <= 2.0 to:
Attila Kozma
KU Leuven, ESAT
on host 'moinette' until 28.02.2013

LICENSED FOR NON-PROFIT, ACADEMIC OR INSTRUCTIONAL USE.
YOU ARE NOT PERMITTED TO USE THIS LICENSE COMMERCIALLY.

Error (CheckCS): Matrix HM: row 1 is empty.
Error (CheckCS): Matrix HM: col 1 is empty.
Error (CheckCS): LT-Matrix HM is missing a diagonal element at index 1.
Error (Init stage): Structural error in HM
 
 -------------------------------------------------------
This is WORHP 1.0-r1853, the ESA NLP-solver,
developed by University of Bremen and UniBW Munich.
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
Hessian  (user)  0/1 =   0.000%
 
NLP Method   Merit Function        QP Method     Interior-Point
NLP MaxIter  500                   QP MaxIter    80
LA solver    MA57 (Refine 10)      LA tolerance  1.00E-12
 
Tolerances:
Optimality  (sKKT)   1.00E-06 (1.0E-03)   IP ComTol    2.00E-07
Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
Complementarity      1.00E-03
 
Timeout               300.000  seconds
 
 
Unsuccessful termination: Error in Worhp data.
trivial, overconstrained
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
<class 'casadi.casadi.WorhpSolver'>
This module 'worhp' is licensed for versions <= 2.0 to:
Attila Kozma
KU Leuven, ESAT
on host 'moinette' until 28.02.2013

LICENSED FOR NON-PROFIT, ACADEMIC OR INSTRUCTIONAL USE.
YOU ARE NOT PERMITTED TO USE THIS LICENSE COMMERCIALLY.

Error (CheckCS): Matrix HM: row 1 is empty.
Error (CheckCS): Matrix HM: col 1 is empty.
Error (CheckCS): LT-Matrix HM is missing a diagonal element at index 1.
Error (Init stage): Structural error in HM
 
 -------------------------------------------------------
This is WORHP 1.0-r1853, the ESA NLP-solver,
developed by University of Bremen and UniBW Munich.
Usage of WORHP is subject to terms and conditions.
Visit http://www.worhp.de for more information.
 -------------------------------------------------------
 
Total number of variables ........................        1
variables with lower bound only        0
variables with lower and upper bound        1
variables with upper bound only        0
Total number of box constraints ..................        2
Total number of other constraints ................        6
equality constraints        0
inequality constraints with lower bound only        0
inequality constraints with lower and upper bound        3
inequality constraints with upper bound only        0
 
Gradient (user)  1/1 = 100.000%
Jacobian (user)  3/3 = 100.000%
Hessian  (user)  0/1 =   0.000%
 
NLP Method   Merit Function        QP Method     Interior-Point
NLP MaxIter  500                   QP MaxIter    80
LA solver    MA57 (Refine 10)      LA tolerance  1.00E-12
 
Tolerances:
Optimality  (sKKT)   1.00E-06 (1.0E-03)   IP ComTol    2.00E-07
Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
Complementarity      1.00E-03
 
Timeout               300.000  seconds
 
 
Unsuccessful termination: Error in Worhp data.
trivial2, overconstrained
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
<class 'casadi.casadi.WorhpSolver'>
This module 'worhp' is licensed for versions <= 2.0 to:
Attila Kozma
KU Leuven, ESAT
on host 'moinette' until 28.02.2013

LICENSED FOR NON-PROFIT, ACADEMIC OR INSTRUCTIONAL USE.
YOU ARE NOT PERMITTED TO USE THIS LICENSE COMMERCIALLY.

Error (CheckCS): Matrix HM: row 1 is empty.
Error (CheckCS): Matrix HM: col 1 is empty.
Error (CheckCS): LT-Matrix HM is missing a diagonal element at index 1.
Error (Init stage): Structural error in HM
 
 -------------------------------------------------------
This is WORHP 1.0-r1853, the ESA NLP-solver,
developed by University of Bremen and UniBW Munich.
Usage of WORHP is subject to terms and conditions.
Visit http://www.worhp.de for more information.
 -------------------------------------------------------
 
Total number of variables ........................        1
variables with lower bound only        0
variables with lower and upper bound        1
variables with upper bound only        0
Total number of box constraints ..................        2
Total number of other constraints ................        6
equality constraints        0
inequality constraints with lower bound only        0
inequality constraints with lower and upper bound        3
inequality constraints with upper bound only        0
 
Gradient (user)  1/1 = 100.000%
Jacobian (user)  3/3 = 100.000%
Hessian  (user)  0/1 =   0.000%
 
NLP Method   Merit Function        QP Method     Interior-Point
NLP MaxIter  500                   QP MaxIter    80
LA solver    MA57 (Refine 10)      LA tolerance  1.00E-12
 
Tolerances:
Optimality  (sKKT)   1.00E-06 (1.0E-03)   IP ComTol    2.00E-07
Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
Complementarity      1.00E-03
 
Timeout               300.000  seconds
 
 
Unsuccessful termination: Error in Worhp data.
trivial , overconstrained, using MX
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
<class 'casadi.casadi.WorhpSolver'>
This module 'worhp' is licensed for versions <= 2.0 to:
Attila Kozma
KU Leuven, ESAT
on host 'moinette' until 28.02.2013

LICENSED FOR NON-PROFIT, ACADEMIC OR INSTRUCTIONAL USE.
YOU ARE NOT PERMITTED TO USE THIS LICENSE COMMERCIALLY.

Error (CheckCS): Matrix HM: row 1 is empty.
Error (CheckCS): Matrix HM: col 1 is empty.
Error (CheckCS): LT-Matrix HM is missing a diagonal element at index 1.
Error (Init stage): Structural error in HM
 
 -------------------------------------------------------
This is WORHP 1.0-r1853, the ESA NLP-solver,
developed by University of Bremen and UniBW Munich.
Usage of WORHP is subject to terms and conditions.
Visit http://www.worhp.de for more information.
 -------------------------------------------------------
 
Total number of variables ........................        1
variables with lower bound only        0
variables with lower and upper bound        1
variables with upper bound only        0
Total number of box constraints ..................        2
Total number of other constraints ................        6
equality constraints        0
inequality constraints with lower bound only        0
inequality constraints with lower and upper bound        3
inequality constraints with upper bound only        0
 
Gradient (user)  1/1 = 100.000%
Jacobian (user)  3/3 = 100.000%
Hessian  (user)  0/1 =   0.000%
 
NLP Method   Merit Function        QP Method     Interior-Point
NLP MaxIter  500                   QP MaxIter    80
LA solver    MA57 (Refine 10)      LA tolerance  1.00E-12
 
Tolerances:
Optimality  (sKKT)   1.00E-06 (1.0E-03)   IP ComTol    2.00E-07
Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
Complementarity      1.00E-03
 
Timeout               300.000  seconds
 
 
Unsuccessful termination: Error in Worhp data.
degenerate optimization IPOPT
degenerate optimization IPOPT, overconstrained
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
<class 'casadi.casadi.WorhpSolver'>
This module 'worhp' is licensed for versions <= 2.0 to:
Attila Kozma
KU Leuven, ESAT
on host 'moinette' until 28.02.2013

LICENSED FOR NON-PROFIT, ACADEMIC OR INSTRUCTIONAL USE.
YOU ARE NOT PERMITTED TO USE THIS LICENSE COMMERCIALLY.

Error (CheckCS): Matrix HM: row 1 is empty.
Error (CheckCS): Matrix HM: row 2 is empty.
Error (CheckCS): Matrix HM: col 1 is empty.
Error (CheckCS): Matrix HM: col 2 is empty.
Error (CheckCS): LT-Matrix HM is missing a diagonal element at index 1.
Error (Init stage): Structural error in HM
 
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
Total number of other constraints ................        4
equality constraints        2
inequality constraints with lower bound only        0
inequality constraints with lower and upper bound        1
inequality constraints with upper bound only        0
 
Gradient (user)  1/2 =  50.000%
Jacobian (user)  5/6 =  83.333%
Hessian  (user)  0/3 =   0.000%
 
NLP Method   Merit Function        QP Method     Interior-Point
NLP MaxIter  500                   QP MaxIter    80
LA solver    MA57 (Refine 10)      LA tolerance  1.00E-12
 
Tolerances:
Optimality  (sKKT)   1.00E-06 (1.0E-03)   IP ComTol    2.00E-07
Feasibility          1.00E-06 (1.0E-03)   IP ResTol    5.00E-08
Complementarity      1.00E-03
 
Timeout               300.000  seconds
 
 
Unsuccessful termination: Error in Worhp data.
trivial IPOPT, infinity bounds
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
<class 'casadi.casadi.WorhpSolver'>

FFFFF..
==============================
12. vectortools.py
13. fx.py
14. ad.py
15. sx.py
16. mx_jacobian_sparsity.py
Ran 16 tests, 1 fails.
make: *** [unittests_py] Error 1

