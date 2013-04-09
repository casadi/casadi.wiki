The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was ba7bd9ee93c662db170bf49adc39dd2fc40f4c19, changelist . 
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
07. sdp.py
08. implicitfunction.py
09. integration.py
10. simulator.py
11. typemaps_futurediv.py
12. matrix.py
13. ocp.py
14. mx.py
15. nlp.py
16. vectortools.py
17. fx.py
18. ad.py
19. sx.py
20. mx_jacobian_sparsity.py
Ran 20 tests, 0 fails.
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="memcheck-memcheck"
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. symbolic.py
07. sdp.py
08. implicitfunction.py
09. integration.py
10. simulator.py
11. typemaps_futurediv.py
12. matrix.py
13. ocp.py
14. mx.py
15. nlp.py
16. vectortools.py
17. fx.py
18. ad.py
19. sx.py
20. mx_jacobian_sparsity.py
Ran 20 tests, 0 fails.
python internal/test_oct.py octave
Running test in octave
01. concat.m
02. test.m
Ran 2 tests, 0 fails.
python internal/test_py.py '../documentation/examples'
Running test in ../documentation/examples
01. expand.py
02. pyfunction.py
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
20. veccat.py
21. limitPrinting.py
22. printme.py
23. dotdraw.py
24. callback.py
25. KinsolSolver.py
26. exacthessian.py
27. ipopt.py
28. LinearSolver.py
29. minmax.py
30. minmax.py
Ran 30 tests, 0 fails.
python internal/test_oct.py '../documentation/examples'
Running test in ../documentation/examples
01. SXFunction_constr_oct.m
Ran 1 tests, 0 fails.
python internal/test_cpp.py '../documentation/examples' -memcheck
Running test in ../documentation/examples
01. SXaddition.run
02. limitPrinting_c.run
03. range.run
04. all.run
Ran 4 tests, 0 fails.
python internal/test_py.py '../documentation/tutorials/python/src' -memcheck
Running test in ../documentation/tutorials/python/src
01. withnumpy.py
02. matrix.py
03. mx.py
04. sxfunction.py
05. sx_advanced.py
06. sx.py
07. sundials.py
08. structure.py
09. ipopt.py
Ran 9 tests, 0 fails.
python internal/test_py.py '../examples/python' -skipfiles="c_code_generation.py parametric_sensitivities.py reduced_hessian.py"
Running test in ../examples/python
01. accessing_sx_algorithm.py
02. vdp_multiple_shooting.py
03. vdp_collocation.py
04. dae_collocation.py
05. mhe_spring_damper.py
06. vdp_collocation2.py
07. sensitivity_analysis.py
08. lqr_control.py
09. simple_nlp.py
10. ipopt_nl.py
11. rosenbrock.py
12. biegler_10_1.py
13. vdp_indirect_single_shooting.py
14. vdp_single_shooting.py
15. rocket.py
16. vdp_indirect_muliple_shooting.py
17. dae_acado.py
18. dae_single_shooting_in_30_lines.py
19. thermodynamics_example.py
Ran 19 tests, 0 fails.
python internal/test_cppcmake.py '../examples/cplusplus' -skipfiles="test_liftopt.cpp casadi_error_handling.cpp parametric_sensitivities.cpp reduced_hessian.cpp test_opencl.cpp nlp_codegen.cpp codegen_usage.cpp"
Running test in ../examples/cplusplus
01. parametric_nlp.cpp
In ../examples/cplusplus, parametric_nlp.cpp failed:
==============================
returncode:  -6

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
 Ipopt is released as open source code under the Eclipse Public License (EPL).
         For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        6
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        0

Total number of variables............................:        3
                     variables with only lower bounds:        3
                variables with lower and upper bounds:        0
                     variables with only upper bounds:        0
