The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 9cf2e8ce7781d4f799e3e8990eb0fedf0aa97f72 -\> 69487c992b03ec686a7eee58cf60787f9bfb25ff. 
Here's the log file: 
```
== Testing started Sun, 20 Nov 2011 10:50:29 +0000 ==
=== begin STDERR ===
../lib/libcasadi.a(sx.o):(.bss+0x70): multiple definition of `CasADi::TypeName<double>::name'
../lib/libcasadi.a(matrix_tools.o):(.bss._ZN6CasADi8TypeNameIdE4nameE[CasADi::TypeName<double>::name]+0x0): first defined here
collect2: ld returned 1 exit status
make[2]: *** [bin/cstr] Error 1
make[1]: *** [examples/CMakeFiles/cstr.dir/all] Error 2
=== end STDERR ===
=== begin STDOUT ===
Scanning dependencies of target casadi
[  0%] Building CXX object casadi/CMakeFiles/casadi.dir/matrix/slice.o
[  0%] Building CXX object casadi/CMakeFiles/casadi.dir/matrix/matrix_tools.o
[  0%] Building CXX object casadi/CMakeFiles/casadi.dir/sx/sx.o
[  0%] Building CXX object casadi/CMakeFiles/casadi.dir/sx/sx_node.o
[  0%] Building CXX object casadi/CMakeFiles/casadi.dir/sx/binary_sx_node.o
[  1%] Building CXX object casadi/CMakeFiles/casadi.dir/sx/sx_tools.o
[  1%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/mx.o
[  1%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/mx_node.o
[  1%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/mx_constant.o
[  2%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/symbolic_mx_node.o
[  2%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/unary_op.o
[  2%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/binary_op.o
[  3%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/multiplication.o
[  3%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/evaluation.o
[  3%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/norm.o
[  3%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/mapping.o
[  4%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/inverse_mapping.o
[  4%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/densification.o
[  4%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/if_else_node.o
[  4%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/multiple_output.o
[  5%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/jacobian_reference.o
[  5%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/mx_tools.o
[  5%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/fx.o
[  5%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/fx_internal.o
[  6%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/x_function.o
[  6%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/x_function_internal.o
[  6%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/sx_function.o
[  7%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/sx_function_internal.o
[  7%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/mx_function.o
[  7%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/mx_function_internal.o
[  7%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/c_function.o
[  8%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/c_function_internal.o
[  8%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/external_function.o
[  8%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/external_function_internal.o
[  8%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/jacobian.o
[  9%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/jacobian_internal.o
[  9%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/linear_solver.o
[  9%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/linear_solver_internal.o
[  9%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/implicit_function.o
[ 10%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/implicit_function_internal.o
[ 10%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/integrator.o
[ 10%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/integrator_internal.o
[ 11%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/nlp_solver.o
[ 11%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/nlp_solver_internal.o
[ 11%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/simulator.o
[ 11%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/simulator_internal.o
[ 12%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/parallelizer.o
[ 12%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/parallelizer_internal.o
[ 12%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/ocp_solver.o
[ 12%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/ocp_solver_internal.o
[ 13%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/qp_solver.o
[ 13%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/qp_solver_internal.o
[ 13%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/function_io.o
[ 13%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/fx_tools.o
Linking CXX static library ../lib/libcasadi.a
[ 17%] Built target casadi
Scanning dependencies of target optimal_control
[ 17%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/variable.o
[ 17%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/variable_internal.o
[ 17%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/variable_tools.o
[ 18%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/flat_ocp.o
[ 18%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/flat_ocp_internal.o
[ 20%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/ocp_tools.o
[ 20%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/multiple_shooting.o
[ 20%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/multiple_shooting_internal.o
Linking CXX static library ../lib/liboptimal_control.a
[ 20%] Built target optimal_control
Scanning dependencies of target nonlinear_programming
[ 20%] Building CXX object nonlinear_programming/CMakeFiles/nonlinear_programming.dir/sqp_method.o
[ 21%] Building CXX object nonlinear_programming/CMakeFiles/nonlinear_programming.dir/sqp_internal.o
Linking CXX static library ../lib/libnonlinear_programming.a
[ 21%] Built target nonlinear_programming
Scanning dependencies of target integration
[ 21%] Building CXX object integration/CMakeFiles/integration.dir/collocation_integrator.o
[ 22%] Building CXX object integration/CMakeFiles/integration.dir/collocation_integrator_internal.o
Linking CXX static library ../lib/libintegration.a
[ 22%] Built target integration
Linking CXX executable ../bin/casadi_error_handling
[ 23%] Built target casadi_error_handling
Scanning dependencies of target sundials_interface
[ 24%] Building CXX object interfaces/sundials/CMakeFiles/sundials_interface.dir/cvodes_internal.o
[ 24%] Building CXX object interfaces/sundials/CMakeFiles/sundials_interface.dir/cvodes_integrator.o
[ 24%] Building CXX object interfaces/sundials/CMakeFiles/sundials_interface.dir/idas_internal.o
[ 24%] Building CXX object interfaces/sundials/CMakeFiles/sundials_interface.dir/idas_integrator.o
[ 25%] Building CXX object interfaces/sundials/CMakeFiles/sundials_interface.dir/kinsol_internal.o
[ 25%] Building CXX object interfaces/sundials/CMakeFiles/sundials_interface.dir/kinsol_solver.o
Linking CXX static library ../../lib/libsundials_interface.a
[ 25%] Built target sundials_interface
[ 26%] Built target tinyxml
Scanning dependencies of target ipopt_interface
[ 26%] Building CXX object interfaces/ipopt/CMakeFiles/ipopt_interface.dir/ipopt_solver.o
[ 26%] Building CXX object interfaces/ipopt/CMakeFiles/ipopt_interface.dir/ipopt_internal.o
[ 26%] Building CXX object interfaces/ipopt/CMakeFiles/ipopt_interface.dir/ipopt_nlp.o
[ 27%] Building CXX object interfaces/ipopt/CMakeFiles/ipopt_interface.dir/ipopt_qp_internal.o
[ 27%] Building CXX object interfaces/ipopt/CMakeFiles/ipopt_interface.dir/ipopt_qp_solver.o
Linking CXX static library ../../lib/libipopt_interface.a
[ 27%] Built target ipopt_interface
Scanning dependencies of target csparse_interface
[ 27%] Building CXX object interfaces/csparse/CMakeFiles/csparse_interface.dir/csparse.o
[ 27%] Building CXX object interfaces/csparse/CMakeFiles/csparse_interface.dir/csparse_internal.o
Linking CXX static library ../../lib/libcsparse_interface.a
[ 27%] Built target csparse_interface
[ 42%] Built target csparse
Scanning dependencies of target cstr
[ 42%] Building CXX object examples/CMakeFiles/cstr.dir/cstr.o
Linking CXX executable ../bin/cstr
=== end STDOUT ===
== Testing ended Sun, 20 Nov 2011 11:00:10 +0000 ==

