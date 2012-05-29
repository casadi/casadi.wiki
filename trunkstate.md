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
12. vectortools.py
13. fx.py
14. ad.py
15. sx.py
16. mx_jacobian_sparsity.py
Ran 16 tests, 0 fails.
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
python internal/test_py.py '../examples/python' -skipfiles="c_code_generation.py"
Running test in ../examples/python
01. sundials_testing.py
02. simple_dae.py
03. vdp_multiple_shooting.py
04. vdp_collocation.py
05. dae_collocation.py
06. lqr_control.py
07. ipopt_nl.py
08. biegler_10_1.py
09. vdp_indirect_single_shooting.py
10. vdp_single_shooting.py
11. thermodynamics_example.py
Ran 11 tests, 0 fails.
python internal/test_cppcmake.py '../examples/cplusplus' -skipfiles="test_liftopt.cpp casadi_error_handling.cpp"
Running test in ../examples/cplusplus
01. rocket_single_shooting.cpp
02. rocket_mx_and_sx.cpp
03. test_superlu_casadi.cpp
04. cstr.cpp
In ../examples/cplusplus, cstr.cpp failed:
==============================
returncode:  -6
Warning: Skipped TiXmlNode::DECLARATION
WARNING: addIntegrandObjectiveFunctionNo integrand objective function
Scaling variables ...
... variable scaling complete after 0 seconds.
Dimensions: s = 3, #xd = 0, #z = 0, #q = 0, #y = 22, #p = 0, #u = 1, 

Variables
{
t = Matrix<SX>(t)
s =  [cstr.T,cstr.c,cost]
xd = []
z =  []
q =  []
y =  [cstr.F0,cstr.c0,cstr.F,cstr.T0,cstr.r,cstr.k0,cstr.EdivR,cstr.U,cstr.rho,cstr.Cp,cstr.dH,cstr.V,cstr.c_init,cstr.T_init,c_ref,T_ref,Tc_ref,q_c,q_T,q_Tc,startTime,finalTime]
p =  []
pi =  []
pd =  []
p_free =  []
ci =  []
cd =  []
u =  [u]
}
Implicit dynamic equations
0 == ((1000*der_cstr.c)-(((0.00166667*(1000-(1000*cstr.c)))/100)-((1.2e+09*(1000*cstr.c))*exp(((-8750)/(350*cstr.T))))))
0 == ((350*der_cstr.T)-((((0.00166667*(350-(350*cstr.T)))/100)-(((1.2e+09*(-50000/(1000*239)))*(1000*cstr.c))*exp(((-8750)/(350*cstr.T)))))+(((2*915.6)/(239*(0.219*1000)))*((280*u)-(350*cstr.T)))))
0 == ((1e+07*der_cost)-((((338.776-(1000*cstr.c))*(338.776-(1000*cstr.c)))+((280.099-(350*cstr.T))*(280.099-(350*cstr.T))))+((280-(280*u))*(280-(280*u)))))

Explicit differential equations

Algebraic equations

Quadrature equations

Initial equations
0 == (1e+07*cost)
0 == ((1000*cstr.c)-956.271)
0 == ((350*cstr.T)-250.052)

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
cstr.c_init == 956.271
cstr.T_init == 250.052
c_ref == 338.776
T_ref == 280.099
Tc_ref == 280
q_c == 1
q_T == 1
q_Tc == 1
startTime == 0
finalTime == 150

Mayer objective terms
cost.atTime(150)

Lagrange objective terms

Constraint functions
-inf <= ((350*cstr.T)-350) <= 0
0 <= ((280*u)-230) <= inf
-inf <= ((280*u)-370) <= 0

Time horizon
t0 = 0
tf = 150

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
Ipopt is released as open source code under the Eclipse Public License (EPL).
For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

This is Ipopt version 3.10.1, running with linear solver ma57.

Number of nonzeros in equality constraint Jacobian...:     1491
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        0

Total number of variables............................:      400
variables with only lower bounds:        0
variables with lower and upper bounds:      100
variables with only upper bounds:      100
Total number of equality constraints.................:      300
Total number of inequality constraints...............:        0
inequality constraints with only lower bounds:        0
inequality constraints with lower and upper bounds:        0
inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
0  7.1443420e-01 5.73e-02 6.09e-01   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
1  7.9950264e-01 1.57e-04 5.70e+00  -1.2 5.70e+00    -  9.95e-01 1.00e+00h  1
2  7.9581359e-01 3.62e-06 1.78e-02  -2.5 1.78e-02    -  1.00e+00 1.00e+00h  1
3  7.2241171e-01 4.45e-04 4.11e-03  -3.1 2.02e-01    -  9.91e-01 8.63e-01f  1
4  6.8118602e-01 1.34e-04 2.09e-03  -3.9 8.77e-02    -  1.00e+00 1.00e+00h  1
5  6.6425382e-01 2.28e-04 1.62e-03  -4.5 1.33e-01    -  9.97e-01 9.91e-01h  1
6  6.6324233e-01 4.36e-04 1.65e-03  -4.3 4.83e-01    -  9.51e-01 3.93e-01h  1
7  6.6152411e-01 3.00e-04 1.41e-03  -4.7 1.58e-01    -  9.98e-01 1.00e+00h  1
8  6.6111403e-01 8.80e-04 1.39e-03  -4.1 1.03e+00    -  8.30e-01 2.46e-01h  1
9  6.5914487e-01 3.39e-04 1.81e-04  -4.9 1.73e-01    -  1.00e+00 8.55e-01h  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
10  6.5772798e-01 6.53e-05 6.42e-07  -6.0 7.45e-02    -  1.00e+00 1.00e+00h  1
11  6.5760736e-01 1.56e-06 1.10e-08  -8.1 1.15e-02    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 11

                                   (scaled)                 (unscaled)
