The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was 85326f85e61941341eabc8021ae5392a84727e2a, changelist . 
 Here's the log file for step 'python': 
```
[  1%] Built target casadi_ooqp_interface
[  5%] Built target casadi_nonlinear_programming
[  6%] Built target casadi_integration
[ 10%] Built target casadi_optimal_control
[ 33%] Built target casadi
[ 34%] Built target casadi_tinyxml
[ 52%] Built target casadi_csparse
[ 68%] Built target casadi_sundials
[ 74%] Built target casadi_qpoases
[ 94%] Built target casadi_dsdp
[ 94%] Built target casadi_lapack_interface
[ 97%] Built target casadi_sundials_interface
[ 98%] Built target casadi_ipopt_interface
[ 98%] Built target casadi_qpoases_interface
[100%] Built target casadi_csparse_interface
[100%] Swig source
Scanning dependencies of target _casadi
[100%] Building CXX object swig/CMakeFiles/_casadi.dir/casadiPYTHON_wrap.o
Linking CXX shared module ../lib/_casadi.so
/usr/bin/ld: cannot find -lcasadi_dsdp_interface
collect2: error: ld returned 1 exit status
make[3]: *** [lib/_casadi.so] Error 1
make[2]: *** [swig/CMakeFiles/_casadi.dir/all] Error 2
make[1]: *** [CMakeFiles/python.dir/rule] Error 2
make: *** [python] Error 2

```
