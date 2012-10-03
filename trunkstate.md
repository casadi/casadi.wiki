The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was []. 
Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py symbolic.py" -memcheck
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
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
Ran 17 tests, 0 fails.
python internal/test_py.py python -skipfiles="ad.py alltests.py complexity.py fx.py helpers.py integration.py matrix.py misc.py mx.py nlp.py ocp.py qpsolver.py simulator.py sparsity.py sx.py tools.py typemaps_futurediv.py typemaps.py vectortools.py complexity.py speed.py mx_jacobian_sparsity.py"
Running test in python
01. symbolic.py
Ran 1 tests, 0 fails.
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
16. createParent.py
17. mapping.py
18. veccat.py
19. limitPrinting.py
20. printme.py
21. dotdraw.py
22. callback.py
23. KinsolSolver.py
24. exacthessian.py
25. ipopt.py
26. LinearSolver.py
27. minmax.py
28. minmax.py
Ran 28 tests, 0 fails.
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
08. ipopt.py
Ran 8 tests, 0 fails.
python internal/test_py.py '../examples/python' -skipfiles="c_code_generation.py parametric_sensitivities.py reduced_hessian.py"
Running test in ../examples/python
01. sundials_testing.py
02. accessing_sx_algorithm.py
03. simple_dae.py
04. vdp_multiple_shooting.py
05. vdp_collocation.py
06. dae_collocation.py
07. lqr_control.py
08. ipopt_nl.py
09. biegler_10_1.py
10. vdp_indirect_single_shooting.py
11. vdp_single_shooting.py
12. thermodynamics_example.py
In ../examples/python/modelica/fritzson_application_examples, thermodynamics_example.py failed:
==============================
returncode:  1
No jmodelica installation, falling back to precompiled XML-files
Warning: Skipped TiXmlNode::DECLARATION
[0,2)
[0,4)
[0,2)
[2,4)
[4,6)
[6,8)
[8,16)

Traceback (most recent call last):
File "thermodynamics_example.py", line 75, in <module>
dae = SXFunction(daeIn(t=ocp.t,x=var(ocp.x),xdot=der(ocp.x),p=vertcat((var(ocp.pi),var(ocp.pf)))),daeOut(ode=ocp.ode))
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 13158, in vertcat
return _casadi.vertcat(*args)
NotImplementedError: Wrong number or type of arguments for overloaded function 'vertcat'.
Possible C/C++ prototypes are:
CasADi::vertcat< int >(std::vector< CasADi::Matrix< int >,std::allocator< CasADi::Matrix< int > > > const &)
CasADi::vertcat< double >(std::vector< CasADi::Matrix< double >,std::allocator< CasADi::Matrix< double > > > const &)
CasADi::vertcat< CasADi::SX >(std::vector< CasADi::Matrix< CasADi::SX >,std::allocator< CasADi::Matrix< CasADi::SX > > > const &)
CasADi::vertcat(std::vector< CasADi::MX,std::allocator< CasADi::MX > > const &)


==============================
Ran 12 tests, 1 fails.
make: *** [examples_code_py] Error 1