Objective...............:   6.5760736049427171e-01    6.5760736049427171e-01
Dual infeasibility......:   1.0980793426304565e-08    1.0980793426304565e-08
Constraint violation....:   1.5600468319318384e-06    1.5600468319318384e-06
Complementarity.........:   2.4221747491547561e-08    2.4221747491547561e-08
Overall NLP error.......:   1.5600468319318384e-06    1.5600468319318384e-06


Number of objective function evaluations             = 12
Number of objective gradient evaluations             = 12
Number of equality constraint evaluations            = 12
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 12
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.220
Total CPU secs in NLP function evaluations           =      2.320

EXIT: Optimal Solution Found.
time spent in eval_f: 0.02 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 1.26 s.
time spent in eval_jac_g: 2.38 s.
time spent in eval_h: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.

*** glibc detected *** ./bin/cstr: corrupted double-linked list: 0x0000000000e31da0 ***
======= Backtrace: =========
/lib/x86_64-linux-gnu/libc.so.6(+0x72606)[0x2abc5f8be606]
/lib/x86_64-linux-gnu/libc.so.6(+0x72a7d)[0x2abc5f8bea7d]
/lib/x86_64-linux-gnu/libc.so.6(+0x73f38)[0x2abc5f8bff38]
/lib/x86_64-linux-gnu/libc.so.6(cfree+0x6c)[0x2abc5f8c333c]
./bin/cstr(_ZN6CasADi19CRSSparsityInternalD0Ev+0x2e)[0x4ea8ae]
./bin/cstr(_ZN6CasADi12SharedObject10count_downEv+0x20)[0x4c4d10]
./bin/cstr(_ZSt8_DestroyIPN6CasADi10FunctionIOEEvT_S3_+0x15e)[0x48f5ee]
./bin/cstr(_ZN6CasADi10FXInternalD1Ev+0x16c)[0x55f88c]
./bin/cstr(_ZN6CasADi14OptimalControl24MultipleShootingInternalD0Ev+0x9)[0x4bd3a9]
./bin/cstr(_ZN6CasADi12SharedObject10count_downEv+0x20)[0x4c4d10]
./bin/cstr(main+0x2192)[0x44ffe2]
/lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0xfd)[0x2abc5f86aead]
./bin/cstr[0x4521c5]
======= Memory map: ========
00400000-00677000 r-xp 00000000 08:03 7061871                            /home/casadibot/slaves/trunktesterbot/full/source/build/bin/cstr
00876000-0087e000 rw-p 00276000 08:03 7061871                            /home/casadibot/slaves/trunktesterbot/full/source/build/bin/cstr
00e07000-03a6b000 rw-p 00000000 00:00 0                                  [heap]
2abc5c29d000-2abc5c2bc000 r-xp 00000000 08:01 4415501                    /lib/x86_64-linux-gnu/ld-2.13.so
2abc5c2bc000-2abc5c2be000 rw-p 00000000 00:00 0 
2abc5c4bc000-2abc5c4bd000 r--p 0001f000 08:01 4415501                    /lib/x86_64-linux-gnu/ld-2.13.so
2abc5c4bd000-2abc5c4be000 rw-p 00020000 08:01 4415501                    /lib/x86_64-linux-gnu/ld-2.13.so
2abc5c4be000-2abc5c4bf000 rw-p 00000000 00:00 0 
2abc5c4bf000-2abc5cb2f000 r-xp 00000000 08:01 524390                     /usr/local/lib/libipopt.so.1.8.1
2abc5cb2f000-2abc5cd2f000 ---p 00670000 08:01 524390                     /usr/local/lib/libipopt.so.1.8.1
2abc5cd2f000-2abc5cdfc000 rw-p 00670000 08:01 524390                     /usr/local/lib/libipopt.so.1.8.1
2abc5cdfc000-2abc5cfd9000 rw-p 00000000 00:00 0 
2abc5cffb000-2abc5cffc000 rw-p 00000000 00:00 0 
2abc5cffc000-2abc5d11d000 r-xp 00000000 08:01 2697829                    /usr/lib/libdmumps_seq-4.9.2.so
2abc5d11d000-2abc5d11f000 rw-p 00120000 08:01 2697829                    /usr/lib/libdmumps_seq-4.9.2.so
2abc5d11f000-2abc5d121000 rw-p 00000000 00:00 0 
2abc5d121000-2abc5d15e000 r-xp 00000000 08:01 524380                     /usr/local/lib/libcoinhsl.so.1.3.1
2abc5d15e000-2abc5d35d000 ---p 0003d000 08:01 524380                     /usr/local/lib/libcoinhsl.so.1.3.1
2abc5d35d000-2abc5d35e000 rw-p 0003c000 08:01 524380                     /usr/local/lib/libcoinhsl.so.1.3.1
2abc5d35e000-2abc5d4f1000 r-xp 00000000 08:01 524385                     /usr/local/lib/libcoinmumps.so.1.4.0
2abc5d4f1000-2abc5d6f0000 ---p 00193000 08:01 524385                     /usr/local/lib/libcoinmumps.so.1.4.0
2abc5d6f0000-2abc5d6f3000 rw-p 00192000 08:01 524385                     /usr/local/lib/libcoinmumps.so.1.4.0
2abc5d6f3000-2abc5d6f7000 rw-p 00000000 00:00 0 
2abc5d6f7000-2abc5d740000 r-xp 00000000 08:01 7709399                    /usr/local/lib/libcoinmetis.so.1.2.1
2abc5d740000-2abc5d93f000 ---p 00049000 08:01 7709399                    /usr/local/lib/libcoinmetis.so.1.2.1
2abc5d93f000-2abc5d940000 rw-p 00048000 08:01 7709399                    /usr/local/lib/libcoinmetis.so.1.2.1
2abc5d940000-2abc5e249000 r-xp 00000000 08:01 7848705                    /usr/lib/atlas-base/atlas/liblapack.so.3gf.0
2abc5e249000-2abc5e448000 ---p 00909000 08:01 7848705                    /usr/lib/atlas-base/atlas/liblapack.so.3gf.0
2abc5e448000-2abc5e44d000 rw-p 00908000 08:01 7848705                    /usr/lib/atlas-base/atlas/liblapack.so.3gf.0
2abc5e44d000-2abc5e55a000 rw-p 00000000 00:00 0 
2abc5e55a000-2abc5e872000 r-xp 00000000 08:01 7848712                    /usr/lib/atlas-base/atlas/libblas.so.3gf.0
2abc5e872000-2abc5ea72000 ---p 00318000 08:01 7848712                    /usr/lib/atlas-base/atlas/libblas.so.3gf.0
2abc5ea72000-2abc5ea7a000 rw-p 00318000 08:01 7848712                    /usr/lib/atlas-base/atlas/libblas.so.3gf.0
2abc5ea7a000-2abc5ea7b000 rw-p 00000000 00:00 0 
2abc5ea7b000-2abc5ea7d000 r-xp 00000000 08:01 4415502                    /lib/x86_64-linux-gnu/libdl-2.13.so
2abc5ea7d000-2abc5ec7d000 ---p 00002000 08:01 4415502                    /lib/x86_64-linux-gnu/libdl-2.13.so
2abc5ec7d000-2abc5ec7e000 r--p 00002000 08:01 4415502                    /lib/x86_64-linux-gnu/libdl-2.13.so
2abc5ec7e000-2abc5ec7f000 rw-p 00003000 08:01 4415502                    /lib/x86_64-linux-gnu/libdl-2.13.so
2abc5ec7f000-2abc5ec96000 r-xp 00000000 08:01 4415497                    /lib/x86_64-linux-gnu/libpthread-2.13.so
2abc5ec96000-2abc5ee95000 ---p 00017000 08:01 4415497                    /lib/x86_64-linux-gnu/libpthread-2.13.so
2abc5ee95000-2abc5ee96000 r--p 00016000 08:01 4415497                    /lib/x86_64-linux-gnu/libpthread-2.13.so
2abc5ee96000-2abc5ee97000 rw-p 00017000 08:01 4415497                    /lib/x86_64-linux-gnu/libpthread-2.13.so
2abc5ee97000-2abc5ee9b000 rw-p 00000000 00:00 0 
2abc5ee9b000-2abc5ef86000 r-xp 00000000 08:01 7972393                    /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.16
2abc5ef86000-2abc5f186000 ---p 000eb000 08:01 7972393                    /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.16
2abc5f186000-2abc5f18e000 r--p 000eb000 08:01 7972393                    /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.16
2abc5f18e000-2abc5f190000 rw-p 000f3000 08:01 7972393                    /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.16
2abc5f190000-2abc5f1a6000 rw-p 00000000 00:00 0 
2abc5f1a6000-2abc5f227000 r-xp 00000000 08:01 4415499                    /lib/x86_64-linux-gnu/libm-2.13.so
2abc5f227000-2abc5f426000 ---p 00081000 08:01 4415499                    /lib/x86_64-linux-gnu/libm-2.13.so
2abc5f426000-2abc5f427000 r--p 00080000 08:01 4415499                    /lib/x86_64-linux-gnu/libm-2.13.so
2abc5f427000-2abc5f428000 rw-p 00081000 08:01 4415499                    /lib/x86_64-linux-gnu/libm-2.13.so
2abc5f428000-2abc5f435000 r-xp 00000000 08:01 7972380                    /usr/lib/x86_64-linux-gnu/libgomp.so.1.0.0
2abc5f435000-2abc5f634000 ---p 0000d000 08:01 7972380                    /usr/lib/x86_64-linux-gnu/libgomp.so.1.0.0
2abc5f634000-2abc5f635000 rw-p 0000c000 08:01 7972380                    /usr/lib/x86_64-linux-gnu/libgomp.so.1.0.0
2abc5f635000-2abc5f64a000 r-xp 00000000 08:01 4415517                    /lib/x86_64-linux-gnu/libgcc_s.so.1
2abc5f64a000-2abc5f84a000 ---p 00015000 08:01 4415517                    /lib/x86_64-linux-gnu/libgcc_s.so.1
2abc5f84a000-2abc5f84b000 rw-p 00015000 08:01 4415517                    /lib/x86_64-linux-gnu/libgcc_s.so.1
2abc5f84b000-2abc5f84c000 rw-p 00000000 00:00 0 
2abc5f84c000-2abc5f9c6000 r-xp 00000000 08:01 4415492                    /lib/x86_64-linux-gnu/libc-2.13.so
2abc5f9c6000-2abc5fbc6000 ---p 0017a000 08:01 4415492                    /lib/x86_64-linux-gnu/libc-2.13.so
2abc5fbc6000-2abc5fbca000 r--p 0017a000 08:01 4415492                    /lib/x86_64-linux-gnu/libc-2.13.so
2abc5fbca000-2abc5fbcb000 rw-p 0017e000 08:01 4415492                    /lib/x86_64-linux-gnu/libc-2.13.so
2abc5fbcb000-2abc5fbd0000 rw-p 00000000 00:00 0 
2abc5fbd0000-2abc5fc0b000 r-xp 00000000 08:01 7697996                    /usr/lib/libmumps_common_seq-4.9.2.so
2abc5fc0b000-2abc5fc0c000 rw-p 0003b000 08:01 7697996                    /usr/lib/libmumps_common_seq-4.9.2.so
2abc5fc0c000-2abc5fc0d000 rw-p 00000000 00:00 0 
2abc5fc0d000-2abc5fc22000 r-xp 00000000 08:01 3088386                    /usr/lib/libpord_seq-4.9.2.so
2abc5fc22000-2abc5fc23000 rw-p 00014000 08:01 3088386                    /usr/lib/libpord_seq-4.9.2.so
2abc5fc23000-2abc5fc24000 rw-p 00000000 00:00 0 
2abc5fc24000-2abc5fc2c000 r-xp 00000000 08:01 7698296                    /usr/lib/libmpiseq_seq-4.9.2.so
2abc5fc2c000-2abc5fc2d000 rw-p 00007000 08:01 7698296                    /usr/lib/libmpiseq_seq-4.9.2.so
2abc5fc2d000-2abc5fd43000 r-xp 00000000 08:01 7972385                    /usr/lib/x86_64-linux-gnu/libgfortran.so.3.0.0
2abc5fd43000-2abc5ff42000 ---p 00116000 08:01 7972385                    /usr/lib/x86_64-linux-gnu/libgfortran.so.3.0.0
2abc5ff42000-2abc5ff44000 rw-p 00115000 08:01 7972385                    /usr/lib/x86_64-linux-gnu/libgfortran.so.3.0.0
2abc5ff44000-2abc5ff45000 rw-p 00000000 00:00 0 
2abc5ff45000-2abc5ff7a000 r-xp 00000000 08:01 7972389                    /usr/lib/x86_64-linux-gnu/libquadmath.so.0.0.0
2abc5ff7a000-2abc6017a000 ---p 00035000 08:01 7972389                    /usr/lib/x86_64-linux-gnu/libquadmath.so.0.0.0
2abc6017a000-2abc6017b000 rw-p 00035000 08:01 7972389                    /usr/lib/x86_64-linux-gnu/libquadmath.so.0.0.0
2abc6017b000-2abc6017c000 rw-p 00000000 00:00 0 
2abc6017c000-2abc60183000 r-xp 00000000 08:01 4415511                    /lib/x86_64-linux-gnu/librt-2.13.so
2abc60183000-2abc60382000 ---p 00007000 08:01 4415511                    /lib/x86_64-linux-gnu/librt-2.13.so
2abc60382000-2abc60383000 r--p 00006000 08:01 4415511                    /lib/x86_64-linux-gnu/librt-2.13.so
2abc60383000-2abc60384000 rw-p 00007000 08:01 4415511                    /lib/x86_64-linux-gnu/librt-2.13.so
2abc60384000-2abc60389000 rw-p 00000000 00:00 0 
2abc604c3000-2abc604c4000 ---p 00000000 00:00 0 
2abc604c4000-2abc606c4000 rw-p 00000000 00:00 0 
2abc606c4000-2abc606c5000 ---p 00000000 00:00 0 
2abc606c5000-2abc608c5000 rw-p 00000000 00:00 0 
2abc608c5000-2abc608c6000 ---p 00000000 00:00 0 
2abc608c6000-2abc60ac6000 rw-p 00000000 00:00 0 
2abc60ac6000-2abc60ac7000 ---p 00000000 00:00 0 
2abc60ac7000-2abc60cc7000 rw-p 00000000 00:00 0 
2abc60cc7000-2abc60cc8000 ---p 00000000 00:00 0 
2abc60cc8000-2abc60ec8000 rw-p 00000000 00:00 0 
2abc60ec8000-2abc60ec9000 ---p 00000000 00:00 0 
2abc60ec9000-2abc610c9000 rw-p 00000000 00:00 0 
2abc610c9000-2abc610ca000 ---p 00000000 00:00 0 
2abc610ca000-2abc612ca000 rw-p 00000000 00:00 0 
2abc612ca000-2abc612cb000 ---p 00000000 00:00 0 
2abc612cb000-2abc614cb000 rw-p 00000000 00:00 0 
2abc614cb000-2abc614cc000 ---p 00000000 00:00 0 
2abc614cc000-2abc616cc000 rw-p 00000000 00:00 0 
2abc616cc000-2abc616cd000 ---p 00000000 00:00 0 
2abc616cd000-2abc618cd000 rw-p 00000000 00:00 0 
2abc618cd000-2abc618ce000 ---p 00000000 00:00 0 
2abc618ce000-2abc61ace000 rw-p 00000000 00:00 0 
2abc61ace000-2abc61acf000 ---p 00000000 00:00 0 
2abc61acf000-2abc61ccf000 rw-p 00000000 00:00 0 
2abc61ccf000-2abc61cd0000 ---p 00000000 00:00 0 
2abc61cd0000-2abc61ed0000 rw-p 00000000 00:00 0 
2abc61ed0000-2abc61ed1000 ---p 00000000 00:00 0 
2abc61ed1000-2abc620d1000 rw-p 00000000 00:00 0 
2abc620d1000-2abc620d2000 ---p 00000000 00:00 0 
2abc620d2000-2abc622d2000 rw-p 00000000 00:00 0 
2abc64000000-2abc64035000 rw-p 00000000 00:00 0 
2abc64035000-2abc68000000 ---p 00000000 00:00 0 
2abc68000000-2abc68021000 rw-p 00000000 00:00 0 
2abc68021000-2abc6c000000 ---p 00000000 00:00 0 
2abc6c000000-2abc6c021000 rw-p 00000000 00:00 0 
2abc6c021000-2abc70000000 ---p 00000000 00:00 0 
2abc70000000-2abc70042000 rw-p 00000000 00:00 0 
2abc70042000-2abc74000000 ---p 00000000 00:00 0 
2abc74000000-2abc74040000 rw-p 00000000 00:00 0 
2abc74040000-2abc78000000 ---p 00000000 00:00 0 
2abc78000000-2abc78050000 rw-p 00000000 00:00 0 
2abc78050000-2abc7c000000 ---p 00000000 00:00 0 
7fff651d1000-7fff651f2000 rw-p 00000000 00:00 0                          [stack]
7fff651ff000-7fff65200000 r-xp 00000000 00:00 0                          [vdso]
ffffffffff600000-ffffffffff601000 r-xp 00000000 00:00 0                  [vsyscall]

