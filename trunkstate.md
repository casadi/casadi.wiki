The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was 9728696bc6c84c726e612d9ac4d71190f66f8b1e, changelist bf7943a, 682f076, b6affa3, d8567b8, bab83d6, 4905267, 9728696. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" # No memory checks
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. symbolic.py
07. implicitfunction.py
08. integration.py
09. simulator.py
10. typemaps_futurediv.py
11. matrix.py
12. ocp.py
13. mx.py
14. nlp.py
In python, nlp.py failed:
==============================
returncode:  1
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
time spent in main loop: 0.01 s.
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
   0  1.000000e+00 0.00e+00 0.00e+00 0.00e+00      -  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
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
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               1
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         1
Number of nonzeros in Lagrangian Hessian:          1

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 0.00e+00 0.00e+00      -  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
trivial, overconstrained
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               1
Number of constraints:                             3
Number of nonzeros in constraint Jacobian:         3
Number of nonzeros in Lagrangian Hessian:          1

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 0.00e+00 0.00e+00      -  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
trivial2, overconstrained
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               1
Number of constraints:                             3
Number of nonzeros in constraint Jacobian:         3
Number of nonzeros in Lagrangian Hessian:          1

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 0.00e+00 0.00e+00      -  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
trivial , overconstrained, using MX
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               1
Number of constraints:                             3
Number of nonzeros in constraint Jacobian:         3
Number of nonzeros in Lagrangian Hessian:          1

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 0.00e+00 0.00e+00      -  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
degenerate optimization IPOPT
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               2
Number of constraints:                             2
Number of nonzeros in constraint Jacobian:         3
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  0.000000e+00 3.00e+00 0.00e+00 0.00e+00      -  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        3
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        2
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 3.00e+00 0.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  9.0000000e+00 0.00e+00 1.40e-01  -1.0 3.00e+00    -  7.67e-01 1.00e+00h  1

Number of Iterations....: 1

                                   (scaled)                 (unscaled)
Objective...............:   9.0000000000000000e+00    9.0000000000000000e+00
Dual infeasibility......:   0.0000000000000000e+00    0.0000000000000000e+00
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   0.0000000000000000e+00    0.0000000000000000e+00
Overall NLP error.......:   0.0000000000000000e+00    0.0000000000000000e+00


Number of objective function evaluations             = 2
Number of objective gradient evaluations             = 2
Number of equality constraint evaluations            = 2
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 1
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   1  0.000000e+00 0.00e+00 6.00e+00 6.00e+00      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        3
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        2
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 0.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0

Number of Iterations....: 0

                                   (scaled)                 (unscaled)
Objective...............:   0.0000000000000000e+00    0.0000000000000000e+00
Dual infeasibility......:   0.0000000000000000e+00    0.0000000000000000e+00
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   0.0000000000000000e+00    0.0000000000000000e+00
Overall NLP error.......:   0.0000000000000000e+00    0.0000000000000000e+00


Number of objective function evaluations             = 1
Number of objective gradient evaluations             = 1
Number of equality constraint evaluations            = 1
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 1
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2  0.000000e+00 0.00e+00 0.00e+00 0.00e+00      -  1 

CasADi::SQPMethod: Convergence achieved after 2 iterations.
degenerate optimization IPOPT, overconstrained
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               2
Number of constraints:                             3
Number of nonzeros in constraint Jacobian:         5
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  0.000000e+00 3.00e+00 0.00e+00 0.00e+00      -  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        3
Number of nonzeros in inequality constraint Jacobian.:        2
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        2
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 3.00e+00 0.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  9.0000000e+00 0.00e+00 4.53e-01  -1.0 6.00e+00    -  6.23e-01 1.00e+00h  1

Number of Iterations....: 1

                                   (scaled)                 (unscaled)
Objective...............:   9.0000000000000000e+00    9.0000000000000000e+00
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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   1  0.000000e+00 0.00e+00 6.00e+00 6.00e+00      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        3
Number of nonzeros in inequality constraint Jacobian.:        2
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        2
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 0.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0

Number of Iterations....: 0

                                   (scaled)                 (unscaled)
Objective...............:   0.0000000000000000e+00    0.0000000000000000e+00
Dual infeasibility......:   0.0000000000000000e+00    0.0000000000000000e+00
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   0.0000000000000000e+00    0.0000000000000000e+00
Overall NLP error.......:   0.0000000000000000e+00    0.0000000000000000e+00


Number of objective function evaluations             = 1
Number of objective gradient evaluations             = 1
Number of equality constraint evaluations            = 1
Number of inequality constraint evaluations          = 1
Number of equality constraint Jacobian evaluations   = 1
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2  0.000000e+00 0.00e+00 0.00e+00 0.00e+00      -  1 

CasADi::SQPMethod: Convergence achieved after 2 iterations.
trivial IPOPT, infinity bounds
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               1
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         1
Number of nonzeros in Lagrangian Hessian:          1

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 0.00e+00 0.00e+00      -  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
trivial IPOPT, using MX
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               1
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         1
Number of nonzeros in Lagrangian Hessian:          1

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 0.00e+00 0.00e+00      -  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
trivial IPOPT, no constraints
<class 'casadi.casadi.IpoptSolver'>
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        0

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  1.0000000e+00 0.00e+00 2.00e+00   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  4.4444445e-01 0.00e+00 1.62e+00  -5.0 1.67e+00    -  8.49e-01 1.00e+00f  1
   2  1.0294554e-04 0.00e+00 1.43e-02  -1.0 6.57e-01    -  9.53e-01 1.00e+00f  1
   3  4.1837062e-13 0.00e+00 2.42e-05  -3.3 1.01e-02    -  9.96e-01 1.00e+00f  1
   4  8.7456296e-24 0.00e+00 2.51e-08  -9.1 6.47e-07    -  9.99e-01 1.00e+00f  1
   5  3.8913290e-17 0.00e+00 2.44e-17  -6.2 6.24e-09    -  1.00e+00 1.00e+00f  1
   6  8.4323185e-23 0.00e+00 2.04e-17  -9.0 6.23e-09    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:   8.4323185147689726e-23    8.4323185147689726e-23
Dual infeasibility......:   2.0387037484116742e-17    2.0387037484116742e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   9.0909133587782574e-10    9.0909133587782574e-10
Overall NLP error.......:   9.0909133587782574e-10    9.0909133587782574e-10


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        0

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  1.0000000e+00 0.00e+00 2.00e+00   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  4.4444445e-01 0.00e+00 1.62e+00  -5.0 1.67e+00    -  8.49e-01 1.00e+00f  1
   2  1.0294554e-04 0.00e+00 1.43e-02  -1.0 6.57e-01    -  9.53e-01 1.00e+00f  1
   3  4.1837062e-13 0.00e+00 2.42e-05  -3.3 1.01e-02    -  9.96e-01 1.00e+00f  1
   4  8.7456296e-24 0.00e+00 2.51e-08  -9.1 6.47e-07    -  9.99e-01 1.00e+00f  1
   5  3.8913290e-17 0.00e+00 2.44e-17  -6.2 6.24e-09    -  1.00e+00 1.00e+00f  1
   6  8.4323185e-23 0.00e+00 2.04e-17  -9.0 6.23e-09    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:   8.4323185147689726e-23    8.4323185147689726e-23
Dual infeasibility......:   2.0387037484116742e-17    2.0387037484116742e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   9.0909133587782574e-10    9.0909133587782574e-10
Overall NLP error.......:   9.0909133587782574e-10    9.0909133587782574e-10


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
IPOPT min ||x||^2_2
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.01 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
residuals
[  0.00000000e+00  -5.05269437e-12  -1.01181286e-11  -1.52091673e-11
  -2.03390083e-11  -2.55210297e-11  -3.07692760e-11  -3.60983465e-11
  -4.15238954e-11  -4.70621320e-11]
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                              10
Number of constraints:                            10
Number of nonzeros in constraint Jacobian:        10
Number of nonzeros in Lagrangian Hessian:        100

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  3.518519e+00 0.00e+00 0.00e+00 0.00e+00      -  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
residuals
[ 0.         -0.11111111 -0.22222222 -0.33333333 -0.44444444 -0.55555556
 -0.66666667 -0.77777778 -0.88888889 -1.        ]
rosenbrock, limited-memory hessian approx
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.02 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               2
Number of constraints:                             0
Number of nonzeros in constraint Jacobian:         0
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 0.00e+00 0.00e+00      -  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
rosenbrock, limited-memory hessian approx
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.03 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               2
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         2
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 0.00e+00 0.00e+00      -  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
rosenbrock fixed, limited-memory hessian approx
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               2
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         2
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.010000e+02 0.00e+00 0.00e+00 0.00e+00      -  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
rosenbrock, exact hessian
<class 'casadi.casadi.IpoptSolver'>
CasADi log message: Objective function initialized
CasADi log message: Hessian function initialized
There are 2 variables and 0 constraints.
Using exact Hessian
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_jac_g started
CasADi log message: eval_jac_g quick return (m==0)
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using exact Hessian

Number of variables:                               2
Number of constraints:                             0
Number of nonzeros in constraint Jacobian:         0
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 0.00e+00 0.00e+00      -  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
rosenbrock, exact hessian, constrained
Matrix<double>(rows = 2, cols = 2):
[[22,  -200 ]
 [-200,  120 ]]

<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using exact Hessian

Number of variables:                               2
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         2
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  6.500000e+00 0.00e+00 0.00e+00 0.00e+00-315.74  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
rosenbrock, exact hessian generated, constrained
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using exact Hessian

Number of variables:                               2
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         2
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  6.500000e+00 0.00e+00 0.00e+00 0.00e+00      -  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
rosenbrock, exact hessian generated, constrained, parametric
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using exact Hessian

Number of variables:                               2
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         2
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  6.500000e+00 0.00e+00 0.00e+00 0.00e+00      -  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
rosenbrock, exact hessian, constrained, 
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using exact Hessian

Number of variables:                               2
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         2
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  6.500000e+00 0.00e+00 0.00e+00 0.00e+00-315.74  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
rosenbrock, exact hessian generated
<class 'casadi.casadi.IpoptSolver'>
CasADi log message: Objective function initialized
CasADi log message: generating hessian
CasADi log message: Unconstrained Hessian function generated
CasADi log message: Hessian function initialized
There are 2 variables and 0 constraints.
Using exact Hessian
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_jac_g started
CasADi log message: eval_jac_g quick return (m==0)
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
CasADi log message: generating hessian
CasADi log message: Unconstrained Hessian function generated
CasADi log message: Hessian function initialized
-------------------------------------------
This is CasADi::SQPMethod.
Using exact Hessian

Number of variables:                               2
Number of constraints:                             0
Number of nonzeros in constraint Jacobian:         0
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 0.00e+00 0.00e+00-151.87  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
rosenbrock, exact hessian generated, parametric
<class 'casadi.casadi.IpoptSolver'>
CasADi log message: Objective function initialized
CasADi log message: generating hessian
CasADi log message: Unconstrained Hessian function generated
CasADi log message: Hessian function initialized
There are 2 variables and 0 constraints.
Using exact Hessian
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_jac_g started
CasADi log message: eval_jac_g quick return (m==0)
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
CasADi log message: generating hessian
CasADi log message: Unconstrained Hessian function generated
CasADi log message: Hessian function initialized
-------------------------------------------
This is CasADi::SQPMethod.
Using exact Hessian

Number of variables:                               2
Number of constraints:                             0
Number of nonzeros in constraint Jacobian:         0
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 0.00e+00 0.00e+00      -  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
rosenbrock, exact hessian generated, non-free x
<class 'casadi.casadi.IpoptSolver'>
CasADi log message: Objective function initialized
CasADi log message: generating hessian
CasADi log message: Unconstrained Hessian function generated
CasADi log message: Hessian function initialized
There are 2 variables and 0 constraints.
Using exact Hessian
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_jac_g started
CasADi log message: eval_jac_g quick return (m==0)
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
CasADi log message: generating hessian
CasADi log message: Unconstrained Hessian function generated
CasADi log message: Hessian function initialized
-------------------------------------------
This is CasADi::SQPMethod.
Using exact Hessian

Number of variables:                               2
Number of constraints:                             0
Number of nonzeros in constraint Jacobian:         0
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 1.00e+00 0.00e+00 0.00e+00-315.73  0 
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
   0 -1.0000000e+00 0.00e+00 1.96e-08  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.0000000e+00 0.00e+00 1.96e-01  -1.0 9.80e-02    -  1.00e+00 1.00e-07f  2
   2 -1.0000000e+00 0.00e+00 2.00e-12  -8.6 2.51e-20    -  1.00e+00 1.00e+00   0
   3 -1.0000000e+00 0.00e+00 1.11e-16 -12.9 5.01e-17    -  1.00e+00 1.00e+00T  0

Number of Iterations....: 3

                                   (scaled)                 (unscaled)
Objective...............:  -1.0000000000000000e+00   -1.0000000000000000e+00
Dual infeasibility......:   1.1102230246251565e-16    1.1102230246251565e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2545558159024407e-13    1.2545558159024407e-13
Overall NLP error.......:   1.2545558159024407e-13    1.2545558159024407e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 4
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   1  1.690682e+01 3.60e-01 1.86e+02 1.00e+00-315.73  3F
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
   0  6.9469629e+01 0.00e+00 2.71e+02  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  6.9469615e+01 0.00e+00 2.05e+02  -1.0 9.95e-01    -  9.09e-01 1.00e-07f  2
   2 -6.2899832e+00 0.00e+00 7.28e-01  -3.8 8.70e-01    -  9.21e-01 1.00e+00f  1
   3 -6.2899840e+00 0.00e+00 3.63e-11  -5.7 9.10e-05    -  1.00e+00 1.00e+00f  1
   4 -6.2899841e+00 0.00e+00 8.88e-08  -8.6 1.54e-09    -  8.68e-01 1.00e+00f  1
   5 -6.2899846e+00 0.00e+00 1.48e-14  -8.6 1.08e-08    -  1.00e+00 1.00e+00f  1
   6 -6.2899846e+00 0.00e+00 1.07e-12 -12.9 1.48e-11    -  9.99e-01 1.00e+00f  1
   7 -6.2899846e+00 0.00e+00 3.51e-14 -12.9 5.76e-14    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -6.0400706275388334e+00   -6.2899845898238844e+00
