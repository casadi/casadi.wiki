The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [5a18fa69b2e9e00e6363e59540e77a5d7431ac82](https://github.com/casadi/casadi/commit/5a18fa69b2e9e00e6363e59540e77a5d7431ac82), changelist 6a3f655, 5a18fa6. 
 Here's the log file for step 'python': 
```
[  3%] Built target casadi_optimal_control
[  5%] Built target casadi_tinyxml
[ 20%] Built target casadi_csparse
[ 20%] Built target casadi_runtime_embedded
[ 46%] Built target casadi
[ 60%] Built target casadi_sundials
[ 63%] Built target casadi_qpoases
[ 80%] Built target casadi_dsdp
[ 80%] Built target casadi_lapack_interface
[ 82%] Built target casadi_sundials_interface
[ 84%] Built target casadi_ipopt_interface
[ 85%] Built target casadi_qpoases_interface
[ 86%] Built target casadi_knitro_interface
[ 87%] Built target casadi_cplex_interface
[ 88%] Built target casadi_csparse_interface
[ 89%] Built target casadi_dsdp_interface
[ 90%] Built target casadi_ooqp_interface
[ 90%] Built target casadi_worhp_interface
[ 95%] Built target casadi_nonlinear_programming
[ 98%] Built target casadi_convex_programming
[100%] Built target casadi_integration
[100%] Swig source
Scanning dependencies of target _casadi
[100%] Building CXX object swig/CMakeFiles/_casadi.dir/casadiPYTHON_wrap.cxx.o
In file included from /home/casadibot/slaves/linuxbot/full/source/build/swig/casadiPYTHON_wrap.cxx:6878:0:
/home/casadibot/slaves/linuxbot/full/source/./symbolic/generic_type.hpp:31:1: error: expected unqualified-id before ‘namespace’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiPYTHON_wrap.cxx:286677:1: error: expected ‘}’ at end of input
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiPYTHON_wrap.cxx: In static member function ‘static bool meta<T>::couldbe_sequence(PyObject*)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiPYTHON_wrap.cxx:6727:342: error: expected ‘)’ before ‘{’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiPYTHON_wrap.cxx:6743:5: error: expected primary-expression before ‘}’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiPYTHON_wrap.cxx:6743:5: error: expected ‘;’ before ‘}’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiPYTHON_wrap.cxx: At global scope:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiPYTHON_wrap.cxx:6864:1: error: expected unqualified-id at end of input
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
make[3]: *** [swig/CMakeFiles/_casadi.dir/casadiPYTHON_wrap.cxx.o] Error 1
make[2]: *** [swig/CMakeFiles/_casadi.dir/all] Error 2
make[1]: *** [CMakeFiles/python.dir/rule] Error 2
make: *** [python] Error 2

```
