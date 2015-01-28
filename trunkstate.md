The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [132d7f2eb29486d54faa8dedea5eb6e047360ea5](https://github.com/casadi/casadi/commit/132d7f2eb29486d54faa8dedea5eb6e047360ea5), changelist . 
 Here's the log file for step 'all': 
```
[  1%] Built target casadi_tinyxml
[  5%] Built target casadi_qpoases
[ 17%] Built target casadi_csparse
[ 29%] Built target casadi_sundials
[ 29%] Built target casadi_runtime_embedded
[ 30%] Built target profilereport
[ 46%] Built target casadi_dsdp
Scanning dependencies of target casadi
[ 46%] Building CXX object casadi/core/CMakeFiles/casadi.dir/__/__/casadi_meta.cpp.o
Linking CXX shared library ../../lib/libcasadi.so
[ 71%] Built target casadi
Linking CXX shared library ../../lib/libcasadi_qcqpsolver_socp.so
Linking CXX shared library ../../../lib/libcasadi_linearsolver_lapackqr.so
Linking CXX shared library ../../../lib/libcasadi_sundials_common.so
Linking CXX shared library ../../../lib/libcasadi_linearsolver_lapacklu.so
[ 71%] Built target casadi_qcqpsolver_socp
[ 71%] Built target casadi_sundials_common
[ 71%] Built target casadi_linearsolver_lapackqr
[ 73%] Built target casadi_linearsolver_lapacklu
Linking CXX shared library ../../../lib/libcasadi_implicitfunction_kinsol.so
Linking CXX shared library ../../../lib/libcasadi_nlpsolver_ipopt.so
Linking CXX shared library ../../../lib/libcasadi_qpsolver_qpoases.so
Linking CXX shared library ../../../lib/libcasadi_nlpsolver_knitro.so
[ 74%] Built target casadi_implicitfunction_kinsol
[ 75%] Built target casadi_qpsolver_qpoases
Scanning dependencies of target casadi_qpsolver_cplex
[ 75%] Building CXX object casadi/interfaces/cplex/CMakeFiles/casadi_qpsolver_cplex.dir/cplex_interface.cpp.o
Scanning dependencies of target casadi_linearsolver_csparsecholesky
[ 76%] Built target casadi_nlpsolver_knitro
[ 76%] [ 76%] Built target casadi_nlpsolver_ipopt
Building CXX object casadi/interfaces/csparse/CMakeFiles/casadi_linearsolver_csparsecholesky.dir/csparse_cholesky_internal.cpp.o
[ 76%] Building CXX object casadi/interfaces/cplex/CMakeFiles/casadi_qpsolver_cplex.dir/cplex_interface_meta.cpp.o
Scanning dependencies of target casadi_linearsolver_csparse
[ 76%] Building CXX object casadi/interfaces/csparse/CMakeFiles/casadi_linearsolver_csparse.dir/csparse_interface.cpp.o
Scanning dependencies of target casadi_sdpsolver_dsdp
[ 76%] Building CXX object casadi/interfaces/dsdp/CMakeFiles/casadi_sdpsolver_dsdp.dir/dsdp_interface.cpp.o
[ 76%] Building CXX object casadi/interfaces/csparse/CMakeFiles/casadi_linearsolver_csparsecholesky.dir/csparse_cholesky_internal_meta.cpp.o
Linking CXX shared library ../../../lib/libcasadi_qpsolver_cplex.so
[ 76%] Building CXX object casadi/interfaces/csparse/CMakeFiles/casadi_linearsolver_csparse.dir/csparse_interface_meta.cpp.o
[ 76%] Built target casadi_qpsolver_cplex
Scanning dependencies of target casadi_qpsolver_ooqp
[ 78%] Building CXX object casadi/interfaces/ooqp/CMakeFiles/casadi_qpsolver_ooqp.dir/ooqp_interface.cpp.o
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/ooqp/ooqp_interface.cpp: In member function ‘virtual void casadi::OoqpInterface::evaluate()’:
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/ooqp/ooqp_interface.cpp:163:61: error: invalid initialization of reference of type ‘const std::vector<int>&’ from expression of type ‘const int*’
     const vector<int>& H_colind = input(QP_SOLVER_H).colind();
                                                             ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/ooqp/ooqp_interface.cpp:164:55: error: invalid initialization of reference of type ‘const std::vector<int>&’ from expression of type ‘const int*’
     const vector<int>& H_row = input(QP_SOLVER_H).row();
                                                       ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/ooqp/ooqp_interface.cpp:204:61: error: invalid initialization of reference of type ‘const std::vector<int>&’ from expression of type ‘const int*’
     const vector<int>& A_colind = input(QP_SOLVER_A).colind();
                                                             ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/ooqp/ooqp_interface.cpp:205:55: error: invalid initialization of reference of type ‘const std::vector<int>&’ from expression of type ‘const int*’
     const vector<int>& A_row = input(QP_SOLVER_A).row();
                                                       ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/ooqp/ooqp_interface.cpp:207:47: error: invalid initialization of reference of type ‘const std::vector<int>&’ from expression of type ‘const int*’
     const vector<int>& AT_colind = AT_.colind();
                                               ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/ooqp/ooqp_interface.cpp:208:41: error: invalid initialization of reference of type ‘const std::vector<int>&’ from expression of type ‘const int*’
     const vector<int>& AT_row = AT_.row();
                                         ^
Linking CXX shared library ../../../lib/libcasadi_linearsolver_csparsecholesky.so
make[2]: *** [casadi/interfaces/ooqp/CMakeFiles/casadi_qpsolver_ooqp.dir/ooqp_interface.cpp.o] Error 1
make[1]: *** [casadi/interfaces/ooqp/CMakeFiles/casadi_qpsolver_ooqp.dir/all] Error 2
make[1]: *** Waiting for unfinished jobs....
[ 78%] Linking CXX shared library ../../../lib/libcasadi_linearsolver_csparse.so
Building CXX object casadi/interfaces/dsdp/CMakeFiles/casadi_sdpsolver_dsdp.dir/dsdp_interface_meta.cpp.o
[ 78%] Built target casadi_linearsolver_csparsecholesky
[ 78%] Built target casadi_linearsolver_csparse
Linking CXX shared library ../../../lib/libcasadi_sdpsolver_dsdp.so
[ 78%] Built target casadi_sdpsolver_dsdp
make: *** [all] Error 2

```
