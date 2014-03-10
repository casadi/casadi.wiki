The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [af7ea914d3ed605558230d1389fc80e92d088a12](https://github.com/casadi/casadi/commit/af7ea914d3ed605558230d1389fc80e92d088a12), changelist 32bcede, af7ea91. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -passoptions="--ignore_memory_light"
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
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="--ignore_memory_heavy"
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
python internal/test_oct.py octave
Running test in octave
01. concat.m
02. test.m
Ran 2 tests, 0 fails.
python internal/test_py.py '../documentation/examples'
Running test in ../documentation/examples
01. expand.py
02. customfunction.py
03. parallelizer.py
04. ssym.py
05. jacSparsity.py
06. generateCode.py
07. SXFunction_constr_py.py
08. symbolicsubstitution.py
09. countNodes.py
10. tolerance.py
11. simulator.py
12. controlsimulator.py
13. monodromy.py
14. idas.py
15. jacobian.py
16. dulmageMendelsohn.py
17. coloring.py
18. stronglyConnectedComponents.py
19. createParent.py
20. matrix_expand.py
21. veccat.py
22. limitPrinting.py
23. assertion.py
24. printme.py
25. dotdraw.py
26. callback.py
27. KinsolSolver.py
28. NewtonImplicitSolver.py
29. NLPImplicitSolver.py
30. exacthessian.py
31. ipopt.py
32. LinearSolver.py
Ran 32 tests, 0 fails.
python internal/test_oct.py '../documentation/examples'
Running test in ../documentation/examples
01. SXFunction_constr_oct.m
Ran 1 tests, 0 fails.
python internal/test_cpp.py '../documentation/examples' -memcheck
Running test in ../documentation/examples
01. customfunction_c.run
02. SXaddition.run
03. limitPrinting_c.run
04. range.run
05. all.run
Ran 5 tests, 0 fails.
python internal/test_py.py '../documentation/tutorials/python/src' -memcheck
Running test in ../documentation/tutorials/python/src
01. withnumpy.py
02. matrix.py
03. mx.py
04. sxfunction.py
05. sx_advanced.py
06. sx.py
07. sundials.py
08. modelica_ms.py
In ../documentation/tutorials/python/src/modelica, modelica_ms.py failed:
==============================
returncode:  1
Warning: Skipped TiXmlNode::DECLARATION
Dimensions: #x = 2, #z = 2, #q = 0, #y = 22, #pi = 22, #pd = 0, #pf = 0, #ci =  0, #cd =  0, #u = 1, 

Variables
{
  t = SX(t)
  x = [cstr.c,cstr.T]
  z =  [cstr.Tc,q]
  q =  []
  y =  [cstr.F0,cstr.c0,cstr.F,cstr.T0,cstr.r,cstr.k0,cstr.EdivR,cstr.U,cstr.rho,cstr.Cp,cstr.dH,cstr.V,cstr.c_init,cstr.T_init,c_ref,T_ref,Tc_ref,q_c,q_T,q_Tc,startTime,finalTime]
  pi =  [T_ref,Tc_ref,c_ref,cstr.Cp,cstr.EdivR,cstr.F,cstr.F0,cstr.T0,cstr.T_init,cstr.U,cstr.V,cstr.c0,cstr.c_init,cstr.dH,cstr.k0,cstr.r,cstr.rho,finalTime,q_T,q_Tc,q_c,startTime]
  pd =  []
  pf =  []
  ci =  []
  cd =  []
  u =  [u]
}
Differential equations
0 == (der_cstr.c-(((0.00166667*(1000-cstr.c))/100)-((1.2e+09*cstr.c)*exp((-8750/cstr.T)))))
0 == (der_cstr.T-((((0.00166667*(350-cstr.T))/100)-((-2.51046e+08*cstr.c)*exp((-8750/cstr.T))))+(0.034986*(cstr.Tc-cstr.T))))

Algebraic equations
0 == (u-cstr.Tc)
0 == (q-(2*u))

Quadrature equations

Initial equations
0 == (cstr.c-1000)
0 == (cstr.T-350)

Dependent equations
cstr.F0 == 0.00166667
cstr.c0 == 1000
cstr.F == 0.00166667
cstr.T0 == 350
cstr.r == 0.219
cstr.k0 == 1.2e+09
cstr.EdivR == 8750
cstr.U == 915.6
cstr.rho == 1000
cstr.Cp == 239
cstr.dH == -50000
cstr.V == 100
cstr.c_init == 1000
cstr.T_init == 350
c_ref == 500
T_ref == 320
Tc_ref == 300
q_c == 1
q_T == 1
q_Tc == 1
startTime == 0
finalTime == 150

Mayer objective terms

Lagrange objective terms
(0.0001*((sq((500-cstr.c))+sq((320-cstr.T)))+sq((300-cstr.Tc))))

Path constraint functions

Point constraint functions

Time horizon
t0 = 0
tf = 150
tp = []

(5*sin((((0.00166667*(1000-cstr.c))/100)-((1.2e+09*cstr.c)*exp((-8750/cstr.T))))))

[[(-1.66667e-05-(1.2e+09*exp((-8750/cstr.T)))),(-((1.2e+09*cstr.c)*(exp((-8750/cstr.T))*((-(-8750/cstr.T))/cstr.T))))],
 [(-(-2.51046e+08*exp((-8750/cstr.T)))),((-1.66667e-05-((-2.51046e+08*cstr.c)*(exp((-8750/cstr.T))*((-(-8750/cstr.T))/cstr.T))))+-0.034986)]]

[[0.0002,00],
 [00,0.0002]]
f =  [(((0.00166667*(1000-cstr.c))/100)-((1.2e+09*cstr.c)*exp((-8750/cstr.T)))),((((0.00166667*(350-cstr.T))/100)-((-2.51046e+08*cstr.c)*exp((-8750/cstr.T))))+(0.034986*(u-cstr.T)))] 
I =  [(cstr.c-1000),(cstr.T-350)] 
L =  (0.0001*((sq((500-cstr.c))+sq((320-cstr.T)))+sq((300-u))))
lbx =  (-inf, -inf) ubx =  (inf, 350.0) lbu =  (230.0,) ubu =  (370.0,)

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
 Ipopt is released as open source code under the Eclipse Public License (EPL).
         For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:      154
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:      120

Total number of variables............................:       60
                     variables with only lower bounds:        0
                variables with lower and upper bounds:       20
                     variables with only upper bounds:       20
Total number of equality constraints.................:       40
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  6.4299292e+02 7.00e+02 7.22e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  7.2443363e+01 4.19e+02 3.71e+00  -1.0 7.00e+02    -  7.03e-01 4.02e-01f  2
   2  8.3885672e+01 3.74e+02 7.03e+01  -1.0 4.19e+02   0.0 1.32e-01 1.07e-01h  1
   3  8.4220470e+01 3.72e+02 6.98e+01  -1.0 3.74e+02  -0.5 1.02e-01 5.59e-03h  1
   4  8.2214398e+01 3.66e+02 7.07e+01  -1.0 9.62e+02  -1.0 2.67e-02 1.58e-02f  1
   5  8.2660164e+01 3.59e+02 6.96e+01  -1.0 3.80e+02  -1.4 1.02e-01 2.02e-02h  1
   6  7.4789882e+01 3.51e+02 6.81e+01  -1.0 2.98e+03  -1.9 4.88e-02 2.08e-02f  1
   7  8.4709305e+01 2.96e+02 1.17e+02  -1.0 3.51e+02    -  1.63e-03 1.57e-01h  1
   8  8.4653538e+01 2.96e+02 1.17e+02  -1.0 5.78e+02    -  1.14e-02 1.04e-03h  1
   9  8.4708494e+01 2.96e+02 1.16e+02  -1.0 2.96e+02    -  4.34e-06 5.57e-04f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10  1.2723578e+02 2.02e+02 1.85e+02  -1.0 2.96e+02    -  7.03e-04 3.18e-01h  1
  11  1.2711203e+02 2.01e+02 1.85e+02  -1.0 3.21e+02    -  2.70e-01 2.57e-03h  1
  12  1.2711319e+02 2.01e+02 1.85e+02  -1.0 2.43e+02    -  1.49e-05 3.54e-05h  1
  13  1.2791078e+02 2.00e+02 3.45e+02  -1.0 2.01e+02    -  1.38e-05 5.47e-03h  1
  14  1.3834320e+02 1.86e+02 3.06e+02  -1.0 2.00e+02    -  7.52e-03 6.90e-02h  1
  15  3.5902238e+02 4.49e+01 2.22e+02  -1.0 1.86e+02    -  7.13e-01 9.90e-01h  1
  16  3.2202537e+02 5.50e+00 4.25e+01  -1.0 3.52e+01  -2.4 5.95e-01 9.90e-01f  1
  17  2.9704740e+02 6.65e+00 1.56e+01  -1.0 5.20e+01    -  7.41e-01 8.53e-01f  1
  18  2.9687949e+02 4.97e-01 4.08e-02  -1.0 8.87e+00    -  1.00e+00 1.00e+00h  1
  19  2.9674415e+02 3.07e-02 8.02e-04  -1.7 3.12e+00    -  1.00e+00 1.00e+00h  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  20  2.9666358e+02 1.07e-03 4.21e-05  -2.5 7.38e-01    -  1.00e+00 1.00e+00h  1
  21  2.9665137e+02 1.68e-05 7.52e-07  -3.8 9.47e-02    -  1.00e+00 1.00e+00h  1
  22  2.9665075e+02 3.35e-08 1.63e-09  -5.7 4.07e-03    -  1.00e+00 1.00e+00h  1
  23  2.9665075e+02 4.21e-12 2.39e-13  -8.6 4.48e-05    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 23

                                   (scaled)                 (unscaled)
Objective...............:   2.9665074612381818e+02    2.9665074612381818e+02
Dual infeasibility......:   2.3891999489933369e-13    2.3891999489933369e-13
Constraint violation....:   4.2064129956997931e-12    4.2064129956997931e-12
Complementarity.........:   2.5116877029597256e-09    2.5116877029597256e-09
Overall NLP error.......:   2.5116877029597256e-09    2.5116877029597256e-09


Number of objective function evaluations             = 25
Number of objective gradient evaluations             = 24
Number of equality constraint evaluations            = 27
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 24
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 23
Total CPU secs in IPOPT (w/o function evaluations)   =      0.016
Total CPU secs in NLP function evaluations           =      0.720

EXIT: Optimal Solution Found.
time spent in eval_f: 0.03 s. (25 calls, 1.2 ms. average)
time spent in eval_grad_f: 0.1 s. (25 calls, 4 ms. average)
time spent in eval_g: 0.05 s. (27 calls, 1.85185 ms. average)
time spent in eval_jac_g: 0.17 s. (26 calls, 6.53846 ms. average)
time spent in eval_h: 0.39 s. (24 calls, 16.25 ms. average)
time spent in main loop: 0.74 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.

Traceback (most recent call last):
  File "modelica_ms.py", line 200, in <module>
    clf()
NameError: name 'clf' is not defined

==============================
09. structure.py
10. ipopt.py
stdout_trigger 'deprecated' was raised.
Ran 10 tests, 1 fails.
make: *** [tutorials] Error 1

```
