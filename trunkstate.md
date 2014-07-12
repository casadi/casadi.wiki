The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [39cacd5db00167951daa36692b4946c77287aef0](https://github.com/casadi/casadi/commit/39cacd5db00167951daa36692b4946c77287aef0), changelist f267087, 7d0f7ad, a66ef07, 60946a0, 8acafaf, 3d235c1, c873c08, f9fc51b, 4268287, 49691fd, 32b95da, cc9c8de, 353ebc8, 6bf9779, 45f9b31, 74ca881, 7cfbf78, f2d04b0, fe50b2a, 13e3d30, 30371e2, 03decd1, 8356e52, cc9fd69, ab5a29e, 0f6263e, eb9f996, 1a7a690, ed5a6a1, 1bbdd94, ee3ae35, 32dd917, 3212995, 8cce9ea, 32e8995, 3962551, b2ca666, d1aabb3, 5a79662, 9dfdf89, 2d9a523, aab4dd7, 992e56b, 6b699a4, 7857378, 22c586e, 8f01a9d, 573a3a8, eceb84a, e50b031, 0869ec2, 41c1e24, ece2727, 6667972, 974c023, 2cca3f2, 3060ec0, 3624807, 3744b0f, ccf8814, 85d8eee, edcddf0, fec90d1, 7074487, a2ce4e1, 7dccc20, 1113b78, 351110a, b7e6d0d, 8d4fbeb, f87693b, 682f852, b0899c8, e71496b, 4d98e65, 2c3ec8f, 2e70096, d0794b6, 39cacd5. 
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
In python, integration.py failed:
==============================
returncode:  1
Will test these integrators:
CVodesIntegrator  :  ['ode']
IdasIntegrator  :  ['dae', 'ode']
CollocationIntegrator  :  ['dae', 'ode']
OldCollocationIntegrator  :  ['dae', 'ode']
RKIntegrator  :  ['ode']
slow <function test_full at 0x2b44b276cc08>
slow <function test_tools at 0x2b44b276ccf8>
<function test_jac at 0x2b44b276cd70>
<function test_lsolvers at 0x2b44b276cde8>
<function test_X at 0x2b44b276ce60>
Extensive integrator tests
CVodesIntegrator
(['ode'], {'x': SX(x)}, {'ode': 0}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'xf': SX(x)}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x)} => {'ode': 0}, {} => {}, explicit ({'xf': SX(x)}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': 1}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'xf': SX((x+(tstart-tstart)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x)} => {'ode': 1}, {} => {}, explicit ({'xf': SX((x+(tstart-tstart)))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'xf': SX((x*exp((tstart-tstart))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {} => {}, explicit ({'xf': SX((x*exp((tstart-tstart))))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(t)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'xf': SX((x+((sq(tstart)/2)-(sq(tstart)/2))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(t)}, {} => {}, explicit ({'xf': SX((x+((sq(tstart)/2)-(sq(tstart)/2))))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX((x*t))}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'xf': SX((x*exp(((sq(tstart)/2)-(sq(tstart)/2)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX((x*t))}, {} => {}, explicit ({'xf': SX((x*exp(((sq(tstart)/2)-(sq(tstart)/2)))))}) tstart = 0.200000
(['ode'], {'x': SX(x), 'p': SX(p)}, {'ode': SX((x/p))}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'xf': SX((x*exp(((tstart-tstart)/p))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x), 'p': SX(p)} => {'ode': SX((x/p))}, {} => {}, explicit ({'xf': SX((x*exp(((tstart-tstart)/p))))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'quad': 0, 'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': 0}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x)} => {'quad': 0, 'ode': SX(x)}, {} => {}, explicit ({'qf': 0}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'quad': 1, 'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX((tstart-tstart))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x)} => {'quad': 1, 'ode': SX(x)}, {} => {}, explicit ({'qf': SX((tstart-tstart))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'quad': SX(x), 'ode': 0}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX((x*(tstart-tstart)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x)} => {'quad': SX(x), 'ode': 0}, {} => {}, explicit ({'qf': SX((x*(tstart-tstart)))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'quad': SX(x), 'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX((x*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x)} => {'quad': SX(x), 'ode': SX(x)}, {} => {}, explicit ({'qf': SX((x*(exp((tstart-tstart))-1)))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'quad': SX(t), 'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX(((sq(tstart)/2)-(sq(tstart)/2)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x), 't': SX(t)} => {'quad': SX(t), 'ode': SX(x)}, {} => {}, explicit ({'qf': SX(((sq(tstart)/2)-(sq(tstart)/2)))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'quad': SX((x*t)), 'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX((x*((exp((tstart-tstart))*(tstart-1))-(tstart-1))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x), 't': SX(t)} => {'quad': SX((x*t)), 'ode': SX(x)}, {} => {}, explicit ({'qf': SX((x*((exp((tstart-tstart))*(tstart-1))-(tstart-1))))}) tstart = 0.200000
(['ode'], {'x': SX(x), 'p': SX(p)}, {'quad': SX((x/p)), 'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX(((x*(exp((tstart-tstart))-1))/p))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x), 'p': SX(p)} => {'quad': SX((x/p)), 'ode': SX(x)}, {} => {}, explicit ({'qf': SX(((x*(exp((tstart-tstart))-1))/p))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'ode': 0}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX(rx)}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'ode': 0}, explicit ({'rxf': SX(rx)}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'ode': 1}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX(((rx+tstart)-tstart))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'ode': 1}, explicit ({'rxf': SX(((rx+tstart)-tstart))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'ode': SX(t)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX(((rx+(sq(tstart)/2))-(sq(tstart)/2)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'ode': SX(t)}, explicit ({'rxf': SX(((rx+(sq(tstart)/2))-(sq(tstart)/2)))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX((rx*exp((tstart-tstart))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'ode': SX(rx)}, explicit ({'rxf': SX((rx*exp((tstart-tstart))))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'ode': SX(x)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX((rx+(x*(exp((tstart-tstart))-1))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'ode': SX(x)}, explicit ({'rxf': SX((rx+(x*(exp((tstart-tstart))-1))))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'ode': SX((x*t))}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX((rx+(x*((exp((tstart-tstart))*(tstart-1))-(tstart-1)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'ode': SX((x*t))}, explicit ({'rxf': SX((rx+(x*((exp((tstart-tstart))*(tstart-1))-(tstart-1)))))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'ode': SX((rx*t))}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX((rx*exp(((sq(tstart)/2)-(sq(tstart)/2)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'ode': SX((rx*t))}, explicit ({'rxf': SX((rx*exp(((sq(tstart)/2)-(sq(tstart)/2)))))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'quad': 0, 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': 0}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'quad': 0, 'ode': SX(rx)}, explicit ({'rqf': 0}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'quad': 1, 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((tstart-tstart))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'quad': 1, 'ode': SX(rx)}, explicit ({'rqf': SX((tstart-tstart))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'quad': SX(rx), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((rx*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'quad': SX(rx), 'ode': SX(rx)}, explicit ({'rqf': SX((rx*(exp((tstart-tstart))-1)))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'quad': SX(x), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((x*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'quad': SX(x), 'ode': SX(rx)}, explicit ({'rqf': SX((x*(exp((tstart-tstart))-1)))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'quad': SX(t), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX(((sq(tstart)/2)-(sq(tstart)/2)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'quad': SX(t), 'ode': SX(rx)}, explicit ({'rqf': SX(((sq(tstart)/2)-(sq(tstart)/2)))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'quad': SX((x*t)), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((x*((exp((tstart-tstart))*(tstart-1))-(tstart-1))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'quad': SX((x*t)), 'ode': SX(rx)}, explicit ({'rqf': SX((x*((exp((tstart-tstart))*(tstart-1))-(tstart-1))))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'quad': SX((rx*t)), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((rx*((exp((tstart-tstart))*(tstart+1))-(tstart+1))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'quad': SX((rx*t)), 'ode': SX(rx)}, explicit ({'rqf': SX((rx*((exp((tstart-tstart))*(tstart+1))-(tstart+1))))}) tstart = 0.200000
(['ode'], {'x': SX(x), 'p': SX(p)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 'p': SX(p)}, {'quad': SX(p), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((p*(tstart-tstart)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x), 'p': SX(p)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 'p': SX(p)} => {'quad': SX(p), 'ode': SX(rx)}, explicit ({'rqf': SX((p*(tstart-tstart)))}) tstart = 0.200000
(['ode'], {'x': SX(x), 'p': SX(p)}, {'ode': SX(x)}, {'x': SX(x), 'rp': SX(rp), 'rx': SX(rx), 'p': SX(p)}, {'quad': SX(rp), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((rp*(tstart-tstart)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x), 'p': SX(p)} => {'ode': SX(x)}, {'x': SX(x), 'rp': SX(rp), 'rx': SX(rx), 'p': SX(p)} => {'quad': SX(rp), 'ode': SX(rx)}, explicit ({'rqf': SX((rp*(tstart-tstart)))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'ode': SX((rx*t))}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX((rx*exp(((sq(tstart)/2)-(sq(tstart)/2)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'ode': SX((rx*t))}, explicit ({'rxf': SX((rx*exp(((sq(tstart)/2)-(sq(tstart)/2)))))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'ode': SX((x*t))}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX((rx+(x*((exp((tstart-tstart))*(tstart-1))-(tstart-1)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'ode': SX((x*t))}, explicit ({'rxf': SX((rx+(x*((exp((tstart-tstart))*(tstart-1))-(tstart-1)))))}) tstart = 0.200000
(['dae'], {'x': SX(x), 'z': SX(z)}, {'alg': SX((-0.8*(z-x))), 'ode': SX(z), 'quad': SX(z)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX((x*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
(['dae'], {'x': SX(x), 'z': SX(z)}, {'alg': SX((-0.8*(z-x))), 'ode': SX(z)}, {'x': SX(x), 'z': SX(z), 'rx': SX(rx), 'rz': SX(rz)}, {'alg': SX((-0.7*(rz-rx))), 'ode': SX(rz), 'quad': SX(rz)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((rx*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
(['dae'], {'x': SX(x), 'z': SX(z)}, {'alg': SX((-0.8*(z-x))), 'ode': SX(z)}, {'x': SX(x), 'z': SX(z), 'rx': SX(rx), 'rz': SX(rz)}, {'alg': SX((-0.7*(rz-rx))), 'ode': SX(rz), 'quad': SX(z)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((x*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
(['ode'], {'x': SX([y_0, y_1]), 'p': SX(p)}, {'ode': SX([y_1, (p+sq(y_1))])}, {}, {}, {'p': SX(p), 'x0': SX([y_0, y_1])}, {'xf': SX([((((2*y_0)-log(((sq(y_1)/p)+1)))/2)-log(cos((atan((y_1/sqrt(p)))+(sqrt(p)*(tstart-tstart)))))), (sqrt(p)*tan((atan((y_1/sqrt(p)))+(sqrt(p)*(tstart-tstart)))))])}, {'p': 1.13, 'x0': array([ 1. ,  0.1])}, (0, 0.4))
CVodesIntegrator: {'x': SX([y_0, y_1]), 'p': SX(p)} => {'ode': SX([y_1, (p+sq(y_1))])}, {} => {}, explicit ({'xf': SX([((((2*y_0)-log(((sq(y_1)/p)+1)))/2)-log(cos((atan((y_1/sqrt(p)))+(sqrt(p)*(tstart-tstart)))))), (sqrt(p)*tan((atan((y_1/sqrt(p)))+(sqrt(p)*(tstart-tstart)))))])}) tstart = 0.000000
IdasIntegrator
(['ode'], {'x': SX(x)}, {'ode': 0}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'xf': SX(x)}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x)} => {'ode': 0}, {} => {}, explicit ({'xf': SX(x)}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(-x))), 'ode': SX(x)}, {} => {}, explicit ({'xf': SX(x)}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': 1}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'xf': SX((x+(tstart-tstart)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x)} => {'ode': 1}, {} => {}, explicit ({'xf': SX((x+(tstart-tstart)))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(1-x))), 'ode': SX(x)}, {} => {}, explicit ({'xf': SX((x+2.1))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'xf': SX((x*exp((tstart-tstart))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {} => {}, explicit ({'xf': SX((x*exp((tstart-tstart))))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {} => {}, explicit ({'xf': SX((8.16617*x))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(t)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'xf': SX((x+((sq(tstart)/2)-(sq(tstart)/2))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(t)}, {} => {}, explicit ({'xf': SX((x+((sq(tstart)/2)-(sq(tstart)/2))))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'alg': SX((-0.8*(t-x))), 'ode': SX(x)}, {} => {}, explicit ({'xf': SX((x+2.625))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX((x*t))}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'xf': SX((x*exp(((sq(tstart)/2)-(sq(tstart)/2)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX((x*t))}, {} => {}, explicit ({'xf': SX((x*exp(((sq(tstart)/2)-(sq(tstart)/2)))))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'alg': SX((-0.8*((x*t)-x))), 'ode': SX(x)}, {} => {}, explicit ({'xf': SX((13.8046*x))}) tstart = 0.200000
(['ode'], {'x': SX(x), 'p': SX(p)}, {'ode': SX((x/p))}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'xf': SX((x*exp(((tstart-tstart)/p))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x), 'p': SX(p)} => {'ode': SX((x/p))}, {} => {}, explicit ({'xf': SX((x*exp(((tstart-tstart)/p))))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x), 'p': SX(p)} => {'alg': SX((-0.8*((x/p)-x))), 'ode': SX(x)}, {} => {}, explicit ({'xf': SX((x*exp((2.1/p))))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'quad': 0, 'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': 0}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x)} => {'quad': 0, 'ode': SX(x)}, {} => {}, explicit ({'qf': 0}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x)} => {'quad': 0, 'ode': SX(x), 'alg': SX((-0.8*(x-x)))}, {} => {}, explicit ({'qf': SX(0)}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'quad': 1, 'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX((tstart-tstart))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x)} => {'quad': 1, 'ode': SX(x)}, {} => {}, explicit ({'qf': SX((tstart-tstart))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x)} => {'quad': 1, 'ode': SX(x), 'alg': SX((-0.8*(x-x)))}, {} => {}, explicit ({'qf': SX(2.1)}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'quad': SX(x), 'ode': 0}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX((x*(tstart-tstart)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x)} => {'quad': SX(x), 'ode': 0}, {} => {}, explicit ({'qf': SX((x*(tstart-tstart)))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x)} => {'quad': SX(x), 'ode': SX(x), 'alg': SX((-0.8*(-x)))}, {} => {}, explicit ({'qf': SX((2.1*x))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'quad': SX(x), 'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX((x*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x)} => {'quad': SX(x), 'ode': SX(x)}, {} => {}, explicit ({'qf': SX((x*(exp((tstart-tstart))-1)))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x)} => {'quad': SX(x), 'ode': SX(x), 'alg': SX((-0.8*(x-x)))}, {} => {}, explicit ({'qf': SX((7.16617*x))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'quad': SX(t), 'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX(((sq(tstart)/2)-(sq(tstart)/2)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x), 't': SX(t)} => {'quad': SX(t), 'ode': SX(x)}, {} => {}, explicit ({'qf': SX(((sq(tstart)/2)-(sq(tstart)/2)))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'quad': SX(t), 'ode': SX(x), 'alg': SX((-0.8*(x-x)))}, {} => {}, explicit ({'qf': SX(2.625)}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'quad': SX((x*t)), 'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX((x*((exp((tstart-tstart))*(tstart-1))-(tstart-1))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x), 't': SX(t)} => {'quad': SX((x*t)), 'ode': SX(x)}, {} => {}, explicit ({'qf': SX((x*((exp((tstart-tstart))*(tstart-1))-(tstart-1))))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'quad': SX((x*t)), 'ode': SX(x), 'alg': SX((-0.8*(x-x)))}, {} => {}, explicit ({'qf': SX((11.416*x))}) tstart = 0.200000
(['ode'], {'x': SX(x), 'p': SX(p)}, {'quad': SX((x/p)), 'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX(((x*(exp((tstart-tstart))-1))/p))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x), 'p': SX(p)} => {'quad': SX((x/p)), 'ode': SX(x)}, {} => {}, explicit ({'qf': SX(((x*(exp((tstart-tstart))-1))/p))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x), 'p': SX(p)} => {'quad': SX((x/p)), 'ode': SX(x), 'alg': SX((-0.8*(x-x)))}, {} => {}, explicit ({'qf': SX(((7.16617*x)/p))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'ode': 0}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX(rx)}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'ode': 0}, explicit ({'rxf': SX(rx)}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 'rz': SX(rx)} => {'alg': SX((-0.7*(-rx))), 'ode': SX(rx)}, explicit ({'rxf': SX(rx)}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'ode': 1}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX(((rx+tstart)-tstart))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'ode': 1}, explicit ({'rxf': SX(((rx+tstart)-tstart))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 'rz': SX(rx)} => {'alg': SX((-0.7*(1-rx))), 'ode': SX(rx)}, explicit ({'rxf': SX(((rx+2.3)-0.2))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'ode': SX(t)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX(((rx+(sq(tstart)/2))-(sq(tstart)/2)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'ode': SX(t)}, explicit ({'rxf': SX(((rx+(sq(tstart)/2))-(sq(tstart)/2)))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 't': SX(t), 'rz': SX(rx)} => {'alg': SX((-0.7*(t-rx))), 'ode': SX(rx)}, explicit ({'rxf': SX(((rx+2.645)-0.02))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX((rx*exp((tstart-tstart))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'ode': SX(rx)}, explicit ({'rxf': SX((rx*exp((tstart-tstart))))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 'rz': SX(rx)} => {'alg': SX((-0.7*(rx-rx))), 'ode': SX(rx)}, explicit ({'rxf': SX((8.16617*rx))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'ode': SX(x)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX((rx+(x*(exp((tstart-tstart))-1))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'ode': SX(x)}, explicit ({'rxf': SX((rx+(x*(exp((tstart-tstart))-1))))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 'rz': SX(rx)} => {'alg': SX((-0.7*(x-rx))), 'ode': SX(rx)}, explicit ({'rxf': SX((rx+(7.16617*x)))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'ode': SX((x*t))}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX((rx+(x*((exp((tstart-tstart))*(tstart-1))-(tstart-1)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'ode': SX((x*t))}, explicit ({'rxf': SX((rx+(x*((exp((tstart-tstart))*(tstart-1))-(tstart-1)))))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 't': SX(t), 'rz': SX(rx)} => {'alg': SX((-0.7*((x*t)-rx))), 'ode': SX(rx)}, explicit ({'rxf': SX((rx+(11.416*x)))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'ode': SX((rx*t))}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX((rx*exp(((sq(tstart)/2)-(sq(tstart)/2)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'ode': SX((rx*t))}, explicit ({'rxf': SX((rx*exp(((sq(tstart)/2)-(sq(tstart)/2)))))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 't': SX(t), 'rz': SX(rx)} => {'alg': SX((-0.7*((rx*t)-rx))), 'ode': SX(rx)}, explicit ({'rxf': SX((13.8046*rx))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'quad': 0, 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': 0}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'quad': 0, 'ode': SX(rx)}, explicit ({'rqf': 0}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 'rz': SX(rx)} => {'quad': 0, 'ode': SX(rx), 'alg': SX((-0.7*(rx-rx)))}, explicit ({'rqf': SX(0)}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'quad': 1, 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((tstart-tstart))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'quad': 1, 'ode': SX(rx)}, explicit ({'rqf': SX((tstart-tstart))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 'rz': SX(rx)} => {'quad': 1, 'ode': SX(rx), 'alg': SX((-0.7*(rx-rx)))}, explicit ({'rqf': SX(2.1)}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'quad': SX(rx), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((rx*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'quad': SX(rx), 'ode': SX(rx)}, explicit ({'rqf': SX((rx*(exp((tstart-tstart))-1)))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 'rz': SX(rx)} => {'quad': SX(rx), 'ode': SX(rx), 'alg': SX((-0.7*(rx-rx)))}, explicit ({'rqf': SX((7.16617*rx))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'quad': SX(x), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((x*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'quad': SX(x), 'ode': SX(rx)}, explicit ({'rqf': SX((x*(exp((tstart-tstart))-1)))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 'rz': SX(rx)} => {'quad': SX(x), 'ode': SX(rx), 'alg': SX((-0.7*(rx-rx)))}, explicit ({'rqf': SX((7.16617*x))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'quad': SX(t), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX(((sq(tstart)/2)-(sq(tstart)/2)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'quad': SX(t), 'ode': SX(rx)}, explicit ({'rqf': SX(((sq(tstart)/2)-(sq(tstart)/2)))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 't': SX(t), 'rz': SX(rx)} => {'quad': SX(t), 'ode': SX(rx), 'alg': SX((-0.7*(rx-rx)))}, explicit ({'rqf': SX(2.625)}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'quad': SX((x*t)), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((x*((exp((tstart-tstart))*(tstart-1))-(tstart-1))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'quad': SX((x*t)), 'ode': SX(rx)}, explicit ({'rqf': SX((x*((exp((tstart-tstart))*(tstart-1))-(tstart-1))))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 't': SX(t), 'rz': SX(rx)} => {'quad': SX((x*t)), 'ode': SX(rx), 'alg': SX((-0.7*(rx-rx)))}, explicit ({'rqf': SX((11.416*x))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'quad': SX((rx*t)), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((rx*((exp((tstart-tstart))*(tstart+1))-(tstart+1))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'quad': SX((rx*t)), 'ode': SX(rx)}, explicit ({'rqf': SX((rx*((exp((tstart-tstart))*(tstart+1))-(tstart+1))))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 't': SX(t), 'rz': SX(rx)} => {'quad': SX((rx*t)), 'ode': SX(rx), 'alg': SX((-0.7*(rx-rx)))}, explicit ({'rqf': SX((6.4994*rx))}) tstart = 0.200000
(['ode'], {'x': SX(x), 'p': SX(p)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 'p': SX(p)}, {'quad': SX(p), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((p*(tstart-tstart)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x), 'p': SX(p)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 'p': SX(p)} => {'quad': SX(p), 'ode': SX(rx)}, explicit ({'rqf': SX((p*(tstart-tstart)))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x), 'p': SX(p)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 'rz': SX(rx), 'p': SX(p)} => {'quad': SX(p), 'ode': SX(rx), 'alg': SX((-0.7*(rx-rx)))}, explicit ({'rqf': SX((2.1*p))}) tstart = 0.200000
(['ode'], {'x': SX(x), 'p': SX(p)}, {'ode': SX(x)}, {'x': SX(x), 'rp': SX(rp), 'rx': SX(rx), 'p': SX(p)}, {'quad': SX(rp), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((rp*(tstart-tstart)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x), 'p': SX(p)} => {'ode': SX(x)}, {'x': SX(x), 'rp': SX(rp), 'rx': SX(rx), 'p': SX(p)} => {'quad': SX(rp), 'ode': SX(rx)}, explicit ({'rqf': SX((rp*(tstart-tstart)))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x), 'p': SX(p)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'rp': SX(rp), 'rx': SX(rx), 'rz': SX(rx), 'p': SX(p), 'x': SX(x), 'z': SX(x)} => {'quad': SX(rp), 'ode': SX(rx), 'alg': SX((-0.7*(rx-rx)))}, explicit ({'rqf': SX((2.1*rp))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'ode': SX((rx*t))}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX((rx*exp(((sq(tstart)/2)-(sq(tstart)/2)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'ode': SX((rx*t))}, explicit ({'rxf': SX((rx*exp(((sq(tstart)/2)-(sq(tstart)/2)))))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 't': SX(t), 'rz': SX(rx)} => {'alg': SX((-0.7*((rx*t)-rx))), 'ode': SX(rx)}, explicit ({'rxf': SX((13.8046*rx))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'ode': SX((x*t))}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX((rx+(x*((exp((tstart-tstart))*(tstart-1))-(tstart-1)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'ode': SX((x*t))}, explicit ({'rxf': SX((rx+(x*((exp((tstart-tstart))*(tstart-1))-(tstart-1)))))}) tstart = 0.200000
IdasIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 't': SX(t), 'rz': SX(rx)} => {'alg': SX((-0.7*((x*t)-rx))), 'ode': SX(rx)}, explicit ({'rxf': SX((rx+(11.416*x)))}) tstart = 0.200000
(['dae'], {'x': SX(x), 'z': SX(z)}, {'alg': SX((-0.8*(z-x))), 'ode': SX(z), 'quad': SX(z)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX((x*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x), 'z': SX(z)} => {'alg': SX((-0.8*(z-x))), 'ode': SX(z), 'quad': SX(z)}, {} => {}, explicit ({'qf': SX((x*(exp((tstart-tstart))-1)))}) tstart = 0.200000
(['dae'], {'x': SX(x), 'z': SX(z)}, {'alg': SX((-0.8*(z-x))), 'ode': SX(z)}, {'x': SX(x), 'z': SX(z), 'rx': SX(rx), 'rz': SX(rz)}, {'alg': SX((-0.7*(rz-rx))), 'ode': SX(rz), 'quad': SX(rz)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((rx*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x), 'z': SX(z)} => {'alg': SX((-0.8*(z-x))), 'ode': SX(z)}, {'x': SX(x), 'z': SX(z), 'rx': SX(rx), 'rz': SX(rz)} => {'alg': SX((-0.7*(rz-rx))), 'ode': SX(rz), 'quad': SX(rz)}, explicit ({'rqf': SX((rx*(exp((tstart-tstart))-1)))}) tstart = 0.200000
(['dae'], {'x': SX(x), 'z': SX(z)}, {'alg': SX((-0.8*(z-x))), 'ode': SX(z)}, {'x': SX(x), 'z': SX(z), 'rx': SX(rx), 'rz': SX(rz)}, {'alg': SX((-0.7*(rz-rx))), 'ode': SX(rz), 'quad': SX(z)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((x*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': SX(x), 'z': SX(z)} => {'alg': SX((-0.8*(z-x))), 'ode': SX(z)}, {'x': SX(x), 'z': SX(z), 'rx': SX(rx), 'rz': SX(rz)} => {'alg': SX((-0.7*(rz-rx))), 'ode': SX(rz), 'quad': SX(z)}, explicit ({'rqf': SX((x*(exp((tstart-tstart))-1)))}) tstart = 0.200000
(['ode'], {'x': SX([y_0, y_1]), 'p': SX(p)}, {'ode': SX([y_1, (p+sq(y_1))])}, {}, {}, {'p': SX(p), 'x0': SX([y_0, y_1])}, {'xf': SX([((((2*y_0)-log(((sq(y_1)/p)+1)))/2)-log(cos((atan((y_1/sqrt(p)))+(sqrt(p)*(tstart-tstart)))))), (sqrt(p)*tan((atan((y_1/sqrt(p)))+(sqrt(p)*(tstart-tstart)))))])}, {'p': 1.13, 'x0': array([ 1. ,  0.1])}, (0, 0.4))
IdasIntegrator: {'x': SX([y_0, y_1]), 'p': SX(p)} => {'ode': SX([y_1, (p+sq(y_1))])}, {} => {}, explicit ({'xf': SX([((((2*y_0)-log(((sq(y_1)/p)+1)))/2)-log(cos((atan((y_1/sqrt(p)))+(sqrt(p)*(tstart-tstart)))))), (sqrt(p)*tan((atan((y_1/sqrt(p)))+(sqrt(p)*(tstart-tstart)))))])}) tstart = 0.000000
IdasIntegrator: {'x': SX([y_0, y_1]), 'z': SX([x_0, x_1]), 'p': SX(p)} => {'alg': SX([(-0.8*(y_1-x_0)), (-0.8*((p+sq(y_1))-x_1))]), 'ode': SX([x_0, x_1])}, {} => {}, explicit ({'xf': SX([((((2*y_0)-log(((sq(y_1)/p)+1)))/2)-log(cos((atan((y_1/sqrt(p)))+(0.4*sqrt(p)))))), (sqrt(p)*tan((atan((y_1/sqrt(p)))+(0.4*sqrt(p)))))])}) tstart = 0.000000
CollocationIntegrator
(['ode'], {'x': SX(x)}, {'ode': 0}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'xf': SX(x)}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x)} => {'ode': 0}, {} => {}, explicit ({'xf': SX(x)}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(-x))), 'ode': SX(x)}, {} => {}, explicit ({'xf': SX(x)}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': 1}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'xf': SX((x+(tstart-tstart)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x)} => {'ode': 1}, {} => {}, explicit ({'xf': SX((x+(tstart-tstart)))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(1-x))), 'ode': SX(x)}, {} => {}, explicit ({'xf': SX((x+2.1))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'xf': SX((x*exp((tstart-tstart))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {} => {}, explicit ({'xf': SX((x*exp((tstart-tstart))))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {} => {}, explicit ({'xf': SX((8.16617*x))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(t)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'xf': SX((x+((sq(tstart)/2)-(sq(tstart)/2))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(t)}, {} => {}, explicit ({'xf': SX((x+((sq(tstart)/2)-(sq(tstart)/2))))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'alg': SX((-0.8*(t-x))), 'ode': SX(x)}, {} => {}, explicit ({'xf': SX((x+2.625))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX((x*t))}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'xf': SX((x*exp(((sq(tstart)/2)-(sq(tstart)/2)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX((x*t))}, {} => {}, explicit ({'xf': SX((x*exp(((sq(tstart)/2)-(sq(tstart)/2)))))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'alg': SX((-0.8*((x*t)-x))), 'ode': SX(x)}, {} => {}, explicit ({'xf': SX((13.8046*x))}) tstart = 0.200000
(['ode'], {'x': SX(x), 'p': SX(p)}, {'ode': SX((x/p))}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'xf': SX((x*exp(((tstart-tstart)/p))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x), 'p': SX(p)} => {'ode': SX((x/p))}, {} => {}, explicit ({'xf': SX((x*exp(((tstart-tstart)/p))))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x), 'p': SX(p)} => {'alg': SX((-0.8*((x/p)-x))), 'ode': SX(x)}, {} => {}, explicit ({'xf': SX((x*exp((2.1/p))))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'quad': 0, 'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': 0}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x)} => {'quad': 0, 'ode': SX(x)}, {} => {}, explicit ({'qf': 0}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x)} => {'quad': 0, 'ode': SX(x), 'alg': SX((-0.8*(x-x)))}, {} => {}, explicit ({'qf': SX(0)}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'quad': 1, 'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX((tstart-tstart))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x)} => {'quad': 1, 'ode': SX(x)}, {} => {}, explicit ({'qf': SX((tstart-tstart))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x)} => {'quad': 1, 'ode': SX(x), 'alg': SX((-0.8*(x-x)))}, {} => {}, explicit ({'qf': SX(2.1)}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'quad': SX(x), 'ode': 0}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX((x*(tstart-tstart)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x)} => {'quad': SX(x), 'ode': 0}, {} => {}, explicit ({'qf': SX((x*(tstart-tstart)))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x)} => {'quad': SX(x), 'ode': SX(x), 'alg': SX((-0.8*(-x)))}, {} => {}, explicit ({'qf': SX((2.1*x))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'quad': SX(x), 'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX((x*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x)} => {'quad': SX(x), 'ode': SX(x)}, {} => {}, explicit ({'qf': SX((x*(exp((tstart-tstart))-1)))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x)} => {'quad': SX(x), 'ode': SX(x), 'alg': SX((-0.8*(x-x)))}, {} => {}, explicit ({'qf': SX((7.16617*x))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'quad': SX(t), 'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX(((sq(tstart)/2)-(sq(tstart)/2)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x), 't': SX(t)} => {'quad': SX(t), 'ode': SX(x)}, {} => {}, explicit ({'qf': SX(((sq(tstart)/2)-(sq(tstart)/2)))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'quad': SX(t), 'ode': SX(x), 'alg': SX((-0.8*(x-x)))}, {} => {}, explicit ({'qf': SX(2.625)}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'quad': SX((x*t)), 'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX((x*((exp((tstart-tstart))*(tstart-1))-(tstart-1))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x), 't': SX(t)} => {'quad': SX((x*t)), 'ode': SX(x)}, {} => {}, explicit ({'qf': SX((x*((exp((tstart-tstart))*(tstart-1))-(tstart-1))))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'quad': SX((x*t)), 'ode': SX(x), 'alg': SX((-0.8*(x-x)))}, {} => {}, explicit ({'qf': SX((11.416*x))}) tstart = 0.200000
(['ode'], {'x': SX(x), 'p': SX(p)}, {'quad': SX((x/p)), 'ode': SX(x)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX(((x*(exp((tstart-tstart))-1))/p))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x), 'p': SX(p)} => {'quad': SX((x/p)), 'ode': SX(x)}, {} => {}, explicit ({'qf': SX(((x*(exp((tstart-tstart))-1))/p))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x), 'p': SX(p)} => {'quad': SX((x/p)), 'ode': SX(x), 'alg': SX((-0.8*(x-x)))}, {} => {}, explicit ({'qf': SX(((7.16617*x)/p))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'ode': 0}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX(rx)}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'ode': 0}, explicit ({'rxf': SX(rx)}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 'rz': SX(rx)} => {'alg': SX((-0.7*(-rx))), 'ode': SX(rx)}, explicit ({'rxf': SX(rx)}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'ode': 1}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX(((rx+tstart)-tstart))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'ode': 1}, explicit ({'rxf': SX(((rx+tstart)-tstart))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 'rz': SX(rx)} => {'alg': SX((-0.7*(1-rx))), 'ode': SX(rx)}, explicit ({'rxf': SX(((rx+2.3)-0.2))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'ode': SX(t)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX(((rx+(sq(tstart)/2))-(sq(tstart)/2)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'ode': SX(t)}, explicit ({'rxf': SX(((rx+(sq(tstart)/2))-(sq(tstart)/2)))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 't': SX(t), 'rz': SX(rx)} => {'alg': SX((-0.7*(t-rx))), 'ode': SX(rx)}, explicit ({'rxf': SX(((rx+2.645)-0.02))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX((rx*exp((tstart-tstart))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'ode': SX(rx)}, explicit ({'rxf': SX((rx*exp((tstart-tstart))))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 'rz': SX(rx)} => {'alg': SX((-0.7*(rx-rx))), 'ode': SX(rx)}, explicit ({'rxf': SX((8.16617*rx))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'ode': SX(x)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX((rx+(x*(exp((tstart-tstart))-1))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'ode': SX(x)}, explicit ({'rxf': SX((rx+(x*(exp((tstart-tstart))-1))))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 'rz': SX(rx)} => {'alg': SX((-0.7*(x-rx))), 'ode': SX(rx)}, explicit ({'rxf': SX((rx+(7.16617*x)))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'ode': SX((x*t))}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX((rx+(x*((exp((tstart-tstart))*(tstart-1))-(tstart-1)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'ode': SX((x*t))}, explicit ({'rxf': SX((rx+(x*((exp((tstart-tstart))*(tstart-1))-(tstart-1)))))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 't': SX(t), 'rz': SX(rx)} => {'alg': SX((-0.7*((x*t)-rx))), 'ode': SX(rx)}, explicit ({'rxf': SX((rx+(11.416*x)))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'ode': SX((rx*t))}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX((rx*exp(((sq(tstart)/2)-(sq(tstart)/2)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'ode': SX((rx*t))}, explicit ({'rxf': SX((rx*exp(((sq(tstart)/2)-(sq(tstart)/2)))))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 't': SX(t), 'rz': SX(rx)} => {'alg': SX((-0.7*((rx*t)-rx))), 'ode': SX(rx)}, explicit ({'rxf': SX((13.8046*rx))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'quad': 0, 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': 0}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'quad': 0, 'ode': SX(rx)}, explicit ({'rqf': 0}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 'rz': SX(rx)} => {'quad': 0, 'ode': SX(rx), 'alg': SX((-0.7*(rx-rx)))}, explicit ({'rqf': SX(0)}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'quad': 1, 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((tstart-tstart))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'quad': 1, 'ode': SX(rx)}, explicit ({'rqf': SX((tstart-tstart))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 'rz': SX(rx)} => {'quad': 1, 'ode': SX(rx), 'alg': SX((-0.7*(rx-rx)))}, explicit ({'rqf': SX(2.1)}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'quad': SX(rx), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((rx*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'quad': SX(rx), 'ode': SX(rx)}, explicit ({'rqf': SX((rx*(exp((tstart-tstart))-1)))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 'rz': SX(rx)} => {'quad': SX(rx), 'ode': SX(rx), 'alg': SX((-0.7*(rx-rx)))}, explicit ({'rqf': SX((7.16617*rx))}) tstart = 0.200000
(['ode'], {'x': SX(x)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)}, {'quad': SX(x), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((x*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx)} => {'quad': SX(x), 'ode': SX(rx)}, explicit ({'rqf': SX((x*(exp((tstart-tstart))-1)))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 'rz': SX(rx)} => {'quad': SX(x), 'ode': SX(rx), 'alg': SX((-0.7*(rx-rx)))}, explicit ({'rqf': SX((7.16617*x))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'quad': SX(t), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX(((sq(tstart)/2)-(sq(tstart)/2)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'quad': SX(t), 'ode': SX(rx)}, explicit ({'rqf': SX(((sq(tstart)/2)-(sq(tstart)/2)))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 't': SX(t), 'rz': SX(rx)} => {'quad': SX(t), 'ode': SX(rx), 'alg': SX((-0.7*(rx-rx)))}, explicit ({'rqf': SX(2.625)}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'quad': SX((x*t)), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((x*((exp((tstart-tstart))*(tstart-1))-(tstart-1))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'quad': SX((x*t)), 'ode': SX(rx)}, explicit ({'rqf': SX((x*((exp((tstart-tstart))*(tstart-1))-(tstart-1))))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 't': SX(t), 'rz': SX(rx)} => {'quad': SX((x*t)), 'ode': SX(rx), 'alg': SX((-0.7*(rx-rx)))}, explicit ({'rqf': SX((11.416*x))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'quad': SX((rx*t)), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((rx*((exp((tstart-tstart))*(tstart+1))-(tstart+1))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'quad': SX((rx*t)), 'ode': SX(rx)}, explicit ({'rqf': SX((rx*((exp((tstart-tstart))*(tstart+1))-(tstart+1))))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 't': SX(t), 'rz': SX(rx)} => {'quad': SX((rx*t)), 'ode': SX(rx), 'alg': SX((-0.7*(rx-rx)))}, explicit ({'rqf': SX((6.4994*rx))}) tstart = 0.200000
(['ode'], {'x': SX(x), 'p': SX(p)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 'p': SX(p)}, {'quad': SX(p), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((p*(tstart-tstart)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x), 'p': SX(p)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 'p': SX(p)} => {'quad': SX(p), 'ode': SX(rx)}, explicit ({'rqf': SX((p*(tstart-tstart)))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x), 'p': SX(p)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 'rz': SX(rx), 'p': SX(p)} => {'quad': SX(p), 'ode': SX(rx), 'alg': SX((-0.7*(rx-rx)))}, explicit ({'rqf': SX((2.1*p))}) tstart = 0.200000
(['ode'], {'x': SX(x), 'p': SX(p)}, {'ode': SX(x)}, {'x': SX(x), 'rp': SX(rp), 'rx': SX(rx), 'p': SX(p)}, {'quad': SX(rp), 'ode': SX(rx)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((rp*(tstart-tstart)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x), 'p': SX(p)} => {'ode': SX(x)}, {'x': SX(x), 'rp': SX(rp), 'rx': SX(rx), 'p': SX(p)} => {'quad': SX(rp), 'ode': SX(rx)}, explicit ({'rqf': SX((rp*(tstart-tstart)))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x), 'p': SX(p)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'rp': SX(rp), 'rx': SX(rx), 'rz': SX(rx), 'p': SX(p), 'x': SX(x), 'z': SX(x)} => {'quad': SX(rp), 'ode': SX(rx), 'alg': SX((-0.7*(rx-rx)))}, explicit ({'rqf': SX((2.1*rp))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'ode': SX((rx*t))}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX((rx*exp(((sq(tstart)/2)-(sq(tstart)/2)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'ode': SX((rx*t))}, explicit ({'rxf': SX((rx*exp(((sq(tstart)/2)-(sq(tstart)/2)))))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 't': SX(t), 'rz': SX(rx)} => {'alg': SX((-0.7*((rx*t)-rx))), 'ode': SX(rx)}, explicit ({'rxf': SX((13.8046*rx))}) tstart = 0.200000
(['ode'], {'x': SX(x), 't': SX(t)}, {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)}, {'ode': SX((x*t))}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rxf': SX((rx+(x*((exp((tstart-tstart))*(tstart-1))-(tstart-1)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x), 't': SX(t)} => {'ode': SX(x)}, {'x': SX(x), 'rx': SX(rx), 't': SX(t)} => {'ode': SX((x*t))}, explicit ({'rxf': SX((rx+(x*((exp((tstart-tstart))*(tstart-1))-(tstart-1)))))}) tstart = 0.200000
CollocationIntegrator: {'x': SX(x), 'z': SX(x), 't': SX(t)} => {'alg': SX((-0.8*(x-x))), 'ode': SX(x)}, {'x': SX(x), 'z': SX(x), 'rx': SX(rx), 't': SX(t), 'rz': SX(rx)} => {'alg': SX((-0.7*((x*t)-rx))), 'ode': SX(rx)}, explicit ({'rxf': SX((rx+(11.416*x)))}) tstart = 0.200000
(['dae'], {'x': SX(x), 'z': SX(z)}, {'alg': SX((-0.8*(z-x))), 'ode': SX(z), 'quad': SX(z)}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'qf': SX((x*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x), 'z': SX(z)} => {'alg': SX((-0.8*(z-x))), 'ode': SX(z), 'quad': SX(z)}, {} => {}, explicit ({'qf': SX((x*(exp((tstart-tstart))-1)))}) tstart = 0.200000
(['dae'], {'x': SX(x), 'z': SX(z)}, {'alg': SX((-0.8*(z-x))), 'ode': SX(z)}, {'x': SX(x), 'z': SX(z), 'rx': SX(rx), 'rz': SX(rz)}, {'alg': SX((-0.7*(rz-rx))), 'ode': SX(rz), 'quad': SX(rz)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((rx*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x), 'z': SX(z)} => {'alg': SX((-0.8*(z-x))), 'ode': SX(z)}, {'x': SX(x), 'z': SX(z), 'rx': SX(rx), 'rz': SX(rz)} => {'alg': SX((-0.7*(rz-rx))), 'ode': SX(rz), 'quad': SX(rz)}, explicit ({'rqf': SX((rx*(exp((tstart-tstart))-1)))}) tstart = 0.200000
(['dae'], {'x': SX(x), 'z': SX(z)}, {'alg': SX((-0.8*(z-x))), 'ode': SX(z)}, {'x': SX(x), 'z': SX(z), 'rx': SX(rx), 'rz': SX(rz)}, {'alg': SX((-0.7*(rz-rx))), 'ode': SX(rz), 'quad': SX(z)}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'rqf': SX((x*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CollocationIntegrator: {'x': SX(x), 'z': SX(z)} => {'alg': SX((-0.8*(z-x))), 'ode': SX(z)}, {'x': SX(x), 'z': SX(z), 'rx': SX(rx), 'rz': SX(rz)} => {'alg': SX((-0.7*(rz-rx))), 'ode': SX(rz), 'quad': SX(z)}, explicit ({'rqf': SX((x*(exp((tstart-tstart))-1)))}) tstart = 0.200000
(['ode'], {'x': SX([y_0, y_1]), 'p': SX(p)}, {'ode': SX([y_1, (p+sq(y_1))])}, {}, {}, {'p': SX(p), 'x0': SX([y_0, y_1])}, {'xf': SX([((((2*y_0)-log(((sq(y_1)/p)+1)))/2)-log(cos((atan((y_1/sqrt(p)))+(sqrt(p)*(tstart-tstart)))))), (sqrt(p)*tan((atan((y_1/sqrt(p)))+(sqrt(p)*(tstart-tstart)))))])}, {'p': 1.13, 'x0': array([ 1. ,  0.1])}, (0, 0.4))
CollocationIntegrator: {'x': SX([y_0, y_1]), 'p': SX(p)} => {'ode': SX([y_1, (p+sq(y_1))])}, {} => {}, explicit ({'xf': SX([((((2*y_0)-log(((sq(y_1)/p)+1)))/2)-log(cos((atan((y_1/sqrt(p)))+(sqrt(p)*(tstart-tstart)))))), (sqrt(p)*tan((atan((y_1/sqrt(p)))+(sqrt(p)*(tstart-tstart)))))])}) tstart = 0.000000
CollocationIntegrator: {'x': SX([y_0, y_1]), 'z': SX([x_0, x_1]), 'p': SX(p)} => {'alg': SX([(-0.8*(y_1-x_0)), (-0.8*((p+sq(y_1))-x_1))]), 'ode': SX([x_0, x_1])}, {} => {}, explicit ({'xf': SX([((((2*y_0)-log(((sq(y_1)/p)+1)))/2)-log(cos((atan((y_1/sqrt(p)))+(0.4*sqrt(p)))))), (sqrt(p)*tan((atan((y_1/sqrt(p)))+(0.4*sqrt(p)))))])}) tstart = 0.000000
OldCollocationIntegrator
(['ode'], {'x': SX(x)}, {'ode': 0}, {}, {}, {'p': SX(p), 'x0': SX(x), 'rp': SX(rp), 'rx0': SX(rx)}, {'xf': SX(x)}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
OldCollocationIntegrator: {'x': SX(x)} => {'ode': 0}, {} => {}, explicit ({'xf': SX(x)}) tstart = 0.200000
Test exact jacobian #536
IdasIntegrator
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solver_typeB': 'dense'}
res= 5.13197164764278568e-08 2.71692302727342083
Rres= 2.42934716787601701e-08 2.71692302727342083
{'nstepsB': 94.0, 'nsteps': 77.0, 'nlinsetupsB': 35.0, 'nlinsetups': 28.0}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solver_typeB': 'dense'}
res= 2.23992553394225524e-08 2.71692302727342083
Rres= 2.57336147946318761e-08 2.71692302727342083
{'nstepsB': 86.0, 'nsteps': 80.0, 'nlinsetupsB': 33.0, 'nlinsetups': 29.0}
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
res= 5.13197164764278568e-08 2.71692302727342083
Rres= 2.04061287867318697e-08 2.71692302727342083
{'nstepsB': 91.0, 'nsteps': 77.0, 'nlinsetupsB': 35.0, 'nlinsetups': 28.0}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
res= 2.23992553394225524e-08 2.71692302727342083
Rres= 1.96110110373126645e-08 2.71692302727342083
{'nstepsB': 87.0, 'nsteps': 80.0, 'nlinsetupsB': 31.0, 'nlinsetups': 29.0}
CVodesIntegrator
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solver_typeB': 'dense'}
res= 0.000331901018532754222 2.71692302727342083
Rres= 0.000439696834376501755 2.71692302727342083
{'nstepsB': 22.0, 'nsteps': 23.0, 'nlinsetupsB': 11.0, 'nlinsetups': 10.0}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solver_typeB': 'dense'}
res= 0.000331901018532754222 2.71692302727342083
Rres= 0.000439696834376501755 2.71692302727342083
{'nstepsB': 22.0, 'nsteps': 23.0, 'nlinsetupsB': 11.0, 'nlinsetups': 10.0}
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
res= 0.000331901018532754222 2.71692302727342083
Rres= 0.000430296172371225083 2.71692302727342083
{'nstepsB': 22.0, 'nsteps': 23.0, 'nlinsetupsB': 11.0, 'nlinsetups': 10.0}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
res= 0.000331901018532754222 2.71692302727342083
Rres= 0.000430296172371225083 2.71692302727342083
{'nstepsB': 22.0, 'nsteps': 23.0, 'nlinsetupsB': 11.0, 'nlinsetups': 10.0}
IdasIntegrator
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solver_typeB': 'dense'}
res= 3.15618833290898237e-08 2.71692302727342083
Rres= 1.10545737008749256e-08 2.71692302727342083
{'nstepsB': 124.0, 'nsteps': 81.0, 'nlinsetupsB': 27.0, 'nlinsetups': 28.0}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solver_typeB': 'dense'}
res= 6.40297219689500707e-08 2.71692302727342083
Rres= 2.19630313935681443e-08 2.71692302727342083
{'nstepsB': 91.0, 'nsteps': 83.0, 'nlinsetupsB': 36.0, 'nlinsetups': 29.0}
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
res= 3.15618833290898237e-08 2.71692302727342083
Rres= 2.57287746663337202e-08 2.71692302727342083
{'nstepsB': 89.0, 'nsteps': 81.0, 'nlinsetupsB': 30.0, 'nlinsetups': 28.0}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
res= 6.40297219689500707e-08 2.71692302727342083
Rres= 4.26159747490828522e-08 2.71692302727342083
{'nstepsB': 86.0, 'nsteps': 83.0, 'nlinsetupsB': 33.0, 'nlinsetups': 29.0}
CVodesIntegrator
Test different linear solvers
IdasIntegrator
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
CVodesIntegrator
IdasIntegrator
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
CVodesIntegrator
IdasIntegrator
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
CVodesIntegrator
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
IdasIntegrator
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
CVodesIntegrator
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
IdasIntegrator
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
CVodesIntegrator
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solver_typeB': 'dense'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'gmres', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'bcgstab', 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'iterative_solverB': 'tfqmr', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'iterative'}
f_options: {'linear_solver_type': 'dense'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'gmres'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'iterative_solver': 'bcgstab'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'iterative', 'use_preconditionerB': True, 'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'iterative_solver': 'tfqmr'} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}
f_options: {'linear_solver_type': 'user_defined', 'linear_solver': <class 'casadi.casadi_linearsolver_csparse.CSparse'>} , a_options: {'linear_solverB': <class 'casadi.casadi_linearsolver_csparse.CSparse'>, 'linear_solver_typeB': 'user_defined'}

test_X (__main__.Integrationtests) ... ERROR
test_bug_repeat (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_collocationPoints (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_eval (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_eval2 (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_eval_time_offset (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_full (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_glibcbug (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_hess3 (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_hess4 (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_hess5 (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_hess6 (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_hessian2D (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_issue535 (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_issue92 (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_issue92b (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_issue92c (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_jac (__main__.Integrationtests) ... ok
test_jac1 (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_jac2 (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_linear_system (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_lsolvers (__main__.Integrationtests) ... ok
test_mathieu_system (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_nl_system (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_tools (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'
test_tools_trivial (__main__.Integrationtests) ... skipped 'Ignoring memory_light tests (--ignore_memory_light)'

======================================================================
ERROR: test_X (__main__.Integrationtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "integration.py", line 508, in test_X
    integrator.setOption(options)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi_core.py", line 1972, in setOption
    return _casadi_core.OptionsFunctionality_setOption(self, *args)
RuntimeError:  on line 156 of file "/home/casadibot/slaves/linuxbot/full/source/casadi/core/options_functionality.cpp"
Option 'startup_integrator' expects a 'OT_STRING' type.
You supplied another type, possibly boolean.



----------------------------------------------------------------------
Ran 26 tests in 98.093s

FAILED (errors=1, skipped=23)

==============================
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
Ran 26 tests, 1 fails.
make: *** [unittests_py] Error 1

```
