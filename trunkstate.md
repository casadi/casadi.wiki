The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [7c8f9acf3dff9f880447cb844dd9ca05ae13e113](https://github.com/casadi/casadi/commit/7c8f9acf3dff9f880447cb844dd9ca05ae13e113), changelist ebd5bb5, 9671f43, cb7cab4, 1a66f73, 9d6cca0, 609c4ad, f838737, 54d2830, 7c8f9ac. 
 Here's the log file for step 'test plugins': 
```
Couldn't import dot_parser, loading of dot files will not be possible.
Testing:  LinearSolver lapacklu
Testing:  LinearSolver lapackqr
Testing:  Integrator cvodes
Testing:  Integrator idas
Testing:  ImplicitFunction kinsol
Testing:  NlpSolver ipopt
Testing:  QpSolver qpoases
Testing:  NlpSolver knitro
Testing:  QpSolver cplex
Testing:  LinearSolver csparse
Testing:  LinearSolver csparsecholesky
Testing:  SdpSolver dsdp
Testing:  QpSolver ooqp
Testing:  NlpSolver worhp
Testing:  QpSolver sqic
Testing:  StabilizedQpSolver sqic
Testing:  NlpSolver snopt
Testing:  DpleSolver slicot
Testing:  XmlFile tinyxml
Traceback (most recent call last):
  File "<string>", line 1, in <module>
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/tools/__init__.py", line 38, in loadAllCompiledPlugins
    getattr(casadi,cls).loadPlugin(name)
AttributeError: 'module' object has no attribute 'XmlFile'

```
