The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [af6ec8ec934736582761c136f45faf64c59c52bc](https://github.com/casadi/casadi/commit/af6ec8ec934736582761c136f45faf64c59c52bc), changelist af6ec8e. 
 Here's the log file for step 'all_1': 
```
[ 25%] Linting casadi_control
[ 25%] Built target lint_casadi_control
[ 25%] Linting casadi_lapack_interface
[ 25%] Built target lint_casadi_lapack_interface
[ 25%] Linting casadi_symbolic
[ 25%] Built target lint_casadi_symbolic
[ 25%] Linting casadi_sundials_interface
[ 25%] Built target lint_casadi_sundials_interface
[ 25%] Linting casadi_ipopt_interface
[ 25%] Built target lint_casadi_ipopt_interface
[ 25%] Linting casadi_qpoases_interface
[ 25%] Built target lint_casadi_qpoases_interface
[ 25%] Linting casadi_knitro_interface
knitro_internal.cpp:34:  Lines should be <= 100 characters long  [whitespace/line_length] [2]
knitro_internal.cpp:37:  Lines should be <= 100 characters long  [whitespace/line_length] [2]
knitro_internal.cpp:40:  Lines should very rarely be longer than 125 characters  [whitespace/line_length] [4]
knitro_internal.cpp:41:  Lines should very rarely be longer than 125 characters  [whitespace/line_length] [4]
knitro_internal.cpp:42:  Lines should very rarely be longer than 125 characters  [whitespace/line_length] [4]
knitro_internal.cpp:43:  Lines should very rarely be longer than 125 characters  [whitespace/line_length] [4]
knitro_internal.cpp:44:  Lines should very rarely be longer than 125 characters  [whitespace/line_length] [4]
knitro_internal.cpp:45:  Lines should very rarely be longer than 125 characters  [whitespace/line_length] [4]
knitro_internal.cpp:46:  Lines should very rarely be longer than 125 characters  [whitespace/line_length] [4]
knitro_internal.cpp:47:  Lines should very rarely be longer than 125 characters  [whitespace/line_length] [4]
knitro_internal.cpp:48:  Lines should very rarely be longer than 125 characters  [whitespace/line_length] [4]
knitro_internal.cpp:185:  Lines should be <= 100 characters long  [whitespace/line_length] [2]
knitro_internal.cpp:199:  Lines should be <= 100 characters long  [whitespace/line_length] [2]
knitro_internal.cpp:215:  Lines should be <= 100 characters long  [whitespace/line_length] [2]
knitro_internal.cpp:217:  Lines should be <= 100 characters long  [whitespace/line_length] [2]
knitro_internal.cpp:219:  Lines should be <= 100 characters long  [whitespace/line_length] [2]
knitro_internal.cpp:221:  Lines should be <= 100 characters long  [whitespace/line_length] [2]
knitro_internal.cpp:227:  Lines should be <= 100 characters long  [whitespace/line_length] [2]
knitro_internal.cpp:276:  Lines should very rarely be longer than 125 characters  [whitespace/line_length] [4]
knitro_internal.cpp:277:  Lines should be <= 100 characters long  [whitespace/line_length] [2]
knitro_internal.cpp:278:  Lines should be <= 100 characters long  [whitespace/line_length] [2]
knitro_solver.hpp:43:  Lines should very rarely be longer than 125 characters  [whitespace/line_length] [4]
Category 'whitespace/line_length' errors found: 22
Total errors found: 22
make[3]: *** [casadi/interfaces/knitro/CMakeFiles/lint_casadi_knitro_interface] Error 1
make[2]: *** [casadi/interfaces/knitro/CMakeFiles/lint_casadi_knitro_interface.dir/all] Error 2
make[1]: *** [casadi/CMakeFiles/lint.dir/rule] Error 2
make: *** [lint] Error 2

```