Dual infeasibility......:   3.5124775809268483e-14    3.6578098533152800e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2576365105030768e-13    1.3096724787616531e-13
Overall NLP error.......:   1.2576365105030768e-13    1.3096724787616531e-13


Number of objective function evaluations             = 13
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2  1.679616e+00 0.00e+00 3.31e+01 1.23e+00-315.73  1 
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
   0  0.0000000e+00 0.00e+00 5.18e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.6796144e+00 0.00e+00 7.06e-04  -1.0 1.29e-01    -  9.87e-01 1.00e+00f  1
   2 -1.6796163e+00 0.00e+00 6.96e-07  -8.6 1.39e-04    -  1.00e+00 1.00e+00f  1
   3 -1.6796163e+00 0.00e+00 7.11e-15  -8.6 3.53e-09    -  1.00e+00 1.00e+00f  1
   4 -1.6796163e+00 0.00e+00 2.66e-15 -12.9 2.82e-13    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 4

                                   (scaled)                 (unscaled)
Objective...............:  -1.6796163317759414e+00   -1.6796163317759414e+00
Dual infeasibility......:   2.6645352591003757e-15    2.6645352591003757e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2900341455651990e-13    1.2900341455651990e-13
Overall NLP error.......:   1.2900341455651990e-13    1.2900341455651990e-13


Number of objective function evaluations             = 5
Number of objective gradient evaluations             = 5
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   3  3.088393e-17 0.00e+00 3.48e-07 1.30e-01-315.73  1 

CasADi::SQPMethod: Convergence achieved after 3 iterations.
rosenbrock, exact hessian, parametric
<class 'casadi.casadi.IpoptSolver'>
CasADi log message: Objective function initialized
CasADi log message: Hessian function initialized
There are 2 variables and 0 constraints.
Using exact Hessian
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_jac_g started
CasADi log message: eval_jac_g quick return (m==0)
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using exact Hessian

Number of variables:                               2
Number of constraints:                             0
Number of nonzeros in constraint Jacobian:         0
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 0.00e+00 0.00e+00-315.73  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
Change in X settings
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.02 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               2
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         2
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.010000e+02 0.00e+00 0.00e+00 0.00e+00      -  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.010000e+02 0.00e+00 2.02e+02 0.00e+00      -  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 6.70e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -5.4607879e-03 0.00e+00 3.37e+01  -1.0 1.11e+00    -  8.99e-01 2.47e-03f  4
   2 -1.9846169e+00 0.00e+00 1.52e+00  -5.7 1.82e+00    -  8.46e-01 1.00e+00f  1
   3 -1.9999818e+00 0.00e+00 1.85e-02  -5.7 1.69e-01    -  9.88e-01 1.00e+00f  1
   4 -2.0000003e+00 0.00e+00 3.41e-13  -5.7 6.06e-03    -  1.00e+00 1.00e+00f  1
   5 -2.0000007e+00 0.00e+00 4.24e-07  -8.6 8.07e-06    -  8.19e-01 1.00e+00f  1
   6 -2.0000020e+00 0.00e+00 1.89e-15  -8.6 6.24e-09    -  1.00e+00 1.00e+00f  1
   7 -2.0000020e+00 0.00e+00 1.07e-13 -12.9 5.39e-10    -  9.99e-01 1.00e+00f  1
   8 -2.0000020e+00 0.00e+00 1.33e-15 -12.9 2.50e-14    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -1.0000009999998745e+00   -2.0000019999997489e+00
Dual infeasibility......:   1.3318398779118244e-15    2.6636797558236489e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544318429470940e-13    2.5088636858941880e-13
Overall NLP error.......:   1.2544318429470940e-13    2.5088636858941880e-13


Number of objective function evaluations             = 13
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 13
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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   1  4.083386e+01 0.00e+00 5.83e+02 2.00e+00      -  3 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 7.97e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.3517334e+01 0.00e+00 1.07e+02  -1.0 1.27e+00    -  8.60e-01 3.32e-02f  1
   2 -2.0827702e+02 0.00e+00 1.23e+00  -3.8 1.23e+00    -  8.65e-01 1.00e+00f  1
   3 -2.0827709e+02 0.00e+00 2.91e-11  -5.7 7.05e-04    -  1.00e+00 1.00e+00f  1
   4 -2.0827708e+02 0.00e+00 1.52e-14  -5.7 8.59e-08    -  1.00e+00 1.00e+00f  1
   5 -2.0827708e+02 0.00e+00 7.68e-09  -8.6 2.36e-09    -  8.98e-01 1.00e+00f  1
   6 -2.0827709e+02 0.00e+00 9.35e-15  -8.6 1.22e-08    -  1.00e+00 1.00e+00f  1
   7 -2.0827709e+02 0.00e+00 1.27e-13 -12.9 4.53e-11    -  9.99e-01 1.00e+00f  1
   8 -2.0827709e+02 0.00e+00 7.63e-15 -12.9 1.37e-13    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -6.3611439833853105e+01   -2.0827708519550347e+02
Dual infeasibility......:   7.6292689545997931e-15    2.4979813445300233e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544346070672196e-13    4.1072798259360107e-13
Overall NLP error.......:   1.2544346070672196e-13    4.1072798259360107e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2  8.726554e+01 0.00e+00 1.01e+02 1.27e+00      -  2 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 8.44e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -7.4830620e-01 0.00e+00 6.65e+01  -1.0 2.36e-01    -  9.77e-01 3.25e-02f  1
   2 -1.1728001e+01 0.00e+00 2.63e-02  -3.8 2.29e-01    -  9.79e-01 1.00e+00f  1
   3 -1.1728001e+01 0.00e+00 1.34e-12  -5.7 1.50e-05    -  1.00e+00 1.00e+00f  1
   4 -1.1728001e+01 0.00e+00 4.23e-11  -8.6 3.58e-10    -  1.00e+00 1.00e+00f  1
   5 -1.1728001e+01 0.00e+00 5.10e-15 -12.9 1.79e-10    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 5

                                   (scaled)                 (unscaled)
Objective...............:  -6.2969658375465096e+00   -1.1728001440649756e+01
Dual infeasibility......:   5.1011457697138380e-15    9.5008050670127864e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2604593843330420e-13    2.3475861004667925e-13
Overall NLP error.......:   1.2604593843330420e-13    2.3475861004667925e-13


Number of objective function evaluations             = 6
Number of objective gradient evaluations             = 6
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 6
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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   3  5.668317e+01 0.00e+00 1.88e+02 2.37e-01      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 9.99e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.1576681e+00 0.00e+00 2.40e+02  -1.0 1.79e+00    -  8.53e-01 1.18e-02f  1
   2 -1.3578981e+02 0.00e+00 3.82e+00  -3.8 1.78e+00    -  8.56e-01 1.00e+00f  1
   3 -1.3579005e+02 0.00e+00 8.20e-11  -5.7 2.43e-03    -  1.00e+00 1.00e+00f  1
   4 -1.3579005e+02 0.00e+00 5.68e-14  -5.7 1.24e-06    -  1.00e+00 1.00e+00f  1
   5 -1.3579005e+02 0.00e+00 1.06e-07  -8.6 1.32e-08    -  8.58e-01 1.00e+00f  1
   6 -1.3579005e+02 0.00e+00 5.68e-14  -8.6 1.02e-08    -  1.00e+00 1.00e+00f  1
   7 -1.3579005e+02 0.00e+00 5.40e-13 -12.9 5.12e-11    -  9.99e-01 1.00e+00f  1
   8 -1.3579005e+02 0.00e+00 2.84e-14 -12.9 3.89e-14    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.9998596315786799e+01   -1.3579005205799032e+02
Dual infeasibility......:   2.8421709430404007e-14    4.2882728854901637e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544309433078970e-13    1.8926877758987199e-13
Overall NLP error.......:   1.2544309433078970e-13    1.8926877758987199e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   4  2.979986e+02 0.00e+00 1.36e+03 1.80e+00      -  3F
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 7.68e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -2.5824272e+02 0.00e+00 5.70e+01  -1.0 1.01e+00    -  8.81e-01 2.56e-01f  1
   2 -5.8008396e+02 0.00e+00 1.13e-01  -3.8 7.58e-01    -  9.11e-01 1.00e+00f  1
   3 -5.8008401e+02 0.00e+00 1.59e-12  -5.7 2.91e-04    -  1.00e+00 1.00e+00f  1
   4 -5.8008401e+02 0.00e+00 1.60e-14  -8.6 1.49e-08    -  1.00e+00 1.00e+00f  1
   5 -5.8008401e+02 0.00e+00 8.58e-13 -12.9 1.70e-10    -  9.94e-01 1.00e+00f  1
   6 -5.8008401e+02 0.00e+00 5.81e-15 -12.9 4.24e-12    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:  -5.0868679989760345e+01   -5.8008400523504315e+02
Dual infeasibility......:   5.8057899757095623e-15    6.6206669867214953e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2546226994637231e-13    1.4307164265127751e-12
Overall NLP error.......:   1.2546226994637231e-13    1.4307164265127751e-12


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 7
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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   5  3.599185e+01 0.00e+00 1.80e+02 1.02e+00      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 9.29e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -8.2877888e-01 0.00e+00 8.85e+01  -1.0 1.20e-01    -  9.88e-01 4.64e-02f  1
   2 -9.1443837e+00 0.00e+00 4.32e-03  -3.8 1.14e-01    -  9.91e-01 1.00e+00f  1
   3 -9.1443837e+00 0.00e+00 6.28e-12  -5.7 1.39e-06    -  1.00e+00 1.00e+00f  1
   4 -9.1443837e+00 0.00e+00 6.39e-13  -8.6 1.09e-10    -  1.00e+00 1.00e+00f  1
   5 -9.1443837e+00 0.00e+00 1.16e-14 -12.9 1.61e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 5

                                   (scaled)                 (unscaled)
Objective...............:  -5.9984128716478597e+00   -9.1443837171217481e+00
Dual infeasibility......:   1.1559536558210584e-14    1.7622134411587381e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2613389308156586e-13    1.9228698369930384e-13
Overall NLP error.......:   1.2613389308156586e-13    1.9228698369930384e-13


Number of objective function evaluations             = 6
Number of objective gradient evaluations             = 6
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 6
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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   6  1.876161e+01 0.00e+00 1.52e+02 1.20e-01      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 8.87e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -2.7457709e+00 0.00e+00 1.17e+02  -1.0 5.14e-01    -  9.53e-01 4.17e-02f  1
   2 -3.3663427e+01 0.00e+00 1.08e-01  -3.8 4.93e-01    -  9.57e-01 1.00e+00f  1
   3 -3.3663428e+01 0.00e+00 8.75e-12  -5.7 7.18e-05    -  1.00e+00 1.00e+00f  1
   4 -3.3663428e+01 0.00e+00 8.75e-12  -8.6 1.73e-09    -  1.00e+00 1.00e+00f  1
   5 -3.3663428e+01 0.00e+00 2.13e-14 -12.9 2.28e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 5

                                   (scaled)                 (unscaled)
Objective...............:  -2.5734947774695371e+01   -3.3663427520274652e+01
Dual infeasibility......:   2.1316282072803006e-14    2.7883449496062869e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2606242126338102e-13    1.6490001139240278e-13
Overall NLP error.......:   1.2606242126338102e-13    1.6490001139240278e-13


Number of objective function evaluations             = 6
Number of objective gradient evaluations             = 6
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 6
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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   7  3.703600e+01 0.00e+00 3.68e+02 5.15e-01      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 7.98e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -2.4669495e+01 0.00e+00 5.95e+01  -1.0 3.61e-01    -  9.58e-01 2.53e-01f  1
   2 -5.5850866e+01 0.00e+00 1.48e-02  -3.8 2.70e-01    -  9.68e-01 1.00e+00f  1
   3 -5.5850866e+01 0.00e+00 3.24e-12  -5.7 1.61e-05    -  1.00e+00 1.00e+00f  1
   4 -5.5850866e+01 0.00e+00 1.20e-15  -8.6 3.52e-10    -  1.00e+00 1.00e+00h  1
   5 -5.5850866e+01 0.00e+00 1.31e-12 -12.9 1.85e-10    -  9.94e-01 1.00e+00f  1
   6 -5.5850866e+01 0.00e+00 7.26e-15 -12.9 4.67e-12    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:  -1.8079429850426688e+01   -5.5850866207193619e+01
Dual infeasibility......:   7.2565382264398365e-15    2.2416854345808499e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2546293147084180e-13    3.8757933505159246e-13
Overall NLP error.......:   1.2546293147084180e-13    3.8757933505159246e-13


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 7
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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   8  3.188044e+00 0.00e+00 7.59e+01 3.62e-01      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 5.51e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -8.4442347e-01 0.00e+00 4.21e+01  -1.0 6.27e-02    -  9.93e-01 2.35e-01f  1
   2 -2.0335960e+00 0.00e+00 1.22e-04  -5.7 4.80e-02    -  9.96e-01 1.00e+00f  1
   3 -2.0335960e+00 0.00e+00 5.11e-12  -8.6 3.63e-07    -  1.00e+00 1.00e+00f  1
   4 -2.0335960e+00 0.00e+00 1.36e-12 -12.9 1.39e-10    -  9.95e-01 1.00e+00f  1
   5 -2.0335960e+00 0.00e+00 7.59e-15 -12.9 3.47e-12    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 5

                                   (scaled)                 (unscaled)
Objective...............:  -2.0335959813502051e+00   -2.0335959813502051e+00
Dual infeasibility......:   7.5944065022677488e-15    7.5944065022677488e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2545836885644470e-13    1.2545836885644470e-13
Overall NLP error.......:   1.2545836885644470e-13    1.2545836885644470e-13


