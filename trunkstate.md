The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was []. 
Here's the log file for step 'all': 
```
Scanning dependencies of target casadi
[  0%] Building CXX object casadi/CMakeFiles/casadi.dir/casadi_types.o
[  0%] Building CXX object casadi/CMakeFiles/casadi.dir/casadi_options.o
[  1%] Building CXX object casadi/CMakeFiles/casadi.dir/printable_object.o
[  1%] Building CXX object casadi/CMakeFiles/casadi.dir/shared_object.o
[  1%] Building CXX object casadi/CMakeFiles/casadi.dir/cached_object.o
[  1%] Building CXX object casadi/CMakeFiles/casadi.dir/generic_type.o
[  2%] Building CXX object casadi/CMakeFiles/casadi.dir/generic_type_internal.o
[  2%] Building CXX object casadi/CMakeFiles/casadi.dir/options_functionality.o
[  2%] Building CXX object casadi/CMakeFiles/casadi.dir/stl_vector_tools.o
[  2%] Building CXX object casadi/CMakeFiles/casadi.dir/matrix/crs_sparsity.o
[  3%] Building CXX object casadi/CMakeFiles/casadi.dir/matrix/crs_sparsity_internal.o
[  3%] Building CXX object casadi/CMakeFiles/casadi.dir/matrix/slice.o
[  3%] Building CXX object casadi/CMakeFiles/casadi.dir/matrix/matrix_tools.o
[  3%] Building CXX object casadi/CMakeFiles/casadi.dir/matrix/sparsity_tools.o
[  4%] Building CXX object casadi/CMakeFiles/casadi.dir/sx/sx.o
[  4%] Building CXX object casadi/CMakeFiles/casadi.dir/sx/sx_node.o
[  4%] Building CXX object casadi/CMakeFiles/casadi.dir/sx/sx_tools.o
[  4%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/mx.o
[  5%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/mx_node.o
[  5%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/constant_mx.o
[  5%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/symbolic_mx.o
[  5%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/unary_mx.o
[  6%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/binary_mx.o
[  6%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/multiplication.o
[  6%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/evaluation_mx.o
[  6%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/norm.o
[  7%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/mapping.o
[  7%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/densification.o
[  7%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/if_else_node.o
[  7%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/multiple_output.o
[  8%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/jacobian_reference.o
[  8%] Building CXX object casadi/CMakeFiles/casadi.dir/mx/mx_tools.o
[  8%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/fx.o
[  8%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/fx_internal.o
[  9%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/sx_function.o
[  9%] Building CXX object casadi/CMakeFiles/casadi.dir/fx/sx_function_internal.o
/home/casadibot/slaves/trunktesterbot/full/source/casadi/fx/sx_function_internal.cpp:37:31: fatal error: llvm/DerivedTypes.h: No such file or directory
compilation terminated.
make[2]: *** [casadi/CMakeFiles/casadi.dir/fx/sx_function_internal.o] Error 1
make[1]: *** [casadi/CMakeFiles/casadi.dir/all] Error 2
make: *** [all] Error 2

