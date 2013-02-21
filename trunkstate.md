The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was 483fdb5e3b0945487d4b431278ab61a95c1646b1, changelist 0851eb1, eb4a809, daecd2a, 97ee359, bfb60c7, f1b7c79, 483fdb5. 
 Here's the log file for step 'python': 
```
[  0%] Built target casadi_ooqp_interface
[  4%] Built target casadi_optimal_control
[ 10%] Built target casadi_nonlinear_programming
[ 11%] Built target casadi_integration
[ 34%] Built target casadi
[ 36%] Built target casadi_tinyxml
[ 53%] Built target casadi_csparse
[ 69%] Built target casadi_sundials
[ 73%] Built target casadi_qpoases
[ 94%] Built target casadi_dsdp
[ 94%] Built target casadi_lapack_interface
[ 96%] Built target casadi_sundials_interface
[ 97%] Built target casadi_ipopt_interface
[ 98%] Built target casadi_qpoases_interface
[ 98%] Built target casadi_csparse_interface
[100%] Built target casadi_dsdp_interface
[100%] Swig source
Scanning dependencies of target _casadi
[100%] Building CXX object swig/CMakeFiles/_casadi.dir/casadiPYTHON_wrap.o
Linking CXX shared module ../lib/_casadi.so
../lib/libcasadi_nonlinear_programming.a(scpgen_internal.o):(.data+0x0): multiple definition of `CasADi::inf'
../lib/libcasadi_nonlinear_programming.a(sqp_internal.o):(.data+0x0): first defined here
collect2: error: ld returned 1 exit status
make[3]: *** [lib/_casadi.so] Error 1
make[2]: *** [swig/CMakeFiles/_casadi.dir/all] Error 2
make[1]: *** [CMakeFiles/python.dir/rule] Error 2
make: *** [python] Error 2

```