Number of objective function evaluations             = 6
Number of objective gradient evaluations             = 6
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 6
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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   9  3.687800e-01 0.00e+00 2.73e+01 6.27e-02      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 1.98e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -4.2239483e-01 0.00e+00 6.01e-03  -1.0 3.58e-02    -  9.95e-01 1.00e+00f  1
   2 -4.2239516e-01 0.00e+00 8.36e-08  -8.6 3.15e-05    -  1.00e+00 1.00e+00f  1
   3 -4.2239516e-01 0.00e+00 1.66e-15  -8.6 4.37e-10    -  1.00e+00 1.00e+00f  1
   4 -4.2239516e-01 0.00e+00 5.48e-10 -12.9 5.35e-09    -  8.29e-01 1.00e+00f  1
   5 -4.2239516e-01 0.00e+00 8.88e-16 -12.9 1.10e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 5

                                   (scaled)                 (unscaled)
Objective...............:  -4.2239516144555317e-01   -4.2239516144555317e-01
Dual infeasibility......:   8.8817841970012523e-16    8.8817841970012523e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2588556215689622e-13    1.2588556215689622e-13
Overall NLP error.......:   1.2588556215689622e-13    1.2588556215689622e-13


Number of objective function evaluations             = 6
Number of objective gradient evaluations             = 6
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 6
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
iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
  10  1.022402e-02 0.00e+00 4.78e+00 3.58e-02      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 3.39e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.0736476e-02 0.00e+00 8.51e-05  -1.0 5.28e-03    -  9.99e-01 1.00e+00f  1
   2 -1.0736486e-02 0.00e+00 4.42e-09  -8.6 5.24e-06    -  1.00e+00 1.00e+00f  1
   3 -1.0736486e-02 0.00e+00 9.29e-16  -8.6 4.79e-11    -  1.00e+00 1.00e+00f  1
   4 -1.0736486e-02 0.00e+00 2.89e-08 -12.9 1.89e-09    -  8.93e-01 1.00e+00f  1
   5 -1.0736487e-02 0.00e+00 6.54e-16 -12.9 1.26e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 5

                                   (scaled)                 (unscaled)
Objective...............:  -1.0736486779459209e-02   -1.0736486779459209e-02
Dual infeasibility......:   6.5417159381220883e-16    6.5417159381220883e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   2.1548827194287681e-13    2.1548827194287681e-13
Overall NLP error.......:   2.1548827194287681e-13    2.1548827194287681e-13


Number of objective function evaluations             = 6
Number of objective gradient evaluations             = 6
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 6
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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  11  2.294688e-05 0.00e+00 2.24e-01 5.28e-03      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 1.60e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -2.2747773e-05 0.00e+00 1.33e-05  -1.0 2.30e-04    -  9.98e-01 1.00e+00f  1
   2 -2.2772186e-05 0.00e+00 3.89e-09  -8.6 7.77e-06    -  1.00e+00 1.00e+00f  1
   3 -2.2772186e-05 0.00e+00 2.22e-16  -8.6 4.98e-11    -  1.00e+00 1.00e+00h  1
   4 -2.2772186e-05 0.00e+00 2.01e-12 -12.9 1.41e-11    -  9.99e-01 1.00e+00f  1
   5 -2.2772190e-05 0.00e+00 1.06e-17 -12.9 1.48e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 5

                                   (scaled)                 (unscaled)
Objective...............:  -2.2772190420250353e-05   -2.2772190420250353e-05
Dual infeasibility......:   1.0576563281965959e-17    1.0576563281965959e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   2.4911442987914616e-13    2.4911442987914616e-13
Overall NLP error.......:   2.4911442987914616e-13    2.4911442987914616e-13


Number of objective function evaluations             = 6
Number of objective gradient evaluations             = 6
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 6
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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  12  1.296263e-09 0.00e+00 1.69e-03 2.37e-04      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 1.20e-03  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.3670205e-10 0.00e+00 6.18e-03  -1.0 5.92e-06    -  9.98e-01 1.56e-02f  7
   2 -1.2967262e-09 0.00e+00 1.57e-09  -8.6 1.89e-06    -  1.00e+00 1.00e+00f  1
   3 -1.2967262e-09 0.00e+00 1.11e-16  -8.6 1.19e-11    -  1.00e+00 1.00e+00f  1
   4 -1.2967262e-09 0.00e+00 5.28e-18 -12.9 1.99e-13    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 4

                                   (scaled)                 (unscaled)
Objective...............:  -1.2967261624167746e-09   -1.2967261624167746e-09
Dual infeasibility......:   5.2753211954997825e-18    5.2753211954997825e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2630688362658735e-13    1.2630688362658735e-13
Overall NLP error.......:   1.2630688362658735e-13    1.2630688362658735e-13


Number of objective function evaluations             = 12
Number of objective gradient evaluations             = 5
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 12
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
  13  1.660769e-16 0.00e+00 6.02e-07 1.80e-06      -  1 

CasADi::SQPMethod: Convergence achieved after 13 iterations.
QP
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.04 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                              50
Number of constraints:                             0
Number of nonzeros in constraint Jacobian:         0
Number of nonzeros in Lagrangian Hessian:       2500

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  7.705250e+05 0.00e+00 0.00e+00 0.00e+00      -  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               2
Number of constraints:                             3
Number of nonzeros in constraint Jacobian:         6
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  0.000000e+00 5.00e-01 0.00e+00 0.00e+00      -  0 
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
   0 -9.3494993e-01 0.00e+00 1.03e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -9.3495003e-01 0.00e+00 1.17e+00  -1.0 3.47e-01    -  1.61e-01 1.00e-07f  2
   2 -7.5937392e+00 0.00e+00 1.19e+00  -5.7 2.72e+00    -  7.31e-03 9.13e-01f  1
   3 -7.5937446e+00 0.00e+00 2.72e+00  -5.7 1.05e-05    -  1.00e+00 2.18e-01f  2
   4 -7.5937482e+00 0.00e+00 1.85e-11  -5.7 1.51e-06    -  1.00e+00 1.00e+00f  1
   5 -7.5937500e+00 0.00e+00 1.45e-07  -8.6 7.76e-07    -  9.91e-01 1.00e+00f  1
   6 -7.5937501e+00 0.00e+00 2.51e-14  -8.6 2.44e-08    -  1.00e+00 1.00e+00f  1
   7 -7.5937501e+00 0.00e+00 2.70e-11 -12.9 1.06e-09    -  9.99e-01 1.00e+00h  1
   8 -7.5937501e+00 0.00e+00 4.44e-16 -12.9 3.96e-12    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -7.5937500862497478e+00   -7.5937500862497478e+00
Dual infeasibility......:   4.4408920985006262e-16    4.4408920985006262e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2562193801922641e-13    1.2562193801922641e-13
Overall NLP error.......:   1.2562193801922641e-13    1.2562193801922641e-13


Number of objective function evaluations             = 13
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 13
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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   1 -7.437500e+00 3.00e-08 2.00e+00 1.75e+00      -  1 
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
   0  0.0000000e+00 2.00e-08 3.07e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.3811460e-02 0.00e+00 2.27e+00  -1.0 8.04e-02    -  1.00e+00 4.61e-01h  1
   2 -1.3904356e-04 6.95e-05 3.14e-02  -3.8 4.77e-02    -  9.84e-01 9.86e-01f  1
   3  1.7653780e-06 0.00e+00 1.84e-11  -5.7 3.52e-05    -  1.00e+00 1.00e+00h  1
   4 -4.3548024e-09 0.00e+00 2.51e-14  -8.6 8.85e-07    -  1.00e+00 1.00e+00f  1
   5 -7.4715342e-09 0.00e+00 1.44e-10 -12.9 1.25e-09    -  9.94e-01 1.00e+00f  1
   6 -7.4999202e-09 0.00e+00 8.88e-16 -12.9 1.49e-11    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:  -7.4999202123793902e-09   -7.4999202123793902e-09
Dual infeasibility......:   8.8817841970012523e-16    8.8817841970012523e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2548052191037877e-13    1.2548052191037877e-13
Overall NLP error.......:   1.2548052191037877e-13    1.2548052191037877e-13


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 7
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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2 -7.437500e+00 2.00e-08 2.21e-08 5.00e-09      -  1 

CasADi::SQPMethod: Convergence achieved after 2 iterations.
-------------------------------------------
This is CasADi::SQPMethod.
Using exact Hessian

Number of variables:                               2
Number of constraints:                             3
Number of nonzeros in constraint Jacobian:         6
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  0.000000e+00 5.00e-01 0.00e+00 0.00e+00-315.71  0 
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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   1 -7.437500e+00 3.00e-08 2.00e-08 1.75e+00-315.71  1 

CasADi::SQPMethod: Convergence achieved after 1 iterations.
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               2
Number of constraints:                             3
Number of nonzeros in constraint Jacobian:         6
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  0.000000e+00 0.00e+00 0.00e+00 0.00e+00      -  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
active LBG
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using exact Hessian

Number of variables:                               2
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         2
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.010000e+02 1.20e+00 0.00e+00 0.00e+00-321.62  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 1.20e+00 6.70e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  2.2776287e+00 1.18e+00 1.55e+02  -1.0 4.16e-01   4.0 9.53e-01 2.95e-02h  1
   2  5.9409441e+00 1.13e+00 1.74e+03  -1.0 6.29e-01   3.5 1.00e+00 3.52e-02h  1
   3  6.2447097e+00 0.00e+00 7.77e+02  -1.0 7.00e-01   3.0 1.00e+00 1.00e+00h  1
   4 -2.8331471e+02 0.00e+00 1.70e+02  -1.0 4.58e-01   2.6 8.93e-01 1.00e+00f  1
   5 -2.4165106e+03 0.00e+00 4.15e+02  -1.0 2.34e+00   2.1 1.50e-02 1.00e+00f  1
   6 -5.8868528e+03 0.00e+00 6.73e+02  -1.0 2.04e+00   2.5 1.00e+00 1.00e+00f  1
   7 -7.8821785e+03 0.00e+00 7.80e+02  -1.0 8.89e-01   2.9 7.69e-01 1.00e+00f  1
   8 -1.8611817e+04 0.00e+00 1.20e+03  -1.0 4.54e+00   2.5 1.00e+00 7.71e-01f  1
   9 -1.8742236e+04 0.00e+00 1.20e+03  -1.0 1.82e+00   2.9 1.00e+00 1.92e-02f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -1.8752259e+04 0.00e+00 8.00e+02  -1.0 3.68e+00    -  1.00e+00 3.39e-03f  1
  11 -2.0019678e+04 0.00e+00 7.62e+00  -1.0 3.56e+00    -  1.00e+00 9.90e-01f  1
  12 -2.0019721e+04 0.00e+00 2.27e-13  -1.0 7.41e-03    -  1.00e+00 1.00e+00f  1
  13 -2.0019973e+04 0.00e+00 2.27e-13  -2.5 1.36e-02    -  1.00e+00 1.00e+00f  1
  14 -2.0019995e+04 0.00e+00 2.27e-13  -3.8 7.26e-03    -  1.00e+00 1.00e+00f  1
  15 -2.0019999e+04 0.00e+00 8.56e-15  -3.8 3.58e-03    -  1.00e+00 1.00e+00f  1
  16 -2.0020000e+04 0.00e+00 6.00e-15  -5.7 1.89e-03    -  1.00e+00 1.00e+00f  1
  17 -2.0020000e+04 0.00e+00 1.66e-14  -5.7 9.42e-04    -  1.00e+00 1.00e+00f  1
  18 -2.0020000e+04 0.00e+00 9.40e-15  -5.7 4.66e-04    -  1.00e+00 1.00e+00f  1
  19 -2.0020000e+04 0.00e+00 2.27e-13  -8.6 2.43e-04    -  1.00e+00 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  20 -2.0020000e+04 0.00e+00 2.27e-13  -8.6 1.21e-04    -  1.00e+00 1.00e+00f  1
  21 -2.0020000e+04 0.00e+00 2.27e-13  -8.6 6.06e-05    -  1.00e+00 1.00e+00f  1
  22 -2.0020000e+04 0.00e+00 2.27e-13  -8.6 3.02e-05    -  1.00e+00 1.00e+00f  1
  23 -2.0020000e+04 0.00e+00 2.27e-13  -8.6 1.49e-05    -  1.00e+00 1.00e+00h  1
In iteration 23, 1 Slack too small, adjusting variable bound
  24 -2.0020000e+04 0.00e+00 1.12e-14 -12.9 7.86e-06    -  1.00e+00 1.00e+00f  1
In iteration 24, 1 Slack too small, adjusting variable bound
  25 -2.0020000e+04 0.00e+00 2.27e-13 -12.9 3.93e-06    -  1.00e+00 1.00e+00h  1
In iteration 25, 1 Slack too small, adjusting variable bound
  26 -2.0020000e+04 0.00e+00 2.27e-13 -12.9 1.97e-06    -  1.00e+00 1.00e+00f  1
In iteration 26, 1 Slack too small, adjusting variable bound
  27 -2.0020000e+04 0.00e+00 4.65e-15 -12.9 9.82e-07    -  1.00e+00 1.00e+00f  1
In iteration 27, 1 Slack too small, adjusting variable bound
  28 -2.0020000e+04 0.00e+00 7.55e-15 -12.9 4.91e-07    -  1.00e+00 1.00e+00f  1
In iteration 28, 1 Slack too small, adjusting variable bound
  29 -2.0020000e+04 0.00e+00 5.14e-15 -12.9 2.45e-07    -  1.00e+00 1.00e+00f  1
In iteration 29, 1 Slack too small, adjusting variable bound
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  30 -2.0020000e+04 0.00e+00 3.00e-15 -12.9 1.21e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 30

                                   (scaled)                 (unscaled)
Objective...............:  -1.0010000199099999e+04   -2.0020000398199998e+04
Dual infeasibility......:   3.0015049900393833e-15    6.0030099800787667e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.5921123620196394e-12    3.1842247240392788e-12
Overall NLP error.......:   4.7979277130281649e-13    3.1842247240392788e-12