Total number of equality constraints.................:        2
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  4.5100000e-02 3.63e+00 4.11e-01   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  5.8528190e-01 8.88e-16 9.03e-02  -1.0 3.89e-01    -  3.33e-01 1.00e+00h  1
   2  5.5929965e-01 8.88e-16 2.83e-09  -3.2 7.61e-02    -  1.00e+00 1.00e+00f  1
   3  5.5212238e-01 0.00e+00 3.94e-10  -4.1 4.67e-02    -  1.00e+00 1.00e+00f  1
   4  5.5108921e-01 0.00e+00 9.10e-11  -4.7 2.01e-02    -  1.00e+00 1.00e+00f  1
   5  5.5102112e-01 0.00e+00 1.70e-11  -5.5 6.02e-03    -  1.00e+00 1.00e+00f  1
   6  5.5102041e-01 8.88e-16 1.03e-06 -10.4 6.71e-04    -  9.99e-01 1.00e+00f  1
   7  5.5102041e-01 8.88e-16 2.13e-16 -11.0 8.26e-06    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:   5.5102040816326536e-01    5.5102040816326536e-01
Dual infeasibility......:   2.1323374608061069e-16    2.1323374608061069e-16
Constraint violation....:   8.8817841970012523e-16    8.8817841970012523e-16
Complementarity.........:   2.3167546862298841e-10    2.3167546862298841e-10
Overall NLP error.......:   2.3167546862298841e-10    2.3167546862298841e-10


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 8
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 8
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 0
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
-----
Optimal solution for p = [5,1]:
                   Objective: 0.55102
             Primal solution: [0.632653,0.387755,0.0204082]
           Dual solution (x): [-1.58016e-11,-2.63145e-11,-1.13521e-08]
           Dual solution (g): [-0.163265,-0.285714]
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        6
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        0

Total number of variables............................:        3
                     variables with only lower bounds:        3
                variables with lower and upper bounds:        0
                     variables with only upper bounds:        0
Total number of equality constraints.................:        2
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  4.5100000e-02 3.13e+00 4.11e-01   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  5.0035920e-01 0.00e+00 1.42e-01  -1.7 3.51e-01    -  3.08e-01 1.00e+00h  1
   2  5.0018529e-01 0.00e+00 4.18e-10  -4.1 4.61e-04    -  1.00e+00 1.00e+00f  1
   3  5.0000069e-01 1.11e-16 7.84e-07  -9.9 4.91e-04    -  9.99e-01 1.00e+00f  1
   4  4.9999999e-01 8.88e-16 4.72e-17 -11.0 1.87e-06    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 4

                                   (scaled)                 (unscaled)
Objective...............:   4.9999999002239143e-01    4.9999999002239143e-01
Dual infeasibility......:   4.7243944229933345e-17    4.7243944229933345e-17
Constraint violation....:   8.8817841970012523e-16    8.8817841970012523e-16
Complementarity.........:   2.2390289229738654e-11    2.2390289229738654e-11
Overall NLP error.......:   2.2390289229738654e-11    2.2390289229738654e-11


Number of objective function evaluations             = 5
Number of objective gradient evaluations             = 5
Number of equality constraint evaluations            = 5
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 5
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 0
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
-----
Optimal solution for p = [4.5,1]:
                   Objective: 0.5

terminate called after throwing an instance of 'CasADi::CasadiException'
  what():   on line 268 of file "/home/casadibot/slaves/trunktesterbot/full/source/./symbolic/fx/io_interface.hpp"
FXInternal::schemeEntry: could not find entry 'x_opt' in NLPOutput. Available names are: x, f, g, lam_x, lam_g, lam_p.


==============================
02. rocket_single_shooting.cpp
03. rocket_mx_and_sx.cpp
04. cstr.cpp
05. multiple_shooting_from_scratch.cpp
06. sensitivity_analysis.cpp
07. test_csparse_casadi.cpp
08. vdp_multiple_shooting.cpp
09. ipopt_nl.cpp
10. propagating_sparsity.cpp
11. rocket_ipopt.cpp
12. det_minor_mx.cpp
Ran 12 tests, 1 fails.
make: *** [examples_code_cpp] Error 1

```
