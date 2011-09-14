The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was f0427cb7f580c60fd5d5db125ed418f18b3b6d03 -\> 506ee893903f9280f5a2bd204c57c4085a23bedd. 
Here's the log file: 
```
== Testing started Wed, 14 Sep 2011 11:01:52 +0000 ==
=== begin STDERR ===
In file included from /home/jg/programs/casadi/trunktester/testbed/interfaces/qpoases/qpoases_internal.cpp:23:0:
/home/jg/programs/casadi/trunktester/testbed/interfaces/qpoases/qpoases_internal.hpp:28:23: fatal error: qpOASES.hpp: No such file or directory
compilation terminated.
make[2]: *** [interfaces/qpoases/CMakeFiles/qpoases_interface.dir/qpoases_internal.o] Error 1
make[1]: *** [interfaces/qpoases/CMakeFiles/qpoases_interface.dir/all] Error 2
make: *** [all] Error 2
=== end STDERR ===
=== begin STDOUT ===
[  0%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/mx_function_internal.o
[  0%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/c_function.o
[  0%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/c_function_internal.o
[  1%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/external_function.o
[  1%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/external_function_internal.o
[  1%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/jacobian.o
[  1%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/jacobian_internal.o
[  2%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/linear_solver.o
[  2%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/linear_solver_internal.o
[  2%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/implicit_function.o
[  3%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/implicit_function_internal.o
[  3%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/integrator.o
[  3%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/integrator_internal.o
[  3%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/nlp_solver.o
[  4%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/nlp_solver_internal.o
[  4%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/simulator.o
[  4%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/simulator_internal.o
[  4%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/parallelizer.o
[  5%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/parallelizer_internal.o
[  5%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/ocp_solver.o
[  5%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/ocp_solver_internal.o
[  5%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/qp_solver.o
[  6%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/qp_solver_internal.o
[  6%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/fx_tools.o
Linking CXX static library ../lib/libcasadi.a
[ 17%] Built target casadi
Scanning dependencies of target optimal_control
[ 17%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/optimica_ocp.o
[ 18%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/variable.o
[ 18%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/variable_internal.o
[ 18%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/variable_tools.o
[ 19%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/fmi_parser.o
[ 19%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/fmi_parser_internal.o
[ 19%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/xml_node.o
[ 19%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/xml_arg.o
[ 20%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/ocp_tools.o
[ 20%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/multiple_shooting.o
[ 20%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/multiple_shooting_internal.o
Linking CXX static library ../lib/liboptimal_control.a
[ 20%] Built target optimal_control
Scanning dependencies of target nonlinear_programming
[ 20%] Building CXX object nonlinear_programming/CMakeFiles/nonlinear_programming.dir/sqp_method.o
[ 20%] Building CXX object nonlinear_programming/CMakeFiles/nonlinear_programming.dir/sqp_internal.o
Linking CXX static library ../lib/libnonlinear_programming.a
[ 20%] Built target nonlinear_programming
Linking CXX executable ../bin/casadi_error_handling
[ 21%] Built target casadi_error_handling
Scanning dependencies of target csparse_interface
[ 21%] Building CXX object interfaces/csparse/CMakeFiles/csparse_interface.dir/csparse.o
[ 21%] Building CXX object interfaces/csparse/CMakeFiles/csparse_interface.dir/csparse_internal.o
Linking CXX static library ../../lib/libcsparse_interface.a
[ 21%] Built target csparse_interface
Scanning dependencies of target sundials_interface
[ 22%] Building CXX object interfaces/sundials/CMakeFiles/sundials_interface.dir/cvodes_internal.o
[ 22%] Building CXX object interfaces/sundials/CMakeFiles/sundials_interface.dir/cvodes_integrator.o
[ 22%] Building CXX object interfaces/sundials/CMakeFiles/sundials_interface.dir/idas_internal.o
[ 22%] Building CXX object interfaces/sundials/CMakeFiles/sundials_interface.dir/idas_integrator.o
[ 23%] Building CXX object interfaces/sundials/CMakeFiles/sundials_interface.dir/kinsol_internal.o
[ 23%] Building CXX object interfaces/sundials/CMakeFiles/sundials_interface.dir/kinsol_solver.o
Linking CXX static library ../../lib/libsundials_interface.a
[ 23%] Built target sundials_interface
[ 38%] Built target csparse
[ 39%] Built target tinyxml
Scanning dependencies of target ipopt_interface
[ 40%] Building CXX object interfaces/ipopt/CMakeFiles/ipopt_interface.dir/ipopt_solver.o
[ 40%] Building CXX object interfaces/ipopt/CMakeFiles/ipopt_interface.dir/ipopt_internal.o
[ 40%] Building CXX object interfaces/ipopt/CMakeFiles/ipopt_interface.dir/ipopt_nlp.o
[ 40%] Building CXX object interfaces/ipopt/CMakeFiles/ipopt_interface.dir/ipopt_qp_internal.o
[ 41%] Building CXX object interfaces/ipopt/CMakeFiles/ipopt_interface.dir/ipopt_qp_solver.o
Linking CXX static library ../../lib/libipopt_interface.a
[ 41%] Built target ipopt_interface
Scanning dependencies of target cstr
[ 42%] Building CXX object examples/CMakeFiles/cstr.dir/cstr.o
Linking CXX executable ../bin/cstr
[ 42%] Built target cstr
Scanning dependencies of target det_minor_mx
[ 42%] Building CXX object examples/CMakeFiles/det_minor_mx.dir/det_minor_mx.o
Linking CXX executable ../bin/det_minor_mx
[ 42%] Built target det_minor_mx
Scanning dependencies of target multiple_shooting_from_scratch
[ 42%] Building CXX object examples/CMakeFiles/multiple_shooting_from_scratch.dir/multiple_shooting_from_scratch.o
Linking CXX executable ../bin/multiple_shooting_from_scratch
[ 42%] Built target multiple_shooting_from_scratch
Scanning dependencies of target rocket_ipopt
[ 42%] Building CXX object examples/CMakeFiles/rocket_ipopt.dir/rocket_ipopt.o
Linking CXX executable ../bin/rocket_ipopt
[ 42%] Built target rocket_ipopt
Scanning dependencies of target rocket_ipopt_sundials
[ 42%] Building CXX object examples/CMakeFiles/rocket_ipopt_sundials.dir/rocket_ipopt_sundials.o
Linking CXX executable ../bin/rocket_ipopt_sundials
[ 42%] Built target rocket_ipopt_sundials
Scanning dependencies of target rocket_mx_and_sx
[ 43%] Building CXX object examples/CMakeFiles/rocket_mx_and_sx.dir/rocket_mx_and_sx.o
Linking CXX executable ../bin/rocket_mx_and_sx
[ 43%] Built target rocket_mx_and_sx
[ 93%] Built target superlu
Scanning dependencies of target superlu_interface
[ 93%] Building CXX object interfaces/superlu/CMakeFiles/superlu_interface.dir/superlu.o
[ 94%] Building CXX object interfaces/superlu/CMakeFiles/superlu_interface.dir/superlu_internal.o
Linking CXX static library ../../lib/libsuperlu_interface.a
[ 94%] Built target superlu_interface
Scanning dependencies of target lapack_interface
[ 94%] Building CXX object interfaces/lapack/CMakeFiles/lapack_interface.dir/lapack_lu_dense.o
[ 94%] Building CXX object interfaces/lapack/CMakeFiles/lapack_interface.dir/lapack_qr_dense.o
Linking CXX static library ../../lib/liblapack_interface.a
[ 94%] Built target lapack_interface
Scanning dependencies of target sundials_testing
[ 94%] Building CXX object examples/CMakeFiles/sundials_testing.dir/sundials_testing.o
Linking CXX executable ../bin/sundials_testing
[ 94%] Built target sundials_testing
Scanning dependencies of target test_csparse_casadi
[ 94%] Building CXX object examples/CMakeFiles/test_csparse_casadi.dir/test_csparse_casadi.o
Linking CXX executable ../bin/test_csparse_casadi
[ 94%] Built target test_csparse_casadi
Scanning dependencies of target test_superlu_casadi
[ 95%] Building CXX object examples/CMakeFiles/test_superlu_casadi.dir/test_superlu_casadi.o
Linking CXX executable ../bin/test_superlu_casadi
[ 95%] Built target test_superlu_casadi
Scanning dependencies of target vdp_multiple_shooting
[ 95%] Building CXX object examples/CMakeFiles/vdp_multiple_shooting.dir/vdp_multiple_shooting.o
Linking CXX executable ../bin/vdp_multiple_shooting
[ 95%] Built target vdp_multiple_shooting
[ 95%] Built target test_dump
[ 96%] Built target xmltest
Scanning dependencies of target acado_interface
[ 96%] Building CXX object interfaces/acado/CMakeFiles/acado_interface.dir/acado_function.o
[ 97%] Building CXX object interfaces/acado/CMakeFiles/acado_interface.dir/acado_ocp.o
[ 97%] Building CXX object interfaces/acado/CMakeFiles/acado_interface.dir/acado_ocp_internal.o
[ 97%] Building CXX object interfaces/acado/CMakeFiles/acado_interface.dir/acado_integrator.o
[ 97%] Building CXX object interfaces/acado/CMakeFiles/acado_interface.dir/acado_integrator_internal.o
[ 98%] Building CXX object interfaces/acado/CMakeFiles/acado_interface.dir/acado_integrator_backend.o
Linking CXX static library ../../lib/libacado_interface.a
[ 98%] Built target acado_interface
Scanning dependencies of target qpoases_interface
[ 98%] Building CXX object interfaces/qpoases/CMakeFiles/qpoases_interface.dir/qpoases_internal.o
=== end STDOUT ===
== Testing ended Wed, 14 Sep 2011 11:08:54 +0000 ==

