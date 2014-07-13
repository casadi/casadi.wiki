The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [83f3b3fe0def7ac1acc392843549b730c3d32976](https://github.com/casadi/casadi/commit/83f3b3fe0def7ac1acc392843549b730c3d32976), changelist ed26e14, b4b2df2, ec89bc7, 4ef5842, 883fd07, cf7b35e, 0f033bc, 6e50a25, 60b6b26, 86b2f59, 6ae1787, 77a980f, cea61d1, 67c9628, b4a35f6, f47f267, 98b5069, b87c88a, a4d12ac, 97111e7, 854227c, 0a13ef0, 27b1ee1, 432d1d9, 671dd3f, e95bfc7, a5b7a7e, 83f3b3f. 
 Here's the log file for step 'all': 
```
[  1%] Built target casadi_tinyxml
[  3%] Built target casadi_qpoases
[ 15%] Built target casadi_csparse
[ 26%] Built target casadi_sundials
[ 27%] [ 27%] Built target sqic_fortran_c_bridge
Generating runtime_embedded.hpp
[ 42%] Built target casadi_dsdp
Scanning dependencies of target profilereport
[ 42%] Built target test_dump
[ 42%] Building CXX object misc/CMakeFiles/profilereport.dir/profilereport.cpp.o
[ 42%] Built target casadi_runtime_embedded
Scanning dependencies of target casadi_core
[ 42%] [ 43%] [ 43%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/casadi_options.cpp.o
Building CXX object casadi/core/CMakeFiles/casadi_core.dir/casadi_meta.cpp.o
Building CXX object casadi/core/CMakeFiles/casadi_core.dir/casadi_instantiations.cpp.o
[ 43%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/printable_object.cpp.o
[ 43%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/shared_object.cpp.o
[ 43%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/weak_ref.cpp.o
[ 43%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/generic_type.cpp.o
[ 44%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/options_functionality.cpp.o
Linking CXX executable ../bin/profilereport
[ 44%] Built target profilereport
[ 44%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/std_vector_tools.cpp.o
[ 44%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/profiling.cpp.o
[ 44%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/functor.cpp.o
[ 44%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/functor_internal.cpp.o
[ 46%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/polynomial.cpp.o
[ 46%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/matrix/sparsity.cpp.o
[ 46%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/matrix/sparsity_internal.cpp.o
[ 46%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/matrix/slice.cpp.o
[ 46%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/matrix/matrix_tools.cpp.o
[ 46%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/matrix/sparsity_tools.cpp.o
[ 47%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/sx/sx_element.cpp.o
[ 47%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/sx/sx_node.cpp.o
[ 47%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/sx/sx_tools.cpp.o
[ 47%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/mx.cpp.o
[ 47%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/mx_node.cpp.o
[ 47%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/constant_mx.cpp.o
[ 48%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/symbolic_mx.cpp.o
[ 48%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/unary_mx.cpp.o
[ 48%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/call_function.cpp.o
[ 48%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/norm.cpp.o
[ 48%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/transpose.cpp.o
[ 48%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/concat.cpp.o
[ 50%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/split.cpp.o
[ 50%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/reshape.cpp.o
[ 50%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/subref.cpp.o
[ 50%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/subassign.cpp.o
[ 50%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/getnonzeros.cpp.o
[ 51%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/set_sparse.cpp.o
[ 51%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/determinant.cpp.o
[ 51%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/inverse.cpp.o
[ 51%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/inner_prod.cpp.o
[ 51%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/multiple_output.cpp.o
[ 51%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/assertion.cpp.o
[ 52%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/mx/mx_tools.cpp.o
[ 52%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/io_scheme.cpp.o
[ 52%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/io_scheme_internal.cpp.o
[ 52%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/function.cpp.o
[ 52%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/function_internal.cpp.o
[ 52%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/sx_function.cpp.o
[ 53%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/sx_function_internal.cpp.o
[ 53%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/mx_function.cpp.o
[ 53%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/mx_function_internal.cpp.o
[ 53%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/custom_function.cpp.o
[ 53%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/custom_function_internal.cpp.o
[ 53%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/external_function.cpp.o
[ 55%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/external_function_internal.cpp.o
[ 55%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/linear_solver.cpp.o
[ 55%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/linear_solver_internal.cpp.o
[ 55%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/implicit_function.cpp.o
[ 55%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/implicit_function_internal.cpp.o
[ 56%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/integrator.cpp.o
[ 56%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/integrator_internal.cpp.o
[ 56%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/nlp_solver.cpp.o
[ 56%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/nlp_solver_internal.cpp.o
[ 56%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/homotopy_nlp_solver.cpp.o
[ 56%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/homotopy_nlp_internal.cpp.o
[ 57%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/simulator.cpp.o
[ 57%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/simulator_internal.cpp.o
[ 57%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/control_simulator.cpp.o
[ 57%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/control_simulator_internal.cpp.o
[ 57%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/parallelizer.cpp.o
[ 57%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/parallelizer_internal.cpp.o
[ 59%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/ocp_solver.cpp.o
[ 59%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/ocp_solver_internal.cpp.o
[ 59%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/qp_solver.cpp.o
[ 59%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/qp_solver_internal.cpp.o
[ 59%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/stabilized_qp_solver.cpp.o
[ 59%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/stabilized_qp_solver_internal.cpp.o
[ 60%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/sdp_solver.cpp.o
[ 60%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/sdp_solver_internal.cpp.o
[ 60%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/sdqp_solver.cpp.o
[ 60%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/sdqp_solver_internal.cpp.o
[ 60%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/socp_solver.cpp.o
[ 60%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/socp_solver_internal.cpp.o
[ 61%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/qcqp_solver.cpp.o
[ 61%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/qcqp_solver_internal.cpp.o
[ 61%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/lp_solver.cpp.o
[ 61%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/lp_internal.cpp.o
[ 61%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/code_generator.cpp.o
[ 63%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/nullspace.cpp.o
[ 63%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/nullspace_internal.cpp.o
[ 63%] Building CXX object casadi/core/CMakeFiles/casadi_core.dir/function/schemes_metadata.cpp.o
Linking CXX shared library ../../lib/libcasadi_core.so
[ 63%] Built target casadi_core
Scanning dependencies of target casadi_linearsolver_lapacklu
Scanning dependencies of target casadi_linearsolver_lapackqr
Scanning dependencies of target casadi_implicitfunction_kinsol
Scanning dependencies of target casadi_integrator_cvodes
[ 63%] [ 63%] [ 63%] [ 63%] Building CXX object casadi/interfaces/lapack/CMakeFiles/casadi_linearsolver_lapacklu.dir/lapack_lu_dense.cpp.o
Building CXX object casadi/interfaces/lapack/CMakeFiles/casadi_linearsolver_lapackqr.dir/lapack_qr_dense.cpp.o
Building CXX object casadi/interfaces/sundials/CMakeFiles/casadi_implicitfunction_kinsol.dir/kinsol_internal.cpp.o
Building CXX object casadi/interfaces/sundials/CMakeFiles/casadi_integrator_cvodes.dir/sundials_internal.cpp.o
Linking CXX shared library ../../../lib/libcasadi_linearsolver_lapackqr.so
[ 63%] Built target casadi_linearsolver_lapackqr
Linking CXX shared library ../../../lib/libcasadi_linearsolver_lapacklu.so
Scanning dependencies of target casadi_nlpsolver_ipopt
[ 63%] Building CXX object casadi/interfaces/ipopt/CMakeFiles/casadi_nlpsolver_ipopt.dir/ipopt_internal.cpp.o
[ 63%] Built target casadi_linearsolver_lapacklu
Scanning dependencies of target casadi_qpsolver_qpoases
[ 63%] Building CXX object casadi/interfaces/qpoases/CMakeFiles/casadi_qpsolver_qpoases.dir/qpoases_internal.cpp.o
[ 63%] Building CXX object casadi/interfaces/sundials/CMakeFiles/casadi_integrator_cvodes.dir/cvodes_internal.cpp.o
Linking CXX shared library ../../../lib/libcasadi_implicitfunction_kinsol.so
[ 63%] Built target casadi_implicitfunction_kinsol
Scanning dependencies of target casadi_nlpsolver_knitro
[ 63%] Building CXX object casadi/interfaces/knitro/CMakeFiles/casadi_nlpsolver_knitro.dir/knitro_internal.cpp.o
Linking CXX shared library ../../../lib/libcasadi_qpsolver_qpoases.so
[ 63%] Built target casadi_qpsolver_qpoases
Scanning dependencies of target casadi_qpsolver_cplex
[ 63%] Building CXX object casadi/interfaces/cplex/CMakeFiles/casadi_qpsolver_cplex.dir/cplex_solver.cpp.o
[ 64%] Building CXX object casadi/interfaces/cplex/CMakeFiles/casadi_qpsolver_cplex.dir/cplex_internal.cpp.o
Linking CXX shared library ../../../lib/libcasadi_integrator_cvodes.so
[ 64%] Built target casadi_integrator_cvodes
Scanning dependencies of target casadi_linearsolver_csparse
[ 65%] Building CXX object casadi/interfaces/csparse/CMakeFiles/casadi_linearsolver_csparse.dir/csparse.cpp.o
Linking CXX shared library ../../../lib/libcasadi_nlpsolver_knitro.so
[ 65%] Built target casadi_nlpsolver_knitro
Scanning dependencies of target casadi_linearsolver_csparsecholesky
[ 65%] Building CXX object casadi/interfaces/csparse/CMakeFiles/casadi_linearsolver_csparsecholesky.dir/csparse_cholesky.cpp.o
Linking CXX shared library ../../../lib/libcasadi_qpsolver_cplex.so
[ 65%] Building CXX object casadi/interfaces/csparse/CMakeFiles/casadi_linearsolver_csparse.dir/csparse_internal.cpp.o
[ 65%] Building CXX object casadi/interfaces/ipopt/CMakeFiles/casadi_nlpsolver_ipopt.dir/ipopt_nlp.cpp.o
[ 65%] Building CXX object casadi/interfaces/csparse/CMakeFiles/casadi_linearsolver_csparsecholesky.dir/csparse_cholesky_internal.cpp.o
[ 65%] Built target casadi_qpsolver_cplex
Scanning dependencies of target casadi_sdpsolver_dsdp
[ 65%] Building CXX object casadi/interfaces/dsdp/CMakeFiles/casadi_sdpsolver_dsdp.dir/dsdp_internal.cpp.o
Linking CXX shared library ../../../lib/libcasadi_nlpsolver_ipopt.so
[ 65%] Built target casadi_nlpsolver_ipopt
Scanning dependencies of target casadi_qpsolver_ooqp
[ 65%] Building CXX object casadi/interfaces/ooqp/CMakeFiles/casadi_qpsolver_ooqp.dir/ooqp_internal.cpp.o
Linking CXX shared library ../../../lib/libcasadi_linearsolver_csparse.so
[ 65%] Built target casadi_linearsolver_csparse
Scanning dependencies of target casadi_nlpsolver_worhp
[ 65%] Building CXX object casadi/interfaces/worhp/CMakeFiles/casadi_nlpsolver_worhp.dir/worhp_internal.cpp.o
Linking CXX shared library ../../../lib/libcasadi_linearsolver_csparsecholesky.so
[ 65%] Built target casadi_linearsolver_csparsecholesky
Scanning dependencies of target casadi_sqic_interface
[ 67%] Building CXX object casadi/interfaces/sqic/CMakeFiles/casadi_sqic_interface.dir/sqic_internal.cpp.o
Linking CXX shared library ../../../lib/libcasadi_sdpsolver_dsdp.so
[ 67%] Built target casadi_sdpsolver_dsdp
Scanning dependencies of target casadi_nlpsolver_snopt
[ 67%] Building CXX object casadi/interfaces/snopt/CMakeFiles/casadi_nlpsolver_snopt.dir/snopt_internal.cpp.o
[ 67%] Building CXX object casadi/interfaces/sqic/CMakeFiles/casadi_sqic_interface.dir/sqic_solver.cpp.o
[ 68%] Building CXX object casadi/interfaces/ooqp/CMakeFiles/casadi_qpsolver_ooqp.dir/ooqp_solver.cpp.o
[ 68%] Building CXX object casadi/interfaces/sqic/CMakeFiles/casadi_sqic_interface.dir/stabilized_sqic_internal.cpp.o
Linking CXX shared library ../../../lib/libcasadi_qpsolver_ooqp.so
[ 68%] Built target casadi_qpsolver_ooqp
[ 68%] Building CXX object casadi/interfaces/sqic/CMakeFiles/casadi_sqic_interface.dir/stabilized_sqic_solver.cpp.o
Scanning dependencies of target casadi_control
[ 69%] Building CXX object casadi/control/CMakeFiles/casadi_control.dir/dple_solver.cpp.o
Linking CXX shared library ../../../lib/libcasadi_nlpsolver_worhp.so
[ 69%] Built target casadi_nlpsolver_worhp
Scanning dependencies of target casadi_nonlinear_programming
[ 71%] Building CXX object casadi/nonlinear_programming/CMakeFiles/casadi_nonlinear_programming.dir/symbolic_nlp.cpp.o
Linking CXX shared library ../../../lib/libcasadi_sqic_interface.so
[ 71%] Building CXX object casadi/control/CMakeFiles/casadi_control.dir/dple_internal.cpp.o
[ 71%] Built target casadi_sqic_interface
Scanning dependencies of target casadi_linearsolver_symbolicqr
[ 71%] Building CXX object casadi/convex_programming/CMakeFiles/casadi_linearsolver_symbolicqr.dir/symbolic_qr.cpp.o
Linking CXX shared library ../../../lib/libcasadi_nlpsolver_snopt.so
[ 71%] Built target casadi_nlpsolver_snopt
Scanning dependencies of target casadi_lpsolver_qp
[ 72%] Building CXX object casadi/convex_programming/CMakeFiles/casadi_lpsolver_qp.dir/qp_lp_solver.cpp.o
[ 72%] Building CXX object casadi/convex_programming/CMakeFiles/casadi_linearsolver_symbolicqr.dir/symbolic_qr_internal.cpp.o
[ 72%] Building CXX object casadi/convex_programming/CMakeFiles/casadi_lpsolver_qp.dir/qp_lp_internal.cpp.o
Linking CXX shared library ../../lib/libcasadi_nonlinear_programming.so
[ 72%] [ 72%] Built target casadi_nonlinear_programming
Building CXX object casadi/control/CMakeFiles/casadi_control.dir/simple_indef_dple_solver.cpp.o
Scanning dependencies of target casadi_qcqpsolver_socp
[ 73%] Building CXX object casadi/convex_programming/CMakeFiles/casadi_qcqpsolver_socp.dir/socp_qcqp_solver.cpp.o
[ 73%] Building CXX object casadi/control/CMakeFiles/casadi_control.dir/simple_indef_dple_internal.cpp.o
[ 73%] Building CXX object casadi/convex_programming/CMakeFiles/casadi_qcqpsolver_socp.dir/socp_qcqp_internal.cpp.o
Linking CXX shared library ../../lib/libcasadi_lpsolver_qp.so
[ 73%] Built target casadi_lpsolver_qp
Scanning dependencies of target casadi_qpsolver_qcqp
[ 73%] Building CXX object casadi/convex_programming/CMakeFiles/casadi_qpsolver_qcqp.dir/qcqp_qp_solver.cpp.o
[ 73%] Building CXX object casadi/convex_programming/CMakeFiles/casadi_qpsolver_qcqp.dir/qcqp_qp_internal.cpp.o
Linking CXX shared library ../../lib/libcasadi_linearsolver_symbolicqr.so
[ 73%] Built target casadi_linearsolver_symbolicqr
Scanning dependencies of target casadi_sdqpsolver_sdp
[ 73%] Building CXX object casadi/convex_programming/CMakeFiles/casadi_sdqpsolver_sdp.dir/sdp_sdqp_solver.cpp.o
Linking CXX shared library ../../lib/libcasadi_control.so
[ 73%] Built target casadi_control
Scanning dependencies of target casadi_socpsolver_sdp
[ 73%] Building CXX object casadi/convex_programming/CMakeFiles/casadi_socpsolver_sdp.dir/sdp_socp_solver.cpp.o
Linking CXX shared library ../../lib/libcasadi_qcqpsolver_socp.so
[ 73%] Built target casadi_qcqpsolver_socp
[ 73%] Building CXX object casadi/convex_programming/CMakeFiles/casadi_sdqpsolver_sdp.dir/sdp_sdqp_internal.cpp.o
[ 73%] Building CXX object casadi/convex_programming/CMakeFiles/casadi_socpsolver_sdp.dir/sdp_socp_internal.cpp.o
Scanning dependencies of target casadi_stabilizedqpsolver_qp
[ 75%] Building CXX object casadi/convex_programming/CMakeFiles/casadi_stabilizedqpsolver_qp.dir/qp_stabilizer.cpp.o
Linking CXX shared library ../../lib/libcasadi_qpsolver_qcqp.so
[ 75%] Built target casadi_qpsolver_qcqp
Scanning dependencies of target casadi_integration
[ 75%] Building CXX object casadi/integration/CMakeFiles/casadi_integration.dir/fixed_step_integrator_internal.cpp.o
[ 75%] Building CXX object casadi/convex_programming/CMakeFiles/casadi_stabilizedqpsolver_qp.dir/qp_stabilizer_internal.cpp.o
Linking CXX shared library ../../lib/libcasadi_socpsolver_sdp.so
[ 75%] Built target casadi_socpsolver_sdp
[ 75%] Swig source
[ 75%] Building CXX object casadi/integration/CMakeFiles/casadi_integration.dir/implicit_fixed_step_integrator_internal.cpp.o
Linking CXX shared library ../../lib/libcasadi_sdqpsolver_sdp.so
[ 75%] Built target casadi_sdqpsolver_sdp
[ 75%] Swig source
Linking CXX shared library ../../lib/libcasadi_stabilizedqpsolver_qp.so
[ 75%] Building CXX object casadi/integration/CMakeFiles/casadi_integration.dir/integration_tools.cpp.o
[ 75%] Built target casadi_stabilizedqpsolver_qp
[ 75%] Swig source
Scanning dependencies of target _casadi_control
[ 75%] Building CXX object swig/CMakeFiles/_casadi_control.dir/casadi_controlPYTHON_wrap.cxx.o
Linking CXX shared library ../../lib/libcasadi_integration.so
Scanning dependencies of target _casadi_linearsolver_csparse
[ 75%] Building CXX object swig/CMakeFiles/_casadi_linearsolver_csparse.dir/casadi_linearsolver_csparsePYTHON_wrap.cxx.o
[ 75%] Built target casadi_integration
[ 75%] Swig source
Scanning dependencies of target _casadi_linearsolver_csparsecholesky
[ 76%] Building CXX object swig/CMakeFiles/_casadi_linearsolver_csparsecholesky.dir/casadi_linearsolver_csparsecholeskyPYTHON_wrap.cxx.o
Scanning dependencies of target _casadi_core
[ 76%] Building CXX object swig/CMakeFiles/_casadi_core.dir/casadi_corePYTHON_wrap.cxx.o
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_controlPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_controlPYTHON_wrap.cxx:3895:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_controlPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_controlPYTHON_wrap.cxx:3895:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_controlPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_controlPYTHON_wrap.cxx:3895:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_linearsolver_csparsePYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_linearsolver_csparsePYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_linearsolver_csparsePYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_linearsolver_csparsePYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_linearsolver_csparsePYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_linearsolver_csparsePYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_linearsolver_csparsecholeskyPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_linearsolver_csparsecholeskyPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_linearsolver_csparsecholeskyPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_linearsolver_csparsecholeskyPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_linearsolver_csparsecholeskyPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_linearsolver_csparsecholeskyPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_control.so
[ 76%] Built target _casadi_control
[ 76%] Swig source
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_linearsolver_csparse.so
[ 76%] Built target _casadi_linearsolver_csparse
[ 76%] Swig source
Scanning dependencies of target _casadi_linearsolver_symbolicqr
[ 76%] Building CXX object swig/CMakeFiles/_casadi_linearsolver_symbolicqr.dir/casadi_linearsolver_symbolicqrPYTHON_wrap.cxx.o
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_linearsolver_csparsecholesky.so
[ 76%] Built target _casadi_linearsolver_csparsecholesky
[ 77%] Swig source
Scanning dependencies of target _casadi_lpsolver_qp
[ 77%] Building CXX object swig/CMakeFiles/_casadi_lpsolver_qp.dir/casadi_lpsolver_qpPYTHON_wrap.cxx.o
Scanning dependencies of target _casadi_nonlinear_programming
[ 77%] Building CXX object swig/CMakeFiles/_casadi_nonlinear_programming.dir/casadi_nonlinear_programmingPYTHON_wrap.cxx.o
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_linearsolver_symbolicqrPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_linearsolver_symbolicqrPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_linearsolver_symbolicqrPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_linearsolver_symbolicqrPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_linearsolver_symbolicqrPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_linearsolver_symbolicqrPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_lpsolver_qpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_lpsolver_qpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_lpsolver_qpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_lpsolver_qpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_lpsolver_qpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_lpsolver_qpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nonlinear_programmingPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nonlinear_programmingPYTHON_wrap.cxx:3890:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nonlinear_programmingPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nonlinear_programmingPYTHON_wrap.cxx:3890:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nonlinear_programmingPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nonlinear_programmingPYTHON_wrap.cxx:3890:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_linearsolver_symbolicqr.so
[ 77%] Built target _casadi_linearsolver_symbolicqr
[ 77%] Swig source
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_lpsolver_qp.so
[ 77%] Built target _casadi_lpsolver_qp
[ 78%] Swig source
Scanning dependencies of target _casadi_qcqpsolver_socp
[ 78%] Building CXX object swig/CMakeFiles/_casadi_qcqpsolver_socp.dir/casadi_qcqpsolver_socpPYTHON_wrap.cxx.o
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_nonlinear_programming.so
[ 78%] Built target _casadi_nonlinear_programming
[ 78%] Swig source
Scanning dependencies of target _casadi_qpsolver_cplex
[ 78%] Building CXX object swig/CMakeFiles/_casadi_qpsolver_cplex.dir/casadi_qpsolver_cplexPYTHON_wrap.cxx.o
Scanning dependencies of target _casadi_qpsolver_ooqp
[ 78%] Building CXX object swig/CMakeFiles/_casadi_qpsolver_ooqp.dir/casadi_qpsolver_ooqpPYTHON_wrap.cxx.o
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qcqpsolver_socpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qcqpsolver_socpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qcqpsolver_socpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qcqpsolver_socpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qcqpsolver_socpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qcqpsolver_socpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_cplexPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_cplexPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_cplexPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_cplexPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_cplexPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_cplexPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_ooqpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_ooqpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_ooqpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_ooqpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_ooqpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_ooqpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_qcqpsolver_socp.so
[ 78%] Built target _casadi_qcqpsolver_socp
[ 80%] Swig source
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_qpsolver_cplex.so
[ 80%] Built target _casadi_qpsolver_cplex
[ 80%] Swig source
Scanning dependencies of target _casadi_qpsolver_qcqp
[ 80%] Building CXX object swig/CMakeFiles/_casadi_qpsolver_qcqp.dir/casadi_qpsolver_qcqpPYTHON_wrap.cxx.o
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_qpsolver_ooqp.so
Scanning dependencies of target _casadi_sdqpsolver_sdp
[ 80%] Building CXX object swig/CMakeFiles/_casadi_sdqpsolver_sdp.dir/casadi_sdqpsolver_sdpPYTHON_wrap.cxx.o
[ 80%] Built target _casadi_qpsolver_ooqp
[ 80%] Swig source
Scanning dependencies of target _casadi_socpsolver_sdp
[ 80%] Building CXX object swig/CMakeFiles/_casadi_socpsolver_sdp.dir/casadi_socpsolver_sdpPYTHON_wrap.cxx.o
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_qcqpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_qcqpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_qcqpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_qcqpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_qcqpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_qcqpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_sdqpsolver_sdpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_sdqpsolver_sdpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_sdqpsolver_sdpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_sdqpsolver_sdpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_sdqpsolver_sdpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_sdqpsolver_sdpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_qpsolver_qcqp.so
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_socpsolver_sdpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_socpsolver_sdpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
[ 80%] Built target _casadi_qpsolver_qcqp
[ 80%] Swig source
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_socpsolver_sdpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_socpsolver_sdpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_socpsolver_sdpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_socpsolver_sdpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_sdqpsolver_sdp.so
[ 80%] Built target _casadi_sdqpsolver_sdp
[ 80%] Swig source
Scanning dependencies of target _casadi_sqic_interface
[ 80%] Building CXX object swig/CMakeFiles/_casadi_sqic_interface.dir/casadi_sqic_interfacePYTHON_wrap.cxx.o
Scanning dependencies of target _casadi_stabilizedqpsolver_qp
[ 81%] Building CXX object swig/CMakeFiles/_casadi_stabilizedqpsolver_qp.dir/casadi_stabilizedqpsolver_qpPYTHON_wrap.cxx.o
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_socpsolver_sdp.so
[ 81%] Built target _casadi_socpsolver_sdp
Scanning dependencies of target casadi_error_handling
[ 81%] Building CXX object docs/examples/cplusplus/CMakeFiles/casadi_error_handling.dir/casadi_error_handling.cpp.o
Linking CXX executable ../../../bin/casadi_error_handling
[ 81%] Built target casadi_error_handling
Scanning dependencies of target codegen_usage
[ 81%] Building CXX object docs/examples/cplusplus/CMakeFiles/codegen_usage.dir/codegen_usage.cpp.o
Linking CXX executable ../../../bin/codegen_usage
[ 81%] Built target codegen_usage
Scanning dependencies of target ipopt_nl
[ 81%] Building CXX object docs/examples/cplusplus/CMakeFiles/ipopt_nl.dir/ipopt_nl.cpp.o
Linking CXX executable ../../../bin/ipopt_nl
[ 81%] Built target ipopt_nl
Scanning dependencies of target knitro_nl
[ 81%] Building CXX object docs/examples/cplusplus/CMakeFiles/knitro_nl.dir/knitro_nl.cpp.o
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_sqic_interfacePYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_sqic_interfacePYTHON_wrap.cxx:3896:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_sqic_interfacePYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_sqic_interfacePYTHON_wrap.cxx:3896:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_sqic_interfacePYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_sqic_interfacePYTHON_wrap.cxx:3896:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_stabilizedqpsolver_qpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_stabilizedqpsolver_qpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
Linking CXX executable ../../../bin/knitro_nl
[ 81%] Built target knitro_nl
Scanning dependencies of target multiple_shooting_from_scratch
[ 81%] Building CXX object docs/examples/cplusplus/CMakeFiles/multiple_shooting_from_scratch.dir/multiple_shooting_from_scratch.cpp.o
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_stabilizedqpsolver_qpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_stabilizedqpsolver_qpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_stabilizedqpsolver_qpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_stabilizedqpsolver_qpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
Linking CXX executable ../../../bin/multiple_shooting_from_scratch
[ 81%] Built target multiple_shooting_from_scratch
Scanning dependencies of target nlp_codegen
[ 82%] Building CXX object docs/examples/cplusplus/CMakeFiles/nlp_codegen.dir/nlp_codegen.cpp.o
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_sqic_interface.so
[ 82%] Built target _casadi_sqic_interface
Scanning dependencies of target parametric_nlp
[ 82%] At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Building CXX object docs/examples/cplusplus/CMakeFiles/parametric_nlp.dir/parametric_nlp.cpp.o
Linking CXX executable ../../../bin/nlp_codegen
[ 82%] Built target nlp_codegen
Scanning dependencies of target propagating_sparsity
[ 82%] Building CXX object docs/examples/cplusplus/CMakeFiles/propagating_sparsity.dir/propagating_sparsity.cpp.o
Linking CXX shared module ../lib/_casadi_stabilizedqpsolver_qp.so
[ 82%] Built target _casadi_stabilizedqpsolver_qp
Scanning dependencies of target rocket_ipopt
[ 82%] Building CXX object docs/examples/cplusplus/CMakeFiles/rocket_ipopt.dir/rocket_ipopt.cpp.o
Linking CXX executable ../../../bin/propagating_sparsity
[ 82%] Built target propagating_sparsity
Scanning dependencies of target rocket_mx_and_sx
[ 82%] Building CXX object docs/examples/cplusplus/CMakeFiles/rocket_mx_and_sx.dir/rocket_mx_and_sx.cpp.o
Linking CXX executable ../../../bin/parametric_nlp
[ 82%] Built target parametric_nlp
Scanning dependencies of target rocket_snopt
[ 82%] Building CXX object docs/examples/cplusplus/CMakeFiles/rocket_snopt.dir/rocket_snopt.cpp.o
Linking CXX executable ../../../bin/rocket_ipopt
[ 82%] Built target rocket_ipopt
Scanning dependencies of target snopt_nl
[ 84%] Building CXX object docs/examples/cplusplus/CMakeFiles/snopt_nl.dir/snopt_nl.cpp.o
Linking CXX executable ../../../bin/rocket_mx_and_sx
[ 84%] Built target rocket_mx_and_sx
Scanning dependencies of target test_csparse_casadi
[ 85%] Building CXX object docs/examples/cplusplus/CMakeFiles/test_csparse_casadi.dir/test_csparse_casadi.cpp.o
Linking CXX executable ../../../bin/snopt_nl
[ 85%] Built target snopt_nl
Scanning dependencies of target worhp_nl
[ 86%] Building CXX object docs/examples/cplusplus/CMakeFiles/worhp_nl.dir/worhp_nl.cpp.o
Linking CXX executable ../../../bin/rocket_snopt
[ 86%] Built target rocket_snopt
Scanning dependencies of target casadi_integrator_idas
[ 86%] Building CXX object casadi/interfaces/sundials/CMakeFiles/casadi_integrator_idas.dir/idas_internal.cpp.o
Linking CXX executable ../../../bin/worhp_nl
[ 86%] Built target worhp_nl
Scanning dependencies of target casadi_slicot_interface
[ 86%] Building CXX object casadi/interfaces/slicot/CMakeFiles/casadi_slicot_interface.dir/slicot_tools.cpp.o
Linking CXX shared library ../../../lib/libcasadi_slicot_interface.so
[ 86%] Built target casadi_slicot_interface
Scanning dependencies of target casadi_homotopynlpsolver_simple
[ 86%] Building CXX object casadi/nonlinear_programming/CMakeFiles/casadi_homotopynlpsolver_simple.dir/simple_homotopy_nlp_solver.cpp.o
Linking CXX executable ../../../bin/test_csparse_casadi
[ 86%] Built target test_csparse_casadi
Scanning dependencies of target casadi_implicitfunction_newton
[ 86%] Building CXX object casadi/nonlinear_programming/CMakeFiles/casadi_implicitfunction_newton.dir/newton_implicit_solver.cpp.o
[ 86%] Building CXX object casadi/nonlinear_programming/CMakeFiles/casadi_homotopynlpsolver_simple.dir/simple_homotopy_nlp_internal.cpp.o
[ 86%] Building CXX object casadi/nonlinear_programming/CMakeFiles/casadi_implicitfunction_newton.dir/newton_implicit_internal.cpp.o
Linking CXX shared library ../../../lib/libcasadi_integrator_idas.so
[ 86%] Built target casadi_integrator_idas
Scanning dependencies of target casadi_implicitfunction_nlp
[ 86%] Building CXX object casadi/nonlinear_programming/CMakeFiles/casadi_implicitfunction_nlp.dir/nlp_implicit_solver.cpp.o
[ 88%] Building CXX object casadi/nonlinear_programming/CMakeFiles/casadi_implicitfunction_nlp.dir/nlp_implicit_internal.cpp.o
Linking CXX shared library ../../lib/libcasadi_homotopynlpsolver_simple.so
[ 88%] Built target casadi_homotopynlpsolver_simple
Scanning dependencies of target casadi_nlpsolver_scpgen
[ 89%] Building CXX object casadi/nonlinear_programming/CMakeFiles/casadi_nlpsolver_scpgen.dir/scpgen.cpp.o
Linking CXX shared library ../../lib/libcasadi_implicitfunction_newton.so
[ 89%] Built target casadi_implicitfunction_newton
Scanning dependencies of target casadi_nlpsolver_sqpmethod
[ 89%] Building CXX object casadi/nonlinear_programming/CMakeFiles/casadi_nlpsolver_sqpmethod.dir/sqp_method.cpp.o
[ 89%] Building CXX object casadi/nonlinear_programming/CMakeFiles/casadi_nlpsolver_scpgen.dir/scpgen_internal.cpp.o
Linking CXX shared library ../../lib/libcasadi_implicitfunction_nlp.so
[ 89%] Building CXX object casadi/nonlinear_programming/CMakeFiles/casadi_nlpsolver_sqpmethod.dir/sqp_internal.cpp.o
[ 89%] Built target casadi_implicitfunction_nlp
Scanning dependencies of target casadi_nlpsolver_stabilizedsqp
[ 89%] Building CXX object casadi/nonlinear_programming/CMakeFiles/casadi_nlpsolver_stabilizedsqp.dir/stabilized_sqp_method.cpp.o
[ 89%] Building CXX object casadi/nonlinear_programming/CMakeFiles/casadi_nlpsolver_stabilizedsqp.dir/stabilized_sqp_internal.cpp.o
Linking CXX shared library ../../lib/libcasadi_nlpsolver_sqpmethod.so
[ 89%] Built target casadi_nlpsolver_sqpmethod
Scanning dependencies of target casadi_qpsolver_nlp
[ 89%] Building CXX object casadi/nonlinear_programming/CMakeFiles/casadi_qpsolver_nlp.dir/nlp_qp_solver.cpp.o
[ 89%] Building CXX object casadi/nonlinear_programming/CMakeFiles/casadi_qpsolver_nlp.dir/nlp_qp_internal.cpp.o
Linking CXX shared library ../../lib/libcasadi_nlpsolver_scpgen.so
[ 89%] Built target casadi_nlpsolver_scpgen
Scanning dependencies of target casadi_integrator_collocation
[ 90%] Building CXX object casadi/integration/CMakeFiles/casadi_integrator_collocation.dir/collocation_integrator.cpp.o
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_corePYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_corePYTHON_wrap.cxx:3944:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
Linking CXX shared library ../../lib/libcasadi_qpsolver_nlp.so
[ 90%] Built target casadi_qpsolver_nlp
Scanning dependencies of target casadi_integrator_oldcollocation
[ 92%] Building CXX object casadi/integration/CMakeFiles/casadi_integrator_oldcollocation.dir/old_collocation_integrator.cpp.o
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_corePYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_corePYTHON_wrap.cxx:3944:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_corePYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_corePYTHON_wrap.cxx:3944:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
[ 92%] Building CXX object casadi/integration/CMakeFiles/casadi_integrator_collocation.dir/collocation_integrator_internal.cpp.o
Linking CXX shared library ../../lib/libcasadi_nlpsolver_stabilizedsqp.so
[ 92%] Built target casadi_nlpsolver_stabilizedsqp
Scanning dependencies of target casadi_integrator_rk
[ 92%] Building CXX object casadi/integration/CMakeFiles/casadi_integrator_rk.dir/rk_integrator.cpp.o
[ 92%] Building CXX object casadi/integration/CMakeFiles/casadi_integrator_oldcollocation.dir/old_collocation_integrator_internal.cpp.o
[ 92%] Building CXX object casadi/integration/CMakeFiles/casadi_integrator_rk.dir/rk_integrator_internal.cpp.o
Linking CXX shared library ../../lib/libcasadi_integrator_collocation.so
[ 92%] Built target casadi_integrator_collocation
Scanning dependencies of target casadi_optimal_control
[ 92%] Building CXX object casadi/optimal_control/CMakeFiles/casadi_optimal_control.dir/variable.cpp.o
Linking CXX shared library ../../lib/libcasadi_integrator_rk.so
[ 92%] Building CXX object casadi/optimal_control/CMakeFiles/casadi_optimal_control.dir/symbolic_ocp.cpp.o
[ 92%] Built target casadi_integrator_rk
[ 92%] Swig source
Linking CXX shared library ../../lib/libcasadi_integrator_oldcollocation.so
[ 92%] Built target casadi_integrator_oldcollocation
[ 92%] Swig source
Scanning dependencies of target _casadi_homotopynlpsolver_simple
[ 92%] Building CXX object swig/CMakeFiles/_casadi_homotopynlpsolver_simple.dir/casadi_homotopynlpsolver_simplePYTHON_wrap.cxx.o
Scanning dependencies of target _casadi_implicitfunction_newton
[ 92%] Building CXX object swig/CMakeFiles/_casadi_implicitfunction_newton.dir/casadi_implicitfunction_newtonPYTHON_wrap.cxx.o
[ 92%] Building CXX object casadi/optimal_control/CMakeFiles/casadi_optimal_control.dir/xml_node.cpp.o
[ 92%] Building CXX object casadi/optimal_control/CMakeFiles/casadi_optimal_control.dir/direct_single_shooting.cpp.o
[ 93%] Building CXX object casadi/optimal_control/CMakeFiles/casadi_optimal_control.dir/direct_single_shooting_internal.cpp.o
[ 93%] Building CXX object casadi/optimal_control/CMakeFiles/casadi_optimal_control.dir/direct_multiple_shooting.cpp.o
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_homotopynlpsolver_simplePYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_homotopynlpsolver_simplePYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_homotopynlpsolver_simplePYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_homotopynlpsolver_simplePYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_homotopynlpsolver_simplePYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_homotopynlpsolver_simplePYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_implicitfunction_newtonPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_implicitfunction_newtonPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
[ 93%] Building CXX object casadi/optimal_control/CMakeFiles/casadi_optimal_control.dir/direct_multiple_shooting_internal.cpp.o
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_implicitfunction_newtonPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_implicitfunction_newtonPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_implicitfunction_newtonPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_implicitfunction_newtonPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
[ 93%] Building CXX object casadi/optimal_control/CMakeFiles/casadi_optimal_control.dir/direct_collocation.cpp.o
[ 93%] Building CXX object casadi/optimal_control/CMakeFiles/casadi_optimal_control.dir/direct_collocation_internal.cpp.o
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_homotopynlpsolver_simple.so
[ 93%] Built target _casadi_homotopynlpsolver_simple
[ 93%] Swig source
Linking CXX shared module ../lib/_casadi_implicitfunction_newton.so
[ 93%] Built target _casadi_implicitfunction_newton
[ 93%] Swig source
Linking CXX shared library ../../lib/libcasadi_optimal_control.so
[ 93%] Built target casadi_optimal_control
[ 93%] Swig source
Scanning dependencies of target _casadi_implicitfunction_nlp
[ 94%] Building CXX object swig/CMakeFiles/_casadi_implicitfunction_nlp.dir/casadi_implicitfunction_nlpPYTHON_wrap.cxx.o
Scanning dependencies of target _casadi_integration
[ 94%] Building CXX object swig/CMakeFiles/_casadi_integration.dir/casadi_integrationPYTHON_wrap.cxx.o
Scanning dependencies of target _casadi_integrator_collocation
[ 94%] Building CXX object swig/CMakeFiles/_casadi_integrator_collocation.dir/casadi_integrator_collocationPYTHON_wrap.cxx.o
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrationPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrationPYTHON_wrap.cxx:3879:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrationPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrationPYTHON_wrap.cxx:3879:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrationPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrationPYTHON_wrap.cxx:3879:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_implicitfunction_nlpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_implicitfunction_nlpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_implicitfunction_nlpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_implicitfunction_nlpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_implicitfunction_nlpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_implicitfunction_nlpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrator_collocationPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrator_collocationPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrator_collocationPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrator_collocationPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrator_collocationPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrator_collocationPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_integration.so
[ 94%] Built target _casadi_integration
[ 94%] Swig source
Linking CXX shared module ../lib/_casadi_implicitfunction_nlp.so
[ 94%] Built target _casadi_implicitfunction_nlp
[ 94%] Swig source
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_integrator_collocation.so
[ 94%] Built target _casadi_integrator_collocation
[ 96%] Swig source
Linking CXX shared module ../lib/_casadi_core.so
[ 96%] Built target _casadi_core
[ 96%] Swig source
Scanning dependencies of target _casadi_integrator_oldcollocation
[ 97%] Building CXX object swig/CMakeFiles/_casadi_integrator_oldcollocation.dir/casadi_integrator_oldcollocationPYTHON_wrap.cxx.o
Scanning dependencies of target _casadi_integrator_rk
[ 97%] Building CXX object swig/CMakeFiles/_casadi_integrator_rk.dir/casadi_integrator_rkPYTHON_wrap.cxx.o
Scanning dependencies of target _casadi_nlpsolver_scpgen
[ 97%] Building CXX object swig/CMakeFiles/_casadi_nlpsolver_scpgen.dir/casadi_nlpsolver_scpgenPYTHON_wrap.cxx.o
Scanning dependencies of target _casadi_nlpsolver_sqpmethod
[ 97%] Building CXX object swig/CMakeFiles/_casadi_nlpsolver_sqpmethod.dir/casadi_nlpsolver_sqpmethodPYTHON_wrap.cxx.o
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrator_oldcollocationPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrator_oldcollocationPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrator_rkPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrator_rkPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrator_oldcollocationPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrator_oldcollocationPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrator_oldcollocationPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrator_oldcollocationPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrator_rkPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrator_rkPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrator_rkPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_integrator_rkPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nlpsolver_scpgenPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nlpsolver_scpgenPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nlpsolver_scpgenPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nlpsolver_scpgenPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nlpsolver_scpgenPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nlpsolver_scpgenPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nlpsolver_sqpmethodPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nlpsolver_sqpmethodPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nlpsolver_sqpmethodPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nlpsolver_sqpmethodPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nlpsolver_sqpmethodPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nlpsolver_sqpmethodPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_integrator_oldcollocation.so
Linking CXX shared module ../lib/_casadi_integrator_rk.so
[ 97%] Built target _casadi_integrator_oldcollocation
[ 97%] Swig source
[ 97%] Built target _casadi_integrator_rk
[ 97%] Swig source
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_nlpsolver_scpgen.so
[ 97%] Built target _casadi_nlpsolver_scpgen
[ 97%] Swig source
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_nlpsolver_sqpmethod.so
Scanning dependencies of target _casadi_nlpsolver_stabilizedsqp
[ 97%] Building CXX object swig/CMakeFiles/_casadi_nlpsolver_stabilizedsqp.dir/casadi_nlpsolver_stabilizedsqpPYTHON_wrap.cxx.o
[ 97%] Built target _casadi_nlpsolver_sqpmethod
[ 97%] Swig source
Scanning dependencies of target _casadi_optimal_control
[ 97%] Building CXX object swig/CMakeFiles/_casadi_optimal_control.dir/casadi_optimal_controlPYTHON_wrap.cxx.o
Scanning dependencies of target _casadi_qpsolver_nlp
[ 97%] Building CXX object swig/CMakeFiles/_casadi_qpsolver_nlp.dir/casadi_qpsolver_nlpPYTHON_wrap.cxx.o
Scanning dependencies of target _casadi_slicot_interface
[ 98%] Building CXX object swig/CMakeFiles/_casadi_slicot_interface.dir/casadi_slicot_interfacePYTHON_wrap.cxx.o
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nlpsolver_stabilizedsqpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nlpsolver_stabilizedsqpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nlpsolver_stabilizedsqpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nlpsolver_stabilizedsqpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nlpsolver_stabilizedsqpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_nlpsolver_stabilizedsqpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_nlpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_nlpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_nlpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_nlpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_nlpPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_qpsolver_nlpPYTHON_wrap.cxx:3893:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_slicot_interfacePYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_slicot_interfacePYTHON_wrap.cxx:3881:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_slicot_interfacePYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_slicot_interfacePYTHON_wrap.cxx:3881:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_slicot_interfacePYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_slicot_interfacePYTHON_wrap.cxx:3881:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_optimal_controlPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = bool; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_optimal_controlPYTHON_wrap.cxx:3896:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_optimal_controlPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = unsigned char; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_optimal_controlPYTHON_wrap.cxx:3896:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_optimal_controlPYTHON_wrap.cxx: In static member function ‘static Type swig::traits_as<Type, swig::value_category>::as(PyObject*, bool) [with Type = int; PyObject = _object]’:
/home/casadibot/slaves/linuxbot/full/source/build/swig/casadi_optimal_controlPYTHON_wrap.cxx:3896:14: warning: ‘v’ may be used uninitialized in this function [-Wmaybe-uninitialized]
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_qpsolver_nlp.so
[ 98%] Built target _casadi_qpsolver_nlp
Scanning dependencies of target cstr
[ 98%] Building CXX object docs/examples/cplusplus/CMakeFiles/cstr.dir/cstr.cpp.o
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_nlpsolver_stabilizedsqp.so
[ 98%] Built target _casadi_nlpsolver_stabilizedsqp
Scanning dependencies of target implicit_runge-kutta
[ 98%] Building CXX object docs/examples/cplusplus/CMakeFiles/implicit_runge-kutta.dir/implicit_runge-kutta.cpp.o
Linking CXX shared module ../lib/_casadi_slicot_interface.so
[ 98%] Built target _casadi_slicot_interface
Scanning dependencies of target rocket_single_shooting
[ 98%] Building CXX object docs/examples/cplusplus/CMakeFiles/rocket_single_shooting.dir/rocket_single_shooting.cpp.o
In file included from /home/casadibot/slaves/linuxbot/full/source/docs/examples/cplusplus/rocket_single_shooting.cpp:26:0:
/usr/local/include/casadi/interfaces/ipopt/ipopt_solver.hpp:26:36: fatal error: casadi/fx/nlp_solver.hpp: No such file or directory
compilation terminated.
make[2]: *** [docs/examples/cplusplus/CMakeFiles/rocket_single_shooting.dir/rocket_single_shooting.cpp.o] Error 1
make[1]: *** [docs/examples/cplusplus/CMakeFiles/rocket_single_shooting.dir/all] Error 2
make[1]: *** Waiting for unfinished jobs....
Linking CXX executable ../../../bin/cstr
[ 98%] Built target cstr
Linking CXX executable ../../../bin/implicit_runge-kutta
[ 98%] Built target implicit_runge-kutta
At global scope:
cc1plus: warning: unrecognized command line option "-Wno-self-assign" [enabled by default]
cc1plus: warning: unrecognized command line option "-Wno-dynamic-class-memaccess" [enabled by default]
Linking CXX shared module ../lib/_casadi_optimal_control.so
[ 98%] Built target _casadi_optimal_control
make: *** [all] Error 2

```
