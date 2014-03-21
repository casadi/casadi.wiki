The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [b989784d2e202e1c9656a43f2594a84f46dd3c81](https://github.com/casadi/casadi/commit/b989784d2e202e1c9656a43f2594a84f46dd3c81), changelist a767efc, 0c53af4, fdadc5b, e9f2444, 8a84a8a, 35fc6c4, 9dcb534, 239a7f9, edfaaea, 35db3fd, 80a93d6, 0393231, 75fbe68, ab5e6ab, b4da6f9, bf2cfea, 6ac29d9, 0a0e03a, 6d0b651, c4a3214, 39f7439, f0ccda9, bf1173a, c2e08df, 007739e, ae9c1f7, c495b9a, b989784. 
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
Dimensions: #s = 4, #x = 0, #z = 0, #q = 0, #y = 22, #pi = 22, #pd = 0, #pf = 0, #ci =  0, #cd =  0, #u = 1, 

Variables
{
  t = t
  s = SX([cstr.T,cstr.Tc,cstr.c,q])
  x = SX([])
  z =  SX([])
  q =  SX([])
  y =  SX([cstr.F0,cstr.c0,cstr.F,cstr.T0,cstr.r,cstr.k0,cstr.EdivR,cstr.U,cstr.rho,cstr.Cp,cstr.dH,cstr.V,cstr.c_init,cstr.T_init,c_ref,T_ref,Tc_ref,q_c,q_T,q_Tc,startTime,finalTime])
  pi =  SX([T_ref,Tc_ref,c_ref,cstr.Cp,cstr.EdivR,cstr.F,cstr.F0,cstr.T0,cstr.T_init,cstr.U,cstr.V,cstr.c0,cstr.c_init,cstr.dH,cstr.k0,cstr.r,cstr.rho,finalTime,q_T,q_Tc,q_c,startTime])
  pd =  SX([])
  pf =  SX([])
  ci =  SX([])
  cd =  SX([])
  u =  SX(u)
}
Fully-implicit differential-algebraic equations
0 == (der_cstr.c-(((cstr.F0*(cstr.c0-cstr.c))/cstr.V)-((cstr.k0*cstr.c)*exp(((-cstr.EdivR)/cstr.T)))))
0 == (der_cstr.T-((((cstr.F0*(cstr.T0-cstr.T))/cstr.V)-((((cstr.dH/(cstr.rho*cstr.Cp))*cstr.k0)*cstr.c)*exp(((-cstr.EdivR)/cstr.T))))+(((2*cstr.U)/((cstr.r*cstr.rho)*cstr.Cp))*(cstr.Tc-cstr.T))))
0 == (u-cstr.Tc)
0 == (q-(2*u))

Differential equations

Algebraic equations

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


Traceback (most recent call last):
  File "modelica_ms.py", line 52, in <module>
    ocp.makeExplicit()
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py", line 28370, in makeExplicit
    return _casadi.SymbolicOCP_makeExplicit(self, *args)
RuntimeError: The assertion "n == a.size1()" on line 441 of file "/home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix_tools.hpp" failed. 
matrix must be square


==============================
09. structure.py
10. ipopt.py
stdout_trigger 'deprecated' was raised.
Ran 10 tests, 1 fails.
make: *** [tutorials] Error 1

```
