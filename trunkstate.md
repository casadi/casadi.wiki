The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [f7b20239dfc153fb9a917c0c4c0f66f810074000](https://github.com/casadi/casadi/commit/f7b20239dfc153fb9a917c0c4c0f66f810074000), changelist c9c3583, dda63e9, 8c2d6b0, 5e86eaf, b14ac80, 90157a7, 7cb303e, 6645a03, 643d5ca, 67cbaf0, bfe6588, f7b2023. 
 Here's the log file for step 'all': 
```
[  0%] Built target casadi_tinyxml
[ 12%] Built target casadi_csparse
[ 24%] [ 24%] Built target casadi_sundials
Built target casadi_runtime_embedded
[ 28%] Built target casadi_qpoases
[ 43%] Built target casadi_dsdp
Scanning dependencies of target profilereport
[ 44%] Building CXX object misc/CMakeFiles/profilereport.dir/profilereport.cpp.o
Scanning dependencies of target casadi_core
[ 44%] [ 46%] [ 46%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/shared_object.cpp.o
Building CXX object casadi/core/CMakeFiles/casadi_core.dir/__/__/casadi_meta.cpp.o
Building CXX object casadi/core/CMakeFiles/casadi_core.dir/casadi_instantiations.cpp.o
[ 46%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/weak_ref.cpp.o
[ 46%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/generic_type.cpp.o
[ 46%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/options_functionality.cpp.o
Linking CXX executable ../bin/profilereport
[ 46%] Built target profilereport
[ 47%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/std_vector_tools.cpp.o
[ 47%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/functor.cpp.o
[ 47%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/functor_internal.cpp.o
[ 48%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/matrix/sparsity.cpp.o
[ 48%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/matrix/sparsity_internal.cpp.o
[ 48%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/matrix/slice.cpp.o
[ 48%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/matrix/matrix_tools.cpp.o
[ 48%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/matrix/sparsity_tools.cpp.o
[ 48%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/sx/sx_element.cpp.o
[ 50%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/sx/sx_node.cpp.o
[ 50%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/sx/sx_tools.cpp.o
[ 50%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/mx.cpp.o
[ 50%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/mx_node.cpp.o
[ 50%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/constant_mx.cpp.o
[ 51%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/symbolic_mx.cpp.o
[ 51%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/unary_mx.cpp.o
[ 51%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/call_function.cpp.o
[ 51%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/norm.cpp.o
[ 51%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/transpose.cpp.o
[ 52%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/concat.cpp.o
[ 52%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/split.cpp.o
[ 52%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/reshape.cpp.o
[ 52%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/subref.cpp.o
[ 52%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/subassign.cpp.o
[ 53%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/getnonzeros.cpp.o
[ 53%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/set_sparse.cpp.o
[ 53%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/determinant.cpp.o
[ 53%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/inverse.cpp.o
[ 53%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/inner_prod.cpp.o
[ 55%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/multiple_output.cpp.o
[ 55%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/assertion.cpp.o
[ 55%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/mx_tools.cpp.o
[ 55%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/function.cpp.o
[ 56%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/function_internal.cpp.o
[ 56%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/sx_function.cpp.o
[ 56%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/sx_function_internal.cpp.o
[ 56%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/mx_function.cpp.o
[ 56%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/mx_function_internal.cpp.o
[ 57%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/custom_function.cpp.o
[ 57%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/custom_function_internal.cpp.o
[ 57%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/external_function.cpp.o
[ 57%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/external_function_internal.cpp.o
[ 57%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/linear_solver.cpp.o
[ 58%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/linear_solver_internal.cpp.o
[ 58%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/implicit_function.cpp.o
[ 58%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/implicit_function_internal.cpp.o
[ 58%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/integrator.cpp.o
[ 58%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/integrator_internal.cpp.o
[ 60%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/nlp_solver.cpp.o
[ 60%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/nlp_solver_internal.cpp.o
[ 60%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/homotopy_nlp_solver.cpp.o
[ 60%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/homotopy_nlp_internal.cpp.o
[ 60%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/simulator.cpp.o
[ 60%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/simulator_internal.cpp.o
[ 61%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/control_simulator.cpp.o
[ 61%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/control_simulator_internal.cpp.o
[ 61%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/parallelizer.cpp.o
[ 61%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/parallelizer_internal.cpp.o
[ 61%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/qp_solver.cpp.o
[ 62%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/qp_solver_internal.cpp.o
[ 62%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/stabilized_qp_solver.cpp.o
[ 62%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/stabilized_qp_solver_internal.cpp.o
[ 62%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/sdp_solver.cpp.o
[ 62%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/sdp_solver_internal.cpp.o
[ 64%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/sdqp_solver.cpp.o
[ 64%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/sdqp_solver_internal.cpp.o
[ 64%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/socp_solver.cpp.o
[ 64%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/socp_solver_internal.cpp.o
[ 64%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/qcqp_solver.cpp.o
[ 65%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/qcqp_solver_internal.cpp.o
[ 65%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/lp_solver.cpp.o
[ 65%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/lp_internal.cpp.o
[ 65%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/code_generator.cpp.o
[ 65%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/nullspace.cpp.o
[ 66%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/nullspace_internal.cpp.o
[ 66%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/dple_solver.cpp.o
[ 66%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/dple_internal.cpp.o
[ 66%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/dle_solver.cpp.o
[ 66%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/dle_internal.cpp.o
[ 66%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/lr_dple_solver.cpp.o
[ 67%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/lr_dple_internal.cpp.o
[ 67%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/lr_dle_solver.cpp.o
[ 67%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/lr_dle_internal.cpp.o
[ 67%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/cle_solver.cpp.o
[ 67%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/cle_internal.cpp.o
[ 69%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/misc/integration_tools.cpp.o
[ 69%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/misc/symbolic_nlp.cpp.o
[ 69%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/misc/xml_file.cpp.o
[ 69%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/misc/xml_file_internal.cpp.o
[ 70%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/misc/variable.cpp.o
[ 70%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/misc/symbolic_ocp.cpp.o
Linking CXX shared library ../../lib/libcasadi_core.so
[ 70%] Built target casadi_core
Scanning dependencies of target casadi_sundials_common
[ 71%] Building CXX object casadi/interfaces/sundials/CMakeFiles/casadi_sundials_common.dir/sundials_interface.cpp.o
Scanning dependencies of target casadi_linearsolver_lapackqr
[ 71%] Building CXX object casadi/interfaces/lapack/CMakeFiles/casadi_linearsolver_lapackqr.dir/lapack_qr_dense.cpp.o
Scanning dependencies of target casadi_qcqpsolver_socp
Scanning dependencies of target casadi_linearsolver_lapacklu
[ 71%] [ 71%] Building CXX object casadi/solvers/CMakeFiles/casadi_qcqpsolver_socp.dir/qcqp_to_socp.cpp.o
Building CXX object casadi/interfaces/lapack/CMakeFiles/casadi_linearsolver_lapacklu.dir/lapack_lu_dense.cpp.o
[ 71%] Building CXX object casadi/solvers/CMakeFiles/casadi_qcqpsolver_socp.dir/qcqp_to_socp_meta.cpp.o
[ 71%] Building CXX object casadi/interfaces/lapack/CMakeFiles/casadi_linearsolver_lapackqr.dir/lapack_qr_dense_meta.cpp.o
[ 71%] Building CXX object casadi/interfaces/lapack/CMakeFiles/casadi_linearsolver_lapacklu.dir/lapack_lu_dense_meta.cpp.o
Linking CXX shared library ../../lib/libcasadi_qcqpsolver_socp.so
[ 71%] Built target casadi_qcqpsolver_socp
Linking CXX shared library ../../../lib/libcasadi_linearsolver_lapackqr.so
Scanning dependencies of target casadi_implicitfunction_kinsol
[ 73%] Building CXX object casadi/interfaces/sundials/CMakeFiles/casadi_implicitfunction_kinsol.dir/kinsol_interface.cpp.o
[ 73%] Built target casadi_linearsolver_lapackqr
[ 73%] Building CXX object casadi/interfaces/sundials/CMakeFiles/casadi_implicitfunction_kinsol.dir/kinsol_interface_meta.cpp.o
Linking CXX shared library ../../../lib/libcasadi_linearsolver_lapacklu.so
[ 73%] Built target casadi_linearsolver_lapacklu
Scanning dependencies of target casadi_nlpsolver_ipopt
[ 73%] Building CXX object casadi/interfaces/ipopt/CMakeFiles/casadi_nlpsolver_ipopt.dir/ipopt_interface.cpp.o
Linking CXX shared library ../../../lib/libcasadi_sundials_common.so
[ 73%] Building CXX object casadi/interfaces/ipopt/CMakeFiles/casadi_nlpsolver_ipopt.dir/ipopt_nlp.cpp.o
[ 73%] Built target casadi_sundials_common
Scanning dependencies of target casadi_qpsolver_qpoases
[ 74%] Building CXX object casadi/interfaces/qpoases/CMakeFiles/casadi_qpsolver_qpoases.dir/qpoases_interface.cpp.o
Scanning dependencies of target casadi_nlpsolver_knitro
[ 74%] Building CXX object casadi/interfaces/knitro/CMakeFiles/casadi_nlpsolver_knitro.dir/knitro_interface.cpp.o
Linking CXX shared library ../../../lib/libcasadi_implicitfunction_kinsol.so
[ 74%] Building CXX object casadi/interfaces/qpoases/CMakeFiles/casadi_qpsolver_qpoases.dir/qpoases_interface_meta.cpp.o
[ 74%] Built target casadi_implicitfunction_kinsol
[ 75%] Building CXX object casadi/interfaces/ipopt/CMakeFiles/casadi_nlpsolver_ipopt.dir/ipopt_interface_meta.cpp.o
Linking CXX shared library ../../../lib/libcasadi_qpsolver_qpoases.so
[ 75%] Built target casadi_qpsolver_qpoases
Scanning dependencies of target casadi_qpsolver_cplex
[ 75%] Building CXX object casadi/interfaces/cplex/CMakeFiles/casadi_qpsolver_cplex.dir/cplex_interface.cpp.o
Scanning dependencies of target casadi_linearsolver_csparse
[ 75%] Building CXX object casadi/interfaces/csparse/CMakeFiles/casadi_linearsolver_csparse.dir/csparse_interface.cpp.o
Linking CXX shared library ../../../lib/libcasadi_nlpsolver_ipopt.so
[ 75%] Built target casadi_nlpsolver_ipopt
[ 75%] Building CXX object casadi/interfaces/cplex/CMakeFiles/casadi_qpsolver_cplex.dir/cplex_interface_meta.cpp.o
Scanning dependencies of target casadi_linearsolver_csparsecholesky
[ 75%] Building CXX object casadi/interfaces/csparse/CMakeFiles/casadi_linearsolver_csparsecholesky.dir/csparse_cholesky_internal.cpp.o
[ 75%] Building CXX object casadi/interfaces/csparse/CMakeFiles/casadi_linearsolver_csparse.dir/csparse_interface_meta.cpp.o
[ 75%] Building CXX object casadi/interfaces/knitro/CMakeFiles/casadi_nlpsolver_knitro.dir/knitro_interface_meta.cpp.o
Linking CXX shared library ../../../lib/libcasadi_qpsolver_cplex.so
[ 75%] Built target casadi_qpsolver_cplex
Scanning dependencies of target casadi_sdpsolver_dsdp
[ 75%] Building CXX object casadi/interfaces/dsdp/CMakeFiles/casadi_sdpsolver_dsdp.dir/dsdp_interface.cpp.o
Linking CXX shared library ../../../lib/libcasadi_linearsolver_csparse.so
[ 75%] Built target casadi_linearsolver_csparse
[ 75%] Building CXX object casadi/interfaces/dsdp/CMakeFiles/casadi_sdpsolver_dsdp.dir/dsdp_interface_meta.cpp.o
Linking CXX shared library ../../../lib/libcasadi_nlpsolver_knitro.so
[ 75%] Built target casadi_nlpsolver_knitro
Scanning dependencies of target casadi_qpsolver_ooqp
[ 75%] Building CXX object casadi/interfaces/ooqp/CMakeFiles/casadi_qpsolver_ooqp.dir/ooqp_interface.cpp.o
[ 76%] Building CXX object casadi/interfaces/csparse/CMakeFiles/casadi_linearsolver_csparsecholesky.dir/csparse_cholesky_internal_meta.cpp.o
Scanning dependencies of target casadi_nlpsolver_worhp
[ 76%] Building CXX object casadi/interfaces/worhp/CMakeFiles/casadi_nlpsolver_worhp.dir/worhp_interface.cpp.o
Linking CXX shared library ../../../lib/libcasadi_linearsolver_csparsecholesky.so
[ 76%] Built target casadi_linearsolver_csparsecholesky
Scanning dependencies of target casadi_nlpsolver_snopt
[ 78%] Building CXX object casadi/interfaces/snopt/CMakeFiles/casadi_nlpsolver_snopt.dir/snopt_interface.cpp.o
Linking CXX shared library ../../../lib/libcasadi_sdpsolver_dsdp.so
[ 78%] Built target casadi_sdpsolver_dsdp
[ 78%] Building CXX object casadi/interfaces/snopt/CMakeFiles/casadi_nlpsolver_snopt.dir/snopt_interface_meta.cpp.o
[ 78%] Building CXX object casadi/interfaces/ooqp/CMakeFiles/casadi_qpsolver_ooqp.dir/ooqp_interface_meta.cpp.o
Scanning dependencies of target casadi_dplesolver_slicot
[ 78%] Building CXX object casadi/interfaces/slicot/CMakeFiles/casadi_dplesolver_slicot.dir/psd_indef_dple_internal.cpp.o
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/slicot/psd_indef_dple_internal.cpp:27:28: fatal error: slicot_tools.hpp: No such file or directory
 #include "slicot_tools.hpp"
                            ^
compilation terminated.
make[2]: *** [casadi/interfaces/slicot/CMakeFiles/casadi_dplesolver_slicot.dir/psd_indef_dple_internal.cpp.o] Error 1
make[1]: *** [casadi/interfaces/slicot/CMakeFiles/casadi_dplesolver_slicot.dir/all] Error 2
make[1]: *** Waiting for unfinished jobs....
[ 78%] Building CXX object casadi/interfaces/worhp/CMakeFiles/casadi_nlpsolver_worhp.dir/worhp_interface_meta.cpp.o
Linking CXX shared library ../../../lib/libcasadi_qpsolver_ooqp.so
[ 78%] Built target casadi_qpsolver_ooqp
Linking CXX shared library ../../../lib/libcasadi_nlpsolver_worhp.so
[ 78%] Built target casadi_nlpsolver_worhp
Linking CXX shared library ../../../lib/libcasadi_nlpsolver_snopt.so
[ 78%] Built target casadi_nlpsolver_snopt
make: *** [all] Error 2

```