Number of objective function evaluations             = 31
Number of objective gradient evaluations             = 31
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 31
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.008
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
   1  1.648652e+05 0.00e+00 1.15e+05 1.10e+01-321.62  3F
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 6.93e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.2160287e+05 0.00e+00 4.89e-01  -1.0 4.48e+00    -  6.42e-01 1.00e+00f  1
   2 -1.2310757e+05 0.00e+00 3.54e-01  -1.0 1.35e+00    -  9.80e-01 4.90e-01f  1
   3 -1.2310836e+05 0.00e+00 4.02e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   4 -1.2312970e+05 0.00e+00 3.59e-15  -3.8 9.55e-03    -  1.00e+00 1.00e+00f  1
   5 -1.2312985e+05 0.00e+00 7.19e-15  -5.7 6.69e-05    -  1.00e+00 1.00e+00f  1
   6 -1.2312985e+05 0.00e+00 4.40e-15  -8.6 8.57e-07    -  1.00e+00 1.00e+00f  1
   7 -1.2312985e+05 0.00e+00 7.50e-15 -12.9 1.17e-09    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -1.1845467808266311e+02   -1.2312984757200892e+05
Dual infeasibility......:   7.5042076979064793e-15    7.8003837834679425e-12
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544364574895758e-13    1.3039465582918899e-10
Overall NLP error.......:   1.2544364574895758e-13    1.3039465582918899e-10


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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2  2.182427e+04 3.24e-08 2.96e+04 7.04e+00-321.62  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 2.24e-08 7.04e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.6788700e+04 0.00e+00 3.81e-01  -1.0 1.14e+00    -  8.32e-01 1.00e+00f  1
   2 -1.6827917e+04 0.00e+00 7.04e-15  -1.0 5.88e-02    -  1.00e+00 1.00e+00f  1
   3 -1.6847252e+04 0.00e+00 4.85e-15  -2.5 2.87e-02    -  1.00e+00 1.00e+00f  1
   4 -1.6847880e+04 0.00e+00 1.81e-15  -3.8 9.34e-04    -  1.00e+00 1.00e+00f  1
   5 -1.6847919e+04 0.00e+00 1.63e-14  -5.7 5.86e-05    -  1.00e+00 1.00e+00f  1
   6 -1.6847920e+04 0.00e+00 1.55e-14  -8.6 7.28e-07    -  1.00e+00 1.00e+00f  1
   7 -1.6847920e+04 0.00e+00 1.27e-14 -12.9 9.91e-10    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -6.3332903870557026e+01   -1.6847919567301629e+04
Dual infeasibility......:   1.2695428543502320e-14    3.3772580428415961e-12
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544371296718129e-13    3.3370735543949636e-11
Overall NLP error.......:   1.2544371296718129e-13    3.3370735543949636e-11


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
   3  2.180533e+03 1.00e-08 7.21e+03 2.28e+00-321.62  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 7.16e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.8715239e+03 0.00e+00 1.33e-01  -1.0 5.31e-01    -  9.30e-01 1.00e+00f  1
   2 -1.8772014e+03 0.00e+00 1.15e-15  -1.0 4.44e-02    -  1.00e+00 1.00e+00f  1
   3 -1.8828768e+03 0.00e+00 1.36e-15  -2.5 4.49e-02    -  1.00e+00 1.00e+00f  1
   4 -1.8830563e+03 0.00e+00 7.80e-15  -3.8 1.43e-03    -  1.00e+00 1.00e+00f  1
   5 -1.8830656e+03 0.00e+00 1.90e-14  -5.7 7.40e-05    -  1.00e+00 1.00e+00f  1
   6 -1.8830657e+03 0.00e+00 6.31e-15  -8.6 9.20e-07    -  1.00e+00 1.00e+00f  1
   7 -1.8830657e+03 0.00e+00 1.26e-14 -12.9 1.25e-09    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -3.0003998693092317e+01   -1.8830657485741656e+03
Dual infeasibility......:   1.2633275722274875e-14    7.9287061195567465e-13
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544401131888096e-13    7.8729279885190220e-12
Overall NLP error.......:   1.2544401131888096e-13    7.8729279885190220e-12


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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   4  8.464786e+01 1.00e-08 1.21e+03 1.04e+00-321.62  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 7.25e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -7.7856356e+01 0.00e+00 1.09e-02  -1.0 1.45e-01    -  9.84e-01 1.00e+00f  1
   2 -7.8332437e+01 0.00e+00 1.68e-14  -1.7 6.75e-02    -  1.00e+00 1.00e+00f  1
   3 -7.8559374e+01 0.00e+00 1.44e-14  -3.8 3.41e-02    -  1.00e+00 1.00e+00f  1
   4 -7.8568504e+01 0.00e+00 7.24e-15  -5.7 1.40e-03    -  1.00e+00 1.00e+00f  1
   5 -7.8568537e+01 0.00e+00 2.84e-15  -8.6 5.02e-06    -  1.00e+00 1.00e+00f  1
   6 -7.8568537e+01 0.00e+00 1.79e-14 -12.9 3.98e-09    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:  -7.6463954122481370e+00   -7.8568537044011833e+01
Dual infeasibility......:   1.7882816566433552e-14    1.8375020648297957e-13
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2545360973388185e-13    1.2890657691979735e-12
Overall NLP error.......:   1.2545360973388185e-13    1.2890657691979735e-12


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 7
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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   5  3.166543e+00 1.00e-08 6.69e+01 2.60e-01-321.62  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 4.13e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.2545861e-01 0.00e+00 1.32e-01  -1.0 1.04e-01    -  7.01e-01 1.00e+00f  1
   2 -2.7967457e-01 0.00e+00 2.85e-01  -1.0 1.78e+00    -  6.97e-01 1.00e+00f  1
   3 -4.7047361e-01 0.00e+00 2.22e-14  -1.0 5.39e-01    -  1.00e+00 1.00e+00f  1
   4 -5.0975932e-01 0.00e+00 4.49e-14  -1.7 2.91e-01    -  1.00e+00 1.00e+00f  1
   5 -5.1294159e-01 0.00e+00 3.75e-14  -2.5 9.57e-02    -  1.00e+00 1.00e+00f  1
   6 -5.1300246e-01 0.00e+00 1.07e-14  -3.8 1.47e-02    -  1.00e+00 1.00e+00f  1
   7 -5.1300253e-01 0.00e+00 1.31e-13  -5.7 5.31e-04    -  1.00e+00 1.00e+00f  1
   8 -5.1300253e-01 0.00e+00 3.17e-14  -8.6 4.12e-06    -  1.00e+00 1.00e+00f  1
   9 -5.1300253e-01 0.00e+00 1.70e-09 -12.9 5.23e-09    -  1.00e+00 2.50e-01f  3
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -5.1300253e-01 0.00e+00 1.27e-09 -12.9 3.92e-09    -  1.00e+00 2.50e-01f  3
  11 -5.1300253e-01 0.00e+00 7.69e-14 -12.9 2.94e-09    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 11

                                   (scaled)                 (unscaled)
Objective...............:  -5.1300253318680777e-01   -5.1300253318680777e-01
Dual infeasibility......:   7.6927208547628368e-14    7.6927208547628368e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544302826334689e-13    1.2544302826334689e-13
Overall NLP error.......:   1.2544302826334689e-13    1.2544302826334689e-13


Number of objective function evaluations             = 24
Number of objective gradient evaluations             = 12
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 24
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
   6  2.470567e+00 0.00e+00 3.31e+01 9.57e-01-321.62  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 2.05e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -2.2828780e-01 0.00e+00 6.93e-02  -1.0 3.48e-01    -  7.86e-01 1.00e+00f  1
   2 -4.6654214e-01 0.00e+00 2.59e-02  -1.0 1.15e+00    -  9.01e-01 1.00e+00f  1
   3 -4.6758182e-01 0.00e+00 5.29e-13  -1.7 9.12e-02    -  1.00e+00 1.00e+00f  1
   4 -4.6759668e-01 0.00e+00 3.31e-13  -3.8 9.41e-03    -  1.00e+00 1.00e+00f  1
   5 -4.6759670e-01 0.00e+00 7.94e-14  -5.7 2.72e-04    -  1.00e+00 1.00e+00f  1
   6 -4.6759670e-01 0.00e+00 6.34e-14  -8.6 1.96e-06    -  1.00e+00 1.00e+00h  1
   7 -4.6759670e-01 0.00e+00 9.22e-14 -12.9 2.62e-09    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -4.6759669596995401e-01   -4.6759669596995401e-01
Dual infeasibility......:   9.2157153966689146e-14    9.2157153966689146e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544561873040107e-13    1.2544561873040107e-13
Overall NLP error.......:   1.2544561873040107e-13    1.2544561873040107e-13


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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   7  2.137400e+00 0.00e+00 7.93e+01 1.58e+00-321.62  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 4.83e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -5.7217128e-01 0.00e+00 8.26e-03  -1.0 2.51e-01    -  9.34e-01 1.00e+00f  1
   2 -5.8537565e-01 0.00e+00 6.71e-14  -1.0 1.90e-01    -  1.00e+00 1.00e+00f  1
   3 -5.8559065e-01 0.00e+00 2.78e-14  -2.5 2.02e-02    -  1.00e+00 1.00e+00f  1
   4 -5.8559127e-01 0.00e+00 2.97e-14  -3.8 1.11e-03    -  1.00e+00 1.00e+00f  1
   5 -5.8559127e-01 0.00e+00 2.64e-15  -5.7 3.92e-05    -  1.00e+00 1.00e+00h  1
   6 -5.8559127e-01 0.00e+00 3.66e-14  -8.6 4.79e-07    -  1.00e+00 1.00e+00f  1
   7 -5.8559127e-01 0.00e+00 3.44e-14 -12.9 6.50e-10    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -5.8559126978820908e-01   -5.8559126978820908e-01
Dual infeasibility......:   3.4431416050629859e-14    3.4431416050629859e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544358018430969e-13    1.2544358018430969e-13
Overall NLP error.......:   1.2544358018430969e-13    1.2544358018430969e-13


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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   8  1.452463e+00 0.00e+00 1.07e+01 4.19e-01-321.62  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 6.61e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -2.1712004e-01 0.00e+00 3.61e-02  -1.0 5.21e-01    -  8.67e-01 1.00e+00f  1
   2 -5.4961907e-01 0.00e+00 2.36e-13  -1.0 1.47e+00    -  1.00e+00 1.00e+00f  1
   3 -5.7634912e-01 0.00e+00 1.59e-13  -1.7 4.47e-01    -  1.00e+00 1.00e+00f  1
   4 -5.7762288e-01 0.00e+00 8.88e-14  -2.5 1.12e-01    -  1.00e+00 1.00e+00f  1
   5 -5.7763096e-01 0.00e+00 2.47e-13  -3.8 9.43e-03    -  1.00e+00 1.00e+00f  1
   6 -5.7763096e-01 0.00e+00 2.22e-13  -5.7 2.32e-04    -  1.00e+00 1.00e+00h  1
   7 -5.7763096e-01 0.00e+00 1.66e-13  -8.6 2.19e-06    -  1.00e+00 1.00e+00f  1
   8 -5.7763096e-01 0.00e+00 2.97e-13 -12.9 2.92e-09    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.7763096314093176e-01   -5.7763096314093176e-01
Dual infeasibility......:   2.9738958079868914e-13    2.9738958079868914e-13
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544622924063966e-13    1.2544622924063966e-13
Overall NLP error.......:   2.9738958079868914e-13    2.9738958079868914e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.01 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   9  2.812929e+00 0.00e+00 1.37e+02 2.56e+00-321.62  2 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 7.57e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -2.1588888e+00 0.00e+00 9.96e-05  -1.0 4.49e-02    -  9.94e-01 1.00e+00f  1
   2 -2.1588987e+00 0.00e+00 1.60e-14  -2.5 2.74e-03    -  1.00e+00 1.00e+00f  1
   3 -2.1588987e+00 0.00e+00 1.59e-14  -3.8 7.15e-05    -  1.00e+00 1.00e+00f  1
   4 -2.1588987e+00 0.00e+00 1.28e-14  -5.7 5.23e-06    -  1.00e+00 1.00e+00h  1
   5 -2.1588987e+00 0.00e+00 1.32e-14  -8.6 6.48e-08    -  1.00e+00 1.00e+00h  1
   6 -2.1588987e+00 0.00e+00 1.56e-15 -12.9 8.80e-11    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:  -1.9953198393413367e+00   -2.1588986628216000e+00
Dual infeasibility......:   1.5609106227382106e-15    1.6888760336918993e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544310655199496e-13    1.3572708979062117e-13
Overall NLP error.......:   1.2544310655199496e-13    1.3572708979062117e-13


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 7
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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
  10  6.324530e-01 0.00e+00 2.27e+00 7.42e-02-321.62  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 1.46e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.3518853e-01 0.00e+00 1.70e-02  -1.0 4.16e-01    -  9.31e-01 1.00e+00f  1
   2 -4.3327806e-01 0.00e+00 1.38e-13  -1.0 1.29e+00    -  1.00e+00 1.00e+00f  1
   3 -5.0898726e-01 0.00e+00 3.66e-03  -2.5 5.92e-01    -  9.39e-01 1.00e+00f  1
   4 -5.3288025e-01 0.00e+00 2.62e-13  -2.5 3.02e-01    -  1.00e+00 1.00e+00f  1
   5 -5.4121905e-01 0.00e+00 1.96e-13  -3.8 1.53e-01    -  1.00e+00 1.00e+00f  1
   6 -5.4338290e-01 0.00e+00 7.26e-14  -3.8 5.00e-02    -  1.00e+00 1.00e+00f  1
   7 -5.4378592e-01 0.00e+00 3.83e-14  -5.7 1.01e-02    -  1.00e+00 1.00e+00f  1
   8 -5.4379903e-01 0.00e+00 4.94e-14  -8.6 3.33e-04    -  1.00e+00 1.00e+00f  1
   9 -5.4379905e-01 0.00e+00 1.24e-13 -12.9 3.72e-07    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 9

                                   (scaled)                 (unscaled)
