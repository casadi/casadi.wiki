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
08. simple_nlp.py
09. ipopt_nl.py
10. rosenbrock.py
11. biegler_10_1.py
12. vdp_indirect_single_shooting.py
13. vdp_single_shooting.py
14. thermodynamics_example.py
Ran 14 tests, 0 fails.
python internal/test_cppcmake.py '../examples/cplusplus' -skipfiles="test_liftopt.cpp casadi_error_handling.cpp parametric_sensitivities.cpp reduced_hessian.cpp"
Running test in ../examples/cplusplus
01. parametric_nlp.cpp
02. rocket_single_shooting.cpp
03. rocket_mx_and_sx.cpp
04. cstr.cpp
In ../examples/cplusplus, cstr.cpp failed:
==============================
returncode:  -6
Warning: Skipped TiXmlNode::DECLARATION
Scaling variables ...
... variable scaling complete after 0 seconds.
[0,2)
[2,4)
[4,5)
[5,7)
[7,9)
[9,11)
[11,13)
[13,15)
[15,16)
[16,18)
[18,20)
[20,22)
[22,23)
[23,24)
[24,26)
[26,28)
[28,30)
[30,32)
[32,33)
[33,34)
[34,36)
[36,38)
Dimensions: #x = 3, #z = 0, #q = 0, #y = 22, #pi = 22, #pd = 0, #pf = 0, #ci =  0, #cd =  0, #u = 1, 

Variables
{
t = Matrix<SX>(t)
x = [cost,cstr.c,cstr.T]
z =  []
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
0 == ((1e+07*der_cost)-((((500-(1000*cstr.c))*(500-(1000*cstr.c)))+((320-(350*cstr.T))*(320-(350*cstr.T))))+((300-(280*u))*(300-(280*u)))))
0 == ((1000*der_cstr.c)-(((0.00166667*(1000-(1000*cstr.c)))/100)-((1.2e+09*(1000*cstr.c))*exp((-8750/(350*cstr.T))))))
0 == ((350*der_cstr.T)-((((0.00166667*(350-(350*cstr.T)))/100)-((-2.51046e+08*(1000*cstr.c))*exp((-8750/(350*cstr.T)))))+(0.034986*((280*u)-(350*cstr.T)))))

Algebraic equations

Quadrature equations

Initial equations
0 == (1e+07*cost)
0 == ((1000*cstr.c)-1000)
0 == ((350*cstr.T)-350)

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
cost.atTime(150)

Lagrange objective terms

Path constraint functions
-inf <= ((350*cstr.T)-350) <= 0
-inf <= ((280*u)-370) <= 0
0 <= ((280*u)-230) <= inf

Point constraint functions

Time horizon
t0 = 0
tf = 150
tp = [150]

CasADi warning: "OpenMP parallelization is not available, switching to serial mode. Recompile CasADi setting the option WITH_OPENMP to ON." issued  on line 58 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/fx/parallelizer_internal.cpp". 
CasADi warning: "OpenMP parallelization is not available, switching to serial mode. Recompile CasADi setting the option WITH_OPENMP to ON." issued  on line 58 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/fx/parallelizer_internal.cpp". 
terminate called after throwing an instance of 'CasADi::CasadiException'
what():  The assertion "scalar()" on line 1396 of file "/home/casadibot/slaves/trunktesterbot/full/source/./symbolic/fx/../sx/../matrix/matrix_impl.hpp" failed. 
Can only convert 1-by-1 matrices to scalars


==============================
05. sundials_testing.cpp
06. multiple_shooting_from_scratch.cpp
07. test_csparse_casadi.cpp
08. vdp_multiple_shooting.cpp
In ../examples/cplusplus, vdp_multiple_shooting.cpp failed:
==============================
returncode:  -6

CasADi warning: "OpenMP parallelization is not available, switching to serial mode. Recompile CasADi setting the option WITH_OPENMP to ON." issued  on line 58 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/fx/parallelizer_internal.cpp". 
CasADi warning: "OpenMP parallelization is not available, switching to serial mode. Recompile CasADi setting the option WITH_OPENMP to ON." issued  on line 58 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/fx/parallelizer_internal.cpp". 
terminate called after throwing an instance of 'CasADi::CasadiException'
what():  The assertion "scalar()" on line 1396 of file "/home/casadibot/slaves/trunktesterbot/full/source/./symbolic/fx/../sx/../matrix/matrix_impl.hpp" failed. 
Can only convert 1-by-1 matrices to scalars


==============================
09. ipopt_nl.cpp
10. propagating_sparsity.cpp
11. rocket_ipopt.cpp
12. weak_references.cpp
13. det_minor_mx.cpp
Ran 13 tests, 2 fails.
make: *** [examples_code_cpp] Error 1

