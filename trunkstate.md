The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [202c0b7a8c5061cd563e0cc151e4af87239a0b0a](https://github.com/casadi/casadi/commit/202c0b7a8c5061cd563e0cc151e4af87239a0b0a), changelist 96b690e, 67e2d0a, e524e03, da3610d, 421f8b2, 37c76c6, 27fb0d2, 4e0cecd, 886a63b, 2f86386, 48ecb8b, 87fbfa0, 3f2c6ed, 75e2d24, fd22f2a, 7f445a5, 64f3cf8, bf4a68a, 91bb0c9, 4424dfb, 5c5d8a7, 4f829ec, b36259b, 5be3b7f, 5804ec2, d6783ec, cd87ac5, 0c8a4aa, 9db52df, 83cd72e, f972f7d, 405e524, 671573a, 4c5adf0, 98d76a0, f1cc0a4, bbb7e54, 4699dd8, 2e42576, 52dc7e7, a47df3f, 52c3a6e, 813dd21, dc1a5eb, 2228bac, 5cfe21a, 202c0b7. 
 Here's the log file for step 'octave': 
```
[  1%] Built target casadi_control
[  2%] Built target casadi_tinyxml
[ 16%] Built target casadi_csparse
[ 16%] Built target casadi_runtime_embedded
[ 41%] Built target casadi
[ 54%] Built target casadi_sundials
[ 58%] Built target casadi_qpoases
[ 76%] Built target casadi_dsdp
[ 77%] Built target casadi_lapack_interface
[ 79%] Built target casadi_sundials_interface
[ 80%] Built target casadi_ipopt_interface
[ 82%] Built target casadi_qpoases_interface
[ 82%] Built target casadi_knitro_interface
[ 82%] Built target casadi_cplex_interface
[ 83%] Built target casadi_csparse_interface
[ 83%] Built target casadi_dsdp_interface
[ 83%] Built target casadi_ooqp_interface
[ 84%] Built target casadi_worhp_interface
[ 84%] Built target casadi_snopt_interface
[ 84%] Built target snopt_fortran_c_bridge
[ 85%] Built target casadi_slicot_interface
[ 89%] Built target casadi_nonlinear_programming
[ 92%] Built target casadi_convex_programming
[ 95%] Built target casadi_integration
[ 98%] Built target casadi_optimal_control
[ 98%] Swig source
Scanning dependencies of target casadi_octave
[100%] Building CXX object swig/CMakeFiles/casadi_octave.dir/casadiOCTAVE_wrap.cxx.o
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value CasADi_Matrix_Sl_double_Sg__toSparse(CasADi::Matrix<double>*)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:5687:19: warning: ‘Array<T>::Array(octave_idx_type) [with T = int; octave_idx_type = int]’ is deprecated (declared at /usr/include/octave-3.6.4/octave/Array.h:179) [-Wdeprecated-declarations]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:5688:19: warning: ‘Array<T>::Array(octave_idx_type) [with T = int; octave_idx_type = int]’ is deprecated (declared at /usr/include/octave-3.6.4/octave/Array.h:179) [-Wdeprecated-declarations]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:5691:26: warning: ‘Array<T>::Array(octave_idx_type) [with T = double; octave_idx_type = int]’ is deprecated (declared at /usr/include/octave-3.6.4/octave/Array.h:179) [-Wdeprecated-declarations]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap___transpose____SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165262:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165262:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165262:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165268:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165262:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165268:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165268:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165268:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165280:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165262:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165280:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165280:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165280:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165282:61: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165262:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165282:82: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165262:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165282:84: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165282:84: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165282:86: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165283:57: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165262:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165283:78: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165262:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165283:80: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165283:80: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165283:82: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165286:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165262:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165286:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165286:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165286:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165262:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165286:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165286:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165286:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165286:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165286:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165286:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_transpose__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165295:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165295:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165295:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165301:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165295:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165301:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165301:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165301:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165313:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165295:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165313:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165313:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165313:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165315:65: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165295:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165315:86: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165295:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165315:88: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165315:88: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165315:90: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165316:61: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165295:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165316:82: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165295:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165316:84: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165316:84: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165316:86: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165319:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165295:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165319:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165319:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165319:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165295:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165319:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165319:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165319:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165319:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165319:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165319:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap___mul____SWIG_3(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165328:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165328:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165328:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165329:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165328:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165329:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165329:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165329:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165340:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165328:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165340:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165340:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165340:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165352:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165328:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165352:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165352:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165352:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165360:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165328:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165360:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165360:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165360:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165370:59: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165328:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165370:80: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165328:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165370:82: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165370:82: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165370:84: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165371:55: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165328:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165371:76: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165328:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165371:78: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165371:78: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165371:80: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165374:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165328:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165374:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165374:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165374:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165328:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165374:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165374:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165374:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165374:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165374:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165374:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap___mul____SWIG_4(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165383:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165383:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165383:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165384:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165383:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165384:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165384:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165384:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165392:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165383:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165392:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165392:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165392:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165404:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165383:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165404:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165404:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165404:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165412:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165383:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165412:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165412:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165412:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165414:59: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165383:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165414:80: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165383:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165414:82: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165414:82: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165414:84: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165415:55: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165383:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165415:76: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165383:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165415:78: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165415:78: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165415:80: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165418:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165383:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165418:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165418:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165418:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165383:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165418:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165418:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165418:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165418:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165418:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165418:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap___mul____SWIG_5(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165427:32: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165427:34: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165427:67: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165427:67: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165427:69: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165427:69: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165427:77: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165433:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165427:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165433:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165433:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165433:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165445:40: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165427:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165445:42: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165445:42: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165445:75: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165445:75: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165445:77: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165445:77: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165445:80: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165447:59: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165427:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165447:93: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165427:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165447:95: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165447:95: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165447:128: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165447:128: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165447:130: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165447:130: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165447:132: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165448:55: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165427:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165448:89: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165427:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165448:91: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165448:91: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165448:124: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165448:124: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165448:126: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165448:126: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165448:128: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165451:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165427:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165451:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165451:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165451:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165427:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165451:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165451:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165451:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165451:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165451:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165451:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_isConstant(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165460:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165460:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165460:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165478:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165460:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165478:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165478:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165478:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165480:72: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165460:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165480:93: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165460:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165480:95: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165480:95: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165480:97: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165481:68: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165460:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165481:89: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165460:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165481:91: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165481:91: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165481:93: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_isDense__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165493:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165493:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165493:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165511:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165493:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165511:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165511:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165511:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165513:69: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165493:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165513:90: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165493:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165513:92: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165513:92: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165513:94: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165514:65: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165493:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165514:86: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165493:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165514:88: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165514:88: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165514:90: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_isEmpty(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165526:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165526:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165526:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165544:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165526:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165544:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165544:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165544:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165546:69: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165526:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165546:90: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165526:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165546:92: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165546:92: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165546:94: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165547:65: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165526:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165547:86: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165526:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165547:88: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165547:88: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165547:90: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_isInteger(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165559:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165559:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165559:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165577:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165559:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165577:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165577:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165577:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165579:71: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165559:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165579:92: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165559:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165579:94: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165579:94: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165579:96: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165580:67: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165559:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165580:88: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165559:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165580:90: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165580:90: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165580:92: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_isScalar(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165592:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165592:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165592:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165610:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165592:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165610:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165610:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165610:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165612:70: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165592:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165612:91: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165592:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165612:93: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165612:93: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165612:95: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165613:66: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165592:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165613:87: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165592:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165613:89: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165613:89: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165613:91: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_isTril(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165625:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165625:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165625:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165643:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165625:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165643:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165643:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165643:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165645:68: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165625:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165645:89: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165625:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165645:91: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165645:91: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165645:93: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165646:64: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165625:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165646:85: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165625:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165646:87: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165646:87: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165646:89: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_isTriu(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165658:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165658:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165658:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165676:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165658:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165676:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165676:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165676:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165678:68: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165658:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165678:89: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165658:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165678:91: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165678:91: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165678:93: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165679:64: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165658:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165679:85: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165658:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165679:87: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165679:87: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165679:89: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_det__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165691:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165691:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165691:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165697:5: error: expected ‘;’ before ‘result’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165709:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165691:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165709:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165709:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165709:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165711:11: error: ‘result’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165711:59: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165691:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165711:80: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165691:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165711:82: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165711:82: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165711:84: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165712:7: error: ‘result’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165712:55: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165691:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165712:76: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165691:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165712:78: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165712:78: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165712:80: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165715:11: error: expected type-specifier before ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165715:11: error: expected ‘)’ before ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165715:96: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_getMinor(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165724:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165724:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165724:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165736:5: error: expected ‘;’ before ‘result’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165748:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165724:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165748:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165748:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165748:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165760:11: error: ‘result’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165760:64: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165724:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165760:85: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165724:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165760:87: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165760:87: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165760:89: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165761:7: error: ‘result’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165761:60: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165724:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165761:81: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165724:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165761:83: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165761:83: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165761:85: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165764:11: error: expected type-specifier before ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165764:11: error: expected ‘)’ before ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165764:96: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_cofactor(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165773:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165773:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165773:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165785:5: error: expected ‘;’ before ‘result’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165797:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165773:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165797:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165797:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165797:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165809:11: error: ‘result’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165809:64: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165773:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165809:85: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165773:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165809:87: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165809:87: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165809:89: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165810:7: error: ‘result’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165810:60: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165773:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165810:81: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165773:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165810:83: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165810:83: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165810:85: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165813:11: error: expected type-specifier before ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165813:11: error: expected ‘)’ before ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165813:96: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_adj(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165822:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165822:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165822:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165828:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165822:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165828:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165828:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165828:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165840:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165822:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165840:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165840:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165840:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165842:59: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165822:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165842:80: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165822:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165842:82: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165842:82: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165842:84: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165843:55: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165822:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165843:76: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165822:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165843:78: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165843:78: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165843:80: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165846:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165822:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165846:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165846:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165846:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165822:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165846:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165846:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165846:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165846:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165846:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165846:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_inv__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165855:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165855:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165855:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165861:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165855:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165861:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165861:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165861:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165873:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165855:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165873:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165873:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165873:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165875:59: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165855:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165875:80: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165855:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165875:82: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165875:82: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165875:84: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165876:55: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165855:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165876:76: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165855:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165876:78: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165876:78: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165876:80: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165879:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165855:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165879:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165879:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165879:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165855:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165879:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165879:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165879:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165879:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165879:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165879:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_reshape__SWIG_3(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165888:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165888:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165888:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165900:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165888:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165900:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165900:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165900:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165912:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165888:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165912:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165912:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165912:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165924:63: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165888:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165924:84: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165888:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165924:86: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165924:86: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165924:88: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165925:59: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165888:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165925:80: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165888:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165925:82: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165925:82: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165925:84: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165928:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165888:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165928:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165928:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165928:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165888:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165928:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165928:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165928:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165928:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165928:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165928:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_reshape__SWIG_4(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165937:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165937:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165937:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165944:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165937:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165944:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165944:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165944:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165956:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165937:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165956:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165956:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165956:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165967:63: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165937:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165967:84: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165937:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165967:86: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165967:86: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165967:88: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165968:59: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165937:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165968:80: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165937:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165968:82: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165968:82: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165968:84: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165971:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165937:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165971:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165971:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165971:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165937:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165971:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165971:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165971:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165971:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165971:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165971:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_reshape__SWIG_5(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165980:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165980:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165980:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165989:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165980:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165989:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165989:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165989:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166001:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165980:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166001:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166001:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166001:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166011:63: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165980:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166011:84: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165980:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166011:86: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166011:86: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166011:88: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166012:59: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165980:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166012:80: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165980:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166012:82: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166012:82: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166012:84: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166015:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165980:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166015:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166015:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166015:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:165980:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166015:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166015:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166015:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166015:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166015:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166015:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_vec__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166024:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166024:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166024:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166030:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166024:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166030:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166030:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166030:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166042:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166024:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166042:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166042:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166042:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166044:59: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166024:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166044:80: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166024:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166044:82: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166044:82: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166044:84: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166045:55: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166024:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166045:76: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166024:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166045:78: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166045:78: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166045:80: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166048:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166024:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166048:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166048:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166048:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166024:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166048:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166048:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166048:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166048:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166048:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166048:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_vecNZ__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166057:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166057:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166057:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166063:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166057:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166063:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166063:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166063:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166075:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166057:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166075:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166075:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166075:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166077:61: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166057:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166077:82: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166057:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166077:84: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166077:84: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166077:86: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166078:57: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166057:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166078:78: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166057:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166078:80: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166078:80: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166078:82: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166081:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166057:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166081:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166081:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166081:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166057:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166081:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166081:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166081:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166081:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166081:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166081:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_blockcat__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:45: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:47: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:81: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:45: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:83: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:83: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:85: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:87: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:87: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:164: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:164: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:166: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:166: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:166: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:168: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:170: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:170: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:178: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166096:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:45: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166096:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166096:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166096:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166108:53: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:45: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166108:55: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166108:55: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166108:89: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:45: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166108:91: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166108:91: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166108:93: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166108:95: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166108:95: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166108:172: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166108:172: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166108:174: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166108:174: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166108:174: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166108:176: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166108:178: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166108:178: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166108:181: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166110:64: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:45: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166110:111: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:45: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166110:113: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166110:113: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166110:147: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:45: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166110:149: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166110:149: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166110:151: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166110:153: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166110:153: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166110:230: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166110:230: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166110:232: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166110:232: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166110:232: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166110:234: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166110:236: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166110:236: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166110:238: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166111:60: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:45: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166111:107: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:45: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166111:109: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166111:109: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166111:143: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:45: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166111:145: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166111:145: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166111:147: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166111:149: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166111:149: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166111:226: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166111:226: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166111:228: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166111:228: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166111:228: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166111:230: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166111:232: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166111:232: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166111:234: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166114:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:45: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166114:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166114:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166114:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166090:45: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166114:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166114:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166114:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166114:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166114:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166114:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_blocksplit__SWIG_4(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166123:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166123:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166123:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166133:93: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166133:93: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166133:95: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166133:95: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166133:95: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166133:172: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166133:172: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166133:174: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166133:174: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166133:174: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166133:176: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166133:178: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166133:178: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166133:180: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166133:188: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166145:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166123:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166145:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166145:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166145:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166173:66: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166123:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166173:87: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166123:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166173:89: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166173:89: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166173:91: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166174:62: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166123:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166174:83: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166123:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166174:85: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166174:85: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166174:87: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:567: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166177:567: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_blocksplit__SWIG_5(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166198:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166198:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166198:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166210:93: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166210:93: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166210:95: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166210:95: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166210:95: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166210:172: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166210:172: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166210:174: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166210:174: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166210:174: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166210:176: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166210:178: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166210:178: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166210:180: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166210:188: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166222:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166198:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166222:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166222:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166222:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166234:66: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166198:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166234:87: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166198:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166234:89: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166234:89: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166234:91: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166235:62: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166198:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166235:83: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166198:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166235:85: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166235:85: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166235:87: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:567: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166238:567: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_blocksplit__SWIG_6(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166247:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166247:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166247:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166256:93: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166256:93: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166256:95: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166256:95: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166256:95: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166256:172: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166256:172: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166256:174: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166256:174: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166256:174: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166256:176: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166256:178: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166256:178: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166256:180: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166256:188: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166268:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166247:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166268:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166268:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166268:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166275:66: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166247:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166275:87: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166247:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166275:89: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166275:89: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166275:91: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166276:62: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166247:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166276:83: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166247:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166276:85: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166276:85: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166276:87: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:567: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166279:567: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_blocksplit__SWIG_7(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166288:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166288:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166288:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166294:93: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166294:93: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166294:95: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166294:95: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166294:95: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166294:172: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166294:172: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166294:174: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166294:174: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166294:174: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166294:176: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166294:178: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166294:178: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166294:180: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166294:188: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166306:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166288:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166306:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166306:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166306:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166308:66: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166288:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166308:87: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166288:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166308:89: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166308:89: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166308:91: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166309:62: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166288:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166309:83: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166288:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166309:85: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166309:85: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166309:87: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:567: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166312:567: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap___vertcat____SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166321:32: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166321:34: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166321:67: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166321:67: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166321:69: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166321:69: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166321:77: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166327:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166321:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166327:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166327:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166327:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166339:40: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166321:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166339:42: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166339:42: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166339:75: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166339:75: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166339:77: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166339:77: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166339:80: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166341:63: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166321:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166341:97: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166321:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166341:99: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166341:99: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166341:132: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166341:132: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166341:134: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166341:134: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166341:136: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166342:59: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166321:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166342:93: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166321:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166342:95: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166342:95: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166342:128: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166342:128: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166342:130: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166342:130: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166342:132: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166345:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166321:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166345:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166345:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166345:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166321:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166345:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166345:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166345:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166345:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166345:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166345:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_vertsplit__SWIG_3(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166354:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166354:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166354:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166362:50: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166354:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166362:52: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166362:52: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166362:85: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166362:85: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166362:87: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166362:87: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166362:89: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166362:97: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166374:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166354:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166374:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166374:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166374:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166389:65: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166354:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166389:86: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166354:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166389:88: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166389:88: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166389:90: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166390:61: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166354:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166390:82: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166354:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166390:84: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166390:84: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166390:86: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166393:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166354:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166393:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166393:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166393:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166393:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166393:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166393:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166393:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166354:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166393:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166393:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166393:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166393:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166393:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166393:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166393:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166393:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166393:289: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166393:289: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_vertsplit__SWIG_4(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166408:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166408:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166408:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166417:50: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166408:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166417:52: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166417:52: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166417:85: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166417:85: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166417:87: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166417:87: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166417:89: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166417:97: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166429:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166408:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166429:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166429:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166429:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166436:65: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166408:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166436:86: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166408:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166436:88: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166436:88: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166436:90: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166437:61: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166408:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166437:82: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166408:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166437:84: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166437:84: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166437:86: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166440:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166408:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166440:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166440:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166440:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166440:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166440:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166440:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166440:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166408:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166440:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166440:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166440:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166440:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166440:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166440:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166440:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166440:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166440:289: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166440:289: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_vertsplit__SWIG_5(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166449:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166449:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166449:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166455:50: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166449:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166455:52: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166455:52: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166455:85: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166455:85: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166455:87: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166455:87: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166455:89: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166455:97: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166467:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166449:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166467:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166467:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166467:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166469:65: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166449:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166469:86: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166449:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166469:88: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166469:88: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166469:90: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166470:61: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166449:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166470:82: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166449:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166470:84: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166470:84: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166470:86: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166473:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166449:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166473:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166473:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166473:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166473:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166473:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166473:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166473:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166449:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166473:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166473:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166473:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166473:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166473:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166473:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166473:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166473:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166473:289: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166473:289: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap___horzcat____SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166482:32: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166482:34: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166482:67: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166482:67: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166482:69: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166482:69: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166482:77: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166488:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166482:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166488:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166488:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166488:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166500:40: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166482:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166500:42: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166500:42: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166500:75: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166500:75: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166500:77: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166500:77: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166500:80: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166502:63: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166482:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166502:97: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166482:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166502:99: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166502:99: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166502:132: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166502:132: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166502:134: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166502:134: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166502:136: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166503:59: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166482:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166503:93: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166482:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166503:95: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166503:95: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166503:128: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166503:128: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166503:130: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166503:130: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166503:132: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166506:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166482:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166506:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166506:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166506:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166482:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166506:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166506:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166506:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166506:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166506:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166506:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_horzsplit__SWIG_3(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166515:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166515:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166515:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166523:50: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166515:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166523:52: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166523:52: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166523:85: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166523:85: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166523:87: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166523:87: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166523:89: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166523:97: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166535:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166515:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166535:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166535:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166535:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166550:65: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166515:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166550:86: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166515:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166550:88: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166550:88: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166550:90: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166551:61: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166515:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166551:82: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166515:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166551:84: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166551:84: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166551:86: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166554:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166515:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166554:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166554:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166554:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166554:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166554:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166554:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166554:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166515:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166554:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166554:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166554:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166554:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166554:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166554:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166554:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166554:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166554:289: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166554:289: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_horzsplit__SWIG_4(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166569:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166569:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166569:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166578:50: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166569:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166578:52: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166578:52: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166578:85: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166578:85: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166578:87: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166578:87: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166578:89: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166578:97: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166590:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166569:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166590:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166590:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166590:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166597:65: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166569:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166597:86: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166569:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166597:88: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166597:88: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166597:90: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166598:61: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166569:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166598:82: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166569:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166598:84: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166598:84: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166598:86: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166601:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166569:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166601:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166601:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166601:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166601:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166601:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166601:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166601:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166569:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166601:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166601:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166601:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166601:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166601:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166601:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166601:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166601:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166601:289: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166601:289: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_horzsplit__SWIG_5(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166610:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166610:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166610:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166616:50: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166610:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166616:52: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166616:52: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166616:85: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166616:85: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166616:87: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166616:87: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166616:89: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166616:97: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166628:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166610:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166628:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166628:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166628:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166630:65: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166610:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166630:86: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166610:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166630:88: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166630:88: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166630:90: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166631:61: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166610:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166631:82: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166610:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166631:84: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166631:84: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166631:86: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166634:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166610:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166634:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166634:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166634:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166634:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166634:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166634:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166634:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166610:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166634:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166634:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166634:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166634:11: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166634:11: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166634:11: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166634:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166634:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166634:289: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166634:289: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_inner_prod__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166643:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166643:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166643:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166644:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166643:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166644:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166644:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166644:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166652:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166643:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166652:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166652:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166652:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166664:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166643:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166664:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166664:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166664:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166672:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166643:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166672:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166672:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166672:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166674:66: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166643:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166674:87: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166643:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166674:89: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166674:89: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166674:91: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166675:62: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166643:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166675:83: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166643:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166675:85: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166675:85: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166675:87: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166678:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166643:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166678:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166678:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166678:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166643:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166678:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166678:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166678:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166678:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166678:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166678:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_outer_prod__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166687:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166687:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166687:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166688:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166687:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166688:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166688:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166688:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166696:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166687:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166696:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166696:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166696:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166708:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166687:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166708:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166708:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166708:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166716:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166687:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166716:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166716:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166716:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166718:66: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166687:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166718:87: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166687:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166718:89: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166718:89: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166718:91: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166719:62: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166687:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166719:83: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166687:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166719:85: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166719:85: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166719:87: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166722:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166687:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166722:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166722:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166722:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166687:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166722:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166722:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166722:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166722:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166722:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166722:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_norm_1__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166731:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166731:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166731:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166737:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166731:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166737:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166737:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166737:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166749:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166731:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166749:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166749:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166749:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166751:62: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166731:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166751:83: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166731:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166751:85: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166751:85: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166751:87: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166752:58: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166731:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166752:79: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166731:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166752:81: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166752:81: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166752:83: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166755:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166731:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166755:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166755:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166755:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166731:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166755:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166755:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166755:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166755:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166755:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166755:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_norm_2__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166764:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166764:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166764:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166770:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166764:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166770:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166770:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166770:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166782:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166764:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166782:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166782:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166782:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166784:62: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166764:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166784:83: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166764:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166784:85: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166784:85: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166784:87: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166785:58: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166764:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166785:79: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166764:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166785:81: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166785:81: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166785:83: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166788:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166764:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166788:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166788:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166788:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166764:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166788:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166788:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166788:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166788:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166788:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166788:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_norm_inf__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166797:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166797:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166797:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166803:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166797:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166803:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166803:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166803:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166815:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166797:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166815:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166815:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166815:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166817:64: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166797:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166817:85: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166797:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166817:87: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166817:87: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166817:89: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166818:60: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166797:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166818:81: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166797:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166818:83: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166818:83: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166818:85: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166821:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166797:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166821:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166821:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166821:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166797:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166821:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166821:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166821:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166821:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166821:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166821:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_norm_F__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166830:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166830:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166830:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166836:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166830:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166836:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166836:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166836:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166848:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166830:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166848:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166848:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166848:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166850:62: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166830:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166850:83: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166830:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166850:85: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166850:85: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166850:87: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166851:58: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166830:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166851:79: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166830:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166851:81: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166851:81: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166851:83: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166854:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166830:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166854:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166854:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166854:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166830:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166854:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166854:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166854:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166854:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166854:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166854:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_qr(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166863:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166863:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166863:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166864:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166863:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166864:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166864:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166864:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166865:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166863:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166865:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166865:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166865:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166886:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166863:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166886:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166886:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166886:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166894:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166863:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166894:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166894:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166894:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166902:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166863:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166902:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166902:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166902:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166904:49: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166863:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166904:70: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166863:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166904:72: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166904:72: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166904:74: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166905:45: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166863:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166905:66: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166863:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166905:68: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166905:68: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166905:70: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_nullspace__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166917:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166917:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166917:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166923:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166917:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166923:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166923:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166923:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166935:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166917:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166935:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166935:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166935:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166937:65: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166917:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166937:86: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166917:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166937:88: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166937:88: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166937:90: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166938:61: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166917:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166938:82: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166917:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166938:84: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166938:84: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166938:86: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166941:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166917:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166941:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166941:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166941:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166917:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166941:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166941:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166941:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166941:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166941:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166941:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_solve__SWIG_3(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166950:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166950:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166950:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166951:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166950:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166951:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166951:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166951:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166959:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166950:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166959:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166959:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166959:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166971:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166950:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166971:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166971:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166971:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166979:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166950:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166979:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166979:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166979:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166981:61: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166950:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166981:82: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166950:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166981:84: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166981:84: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166981:86: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166982:57: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166950:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166982:78: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166950:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166982:80: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166982:80: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166982:82: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166985:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166950:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166985:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166985:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166985:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166950:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166985:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166985:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166985:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166985:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166985:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166985:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_pinv__SWIG_3(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166994:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166994:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166994:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167000:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166994:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167000:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167000:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167000:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167012:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166994:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167012:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167012:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167012:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167014:60: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166994:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167014:81: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166994:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167014:83: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167014:83: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167014:85: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167015:56: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166994:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167015:77: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166994:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167015:79: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167015:79: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167015:81: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167018:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166994:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167018:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167018:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167018:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:166994:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167018:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167018:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167018:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167018:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167018:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167018:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_isZero__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167027:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167027:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167027:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167045:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167027:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167045:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167045:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167045:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167047:68: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167027:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167047:89: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167027:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167047:91: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167047:91: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167047:93: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167048:64: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167027:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167048:85: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167027:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167048:87: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167048:87: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167048:89: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_isOne__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167060:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167060:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167060:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167078:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167060:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167078:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167078:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167078:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167080:67: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167060:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167080:88: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167060:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167080:90: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167080:90: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167080:92: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167081:63: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167060:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167081:84: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167060:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167081:86: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167081:86: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167081:88: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_isMinusOne__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167093:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167093:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167093:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167111:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167093:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167111:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167111:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167111:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167113:72: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167093:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167113:93: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167093:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167113:95: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167113:95: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167113:97: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167114:68: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167093:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167114:89: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167093:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167114:91: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167114:91: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167114:93: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_isIdentity__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167126:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167126:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167126:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167144:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167126:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167144:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167144:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167144:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167146:72: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167126:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167146:93: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167126:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167146:95: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167146:95: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167146:97: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167147:68: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167126:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167147:89: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167126:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167147:91: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167147:91: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167147:93: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_nnz(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167159:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167159:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167159:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167177:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167159:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167177:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167177:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167177:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167179:64: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167159:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167179:85: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167159:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167179:87: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167179:87: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167179:89: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167180:60: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167159:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167180:81: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167159:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167180:83: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167180:83: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167180:85: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_isEqual__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167192:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167192:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167192:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167193:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167192:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167193:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167193:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167193:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167213:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167192:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167213:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167213:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167213:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167221:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167192:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167221:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167221:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167221:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167223:69: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167192:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167223:90: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167192:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167223:92: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167223:92: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167223:94: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167224:65: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167192:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167224:86: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167192:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167224:88: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167224:88: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167224:90: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_repmat__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167236:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167236:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167236:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167248:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167236:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167248:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167248:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167248:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167260:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167236:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167260:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167260:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167260:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167272:62: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167236:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167272:83: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167236:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167272:85: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167272:85: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167272:87: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167273:58: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167236:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167273:79: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167236:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167273:81: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167273:81: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167273:83: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167276:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167236:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167276:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167276:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167276:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167236:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167276:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167276:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167276:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167276:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167276:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167276:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_unite__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167285:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167285:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167285:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167286:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167285:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167286:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167286:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167286:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167294:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167285:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167294:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167294:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167294:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167306:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167285:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167306:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167306:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167306:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167314:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167285:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167314:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167314:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167314:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167316:61: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167285:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167316:82: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167285:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167316:84: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167316:84: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167316:86: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167317:57: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167285:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167317:78: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167285:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167317:80: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167317:80: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167317:82: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167320:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167285:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167320:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167320:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167320:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167285:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167320:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167320:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167320:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167320:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167320:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167320:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_sumRows__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167329:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167329:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167329:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167335:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167329:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167335:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167335:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167335:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167347:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167329:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167347:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167347:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167347:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167349:63: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167329:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167349:84: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167329:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167349:86: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167349:86: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167349:88: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167350:59: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167329:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167350:80: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167329:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167350:82: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167350:82: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167350:84: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167353:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167329:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167353:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167353:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167353:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167329:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167353:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167353:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167353:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167353:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167353:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167353:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_sumCols__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167362:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167362:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167362:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167368:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167362:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167368:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167368:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167368:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167380:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167362:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167380:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167380:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167380:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167382:63: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167362:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167382:84: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167362:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167382:86: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167382:86: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167382:88: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167383:59: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167362:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167383:80: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167362:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167383:82: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167383:82: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167383:84: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167386:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167362:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167386:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167386:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167386:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167362:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167386:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167386:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167386:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167386:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167386:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167386:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_sumAll__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167395:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167395:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167395:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167401:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167395:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167401:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167401:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167401:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167413:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167395:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167413:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167413:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167413:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167415:62: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167395:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167415:83: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167395:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167415:85: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167415:85: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167415:87: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167416:58: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167395:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167416:79: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167395:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167416:81: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167416:81: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167416:83: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167419:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167395:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167419:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167419:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167419:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167395:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167419:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167419:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167419:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167419:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167419:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167419:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_trace__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167428:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167428:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167428:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167434:5: error: expected ‘;’ before ‘result’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167446:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167428:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167446:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167446:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167446:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167448:11: error: ‘result’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167448:61: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167428:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167448:82: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167428:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167448:84: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167448:84: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167448:86: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167449:7: error: ‘result’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167449:57: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167428:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167449:78: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167428:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167449:80: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167449:80: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167449:82: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167452:11: error: expected type-specifier before ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167452:11: error: expected ‘)’ before ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167452:96: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_makeDense__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167461:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167461:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167461:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167478:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167461:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167478:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167478:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167478:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167480:56: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167461:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167480:65: error: no matching function for call to ‘makeDense(int&)’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167480:65: note: candidate is:
In file included from /home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix_impl.hpp:28:0,
                 from /home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix.hpp:775,
                 from /home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:4604:
/home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix_tools.hpp:386:36: note: template<class DataType> void CasADi::makeDense(CasADi::Matrix<DataType>&)
/home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix_tools.hpp:386:36: note:   template argument deduction/substitution failed:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167481:52: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167461:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167481:61: error: no matching function for call to ‘makeDense(int&)’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167481:61: note: candidate is:
In file included from /home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix_impl.hpp:28:0,
                 from /home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix.hpp:775,
                 from /home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:4604:
/home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix_tools.hpp:386:36: note: template<class DataType> void CasADi::makeDense(CasADi::Matrix<DataType>&)
/home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix_tools.hpp:386:36: note:   template argument deduction/substitution failed:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_densify__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167493:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167493:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167493:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167499:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167493:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167499:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167499:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167499:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167511:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167493:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167511:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167511:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167511:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167513:63: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167493:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167513:84: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167493:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167513:86: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167513:86: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167513:88: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167514:59: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167493:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167514:80: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167493:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167514:82: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167514:82: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167514:84: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167517:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167493:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167517:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167517:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167517:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167493:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167517:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167517:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167517:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167517:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167517:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167517:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_makeSparse__SWIG_2(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167526:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167526:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167526:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167546:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167526:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167546:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167546:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167546:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167553:57: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167526:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167553:71: error: no matching function for call to ‘makeSparse(int&, double&)’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167553:71: note: candidate is:
In file included from /home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix_impl.hpp:28:0,
                 from /home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix.hpp:775,
                 from /home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:4604:
/home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix_tools.hpp:388:36: note: template<class DataType> void CasADi::makeSparse(CasADi::Matrix<DataType>&, double)
/home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix_tools.hpp:388:36: note:   template argument deduction/substitution failed:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167554:53: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167526:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167554:67: error: no matching function for call to ‘makeSparse(int&, double&)’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167554:67: note: candidate is:
In file included from /home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix_impl.hpp:28:0,
                 from /home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix.hpp:775,
                 from /home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:4604:
/home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix_tools.hpp:388:36: note: template<class DataType> void CasADi::makeSparse(CasADi::Matrix<DataType>&, double)
/home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix_tools.hpp:388:36: note:   template argument deduction/substitution failed:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_makeSparse__SWIG_3(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167566:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167566:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167566:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167583:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167566:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167583:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167583:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167583:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167585:57: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167566:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167585:66: error: no matching function for call to ‘makeSparse(int&)’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167585:66: note: candidate is:
In file included from /home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix_impl.hpp:28:0,
                 from /home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix.hpp:775,
                 from /home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:4604:
/home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix_tools.hpp:388:36: note: template<class DataType> void CasADi::makeSparse(CasADi::Matrix<DataType>&, double)
/home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix_tools.hpp:388:36: note:   template argument deduction/substitution failed:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167586:53: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167566:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167586:62: error: no matching function for call to ‘makeSparse(int&)’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167586:62: note: candidate is:
In file included from /home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix_impl.hpp:28:0,
                 from /home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix.hpp:775,
                 from /home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:4604:
/home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix_tools.hpp:388:36: note: template<class DataType> void CasADi::makeSparse(CasADi::Matrix<DataType>&, double)
/home/casadibot/slaves/linuxbot/full/source/./symbolic/matrix/matrix_tools.hpp:388:36: note:   template argument deduction/substitution failed:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_hasNonStructuralZeros(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167634:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167634:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167634:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167652:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167634:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167652:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167652:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167652:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167654:83: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167634:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167654:104: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167634:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167654:106: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167654:106: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167654:108: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167655:79: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167634:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167655:100: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167634:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167655:102: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167655:102: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167655:104: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_diag__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167667:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167667:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167667:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167673:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167667:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167673:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167673:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167673:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167685:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167667:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167685:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167685:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167685:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167687:60: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167667:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167687:81: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167667:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167687:83: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167687:83: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167687:85: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167688:56: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167667:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167688:77: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167667:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167688:79: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167688:79: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167688:81: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167691:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167667:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167691:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167691:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167691:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167667:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167691:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167691:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167691:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167691:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167691:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167691:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_blkdiag__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167700:32: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167700:34: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167700:67: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167700:67: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167700:69: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167700:69: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167700:77: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167706:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167700:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167706:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167706:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167706:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167718:40: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167700:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167718:42: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167718:42: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167718:75: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167718:75: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167718:77: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167718:77: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167718:80: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167720:63: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167700:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167720:97: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167700:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167720:99: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167720:99: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167720:132: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167720:132: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167720:134: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167720:134: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167720:136: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167721:59: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167700:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167721:93: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167700:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167721:95: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167721:95: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167721:128: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167721:128: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167721:130: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167721:130: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167721:132: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167724:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167700:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167724:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167724:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167724:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167700:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167724:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167724:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167724:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167724:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167724:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167724:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_polyval__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167733:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167733:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167733:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167734:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167733:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167734:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167734:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167734:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167742:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167733:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167742:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167742:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167742:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167754:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167733:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167754:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167754:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167754:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167762:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167733:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167762:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167762:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167762:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167764:63: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167733:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167764:84: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167733:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167764:86: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167764:86: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167764:88: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167765:59: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167733:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167765:80: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167733:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167765:82: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167765:82: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167765:84: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167768:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167733:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167768:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167768:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167768:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167733:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167768:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167768:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167768:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167768:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167768:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167768:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_addMultiple__SWIG_2(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167777:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167777:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167777:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167778:16: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167777:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167778:34: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167777:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167778:36: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167778:36: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167778:38: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167778:38: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167778:38: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167778:46: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167779:16: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167777:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167779:34: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167777:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167779:36: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167779:36: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167779:38: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167779:38: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167779:38: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167779:46: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167803:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167777:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167803:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167803:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167803:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167811:24: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167777:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167811:42: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167777:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167811:44: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167811:44: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167811:46: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167811:46: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167811:46: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167811:49: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167819:24: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167777:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167819:42: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167777:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167819:44: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167819:44: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167819:46: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167819:46: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167819:46: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167819:49: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167826:58: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167777:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167826:79: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167777:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167826:81: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167826:81: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167826:83: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167827:54: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167777:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167827:75: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167777:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167827:77: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167827:77: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167827:79: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_addMultiple__SWIG_3(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167839:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167839:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167839:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167840:16: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167839:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167840:34: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167839:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167840:36: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167840:36: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167840:38: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167840:38: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167840:38: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167840:46: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167841:16: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167839:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167841:34: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167839:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167841:36: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167841:36: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167841:38: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167841:38: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167841:38: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167841:46: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167862:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167839:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167862:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167862:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167862:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167870:24: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167839:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167870:42: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167839:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167870:44: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167870:44: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167870:46: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167870:46: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167870:46: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167870:49: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167878:24: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167839:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167878:42: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167839:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167878:44: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167878:44: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167878:46: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Tp, class _Alloc> class std::vector’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167878:46: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167878:46: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167878:49: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167880:58: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167839:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167880:79: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167839:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167880:81: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167880:81: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167880:83: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167881:54: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167839:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167881:75: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167839:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167881:77: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167881:77: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167881:79: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_veccat__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167949:32: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167949:34: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167949:67: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167949:67: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167949:69: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167949:69: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167949:77: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167955:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167949:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167955:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167955:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167955:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167967:40: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167949:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167967:42: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167967:42: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167967:75: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167967:75: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167967:77: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167967:77: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167967:80: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167969:62: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167949:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167969:96: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167949:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167969:98: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167969:98: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167969:131: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167969:131: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167969:133: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167969:133: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167969:135: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167970:58: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167949:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167970:92: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167949:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167970:94: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167970:94: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167970:127: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167970:127: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167970:129: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167970:129: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167970:131: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167973:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167949:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167973:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167973:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167973:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167949:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167973:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167973:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167973:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167973:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167973:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167973:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_vecNZcat__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167982:32: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167982:34: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167982:67: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167982:67: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167982:69: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167982:69: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167982:77: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167988:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167982:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167988:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167988:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167988:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168000:40: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167982:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168000:42: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168000:42: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168000:75: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168000:75: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168000:77: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168000:77: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168000:80: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168002:64: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167982:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168002:98: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167982:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168002:100: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168002:100: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168002:133: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168002:133: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168002:135: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168002:135: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168002:137: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168003:60: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167982:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168003:94: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167982:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168003:96: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168003:96: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168003:129: error: type/value mismatch at argument 1 in template parameter list for ‘template<class _Alloc> class std::allocator’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168003:129: error:   expected a type, got ‘Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168003:131: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168003:131: error: template argument 2 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168003:133: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168006:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167982:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168006:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168006:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168006:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:167982:32: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168006:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168006:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168006:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168006:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168006:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168006:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_project(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168015:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168015:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168015:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168024:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168015:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168024:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168024:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168024:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168036:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168015:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168036:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168036:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168036:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168046:63: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168015:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168046:84: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168015:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168046:86: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168046:86: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168046:88: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168047:59: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168015:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168047:80: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168015:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168047:82: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168047:82: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168047:84: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168050:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168015:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168050:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168050:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168050:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168015:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168050:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168050:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168050:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168050:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168050:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168050:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_sprank(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168059:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168059:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168059:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168077:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168059:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168077:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168077:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168077:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168079:67: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168059:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168079:88: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168059:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168079:90: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168079:90: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168079:92: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168080:63: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168059:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168080:84: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168059:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168080:86: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168080:86: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168080:88: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx: In function ‘octave_value_list _wrap_kron__SWIG_1(const octave_value_list&, int)’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168092:19: error: ‘T’ was not declared in this scope
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168092:21: error: template argument 1 is invalid
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168092:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168093:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168092:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168093:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168093:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168093:29: error: invalid type in declaration before ‘=’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168101:19: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168092:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168101:21: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168101:21: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168101:29: error: invalid type in declaration before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168113:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168092:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168113:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168113:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168113:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168121:27: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168092:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168121:29: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168121:29: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168121:32: error: expected primary-expression before ‘)’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168123:60: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168092:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168123:81: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168092:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168123:83: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168123:83: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168123:85: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168124:56: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168092:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168124:77: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168092:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168124:79: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168124:79: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168124:81: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168127:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168092:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168127:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168127:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168127:11: error: the value of ‘T’ is not usable in a constant expression
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168092:19: note: ‘T’ was not declared ‘constexpr’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168127:11: error: type/value mismatch at argument 1 in template parameter list for ‘template<class T> class CasADi::Matrix’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168127:11: error:   expected a type, got ‘T’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168127:11: error: expected primary-expression before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168127:11: error: expected ‘)’ before ‘const’
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168127:150: error: expected ‘)’ before ‘;’ token
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadiOCTAVE_wrap.cxx:168127:150: error: expected ‘)’ before ‘;’ token
make[3]: *** [swig/CMakeFiles/casadi_octave.dir/casadiOCTAVE_wrap.cxx.o] Error 1
make[2]: *** [swig/CMakeFiles/casadi_octave.dir/all] Error 2
make[1]: *** [CMakeFiles/octave.dir/rule] Error 2
make: *** [octave] Error 2

```
