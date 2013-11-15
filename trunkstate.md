The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [cb1aace3684f41fb4973c5117ac16735dc710126](https://github.com/casadi/casadi/commit/cb1aace3684f41fb4973c5117ac16735dc710126), changelist 6882fba, a7057fd, 33c7f06, 2bb41d9, f5cb9c9, 7037c31, cb1aace. 
 Here's the log file for step 'octave': 
```
[  3%] Built target casadi_optimal_control
[  4%] Built target casadi_tinyxml
[ 19%] Built target casadi_csparse
[ 20%] Built target casadi_runtime_embedded
[ 47%] Built target casadi
[ 60%] Built target casadi_sundials
[ 64%] Built target casadi_qpoases
[ 81%] Built target casadi_dsdp
[ 82%] Built target casadi_lapack_interface
[ 85%] Built target casadi_sundials_interface
[ 86%] Built target casadi_ipopt_interface
[ 86%] Built target casadi_qpoases_interface
[ 86%] Built target casadi_knitro_interface
[ 87%] Built target casadi_cplex_interface
[ 88%] Built target casadi_csparse_interface
[ 88%] Built target casadi_dsdp_interface
[ 89%] Built target casadi_ooqp_interface
[ 90%] Built target casadi_worhp_interface
[ 94%] Built target casadi_nonlinear_programming
[ 97%] Built target casadi_convex_programming
[ 98%] Built target casadi_integration
[100%] Swig source
Scanning dependencies of target casadi_octave
[100%] Building CXX object swig/CMakeFiles/casadi_octave.dir/casadiOCTAVE_wrap.cxx.o
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value CasADi_Matrix_Sl_double_Sg__toSparse(CasADi::Matrix<double>*)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:5670:19: warning: ‘Array<T>::Array(octave_idx_type) [with T = int; octave_idx_type = int]’ is deprecated (declared at /usr/include/octave-3.6.4/octave/Array.h:179) [-Wdeprecated-declarations]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:5671:19: warning: ‘Array<T>::Array(octave_idx_type) [with T = int; octave_idx_type = int]’ is deprecated (declared at /usr/include/octave-3.6.4/octave/Array.h:179) [-Wdeprecated-declarations]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:5674:26: warning: ‘Array<T>::Array(octave_idx_type) [with T = double; octave_idx_type = int]’ is deprecated (declared at /usr/include/octave-3.6.4/octave/Array.h:179) [-Wdeprecated-declarations]

```