Objective...............:  -5.4379904697466297e-01   -5.4379904697466297e-01
Dual infeasibility......:   1.2387000417867730e-13    1.2387000417867730e-13
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.4059847445800680e-13    1.4059847445800680e-13
Overall NLP error.......:   1.4059847445800680e-13    1.4059847445800680e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  11  2.549824e+00 0.00e+00 1.18e+02 2.82e+00-321.62  3 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 6.86e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -2.3928095e+00 0.00e+00 2.93e-04  -1.0 1.11e-01    -  9.89e-01 1.00e+00f  1
   2 -2.3930210e+00 0.00e+00 4.59e-15  -1.7 1.37e-02    -  1.00e+00 1.00e+00f  1
   3 -2.3930437e+00 0.00e+00 3.23e-15  -3.8 3.20e-03    -  1.00e+00 1.00e+00f  1
   4 -2.3930437e+00 0.00e+00 6.23e-15  -5.7 3.65e-05    -  1.00e+00 1.00e+00h  1
   5 -2.3930437e+00 0.00e+00 4.71e-15  -8.6 3.03e-07    -  1.00e+00 1.00e+00f  1
   6 -2.3930437e+00 0.00e+00 9.89e-15 -12.9 4.10e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:  -2.3930436607225687e+00   -2.3930436607225687e+00
Dual infeasibility......:   9.8895655807007249e-15    9.8895655807007249e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544394486399678e-13    1.2544394486399678e-13
Overall NLP error.......:   1.2544394486399678e-13    1.2544394486399678e-13


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 7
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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  12  1.518688e-01 0.00e+00 9.00e-01 1.32e-01-321.62  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 5.89e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -2.0642440e-02 0.00e+00 1.90e-03  -1.0 1.03e-01    -  9.90e-01 1.00e+00f  1
   2 -1.0089145e-01 0.00e+00 5.13e-14  -1.7 5.23e-01    -  1.00e+00 1.00e+00f  1
   3 -1.2826012e-01 0.00e+00 2.45e-14  -2.5 2.89e-01    -  1.00e+00 1.00e+00f  1
   4 -1.3745387e-01 0.00e+00 4.13e-14  -3.8 1.45e-01    -  1.00e+00 1.00e+00f  1
   5 -1.3991095e-01 0.00e+00 5.97e-14  -3.8 4.97e-02    -  1.00e+00 1.00e+00f  1
   6 -1.4039017e-01 0.00e+00 4.75e-14  -5.7 1.06e-02    -  1.00e+00 1.00e+00f  1
   7 -1.4040853e-01 0.00e+00 4.63e-14  -8.6 4.15e-04    -  1.00e+00 1.00e+00f  1
   8 -1.4040856e-01 0.00e+00 4.98e-14 -12.9 6.20e-07    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -1.4040856114760641e-01   -1.4040856114760641e-01
Dual infeasibility......:   4.9753533821908577e-14    4.9753533821908577e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.8118000665209919e-13    1.8118000665209919e-13
Overall NLP error.......:   1.8118000665209919e-13    1.8118000665209919e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  13  7.792698e-01 1.12e-08 5.61e+01 1.12e+00-321.62  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 1.20e-09 3.16e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -7.6869310e-01 0.00e+00 1.50e-03  -1.0 1.02e-01    -  9.90e-01 1.00e+00f  1
   2 -7.6726787e-01 0.00e+00 1.72e-15  -1.7 9.62e-03    -  1.00e+00 1.00e+00f  1
   3 -7.7075805e-01 0.00e+00 2.43e-15  -3.8 3.27e-02    -  1.00e+00 1.00e+00f  1
   4 -7.7107037e-01 0.00e+00 1.38e-15  -3.8 1.11e-02    -  1.00e+00 1.00e+00f  1
   5 -7.7107934e-01 0.00e+00 4.56e-15  -5.7 2.16e-03    -  1.00e+00 1.00e+00f  1
   6 -7.7107934e-01 0.00e+00 3.11e-15  -8.6 7.23e-05    -  1.00e+00 1.00e+00f  1
   7 -7.7107934e-01 0.00e+00 3.05e-16 -12.9 8.24e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -7.7107934469059847e-01   -7.7107934469059847e-01
Dual infeasibility......:   3.0456599900076652e-16    3.0456599900076652e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.4986522124156253e-13    1.4986522124156253e-13
Overall NLP error.......:   1.4986522124156253e-13    1.4986522124156253e-13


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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  14  7.749105e-03 0.00e+00 1.92e-01 8.18e-02-321.62  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 1.26e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  5.9271850e-03 0.00e+00 5.83e-04  -1.0 9.20e-02    -  9.93e-01 1.00e+00f  1
   2  9.7863485e-03 0.00e+00 6.24e-15  -1.7 4.91e-02    -  1.00e+00 1.00e+00f  1
   3  2.6422715e-04 0.00e+00 3.04e-04  -3.8 1.36e-01    -  9.89e-01 1.00e+00f  1
   4 -2.6713145e-03 0.00e+00 2.17e-15  -3.8 5.81e-02    -  1.00e+00 1.00e+00f  1
   5 -3.4113948e-03 0.00e+00 1.60e-16  -5.7 1.72e-02    -  1.00e+00 1.00e+00f  1
   6 -3.4699131e-03 0.00e+00 4.43e-15  -5.7 1.42e-03    -  1.00e+00 1.00e+00f  1
   7 -3.4721555e-03 0.00e+00 1.92e-15  -8.6 5.46e-05    -  1.00e+00 1.00e+00f  1
   8 -3.4721586e-03 0.00e+00 3.83e-16 -12.9 7.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -3.4721586043100251e-03   -3.4721586043100251e-03
Dual infeasibility......:   3.8310899225925130e-16    3.8310899225925130e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2661544076213433e-13    1.2661544076213433e-13
Overall NLP error.......:   1.2661544076213433e-13    1.2661544076213433e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  15  4.279695e-03 1.00e-08 3.24e-01 7.18e-02-321.62  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 1.96e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  5.7934406e-03 0.00e+00 6.17e-04  -1.0 9.89e-02    -  9.92e-01 1.00e+00f  1
   2  1.2699683e-02 0.00e+00 2.63e-15  -1.7 9.19e-02    -  1.00e+00 1.00e+00f  1
   3  3.5789632e-03 0.00e+00 2.92e-04  -3.8 1.28e-01    -  9.90e-01 1.00e+00f  1
   4  7.5412408e-04 0.00e+00 2.66e-15  -3.8 5.49e-02    -  1.00e+00 1.00e+00f  1
   5  3.3909826e-05 0.00e+00 3.27e-16  -5.7 1.65e-02    -  1.00e+00 1.00e+00f  1
   6 -2.4518159e-05 0.00e+00 2.31e-17  -5.7 1.40e-03    -  1.00e+00 1.00e+00f  1
   7 -2.6782431e-05 0.00e+00 1.90e-17  -8.6 5.44e-05    -  1.00e+00 1.00e+00f  1
   8 -2.6785592e-05 0.00e+00 1.89e-17 -12.9 7.59e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -2.6785591577791143e-05   -2.6785591577791143e-05
Dual infeasibility......:   1.8902172003021944e-17    1.8902172003021944e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2671904047589788e-13    1.2671904047589788e-13
Overall NLP error.......:   1.2671904047589788e-13    1.2671904047589788e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 9
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.01 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  16  4.252907e-03 1.00e-08 5.13e-05 3.30e-04-321.62  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 2.78e-02  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  5.6980801e-03 0.00e+00 5.98e-04  -1.0 9.90e-02    -  9.92e-01 1.00e+00f  1
   2  1.2716585e-02 0.00e+00 3.12e-15  -1.7 9.69e-02    -  1.00e+00 1.00e+00f  1
   3  3.5722840e-03 0.00e+00 2.92e-04  -3.8 1.33e-01    -  9.89e-01 1.00e+00f  1
   4  7.4669521e-04 0.00e+00 5.90e-16  -3.8 5.60e-02    -  1.00e+00 1.00e+00f  1
   5  5.2006145e-05 0.00e+00 1.48e-16  -5.7 1.60e-02    -  1.00e+00 1.00e+00f  1
   6  2.1232430e-06 0.00e+00 2.29e-17  -5.7 1.19e-03    -  1.00e+00 1.00e+00f  1
   7  3.0256440e-09 0.00e+00 2.83e-18  -8.6 5.09e-05    -  1.00e+00 1.00e+00f  1
   8 -6.7041841e-13 0.00e+00 4.31e-18 -12.9 7.27e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -6.7041841137482028e-13   -6.7041841137482028e-13
Dual infeasibility......:   4.3108125487891899e-18    4.3108125487891899e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2650224871288478e-13    1.2650224871288478e-13
Overall NLP error.......:   1.2650224871288478e-13    1.2650224871288478e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 9
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  17  4.252907e-03 1.00e-08 1.31e-12 5.23e-08-321.62  1 

CasADi::SQPMethod: Convergence achieved after 17 iterations.
active LBX
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using exact Hessian

Number of variables:                               2
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         2
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.010000e+02 2.00e-01 0.00e+00 0.00e+00-323.31  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  4.5926398e+01 0.00e+00 8.09e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  4.4187332e+01 0.00e+00 7.18e+01  -1.0 7.18e-03   4.0 9.99e-01 1.00e+00f  1
   2  4.4192491e+01 0.00e+00 9.32e-01  -1.0 2.80e-04   3.5 1.00e+00 1.00e+00f  1
   3  4.4026063e+01 0.00e+00 1.39e+00  -1.7 1.25e-03   3.0 1.00e+00 1.00e+00f  1
   4  4.4005750e+01 0.00e+00 1.39e+00  -1.7 3.75e-03   2.6 1.00e+00 1.00e+00f  1
   5  4.3012621e+01 0.00e+00 7.16e+00  -1.7 5.80e-02   2.1 1.00e+00 1.00e+00f  1
   6  4.1926170e+01 0.00e+00 1.03e+01  -1.7 3.12e-02   2.5 1.00e+00 1.00e+00f  1
   7 -1.9924477e+02 0.00e+00 1.10e+02  -1.7 1.00e+00   2.0 1.00e+00 1.00e+00f  1
   8 -5.1441349e+02 0.00e+00 1.67e+02  -1.7 5.70e-01   2.5 1.00e+00 1.00e+00f  1
   9 -6.8956483e+02 0.00e+00 1.91e+02  -1.7 2.45e-01   2.9 1.00e+00 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -1.8799401e+03 0.00e+00 3.09e+02  -1.7 1.19e+00   2.4 1.00e+00 1.00e+00f  1
  11 -2.5782709e+03 0.00e+00 3.61e+02  -1.7 5.21e-01   2.8 1.00e+00 1.00e+00f  1
  12 -8.0362431e+03 0.00e+00 6.34e+02  -1.7 2.74e+00   2.4 1.00e+00 1.00e+00f  1
  13 -1.1445038e+04 0.00e+00 7.56e+02  -1.7 1.23e+00   2.8 1.00e+00 1.00e+00f  1
  14 -1.5341825e+04 0.00e+00 8.75e+02  -1.7 7.13e+00   2.3 1.00e+00 1.68e-01f  1
  15 -1.5383662e+04 0.00e+00 8.76e+02  -1.7 1.93e+00   2.7 1.00e+00 6.18e-03f  1
  16 -1.5384081e+04 0.00e+00 8.70e+02  -1.7 1.29e-02    -  1.00e+00 9.29e-03f  1
  17 -1.5384080e+04 0.00e+00 2.27e-13  -1.7 1.02e-05    -  1.00e+00 1.00e+00f  1
  18 -1.5384160e+04 0.00e+00 2.98e-13  -3.8 2.19e-05    -  1.00e+00 1.00e+00f  1
  19 -1.5384160e+04 0.00e+00 1.46e-13  -5.7 1.64e-07    -  1.00e+00 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  20 -1.5384160e+04 0.00e+00 2.31e-13  -8.6 2.04e-09    -  1.00e+00 1.00e+00f  1
In iteration 20, 1 Slack too small, adjusting variable bound
  21 -1.5384160e+04 0.00e+00 1.57e-13 -12.9 2.77e-12    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 21

                                   (scaled)                 (unscaled)
Objective...............:  -7.6920801764200005e+03   -1.5384160352840001e+04
Dual infeasibility......:   1.5680377616835713e-13    3.1360755233671426e-13
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544303404367855e-13    2.5088606808735710e-13
Overall NLP error.......:   2.0766421923758402e-14    3.1360755233671426e-13


Number of objective function evaluations             = 22
Number of objective gradient evaluations             = 22
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 22
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.008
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
   1  9.360498e+04 7.20e-02 7.74e+04 9.00e+00-323.31  3F
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0 -4.8882274e+02 0.00e+00 6.94e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -6.3551860e+04 0.00e+00 2.71e+00  -1.0 1.80e+00    -  2.33e-01 1.00e+00f  1
   2 -6.4846392e+04 0.00e+00 1.09e+00  -1.0 2.22e+00    -  8.70e-01 3.11e-01f  1
   3 -6.4787728e+04 0.00e+00 6.83e-15  -1.0 4.54e-02    -  1.00e+00 1.00e+00f  1
   4 -6.4856398e+04 0.00e+00 3.10e-04  -2.5 3.80e-02    -  9.76e-01 1.00e+00f  1
   5 -6.4861641e+04 0.00e+00 6.42e-15  -3.8 2.89e-03    -  1.00e+00 1.00e+00f  1
   6 -6.4861742e+04 0.00e+00 7.42e-15  -5.7 5.64e-05    -  1.00e+00 1.00e+00f  1
   7 -6.4861743e+04 0.00e+00 3.90e-15  -8.6 7.08e-07    -  1.00e+00 1.00e+00f  1
   8 -6.4861743e+04 0.00e+00 8.55e-15 -12.9 9.60e-10    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -9.4103959169102723e+01   -6.4861743319331428e+04
