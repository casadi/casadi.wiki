The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [e56f71912a141c566e74ec13d32d9b15f4ed49c3](https://github.com/casadi/casadi/commit/e56f71912a141c566e74ec13d32d9b15f4ed49c3), changelist 0cfdf1b, bdc3081, 555ef01, c0a972c, e56f719. 
 Here's the log file for step 'install_python': 
```
[  1%] Built target casadi_tinyxml
[ 15%] Built target casadi_csparse
[ 27%] Built target casadi_sundials
[ 31%] Built target casadi_qpoases
[ 46%] Built target casadi_dsdp
[ 46%] Built target casadi_runtime_embedded
[ 71%] Built target casadi_core
[ 72%] Built target casadi_linearsolver_lapacklu
[ 72%] Built target casadi_linearsolver_lapackqr
[ 72%] Built target casadi_implicitfunction_kinsol
[ 72%] Built target casadi_sundials_interface
[ 73%] Built target casadi_integrator_cvodes
[ 73%] Built target casadi_integrator_idas
[ 73%] Built target casadi_nlpsolver_ipopt
[ 73%] Built target casadi_qpsolver_qpoases
[ 75%] Built target casadi_nlpsolver_knitro
[ 75%] Built target casadi_qpsolver_cplex
[ 76%] Built target casadi_linearsolver_csparse
[ 76%] Built target casadi_linearsolver_csparsecholesky
[ 77%] Built target casadi_sdpsolver_dsdp
[ 77%] Built target casadi_qpsolver_ooqp
[ 78%] Built target casadi_nlpsolver_worhp
[ 80%] Built target casadi_nlpsolver_snopt
[ 80%] Built target casadi_slicot_interface
[ 81%] Built target casadi_dplesolver_slicot
[ 81%] Built target casadi_xmlfile_tinyxml
[ 82%] Built target casadi_clesolver_simple
[ 82%] Built target casadi_dlesolver_dple
[ 83%] Built target casadi_dlesolver_simple
[ 83%] Built target casadi_dplesolver_condensing
[ 83%] Built target casadi_dplesolver_simple
[ 85%] Built target casadi_homotopynlpsolver_simple
[ 85%] Built target casadi_implicitfunction_newton
[ 86%] Built target casadi_implicitfunction_nlp
[ 86%] Built target casadi_integrators
[ 86%] Built target casadi_integrator_collocation
[ 87%] Built target casadi_integrator_oldcollocation
[ 87%] Built target casadi_integrator_rk
[ 87%] Built target casadi_linearsolver_symbolicqr
[ 88%] Built target casadi_lpsolver_qp
[ 88%] Built target casadi_nlpsolver_scpgen
[ 88%] Built target casadi_nlpsolver_sqpmethod
[ 88%] Built target casadi_nlpsolver_stabilizedsqp
[ 88%] Built target casadi_qcqpsolver_socp
[ 90%] Built target casadi_qpsolver_nlp
[ 91%] Built target casadi_qpsolver_qcqp
[ 91%] Built target casadi_sdqpsolver_sdp
[ 92%] Built target casadi_socpsolver_sdp
[ 92%] Built target casadi_stabilizedqpsolver_qp
[ 92%] Built target profilereport
[ 92%] Built target casadi_error_handling
[ 93%] Built target codegen_usage
[ 93%] Built target implicit_runge-kutta
[ 93%] Built target ipopt_nl
[ 95%] Built target knitro_nl
[ 96%] Built target multiple_shooting_from_scratch
[ 96%] Built target nlp_codegen
[ 96%] Built target parametric_nlp
[ 97%] Built target propagating_sparsity
[ 97%] Built target rocket_ipopt
[ 97%] Built target rocket_mx_and_sx
[ 97%] Built target rocket_single_shooting
[ 97%] Built target rocket_snopt
[ 98%] Built target sensitivity_analysis
[ 98%] Built target snopt_nl
[ 98%] Built target sqpmethod_nl
[ 98%] Built target test_csparse_casadi
[100%] Built target worhp_nl
[100%] Built target ctemplate
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_core.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_linearsolver_lapacklu.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_linearsolver_lapackqr.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_implicitfunction_kinsol.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_integrator_cvodes.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_integrator_idas.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_sundials_interface.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_nlpsolver_ipopt.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_qpsolver_qpoases.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_nlpsolver_knitro.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_qpsolver_cplex.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_linearsolver_csparse.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_linearsolver_csparsecholesky.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_sdpsolver_dsdp.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_qpsolver_ooqp.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_nlpsolver_worhp.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_nlpsolver_snopt.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_dplesolver_slicot.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_slicot_interface.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_xmlfile_tinyxml.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_clesolver_simple.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_dlesolver_dple.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_dlesolver_simple.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_dplesolver_condensing.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_dplesolver_simple.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_homotopynlpsolver_simple.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_implicitfunction_newton.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_implicitfunction_nlp.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_integrator_collocation.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_integrator_oldcollocation.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_integrator_rk.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_integrators.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_linearsolver_symbolicqr.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_lpsolver_qp.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_nlpsolver_scpgen.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_nlpsolver_sqpmethod.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_nlpsolver_stabilizedsqp.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_qcqpsolver_socp.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_qpsolver_nlp.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_qpsolver_qcqp.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_sdqpsolver_sdp.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_socpsolver_sdp.so
Linking CXX shared library CMakeFiles/CMakeRelink.dir/libcasadi_stabilizedqpsolver_qp.so
Install the project...
-- Install configuration: "Release"
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/libcasadi_tinyxml.so.2.0
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/libcasadi_tinyxml.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/external_packages/tinyxml-2.6.2
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/external_packages/tinyxml-2.6.2/tinystr.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/external_packages/tinyxml-2.6.2/tinyxml.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/libcasadi_csparse.so.2.0
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/libcasadi_csparse.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/external_packages/CSparse
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/external_packages/CSparse/Include
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/external_packages/CSparse/Include/cs.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/external_packages/CSparse/Doc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/external_packages/CSparse/Source
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/libcasadi_sundials.so.2.0
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/libcasadi_sundials.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_qpoases.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/libcasadi_dsdp.so.2.0
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/libcasadi_dsdp.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/external_packages/DSDP/include
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/external_packages/DSDP/include/dsdpbasictypes.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/external_packages/DSDP/include/dsdplapack.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/external_packages/DSDP/include/dsdp5.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/external_packages/DSDP/include/dsdpmem.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/external_packages/DSDP/include/dsdpsys.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_core.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_linearsolver_lapacklu.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_linearsolver_lapackqr.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_sundials_interface.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_integrator_cvodes.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_integrator_idas.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_implicitfunction_kinsol.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_nlpsolver_ipopt.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_qpsolver_qpoases.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_nlpsolver_knitro.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_qpsolver_cplex.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_linearsolver_csparse.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_linearsolver_csparsecholesky.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_sdpsolver_dsdp.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_qpsolver_ooqp.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_nlpsolver_worhp.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_nlpsolver_snopt.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_slicot_interface.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_dplesolver_slicot.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_xmlfile_tinyxml.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_integrators.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_integrator_rk.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_integrator_collocation.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_integrator_oldcollocation.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_implicitfunction_newton.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_homotopynlpsolver_simple.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_nlpsolver_sqpmethod.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_nlpsolver_scpgen.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_nlpsolver_stabilizedsqp.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_dplesolver_simple.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_dplesolver_condensing.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_dlesolver_simple.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_dlesolver_dple.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_clesolver_simple.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_qpsolver_nlp.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_implicitfunction_nlp.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_lpsolver_qp.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_qpsolver_qcqp.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_socpsolver_sdp.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_stabilizedqpsolver_qp.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_linearsolver_symbolicqr.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_qcqpsolver_socp.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/pkgconfig/casadi_sdqpsolver_sdp.pc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/casadi.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/casadi_core_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/libcasadi_core.so.2.0
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/libcasadi_core.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/weak_ref.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/expression_tools.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/matrix
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/matrix/generic_matrix.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/matrix/sparse_storage_impl.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/matrix/submatrix.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/matrix/sparse_storage.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/matrix/matrix_tools.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/matrix/generic_expression_tools.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/matrix/generic_expression.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/matrix/generic_matrix_tools.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/matrix/sparsity_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/matrix/slice.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/matrix/matrix_impl.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/matrix/sparsity_tools.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/matrix/nonzeros.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/matrix/matrix.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/matrix/sparsity.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/core.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/sx
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/sx/symbolic_sx.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/sx/unary_sx.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/sx/sx_tools.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/sx/binary_sx.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/sx/sx_node.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/sx/constant_sx.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/sx/sx_element.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/casadi_math.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/casadi_exception.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/std_vector_tools.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/casadi_options.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/profiling.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/options_functionality.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/shared_object.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/polynomial.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/misc
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/misc/xml_file_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/misc/symbolic_ocp.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/misc/symbolic_nlp.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/misc/variable.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/misc/xml_node.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/misc/integration_tools.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/misc/xml_file.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/casadi_calculus.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/functor_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/casadi_common.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/solve.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/call_function.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/set_sparse.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/inner_prod.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/split.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/multiplication.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/transpose.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/unary_mx.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/multiplication_impl.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/solve_impl.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/setnonzeros.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/subref.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/concat.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/multiple_output.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/binary_mx_impl.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/getnonzeros.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/determinant.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/binary_mx.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/mx_tools.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/symbolic_mx.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/constant_mx.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/subassign.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/assertion.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/norm.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/inverse.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/setnonzeros_impl.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/mx_node.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/reshape.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/mx/mx.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/casadi_meta.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/generic_type.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/casadi_types.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/casadi_limits.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/printable_object.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/generic_type_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/runtime
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/runtime/runtime.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/functor.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/sdp_solver_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/dle_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/external_function_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/integrator.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/stabilized_qp_solver.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/parallelizer_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/sdqp_solver_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/qcqp_solver.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/implicit_function_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/custom_function.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/implicit_function.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/x_function_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/homotopy_nlp_solver.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/integrator_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/parallelizer.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/dple_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/linear_solver.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/mx_function.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/sdp_solver.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/socp_solver.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/function.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/code_generator.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/io_scheme.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/nlp_solver.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/external_function.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/function_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/schemes_helpers.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/lp_solver.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/dle_solver.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/cle_solver.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/control_simulator_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/io_scheme_vector.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/stabilized_qp_solver_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/nullspace_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/mx_function_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/nlp_solver_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/sx_function_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/sx_function.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/custom_function_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/cle_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/qp_solver_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/lp_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/plugin_interface.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/simulator.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/qp_solver.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/dple_solver.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/simulator_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/socp_solver_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/io_interface.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/qcqp_solver_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/linear_solver_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/control_simulator.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/nullspace.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/schemes_metadata.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/io_scheme_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/sdqp_solver.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/core/function/homotopy_nlp_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/lapack/casadi_linearsolver_lapacklu_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_linearsolver_lapacklu.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/lapack/casadi_linearsolver_lapackqr_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_linearsolver_lapackqr.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/lapack
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/lapack/lapack_lu_dense.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/lapack/lapack_qr_dense.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/sundials/casadi_sundials_interface_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/libcasadi_sundials_interface.so.2.0
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/libcasadi_sundials_interface.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/sundials/casadi_integrator_cvodes_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_integrator_cvodes.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/sundials/casadi_integrator_idas_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_integrator_idas.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/sundials/casadi_implicitfunction_kinsol_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_implicitfunction_kinsol.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/sundials
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/sundials/kinsol_interface.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/sundials/idas_interface.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/sundials/sundials_interface.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/sundials/cvodes_interface.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/ipopt/casadi_nlpsolver_ipopt_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_nlpsolver_ipopt.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/ipopt
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/ipopt/ipopt_nlp.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/ipopt/ipopt_interface.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/qpoases/casadi_qpsolver_qpoases_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_qpsolver_qpoases.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/qpoases
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/qpoases/qpoases_interface.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/knitro/casadi_nlpsolver_knitro_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_nlpsolver_knitro.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/knitro
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/knitro/knitro_interface.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/cplex/casadi_qpsolver_cplex_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_qpsolver_cplex.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/cplex
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/cplex/cplex_interface.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/csparse/casadi_linearsolver_csparse_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_linearsolver_csparse.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/csparse/casadi_linearsolver_csparsecholesky_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_linearsolver_csparsecholesky.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/csparse
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/csparse/csparse_interface.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/csparse/csparse_cholesky_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/dsdp/casadi_sdpsolver_dsdp_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_sdpsolver_dsdp.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/dsdp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/dsdp/dsdp_interface.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/ooqp/casadi_qpsolver_ooqp_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_qpsolver_ooqp.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/ooqp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/ooqp/ooqp_interface.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/worhp/casadi_nlpsolver_worhp_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_nlpsolver_worhp.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/worhp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/worhp/worhp_interface.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/snopt/casadi_nlpsolver_snopt_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_nlpsolver_snopt.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/snopt
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/snopt/wsnopt.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/snopt/snopt_interface.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/slicot/casadi_slicot_interface_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_slicot_interface.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/slicot/casadi_dplesolver_slicot_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_dplesolver_slicot.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/slicot
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/slicot/psd_indef_dple_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/slicot/psd_indef_dple_solver.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/slicot/slicot_tools.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/tinyxml/casadi_xmlfile_tinyxml_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_xmlfile_tinyxml.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/tinyxml
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/interfaces/tinyxml/tinyxml_interface.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_integrators_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/libcasadi_integrators.so.2.0
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/libcasadi_integrators.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_integrator_rk_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_integrator_rk.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_integrator_collocation_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_integrator_collocation.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_integrator_oldcollocation_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_integrator_oldcollocation.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_implicitfunction_newton_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_implicitfunction_newton.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_homotopynlpsolver_simple_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_homotopynlpsolver_simple.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_nlpsolver_sqpmethod_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_nlpsolver_sqpmethod.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_nlpsolver_scpgen_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_nlpsolver_scpgen.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_nlpsolver_stabilizedsqp_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_nlpsolver_stabilizedsqp.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_dplesolver_simple_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_dplesolver_simple.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_dplesolver_condensing_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_dplesolver_condensing.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_dlesolver_simple_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_dlesolver_simple.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_dlesolver_dple_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_dlesolver_dple.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_clesolver_simple_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_clesolver_simple.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_qpsolver_nlp_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_qpsolver_nlp.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_implicitfunction_nlp_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_implicitfunction_nlp.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_lpsolver_qp_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_lpsolver_qp.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_qpsolver_qcqp_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_qpsolver_qcqp.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_socpsolver_sdp_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_socpsolver_sdp.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_stabilizedqpsolver_qp_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_stabilizedqpsolver_qp.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_linearsolver_symbolicqr_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_linearsolver_symbolicqr.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_qcqpsolver_socp_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_qcqpsolver_socp.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/casadi_sdqpsolver_sdp_export.h
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/lib/casadi/libcasadi_sdqpsolver_sdp.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/simple_indef_dle_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/old_collocation_integrator.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/qp_to_nlp.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/qp_to_qcqp.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/simple_indef_dple_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/condensing_indef_dple_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/stabilized_sqp.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/sqpmethod.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/dple_to_dle.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/sdqp_to_sdp.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/simple_indef_cle_internal.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/collocation_integrator.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/stabilized_qp_to_qp.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/rk_integrator.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/implicit_fixed_step_integrator.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/lp_to_qp.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/newton.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/symbolic_qr.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/scpgen.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/qcqp_to_socp.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/implicit_to_nlp.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/fixed_step_integrator.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/simple_homotopy_nlp.hpp
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/include/casadi/solvers/socp_to_sdp.hpp
[  0%] Built target casadi_runtime_embedded
[100%] Built target casadi_core
[100%] Built target casadi_slicot_interface
[100%] Built target _casadi_slicot_interface
[100%] Built target _casadi_core
-- Install configuration: "Release"
-- Install component: "install_python"
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_slicot_interface.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_core.so
CMake Error at cmake_install.cmake:56 (FILE):
  file INSTALL cannot find
  "/home/casadibot/slaves/linuxbot/full/source/build/swig/CMakeFiles/CMakeRelink.dir/_casadi_core.so".


make[3]: *** [swig/CMakeFiles/install_python] Error 1
make[2]: *** [swig/CMakeFiles/install_python.dir/all] Error 2
make[1]: *** [swig/CMakeFiles/install_python.dir/rule] Error 2
make: *** [install_python] Error 2

```
