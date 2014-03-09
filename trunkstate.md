The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [91d84211ae2e23cb10ec2ae1c12a8535327de29b](https://github.com/casadi/casadi/commit/91d84211ae2e23cb10ec2ae1c12a8535327de29b), changelist 91d8421. 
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
Memory leak: lost 160 bytes
==============================

   fun:PyRun_StringFlags
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
}
==17584== Invalid read of size 4
==17584==    at 0x573160: ??? (in /usr/bin/python2.7)
==17584==    by 0x5581A9: ??? (in /usr/bin/python2.7)
==17584==    by 0x4DFE74: ??? (in /usr/bin/python2.7)
==17584==    by 0x4EE0F8: ??? (in /usr/bin/python2.7)
==17584==    by 0x48760D: ??? (in /usr/bin/python2.7)
==17584==    by 0x4EE027: ??? (in /usr/bin/python2.7)
==17584==    by 0x472C71: PyAST_Compile (in /usr/bin/python2.7)
==17584==    by 0x55E9E3: PyRun_StringFlags (in /usr/bin/python2.7)
==17584==    by 0x562ABA: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17584==    by 0x4AFB63: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==17584==    by 0x55F30F: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17584==    by 0x566BFA: PyEval_EvalCode (in /usr/bin/python2.7)
==17584==  Address 0x1462d020 is not stack'd, malloc'd or (recently) free'd
==17584== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyAST_Compile
   fun:PyRun_StringFlags
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCode
}
==17584== Invalid read of size 4
==17584==    at 0x573160: ??? (in /usr/bin/python2.7)
==17584==    by 0x5581A9: ??? (in /usr/bin/python2.7)
==17584==    by 0x4819CC: ??? (in /usr/bin/python2.7)
==17584==    by 0x480A0F: ??? (in /usr/bin/python2.7)
==17584==    by 0x4865F8: ??? (in /usr/bin/python2.7)
==17584==    by 0x4EE134: ??? (in /usr/bin/python2.7)
==17584==    by 0x48760D: ??? (in /usr/bin/python2.7)
==17584==    by 0x4EE027: ??? (in /usr/bin/python2.7)
==17584==    by 0x472C71: PyAST_Compile (in /usr/bin/python2.7)
==17584==    by 0x55E9E3: PyRun_StringFlags (in /usr/bin/python2.7)
==17584==    by 0x562ABA: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17584==    by 0x4AFB63: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==17584==  Address 0x5e90020 is 16 bytes before a block of size 80 alloc'd
==17584==    at 0x4C298F9: operator new(unsigned long) (vg_replace_malloc.c:298)
==17584==    by 0x838BBEF: CasADi::MX::createMultipleOutput(CasADi::MXNode*) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x83F4215: CasADi::FXInternal::createCallDerivative(std::vector<CasADi::MX, std::allocator<CasADi::MX> > const&, std::vector<CasADi::MX, std::allocator<CasADi::MX> >&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > > const&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > >&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > > const&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > >&) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x83E9BEA: CasADi::FXInternal::evaluateMX(CasADi::MXNode*, std::vector<CasADi::MX*, std::allocator<CasADi::MX*> > const&, std::vector<CasADi::MX*, std::allocator<CasADi::MX*> >&, std::vector<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> >, std::allocator<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> > > > const&, std::vector<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> >, std::allocator<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> > > >&, std::vector<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> >, std::allocator<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> > > > const&, std::vector<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> >, std::allocator<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> > > >&, bool) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x84B1C06: CasADi::CallFX::evaluateMX(std::vector<CasADi::MX*, std::allocator<CasADi::MX*> > const&, std::vector<CasADi::MX*, std::allocator<CasADi::MX*> >&, std::vector<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> >, std::allocator<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> > > > const&, std::vector<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> >, std::allocator<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> > > >&, std::vector<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> >, std::allocator<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> > > > const&, std::vector<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> >, std::allocator<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> > > >&, bool) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x842759E: CasADi::MXFunctionInternal::evalMX(std::vector<CasADi::MX, std::allocator<CasADi::MX> > const&, std::vector<CasADi::MX, std::allocator<CasADi::MX> >&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > > const&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > >&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > > const&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > >&) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x83E3E2B: CasADi::FXInternal::call(std::vector<CasADi::MX, std::allocator<CasADi::MX> > const&, std::vector<CasADi::MX, std::allocator<CasADi::MX> >&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > > const&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > >&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > > const&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > >&, bool, bool) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x841986F: CasADi::XFunctionInternal<CasADi::MXFunction, CasADi::MXFunctionInternal, CasADi::MX, CasADi::MXNode>::jac(int, int, bool, bool, bool, bool) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x842CDBB: CasADi::XFunctionInternal<CasADi::MXFunction, CasADi::MXFunctionInternal, CasADi::MX, CasADi::MXNode>::getJacobian(int, int, bool, bool) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x83F659E: CasADi::FXInternal::jacobian(int, int, bool, bool) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x83DC1BC: CasADi::FX::jacobian(int, int, bool, bool) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x8453D96: CasADi::NLPSolverInternal::getJacG() (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyAST_Compile
   fun:PyRun_StringFlags
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
}
==17584== Invalid read of size 4
==17584==    at 0x573160: ??? (in /usr/bin/python2.7)
==17584==    by 0x5581A9: ??? (in /usr/bin/python2.7)
==17584==    by 0x4DFE74: ??? (in /usr/bin/python2.7)
==17584==    by 0x4EE071: ??? (in /usr/bin/python2.7)
==17584==    by 0x48760D: ??? (in /usr/bin/python2.7)
==17584==    by 0x4EE027: ??? (in /usr/bin/python2.7)
==17584==    by 0x472C71: PyAST_Compile (in /usr/bin/python2.7)
==17584==    by 0x55E9E3: PyRun_StringFlags (in /usr/bin/python2.7)
==17584==    by 0x562ABA: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17584==    by 0x4AFB63: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==17584==    by 0x55F30F: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17584==    by 0x566BFA: PyEval_EvalCode (in /usr/bin/python2.7)
==17584==  Address 0x12a0d020 is 16 bytes after a block of size 80 alloc'd
==17584==    at 0x4C298F9: operator new(unsigned long) (vg_replace_malloc.c:298)
==17584==    by 0x83999A0: CasADi::MXNode::getBinary(int, CasADi::MX const&, bool, bool) const (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x83A23C3: CasADi::BinaryMX<false, false>::getBinary(int, CasADi::MX const&, bool, bool) const (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x839793A: CasADi::MXNode::getBinarySwitch(int, CasADi::MX const&) const (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x83896E2: CasADi::MX::binary(int, CasADi::MX const&, CasADi::MX const&) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x838A523: CasADi::MX::__add__(CasADi::MX const&) const (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x83B0644: CasADi::BinaryMX<false, false>::evaluateMX(std::vector<CasADi::MX*, std::allocator<CasADi::MX*> > const&, std::vector<CasADi::MX*, std::allocator<CasADi::MX*> >&, std::vector<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> >, std::allocator<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> > > > const&, std::vector<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> >, std::allocator<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> > > >&, std::vector<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> >, std::allocator<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> > > > const&, std::vector<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> >, std::allocator<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> > > >&, bool) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x8426CBA: CasADi::MXFunctionInternal::evalMX(std::vector<CasADi::MX, std::allocator<CasADi::MX> > const&, std::vector<CasADi::MX, std::allocator<CasADi::MX> >&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > > const&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > >&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > > const&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > >&) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x83E3E2B: CasADi::FXInternal::call(std::vector<CasADi::MX, std::allocator<CasADi::MX> > const&, std::vector<CasADi::MX, std::allocator<CasADi::MX> >&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > > const&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > >&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > > const&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > >&, bool, bool) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x841986F: CasADi::XFunctionInternal<CasADi::MXFunction, CasADi::MXFunctionInternal, CasADi::MX, CasADi::MXNode>::jac(int, int, bool, bool, bool, bool) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x842CDBB: CasADi::XFunctionInternal<CasADi::MXFunction, CasADi::MXFunctionInternal, CasADi::MX, CasADi::MXNode>::getJacobian(int, int, bool, bool) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x83F659E: CasADi::FXInternal::jacobian(int, int, bool, bool) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyAST_Compile
   fun:PyRun_StringFlags
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCode
}
==17584== Invalid read of size 4
==17584==    at 0x573160: ??? (in /usr/bin/python2.7)
==17584==    by 0x5581A9: ??? (in /usr/bin/python2.7)
==17584==    by 0x4DFD53: ??? (in /usr/bin/python2.7)
==17584==    by 0x486938: ??? (in /usr/bin/python2.7)
==17584==    by 0x486789: ??? (in /usr/bin/python2.7)
==17584==    by 0x4EE0F8: ??? (in /usr/bin/python2.7)
==17584==    by 0x48760D: ??? (in /usr/bin/python2.7)
==17584==    by 0x4EE027: ??? (in /usr/bin/python2.7)
==17584==    by 0x472C71: PyAST_Compile (in /usr/bin/python2.7)
==17584==    by 0x55E9E3: PyRun_StringFlags (in /usr/bin/python2.7)
==17584==    by 0x562ABA: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17584==    by 0x4AFB63: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==17584==  Address 0x62d5020 is 112 bytes inside a block of size 568 free'd
==17584==    at 0x4C2A68C: free (vg_replace_malloc.c:446)
==17584==    by 0x59D79EC: __fopen_internal (iofopen.c:94)
==17584==    by 0x499867: ??? (in /usr/bin/python2.7)
==17584==    by 0x56714C: ??? (in /usr/bin/python2.7)
==17584==    by 0x56754B: ??? (in /usr/bin/python2.7)
==17584==    by 0x567866: ??? (in /usr/bin/python2.7)
==17584==    by 0x55C514: ??? (in /usr/bin/python2.7)
==17584==    by 0x4E01DA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==17584==    by 0x561155: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17584==    by 0x566BFA: PyEval_EvalCode (in /usr/bin/python2.7)
==17584==    by 0x5B6BB9: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==17584==    by 0x5B66BE: ??? (in /usr/bin/python2.7)
==17584== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
--
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCode
}
==17584== Invalid read of size 4
==17584==    at 0x573160: ??? (in /usr/bin/python2.7)
==17584==    by 0x5581A9: ??? (in /usr/bin/python2.7)
==17584==    by 0x4809FB: ??? (in /usr/bin/python2.7)
==17584==    by 0x4865F8: ??? (in /usr/bin/python2.7)
==17584==    by 0x4EE134: ??? (in /usr/bin/python2.7)
==17584==    by 0x48760D: ??? (in /usr/bin/python2.7)
==17584==    by 0x4EE027: ??? (in /usr/bin/python2.7)
==17584==    by 0x472C71: PyAST_Compile (in /usr/bin/python2.7)
==17584==    by 0x55E9E3: PyRun_StringFlags (in /usr/bin/python2.7)
==17584==    by 0x562ABA: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17584==    by 0x4AFB63: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==17584==    by 0x55F30F: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17584==  Address 0x5e8d020 is not stack'd, malloc'd or (recently) free'd
==17584== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyAST_Compile
   fun:PyRun_StringFlags
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
}
==17584== Invalid read of size 4
==17584==    at 0x4DA155: ??? (in /usr/bin/python2.7)
==17584==    by 0x525DE2: ??? (in /usr/bin/python2.7)
==17584==    by 0x4B0A73: ??? (in /usr/bin/python2.7)
==17584==    by 0x4FE25B: ??? (in /usr/bin/python2.7)
==17584==    by 0x51A6F4: ??? (in /usr/bin/python2.7)
==17584==    by 0x55F479: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17584==    by 0x566BFA: PyEval_EvalCode (in /usr/bin/python2.7)
==17584==    by 0x5B6BB9: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==17584==    by 0x5B66BE: ??? (in /usr/bin/python2.7)
==17584==    by 0x567172: ??? (in /usr/bin/python2.7)
==17584==    by 0x5675FF: ??? (in /usr/bin/python2.7)
==17584==    by 0x567866: ??? (in /usr/bin/python2.7)
==17584==  Address 0xf5fe020 is 16 bytes after a block of size 32 alloc'd
==17584==    at 0x4C298F9: operator new(unsigned long) (vg_replace_malloc.c:298)
==17584==    by 0x77E7EDD: std::vector<CasADi::MX, std::allocator<CasADi::MX> >::_M_default_append(unsigned long) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x8399869: CasADi::MXNode::setDependencies(CasADi::MX const&, CasADi::MX const&) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x83A1F88: CasADi::BinaryMX<false, false>::BinaryMX(CasADi::Operation, CasADi::MX const&, CasADi::MX const&) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x83999B3: CasADi::MXNode::getBinary(int, CasADi::MX const&, bool, bool) const (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x83A2023: CasADi::BinaryMX<true, false>::getBinary(int, CasADi::MX const&, bool, bool) const (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x839793A: CasADi::MXNode::getBinarySwitch(int, CasADi::MX const&) const (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x83896E2: CasADi::MX::binary(int, CasADi::MX const&, CasADi::MX const&) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x838A523: CasADi::MX::__add__(CasADi::MX const&) const (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x83B0644: CasADi::BinaryMX<false, false>::evaluateMX(std::vector<CasADi::MX*, std::allocator<CasADi::MX*> > const&, std::vector<CasADi::MX*, std::allocator<CasADi::MX*> >&, std::vector<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> >, std::allocator<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> > > > const&, std::vector<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> >, std::allocator<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> > > >&, std::vector<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> >, std::allocator<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> > > > const&, std::vector<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> >, std::allocator<std::vector<CasADi::MX*, std::allocator<CasADi::MX*> > > >&, bool) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x8426CBA: CasADi::MXFunctionInternal::evalMX(std::vector<CasADi::MX, std::allocator<CasADi::MX> > const&, std::vector<CasADi::MX, std::allocator<CasADi::MX> >&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > > const&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > >&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > > const&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > >&) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584==    by 0x83E3E2B: CasADi::FXInternal::call(std::vector<CasADi::MX, std::allocator<CasADi::MX> > const&, std::vector<CasADi::MX, std::allocator<CasADi::MX> >&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > > const&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > >&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > > const&, std::vector<std::vector<CasADi::MX, std::allocator<CasADi::MX> >, std::allocator<std::vector<CasADi::MX, std::allocator<CasADi::MX> > > >&, bool, bool) (in /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi.so)
==17584== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCode
   fun:PyImport_ExecCodeModuleEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
}
==17584== 
==17584== HEAP SUMMARY:
==17584==     in use at exit: 26,459,041 bytes in 12,154 blocks
==17584==   total heap usage: 1,035,036 allocs, 1,022,882 frees, 182,876,389 bytes allocated
==17584== 
==17584== 32 bytes in 1 blocks are definitely lost in loss record 586 of 2,467
==17584==    at 0x4C298F9: operator new(unsigned long) (vg_replace_malloc.c:298)
==17584==    by 0x1632590D: Py::ExtensionModuleBase::initialize(char const*) (in /usr/lib/pyshared/python2.7/matplotlib/_path.so)
==17584==    by 0x1630ACCD: Py::ExtensionModule<_path_module>::initialize(char const*) (in /usr/lib/pyshared/python2.7/matplotlib/_path.so)
==17584==    by 0x16308722: init_path (in /usr/lib/pyshared/python2.7/matplotlib/_path.so)
==17584==    by 0x420E1D: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==17584==    by 0x567172: ??? (in /usr/bin/python2.7)
==17584==    by 0x56754B: ??? (in /usr/bin/python2.7)
==17584==    by 0x567AE4: ??? (in /usr/bin/python2.7)
==17584==    by 0x55C514: ??? (in /usr/bin/python2.7)
==17584==    by 0x4E01DA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==17584==    by 0x561155: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17584==    by 0x566BFA: PyEval_EvalCode (in /usr/bin/python2.7)
==17584== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:_Znwm
   fun:_ZN2Py19ExtensionModuleBase10initializeEPKc
   fun:_ZN2Py15ExtensionModuleI12_path_moduleE10initializeEPKc
   fun:init_path
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCode
}
==17584== 32 bytes in 1 blocks are definitely lost in loss record 587 of 2,467
==17584==    at 0x4C298F9: operator new(unsigned long) (vg_replace_malloc.c:298)
==17584==    by 0x16D7F52D: Py::ExtensionModuleBase::initialize(char const*) (in /usr/lib/pyshared/python2.7/matplotlib/ft2font.so)
==17584==    by 0x16D78DAD: Py::ExtensionModule<ft2font_module>::initialize(char const*) (in /usr/lib/pyshared/python2.7/matplotlib/ft2font.so)
==17584==    by 0x16D6F4DC: ft2font_module::ft2font_module() (in /usr/lib/pyshared/python2.7/matplotlib/ft2font.so)
==17584==    by 0x16D71394: initft2font (in /usr/lib/pyshared/python2.7/matplotlib/ft2font.so)
==17584==    by 0x420E1D: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==17584==    by 0x567172: ??? (in /usr/bin/python2.7)
==17584==    by 0x47502F: ??? (in /usr/bin/python2.7)
==17584==    by 0x567908: ??? (in /usr/bin/python2.7)
==17584==    by 0x55C514: ??? (in /usr/bin/python2.7)
==17584==    by 0x4E01DA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==17584==    by 0x561155: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17584== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:_Znwm
   fun:_ZN2Py19ExtensionModuleBase10initializeEPKc
   fun:_ZN2Py15ExtensionModuleI14ft2font_moduleE10initializeEPKc
   fun:_ZN14ft2font_moduleC1Ev
   fun:initft2font
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
}
==17584== 32 bytes in 1 blocks are definitely lost in loss record 588 of 2,467
==17584==    at 0x4C298F9: operator new(unsigned long) (vg_replace_malloc.c:298)
==17584==    by 0x1787BD3D: Py::ExtensionModuleBase::initialize(char const*) (in /usr/lib/pyshared/python2.7/matplotlib/_png.so)
==17584==    by 0x178754ED: Py::ExtensionModule<_png_module>::initialize(char const*) (in /usr/lib/pyshared/python2.7/matplotlib/_png.so)
==17584==    by 0x178740D8: init_png (in /usr/lib/pyshared/python2.7/matplotlib/_png.so)
==17584==    by 0x420E1D: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==17584==    by 0x567172: ??? (in /usr/bin/python2.7)
==17584==    by 0x56754B: ??? (in /usr/bin/python2.7)
==17584==    by 0x567AE4: ??? (in /usr/bin/python2.7)
==17584==    by 0x55C514: ??? (in /usr/bin/python2.7)
==17584==    by 0x4E01DA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==17584==    by 0x561155: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17584==    by 0x566BFA: PyEval_EvalCode (in /usr/bin/python2.7)
==17584== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:_Znwm
   fun:_ZN2Py19ExtensionModuleBase10initializeEPKc
   fun:_ZN2Py15ExtensionModuleI11_png_moduleE10initializeEPKc
   fun:init_png
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCode
}
==17584== 32 bytes in 1 blocks are definitely lost in loss record 589 of 2,467
==17584==    at 0x4C298F9: operator new(unsigned long) (vg_replace_malloc.c:298)
==17584==    by 0x181497FD: Py::ExtensionModuleBase::initialize(char const*) (in /usr/lib/pyshared/python2.7/matplotlib/_image.so)
==17584==    by 0x1813562D: Py::ExtensionModule<_image_module>::initialize(char const*) (in /usr/lib/pyshared/python2.7/matplotlib/_image.so)
==17584==    by 0x181310CD: init_image (in /usr/lib/pyshared/python2.7/matplotlib/_image.so)
==17584==    by 0x420E1D: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==17584==    by 0x567172: ??? (in /usr/bin/python2.7)
==17584==    by 0x47502F: ??? (in /usr/bin/python2.7)
==17584==    by 0x567908: ??? (in /usr/bin/python2.7)
==17584==    by 0x55C514: ??? (in /usr/bin/python2.7)
==17584==    by 0x4E01DA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==17584==    by 0x561155: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17584==    by 0x566BFA: PyEval_EvalCode (in /usr/bin/python2.7)
==17584== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:_Znwm
   fun:_ZN2Py19ExtensionModuleBase10initializeEPKc
   fun:_ZN2Py15ExtensionModuleI13_image_moduleE10initializeEPKc
   fun:init_image
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCode
}
==17584== 32 bytes in 1 blocks are definitely lost in loss record 590 of 2,467
==17584==    at 0x4C298F9: operator new(unsigned long) (vg_replace_malloc.c:298)
==17584==    by 0x1859ED7D: Py::ExtensionModuleBase::initialize(char const*) (in /usr/lib/pyshared/python2.7/matplotlib/_tri.so)
==17584==    by 0x18592B7D: Py::ExtensionModule<TriModule>::initialize(char const*) (in /usr/lib/pyshared/python2.7/matplotlib/_tri.so)
==17584==    by 0x1858F1A1: TriModule::TriModule() (in /usr/lib/pyshared/python2.7/matplotlib/_tri.so)
==17584==    by 0x1858F3DA: init_tri (in /usr/lib/pyshared/python2.7/matplotlib/_tri.so)
==17584==    by 0x420E1D: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==17584==    by 0x567172: ??? (in /usr/bin/python2.7)
==17584==    by 0x56754B: ??? (in /usr/bin/python2.7)
==17584==    by 0x567AE4: ??? (in /usr/bin/python2.7)
==17584==    by 0x55C514: ??? (in /usr/bin/python2.7)
==17584==    by 0x4E01DA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==17584==    by 0x561155: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17584== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:_Znwm
   fun:_ZN2Py19ExtensionModuleBase10initializeEPKc
   fun:_ZN2Py15ExtensionModuleI9TriModuleE10initializeEPKc
   fun:_ZN9TriModuleC1Ev
   fun:init_tri
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
}
==17584== LEAK SUMMARY:
==17584==    definitely lost: 160 bytes in 5 blocks
==17584==    indirectly lost: 0 bytes in 0 blocks
==17584==      possibly lost: 3,890,884 bytes in 1,683 blocks
==17584==    still reachable: 22,567,885 bytes in 10,463 blocks
==17584==         suppressed: 112 bytes in 3 blocks
==17584== Reachable blocks (those to which a pointer was found) are not shown.
==17584== To see them, rerun with: --leak-check=full --show-reachable=yes
==17584== 
==17584== For counts of detected and suppressed errors, rerun with: -v
==17584== Use --track-origins=yes to see where uninitialised values come from
==17584== ERROR SUMMARY: 929 errors from 590 contexts (suppressed: 12189 from 419)

==============================
09. structure.py
10. ipopt.py
stdout_trigger 'deprecated' was raised.
Ran 10 tests, 1 fails.
make: *** [tutorials] Error 1

```