Dual infeasibility......:   8.5509988652455832e-15    5.8938295308573643e-12
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2550476653870350e-13    8.6504946491760035e-11
Overall NLP error.......:   1.2550476653870350e-13    8.6504946491760035e-11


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2  1.648507e+04 0.00e+00 2.04e+04 2.65e+00-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  2.0544378e+01 0.00e+00 7.10e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.1450682e+04 0.00e+00 9.62e-01  -1.0 1.23e+00    -  7.79e-01 1.00e+00f  1
   2 -1.1489837e+04 0.00e+00 1.69e-14  -1.0 4.98e-02    -  1.00e+00 1.00e+00f  1
   3 -1.1505746e+04 0.00e+00 3.46e-15  -2.5 2.26e-02    -  1.00e+00 1.00e+00f  1
   4 -1.1506693e+04 0.00e+00 8.88e-16  -3.8 1.34e-03    -  1.00e+00 1.00e+00f  1
   5 -1.1506722e+04 0.00e+00 6.58e-15  -5.7 4.18e-05    -  1.00e+00 1.00e+00f  1
   6 -1.1506722e+04 0.00e+00 2.16e-14  -8.6 5.19e-07    -  1.00e+00 1.00e+00f  1
   7 -1.1506722e+04 0.00e+00 2.23e-14 -12.9 7.03e-10    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -5.8165583597991713e+01   -1.1506722372641223e+04
Dual infeasibility......:   2.2347484193100300e-14    4.4209355503805489e-12
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544493829859544e-13    2.4816394657559739e-11
Overall NLP error.......:   1.2544493829859544e-13    2.4816394657559739e-11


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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   3  2.735936e+03 0.00e+00 5.90e+03 1.16e+00-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.3710164e+00 0.00e+00 7.30e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.9910333e+03 0.00e+00 6.37e-01  -1.0 7.77e-01    -  8.78e-01 1.00e+00f  1
   2 -2.0040267e+03 0.00e+00 2.01e-14  -1.0 5.02e-02    -  1.00e+00 1.00e+00f  1
   3 -2.0088158e+03 0.00e+00 1.21e-14  -2.5 1.97e-02    -  1.00e+00 1.00e+00f  1
   4 -2.0090837e+03 0.00e+00 1.55e-14  -3.8 1.10e-03    -  1.00e+00 1.00e+00f  1
   5 -2.0090921e+03 0.00e+00 1.20e-15  -5.7 3.47e-05    -  1.00e+00 1.00e+00f  1
   6 -2.0090922e+03 0.00e+00 9.29e-16  -8.6 4.28e-07    -  1.00e+00 1.00e+00f  1
   7 -2.0090922e+03 0.00e+00 1.78e-15 -12.9 5.80e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -3.5714674762099946e+01   -2.0090922440795796e+03
Dual infeasibility......:   1.7763568394002505e-15    9.9927124425167727e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544472004652985e-13    7.0567635232582043e-12
Overall NLP error.......:   1.2544472004652985e-13    7.0567635232582043e-12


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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   4  3.609572e+02 0.00e+00 1.60e+03 7.14e-01-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  3.0422173e+00 0.00e+00 7.54e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -2.8527589e+02 0.00e+00 3.41e-01  -1.0 4.56e-01    -  9.35e-01 1.00e+00f  1
   2 -2.8864233e+02 0.00e+00 1.71e-14  -1.0 5.28e-02    -  1.00e+00 1.00e+00f  1
   3 -2.9004751e+02 0.00e+00 1.47e-14  -2.5 2.28e-02    -  1.00e+00 1.00e+00f  1
   4 -2.9013261e+02 0.00e+00 1.42e-14  -3.8 1.38e-03    -  1.00e+00 1.00e+00f  1
   5 -2.9013489e+02 0.00e+00 1.98e-15  -5.7 3.72e-05    -  1.00e+00 1.00e+00f  1
   6 -2.9013492e+02 0.00e+00 5.11e-15  -8.6 4.52e-07    -  1.00e+00 1.00e+00f  1
   7 -2.9013492e+02 0.00e+00 1.78e-15 -12.9 6.12e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -1.9338938385031209e+01   -2.9013491922149370e+02
Dual infeasibility......:   1.7763568394002505e-15    2.6650022759618394e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544515870167316e-13    1.8820071847795310e-12
Overall NLP error.......:   1.2544515870167316e-13    1.8820071847795310e-12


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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   5  2.736880e+01 0.00e+00 3.61e+02 3.87e-01-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.3814911e-01 0.00e+00 7.83e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -2.3839831e+01 0.00e+00 1.06e-01  -1.0 2.43e-01    -  9.68e-01 1.00e+00f  1
   2 -2.4475412e+01 0.00e+00 6.00e-15  -1.7 7.85e-02    -  1.00e+00 1.00e+00f  1
   3 -2.4634869e+01 0.00e+00 4.88e-15  -2.5 2.12e-02    -  1.00e+00 1.00e+00f  1
   4 -2.4648870e+01 0.00e+00 3.55e-15  -3.8 1.90e-03    -  1.00e+00 1.00e+00f  1
   5 -2.4649418e+01 0.00e+00 3.60e-15  -5.7 7.43e-05    -  1.00e+00 1.00e+00f  1
   6 -2.4649424e+01 0.00e+00 1.48e-14  -8.6 8.41e-07    -  1.00e+00 1.00e+00f  1
   7 -2.4649424e+01 0.00e+00 1.35e-14 -12.9 1.13e-09    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -7.4412190470905610e+00   -2.4649423754391396e+01
Dual infeasibility......:   1.3469274598231276e-14    4.4617670187504424e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544992416168190e-13    4.1555937556046080e-13
Overall NLP error.......:   1.2544992416168190e-13    4.1555937556046080e-13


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
   6  6.754365e-01 0.00e+00 4.53e+01 1.49e-01-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  1.1760693e-01 0.00e+00 3.55e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -4.8228903e-01 0.00e+00 6.38e-03  -1.0 1.55e-01    -  9.82e-01 1.00e+00f  1
   2 -4.8649446e-01 0.00e+00 4.32e-15  -1.7 1.97e-02    -  1.00e+00 1.00e+00f  1
   3 -4.9382385e-01 0.00e+00 5.71e-03  -3.8 5.13e-02    -  9.57e-01 1.00e+00f  1
   4 -4.9558440e-01 0.00e+00 5.30e-15  -3.8 2.66e-02    -  1.00e+00 1.00e+00f  1
   5 -4.9594900e-01 0.00e+00 4.33e-05  -5.7 1.36e-02    -  9.99e-01 1.00e+00f  1
   6 -4.9599323e-01 0.00e+00 2.05e-16  -5.7 5.45e-03    -  1.00e+00 1.00e+00f  1
   7 -4.9599517e-01 0.00e+00 1.30e-14  -5.7 1.28e-03    -  1.00e+00 1.00e+00f  1
   8 -4.9599518e-01 0.00e+00 3.52e-15  -8.6 1.25e-04    -  1.00e+00 1.00e+00f  1
   9 -4.9599518e-01 0.00e+00 4.43e-15  -8.6 7.67e-07    -  1.00e+00 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -4.9599518e-01 0.00e+00 8.08e-15 -12.9 6.15e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 10

                                   (scaled)                 (unscaled)
Objective...............:  -4.9599518101666173e-01   -4.9599518101666173e-01
Dual infeasibility......:   8.0805661740697328e-15    8.0805661740697328e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3302041310326060e-13    1.3302041310326060e-13
Overall NLP error.......:   1.3302041310326060e-13    1.3302041310326060e-13


Number of objective function evaluations             = 11
Number of objective gradient evaluations             = 11
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 11
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   7  1.674741e-01 0.00e+00 1.48e+00 4.46e-02-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 9.29e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -2.7922170e-02 0.00e+00 3.49e-03  -1.0 1.36e-01    -  9.85e-01 1.00e+00f  1
   2 -1.0652249e-01 0.00e+00 2.68e-14  -1.7 5.24e-01    -  1.00e+00 1.00e+00f  1
   3 -1.2492991e-01 0.00e+00 4.96e-03  -2.5 2.00e-01    -  8.84e-01 1.00e+00f  1
   4 -1.3375926e-01 0.00e+00 6.04e-14  -3.8 1.36e-01    -  1.00e+00 1.00e+00f  1
   5 -1.3642248e-01 0.00e+00 2.26e-14  -3.8 5.38e-02    -  1.00e+00 1.00e+00f  1
   6 -1.3699198e-01 0.00e+00 4.92e-14  -5.7 1.29e-02    -  1.00e+00 1.00e+00f  1
   7 -1.3702062e-01 0.00e+00 4.54e-14  -5.7 6.66e-04    -  1.00e+00 1.00e+00f  1
   8 -1.3702253e-01 0.00e+00 3.90e-14  -8.6 4.45e-05    -  1.00e+00 1.00e+00f  1
   9 -1.3702253e-01 0.00e+00 1.36e-14 -12.9 6.77e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 9

                                   (scaled)                 (unscaled)
Objective...............:  -1.3702253382230506e-01   -1.3702253382230506e-01
Dual infeasibility......:   1.3599118047745025e-14    1.3599118047745025e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2633977009437450e-13    1.2633977009437450e-13
Overall NLP error.......:   1.2633977009437450e-13    1.2633977009437450e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   8  6.173766e-01 0.00e+00 5.08e+01 1.06e+00-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0 -1.1757758e-01 0.00e+00 2.57e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -5.9541977e-01 0.00e+00 3.32e-03  -1.0 1.06e-01    -  9.89e-01 1.00e+00f  1
   2 -5.9768170e-01 0.00e+00 2.03e-15  -1.7 1.31e-02    -  1.00e+00 1.00e+00f  1
   3 -6.0110013e-01 0.00e+00 3.91e-03  -3.8 3.47e-02    -  9.75e-01 1.00e+00f  1
   4 -6.0142883e-01 0.00e+00 1.96e-15  -3.8 1.24e-02    -  1.00e+00 1.00e+00f  1
   5 -6.0143763e-01 0.00e+00 1.50e-15  -5.7 2.33e-03    -  1.00e+00 1.00e+00f  1
   6 -6.0143763e-01 0.00e+00 4.04e-15  -8.6 7.13e-05    -  1.00e+00 1.00e+00f  1
   7 -6.0143763e-01 0.00e+00 5.03e-15 -12.9 6.89e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -6.0143763340677747e-01   -6.0143763340677747e-01
Dual infeasibility......:   5.0286525438449945e-15    5.0286525438449945e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.4015021857473264e-13    1.4015021857473264e-13
Overall NLP error.......:   1.4015021857473264e-13    1.4015021857473264e-13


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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   9  1.497320e-02 0.00e+00 2.85e-01 6.75e-02-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 1.86e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  9.2473443e-03 0.00e+00 1.95e-03  -1.0 1.08e-01    -  9.89e-01 1.00e+00f  1
   2  8.4756084e-03 0.00e+00 7.77e-15  -1.7 8.05e-03    -  1.00e+00 1.00e+00f  1
   3 -9.9172754e-04 0.00e+00 3.25e-03  -3.8 1.13e-01    -  9.02e-01 1.00e+00f  1
   4 -4.9107422e-03 0.00e+00 2.97e-15  -3.8 5.83e-02    -  1.00e+00 1.00e+00f  1
   5 -5.7681606e-03 0.00e+00 3.27e-06  -5.7 1.42e-02    -  9.99e-01 1.00e+00f  1
   6 -5.8089943e-03 0.00e+00 4.72e-15  -5.7 6.94e-04    -  1.00e+00 1.00e+00f  1
   7 -5.8109293e-03 0.00e+00 3.26e-15  -8.6 3.29e-05    -  1.00e+00 1.00e+00f  1
   8 -5.8109321e-03 0.00e+00 1.41e-15 -12.9 4.72e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.8109321023651194e-03   -5.8109321023651194e-03
Dual infeasibility......:   1.4139618579284705e-15    1.4139618579284705e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2597678383342290e-13    1.2597678383342290e-13
Overall NLP error.......:   1.2597678383342290e-13    1.2597678383342290e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
  10  9.143914e-03 0.00e+00 4.63e-01 8.64e-02-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  5.9310279e-03 0.00e+00 2.64e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1433578e-02 0.00e+00 2.56e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2170745e-02 0.00e+00 3.56e-15  -1.7 8.06e-03    -  1.00e+00 1.00e+00f  1
   3  4.1255712e-03 0.00e+00 2.57e-03  -3.8 9.70e-02    -  9.18e-01 1.00e+00f  1
   4  6.9591220e-04 0.00e+00 1.02e-15  -3.8 5.08e-02    -  1.00e+00 1.00e+00f  1
   5 -2.0944966e-05 0.00e+00 3.31e-17  -5.7 1.17e-02    -  1.00e+00 1.00e+00f  1
   6 -5.1174659e-05 0.00e+00 1.72e-17  -5.7 5.06e-04    -  1.00e+00 1.00e+00f  1
   7 -5.3069047e-05 0.00e+00 2.80e-17  -8.6 3.17e-05    -  1.00e+00 1.00e+00f  1
   8 -5.3071815e-05 0.00e+00 2.54e-17 -12.9 4.64e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3071815367460541e-05   -5.3071815367460541e-05
