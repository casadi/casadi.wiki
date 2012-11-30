The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was f6c6270, ed6b7ed, aa72bb5, 53383c1, 696a2e8, 8e878b3, 5a439a6, ba4ac0f, 647d2fd, 6997371. 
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
In python, integration.py failed:
==============================
returncode:  1
Will test these integrators:
CVodesIntegrator  :  ['ode']
IdasIntegrator  :  ['dae', 'ode']
CollocationIntegrator  :  ['dae', 'ode']
Extensive integrator tests
CVodesIntegrator
IdasIntegrator
Bug that appears when rhs contains repeats
CasADi log message: In "IntegratorInternal::init" --- Integrator dimensions: nx=3, nz=0, nq=0, np=1
CasADi log message: In "IntegratorInternal::spEvaluate" --- begin
CasADi log message: In "IntegratorInternal::spEvaluate" --- end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::getDerivative" --- begin
CasADi log message: In "IntegratorInternal::getAugmented" --- call
CasADi log message: In "IntegratorInternal::getAugmentedGen" --- begin
CasADi log message: In "IntegratorInternal::getAugmentedGen" --- end
CasADi log message: In "IntegratorInternal::init" --- Integrator dimensions: nx=6, nz=0, nq=0, np=2
CasADi log message: In "IntegratorInternal::getDerivative" --- end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::init" --- Integrator dimensions: nx=3, nz=0, nq=0, np=1
CasADi log message: In "IntegratorInternal::spEvaluate" --- begin
CasADi log message: In "IntegratorInternal::spEvaluate" --- end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::getDerivative" --- begin
CasADi log message: In "IntegratorInternal::getAugmented" --- call
CasADi log message: In "IntegratorInternal::getAugmentedGen" --- begin
CasADi log message: In "IntegratorInternal::getAugmentedGen" --- end
CasADi log message: In "IntegratorInternal::init" --- Integrator dimensions: nx=6, nz=0, nq=0, np=2
CasADi log message: In "IntegratorInternal::getDerivative" --- end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
[[ -3.24185123e-13   0.00000000e+00   0.00000000e+00]
 [ -7.73825448e-14   0.00000000e+00   0.00000000e+00]
 [ -2.65765987e-09   0.00000000e+00   0.00000000e+00]]
CVodes integration: evaluation
CVodes integration: evaluation with MXFunction indirection
CVodes integration: evaluation time offset
former glibc error
CVodes integration: hessian to p: fwd-over-adjoint on integrator
CVodes integration: hessian to p: Jacobian of integrator.jacobian
CVodes integration: hessian to p: Jacobian of integrator.jacobian indirect
CVodes integration: hessian to p in an MX tree
-54.6937
CVodes integration: hessian to p in an MX tree
hessian
regression check for issue 92
jac= 2.32194e-07
regression check for issue 92
[2.71829,1.71829]
[2.71831,0]
regression check for issue 92
[2.71828,2.71828]
[2.71828,0]
CVodes integration: jacobian to q0
CVodes integration: jacobian to p
Linear ODE
CasADi log message: In "IntegratorInternal::init" --- Integrator dimensions: nx=3, nz=0, nq=0, np=9
CasADi log message: In "IntegratorInternal::spEvaluate" --- begin
CasADi log message: In "IntegratorInternal::spEvaluate" --- end
CasADi log message: In "IntegratorInternal::getDerivative" --- begin
CasADi log message: In "IntegratorInternal::getAugmented" --- call
CasADi log message: In "IntegratorInternal::getAugmentedGen" --- begin
CasADi log message: In "IntegratorInternal::getAugmentedGen" --- end
CasADi log message: In "IntegratorInternal::init" --- Integrator dimensions: nx=12, nz=0, nq=0, np=36
CasADi log message: In "IntegratorInternal::getDerivative" --- end
Using live variables: work array is 34 instead of 41
CasADi log message: MXFunctionInternal::init end
CasADi log message: In "IntegratorInternal::spEvaluate" --- begin
CasADi log message: In "IntegratorInternal::spEvaluate" --- end
Using live variables: work array is 34 instead of 41
CasADi log message: MXFunctionInternal::init end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: MXFunctionInternal::evaluate begin
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: MXFunctionInternal::evaluate evaluated forward
CasADi log message: MXFunctionInternal::evaluate end
CasADi log message: MXFunctionInternal::evaluate begin
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: MXFunctionInternal::evaluate evaluated forward
CasADi log message: MXFunctionInternal::evaluate end
Mathieu ODE
CasADi log message: In "IntegratorInternal::init" --- Integrator dimensions: nx=2, nz=0, nq=0, np=3
CasADi log message: In "IntegratorInternal::spEvaluate" --- begin
CasADi log message: In "IntegratorInternal::spEvaluate" --- end
CasADi log message: In "IntegratorInternal::getDerivative" --- begin
CasADi log message: In "IntegratorInternal::getAugmented" --- call
CasADi log message: In "IntegratorInternal::getAugmentedGen" --- begin
CasADi log message: In "IntegratorInternal::getAugmentedGen" --- end
CasADi log message: In "IntegratorInternal::init" --- Integrator dimensions: nx=6, nz=0, nq=0, np=9
CasADi log message: In "IntegratorInternal::getDerivative" --- end
Using live variables: work array is 26 instead of 33
CasADi log message: MXFunctionInternal::init end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
[[ 0.62528701]
 [-0.43405208]]