==============================
05. sundials_testing.cpp
06. multiple_shooting_from_scratch.cpp
07. test_csparse_casadi.cpp
08. vdp_multiple_shooting.cpp
In ../examples/cplusplus, vdp_multiple_shooting.cpp failed:
==============================
returncode:  -6

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
Ipopt is released as open source code under the Eclipse Public License (EPL).
For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

This is Ipopt version 3.10.1, running with linear solver ma57.

Number of nonzeros in equality constraint Jacobian...:      739
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        0

Total number of variables............................:      198
variables with only lower bounds:        0
variables with lower and upper bounds:       50
variables with only upper bounds:        0
Total number of equality constraints.................:      150
Total number of inequality constraints...............:        0
inequality constraints with only lower bounds:        0
inequality constraints with lower and upper bounds:        0
inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
0  0.0000000e+00 9.80e-01 1.69e-03   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
1  2.5628220e+00 3.69e-02 4.14e+01  -6.1 1.13e+00    -  4.17e-01 9.62e-01H  1
2  2.8953981e+00 2.18e-03 1.62e-01  -1.2 3.38e-01    -  9.99e-01 1.00e+00h  1
3  2.8667821e+00 2.43e-03 3.36e-02  -2.1 8.55e-02    -  9.96e-01 1.00e+00h  1
4  2.8700351e+00 8.22e-04 3.00e-02  -2.9 5.06e-02    -  9.48e-01 1.00e+00h  1
5  2.8831746e+00 2.00e-04 1.47e-02  -3.8 2.97e-02    -  9.97e-01 1.00e+00h  1
6  2.8825761e+00 8.26e-05 5.72e-03  -4.7 1.92e-02    -  1.00e+00 1.00e+00h  1
7  2.8826173e+00 1.94e-05 2.94e-03  -5.5 9.23e-03    -  1.00e+00 1.00e+00h  1
8  2.8826279e+00 4.62e-06 5.64e-04  -7.1 4.75e-03    -  1.00e+00 1.00e+00h  1
9  2.8826337e+00 3.59e-07 8.53e-05  -8.6 1.29e-03    -  1.00e+00 1.00e+00h  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
10  2.8826350e+00 1.22e-08 6.12e-06 -11.0 2.44e-04    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 10

                                   (scaled)                 (unscaled)
