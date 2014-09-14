The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [50f9356b6b2a8bc3d16be94620231bf6f0601bb5](https://github.com/casadi/casadi/commit/50f9356b6b2a8bc3d16be94620231bf6f0601bb5), changelist e601cc6, 32500ee, 93ce00f, 50f9356. 
 Here's the log file for step 'all_1': 
```
[  0%] Linting casadi_sdqpsolver_sdp
[  0%] Built target lint_casadi_sdqpsolver_sdp
[  0%] Linting casadi_core
function/plugin_interface.hpp:118:  Line ends in whitespace.  Consider deleting these extra spaces.  [whitespace/end_of_line] [4]
Category 'whitespace/end_of_line' errors found: 1
Total errors found: 1
make[3]: *** [casadi/core/CMakeFiles/lint_casadi_core] Error 1
make[2]: *** [casadi/core/CMakeFiles/lint_casadi_core.dir/all] Error 2
make[1]: *** [casadi/CMakeFiles/lint.dir/rule] Error 2
make: *** [lint] Error 2

```