Nonlinear ODE sys
CasADi log message: In "IntegratorInternal::init" --- Integrator dimensions: nx=2, nz=0, nq=0, np=1
CasADi log message: In "IntegratorInternal::spEvaluate" --- begin
CasADi log message: In "IntegratorInternal::spEvaluate" --- end
CasADi log message: In "IntegratorInternal::getDerivative" --- begin
CasADi log message: In "IntegratorInternal::getAugmented" --- call
CasADi log message: In "IntegratorInternal::getAugmentedGen" --- begin
CasADi log message: In "IntegratorInternal::getAugmentedGen" --- end
CasADi log message: In "IntegratorInternal::init" --- Integrator dimensions: nx=6, nz=0, nq=0, np=3
CasADi log message: In "IntegratorInternal::getDerivative" --- end
Using live variables: work array is 24 instead of 31
CasADi log message: MXFunctionInternal::init end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
1.1368
0.607234
CasADi log message: MXFunctionInternal::evaluate begin
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: MXFunctionInternal::evaluate evaluated forward
CasADi log message: MXFunctionInternal::evaluate end
CasADi log message: In "IntegratorInternal::spEvaluate" --- begin
CasADi log message: In "IntegratorInternal::spEvaluate" --- end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::getDerivative" --- begin
CasADi log message: In "IntegratorInternal::getAugmented" --- call
CasADi log message: In "IntegratorInternal::getAugmentedGen" --- begin
CasADi log message: In "IntegratorInternal::getAugmentedGen" --- end
CasADi log message: In "IntegratorInternal::init" --- Integrator dimensions: nx=4, nz=0, nq=0, np=2
CasADi log message: In "IntegratorInternal::getDerivative" --- end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::spEvaluate" --- begin
CasADi log message: In "IntegratorInternal::spEvaluate" --- end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::spEvaluate" --- begin
CasADi log message: In "IntegratorInternal::spEvaluate" --- end
Using live variables: work array is 18 instead of 25
CasADi log message: MXFunctionInternal::init end
CasADi log message: MXFunctionInternal::evaluate begin
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: MXFunctionInternal::evaluate evaluated forward
CasADi log message: MXFunctionInternal::evaluate end
CasADi log message: In "IntegratorInternal::spEvaluate" --- begin
CasADi log message: In "IntegratorInternal::spEvaluate" --- end
CasADi log message: In "IntegratorInternal::spEvaluate" --- begin
CasADi log message: In "IntegratorInternal::spEvaluate" --- end
CasADi log message: MXFunctionInternal::evaluate begin
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::getDerivative" --- begin
CasADi log message: In "IntegratorInternal::getAugmented" --- call
CasADi log message: In "IntegratorInternal::getAugmentedGen" --- begin
CasADi log message: In "IntegratorInternal::getAugmentedGen" --- end
CasADi log message: In "IntegratorInternal::init" --- Integrator dimensions: nx=8, nz=0, nq=0, np=4
CasADi log message: In "IntegratorInternal::getDerivative" --- end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: MXFunctionInternal::evaluate evaluated forward
CasADi log message: MXFunctionInternal::evaluate end
CasADi log message: MXFunctionInternal::evaluate begin
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: MXFunctionInternal::evaluate evaluated forward
CasADi log message: MXFunctionInternal::evaluate end
CasADi log message: MXFunctionInternal::evaluate begin
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: In "IntegratorInternal::reset" --- begin
CasADi log message: In "IntegratorInternal::reset" --- end
CasADi log message: CVODES::integrate begin
CasADi log message: CVODES::integrate end
CasADi log message: MXFunctionInternal::evaluate evaluated forward
CasADi log message: MXFunctionInternal::evaluate end
[[ 0.          0.02704959]
 [ 0.          0.23082395]]
[[ 0.          0.        ]
 [ 0.          0.19488495]
 [ 0.          0.        ]
 [ 0.          1.1346571 ]]
parametrizeTime

F.....................
======================================================================
FAIL: test_X (__main__.Integrationtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "integration.py", line 140, in test_X
    self.checkfx(integrator,fs,gradient=False,hessian=False,sens_der=False,digits=7,failmessage="%s: %s => %s, %s => %s, explicit (%s) tstart = %f" % (Integrator.__name__,str(din),str(dout),str(rdin),str(rdout),str(solution),tstart),verbose=False)
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 233, in checkfx
    self.checkarray(trial.output(i),solution.output(i),"",digits=digits,failmessage=failmessage+": "+message)
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 127, in checkarray
    self.assertAlmostEqual(zt[i,j],zr[i,j],digits,"In %s: %s evaluation error.\n %s <->\n %s\n at elem(%d,%d): " % (name,failmessage,str(zt),str(zr), i,j, ))
  File "/home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py", line 81, in assertAlmostEqual
    unittest.TestCase.assertAlmostEqual(self,first,second,places=places,msg=msg)
AssertionError: In : IdasIntegrator: {'x': x, 't': t} => {'ode': (x*t)}, {} => {}, explicit ({'xf': (13.8046*x)}) tstart = 0.200000: output(0) evaluation error.
 98.0125 <->
 98.0125
 at elem(0,0):  9.8012476721076325e+01 <-> 9.8012476869065509e+01

----------------------------------------------------------------------
Ran 22 tests in 2.243s

FAILED (failures=1)

==============================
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
Ran 17 tests, 1 fails.
make: *** [unittests_py] Error 1

```
