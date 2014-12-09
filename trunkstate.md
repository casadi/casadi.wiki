The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [ffcb8f663b7af7af3c27512215c9e194d8699bcd](https://github.com/casadi/casadi/commit/ffcb8f663b7af7af3c27512215c9e194d8699bcd), changelist 011215d, 9d3ae1f, 7601826, a5dc96d, 75c23f4, 16ca2ce, c01a939, e409cbf, cc9f2bb, f076df0, a813f27, f980caa, fccd4cf, 6b0b13b, 922a05d, b502c1f, d3cd2ec, dcc82ef, 918058c, eb5aac6, 71c44c6, 8648392, 6427751, 5f3c277, 6b46d9e, 0d9817b, f2d68b3, 50909ad, ff0f033, 2b7204b, e2dfbe9, e1bb10a, 753827f, ffcb8f6. 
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
python internal/test_py.py '../docs/api/examples'
Running test in ../docs/api/examples
01. ssym.py
02. jacSparsity.py
03. generateCode.py
04. SXFunction_constr_py.py
05. symbolicsubstitution.py
06. countNodes.py
In ../docs/api/examples/SX, countNodes.py failed:
==============================
returncode:  1
Couldn't import dot_parser, loading of dot files will not be possible.
6  nodes in  ((x*y)+(2*y))

Traceback (most recent call last):
  File "countNodes.py", line 34, in <module>
    dotdraw(z)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 689, in dotdraw
    dotgraph(s,direction=direction).write_png(temp)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 615, in dotgraph
    dep, invdep = dependencyGraph(s,{},{})
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s.data()),dep = dep,invdep = invdep)
TypeError: 'SwigPyObject' object is not iterable

==============================
07. tolerance.py
08. simulator.py
09. controlsimulator.py
10. monodromy.py
11. idas.py
12. jacobian.py
13. dulmageMendelsohn.py
14. coloring.py
15. stronglyConnectedComponents.py
16. createParent.py
17. matrix_expand.py
In ../docs/api/examples/MX, matrix_expand.py failed:
==============================
returncode:  1
Couldn't import dot_parser, loading of dot files will not be possible.

Traceback (most recent call last):
  File "matrix_expand.py", line 46, in <module>
    dotdraw(g.outputExpr(0))
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 689, in dotdraw
    dotgraph(s,direction=direction).write_png(temp)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 615, in dotgraph
    dep, invdep = dependencyGraph(s,{},{})
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s.data()),dep = dep,invdep = invdep)
TypeError: 'SwigPyObject' object is not iterable

==============================
18. veccat.py
19. expand.py
20. customfunction.py
21. parallelizer.py
22. limitPrinting.py
23. assertion.py
24. printme.py
25. dotdraw.py
In ../docs/api/examples/misc, dotdraw.py failed:
==============================
returncode:  1
Couldn't import dot_parser, loading of dot files will not be possible.
(sin(((a*sq(sq(a)))+b))-(b/sqrt(fabs(sin(((a*sq(sq(a)))+b))))))

Traceback (most recent call last):
  File "dotdraw.py", line 36, in <module>
    dotdraw(c)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 689, in dotdraw
    dotgraph(s,direction=direction).write_png(temp)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 615, in dotgraph
    dep, invdep = dependencyGraph(s,{},{})
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s.data()),dep = dep,invdep = invdep)
TypeError: 'SwigPyObject' object is not iterable

==============================
26. callback.py
In ../docs/api/examples/solvers, callback.py failed:
==============================
returncode:  -11

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
 Ipopt is released as open source code under the Eclipse Public License (EPL).
         For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

NOTE: You are using Ipopt by default with the MUMPS linear solver.
      Other linear solvers might be more efficient (see Ipopt documentation).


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
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

====Hey, I'm an iteration====
X_OPT =  [0, 0]
{'ls_trials': 0, 'obj': 1.0, 'alpha_pr': 0.0, 'iter': 0, 'd_norm': 0.0, 'inf_pr': 0.0, 'mu': 0.1, 'alpha_du': 0.0, 'regularization_size': 0.0, 'inf_du': 1.3333333333333335}
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  1.0000000e+00 0.00e+00 1.33e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
====Hey, I'm an iteration====
X_OPT =  [0.208351, -0.000207935]
{'ls_trials': 3, 'obj': 0.8169610826839762, 'alpha_pr': 0.25, 'iter': 1, 'd_norm': 0.8334026463182849, 'inf_pr': 2.7755575615628914e-17, 'mu': 0.1, 'alpha_du': 0.9223542927610582, 'regularization_size': 0.0, 'inf_du': 8.182111480806778}
   1  8.1696108e-01 0.00e+00 8.18e+00  -1.0 8.33e-01    -  9.22e-01 2.50e-01f  3
