The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 30d352b9d4d35fda095707359513df784981a7f1, 3046]. 
Here's the log file for step 'all': 
```
Scanning dependencies of target casadi
[  1%] Building CXX object casadi/CMakeFiles/casadi.dir/casadi_types.o
[  1%] Building CXX object casadi/CMakeFiles/casadi.dir/casadi_options.o
[  2%] Building CXX object casadi/CMakeFiles/casadi.dir/printable_object.o
[  2%] Building CXX object casadi/CMakeFiles/casadi.dir/shared_object.o
[  2%] Building CXX object casadi/CMakeFiles/casadi.dir/cached_object.o
[  3%] Building CXX object casadi/CMakeFiles/casadi.dir/generic_type.o
[  3%] Building CXX object casadi/CMakeFiles/casadi.dir/generic_type_internal.o
[  4%] Building CXX object casadi/CMakeFiles/casadi.dir/options_functionality.o
[  4%] Building CXX object casadi/CMakeFiles/casadi.dir/stl_vector_tools.o
[  4%] Building CXX object casadi/CMakeFiles/casadi.dir/matrix/crs_sparsity.o
[  5%] Building CXX object casadi/CMakeFiles/casadi.dir/matrix/crs_sparsity_internal.o
[  5%] Building CXX object casadi/CMakeFiles/casadi.dir/matrix/slice.o
[  6%] Building CXX object casadi/CMakeFiles/casadi.dir/matrix/matrix_tools.o
[  6%] Building CXX object casadi/CMakeFiles/casadi.dir/matrix/sparsity_tools.o
[  6%] Building CXX object casadi/CMakeFiles/casadi.dir/sx/sx.o
[  7%] Building CXX object casadi/CMakeFiles/casadi.dir/sx/sx_node.o
[  7%] Building CXX object casadi/CMakeFiles/casadi.dir/sx/sx_tools.o
[  8%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/mx.o
[  8%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/mx_node.o
[  8%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/constant_mx.o
[ 10%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/symbolic_mx.o
[ 10%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/unary_mx.o
[ 11%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/binary_mx.o
[ 11%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/multiplication.o
[ 11%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/evaluation_mx.o
[ 12%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/norm.o
[ 12%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/mapping.o
[ 12%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/densification.o
[ 13%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/if_else_node.o
[ 13%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/multiple_output.o
[ 14%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/jacobian_reference.o
[ 14%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/mx_tools.o
[ 14%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/fx.o
[ 15%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/fx_internal.o
[ 15%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/sx_function.o
[ 16%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/sx_function_internal.o
[ 16%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/mx_function.o
[ 16%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/mx_function_internal.o
[ 17%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/c_function.o
[ 17%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/c_function_internal.o
[ 18%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/external_function.o
[ 18%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/external_function_internal.o
[ 18%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/jacobian.o
[ 20%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/jacobian_internal.o
[ 20%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/linear_solver.o
[ 21%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/linear_solver_internal.o
[ 21%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/implicit_function.o
[ 21%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/implicit_function_internal.o
[ 22%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/integrator.o
[ 22%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/integrator_internal.o
[ 23%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/nlp_solver.o
[ 23%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/nlp_solver_internal.o
[ 23%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/simulator.o
[ 24%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/simulator_internal.o
[ 24%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/control_simulator.o
[ 25%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/control_simulator_internal.o
[ 25%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/parallelizer.o
[ 25%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/parallelizer_internal.o
[ 26%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/ocp_solver.o
[ 26%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/ocp_solver_internal.o
[ 26%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/qp_solver.o
[ 27%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/qp_solver_internal.o
[ 27%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/fx_tools.o
[ 28%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/xfunction_tools.o
[ 28%] Building CXX object casadi/CMakeFiles/casadi.dir/autogenerated.o
Linking CXX static library ../lib/libcasadi.a
[ 28%] Built target casadi
Scanning dependencies of target optimal_control
[ 28%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/variable.o
[ 30%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/variable_internal.o
[ 30%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/variable_tools.o
[ 30%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/symbolic_ocp.o
[ 31%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/xml_node.o
[ 31%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/ocp_tools.o
[ 32%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/multiple_shooting.o
[ 32%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/multiple_shooting_internal.o
[ 32%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/collocation.o
[ 33%] Building CXX object optimal_control/CMakeFiles/optimal_control.dir/collocation_internal.o
Linking CXX static library ../lib/liboptimal_control.a
[ 33%] Built target optimal_control
Scanning dependencies of target nonlinear_programming
[ 34%] Building CXX object nonlinear_programming/CMakeFiles/nonlinear_programming.dir/symbolic_nlp.o
[ 34%] Building CXX object nonlinear_programming/CMakeFiles/nonlinear_programming.dir/sqp_method.o
[ 34%] Building CXX object nonlinear_programming/CMakeFiles/nonlinear_programming.dir/sqp_internal.o
[ 35%] Building CXX object nonlinear_programming/CMakeFiles/nonlinear_programming.dir/ip_method.o
[ 35%] Building CXX object nonlinear_programming/CMakeFiles/nonlinear_programming.dir/ip_internal.o
[ 36%] Building CXX object nonlinear_programming/CMakeFiles/nonlinear_programming.dir/lifted_sqp.o
[ 36%] Building CXX object nonlinear_programming/CMakeFiles/nonlinear_programming.dir/lifted_sqp_internal.o
Linking CXX static library ../lib/libnonlinear_programming.a
[ 36%] Built target nonlinear_programming
Scanning dependencies of target integration
[ 36%] Building CXX object integration/CMakeFiles/integration.dir/collocation_integrator.o
[ 37%] Building CXX object integration/CMakeFiles/integration.dir/collocation_integrator_internal.o
[ 37%] Building CXX object integration/CMakeFiles/integration.dir/rk_integrator.o
[ 38%] Building CXX object integration/CMakeFiles/integration.dir/rk_integrator_internal.o
Linking CXX static library ../lib/libintegration.a
[ 38%] Built target integration
Scanning dependencies of target casadi_error_handling
[ 38%] Building CXX object examples/cplusplus/CMakeFiles/casadi_error_handling.dir/casadi_error_handling.o
Linking CXX executable ../../bin/casadi_error_handling
[ 38%] Built target casadi_error_handling
Scanning dependencies of target ipopt_interface
[ 38%] Building CXX object interfaces/ipopt/CMakeFiles/ipopt_interface.dir/ipopt_solver.o
[ 38%] Building CXX object interfaces/ipopt/CMakeFiles/ipopt_interface.dir/ipopt_internal.o
[ 40%] Building CXX object interfaces/ipopt/CMakeFiles/ipopt_interface.dir/ipopt_nlp.o
[ 40%] Building CXX object interfaces/ipopt/CMakeFiles/ipopt_interface.dir/ipopt_qp_internal.o
[ 41%] Building CXX object interfaces/ipopt/CMakeFiles/ipopt_interface.dir/ipopt_qp_solver.o
Linking CXX static library ../../lib/libipopt_interface.a
[ 41%] Built target ipopt_interface
Scanning dependencies of target tinyxml
[ 41%] Building CXX object external_packages/tinyxml/CMakeFiles/tinyxml.dir/tinystr.o
[ 41%] Building CXX object external_packages/tinyxml/CMakeFiles/tinyxml.dir/tinyxml.o
[ 42%] Building CXX object external_packages/tinyxml/CMakeFiles/tinyxml.dir/tinyxmlerror.o
[ 42%] Building CXX object external_packages/tinyxml/CMakeFiles/tinyxml.dir/tinyxmlparser.o
[ 43%] Building CXX object external_packages/tinyxml/CMakeFiles/tinyxml.dir/dump.o
Linking CXX static library ../../lib/libtinyxml.a
[ 43%] Built target tinyxml
Scanning dependencies of target sundials-2.5mod
[ 43%] Building C object external_packages/sundials-2.5mod/CMakeFiles/sundials-2.5mod.dir/src/nvec_ser/nvector_serial.o
[ 43%] Building C object external_packages/sundials-2.5mod/CMakeFiles/sundials-2.5mod.dir/src/sundials/sundials_band.o
/home/casadibot/slaves/trunktesterbot/full/source/external_packages/sundials-2.5mod/src/sundials/sundials_band.c:35:10: error: conflicting types for ‘BandGBTRF’
/usr/local/include/sundials/sundials_band.h:79:21: note: previous declaration of ‘BandGBTRF’ was here
/home/casadibot/slaves/trunktesterbot/full/source/external_packages/sundials-2.5mod/src/sundials/sundials_band.c: In function ‘BandGBTRF’:
/home/casadibot/slaves/trunktesterbot/full/source/external_packages/sundials-2.5mod/src/sundials/sundials_band.c:37:3: warning: passing argument 6 of ‘bandGBTRF’ from incompatible pointer type [enabled by default]
/usr/local/include/sundials/sundials_band.h:80:21: note: expected ‘int *’ but argument is of type ‘long int *’
/home/casadibot/slaves/trunktesterbot/full/source/external_packages/sundials-2.5mod/src/sundials/sundials_band.c: At top level:
/home/casadibot/slaves/trunktesterbot/full/source/external_packages/sundials-2.5mod/src/sundials/sundials_band.c:40:6: error: conflicting types for ‘BandGBTRS’
/usr/local/include/sundials/sundials_band.h:99:22: note: previous declaration of ‘BandGBTRS’ was here
/home/casadibot/slaves/trunktesterbot/full/source/external_packages/sundials-2.5mod/src/sundials/sundials_band.c: In function ‘BandGBTRS’:
/home/casadibot/slaves/trunktesterbot/full/source/external_packages/sundials-2.5mod/src/sundials/sundials_band.c:42:3: warning: passing argument 5 of ‘bandGBTRS’ from incompatible pointer type [enabled by default]
/usr/local/include/sundials/sundials_band.h:100:22: note: expected ‘int *’ but argument is of type ‘long int *’
/home/casadibot/slaves/trunktesterbot/full/source/external_packages/sundials-2.5mod/src/sundials/sundials_band.c: At top level:
/home/casadibot/slaves/trunktesterbot/full/source/external_packages/sundials-2.5mod/src/sundials/sundials_band.c:45:6: error: conflicting types for ‘BandCopy’
/usr/local/include/sundials/sundials_band.h:117:22: note: previous declaration of ‘BandCopy’ was here
/home/casadibot/slaves/trunktesterbot/full/source/external_packages/sundials-2.5mod/src/sundials/sundials_band.c:61:10: error: conflicting types for ‘bandGBTRF’
/usr/local/include/sundials/sundials_band.h:80:21: note: previous declaration of ‘bandGBTRF’ was here
/home/casadibot/slaves/trunktesterbot/full/source/external_packages/sundials-2.5mod/src/sundials/sundials_band.c:167:6: error: conflicting types for ‘bandGBTRS’
/usr/local/include/sundials/sundials_band.h:100:22: note: previous declaration of ‘bandGBTRS’ was here
/home/casadibot/slaves/trunktesterbot/full/source/external_packages/sundials-2.5mod/src/sundials/sundials_band.c:199:6: error: conflicting types for ‘bandCopy’
/usr/local/include/sundials/sundials_band.h:118:22: note: previous declaration of ‘bandCopy’ was here
/home/casadibot/slaves/trunktesterbot/full/source/external_packages/sundials-2.5mod/src/sundials/sundials_band.c:215:6: error: conflicting types for ‘bandScale’
/usr/local/include/sundials/sundials_band.h:136:22: note: previous declaration of ‘bandScale’ was here
/home/casadibot/slaves/trunktesterbot/full/source/external_packages/sundials-2.5mod/src/sundials/sundials_band.c:229:6: error: conflicting types for ‘bandAddIdentity’
/usr/local/include/sundials/sundials_band.h:147:22: note: previous declaration of ‘bandAddIdentity’ was here
make[2]: *** [external_packages/sundials-2.5mod/CMakeFiles/sundials-2.5mod.dir/src/sundials/sundials_band.o] Error 1
make[1]: *** [external_packages/sundials-2.5mod/CMakeFiles/sundials-2.5mod.dir/all] Error 2
make: *** [all] Error 2