Objective...............:   2.8826349981824162e+00    2.8826349981824162e+00
Dual infeasibility......:   6.1220783515845952e-06    6.1220783515845952e-06
Constraint violation....:   1.2166603280405752e-08    1.2166603280405752e-08
Complementarity.........:   3.1024515954374517e-08    3.1024515954374517e-08
Overall NLP error.......:   6.1220783515845952e-06    6.1220783515845952e-06


Number of objective function evaluations             = 12
Number of objective gradient evaluations             = 11
Number of equality constraint evaluations            = 12
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 11
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.120
Total CPU secs in NLP function evaluations           =      1.176

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0.38 s.
time spent in eval_jac_g: 1.37 s.
time spent in eval_h: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
Matrix<double>(
[[0,  -0.236616,  -0.388188,  -0.473495,  -0.510207,  -0.512364,  -0.49488,  -0.4645,  -0.418585,  -0.367457,  -0.314526,  -0.262394,  -0.213003,  -0.167726,  -0.127433,  -0.0925719,  -0.0632361,  -0.0392462,  -0.0202249,  -0.00566609,  0.00500598,  0.0123897,  0.0170705,  0.0195966,  0.0204624,  0.0201008,  0.0188797,  0.0171026,  0.0150133,  0.0128005,  0.0106049,  0.0085261,  0.00662962,  0.00495343,  0.00351407,  0.00231203,  0.00133638,  0.00056862,  -1.41739e-05,  -0.000436841,  -0.000724278,  -0.00090004,  -0.000985424,  -0.000998917,  -0.000955881,  -0.000868503,  -0.000745948,  -0.000594633,  -0.000418624,  -0.000220116,  0 ]
 [1,  0.976293,  0.913779,  0.827608,  0.729209,  0.626851,  0.525947,  0.429758,  0.341125,  0.262165,  0.193607,  0.135571,  0.0877175,  0.0493699,  0.0196217,  -0.00256879,  -0.0182999,  -0.0286627,  -0.0346932,  -0.0373396,  -0.0374415,  -0.0357207,  -0.0327805,  -0.0291099,  -0.0250936,  -0.0210225,  -0.0171074,  -0.0134912,  -0.0102619,  -0.00746389,  -0.00510821,  -0.00318178,  -0.00165482,  -0.000487061,  0.00036731,  0.000955864,  0.00132516,  0.00151884,  0.00157639,  0.00153252,  0.00141695,  0.00125454,  0.00106564,  0.000866611,  0.000670358,  0.000487049,  0.000324689,  0.000189713,  8.74969e-05,  2.27835e-05,  0 ]
 [0,  0.207686,  0.417196,  0.667083,  0.96154,  1.28403,  1.6015,  1.8935,  2.15907,  2.37597,  2.54325,  2.66541,  2.74997,  2.80534,  2.8395,  2.8592,  2.86967,  2.87471,  2.87684,  2.87764,  2.87797,  2.87827,  2.87868,  2.87921,  2.87981,  2.88041,  2.88095,  2.88142,  2.8818,  2.88208,  2.88229,  2.88243,  2.88252,  2.88257,  2.8826,  2.88262,  2.88262,  2.88263,  2.88263,  2.88263,  2.88263,  2.88263,  2.88263,  2.88263,  2.88263,  2.88263,  2.88263,  2.88263,  2.88263,  2.88263,  2.88263 ]]
)
Matrix<double>(
[[-0.188201,  0.223018,  0.549534,  0.788946,  0.943343,  0.999999,  1,  0.991294,  0.915101,  0.816517,  0.70662,  0.594013,  0.484993,  0.38384,  0.293192,  0.214401,  0.147854,  0.0932346,  0.0497499,  0.0163007,  -0.00837765,  -0.025608,  -0.036692,  -0.042854,  -0.0452043,  -0.0447191,  -0.0422315,  -0.0384327,  -0.0338794,  -0.0290055,  -0.0241363,  -0.0195039,  -0.0152629,  -0.0115046,  -0.00827138,  -0.00556801,  -0.00337246,  -0.00164445,  -0.000332599,  0.000620046,  0.00127172,  0.00167886,  0.00189393,  0.00196414,  0.00193065,  0.0018284,  0.00168615,  0.00152684,  0.001368,  0.00122231 ]]
)