Dual infeasibility......:   2.5385329972961257e-17    2.5385329972961257e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2599345201320443e-13    1.2599345201320443e-13
Overall NLP error.......:   1.2599345201320443e-13    1.2599345201320443e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  11  9.090827e-03 0.00e+00 1.61e-04 3.32e-04-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0951800e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168953e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2047078e-02 0.00e+00 2.21e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318228e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9167506e-04 0.00e+00 1.80e-15  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4947554e-05 0.00e+00 1.51e-16  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700983e-06 0.00e+00 1.38e-17  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8539695e-09 0.00e+00 1.26e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.7979222e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.7979221963092171e-10   -8.7979221963092171e-10
Dual infeasibility......:   2.9084241091987115e-18    2.9084241091987115e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592122385654961e-13    1.2592122385654961e-13
Overall NLP error.......:   1.2592122385654961e-13    1.2592122385654961e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  12  9.090827e-03 0.00e+00 6.38e-06 1.51e-07-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 4.65e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.52e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 2.34e-16  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 1.97e-17  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 8.43e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 1.68e-17 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040944286778e-10   -8.6952040944286778e-10
Dual infeasibility......:   1.6786841401459321e-17    1.6786841401459321e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232220881e-13    1.2592119232220881e-13
Overall NLP error.......:   1.2592119232220881e-13    1.2592119232220881e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  13  9.090827e-03 0.00e+00 6.38e-06 3.04e-14-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  14  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  15  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  16  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  17  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  18  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  19  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
  20  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  21  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  22  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  23  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  24  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  25  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  26  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 9
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  27  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  28  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  29  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
  30  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 9
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.01 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  31  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  32  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  33  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  34  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.01 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  35  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  36  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  37  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  38  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  39  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
  40  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  41  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  42  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  43  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  44  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  45  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  46  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  47  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  48  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  49  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  7.0957085e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.1168807e-02 0.00e+00 2.48e-03  -1.0 1.44e-01    -  9.86e-01 1.00e+00f  1
   2  1.2046994e-02 0.00e+00 3.00e-15  -1.7 1.00e-02    -  1.00e+00 1.00e+00f  1
   3  4.1318003e-03 0.00e+00 2.34e-03  -3.8 9.90e-02    -  9.16e-01 1.00e+00f  1
   4  6.9164774e-04 0.00e+00 8.63e-16  -3.8 5.18e-02    -  1.00e+00 1.00e+00f  1
   5  2.4944481e-05 0.00e+00 8.42e-17  -5.7 1.10e-02    -  1.00e+00 1.00e+00f  1
   6  1.8700996e-06 0.00e+00 8.46e-18  -5.7 3.86e-04    -  1.00e+00 1.00e+00f  1
   7  1.8642267e-09 0.00e+00 5.45e-18  -8.6 3.13e-05    -  1.00e+00 1.00e+00f  1
   8 -8.6952041e-10 0.00e+00 2.91e-18 -12.9 4.58e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -8.6952040957607529e-10   -8.6952040957607529e-10
Dual infeasibility......:   2.9090540072351706e-18    2.9090540072351706e-18
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2592119232163333e-13    1.2592119232163333e-13
Overall NLP error.......:   1.2592119232163333e-13    1.2592119232163333e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
  50  9.090827e-03 0.00e+00 6.38e-06 2.63e-17-323.31  1 

CasADi::SQPMethod: Maximum number of iterations reached.
active UBG
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using exact Hessian

Number of variables:                               2
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         2
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.010000e+02 0.00e+00 0.00e+00 0.00e+00      -  0 

CasADi::SQPMethod: Convergence achieved after 0 iterations.
active UBX
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using exact Hessian

Number of variables:                               2
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         2
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.010000e+02 1.00e-01 0.00e+00 0.00e+00      -  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0 -2.0611898e+01 0.00e+00 5.97e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -2.1799009e+01 0.00e+00 6.63e+01  -1.0 6.64e-03   4.0 9.99e-01 1.00e+00f  1
   2 -2.4776269e+01 0.00e+00 6.06e+01  -1.0 1.67e-02   3.5 6.81e-01 1.00e+00f  1
   3 -3.4165723e+01 0.00e+00 5.94e+01  -1.0 5.34e-02   3.0 1.00e+00 1.00e+00f  1
   4 -6.0325892e+01 0.00e+00 5.68e+01  -1.0 1.43e-01   2.6 4.36e-01 1.00e+00f  1
   5 -8.6649491e+02 0.00e+00 2.59e+02  -1.0 1.41e+01   2.1 1.13e-01 1.28e-01f  1
   6 -8.7956386e+02 0.00e+00 2.61e+02  -1.0 1.19e+00   2.5 1.00e+00 1.40e-02f  1
   7 -1.8666994e+03 0.00e+00 1.13e+03  -1.0 1.92e+01   2.0 6.41e-01 5.20e-02f  1
   8 -4.1556852e+03 0.00e+00 4.49e+02  -1.0 1.53e+00   2.5 1.00e+00 1.00e+00f  1
   9 -5.4274635e+03 0.00e+00 5.15e+02  -1.0 6.60e-01   2.9 1.00e+00 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -1.4071931e+04 0.00e+00 8.34e+02  -1.0 3.21e+00   2.4 1.00e+00 1.00e+00f  1
  11 -1.9142652e+04 0.00e+00 9.73e+02  -1.0 1.40e+00   2.8 1.00e+00 1.00e+00f  1
  12 -2.0010709e+04 0.00e+00 9.92e+02  -1.0 7.36e+00   2.4 1.00e+00 2.99e-02f  1
  13 -2.0019487e+04 0.00e+00 9.13e+01  -1.0 6.69e-01    -  1.00e+00 3.29e-03f  1
  14 -2.0019406e+04 0.00e+00 2.47e-13  -1.0 6.37e-05    -  1.00e+00 1.00e+00f  1
  15 -2.0019999e+04 0.00e+00 2.27e-13  -3.8 1.49e-04    -  1.00e+00 1.00e+00f  1
  16 -2.0020000e+04 0.00e+00 7.69e-14  -5.7 2.26e-07    -  1.00e+00 1.00e+00f  1
  17 -2.0020000e+04 0.00e+00 1.14e-13  -8.6 2.78e-09    -  1.00e+00 1.00e+00f  1
In iteration 17, 2 Slacks too small, adjusting variable bounds
  18 -2.0020000e+04 0.00e+00 4.16e-05 -12.9 3.78e-12    -  1.00e+00 1.00e+00f  1
In iteration 18, 2 Slacks too small, adjusting variable bounds
  19 -2.0020000e+04 0.00e+00 3.83e+01 -12.9 2.61e-16    -  1.00e+00 9.41e-01   0
In iteration 19, 2 Slacks too small, adjusting variable bounds
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  20 -2.0020000e+04 0.00e+00 2.27e-13 -12.9 2.14e-16    -  1.00e+00 1.00e+00   0

Number of Iterations....: 20

                                   (scaled)                 (unscaled)
Objective...............:  -1.0010000199099999e+04   -2.0020000398199998e+04
Dual infeasibility......:   2.2737367544323206e-13    4.5474735088646412e-13
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.4057657608763735e-13    2.8115315217527470e-13
Overall NLP error.......:   4.8864519101885488e-14    4.5474735088646412e-13


Number of objective function evaluations             = 21
Number of objective gradient evaluations             = 21
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 21
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   1  1.648652e+05 0.00e+00 1.15e+05 1.10e+01      -  3F
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 6.93e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.0581004e+05 0.00e+00 1.56e+01  -1.0 2.06e+00    -  3.77e-01 7.79e-01f  1
   2 -1.1146751e+05 0.00e+00 1.25e-01  -1.0 5.63e-01    -  9.15e-01 1.00e+00f  1
   3 -1.1157699e+05 0.00e+00 9.14e-15  -1.0 4.11e-02    -  1.00e+00 1.00e+00f  1
   4 -1.1166842e+05 0.00e+00 1.96e-04  -2.5 3.67e-02    -  9.86e-01 1.00e+00f  1
   5 -1.1167497e+05 0.00e+00 1.20e-14  -3.8 2.62e-03    -  1.00e+00 1.00e+00f  1
   6 -1.1167513e+05 0.00e+00 6.80e-15  -5.7 6.15e-05    -  1.00e+00 1.00e+00f  1
   7 -1.1167513e+05 0.00e+00 7.60e-15  -8.6 7.72e-07    -  1.00e+00 1.00e+00f  1
   8 -1.1167513e+05 0.00e+00 1.72e-14 -12.9 1.05e-09    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -1.0743488722032176e+02   -1.1167512734913347e+05
Dual infeasibility......:   1.7193399950548248e-14    1.7871989059796495e-11
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544357530626780e-13    1.3039458233645566e-10
Overall NLP error.......:   1.2544357530626780e-13    1.3039458233645566e-10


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2  3.117246e+04 0.00e+00 3.13e+04 2.63e+00      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  3.1782794e+01 0.00e+00 7.06e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -2.1042587e+04 0.00e+00 9.50e-01  -1.0 1.44e+00    -  7.73e-01 1.00e+00f  1
   2 -2.1096462e+04 0.00e+00 3.07e-15  -1.0 4.63e-02    -  1.00e+00 1.00e+00f  1
   3 -2.1121567e+04 0.00e+00 1.21e-14  -2.5 2.40e-02    -  1.00e+00 1.00e+00f  1
   4 -2.1123008e+04 0.00e+00 1.84e-15  -3.8 1.37e-03    -  1.00e+00 1.00e+00f  1
   5 -2.1123053e+04 0.00e+00 7.89e-15  -5.7 4.33e-05    -  1.00e+00 1.00e+00f  1
   6 -2.1123054e+04 0.00e+00 8.05e-15  -8.6 5.37e-07    -  1.00e+00 1.00e+00f  1
   7 -2.1123054e+04 0.00e+00 4.70e-15 -12.9 7.28e-10    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -6.9436882098729924e+01   -2.1123053568760592e+04
Dual infeasibility......:   4.6983540471712958e-15    1.4292632564102079e-12
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544481822468629e-13    3.8160953303114262e-11
Overall NLP error.......:   1.2544481822468629e-13    3.8160953303114262e-11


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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   3  5.806870e+03 0.00e+00 9.28e+03 1.39e+00      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  1.3720245e+01 0.00e+00 7.25e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.9855972e+03 0.00e+00 7.26e-01  -1.0 9.53e-01    -  8.70e-01 1.00e+00f  1
   2 -4.0048625e+03 0.00e+00 6.69e-15  -1.0 4.17e-02    -  1.00e+00 1.00e+00f  1
   3 -4.0122721e+03 0.00e+00 1.49e-14  -2.5 1.77e-02    -  1.00e+00 1.00e+00f  1
   4 -4.0126600e+03 0.00e+00 6.16e-15  -3.8 9.25e-04    -  1.00e+00 1.00e+00f  1
   5 -4.0126733e+03 0.00e+00 1.03e-14  -5.7 3.18e-05    -  1.00e+00 1.00e+00f  1
   6 -4.0126735e+03 0.00e+00 2.66e-15  -8.6 3.92e-07    -  1.00e+00 1.00e+00f  1
   7 -4.0126735e+03 0.00e+00 7.17e-15 -12.9 5.32e-10    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -4.5101160010431286e+01   -4.0126734656556964e+03
Dual infeasibility......:   7.1738275807070605e-15    6.3825913953508863e-13
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544441293419575e-13    1.1160854112829502e-11
Overall NLP error.......:   1.2544441293419575e-13    1.1160854112829502e-11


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
time spent in eval_grad_f: 0.01 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   4  1.003600e+03 0.00e+00 2.72e+03 9.02e-01      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  5.7074944e+00 0.00e+00 7.51e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -7.1479248e+02 0.00e+00 5.46e-01  -1.0 6.05e-01    -  9.24e-01 1.00e+00f  1
   2 -7.2008093e+02 0.00e+00 7.31e-15  -1.0 3.34e-02    -  1.00e+00 1.00e+00f  1
   3 -7.2233187e+02 0.00e+00 2.00e-14  -2.5 1.50e-02    -  1.00e+00 1.00e+00f  1
   4 -7.2244200e+02 0.00e+00 1.62e-14  -3.8 7.33e-04    -  1.00e+00 1.00e+00f  1
   5 -7.2244584e+02 0.00e+00 1.55e-14  -5.7 2.56e-05    -  1.00e+00 1.00e+00f  1
   6 -7.2244588e+02 0.00e+00 1.67e-14  -8.6 3.15e-07    -  1.00e+00 1.00e+00f  1
   7 -7.2244588e+02 0.00e+00 7.83e-15 -12.9 4.27e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -2.8264517350856316e+01   -7.2244588321911147e+02
Dual infeasibility......:   7.8278851358319418e-15    2.0008207890104047e-13
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544426279800192e-13    3.2063767481643251e-12
Overall NLP error.......:   1.2544426279800192e-13    3.2063767481643251e-12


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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   5  1.456601e+02 0.00e+00 7.65e+02 5.65e-01      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  2.1789942e+00 0.00e+00 7.87e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.1131455e+02 0.00e+00 3.39e-01  -1.0 3.59e-01    -  9.58e-01 1.00e+00f  1
   2 -1.1309403e+02 0.00e+00 1.40e-14  -1.7 4.09e-02    -  1.00e+00 1.00e+00f  1
   3 -1.1326405e+02 0.00e+00 7.24e-15  -3.8 4.02e-03    -  1.00e+00 1.00e+00f  1
   4 -1.1326587e+02 0.00e+00 2.13e-15  -5.7 4.30e-05    -  1.00e+00 1.00e+00f  1
   5 -1.1326588e+02 0.00e+00 4.44e-15  -8.6 3.07e-07    -  1.00e+00 1.00e+00f  1
   6 -1.1326588e+02 0.00e+00 2.43e-14 -12.9 4.16e-10    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:  -1.6157654409451752e+01   -1.1326588224396723e+02
Dual infeasibility......:   2.4262321133971472e-14    1.7007995955886868e-13
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544457547195254e-13    8.7937210151239708e-13
Overall NLP error.......:   1.2544457547195254e-13    8.7937210151239708e-13


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 7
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
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   6  1.389545e+01 0.00e+00 1.89e+02 3.23e-01      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  6.7868203e-01 0.00e+00 8.34e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.1622283e+01 0.00e+00 1.47e-01  -1.0 2.03e-01    -  9.77e-01 1.00e+00f  1
   2 -1.2041781e+01 0.00e+00 1.75e-14  -1.7 5.65e-02    -  1.00e+00 1.00e+00f  1
   3 -1.2116573e+01 0.00e+00 5.86e-15  -2.5 1.08e-02    -  1.00e+00 1.00e+00f  1
   4 -1.2122750e+01 0.00e+00 6.29e-15  -3.8 8.98e-04    -  1.00e+00 1.00e+00f  1
   5 -1.2123014e+01 0.00e+00 6.93e-15  -5.7 3.84e-05    -  1.00e+00 1.00e+00f  1
   6 -1.2123017e+01 0.00e+00 2.19e-14  -8.6 4.55e-07    -  1.00e+00 1.00e+00f  1
   7 -1.2123017e+01 0.00e+00 7.39e-15 -12.9 6.15e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -7.2006692259502616e+00   -1.2123017362151083e+01
