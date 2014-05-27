The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [04984bfc79b8002498f846b982cde21776c1669a](https://github.com/casadi/casadi/commit/04984bfc79b8002498f846b982cde21776c1669a), changelist 04984bf. 
 Here's the log file for step 'all_1': 
```
[  0%] Linting casadi_control
[  0%] Built target lint_casadi_control
[ 33%] Linting casadi_lapack_interface
[ 33%] Built target lint_casadi_lapack_interface
[ 33%] Linting casadi_core
casadi_calculus.hpp:795:  Missing space after ,  [whitespace/comma] [3]
Category 'whitespace/comma' errors found: 1
Total errors found: 1
make[3]: *** [casadi/core/CMakeFiles/lint_casadi_core] Error 1
make[2]: *** [casadi/core/CMakeFiles/lint_casadi_core.dir/all] Error 2
make[1]: *** [casadi/CMakeFiles/lint.dir/rule] Error 2
make: *** [lint] Error 2

```
