The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [032126e52b7f4e7ab479d9e459e785c55833e548](https://github.com/casadi/casadi/commit/032126e52b7f4e7ab479d9e459e785c55833e548), changelist . 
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
Linking CXX shared library ../../../lib/libcasadi_sundials_common.so
Linking CXX shared library ../../../lib/libcasadi_linearsolver_lapacklu.so
Linking CXX shared library ../../../lib/libcasadi_linearsolver_lapackqr.so
Scanning dependencies of target casadi_sdqpsolver_sdp
[ 71%] Building CXX object casadi/solvers/CMakeFiles/casadi_sdqpsolver_sdp.dir/sdqp_to_sdp.cpp.o
[ 71%] Built target casadi_sundials_common
[ 71%] Built target casadi_linearsolver_lapackqr
[ 73%] [ 74%] Built target casadi_linearsolver_lapacklu
Building CXX object casadi/solvers/CMakeFiles/casadi_sdqpsolver_sdp.dir/sdqp_to_sdp_meta.cpp.o
Linking CXX shared library ../../../lib/libcasadi_implicitfunction_kinsol.so
Linking CXX shared library ../../../lib/libcasadi_nlpsolver_ipopt.so
[ 75%] Built target casadi_implicitfunction_kinsol
Linking CXX shared library ../../../lib/libcasadi_qpsolver_qpoases.so
[ 75%] Built target casadi_nlpsolver_ipopt
Linking CXX shared library ../../../lib/libcasadi_nlpsolver_knitro.so
[ 76%] Built target casadi_qpsolver_qpoases
Linking CXX shared library ../../../lib/libcasadi_qpsolver_cplex.so
[ 78%] Built target casadi_nlpsolver_knitro
Linking CXX shared library ../../../lib/libcasadi_linearsolver_csparse.so
[ 78%] Built target casadi_qpsolver_cplex
Linking CXX shared library ../../../lib/libcasadi_linearsolver_csparsecholesky.so
[ 78%] [ 78%] Built target casadi_linearsolver_csparsecholesky
Built target casadi_linearsolver_csparse
Scanning dependencies of target casadi_qpsolver_ooqp
[ 79%] Linking CXX shared library ../../../lib/libcasadi_sdpsolver_dsdp.so
Building CXX object casadi/interfaces/ooqp/CMakeFiles/casadi_qpsolver_ooqp.dir/ooqp_interface.cpp.o
[ 79%] Built target casadi_sdpsolver_dsdp
Scanning dependencies of target casadi_nlpsolver_worhp
[ 80%] Building CXX object casadi/interfaces/worhp/CMakeFiles/casadi_nlpsolver_worhp.dir/worhp_interface.cpp.o
[ 80%] Building CXX object casadi/interfaces/worhp/CMakeFiles/casadi_nlpsolver_worhp.dir/worhp_interface_meta.cpp.o
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/worhp/worhp_interface.cpp: In member function ‘void casadi::WorhpInterface::reset()’:
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/worhp/worhp_interface.cpp:296:52: error: invalid initialization of reference of type ‘const std::vector<int>&’ from expression of type ‘const int*’
       const vector<int>& colind = spHessLag.colind();
                                                    ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/worhp/worhp_interface.cpp:297:46: error: invalid initialization of reference of type ‘const std::vector<int>&’ from expression of type ‘const int*’
       const vector<int>& row = spHessLag.row();
                                              ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/worhp/worhp_interface.cpp:327:44: error: invalid initialization of reference of type ‘const std::vector<int>&’ from expression of type ‘const int*’
       const vector<int>& colind = J.colind();
                                            ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/worhp/worhp_interface.cpp:328:38: error: invalid initialization of reference of type ‘const std::vector<int>&’ from expression of type ‘const int*’
       const vector<int>& row = J.row();
                                      ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/worhp/worhp_interface.cpp:342:52: error: invalid initialization of reference of type ‘const std::vector<int>&’ from expression of type ‘const int*’
       const vector<int>& colind = spHessLag.colind();
                                                    ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/worhp/worhp_interface.cpp:343:46: error: invalid initialization of reference of type ‘const std::vector<int>&’ from expression of type ‘const int*’
       const vector<int>& row = spHessLag.row();
                                              ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/worhp/worhp_interface.cpp: In member function ‘bool casadi::WorhpInterface::eval_h(const double*, double, const double*, double*)’:
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/worhp/worhp_interface.cpp:686:44: error: invalid initialization of reference of type ‘const std::vector<int>&’ from expression of type ‘const int*’
       const vector<int>& colind = H.colind();
                                            ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/worhp/worhp_interface.cpp:687:38: error: invalid initialization of reference of type ‘const std::vector<int>&’ from expression of type ‘const int*’
       const vector<int>& row = H.row();
                                      ^
Scanning dependencies of target casadi_nlpsolver_snopt
[ 80%] Building CXX object casadi/interfaces/snopt/CMakeFiles/casadi_nlpsolver_snopt.dir/snopt_interface.cpp.o
make[2]: *** [casadi/interfaces/worhp/CMakeFiles/casadi_nlpsolver_worhp.dir/worhp_interface.cpp.o] Error 1
make[1]: *** [casadi/interfaces/worhp/CMakeFiles/casadi_nlpsolver_worhp.dir/all] Error 2
make[1]: *** Waiting for unfinished jobs....
[ 80%] Building CXX object casadi/interfaces/ooqp/CMakeFiles/casadi_qpsolver_ooqp.dir/ooqp_interface_meta.cpp.o
[ 82%] Building CXX object casadi/interfaces/snopt/CMakeFiles/casadi_nlpsolver_snopt.dir/snopt_interface_meta.cpp.o
Linking CXX shared library ../../lib/libcasadi_sdqpsolver_sdp.so
[ 82%] Built target casadi_sdqpsolver_sdp
Linking CXX shared library ../../../lib/libcasadi_qpsolver_ooqp.so
[ 82%] Built target casadi_qpsolver_ooqp
Linking CXX shared library ../../../lib/libcasadi_nlpsolver_snopt.so
[ 82%] Built target casadi_nlpsolver_snopt
make: *** [all] Error 2

```