====Hey, I'm an iteration====
X_OPT =  [0.289407, 0.0771636]
{'ls_trials': 1, 'obj': 0.5092886584114057, 'alpha_pr': 1.0, 'iter': 2, 'd_norm': 0.1584282672545838, 'inf_pr': 5.551115123125783e-17, 'mu': 0.1, 'alpha_du': 1.0, 'regularization_size': 0.0, 'inf_du': 1.3140382596515583}
   2  5.0928866e-01 0.00e+00 1.31e+00  -1.0 1.58e-01    -  1.00e+00 1.00e+00f  1
====Hey, I'm an iteration====
X_OPT =  [0.442166, 0.168873]
{'ls_trials': 2, 'obj': 0.38213489091087666, 'alpha_pr': 0.5, 'iter': 3, 'd_norm': 0.48893563720047256, 'inf_pr': 1.1102230246251565e-16, 'mu': 0.1, 'alpha_du': 1.0, 'regularization_size': 0.0, 'inf_du': 5.324456208289439}
   3  3.8213489e-01 0.00e+00 5.32e+00  -1.0 4.89e-01    -  1.00e+00 5.00e-01f  2
====Hey, I'm an iteration====
X_OPT =  [0.529963, 0.273141]
{'ls_trials': 1, 'obj': 0.22689356744598074, 'alpha_pr': 1.0, 'iter': 4, 'd_norm': 0.1920651903840689, 'inf_pr': 1.1102230246251565e-16, 'mu': 0.1, 'alpha_du': 1.0, 'regularization_size': 0.0, 'inf_du': 1.5416592231797688}
   4  2.2689357e-01 0.00e+00 1.54e+00  -1.0 1.92e-01    -  1.00e+00 1.00e+00f  1
====Hey, I'm an iteration====
X_OPT =  [0.713286, 0.475153]
{'ls_trials': 1, 'obj': 0.1952634501689849, 'alpha_pr': 1.0, 'iter': 5, 'd_norm': 0.3853344709226427, 'inf_pr': 0.0, 'mu': 0.1, 'alpha_du': 1.0, 'regularization_size': 0.0, 'inf_du': 9.023864799245574}
5 Iterations, that is quite enough!
   5  1.9526345e-01 0.00e+00 9.02e+00  -1.0 3.85e-01    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 5

                                   (scaled)                 (unscaled)
Objective...............:   1.9526345016898489e-01    1.9526345016898489e-01
Dual infeasibility......:   9.0238647992455743e+00    9.0238647992455743e+00
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   9.9969586071540398e-02    9.9969586071540398e-02
Overall NLP error.......:   9.0238647992455743e+00    9.0238647992455743e+00


Number of objective function evaluations             = 11
Number of objective gradient evaluations             = 6
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 11
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 6
Number of Lagrangian Hessian evaluations             = 5
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Stopping optimization at current point as requested by user.
time spent in eval_f: 2.6e-05 s. (11 calls, 0.00236364 ms. average)
time spent in eval_grad_f: 4.4e-05 s. (7 calls, 0.00628571 ms. average)
time spent in eval_g: 4.5e-05 s. (11 calls, 0.00409091 ms. average)
time spent in eval_jac_g: 2.1e-05 s. (8 calls, 0.002625 ms. average)
time spent in eval_h: 3.1e-05 s. (6 calls, 0.00516667 ms. average)
time spent in main loop: 0.004344 s.
time spent in callback function: 0.000662 s.
time spent in callback preparation: 2e-05 s.


==============================
27. KinsolSolver.py
28. NewtonImplicitSolver.py
29. NLPImplicitSolver.py
30. exacthessian.py
31. ipopt.py
32. LinearSolver.py
Ran 32 tests, 4 fails.
make: *** [examples_indoc_py] Error 1

```
