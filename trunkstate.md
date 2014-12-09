The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [6258a490e6506ca73d63afd5c4d2644e199b1961](https://github.com/casadi/casadi/commit/6258a490e6506ca73d63afd5c4d2644e199b1961), changelist . 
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
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py", line 12869, in __iter__
    for k in self.nz:
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py", line 1013, in __iter__
    for k in range(len(self)):
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py", line 1010, in __len__
    return self.matrix.size()
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/__init__.py", line 197, in foo
    raise exc_info[1], None, exc_info[2].tb_next
RuntimeError: maximum recursion depth exceeded while calling a Python object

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
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py", line 12869, in __iter__
    for k in self.nz:
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py", line 1013, in __iter__
    for k in range(len(self)):
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py", line 1010, in __len__
    return self.matrix.size()
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/__init__.py", line 197, in foo
    raise exc_info[1], None, exc_info[2].tb_next
RuntimeError: maximum recursion depth exceeded while calling a Python object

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
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 66, in addDependencies
    dependencyGraph(slave,dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/graph/graph.py", line 70, in dependencyGraph
    addDependencies(s,list(s),dep = dep,invdep = invdep)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py", line 12869, in __iter__
    for k in self.nz:
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py", line 1013, in __iter__
    for k in range(len(self)):
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py", line 1010, in __len__
    return self.matrix.size()
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/__init__.py", line 197, in foo
    raise exc_info[1], None, exc_info[2].tb_next
RuntimeError: maximum recursion depth exceeded while calling a Python object

==============================
26. callback.py
27. KinsolSolver.py
28. NewtonImplicitSolver.py
29. NLPImplicitSolver.py
30. exacthessian.py
31. ipopt.py
32. LinearSolver.py
Ran 32 tests, 3 fails.
make: *** [examples_indoc_py] Error 1

```
