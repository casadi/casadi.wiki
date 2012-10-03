The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 79da91eb40bc7ed1674277a22381cf1bc940d9ac, 3133, 3134, 3135, 3136, 3137, 3138]. 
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
In ../documentation/examples/misc, dotdraw.py failed:
==============================
returncode:  1
(sin(((a*((a*a)*(a*a)))+b))-(b/sqrt(fabs(sin(((a*((a*a)*(a*a)))+b))))))
casadi.tools.graph.dotdraw: no pylab detected, will not show drawing on screen.
casadi.tools.graph.dotdraw: no pylab detected, will not show drawing on screen.
casadi.tools.graph.dotdraw: no pylab detected, will not show drawing on screen.
casadi.tools.graph.dotdraw: no pylab detected, will not show drawing on screen.

Traceback (most recent call last):
File "dotdraw.py", line 58, in <module>
dotdraw(z)
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/tools/graph/graph.py", line 521, in dotdraw
dotgraph(s,direction=direction).write_ps("temp.ps")
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/tools/graph/graph.py", line 460, in dotgraph
dep, invdep = dependencyGraph(s,{},{})
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/tools/graph/graph.py", line 67, in dependencyGraph
addDependencies(s,getDeps(s),dep = dep,invdep = invdep)
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/tools/graph/graph.py", line 58, in addDependencies
dependencyGraph(slave,dep = dep,invdep = invdep)
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/tools/graph/graph.py", line 67, in dependencyGraph
addDependencies(s,getDeps(s),dep = dep,invdep = invdep)
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/tools/graph/graph.py", line 58, in addDependencies
dependencyGraph(slave,dep = dep,invdep = invdep)
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/tools/graph/graph.py", line 67, in dependencyGraph
addDependencies(s,getDeps(s),dep = dep,invdep = invdep)
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/tools/graph/graph.py", line 58, in addDependencies
dependencyGraph(slave,dep = dep,invdep = invdep)
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/tools/graph/graph.py", line 67, in dependencyGraph
addDependencies(s,getDeps(s),dep = dep,invdep = invdep)
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/tools/graph/graph.py", line 58, in addDependencies
dependencyGraph(slave,dep = dep,invdep = invdep)
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/tools/graph/graph.py", line 67, in dependencyGraph
addDependencies(s,getDeps(s),dep = dep,invdep = invdep)
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/tools/graph/graph.py", line 58, in addDependencies
dependencyGraph(slave,dep = dep,invdep = invdep)
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/tools/graph/graph.py", line 67, in dependencyGraph
addDependencies(s,getDeps(s),dep = dep,invdep = invdep)
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/tools/graph/graph.py", line 58, in addDependencies
dependencyGraph(slave,dep = dep,invdep = invdep)
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/tools/graph/graph.py", line 67, in dependencyGraph
addDependencies(s,getDeps(s),dep = dep,invdep = invdep)
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/tools/graph/graph.py", line 56, in addDependencies
addDependency(master,slave,dep = dep,invdep = invdep)
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/tools/graph/graph.py", line 49, in addDependency
if slave in invdep:
File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 11588, in __nonzero__
return _casadi.MX___nonzero__(self)
RuntimeError:  on line 102 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/mx/mx_node.cpp"
Can only determine truth value of a numeric MX.


==============================
22. callback.py
23. KinsolSolver.py
24. exacthessian.py
25. ipopt.py
26. LinearSolver.py
27. minmax.py
28. minmax.py
Ran 28 tests, 1 fails.
make: *** [examples_indoc_py] Error 1