*** glibc detected *** ./bin/vdp_multiple_shooting: corrupted double-linked list: 0x00000000029d1d70 ***
======= Backtrace: =========
/lib/x86_64-linux-gnu/libc.so.6(+0x72606)[0x2b50c4770606]
/lib/x86_64-linux-gnu/libc.so.6(+0x72a3d)[0x2b50c4770a3d]
/lib/x86_64-linux-gnu/libc.so.6(+0x73f38)[0x2b50c4771f38]
/lib/x86_64-linux-gnu/libc.so.6(cfree+0x6c)[0x2b50c477533c]
./bin/vdp_multiple_shooting(_ZN6CasADi19CRSSparsityInternalD0Ev+0x2e)[0x4b74fe]
./bin/vdp_multiple_shooting(_ZN6CasADi12SharedObject10count_downEv+0x20)[0x48c470]
./bin/vdp_multiple_shooting(_ZNSt6vectorIS_IN6CasADi11CRSSparsityESaIS1_EESaIS3_EED2Ev+0x4b)[0x47ef4b]
./bin/vdp_multiple_shooting(_ZN6CasADi10FXInternalD1Ev+0x3d)[0x535aad]
./bin/vdp_multiple_shooting(_ZN6CasADi18MXFunctionInternalD0Ev+0x9)[0x5633a9]
./bin/vdp_multiple_shooting(_ZN6CasADi12SharedObject10count_downEv+0x20)[0x48c470]
./bin/vdp_multiple_shooting(_ZN6CasADi14OptimalControl24MultipleShootingInternalD1Ev+0x6a)[0x483caa]
./bin/vdp_multiple_shooting(_ZN6CasADi14OptimalControl24MultipleShootingInternalD0Ev+0x9)[0x483d89]
./bin/vdp_multiple_shooting(_ZN6CasADi12SharedObject10count_downEv+0x20)[0x48c470]
./bin/vdp_multiple_shooting(main+0x17e8)[0x446c78]
/lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0xfd)[0x2b50c471cead]
./bin/vdp_multiple_shooting[0x448a15]
======= Memory map: ========
00400000-0063c000 r-xp 00000000 08:03 7061934                            /home/casadibot/slaves/trunktesterbot/full/source/build/bin/vdp_multiple_shooting
0083c000-00843000 rw-p 0023c000 08:03 7061934                            /home/casadibot/slaves/trunktesterbot/full/source/build/bin/vdp_multiple_shooting
01ff4000-031ed000 rw-p 00000000 00:00 0                                  [heap]
2b50c114f000-2b50c116e000 r-xp 00000000 08:01 4415501                    /lib/x86_64-linux-gnu/ld-2.13.so
2b50c116e000-2b50c1170000 rw-p 00000000 00:00 0 
2b50c136e000-2b50c136f000 r--p 0001f000 08:01 4415501                    /lib/x86_64-linux-gnu/ld-2.13.so
2b50c136f000-2b50c1370000 rw-p 00020000 08:01 4415501                    /lib/x86_64-linux-gnu/ld-2.13.so
2b50c1370000-2b50c1371000 rw-p 00000000 00:00 0 
2b50c1371000-2b50c19e1000 r-xp 00000000 08:01 524390                     /usr/local/lib/libipopt.so.1.8.1
2b50c19e1000-2b50c1be1000 ---p 00670000 08:01 524390                     /usr/local/lib/libipopt.so.1.8.1
2b50c1be1000-2b50c1cae000 rw-p 00670000 08:01 524390                     /usr/local/lib/libipopt.so.1.8.1
2b50c1cae000-2b50c1e8a000 rw-p 00000000 00:00 0 
2b50c1ead000-2b50c1eae000 rw-p 00000000 00:00 0 
2b50c1eae000-2b50c1fcf000 r-xp 00000000 08:01 2697829                    /usr/lib/libdmumps_seq-4.9.2.so
2b50c1fcf000-2b50c1fd1000 rw-p 00120000 08:01 2697829                    /usr/lib/libdmumps_seq-4.9.2.so
2b50c1fd1000-2b50c1fd3000 rw-p 00000000 00:00 0 
2b50c1fd3000-2b50c2010000 r-xp 00000000 08:01 524380                     /usr/local/lib/libcoinhsl.so.1.3.1
2b50c2010000-2b50c220f000 ---p 0003d000 08:01 524380                     /usr/local/lib/libcoinhsl.so.1.3.1
2b50c220f000-2b50c2210000 rw-p 0003c000 08:01 524380                     /usr/local/lib/libcoinhsl.so.1.3.1
2b50c2210000-2b50c23a3000 r-xp 00000000 08:01 524385                     /usr/local/lib/libcoinmumps.so.1.4.0
2b50c23a3000-2b50c25a2000 ---p 00193000 08:01 524385                     /usr/local/lib/libcoinmumps.so.1.4.0
2b50c25a2000-2b50c25a5000 rw-p 00192000 08:01 524385                     /usr/local/lib/libcoinmumps.so.1.4.0
2b50c25a5000-2b50c25a9000 rw-p 00000000 00:00 0 
2b50c25a9000-2b50c25f2000 r-xp 00000000 08:01 7709399                    /usr/local/lib/libcoinmetis.so.1.2.1
2b50c25f2000-2b50c27f1000 ---p 00049000 08:01 7709399                    /usr/local/lib/libcoinmetis.so.1.2.1
2b50c27f1000-2b50c27f2000 rw-p 00048000 08:01 7709399                    /usr/local/lib/libcoinmetis.so.1.2.1
2b50c27f2000-2b50c30fb000 r-xp 00000000 08:01 7848705                    /usr/lib/atlas-base/atlas/liblapack.so.3gf.0
2b50c30fb000-2b50c32fa000 ---p 00909000 08:01 7848705                    /usr/lib/atlas-base/atlas/liblapack.so.3gf.0
2b50c32fa000-2b50c32ff000 rw-p 00908000 08:01 7848705                    /usr/lib/atlas-base/atlas/liblapack.so.3gf.0
2b50c32ff000-2b50c340c000 rw-p 00000000 00:00 0 
2b50c340c000-2b50c3724000 r-xp 00000000 08:01 7848712                    /usr/lib/atlas-base/atlas/libblas.so.3gf.0
2b50c3724000-2b50c3924000 ---p 00318000 08:01 7848712                    /usr/lib/atlas-base/atlas/libblas.so.3gf.0
2b50c3924000-2b50c392c000 rw-p 00318000 08:01 7848712                    /usr/lib/atlas-base/atlas/libblas.so.3gf.0
2b50c392c000-2b50c392d000 rw-p 00000000 00:00 0 
2b50c392d000-2b50c392f000 r-xp 00000000 08:01 4415502                    /lib/x86_64-linux-gnu/libdl-2.13.so
2b50c392f000-2b50c3b2f000 ---p 00002000 08:01 4415502                    /lib/x86_64-linux-gnu/libdl-2.13.so
2b50c3b2f000-2b50c3b30000 r--p 00002000 08:01 4415502                    /lib/x86_64-linux-gnu/libdl-2.13.so
2b50c3b30000-2b50c3b31000 rw-p 00003000 08:01 4415502                    /lib/x86_64-linux-gnu/libdl-2.13.so
2b50c3b31000-2b50c3b48000 r-xp 00000000 08:01 4415497                    /lib/x86_64-linux-gnu/libpthread-2.13.so
2b50c3b48000-2b50c3d47000 ---p 00017000 08:01 4415497                    /lib/x86_64-linux-gnu/libpthread-2.13.so
2b50c3d47000-2b50c3d48000 r--p 00016000 08:01 4415497                    /lib/x86_64-linux-gnu/libpthread-2.13.so
2b50c3d48000-2b50c3d49000 rw-p 00017000 08:01 4415497                    /lib/x86_64-linux-gnu/libpthread-2.13.so
2b50c3d49000-2b50c3d4d000 rw-p 00000000 00:00 0 
2b50c3d4d000-2b50c3e38000 r-xp 00000000 08:01 7972393                    /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.16
2b50c3e38000-2b50c4038000 ---p 000eb000 08:01 7972393                    /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.16
2b50c4038000-2b50c4040000 r--p 000eb000 08:01 7972393                    /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.16
2b50c4040000-2b50c4042000 rw-p 000f3000 08:01 7972393                    /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.16
2b50c4042000-2b50c4058000 rw-p 00000000 00:00 0 
2b50c4058000-2b50c40d9000 r-xp 00000000 08:01 4415499                    /lib/x86_64-linux-gnu/libm-2.13.so
2b50c40d9000-2b50c42d8000 ---p 00081000 08:01 4415499                    /lib/x86_64-linux-gnu/libm-2.13.so
2b50c42d8000-2b50c42d9000 r--p 00080000 08:01 4415499                    /lib/x86_64-linux-gnu/libm-2.13.so
2b50c42d9000-2b50c42da000 rw-p 00081000 08:01 4415499                    /lib/x86_64-linux-gnu/libm-2.13.so
2b50c42da000-2b50c42e7000 r-xp 00000000 08:01 7972380                    /usr/lib/x86_64-linux-gnu/libgomp.so.1.0.0
2b50c42e7000-2b50c44e6000 ---p 0000d000 08:01 7972380                    /usr/lib/x86_64-linux-gnu/libgomp.so.1.0.0
2b50c44e6000-2b50c44e7000 rw-p 0000c000 08:01 7972380                    /usr/lib/x86_64-linux-gnu/libgomp.so.1.0.0
2b50c44e7000-2b50c44fc000 r-xp 00000000 08:01 4415517                    /lib/x86_64-linux-gnu/libgcc_s.so.1
2b50c44fc000-2b50c46fc000 ---p 00015000 08:01 4415517                    /lib/x86_64-linux-gnu/libgcc_s.so.1
2b50c46fc000-2b50c46fd000 rw-p 00015000 08:01 4415517                    /lib/x86_64-linux-gnu/libgcc_s.so.1
2b50c46fd000-2b50c46fe000 rw-p 00000000 00:00 0 
2b50c46fe000-2b50c4878000 r-xp 00000000 08:01 4415492                    /lib/x86_64-linux-gnu/libc-2.13.so
2b50c4878000-2b50c4a78000 ---p 0017a000 08:01 4415492                    /lib/x86_64-linux-gnu/libc-2.13.so
2b50c4a78000-2b50c4a7c000 r--p 0017a000 08:01 4415492                    /lib/x86_64-linux-gnu/libc-2.13.so
2b50c4a7c000-2b50c4a7d000 rw-p 0017e000 08:01 4415492                    /lib/x86_64-linux-gnu/libc-2.13.so
2b50c4a7d000-2b50c4a82000 rw-p 00000000 00:00 0 
2b50c4a82000-2b50c4abd000 r-xp 00000000 08:01 7697996                    /usr/lib/libmumps_common_seq-4.9.2.so
2b50c4abd000-2b50c4abe000 rw-p 0003b000 08:01 7697996                    /usr/lib/libmumps_common_seq-4.9.2.so
2b50c4abe000-2b50c4abf000 rw-p 00000000 00:00 0 
2b50c4abf000-2b50c4ad4000 r-xp 00000000 08:01 3088386                    /usr/lib/libpord_seq-4.9.2.so
2b50c4ad4000-2b50c4ad5000 rw-p 00014000 08:01 3088386                    /usr/lib/libpord_seq-4.9.2.so
2b50c4ad5000-2b50c4ad6000 rw-p 00000000 00:00 0 
2b50c4ad6000-2b50c4ade000 r-xp 00000000 08:01 7698296                    /usr/lib/libmpiseq_seq-4.9.2.so
2b50c4ade000-2b50c4adf000 rw-p 00007000 08:01 7698296                    /usr/lib/libmpiseq_seq-4.9.2.so
2b50c4adf000-2b50c4bf5000 r-xp 00000000 08:01 7972385                    /usr/lib/x86_64-linux-gnu/libgfortran.so.3.0.0
2b50c4bf5000-2b50c4df4000 ---p 00116000 08:01 7972385                    /usr/lib/x86_64-linux-gnu/libgfortran.so.3.0.0
2b50c4df4000-2b50c4df6000 rw-p 00115000 08:01 7972385                    /usr/lib/x86_64-linux-gnu/libgfortran.so.3.0.0
2b50c4df6000-2b50c4df7000 rw-p 00000000 00:00 0 
2b50c4df7000-2b50c4e2c000 r-xp 00000000 08:01 7972389                    /usr/lib/x86_64-linux-gnu/libquadmath.so.0.0.0
2b50c4e2c000-2b50c502c000 ---p 00035000 08:01 7972389                    /usr/lib/x86_64-linux-gnu/libquadmath.so.0.0.0
2b50c502c000-2b50c502d000 rw-p 00035000 08:01 7972389                    /usr/lib/x86_64-linux-gnu/libquadmath.so.0.0.0
2b50c502d000-2b50c502e000 rw-p 00000000 00:00 0 
2b50c502e000-2b50c5035000 r-xp 00000000 08:01 4415511                    /lib/x86_64-linux-gnu/librt-2.13.so
2b50c5035000-2b50c5234000 ---p 00007000 08:01 4415511                    /lib/x86_64-linux-gnu/librt-2.13.so
2b50c5234000-2b50c5235000 r--p 00006000 08:01 4415511                    /lib/x86_64-linux-gnu/librt-2.13.so
2b50c5235000-2b50c5236000 rw-p 00007000 08:01 4415511                    /lib/x86_64-linux-gnu/librt-2.13.so
2b50c5236000-2b50c523b000 rw-p 00000000 00:00 0 
2b50c52d9000-2b50c52da000 rw-p 00000000 00:00 0 
2b50c52da000-2b50c52db000 ---p 00000000 00:00 0 
2b50c52db000-2b50c54db000 rw-p 00000000 00:00 0 
2b50c54db000-2b50c54dc000 ---p 00000000 00:00 0 
2b50c54dc000-2b50c56dc000 rw-p 00000000 00:00 0 
2b50c56dc000-2b50c56dd000 ---p 00000000 00:00 0 
2b50c56dd000-2b50c58dd000 rw-p 00000000 00:00 0 
2b50c58dd000-2b50c58de000 ---p 00000000 00:00 0 
2b50c58de000-2b50c5ade000 rw-p 00000000 00:00 0 
2b50c5ade000-2b50c5adf000 ---p 00000000 00:00 0 
2b50c5adf000-2b50c5cdf000 rw-p 00000000 00:00 0 
2b50c5cdf000-2b50c5ce0000 ---p 00000000 00:00 0 
2b50c5ce0000-2b50c5ee0000 rw-p 00000000 00:00 0 
2b50c5ee0000-2b50c5ee1000 ---p 00000000 00:00 0 
2b50c5ee1000-2b50c60e1000 rw-p 00000000 00:00 0 
2b50c60e1000-2b50c60e2000 ---p 00000000 00:00 0 
2b50c60e2000-2b50c62e2000 rw-p 00000000 00:00 0 
2b50c62e2000-2b50c62e3000 ---p 00000000 00:00 0 
2b50c62e3000-2b50c64e3000 rw-p 00000000 00:00 0 
2b50c64e3000-2b50c64e4000 ---p 00000000 00:00 0 
2b50c64e4000-2b50c66e4000 rw-p 00000000 00:00 0 
2b50c66e4000-2b50c66e5000 ---p 00000000 00:00 0 
2b50c66e5000-2b50c68e5000 rw-p 00000000 00:00 0 
2b50c68e5000-2b50c68e6000 ---p 00000000 00:00 0 
2b50c68e6000-2b50c6ae6000 rw-p 00000000 00:00 0 
2b50c6ae6000-2b50c6ae7000 ---p 00000000 00:00 0 
2b50c6ae7000-2b50c6ce7000 rw-p 00000000 00:00 0 
2b50c6ce7000-2b50c6ce8000 ---p 00000000 00:00 0 
2b50c6ce8000-2b50c6ee8000 rw-p 00000000 00:00 0 
2b50c6ee8000-2b50c6ee9000 ---p 00000000 00:00 0 
2b50c6ee9000-2b50c70e9000 rw-p 00000000 00:00 0 
2b50c8000000-2b50c802a000 rw-p 00000000 00:00 0 
2b50c802a000-2b50cc000000 ---p 00000000 00:00 0 
2b50cc000000-2b50cc044000 rw-p 00000000 00:00 0 
2b50cc044000-2b50d0000000 ---p 00000000 00:00 0 
2b50d0000000-2b50d0021000 rw-p 00000000 00:00 0 
2b50d0021000-2b50d4000000 ---p 00000000 00:00 0 
2b50d4000000-2b50d4021000 rw-p 00000000 00:00 0 
2b50d4021000-2b50d8000000 ---p 00000000 00:00 0 
2b50d8000000-2b50d8021000 rw-p 00000000 00:00 0 
2b50d8021000-2b50dc000000 ---p 00000000 00:00 0 
7fff6e3d7000-7fff6e3f8000 rw-p 00000000 00:00 0                          [stack]
7fff6e3ff000-7fff6e400000 r-xp 00000000 00:00 0                          [vdso]
ffffffffff600000-ffffffffff601000 r-xp 00000000 00:00 0                  [vsyscall]

==============================
09. ipopt_nl.cpp
10. propagating_sparsity.cpp
11. rocket_ipopt.cpp
12. weak_references.cpp
13. det_minor_mx.cpp
Ran 13 tests, 2 fails.
make: *** [examples_code_cpp] Error 1

```