Dual infeasibility......:   7.3938524961352675e-15    1.2448259928507250e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544720845250441e-13    2.1120240888476576e-13
Overall NLP error.......:   1.2544720845250441e-13    2.1120240888476576e-13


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
   7  4.677132e-01 0.00e+00 3.10e+01 1.44e-01      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  1.3116760e-01 0.00e+00 2.54e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.6661770e-01 0.00e+00 2.29e-02  -1.0 1.67e-01    -  9.82e-01 1.00e+00f  1
   2 -4.1371362e-01 0.00e+00 4.85e-15  -1.7 6.68e-02    -  1.00e+00 1.00e+00f  1
   3 -4.3924084e-01 0.00e+00 5.44e-16  -2.5 4.98e-02    -  1.00e+00 1.00e+00f  1
   4 -4.4768365e-01 0.00e+00 1.92e-15  -3.8 2.13e-02    -  1.00e+00 1.00e+00f  1
   5 -4.4912562e-01 0.00e+00 7.77e-16  -3.8 4.07e-03    -  1.00e+00 1.00e+00f  1
   6 -4.4932680e-01 0.00e+00 2.63e-15  -5.7 5.81e-04    -  1.00e+00 1.00e+00f  1
   7 -4.4932981e-01 0.00e+00 4.91e-15  -8.6 8.71e-06    -  1.00e+00 1.00e+00f  1
   8 -4.4932981e-01 0.00e+00 2.33e-15 -12.9 8.01e-09    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -4.4932981323040683e-01   -4.4932981323040683e-01
Dual infeasibility......:   2.3314683517128287e-15    2.3314683517128287e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2566790105518967e-13    1.2566790105518967e-13
Overall NLP error.......:   1.2566790105518967e-13    1.2566790105518967e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   8  3.800303e-03 0.00e+00 1.53e+00 3.34e-02      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  1.4744367e-02 0.00e+00 4.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  9.9329501e-03 0.00e+00 3.33e-03  -1.0 1.53e-01    -  9.84e-01 1.00e+00f  1
   2  1.0232792e-02 0.00e+00 1.31e-14  -1.7 2.98e-03    -  1.00e+00 1.00e+00f  1
   3  2.6798979e-03 0.00e+00 3.38e-03  -3.8 8.86e-02    -  9.38e-01 1.00e+00f  1
   4 -8.9707665e-05 0.00e+00 2.47e-15  -3.8 4.86e-02    -  1.00e+00 1.00e+00f  1
   5 -9.8915981e-04 0.00e+00 5.09e-05  -5.7 2.11e-02    -  9.96e-01 1.00e+00f  1
   6 -1.1612392e-03 0.00e+00 6.92e-17  -5.7 4.61e-03    -  1.00e+00 1.00e+00f  1
   7 -1.1719421e-03 0.00e+00 6.07e-17  -8.6 2.95e-04    -  1.00e+00 1.00e+00f  1
   8 -1.1719783e-03 0.00e+00 9.23e-17  -8.6 9.99e-07    -  1.00e+00 1.00e+00f  1
   9 -1.1719808e-03 0.00e+00 1.04e-16 -12.9 6.91e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 9

                                   (scaled)                 (unscaled)
Objective...............:  -1.1719807830576634e-03   -1.1719807830576634e-03
Dual infeasibility......:   1.0436642137415824e-16    1.0436642137415824e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2753304925637501e-13    1.2753304925637501e-13
Overall NLP error.......:   1.2753304925637501e-13    1.2753304925637501e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   9  2.626120e-03 0.00e+00 4.33e-03 1.80e-03      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.6028069e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9507831e-03 0.00e+00 2.65e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0234309e-02 0.00e+00 5.87e-15  -1.7 1.65e-02    -  1.00e+00 1.00e+00f  1
   3  3.6704313e-03 0.00e+00 2.50e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4534464e-04 0.00e+00 1.09e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1699192e-04 0.00e+00 3.29e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3845751e-06 0.00e+00 1.23e-16  -5.7 3.15e-03    -  1.00e+00 1.00e+00f  1
   7 -3.3959572e-09 0.00e+00 2.58e-18  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -9.9250320e-09 0.00e+00 1.08e-19 -12.9 1.85e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -9.9250319817156339e-09   -9.9250319817156339e-09
Dual infeasibility......:   1.0799005748062873e-19    1.0799005748062873e-19
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3430418396161885e-13    1.3430418396161885e-13
Overall NLP error.......:   1.3430418396161885e-13    1.3430418396161885e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
  10  2.626110e-03 0.00e+00 5.83e-06 5.09e-06      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854119e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 2.53e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 3.61e-16  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796805e-06 0.00e+00 6.96e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573217e-09 0.00e+00 7.63e-18  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922255e-10 0.00e+00 7.14e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922255311747986e-10   -5.3922255311747986e-10
Dual infeasibility......:   7.1375088611727953e-21    7.1375088611727953e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224212941985e-13    1.3420224212941985e-13
Overall NLP error.......:   1.3420224212941985e-13    1.3420224212941985e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  11  2.626110e-03 0.00e+00 5.79e-06 4.09e-11      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  12  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  13  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  14  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  15  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  16  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  17  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  18  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 9
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  19  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
  20  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  21  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  22  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  23  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  24  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  25  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  26  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  27  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  28  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  29  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
  30  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  31  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  32  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  33  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  34  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  35  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  36  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  37  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  38  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  39  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
  40  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 9
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  41  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  42  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  43  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  44  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 9
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.01 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  45  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  46  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  47  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  48  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 9
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
  49  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  8.5854118e-03 0.00e+00 2.90e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  8.9449974e-03 0.00e+00 2.64e-03  -1.0 1.52e-01    -  9.84e-01 1.00e+00f  1
   2  1.0230761e-02 0.00e+00 3.36e-15  -1.7 1.66e-02    -  1.00e+00 1.00e+00f  1
   3  3.6699343e-03 0.00e+00 2.49e-03  -3.8 9.68e-02    -  9.31e-01 1.00e+00f  1
   4  9.4481404e-04 0.00e+00 1.01e-15  -3.8 5.61e-02    -  1.00e+00 1.00e+00f  1
   5  1.1676657e-04 0.00e+00 3.28e-05  -5.7 2.13e-02    -  9.96e-01 1.00e+00f  1
   6  4.3796804e-06 0.00e+00 9.51e-17  -5.7 3.14e-03    -  1.00e+00 1.00e+00f  1
   7  5.9573216e-09 0.00e+00 5.94e-19  -8.6 1.24e-04    -  1.00e+00 1.00e+00f  1
   8 -5.3922240e-10 0.00e+00 3.45e-21 -12.9 1.84e-07    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -5.3922239729942918e-10   -5.3922239729942918e-10
Dual infeasibility......:   3.4509716661770892e-21    3.4509716661770892e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.3420224131566550e-13    1.3420224131566550e-13
Overall NLP error.......:   1.3420224131566550e-13    1.3420224131566550e-13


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
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
  50  2.626110e-03 0.00e+00 5.79e-06 1.39e-17      -  1 

CasADi::SQPMethod: Maximum number of iterations reached.

CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
F.CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "Indefinite Hessian detected..." issued  on line 336 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "Indefinite Hessian detected..." issued  on line 336 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
FCasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "Indefinite Hessian detected..." issued  on line 336 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.
======================================================================
FAIL: testIPOPT (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 75, in testIPOPT
    self.assertAlmostEqual(solver.output(NLP_COST)[0],0,10,str(Solver))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.SQPMethod'> 1.0000000000000000e+00 <-> 0.0000000000000000e+00

======================================================================
FAIL: testIPOPT_par (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 101, in testIPOPT_par
    self.assertAlmostEqual(solver.output(NLP_COST)[0],0,10,str(Solver))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.SQPMethod'> 1.0000000000000000e+00 <-> 0.0000000000000000e+00

======================================================================
FAIL: testIPOPTc (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 633, in testIPOPTc
    self.assertAlmostEqual(solver.output(NLP_COST)[0],0,9,str(Solver) )
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.SQPMethod'> 1.0000000000000000e+00 <-> 0.0000000000000000e+00

======================================================================
FAIL: testIPOPTc2 (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 654, in testIPOPTc2
    self.assertAlmostEqual(solver.output(NLP_COST)[0],0,10,str(Solver))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.SQPMethod'> 1.0000000000000000e+00 <-> 0.0000000000000000e+00

======================================================================
FAIL: testIPOPTcmx (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 675, in testIPOPTcmx
    self.assertAlmostEqual(solver.output(NLP_COST)[0],0,9,str(Solver))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.SQPMethod'> 1.0000000000000000e+00 <-> 0.0000000000000000e+00

======================================================================
FAIL: testIPOPTinf (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 124, in testIPOPTinf
    self.assertAlmostEqual(solver.output(NLP_COST)[0],0,10,str(Solver))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.SQPMethod'> 1.0000000000000000e+00 <-> 0.0000000000000000e+00

======================================================================
FAIL: testIPOPTmx (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 612, in testIPOPTmx
    self.assertAlmostEqual(solver.output(NLP_COST)[0],0,10,str(Solver))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.SQPMethod'> 1.0000000000000000e+00 <-> 0.0000000000000000e+00

======================================================================
FAIL: testIPOPTnorm (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 570, in testIPOPTnorm
    self.assertAlmostEqual(solver.output(NLP_COST)[0],0,10,str(Solver))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.SQPMethod'> 3.5185185185185182e+00 <-> 0.0000000000000000e+00

======================================================================
FAIL: testIPOPTrb (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 146, in testIPOPTrb
    self.assertAlmostEqual(solver.output(NLP_COST)[0],0,10,str(Solver))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.SQPMethod'> 1.0000000000000000e+00 <-> 0.0000000000000000e+00

======================================================================
FAIL: testIPOPTrb2 (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 174, in testIPOPTrb2
    self.assertAlmostEqual(solver.output(NLP_COST)[0],0,digits,str(Solver))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.SQPMethod'> 1.0000000000000000e+00 <-> 0.0000000000000000e+00

======================================================================
FAIL: testIPOPTrbf (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 201, in testIPOPTrbf
    self.assertAlmostEqual(solver.output(NLP_COST)[0],0,10,str(Solver))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.SQPMethod'> 1.0100000000000000e+02 <-> 0.0000000000000000e+00

======================================================================
FAIL: testIPOPTrhb (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 424, in testIPOPTrhb
    self.assertAlmostEqual(solver.output(NLP_COST)[0],0,10,str(Solver))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.SQPMethod'> 1.0000000000000000e+00 <-> 0.0000000000000000e+00

======================================================================
FAIL: testIPOPTrhb2 (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 246, in testIPOPTrhb2
    self.assertAlmostEqual(solver.output(NLP_COST)[0],c_r,digits,str(Solver))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.SQPMethod'> 6.5000000000000000e+00 <-> 4.5674807513625799e-02

======================================================================
FAIL: testIPOPTrhb2_gen (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 310, in testIPOPTrhb2_gen
    self.assertAlmostEqual(solver.output(NLP_COST)[0],c_r,digits,str(Solver) + str(solver.output(NLP_COST)[0]) + ":" + str(c_r))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.SQPMethod'>6.5:0.0456748075136 6.5000000000000000e+00 <-> 4.5674807513625799e-02

======================================================================
FAIL: testIPOPTrhb2_gen_par (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 395, in testIPOPTrhb2_gen_par
    self.assertAlmostEqual(solver.output(NLP_COST)[0],c_r,digits,str(Solver))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.SQPMethod'> 6.5000000000000000e+00 <-> 4.5674807513625799e-02

======================================================================
FAIL: testIPOPTrhb2_par (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 352, in testIPOPTrhb2_par
    self.assertAlmostEqual(solver.output(NLP_COST)[0],c_r,digits,str(Solver))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.SQPMethod'> 6.5000000000000000e+00 <-> 4.5674807513625799e-02

======================================================================
FAIL: testIPOPTrhb_gen (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 452, in testIPOPTrhb_gen
    self.assertAlmostEqual(solver.output(NLP_COST)[0],0,10,str(Solver))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.SQPMethod'> 1.0000000000000000e+00 <-> 0.0000000000000000e+00

======================================================================
FAIL: testIPOPTrhb_gen_par (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 542, in testIPOPTrhb_gen_par
    self.assertAlmostEqual(solver.output(NLP_COST)[0],0,10,str(Solver))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.SQPMethod'> 1.0000000000000000e+00 <-> 0.0000000000000000e+00

======================================================================
FAIL: testIPOPTrhb_par (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 511, in testIPOPTrhb_par
    self.assertAlmostEqual(solver.output(NLP_COST)[0],0,10,str(Solver))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.SQPMethod'> 1.0000000000000000e+00 <-> 0.0000000000000000e+00

======================================================================
FAIL: test_QP (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 881, in test_QP
    self.checkarray(solver.output(NLP_X_OPT),x0,str(Solver),digits=2)
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 133, in checkarray
    self.assertAlmostEqual(zt[i,j],zr[i,j],digits,"In %s: %s evaluation error.\n %s <->\n %s\n [digits=%d] at elem(%d,%d): " % (name,failmessage,str(zt),str(zr), digits, i,j, ))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: In <class 'casadi.casadi.SQPMethod'>:  evaluation error.
 [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30,31,32,33,34,35,36,37,38,39,40,41,42,43,44,45,46,47,48,49] <->
 [0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]
 [digits=2] at elem(1,0):  1.0000000000000000e+00 <-> 0.0000000000000000e+00

======================================================================
FAIL: test_QP2_unconvex (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 1021, in test_QP2_unconvex
    self.assertAlmostEqual(solver.output()[0],2.0/3,6,str(qpsolver))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.NLPQPSolver'> 0.0000000000000000e+00 <-> 6.6666666666666663e-01

======================================================================
FAIL: testactiveUBG (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 826, in testactiveUBG
    self.assertAlmostEqual(solver.output(NLP_COST)[0],4.64801220074552e-3,6,str(Solver))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 87, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: <class 'casadi.casadi.SQPMethod'> 1.0100000000000000e+02 <-> 4.6480122007455200e-03

----------------------------------------------------------------------
Ran 32 tests in 1.022s

FAILED (failures=22)

==============================
15. vectortools.py
16. fx.py
17. ad.py
18. sx.py
19. mx_jacobian_sparsity.py
Ran 19 tests, 1 fails.
make: *** [unittests_py] Error 1

```
