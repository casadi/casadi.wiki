The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [e59ec4d6d8e7a08792a57dd5cf85aa7b19cfeb6d](https://github.com/casadi/casadi/commit/e59ec4d6d8e7a08792a57dd5cf85aa7b19cfeb6d), changelist 4ffed13, 74f8cc4, 3ff2ec5, 72c4cb3, 68b3e04, 20799a5, 3d9e1dd, bc6422d, 54bcde3, 2506eb5, 5551d03, 40d5e77, bfa88c1, fde0765, 7d52c20, f7f3939, e59ec4d. 
 Here's the log file for step 'all_1': 
```
[  0%] Linting casadi_sdqpsolver_sdp
[  0%] Built target lint_casadi_sdqpsolver_sdp
[  0%] Linting casadi_linearsolver_lapackqr
[  0%] Built target lint_casadi_linearsolver_lapackqr
[  0%] Linting casadi_core
[  0%] Built target lint_casadi_core
[  0%] Linting casadi_implicitfunction_kinsol
[  0%] Built target lint_casadi_implicitfunction_kinsol
[  0%] Linting casadi_nlpsolver_ipopt
[  0%] Built target lint_casadi_nlpsolver_ipopt
[  0%] Linting casadi_qpsolver_qpoases
[  0%] Built target lint_casadi_qpsolver_qpoases
[ 50%] Linting casadi_nlpsolver_knitro
knitro_interface.cpp:186:  Missing space before {  [whitespace/braces] [5]
Category 'whitespace/braces' errors found: 1
Total errors found: 1
make[3]: *** [casadi/interfaces/knitro/CMakeFiles/lint_casadi_nlpsolver_knitro] Error 1
make[2]: *** [casadi/interfaces/knitro/CMakeFiles/lint_casadi_nlpsolver_knitro.dir/all] Error 2
make[1]: *** [casadi/CMakeFiles/lint.dir/rule] Error 2
make: *** [lint] Error 2

```
