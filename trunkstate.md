The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [3c0cb42a9cc9360642c68ffa9bfe4d10b494bed9](https://github.com/casadi/casadi/commit/3c0cb42a9cc9360642c68ffa9bfe4d10b494bed9), changelist . 
 Here's the log file for step 'all': 
```
[  1%] Built target casadi_tinyxml
[ 14%] Built target casadi_csparse
[ 14%] Built target casadi_runtime_embedded
[ 17%] Built target casadi_qpoases
[ 29%] Built target casadi_sundials
[ 30%] Built target profilereport
[ 46%] Built target casadi_dsdp
Scanning dependencies of target casadi
[ 46%] [ 46%] [ 46%] [ 46%] Building CXX object casadi/core/CMakeFiles/casadi.dir/generic_type.cpp.o
Building CXX object casadi/core/CMakeFiles/casadi.dir/casadi_instantiations.cpp.o
Building CXX object casadi/core/CMakeFiles/casadi.dir/options_functionality.cpp.o
Building CXX object casadi/core/CMakeFiles/casadi.dir/__/__/casadi_meta.cpp.o
[ 46%] Building CXX object casadi/core/CMakeFiles/casadi.dir/std_vector_tools.cpp.o
[ 47%] Building CXX object casadi/core/CMakeFiles/casadi.dir/functor.cpp.o
[ 47%] Building CXX object casadi/core/CMakeFiles/casadi.dir/functor_internal.cpp.o
[ 47%] Building CXX object casadi/core/CMakeFiles/casadi.dir/matrix/matrix.cpp.o
[ 47%] Building CXX object casadi/core/CMakeFiles/casadi.dir/matrix/sparsity.cpp.o
[ 48%] Building CXX object casadi/core/CMakeFiles/casadi.dir/matrix/sparsity_internal.cpp.o
[ 48%] Building CXX object casadi/core/CMakeFiles/casadi.dir/matrix/slice.cpp.o
[ 48%] Building CXX object casadi/core/CMakeFiles/casadi.dir/matrix/matrix_tools.cpp.o
[ 48%] Building CXX object casadi/core/CMakeFiles/casadi.dir/sx/sx_element.cpp.o
[ 48%] Building CXX object casadi/core/CMakeFiles/casadi.dir/sx/sx_node.cpp.o
[ 48%] Building CXX object casadi/core/CMakeFiles/casadi.dir/sx/sx_tools.cpp.o
[ 50%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/mx.cpp.o
[ 50%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/mx_node.cpp.o
[ 50%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/constant_mx.cpp.o
[ 50%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/symbolic_mx.cpp.o
[ 50%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/unary_mx.cpp.o
[ 51%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/multiplication.cpp.o
[ 51%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/call_function.cpp.o
[ 51%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/norm.cpp.o
[ 51%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/transpose.cpp.o
[ 51%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/concat.cpp.o
[ 52%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/split.cpp.o
[ 52%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/reshape.cpp.o
[ 52%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/subref.cpp.o
[ 52%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/subassign.cpp.o
[ 52%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/getnonzeros.cpp.o
[ 53%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/set_sparse.cpp.o
[ 53%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/determinant.cpp.o
[ 53%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/inverse.cpp.o
[ 53%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/inner_prod.cpp.o
[ 53%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/multiple_output.cpp.o
[ 55%] Building CXX object casadi/core/CMakeFiles/casadi.dir/mx/assertion.cpp.o
[ 55%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/function.cpp.o
[ 55%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/function_internal.cpp.o
[ 55%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/sx_function.cpp.o
[ 56%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/sx_function_internal.cpp.o
[ 56%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/mx_function.cpp.o
[ 56%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/mx_function_internal.cpp.o
[ 56%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/custom_function.cpp.o
[ 56%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/custom_function_internal.cpp.o
[ 57%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/external_function.cpp.o
[ 57%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/external_function_internal.cpp.o
[ 57%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/linear_solver.cpp.o
[ 57%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/linear_solver_internal.cpp.o
[ 57%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/implicit_function.cpp.o
[ 58%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/implicit_function_internal.cpp.o
[ 58%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/integrator.cpp.o
[ 58%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/integrator_internal.cpp.o
[ 58%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/nlp_solver.cpp.o
[ 58%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/nlp_solver_internal.cpp.o
[ 60%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/homotopy_nlp_solver.cpp.o
[ 60%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/homotopy_nlp_internal.cpp.o
[ 60%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/simulator.cpp.o
[ 60%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/simulator_internal.cpp.o
[ 60%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/control_simulator.cpp.o
[ 60%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/control_simulator_internal.cpp.o
[ 61%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/parallelizer.cpp.o
[ 61%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/parallelizer_internal.cpp.o
[ 61%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/qp_solver.cpp.o
[ 61%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/qp_solver_internal.cpp.o
[ 61%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/stabilized_qp_solver.cpp.o
[ 62%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/stabilized_qp_solver_internal.cpp.o
[ 62%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/sdp_solver.cpp.o
[ 62%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/sdp_solver_internal.cpp.o
[ 62%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/sdqp_solver.cpp.o
[ 62%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/sdqp_solver_internal.cpp.o
[ 64%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/socp_solver.cpp.o
[ 64%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/socp_solver_internal.cpp.o
[ 64%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/qcqp_solver.cpp.o
[ 64%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/qcqp_solver_internal.cpp.o
[ 64%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/lp_solver.cpp.o
[ 65%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/lp_internal.cpp.o
[ 65%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/code_generator.cpp.o
[ 65%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/nullspace.cpp.o
[ 65%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/nullspace_internal.cpp.o
[ 65%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/dple_solver.cpp.o
[ 66%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/dple_internal.cpp.o
[ 66%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/dle_solver.cpp.o
[ 66%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/dle_internal.cpp.o
[ 66%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/lr_dple_solver.cpp.o
[ 66%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/lr_dple_internal.cpp.o
[ 66%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/lr_dle_solver.cpp.o
[ 67%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/lr_dle_internal.cpp.o
[ 67%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/cle_solver.cpp.o
[ 67%] Building CXX object casadi/core/CMakeFiles/casadi.dir/function/cle_internal.cpp.o
[ 67%] Building CXX object casadi/core/CMakeFiles/casadi.dir/misc/integration_tools.cpp.o
[ 67%] Building CXX object casadi/core/CMakeFiles/casadi.dir/misc/symbolic_nlp.cpp.o
[ 67%] Building CXX object casadi/core/CMakeFiles/casadi.dir/misc/xml_file.cpp.o
[ 67%] Building CXX object casadi/core/CMakeFiles/casadi.dir/misc/xml_file_internal.cpp.o
[ 67%] Building CXX object casadi/core/CMakeFiles/casadi.dir/misc/variable.cpp.o
[ 67%] Building CXX object casadi/core/CMakeFiles/casadi.dir/misc/symbolic_ocp.cpp.o
Linking CXX shared library ../../lib/libcasadi.so
[ 71%] Built target casadi
Scanning dependencies of target casadi_qcqpsolver_socp
[ 71%] Building CXX object casadi/solvers/CMakeFiles/casadi_qcqpsolver_socp.dir/qcqp_to_socp.cpp.o
Scanning dependencies of target casadi_linearsolver_lapacklu
[ 73%] Building CXX object casadi/interfaces/lapack/CMakeFiles/casadi_linearsolver_lapacklu.dir/lapack_lu_dense.cpp.o
Scanning dependencies of target casadi_sundials_common
[ 73%] Scanning dependencies of target casadi_linearsolver_lapackqr
Building CXX object casadi/interfaces/sundials/CMakeFiles/casadi_sundials_common.dir/sundials_interface.cpp.o
[ 73%] Building CXX object casadi/interfaces/lapack/CMakeFiles/casadi_linearsolver_lapackqr.dir/lapack_qr_dense.cpp.o
[ 73%] Building CXX object casadi/solvers/CMakeFiles/casadi_qcqpsolver_socp.dir/qcqp_to_socp_meta.cpp.o
[ 73%] Building CXX object casadi/interfaces/lapack/CMakeFiles/casadi_linearsolver_lapackqr.dir/lapack_qr_dense_meta.cpp.o
[ 73%] Building CXX object casadi/interfaces/lapack/CMakeFiles/casadi_linearsolver_lapacklu.dir/lapack_lu_dense_meta.cpp.o
Linking CXX shared library ../../lib/libcasadi_qcqpsolver_socp.so
[ 73%] Built target casadi_qcqpsolver_socp
Scanning dependencies of target casadi_implicitfunction_kinsol
[ 73%] Building CXX object casadi/interfaces/sundials/CMakeFiles/casadi_implicitfunction_kinsol.dir/kinsol_interface.cpp.o
Linking CXX shared library ../../../lib/libcasadi_linearsolver_lapackqr.so
[ 73%] Built target casadi_linearsolver_lapackqr
Scanning dependencies of target casadi_nlpsolver_ipopt
[ 73%] Building CXX object casadi/interfaces/ipopt/CMakeFiles/casadi_nlpsolver_ipopt.dir/ipopt_interface.cpp.o
Linking CXX shared library ../../../lib/libcasadi_linearsolver_lapacklu.so
[ 73%] Built target casadi_linearsolver_lapacklu
Scanning dependencies of target casadi_qpsolver_qpoases
[ 73%] Building CXX object casadi/interfaces/qpoases/CMakeFiles/casadi_qpsolver_qpoases.dir/qpoases_interface.cpp.o
Linking CXX shared library ../../../lib/libcasadi_sundials_common.so
[ 73%] Built target casadi_sundials_common
[ 74%] Building CXX object casadi/interfaces/qpoases/CMakeFiles/casadi_qpsolver_qpoases.dir/qpoases_interface_meta.cpp.o
[ 75%] Building CXX object casadi/interfaces/sundials/CMakeFiles/casadi_implicitfunction_kinsol.dir/kinsol_interface_meta.cpp.o
[ 75%] Building CXX object casadi/interfaces/ipopt/CMakeFiles/casadi_nlpsolver_ipopt.dir/ipopt_nlp.cpp.o
Linking CXX shared library ../../../lib/libcasadi_qpsolver_qpoases.so
[ 75%] Built target casadi_qpsolver_qpoases
Scanning dependencies of target casadi_nlpsolver_knitro
[ 76%] Building CXX object casadi/interfaces/knitro/CMakeFiles/casadi_nlpsolver_knitro.dir/knitro_interface.cpp.o
Linking CXX shared library ../../../lib/libcasadi_implicitfunction_kinsol.so
[ 76%] Built target casadi_implicitfunction_kinsol
Scanning dependencies of target casadi_qpsolver_cplex
[ 76%] Building CXX object casadi/interfaces/cplex/CMakeFiles/casadi_qpsolver_cplex.dir/cplex_interface.cpp.o
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp: In member function ‘virtual void casadi::CplexInterface::init()’:
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:161:29: error: request for member ‘begin’ in ‘(& A_sp)->casadi::Sparsity::colind()’, which is of non-class type ‘const int*’
     transform(A_sp.colind().begin()+1, A_sp.colind().end(), A_sp.colind().begin(), matcnt_.begin(),
                             ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:161:54: error: request for member ‘end’ in ‘(& A_sp)->casadi::Sparsity::colind()’, which is of non-class type ‘const int*’
     transform(A_sp.colind().begin()+1, A_sp.colind().end(), A_sp.colind().begin(), matcnt_.begin(),
                                                      ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:161:75: error: request for member ‘begin’ in ‘(& A_sp)->casadi::Sparsity::colind()’, which is of non-class type ‘const int*’
     transform(A_sp.colind().begin()+1, A_sp.colind().end(), A_sp.colind().begin(), matcnt_.begin(),
                                                                           ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:167:29: error: request for member ‘begin’ in ‘(& H_sp)->casadi::Sparsity::colind()’, which is of non-class type ‘const int*’
     transform(H_sp.colind().begin()+1, H_sp.colind().end(), H_sp.colind().begin(), qmatcnt_.begin(),
                             ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:167:54: error: request for member ‘end’ in ‘(& H_sp)->casadi::Sparsity::colind()’, which is of non-class type ‘const int*’
     transform(H_sp.colind().begin()+1, H_sp.colind().end(), H_sp.colind().begin(), qmatcnt_.begin(),
                                                      ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:167:75: error: request for member ‘begin’ in ‘(& H_sp)->casadi::Sparsity::colind()’, which is of non-class type ‘const int*’
     transform(H_sp.colind().begin()+1, H_sp.colind().end(), H_sp.colind().begin(), qmatcnt_.begin(),
                                                                           ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp: In member function ‘virtual void casadi::CplexInterface::evaluate()’:
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:216:45: error: no matching function for call to ‘getPtr(const int*)’
     const int* matbeg = getPtr(A_sp.colind());
                                             ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:216:45: note: candidates are:
In file included from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/matrix.hpp:34:0,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/sx_element.hpp:33,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/io_interface.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/function.hpp:50,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/qp_solver.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/qp_solver_internal.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.hpp:28,
                 from /home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:25:
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/../std_vector_tools.hpp:620:12: note: template<class T> const T* casadi::getPtr(const std::vector<_RealType>&)
   const T* getPtr(const std::vector<T> &v) {
            ^
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/../std_vector_tools.hpp:620:12: note:   template argument deduction/substitution failed:
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:216:45: note:   mismatched types ‘const std::vector<_RealType>’ and ‘const int*’
     const int* matbeg = getPtr(A_sp.colind());
                                             ^
In file included from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/matrix.hpp:34:0,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/sx_element.hpp:33,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/io_interface.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/function.hpp:50,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/qp_solver.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/qp_solver_internal.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.hpp:28,
                 from /home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:25:
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/../std_vector_tools.hpp:612:6: note: template<class T> T* casadi::getPtr(std::vector<_RealType>&)
   T* getPtr(std::vector<T> &v) {
      ^
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/../std_vector_tools.hpp:612:6: note:   template argument deduction/substitution failed:
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:216:45: note:   mismatched types ‘std::vector<_RealType>’ and ‘const int*’
     const int* matbeg = getPtr(A_sp.colind());
                                             ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:217:42: error: no matching function for call to ‘getPtr(const int*)’
     const int* matind = getPtr(A_sp.row());
                                          ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:217:42: note: candidates are:
In file included from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/matrix.hpp:34:0,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/sx_element.hpp:33,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/io_interface.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/function.hpp:50,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/qp_solver.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/qp_solver_internal.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.hpp:28,
                 from /home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:25:
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/../std_vector_tools.hpp:620:12: note: template<class T> const T* casadi::getPtr(const std::vector<_RealType>&)
   const T* getPtr(const std::vector<T> &v) {
            ^
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/../std_vector_tools.hpp:620:12: note:   template argument deduction/substitution failed:
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:217:42: note:   mismatched types ‘const std::vector<_RealType>’ and ‘const int*’
     const int* matind = getPtr(A_sp.row());
                                          ^
In file included from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/matrix.hpp:34:0,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/sx_element.hpp:33,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/io_interface.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/function.hpp:50,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/qp_solver.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/qp_solver_internal.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.hpp:28,
                 from /home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:25:
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/../std_vector_tools.hpp:612:6: note: template<class T> T* casadi::getPtr(std::vector<_RealType>&)
   T* getPtr(std::vector<T> &v) {
      ^
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/../std_vector_tools.hpp:612:6: note:   template argument deduction/substitution failed:
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:217:42: note:   mismatched types ‘std::vector<_RealType>’ and ‘const int*’
     const int* matind = getPtr(A_sp.row());
                                          ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:227:46: error: no matching function for call to ‘getPtr(const int*)’
     const int* qmatbeg = getPtr(H_sp.colind());
                                              ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:227:46: note: candidates are:
In file included from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/matrix.hpp:34:0,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/sx_element.hpp:33,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/io_interface.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/function.hpp:50,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/qp_solver.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/qp_solver_internal.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.hpp:28,
                 from /home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:25:
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/../std_vector_tools.hpp:620:12: note: template<class T> const T* casadi::getPtr(const std::vector<_RealType>&)
   const T* getPtr(const std::vector<T> &v) {
            ^
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/../std_vector_tools.hpp:620:12: note:   template argument deduction/substitution failed:
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:227:46: note:   mismatched types ‘const std::vector<_RealType>’ and ‘const int*’
     const int* qmatbeg = getPtr(H_sp.colind());
                                              ^
In file included from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/matrix.hpp:34:0,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/sx_element.hpp:33,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/io_interface.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/function.hpp:50,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/qp_solver.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/qp_solver_internal.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.hpp:28,
                 from /home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:25:
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/../std_vector_tools.hpp:612:6: note: template<class T> T* casadi::getPtr(std::vector<_RealType>&)
   T* getPtr(std::vector<T> &v) {
      ^
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/../std_vector_tools.hpp:612:6: note:   template argument deduction/substitution failed:
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:227:46: note:   mismatched types ‘std::vector<_RealType>’ and ‘const int*’
     const int* qmatbeg = getPtr(H_sp.colind());
                                              ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:228:43: error: no matching function for call to ‘getPtr(const int*)’
     const int* qmatind = getPtr(H_sp.row());
                                           ^
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:228:43: note: candidates are:
In file included from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/matrix.hpp:34:0,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/sx_element.hpp:33,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/io_interface.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/function.hpp:50,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/qp_solver.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/qp_solver_internal.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.hpp:28,
                 from /home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:25:
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/../std_vector_tools.hpp:620:12: note: template<class T> const T* casadi::getPtr(const std::vector<_RealType>&)
   const T* getPtr(const std::vector<T> &v) {
            ^
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/../std_vector_tools.hpp:620:12: note:   template argument deduction/substitution failed:
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:228:43: note:   mismatched types ‘const std::vector<_RealType>’ and ‘const int*’
     const int* qmatind = getPtr(H_sp.row());
                                           ^
In file included from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/matrix.hpp:34:0,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/sx_element.hpp:33,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/io_interface.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/function.hpp:50,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/qp_solver.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/qp_solver_internal.hpp:29,
                 from /home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.hpp:28,
                 from /home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:25:
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/../std_vector_tools.hpp:612:6: note: template<class T> T* casadi::getPtr(std::vector<_RealType>&)
   T* getPtr(std::vector<T> &v) {
      ^
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/function/../sx/../matrix/../std_vector_tools.hpp:612:6: note:   template argument deduction/substitution failed:
/home/casadibot/slaves/linuxbot/full/source/casadi/interfaces/cplex/cplex_interface.cpp:228:43: note:   mismatched types ‘std::vector<_RealType>’ and ‘const int*’
     const int* qmatind = getPtr(H_sp.row());
                                           ^
make[2]: *** [casadi/interfaces/cplex/CMakeFiles/casadi_qpsolver_cplex.dir/cplex_interface.cpp.o] Error 1
make[1]: *** [casadi/interfaces/cplex/CMakeFiles/casadi_qpsolver_cplex.dir/all] Error 2
make[1]: *** Waiting for unfinished jobs....
[ 76%] Building CXX object casadi/interfaces/ipopt/CMakeFiles/casadi_nlpsolver_ipopt.dir/ipopt_interface_meta.cpp.o
[ 76%] Building CXX object casadi/interfaces/knitro/CMakeFiles/casadi_nlpsolver_knitro.dir/knitro_interface_meta.cpp.o
Linking CXX shared library ../../../lib/libcasadi_nlpsolver_ipopt.so
[ 76%] Built target casadi_nlpsolver_ipopt
Linking CXX shared library ../../../lib/libcasadi_nlpsolver_knitro.so
[ 76%] Built target casadi_nlpsolver_knitro
make: *** [all] Error 2

```
