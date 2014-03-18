The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [5885a187e9537e82e769d4826d8d4f208ae74655](https://github.com/casadi/casadi/commit/5885a187e9537e82e769d4826d8d4f208ae74655), changelist 4c669ad, 82e3878, 7e8f372, 5082915, 611afb6, d7332c6, 41aebb3, 341ccc4, 5555bc3, ba9ecf4, 780bd04, 177dd2b, a85e6b8, 051830c, a174ce7, 293650a, 052dc01, 3f474e9, 81beecd, e4ddfa2, 3a6be8b, 610ff3c, 7be7fbd, 426614a, 564aeb7, 85b0265, d1565ec, a8327a0, fa99182, f01f372, 5885a18. 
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
09. structure.py
10. ipopt.py
stdout_trigger 'deprecated' was raised.
Ran 10 tests, 0 fails.
python internal/test_py.py '../examples/python' -skipfiles="c_code_generation.py parametric_sensitivities.py reduced_hessian.py"
Running test in ../examples/python
01. accessing_sx_algorithm.py
02. vdp_multiple_shooting.py
03. vdp_collocation.py
04. dae_collocation.py
05. mhe_spring_damper.py
06. simulation.py
07. vdp_collocation2.py
08. sensitivity_analysis.py
09. lqr_control.py
10. simple_nlp.py
11. ipopt_nl.py
12. rosenbrock.py
13. implicit_runge-kutta.py
14. biegler_10_1.py
15. vdp_indirect_single_shooting.py
16. vdp_indirect_multiple_shooting.py
17. vdp_single_shooting.py
18. rocket.py
19. dae_single_shooting_in_30_lines.py
20. thermodynamics_example.py
In ../examples/python/modelica/fritzson_application_examples, thermodynamics_example.py failed:
==============================
returncode:  1
No jmodelica installation, falling back to precompiled XML-files
Warning: Skipped TiXmlNode::DECLARATION

Traceback (most recent call last):
  File "thermodynamics_example.py", line 77, in <module>
    x = vertcat(var(ocp.x)),
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py", line 15690, in vertcat
    return _casadi.vertcat(*args)
NotImplementedError: Wrong number or type of arguments for overloaded function 'vertcat'.
  Possible C/C++ prototypes are:
    CasADi::vertcat< int >(std::vector< CasADi::Matrix< int >,std::allocator< CasADi::Matrix< int > > > const &)
    CasADi::vertcat< double >(std::vector< CasADi::Matrix< double >,std::allocator< CasADi::Matrix< double > > > const &)
    CasADi::vertcat< CasADi::SXElement >(std::vector< CasADi::Matrix< CasADi::SXElement >,std::allocator< CasADi::Matrix< CasADi::SXElement > > > const &)
    CasADi::vertcat(std::vector< CasADi::Sparsity,std::allocator< CasADi::Sparsity > > const &)
    CasADi::vertcat(std::vector< CasADi::SXElement,std::allocator< CasADi::SXElement > > const &)
    CasADi::vertcat(std::vector< CasADi::MX,std::allocator< CasADi::MX > > const &)


==============================
Ran 20 tests, 1 fails.
make: *** [examples_code_py] Error 1

```
