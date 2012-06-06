The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 184755077b7d507885b304ce862545287a2cd739, 2754, 2755]. 
Here's the log file for step 'commit': 
```
Skipped 'dev_compile.sh'
U    test/python/nlp.py
U    test/python/matrix.py
U    test/python/mx.py
U    interfaces/worhp/worhp_solver.hpp
U    interfaces/worhp/worhp_internal.hpp
U    interfaces/worhp/worhp_internal.cpp
U    casadi/casadi_math.hpp
U    casadi/mx/mx_tools.cpp
U    casadi/mx/mx_tools.hpp
U    casadi/mx/mx.cpp
U    casadi/sx/sx_tools.hpp
U    casadi/sx/symbolic_sx.hpp
U    casadi/sx/binary_sx.hpp
U    casadi/sx/sx.cpp
U    casadi/sx/sx_tools.cpp
U    casadi/sx/unary_sx.hpp
U    casadi/matrix/matrix_tools.cpp
U    casadi/matrix/matrix_impl.hpp
U    casadi/casadi_calculus.hpp
U    casadi/fx/sx_function_internal.hpp
U    casadi/fx/fx.cpp
U    casadi/fx/fx_internal.hpp
U    casadi/fx/mx_function_internal.hpp
U    casadi/fx/sx_function_internal.cpp
U    casadi/fx/fx_internal.cpp
U    casadi/fx/fx.hpp
U    casadi/fx/x_function_internal.hpp
U    casadi/fx/mx_function_internal.cpp
U    nonlinear_programming/lifted_sqp_internal.cpp
U    experimental/joel/shallow_water_lifted_newton.cpp
U    optimal_control/ocp_tools.cpp
U    optimal_control/symbolic_ocp.cpp
Skipped 'cmake_modules/check_sundials_version.cpp'
U    examples/python/vdp_multiple_shooting.py
G   .
Updated to revision 2755.
Summary of conflicts:
Skipped paths: 2
--- Merging r2751 through r2755 into '.':
U    casadi/casadi_math.hpp
U    casadi/mx/mx.cpp
U    casadi/sx/symbolic_sx.hpp
Conflict discovered in 'casadi/sx/sx.cpp'.
Select: (p) postpone, (df) diff-full, (e) edit,
        (mc) mine-conflict, (tc) theirs-conflict,
        (s) show all options: svn: Can't read stdin: End of file found
svn: Error reading spooled REPORT request response
svn: Commit failed (details follow):
svn: Aborting commit: '/home/casadibot/slaves/trunktesterbot/full/source/dev_compile.sh' remains in conflict
U    test/python/nlp.py
U    test/python/matrix.py
U    test/python/mx.py
U    interfaces/worhp/worhp_solver.hpp
U    interfaces/worhp/worhp_internal.hpp
U    interfaces/worhp/worhp_internal.cpp
Conflict discovered in 'casadi/casadi_math.hpp'.
Select: (p) postpone, (df) diff-full, (e) edit,
        (mc) mine-conflict, (tc) theirs-conflict,
        (s) show all options: svn: Can't read stdin: End of file found

