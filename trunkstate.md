The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [1285dd907fdb900e9361604143a299f9498d0f84](https://github.com/casadi/casadi/commit/1285dd907fdb900e9361604143a299f9498d0f84), changelist 87cdd3c, 7570158, d442487, 6684af3, 0ec3c44, 077e6bd, 1285dd9. 
 Here's the log file for step 'generatedocs': 
```
patch -u Doxyfile.in publish.patch -o - | sed 's/PROJECT_NUMBER         = /PROJECT_NUMBER         = 1285dd907fdb900e9361604143a299f9498d0f84/' | doxygen -
patching file - (read from Doxyfile.in)
Hunk #1 succeeded at 1087 with fuzz 2 (offset 4 lines).
Warning: Tag `SYMBOL_CACHE_SIZE' at line 294 of file - has become obsolete.
To avoid this warning please remove this line from your configuration file or upgrade it using "doxygen -u"
Warning: Tag `SHOW_DIRECTORIES' at line 494 of file - has become obsolete.
To avoid this warning please remove this line from your configuration file or upgrade it using "doxygen -u"
Warning: Tag `HTML_ALIGN_MEMBERS' at line 858 of file - has become obsolete.
To avoid this warning please remove this line from your configuration file or upgrade it using "doxygen -u"
Warning: Tag `USE_INLINE_TREES' at line 1043 of file - has become obsolete.
To avoid this warning please remove this line from your configuration file or upgrade it using "doxygen -u"
Warning: doxygen no longer ships with the FreeSans font.
You may want to clear or change DOT_FONTNAME.
Otherwise you run the risk that the wrong font is being used for dot generated graphs.
error: the type 'dirs' is not supported for the entry tag within a navindex! Check your layout file!
Parsing layout file style/DoxygenLayout.xml...
Searching for include files...
Searching for example files...
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/examples
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/examples/algebra
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/examples/ctemplate
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/examples/FX
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/examples/integrators
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/examples/matrix
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/examples/misc
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/examples/MX
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/examples/solvers
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/examples/SX
Searching for images...
Searching for dot files...
Searching for msc files...
Searching for dia files...
Searching for files to exclude
Searching for files to process...
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/symbolic
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/symbolic/fx
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/symbolic/mx
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/symbolic/runtime
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/symbolic/sx
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/interfaces
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/interfaces/acado
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/interfaces/cplex
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/interfaces/csparse
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/interfaces/dsdp
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/interfaces/ipopt
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/interfaces/knitro
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/interfaces/lapack
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/interfaces/ooqp
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/interfaces/qpoases
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/interfaces/slicot
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/interfaces/snopt
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/interfaces/worhp
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/optimal_control
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/control
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/integration
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/convex_programming
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/doxygen-tutorial
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/examples
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/examples/algebra
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/examples/ctemplate
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/examples/FX
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/examples/integrators
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/examples/matrix
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/examples/misc
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/examples/MX
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/examples/solvers
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/examples/SX
Searching for files in directory /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra
Reading formula repository...
Reading and parsing tag files
Parsing files
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/autogenerated.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/autogenerated.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/casadi.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/casadi.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/casadi_calculus.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/casadi_calculus.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/casadi_exception.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/casadi_exception.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/casadi_limits.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/casadi_limits.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/casadi_math.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/casadi_math.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/casadi_meta.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/casadi_meta.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/casadi_meta.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/casadi_meta.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/casadi_options.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/casadi_options.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/casadi_options.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/casadi_options.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/casadi_types.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/casadi_types.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/expression_tools.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/expression_tools.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/functor.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/functor.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/functor.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/functor.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/functor_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/functor_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/functor_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/functor_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/code_generator.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/code_generator.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/code_generator.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/code_generator.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/control_simulator.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/control_simulator.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/control_simulator.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/control_simulator.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/control_simulator_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/control_simulator_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/control_simulator_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/control_simulator_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/custom_function.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/custom_function.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/custom_function.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/custom_function.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/custom_function_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/custom_function_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/custom_function_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/custom_function_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/external_function.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/external_function.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/external_function.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/external_function.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/external_function_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/external_function_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/external_function_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/external_function_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_tools.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_tools.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_tools.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_tools.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/generic_integrator.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/generic_integrator.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/generic_integrator.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/generic_integrator.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/generic_integrator_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/generic_integrator_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/ge/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/implicit_function.hpp:34: warning: missing title after \defgroup ImplicitFunction_doc
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/integrator.hpp:28: warning: missing title after \defgroup DAE_doc
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/linear_solver.hpp:28: warning: missing title after \defgroup LinearSolver_doc
neric_integrator_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/generic_integrator_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/implicit_function.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/implicit_function.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/implicit_function.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/implicit_function.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/implicit_function_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/implicit_function_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/implicit_function_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/implicit_function_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/integrator.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/integrator.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/integrator.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/integrator.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/integrator_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/integrator_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/integrator_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/integrator_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/io_interface.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/io_interface.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/io_scheme.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/io_scheme.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/io_scheme.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/io_scheme.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/io_scheme_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/io_scheme_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/io_scheme_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/io_scheme_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/io_scheme_vector.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/io_scheme_vector.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/linear_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/linear_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/linear_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/linear_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/linear_solver_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/linear_solver_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/linear_solver_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/linear_solver_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/lp_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/lp_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/lp_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/lp_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/lp_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/lp_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/lp_solver.hpp:29: warning: missing title after \defgroup LPSolver_doc
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/nlp_solver.hpp:29: warning: missing title after \defgroup NLPSolver_doc
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/qcqp_solver.hpp:31: warning: missing title after \defgroup QCQPSolver_doc
/source/symbolic/fx/lp_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/lp_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/mx_function.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/mx_function.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/mx_function.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/mx_function.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/mx_function_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/mx_function_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/mx_function_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/mx_function_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/nlp_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/nlp_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/nlp_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/nlp_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/nlp_solver_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/nlp_solver_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/nlp_solver_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/nlp_solver_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/ocp_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/ocp_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/ocp_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/ocp_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/ocp_solver_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/ocp_solver_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/ocp_solver_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/ocp_solver_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/parallelizer.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/parallelizer.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/parallelizer.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/parallelizer.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/parallelizer_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/parallelizer_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/parallelizer_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/parallelizer_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/qcqp_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/qcqp_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/qcqp_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/qcqp_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/qcqp_solver_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/qcqp_solver_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/qcqp_solver_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/qcqp_solver_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/qp_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/qp_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/qp_solver.hpp...
P/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/qp_solver.hpp:31: warning: missing title after \defgroup QPSolver_doc
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sdp_solver.hpp:29: warning: missing title after \defgroup SDPSolver_doc
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sdqp_solver.hpp:29: warning: missing title after \defgroup SDQPSolver_doc
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/socp_solver.hpp:29: warning: missing title after \defgroup SOCPSolver_doc
arsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/qp_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/qp_solver_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/qp_solver_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/qp_solver_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/qp_solver_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/schemes_helpers.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/schemes_helpers.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/schemes_metadata.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/schemes_metadata.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/schemes_metadata.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/schemes_metadata.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sdp_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sdp_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sdp_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sdp_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sdp_solver_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sdp_solver_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sdp_solver_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sdp_solver_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sdqp_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sdqp_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sdqp_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sdqp_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sdqp_solver_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sdqp_solver_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sdqp_solver_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sdqp_solver_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/simulator.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/simulator.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/simulator.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/simulator.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/simulator_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/simulator_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/simulator_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/simulator_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/socp_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/socp_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/socp_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/socp_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/socp_solver_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/socp_solver_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/socp_solver_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/socp_solver_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/stabilized_qp_solver.cpp...
Parsing file /home/c/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/stabilized_qp_solver.hpp:32: warning: missing title after \defgroup StabilizedQPSolver_doc
asadibot/slaves/linuxbot/full/source/symbolic/fx/stabilized_qp_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/stabilized_qp_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/stabilized_qp_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/stabilized_qp_solver_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/stabilized_qp_solver_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/stabilized_qp_solver_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/stabilized_qp_solver_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sx_function.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sx_function.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sx_function.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sx_function.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sx_function_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sx_function_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sx_function_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sx_function_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/symbolic_qr.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/symbolic_qr.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/symbolic_qr.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/symbolic_qr.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/symbolic_qr_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/symbolic_qr_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/symbolic_qr_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/symbolic_qr_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/x_function_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/x_function_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/xfunction_tools.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/xfunction_tools.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/xfunction_tools.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/xfunction_tools.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/generic_type.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/generic_type.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/generic_type.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/generic_type.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/generic_type_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/generic_type_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/generic_expression.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/generic_expression.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/generic_expression_tools.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/generic_expression_tools.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/generic_matrix.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/generic_matrix.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/generic_matrix_tools.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/generic_matrix_tools.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/matrix.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/matrix.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/matrix_impl.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/matrix_impl.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/matrix_tools.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/matrix_tools.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/matrix_tools.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/matrix_tools.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/nonzeros.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/nonzeros.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/slice.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/slice.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/slice.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/slice.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/sparsity_tools.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/sparsity_tools.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/sparsity_tools.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/sparsity_tools.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/submatrix.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/submatrix.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/assertion.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/assertion.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/assertion.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/assertion.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/binary_mx.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/binary_mx.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/binary_mx_impl.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/binary_mx_impl.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/call_fx.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/call_fx.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/call_fx.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/call_fx.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/constant_mx.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/constant_mx.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/constant_mx.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/constant_mx.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/determinant.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/determinant.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/determinant.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/determinant.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/getnonzeros.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/getnonzeros.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/getnonzeros.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/getnonzeros.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/inner_prod.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/inner_prod.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/inner_prod.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/inner_prod.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/inverse.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/inverse.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/inverse.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/inverse.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/multiple_output.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/multiple_output.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/multiple_output.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/multiple_output.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/multiplication.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/multiplication.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/multiplication_impl.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/multiplication_impl.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx_node.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx_node.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx_node.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx_node.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx_tools.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx_tools.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx_tools.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx_tools.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/norm.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/norm.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/norm.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/norm.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/reshape.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/reshape.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/reshape.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/reshape.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/set_sparse.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/set_sparse.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/set_sparse.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/set_sparse.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/setnonzeros.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/setnonzeros.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/setnonzeros_impl.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/setnonzeros_impl.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/solve.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/solve.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/solve_impl.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/solve_impl.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/subassign.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/subassign.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/subassign.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/subassign.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/subref.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/subref.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/subref.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/subref.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/symbolic_mx.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/symbolic_mx.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/symbolic_mx.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/symbolic_mx.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/transpose.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/transpose.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/transpose.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/transpose.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/unary_mx.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/unary_mx.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/unary_mx.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/unary_mx.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/vertcat.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/vertcat.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/vertcat.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/vertcat.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/vertsplit.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/vertsplit.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/vertsplit.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/vertsplit.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/options_functionality.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/options_functionality.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/options_functionality.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/options_functionality.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/polynomial.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/polynomial.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/polynomial.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/polynomial.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/printable_object.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/printable_object.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/printable_object.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/printable_object.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/profiling.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/profiling.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/profiling.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/profiling.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/runtime/runtime.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/runtime/runtime.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/shared_object.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/shared_object.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/shared_object.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/shared_object.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/stl_vector_tools.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/stl_vector_tools.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/stl_vector_tools.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/stl_vector_tools.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/binary_sx.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/binary_sx.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/constant_sx.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/constant_sx.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx_node.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx_node.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx_node.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx_node.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx_tools.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx_tools.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx_tools.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx_tools.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/symbolic_sx.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/symbolic_sx.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/unary_sx.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/unary_sx.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/weak_ref.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/weak_ref.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/symbolic/weak_ref.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/symbolic/weak_ref.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/acado/acado_ocp_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/acado/acado_ocp_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/acado/acado_ocp_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/acado/acado_ocp_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/cplex/cplex_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/cplex/cplex_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/cplex/cplex_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/cplex/cplex_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/cplex/cplex_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/cplex/cplex_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/cplex/cplex_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/cplex/cplex_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/csparse/csparse.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/csparse/csparse.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/csparse/csparse.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/csparse/csparse.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/csparse/csparse_cholesky.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/csparse/csparse_cholesky.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/csparse/csparse_cholesky.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/csparse/csparse_cholesky.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/csparse/csparse_cholesky_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/csparse/csparse_cholesky_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/csparse/csparse_cholesky_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/csparse/csparse_cholesky_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/csparse/csparse_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/csparse/csparse_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/csparse/csparse_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/csparse/csparse_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/dsdp/dsdp_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/dsdp/dsdp_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/dsdp/dsdp_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/dsdp/dsdp_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/dsdp/dsdp_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/dsdp/dsdp_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/dsdp/dsdp_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/dsdp/dsdp_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/ipopt/ipopt_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/ipopt/ipopt_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/ipopt/ipopt_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/ipopt/ipopt_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/ipopt/ipopt_nlp.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/ipopt/ipopt_nlp.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/ipopt/ipopt_nlp.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/ipopt/ipopt_nlp.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/ipopt/ipopt_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/ipopt/ipopt_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/ipopt/ipopt_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/ipopt/ipopt_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/knitro/knitro_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/knitro/knitro_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/knitro/knitro_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/knitro/knitro_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/knitro/knitro_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/knitro/knitro_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/knitro/knitro_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/knitro/knitro_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/lapack/lapack_lu_dense.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/lapack/lapack_lu_dense.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/lapack/lapack_lu_dense.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/lapack/lapack_lu_dense.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/lapack/lapack_qr_dense.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/lapack/lapack_qr_dense.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/lapack/lapack_qr_dense.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/lapack/lapack_qr_dense.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/ooqp/ooqp_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/ooqp/ooqp_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/ooqp/ooqp_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/ooqp/ooqp_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/ooqp/ooqp_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/ooqp/ooqp_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/ooqp/ooqp_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/ooqp/ooqp_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/qpoases/qpoases_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/qpoases/qpoases_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/qpoases/qpoases_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/qpoases/qpoases_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/qpoases/qpoases_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/qpoases/qpoases_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/qpoases/qpoases_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/qpoases/qpoases_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/slicot/psd_indef_dple_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/slicot/psd_indef_dple_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/slicot/psd_indef_dple_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/slicot/psd_indef_dple_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/slicot/psd_indef_dple_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/slicot/psd_indef_dple_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/slicot/psd_indef_dple_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/slicot/psd_indef_dple_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/slicot/slicot_tools.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/slicot/slicot_tools.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/slicot/slicot_tools.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/slicot/slicot_tools.hp/home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/idas_integrator.hpp:29: warning: missing title after \defgroup IdasIntegrator_doc
p...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/snopt/snopt_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/snopt/snopt_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/snopt/snopt_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/snopt/snopt_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/snopt/snopt_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/snopt/snopt_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/snopt/snopt_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/snopt/snopt_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/snopt/wsnopt.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/snopt/wsnopt.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/sqic_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/sqic_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/sqic_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/sqic_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/sqic_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/sqic_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/sqic_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/sqic_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/stabilized_sqic_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/stabilized_sqic_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/stabilized_sqic_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/stabilized_sqic_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/stabilized_sqic_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/stabilized_sqic_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/stabilized_sqic_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/stabilized_sqic_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/wsqic.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/wsqic.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/wsqic.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/wsqic.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/cvodes_integrator.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/cvodes_integrator.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/cvodes_integrator.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/cvodes_integrator.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/cvodes_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/cvodes_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/cvodes_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/cvodes_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/idas_integrator.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/idas_integrator.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/idas_integrator.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/idas_integrator.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/idas_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/idas_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/idas_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/idas_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/kinsol_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/kinsol_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/kinsol_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/kinsol_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/kinsol_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/kinsol_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/kinsol_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/kinsol_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/sundials_integrator.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/sundials_integrator.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/sundials_integrator.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/sundials_integrator.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/sundials_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/sundials_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/sundials_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/sundials_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/worhp/worhp_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/worhp/worhp_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/worhp/worhp_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/worhp/worhp_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/worhp/worhp_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/worhp/worhp_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/interfaces/worhp/worhp_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/interfaces/worhp/worhp_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_collocation.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_collocation.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_collocation.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_collocation.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_collocation_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_collocation_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_collocation_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_collocation_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_multiple_shooting.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_multiple_shooting.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_multiple_shooting.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_multiple_shooting.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_multiple_shooting_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_multiple_shooting_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_multiple_shooting_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_multiple_shooting_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_single_shooting.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_single_shooting.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_single_shooting.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_single_shooting.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_single_shooting_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_single_shooting_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_single_shooting_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/direct_single_shooting_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/ocp_tools.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/ocp_tools.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/ocp_tools.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/ocp_tools.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/symbolic_ocp.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/symbolic_ocp.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/symbolic_ocp.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/symbolic_ocp.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/variable.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/variable.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/variable.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/variable.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/variable_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/variable_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/variable_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/variable_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/variable_tools.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/variable_tools.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/variable_tools.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/variable_tools.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/xml_node.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/xml_node.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/optimal_control/xml_node.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/optimal_control/xml_node.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/control/dple_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/control/dple_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/control/dple_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/control/dple_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/control/dple_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/control/dple_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/control/dple_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/control/dple_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/control/simple_indef_dple_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/control/simple_indef_dple_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/control/simple_indef_dple_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/control/simple_indef_dple_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/control/simple_indef_dple_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/control/simple_indef_dple_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/control/simple_indef_dple_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/control/simple_indef_dple_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/fixed_step_integrator.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/fixed_step_integrator.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/fixed_step_integrator.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/fixed_step_integrator.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/fixed_step_integrator_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/fixed_step_integrator_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/fixed_step_integrator_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/fixed_step_integrator_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/implicit_fixed_step_integrator.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/implicit_fixed_step_integrator.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/implicit_fixed_step_integrator.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/implicit_fixed_step_integrator.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/implicit_fixed_step_integrator_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/implicit_fixed_step_integrator_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/implicit_fixed_step_integrator_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/implicit_fixed_step_integrator_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/integration_tools.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/integration_tools.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/integration_tools.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/integration_tools.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/irk_integrator.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/irk_integrator.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/irk_integrator.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/irk_integrator.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/irk_integrator_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/irk_integrator_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/irk_integrator_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/irk_integrator_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/old_collocation_integrator.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/old_collocation_integrator.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/old_collocation_integrator.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/old_collocation_integrator.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/old_collocation_integrator_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/old_collocation_integrator_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/old_collocation_integrator_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/old_collocation_integrator_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/rk_integrator.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/rk_integrator.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/rk_integrator.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/rk_integrator.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/rk_integrator_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/rk_integrator_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/integration/rk_integrator_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/integration/rk_integrator_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/newton_implicit_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/newton_implicit_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/newton_implicit_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/newton_implicit_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/newton_implicit_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/newton_implicit_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/newton_implicit_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/newton_implicit_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/nlp_implicit_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/nlp_implicit_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/nlp_implicit_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/nlp_implicit_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/nlp_implicit_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/nlp_implicit_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/nlp_implicit_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/nlp_implicit_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/nlp_qp_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/nlp_qp_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/nlp_qp_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/nlp_qp_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/nlp_qp_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/nlp_qp_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/nlp_qp_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/nlp_qp_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/scpgen.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/scpgen.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/scpgen.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/scpgen.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/scpgen_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/scpgen_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/scpgen_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/scpgen_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_method.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_method.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_method.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_method.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_method.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_method.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_method.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_method.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/symbolic_nlp.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/symbolic_nlp.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/symbolic_nlp.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/symbolic_nlp.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/qcqp_qp_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/qcqp_qp_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/qcqp_qp_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/qcqp_qp_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/qcqp_qp_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/qcqp_qp_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/qcqp_qp_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/qcqp_qp_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/qp_lp_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/qp_lp_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/qp_lp_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/qp_lp_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/qp_lp_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/qp_lp_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/qp_lp_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/qp_lp_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/qp_stabilizer.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/qp_stabilizer.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/qp_stabilizer.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/qp_stabilizer.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/qp_stabilizer_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/qp_stabilizer_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/qp_stabilizer_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/qp_stabilizer_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/sdp_sdqp_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/sdp_sdqp_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/sdp_sdqp_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/sdp_sdqp_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/sdp_sdqp_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/sdp_sdqp_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/sdp_sdqp_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/sdp_sdqp_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/sdp_socp_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/sdp_socp_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/sdp_socp_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/sdp_socp_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/sdp_socp_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/sdp_socp_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/sdp_socp_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/sdp_socp_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/socp_qcqp_internal.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/socp_qcqp_internal.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/socp_qcqp_internal.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/socp_qcqp_internal.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/socp_qcqp_solver.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/socp_qcqp_solver.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/convex_programming/socp_qcqp_solver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/convex_programming/socp_qcqp_solver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/doxygen-tutorial/01.dox...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/doxygen-tutorial/01.dox...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/doxygen-tutorial/02.dox...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/doxygen-tutorial/02.dox...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/doxygen-tutorial/03.dox...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/doxygen-tutorial/03.dox...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/doxygen-tutorial/04.dox...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/doxygen-tutorial/04.dox...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/doxygen-tutorial/05.dox...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/doxygen-tutorial/05.dox...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/doxygen-tutorial/06.dox...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/doxygen-tutorial/06.dox...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/doxygen-tutorial/main.dox...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/doxygen-tutorial/main.dox...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/algebra/LinearSolver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/algebra/LinearSolver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/ctemplate/ctemplate.cpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/ctemplate/ctemplate.cpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/FX/customfunction.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/FX/customfunction.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/FX/customfunction_c.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/FX/customfunction_c.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/FX/expand.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/FX/expand.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/FX/parallelizer.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/FX/parallelizer.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/integrators/controlsimulator.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/integrators/controlsimulator.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/integrators/idas.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/integrators/idas.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/integrators/simulator.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/integrators/simulator.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/integrators/tolerance.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/integrators/tolerance.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/matrix/coloring.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/matrix/coloring.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/matrix/dulmageMendelsohn.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/matrix/dulmageMendelsohn.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/matrix/stronglyConnectedComponents.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/matrix/stronglyConnectedComponents.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/misc/all.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/misc/all.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/misc/assertion.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/misc/assertion.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/misc/dotdraw.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/misc/dotdraw.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/misc/limitPrinting.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/misc/limitPrinting.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/misc/limitPrinting_c.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/misc/limitPrinting_c.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/misc/printme.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/misc/printme.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/misc/range.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/misc/range.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/MX/createParent.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/MX/createParent.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/MX/matrix_expand.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/MX/matrix_expand.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/MX/veccat.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/MX/veccat.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/solvers/callback.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/solvers/callback.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/solvers/exacthessian.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/solvers/exacthessian.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/solvers/ipopt.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/solvers/ipopt.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/solvers/KinsolSolver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/solvers/KinsolSolver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/solvers/NewtonImplicitSolver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/solvers/NewtonImplicitSolver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/solvers/NLPImplicitSolver.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/solvers/NLPImplicitSolver.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/SX/countNodes.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/SX/countNodes.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/SX/generateCode.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/SX/generateCode.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/SX/jacSparsity.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/SX/jacSparsity.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/SX/ssym.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/SX/ssym.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/SX/SXaddition.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/SX/SXaddition.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/SX/SXFunction_constr_oct.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/SX/SXFunction_constr_oct.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/SX/SXFunction_constr_py.hpp...
Parsing fi/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:1: warning: missing title after \defgroup scheme_IntegratorOutput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:11: warning: missing title after \defgroup scheme_QCQPSolverInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:29: warning: missing title after \defgroup scheme_HessLagOutput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:40: warning: missing title after \defgroup scheme_LinsolInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:48: warning: missing title after \defgroup scheme_SOCPOutput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:58: warning: missing title after \defgroup scheme_NLPSolverOutput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:70: warning: missing title after \defgroup scheme_SDPInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:84: warning: missing title after \defgroup scheme_LPSolverInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:96: warning: missing title after \defgroup scheme_RDAEInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:109: warning: missing title after \defgroup scheme_DPLEInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:117: warning: missing title after \defgroup scheme_NLPOutput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:125: warning: missing title after \defgroup scheme_SOCPInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:141: warning: missing title after \defgroup scheme_SDPOutput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:154: warning: missing title after \defgroup scheme_NLPSolverInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:168: warning: missing title after \defgroup scheme_DAEInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:178: warning: missing title after \defgroup scheme_DAEOutput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:187: warning: missing title after \defgroup scheme_InputOutputScheme
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:193: warning: missing title after \defgroup scheme_InputOutputScheme
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:199: warning: missing title after \defgroup scheme_StabilizedQPSolverInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:217: warning: missing title after \defgroup scheme_GradFInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:225: warning: missing title after \defgroup scheme_LPSolverOutput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:235: warning: missing title after \defgroup scheme_GradFOutput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:244: warning: missing title after \defgroup scheme_SDQPInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:259: warning: missing title after \defgroup scheme_OCPInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:278: warning: missing title after \defgroup scheme_QCQPSolverOutput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:288: warning: missing title after \defgroup scheme_MayerInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:296: warning: missing title after \defgroup scheme_ControlledDAEInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:311: warning: missing title after \defgroup scheme_NLPInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:319: warning: missing title after \defgroup scheme_IntegratorInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:329: warning: missing title after \defgroup scheme_QPSolverInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:344: warning: missing title after \defgroup scheme_OCPOutput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:354: warning: missing title after \defgroup scheme_RDAEOutput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:363: warning: missing title after \defgroup scheme_JacGOutput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:372: warning: missing title after \defgroup scheme_LinsolOutput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:379: warning: missing title after \defgroup scheme_SDQPOutput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:392: warning: missing title after \defgroup scheme_ControlSimulatorInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:401: warning: missing title after \defgroup scheme_JacGInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:409: warning: missing title after \defgroup scheme_DPLEOutput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:416: warning: missing title after \defgroup scheme_HessLagInput
/home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp:426: warning: missing title after \defgroup scheme_QPSolverOutput
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/code_generator.cpp:92: warning: no uniquely matching class member found for 
  void CasADi::CodeGenerator::printVector(std::ostream &s, const std::string &name, const vector< int > &v)
Possible candidates:
  static void CasADi::CodeGenerator::printVector(std::ostream &s, const std::string &name, const std::vector< int > &v)' at line 94 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/code_generator.hpp
  static void CasADi::CodeGenerator::printVector(std::ostream &s, const std::string &name, const std::vector< double > &v)' at line 97 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/code_generator.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/code_generator.cpp:101: warning: no uniquely matching class member found for 
  void CasADi::CodeGenerator::printVector(std::ostream &s, const std::string &name, const vector< double > &v)
Possible candidates:
  static void CasADi::CodeGenerator::printVector(std::ostream &s, const std::string &name, const std::vector< int > &v)' at line 94 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/code_generator.hpp
  static void CasADi::CodeGenerator::printVector(std::ostream &s, const std::string &name, const std::vector< double > &v)' at line 97 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/code_generator.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/control_simulator.cpp:32: warning: no matching class member found for 
  CasADi::ControlSimulator::ControlSimulator(const CasADi::FX &dae, const CasADi::FX &output_fcn, const vector< double > &grid)
Possible candidates:
  CasADi::ControlSimulator::ControlSimulator()
  CasADi::ControlSimulator::ControlSimulator(const FX &dae, const FX &output_fcn, const std::vector< double > &grid)
  CasADi::ControlSimulator::ControlSimulator(const FX &dae, const FX &output_fcn, const Matrix< double > &grid)
  CasADi::ControlSimulator::ControlSimulator(const FX &dae, const std::vector< double > &grid)
  CasADi::ControlSimulator::ControlSimulator(const FX &dae, const Matrix< double > &grid)

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/control_simulator.cpp:42: warning: no matching class member found for 
  CasADi::ControlSimulator::ControlSimulator(const CasADi::FX &dae, const vector< double > &grid)
Possible candidates:
  CasADi::ControlSimulator::ControlSimulator()
  CasADi::ControlSimulator::ControlSimulator(const FX &dae, const FX &output_fcn, const std::vector< double > &grid)
  CasADi::ControlSimulator::ControlSimulator(const FX &dae, const FX &output_fcn, const Matrix< double > &grid)
  CasADi::ControlSimulator::ControlSimulator(const FX &dae, const std::vector< double > &grid)
  CasADi::ControlSimulator::ControlSimulator(const FX &dae, const Matrix< double > &grid)

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/custom_function.cpp:36: warning: no matching class member found for 
  CasADi::CustomFunction::CustomFunction(const CasADi::CustomEvaluate &c_fcn, const vector< CasADi::CRSSparsity > &inputscheme, const vector< CRSSparsity > &outputscheme)
Possible candidates:
  CasADi::CustomFunction::CustomFunction()
  CasADi::CustomFunction::CustomFunction(const CustomEvaluate &c_fcn, const std::vector< CRSSparsity > &inputscheme, const std::vector< CRSSparsity > &outputscheme)
  CasADi::CustomFunction::CustomFunction(const CustomEvaluate &c_fcn, const IOSchemeVector< CRSSparsity > &inputscheme, const std::vector< CRSSparsity > &outputscheme)
  CasADi::CustomFunction::CustomFunction(const CustomEvaluate &c_fcn, const std::vector< CRSSparsity > &inputscheme, const IOSchemeVector< CRSSparsity > &outputscheme)
  CasADi::CustomFunction::CustomFunction(const CustomEvaluate &c_fcn, const IOSchemeVector< CRSSparsity > &inputscheme, const IOSchemeVector< CRSSparsity > &outputscheme)
  CasADi::CustomFunction::CustomFunction(const CustomEvaluate &c_fcn)

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/custom_function.cpp:40: warning: no matching class member found for 
  CasADi::CustomFunction::CustomFunction(const CasADi::CustomEvaluate &c_fcn, const CasADi::IOSchemeVector< CasADi::CRSSparsity > &inputscheme, const vector< CasADi::CRSSparsity > &outputscheme)
Possible candidates:
  CasADi::CustomFunction::CustomFunction()
  CasADi::CustomFunction::CustomFunction(const CustomEvaluate &c_fcn, const std::vector< CRSSparsity > &inputscheme, const std::vector< CRSSparsity > &outputscheme)
  CasADi::CustomFunction::CustomFunction(const CustomEvaluate &c_fcn, const IOSchemeVector< CRSSparsity > &inputscheme, const std::vector< CRSSparsity > &outputscheme)
  CasADi::CustomFunction::CustomFunction(const CustomEvaluate &c_fcn, const std::vector< CRSSparsity > &inputscheme, const IOSchemeVector< CRSSparsity > &outputscheme)
  CasADi::CustomFunction::CustomFunction(const CustomEvaluate &c_fcn, const IOSchemeVector< CRSSparsity > &inputscheme, const IOSchemeVector< CRSSparsity > &outputscheme)
  CasADi::CustomFunction::CustomFunction(const CustomEvaluate &c_fcn)

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/custom_function.cpp:45: warning: no matching class member found for 
  CasADi::CustomFunction::CustomFunction(const CasADi::CustomEvaluate &c_fcn, const vector< CasADi::CRSSparsity > &inputscheme, const IOSchemeVector< CRSSparsity > &outputscheme)
Possible candidates:
  CasADi::CustomFunction::CustomFunction()
  CasADi::CustomFunction::CustomFunction(const CustomEvaluate &c_fcn, const std::vector< CRSSparsity > &inputscheme, const std::vector< CRSSparsity > &outputscheme)
  CasADi::CustomFunction::CustomFunction(const CustomEvaluate &c_fcn, const IOSchemeVector< CRSSparsity > &inputscheme, const std::vector< CRSSparsity > &outputscheme)
  CasADi::CustomFunction::CustomFunction(const CustomEvaluate &c_fcn, const std::vector< CRSSparsity > &inputscheme, const IOSchemeVector< CRSSparsity > &outputscheme)
  CasADi::CustomFunction::CustomFunction(const CustomEvaluate &c_fcn, const IOSchemeVector< CRSSparsity > &inputscheme, const IOSchemeVector< CRSSparsity > &outputscheme)
  CasADi::CustomFunction::CustomFunction(const CustomEvaluate &c_fcn)

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.cpp:60: warning: no uniquely matching class member found for 
  vector< MX > CasADi::FX::call(const vector< CasADi::MX > &arg)
Possible candidates:
  std::vector< MX > CasADi::FX::call(const MX &arg)' at line 222 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp
  std::vector< MX > CasADi::FX::call(const std::vector< MX > &arg)' at line 226 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp
  void CasADi::FX::call(const MXVector &arg, MXVector &res, const MXVectorVector &fseed, MXVectorVector &fsens, const MXVectorVector &aseed, MXVectorVector &asens)' at line 232 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp
  std::vector< std::vector< MX > > CasADi::FX::call(const std::vector< std::vector< MX > > &arg, const Dictionary &paropt=Dictionary())' at line 244 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.cpp:73: warning: no uniquely matching class member found for 
  vector< vector< MX > > CasADi::FX::call(const vector< vector< CasADi::MX > > &x, const Dictionary &paropt)
Possible candidates:
  std::vector< MX > CasADi::FX::call(const MX &arg)' at line 222 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp
  std::vector< MX > CasADi::FX::call(const std::vector< MX > &arg)' at line 226 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp
  void CasADi::FX::call(const MXVector &arg, MXVector &res, const MXVectorVector &fseed, MXVectorVector &fsens, const MXVectorVector &aseed, MXVectorVector &asens)' at line 232 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp
  std::vector< std::vector< MX > > CasADi::FX::call(const std::vector< std::vector< MX > > &arg, const Dictionary &paropt=Dictionary())' at line 244 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.cpp:254: warning: no matching class member found for 
  vector< SXMatrix > CasADi::FX::evalSX(const vector< CasADi::Matrix< SX > > &arg)
Possible candidates:
  std::vector< SXMatrix > CasADi::FX::evalSX(const std::vector< SXMatrix > &arg)
  void CasADi::FX::evalSX(const SXMatrixVector &arg, SXMatrixVector &res, const SXMatrixVectorVector &fseed, SXMatrixVectorVector &fsens, const SXMatrixVectorVector &aseed, SXMatrixVectorVector &asens)

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.cpp:262: warning: no uniquely matching class member found for 
  vector< MX > CasADi::FX::evalMX(const vector< CasADi::MX > &arg)
Possible candidates:
  std::vector< MX > CasADi::FX::evalMX(const std::vector< MX > &arg)' at line 254 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp
  void CasADi::FX::evalMX(const MXVector &arg, MXVector &res, const MXVectorVector &fseed, MXVectorVector &fsens, const MXVectorVector &aseed, MXVectorVector &asens)' at line 284 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.cpp:270: warning: no matching class member found for 
  void CasADi::FX::evalSX(const std::vector< CasADi::Matrix< SX > > &arg, std::vector< SXMatrix > &res, const std::vector< std::vector< SXMatrix > > &fseed, std::vector< std::vector< SXMatrix > > &fsens, const std::vector< std::vector< SXMatrix > > &aseed, std::vector< std::vector< SXMatrix > > &asens)
Possible candidates:
  std::vector< SXMatrix > CasADi::FX::evalSX(const std::vector< SXMatrix > &arg)
  void CasADi::FX::evalSX(const SXMatrixVector &arg, SXMatrixVector &res, const SXMatrixVectorVector &fseed, SXMatrixVectorVector &fsens, const SXMatrixVectorVector &aseed, SXMatrixVectorVector &asens)

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.cpp:277: warning: no uniquely matching class member found for 
  void CasADi::FX::evalMX(const std::vector< CasADi::MX > &arg, std::vector< MX > &res, const std::vector< std::vector< MX > > &fseed, std::vector< std::vector< MX > > &fsens, const std::vector< std::vector< MX > > &aseed, std::vector< std::vector< MX > > &asens)
Possible candidates:
  std::vector< MX > CasADi::FX::evalMX(const std::vector< MX > &arg)' at line 254 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp
  void CasADi::FX::evalMX(const MXVector &arg, MXVector &res, const MXVectorVector &fseed, MXVectorVector &fsens, const MXVectorVector &aseed, MXVectorVector &asens)' at line 284 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.cpp:284: warning: no matching class member found for 
  void CasADi::FX::eval(const std::vector< CasADi::Matrix< SX > > &arg, std::vector< SXMatrix > &res, const std::vector< std::vector< SXMatrix > > &fseed, std::vector< std::vector< SXMatrix > > &fsens, const std::vector< std::vector< SXMatrix > > &aseed, std::vector< std::vector< SXMatrix > > &asens)
Possible candidates:
  std::vector< SXMatrix > CasADi::FX::eval(const std::vector< SXMatrix > &arg)
  std::vector< MX > CasADi::FX::eval(const std::vector< MX > &arg)
  void CasADi::FX::eval(const SXMatrixVector &arg, std::vector< SXMatrix > &res, const SXMatrixVectorVector &fseed, SXMatrixVectorVector &fsens, const SXMatrixVectorVector &aseed, SXMatrixVectorVector &asens)
  void CasADi::FX::eval(const MXVector &arg, MXVector &res, const MXVectorVector &fseed, MXVectorVector &fsens, const MXVectorVector &aseed, MXVectorVector &asens)
  SXMatrix CasADi::FX::eval(const SXMatrix &arg)

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.cpp:291: warning: no matching class member found for 
  void CasADi::FX::eval(const std::vector< CasADi::MX > &arg, std::vector< MX > &res, const std::vector< std::vector< MX > > &fseed, std::vector< std::vector< MX > > &fsens, const std::vector< std::vector< MX > > &aseed, std::vector< std::vector< MX > > &asens)
Possible candidates:
  std::vector< SXMatrix > CasADi::FX::eval(const std::vector< SXMatrix > &arg)
  std::vector< MX > CasADi::FX::eval(const std::vector< MX > &arg)
  void CasADi::FX::eval(const SXMatrixVector &arg, std::vector< SXMatrix > &res, const SXMatrixVectorVector &fseed, SXMatrixVectorVector &fsens, const SXMatrixVectorVector &aseed, SXMatrixVectorVector &asens)
  void CasADi::FX::eval(const MXVector &arg, MXVector &res, const MXVectorVector &fseed, MXVectorVector &fsens, const MXVectorVector &aseed, MXVectorVector &asens)
  SXMatrix CasADi::FX::eval(const SXMatrix &arg)

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_internal.cpp:275: warning: no uniquely matching class member found for 
  void CasADi::FXInternal::log(const string &msg) const
Possible candidates:
  void CasADi::FXInternal::log(const std::string &msg) const ' at line 290 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_internal.hpp
  void CasADi::FXInternal::log(const std::string &fcn, const std::string &msg) const ' at line 293 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_internal.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_internal.cpp:281: warning: no uniquely matching class member found for 
  void CasADi::FXInternal::log(const string &fcn, const string &msg) const
Possible candidates:
  void CasADi::FXInternal::log(const std::string &msg) const ' at line 290 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_internal.hpp
  void CasADi::FXInternal::log(const std::string &fcn, const std::string &msg) const ' at line 293 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_internal.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/mx_function_internal.cpp:444: warning: no uniquely matching class member found for 
  void CasADi::MXFunctionInternal::print(ostream &stream, const AlgEl &el) const
Possible candidates:
  virtual void CasADi::MXFunctionInternal::print(std::ostream &stream) const ' at line 62 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/mx_function_internal.hpp
  void CasADi::MXFunctionInternal::print(std::ostream &stream, const AlgEl &el) const ' at line 142 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/mx_function_internal.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/mx_function_internal.cpp:486: warning: no uniquely matching class member found for 
  void CasADi::MXFunctionInternal::print(ostream &stream) const
Possible candidates:
  virtual void CasADi::MXFunctionInternal::print(std::ostream &stream) const ' at line 62 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/mx_function_internal.hpp
  void CasADi::MXFunctionInternal::print(std::ostream &stream, const AlgEl &el) const ' at line 142 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/mx_function_internal.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/simulator.cpp:32: warning: no matching class member found for 
  CasADi::Simulator::Simulator(const CasADi::Integrator &integrator, const CasADi::FX &output_fcn, const vector< double > &grid)
Possible candidates:
  CasADi::Simulator::Simulator()
  CasADi::Simulator::Simulator(const Integrator &integrator, const FX &output_fcn, const std::vector< double > &grid)
  CasADi::Simulator::Simulator(const Integrator &integrator, const FX &output_fcn, const Matrix< double > &grid)
  CasADi::Simulator::Simulator(const Integrator &integrator, const std::vector< double > &grid)
  CasADi::Simulator::Simulator(const Integrator &integrator, const Matrix< double > &grid)

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/simulator.cpp:42: warning: no matching class member found for 
  CasADi::Simulator::Simulator(const CasADi::Integrator &integrator, const vector< double > &grid)
Possible candidates:
  CasADi::Simulator::Simulator()
  CasADi::Simulator::Simulator(const Integrator &integrator, const FX &output_fcn, const std::vector< double > &grid)
  CasADi::Simulator::Simulator(const Integrator &integrator, const FX &output_fcn, const Matrix< double > &grid)
  CasADi::Simulator::Simulator(const Integrator &integrator, const std::vector< double > &grid)
  CasADi::Simulator::Simulator(const Integrator &integrator, const Matrix< double > &grid)

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sx_function.cpp:48: warning: no matching class member found for 
  CasADi::SXFunction::SXFunction(const vector< vector< CasADi::SX > > &arg, const vector< vector< SX > > &res)
Possible candidates:
  CasADi::SXFunction::SXFunction()
  CasADi::SXFunction::SXFunction(const MXFunction &f)
  CasADi::SXFunction::SXFunction(const FX &f)
  CasADi::SXFunction::SXFunction(const std::vector< SXMatrix > &arg, const std::vector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const std::vector< SXMatrix > &arg, const IOSchemeVector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const IOSchemeVector< SXMatrix > &arg, const std::vector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const IOSchemeVector< SXMatrix > &arg, const IOSchemeVector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const std::vector< std::vector< SX > > &arg, const std::vector< std::vector< SX > > &res)
  CasADi::SXFunction::SXFunction(const SXMatrix &arg, const SXMatrix &res)
  CasADi::SXFunction::SXFunction(const std::vector< std::vector< SX > > &arg, const SXMatrix &res)
  CasADi::SXFunction::SXFunction(const std::vector< SXMatrix > &arg, const SXMatrix &res)
  CasADi::SXFunction::SXFunction(const SXMatrix &arg, const std::vector< std::vector< SX > > &res)
  CasADi::SXFunction::SXFunction(const SXMatrix &arg, const std::vector< SXMatrix > &res)

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sx_function.cpp:53: warning: no matching class member found for 
  CasADi::SXFunction::SXFunction(const vector< CasADi::Matrix< SX > > &arg, const vector< SXMatrix > &res)
Possible candidates:
  CasADi::SXFunction::SXFunction()
  CasADi::SXFunction::SXFunction(const MXFunction &f)
  CasADi::SXFunction::SXFunction(const FX &f)
  CasADi::SXFunction::SXFunction(const std::vector< SXMatrix > &arg, const std::vector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const std::vector< SXMatrix > &arg, const IOSchemeVector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const IOSchemeVector< SXMatrix > &arg, const std::vector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const IOSchemeVector< SXMatrix > &arg, const IOSchemeVector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const std::vector< std::vector< SX > > &arg, const std::vector< std::vector< SX > > &res)
  CasADi::SXFunction::SXFunction(const SXMatrix &arg, const SXMatrix &res)
  CasADi::SXFunction::SXFunction(const std::vector< std::vector< SX > > &arg, const SXMatrix &res)
  CasADi::SXFunction::SXFunction(const std::vector< SXMatrix > &arg, const SXMatrix &res)
  CasADi::SXFunction::SXFunction(const SXMatrix &arg, const std::vector< std::vector< SX > > &res)
  CasADi::SXFunction::SXFunction(const SXMatrix &arg, const std::vector< SXMatrix > &res)

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sx_function.cpp:57: warning: no matching class member found for 
  CasADi::SXFunction::SXFunction(const vector< CasADi::Matrix< SX > > &arg, const IOSchemeVector< SXMatrix > &res)
Possible candidates:
  CasADi::SXFunction::SXFunction()
  CasADi::SXFunction::SXFunction(const MXFunction &f)
  CasADi::SXFunction::SXFunction(const FX &f)
  CasADi::SXFunction::SXFunction(const std::vector< SXMatrix > &arg, const std::vector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const std::vector< SXMatrix > &arg, const IOSchemeVector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const IOSchemeVector< SXMatrix > &arg, const std::vector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const IOSchemeVector< SXMatrix > &arg, const IOSchemeVector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const std::vector< std::vector< SX > > &arg, const std::vector< std::vector< SX > > &res)
  CasADi::SXFunction::SXFunction(const SXMatrix &arg, const SXMatrix &res)
  CasADi::SXFunction::SXFunction(const std::vector< std::vector< SX > > &arg, const SXMatrix &res)
  CasADi::SXFunction::SXFunction(const std::vector< SXMatrix > &arg, const SXMatrix &res)
  CasADi::SXFunction::SXFunction(const SXMatrix &arg, const std::vector< std::vector< SX > > &res)
  CasADi::SXFunction::SXFunction(const SXMatrix &arg, const std::vector< SXMatrix > &res)

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sx_function.cpp:62: warning: no matching class member found for 
  CasADi::SXFunction::SXFunction(const CasADi::IOSchemeVector< CasADi::Matrix< SX > > &arg, const vector< CasADi::Matrix< SX > > &res)
Possible candidates:
  CasADi::SXFunction::SXFunction()
  CasADi::SXFunction::SXFunction(const MXFunction &f)
  CasADi::SXFunction::SXFunction(const FX &f)
  CasADi::SXFunction::SXFunction(const std::vector< SXMatrix > &arg, const std::vector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const std::vector< SXMatrix > &arg, const IOSchemeVector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const IOSchemeVector< SXMatrix > &arg, const std::vector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const IOSchemeVector< SXMatrix > &arg, const IOSchemeVector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const std::vector< std::vector< SX > > &arg, const std::vector< std::vector< SX > > &res)
  CasADi::SXFunction::SXFunction(const SXMatrix &arg, const SXMatrix &res)
  CasADi::SXFunction::SXFunction(const std::vector< std::vector< SX > > &arg, const SXMatrix &res)
  CasADi::SXFunction::SXFunction(const std::vector< SXMatrix > &arg, const SXMatrix &res)
  CasADi::SXFunction::SXFunction(const SXMatrix &arg, const std::vector< std::vector< SX > > &res)
  CasADi::SXFunction::SXFunction(const SXMatrix &arg, const std::vector< SXMatrix > &res)

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sx_function.cpp:73: warning: no matching class member found for 
  CasADi::SXFunction::SXFunction(const vector< vector< CasADi::SX > > &arg, const SXMatrix &res)
Possible candidates:
  CasADi::SXFunction::SXFunction()
  CasADi::SXFunction::SXFunction(const MXFunction &f)
  CasADi::SXFunction::SXFunction(const FX &f)
  CasADi::SXFunction::SXFunction(const std::vector< SXMatrix > &arg, const std::vector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const std::vector< SXMatrix > &arg, const IOSchemeVector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const IOSchemeVector< SXMatrix > &arg, const std::vector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const IOSchemeVector< SXMatrix > &arg, const IOSchemeVector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const std::vector< std::vector< SX > > &arg, const std::vector< std::vector< SX > > &res)
  CasADi::SXFunction::SXFunction(const SXMatrix &arg, const SXMatrix &res)
  CasADi::SXFunction::SXFunction(const std::vector< std::vector< SX > > &arg, const SXMatrix &res)
  CasADi::SXFunction::SXFunction(const std::vector< SXMatrix > &arg, const SXMatrix &res)
  CasADi::SXFunction::SXFunction(const SXMatrix &arg, const std::vector< std::vector< SX > > &res)
  CasADi::SXFunction::SXFunction(const SXMatrix &arg, const std::vector< SXMatrix > &res)

/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/sx_function.cpp:78: warning: no matching class member found for 
  CasADi::SXFunction::SXFunction(const vector< CasADi::Matrix< SX > > &arg, const SXMatrix &res)
Possible candidates:
  CasADi::SXFunction::SXFunction()
  CasADi::SXFunction::SXFunction(const MXFunction &f)
  CasADi::SXFunction::SXFunction(const FX &f)
  CasADi::SXFunction::SXFunction(const std::vector< SXMatrix > &arg, const std::vector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const std::vector< SXMatrix > &arg, const IOSchemeVector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const IOSchemeVector< SXMatrix > &arg, const std::vector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const IOSchemeVector< SXMatrix > &arg, const IOSchemeVector< SXMatrix > &res)
  CasADi::SXFunction::SXFunction(const std::vector< std::vector< SX > > &arg, const std::vector< std::vector< SX > > &res)
  CasADi::SXFunction::SXFunction(const SXMatrix &arg, const SXMatrix &res)
  CasADi::SXFunction::SXFunction(const std::vector< std::vector< SX > > &arg, const SXMatrix &res)
  CasADi::SXFunction::SXFunction(const std::vector< SXMatrix > &arg, const SXMatrix &res)
  CasADi::SXFunction::SXFunction(const SXMatrix &arg, const std::vector< std::vector< SX > > &res)
  CasADi::SXFunction::SXFunction(const SXMatrix &arg, const std::vector< SXMatrix > &res)

/home/casadibot/slaves/linuxbot/full/source/symbolic/generic_type.cpp:208: warning: no matching class member found for 
  CasADi::GenericType::GenericType(const vector< int > &iv)
Possible candidates:
  CasADi::GenericType::GenericType()
  CasADi::GenericType::GenericType(bool b)
  CasADi::GenericType::GenericType(int i)
  CasADi::GenericType::GenericType(double d)
  CasADi::GenericType::GenericType(const std::string &s)
  CasADi::GenericType::GenericType(const std::vector< bool > &iv)
  CasADi::GenericType::GenericType(const std::vector< int > &iv)
  CasADi::GenericType::GenericType(const std::vector< double > &dv)
  CasADi::GenericType::GenericType(const std::vector< std::string > &sv)
  CasADi::GenericType::GenericType(const char s[])
  CasADi::GenericType::GenericType(const FX &f)
  CasADi::GenericType::GenericType(const SharedObject &obj)
  CasADi::GenericType::GenericType(void *ptr)
  CasADi::GenericType::GenericType(const Dictionary &dict)
  CasADi::GenericType::GenericType(NLPSolverCreator ptr)
  CasADi::GenericType::GenericType(linearSolverCreator ptr)
  CasADi::GenericType::GenericType(LPSolverCreator ptr)
  CasADi::GenericType::GenericType(integratorCreator ptr)
  CasADi::GenericType::GenericType(QPSolverCreator ptr)
  CasADi::GenericType::GenericType(StabilizedQPSolverCreator ptr)
  CasADi::GenericType::GenericType(SOCPSolverCreator ptr)
  CasADi::GenericType::GenericType(SDPSolverCreator ptr)
  CasADi::GenericType::GenericType(SDQPSolverCreator ptr)
  CasADi::GenericType::GenericType(QCQPSolverCreator ptr)
  CasADi::GenericType::GenericType(implicitFunctionCreator ptr)
  CasADi::GenericType::GenericType(const Callback &c)

/home/casadibot/slaves/linuxbot/full/source/symbolic/generic_type.cpp:212: warning: no matching class member found for 
  CasADi::GenericType::GenericType(const vector< bool > &b_vec)
Possible candidates:
  CasADi::GenericType::GenericType()
  CasADi::GenericType::GenericType(bool b)
  CasADi::GenericType::GenericType(int i)
  CasADi::GenericType::GenericType(double d)
  CasADi::GenericType::GenericType(const std::string &s)
  CasADi::GenericType::GenericType(const std::vector< bool > &iv)
  CasADi::GenericType::GenericType(const std::vector< int > &iv)
  CasADi::GenericType::GenericType(const std::vector< double > &dv)
  CasADi::GenericType::GenericType(const std::vector< std::string > &sv)
  CasADi::GenericType::GenericType(const char s[])
  CasADi::GenericType::GenericType(const FX &f)
  CasADi::GenericType::GenericType(const SharedObject &obj)
  CasADi::GenericType::GenericType(void *ptr)
  CasADi::GenericType::GenericType(const Dictionary &dict)
  CasADi::GenericType::GenericType(NLPSolverCreator ptr)
  CasADi::GenericType::GenericType(linearSolverCreator ptr)
  CasADi::GenericType::GenericType(LPSolverCreator ptr)
  CasADi::GenericType::GenericType(integratorCreator ptr)
  CasADi::GenericType::GenericType(QPSolverCreator ptr)
  CasADi::GenericType::GenericType(StabilizedQPSolverCreator ptr)
  CasADi::GenericType::GenericType(SOCPSolverCreator ptr)
  CasADi::GenericType::GenericType(SDPSolverCreator ptr)
  CasADi::GenericType::GenericType(SDQPSolverCreator ptr)
  CasADi::GenericType::GenericType(QCQPSolverCreator ptr)
  CasADi::GenericType::GenericType(implicitFunctionCreator ptr)
  CasADi::GenericType::GenericType(const Callback &c)

/home/casadibot/slaves/linuxbot/full/source/symbolic/generic_type.cpp:218: warning: no matching class member found for 
  CasADi::GenericType::GenericType(const vector< double > &dv)
Possible candidates:
  CasADi::GenericType::GenericType()
  CasADi::GenericType::GenericType(bool b)
  CasADi::GenericType::GenericType(int i)
  CasADi::GenericType::GenericType(double d)
  CasADi::GenericType::GenericType(const std::string &s)
  CasADi::GenericType::GenericType(const std::vector< bool > &iv)
  CasADi::GenericType::GenericType(const std::vector< int > &iv)
  CasADi::GenericType::GenericType(const std::vector< double > &dv)
  CasADi::GenericType::GenericType(const std::vector< std::string > &sv)
  CasADi::GenericType::GenericType(const char s[])
  CasADi::GenericType::GenericType(const FX &f)
  CasADi::GenericType::GenericType(const SharedObject &obj)
  CasADi::GenericType::GenericType(void *ptr)
  CasADi::GenericType::GenericType(const Dictionary &dict)
  CasADi::GenericType::GenericType(NLPSolverCreator ptr)
  CasADi::GenericType::GenericType(linearSolverCreator ptr)
  CasADi::GenericType::GenericType(LPSolverCreator ptr)
  CasADi::GenericType::GenericType(integratorCreator ptr)
  CasADi::GenericType::GenericType(QPSolverCreator ptr)
  CasADi::GenericType::GenericType(StabilizedQPSolverCreator ptr)
  CasADi::GenericType::GenericType(SOCPSolverCreator ptr)
  CasADi::GenericType::GenericType(SDPSolverCreator ptr)
  CasADi::GenericType::GenericType(SDQPSolverCreator ptr)
  CasADi::GenericType::GenericType(QCQPSolverCreator ptr)
  CasADi::GenericType::GenericType(implicitFunctionCreator ptr)
  CasADi::GenericType::GenericType(const Callback &c)

/home/casadibot/slaves/linuxbot/full/source/symbolic/generic_type.cpp:222: warning: no matching class member found for 
  CasADi::GenericType::GenericType(const vector< string > &sv)
Possible candidates:
  CasADi::GenericType::GenericType()
  CasADi::GenericType::GenericType(bool b)
  CasADi::GenericType::GenericType(int i)
  CasADi::GenericType::GenericType(double d)
  CasADi::GenericType::GenericType(const std::string &s)
  CasADi::GenericType::GenericType(const std::vector< bool > &iv)
  CasADi::GenericType::GenericType(const std::vector< int > &iv)
  CasADi::GenericType::GenericType(const std::vector< double > &dv)
  CasADi::GenericType::GenericType(const std::vector< std::string > &sv)
  CasADi::GenericType::GenericType(const char s[])
  CasADi::GenericType::GenericType(const FX &f)
  CasADi::GenericType::GenericType(const SharedObject &obj)
  CasADi::GenericType::GenericType(void *ptr)
  CasADi::GenericType::GenericType(const Dictionary &dict)
  CasADi::GenericType::GenericType(NLPSolverCreator ptr)
  CasADi::GenericType::GenericType(linearSolverCreator ptr)
  CasADi::GenericType::GenericType(LPSolverCreator ptr)
  CasADi::GenericType::GenericType(integratorCreator ptr)
  CasADi::GenericType::GenericType(QPSolverCreator ptr)
  CasADi::GenericType::GenericType(StabilizedQPSolverCreator ptr)
  CasADi::GenericType::GenericType(SOCPSolverCreator ptr)
  CasADi::GenericType::GenericType(SDPSolverCreator ptr)
  CasADi::GenericType::GenericType(SDQPSolverCreator ptr)
  CasADi::GenericType::GenericType(QCQPSolverCreator ptr)
  CasADi::GenericType::GenericType(implicitFunctionCreator ptr)
  CasADi::GenericType::GenericType(const Callback &c)

/home/casadibot/slaves/linuxbot/full/source/symbolic/generic_type.cpp:226: warning: no matching class member found for 
  CasADi::GenericType::GenericType(const string &s)
Possible candidates:
  CasADi::GenericType::GenericType()
  CasADi::GenericType::GenericType(bool b)
  CasADi::GenericType::GenericType(int i)
  CasADi::GenericType::GenericType(double d)
  CasADi::GenericType::GenericType(const std::string &s)
  CasADi::GenericType::GenericType(const std::vector< bool > &iv)
  CasADi::GenericType::GenericType(const std::vector< int > &iv)
  CasADi::GenericType::GenericType(const std::vector< double > &dv)
  CasADi::GenericType::GenericType(const std::vector< std::string > &sv)
  CasADi::GenericType::GenericType(const char s[])
  CasADi::GenericType::GenericType(const FX &f)
  CasADi::GenericType::GenericType(const SharedObject &obj)
  CasADi::GenericType::GenericType(void *ptr)
  CasADi::GenericType::GenericType(const Dictionary &dict)
  CasADi::GenericType::GenericType(NLPSolverCreator ptr)
  CasADi::GenericType::GenericType(linearSolverCreator ptr)
  CasADi::GenericType::GenericType(LPSolverCreator ptr)
  CasADi::GenericType::GenericType(integratorCreator ptr)
  CasADi::GenericType::GenericType(QPSolverCreator ptr)
  CasADi::GenericType::GenericType(StabilizedQPSolverCreator ptr)
  CasADi::GenericType::GenericType(SOCPSolverCreator ptr)
  CasADi::GenericType::GenericType(SDPSolverCreator ptr)
  CasADi::GenericType::GenericType(SDQPSolverCreator ptr)
  CasADi::GenericType::GenericType(QCQPSolverCreator ptr)
  CasADi::GenericType::GenericType(implicitFunctionCreator ptr)
  CasADi::GenericType::GenericType(const Callback &c)

/home/casadibot/slaves/linuxbot/full/source/symbolic/generic_type.cpp:480: warning: documented symbol `CasADi::GenericType::operator const GenericType::Dictionary &' was not declared or defined.
/home/casadibot/slaves/linuxbot/full/source/symbolic/generic_type.cpp:485: warning: documented symbol `CasADi::GenericType::operator GenericType::Dictionary &' was not declared or defined.
/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity.cpp:85: warning: no matching class member found for 
  CasADi::CRSSparsity::CRSSparsity(int nrow, int ncol, const vector< int > &col, const vector< int > &rowind)
Possible candidates:
  CasADi::CRSSparsity::CRSSparsity(int dummy=0)
  CasADi::CRSSparsity::CRSSparsity(int nrow, int ncol, bool dense=false)
  CasADi::CRSSparsity::CRSSparsity(int nrow, int ncol, const std::vector< int > &col, const std::vector< int > &rowind)

/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity.cpp:260: warning: no uniquely matching class member found for 
  vector< int > CasADi::CRSSparsity::getNZ(const vector< int > &ii, const vector< int > &jj) const
Possible candidates:
  int CasADi::CRSSparsity::getNZ(int i, int j)' at line 228 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity.hpp
  int CasADi::CRSSparsity::getNZ(int i, int j) const ' at line 232 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity.hpp
  std::vector< int > CasADi::CRSSparsity::getNZ(const std::vector< int > &ii, const std::vector< int > &jj) const ' at line 239 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity.cpp:320: warning: no uniquely matching class member found for 
  CRSSparsity CasADi::CRSSparsity::transpose(vector< int > &mapping, bool invert_mapping) const
Possible candidates:
  CRSSparsity CasADi::CRSSparsity::transpose(std::vector< int > &mapping, bool invert_mapping=false) const ' at line 279 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity.hpp
  CRSSparsity CasADi::CRSSparsity::transpose() const ' at line 282 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity.cpp:328: warning: no uniquely matching class member found for 
  CRSSparsity CasADi::CRSSparsity::patternCombine(const CasADi::CRSSparsity &y, bool f0x_is_zero, bool fx0_is_zero, vector< unsigned char > &mapping) const
Possible candidates:
  CRSSparsity CasADi::CRSSparsity::patternCombine(const CRSSparsity &y, bool f0x_is_zero, bool fx0_is_zero, std::vector< unsigned char > &mapping) const ' at line 292 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity.hpp
  CRSSparsity CasADi::CRSSparsity::patternCombine(const CRSSparsity &y, bool f0x_is_zero, bool fx0_is_zero) const ' at line 293 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity.cpp:336: warning: no matching class member found for 
  CRSSparsity CasADi::CRSSparsity::patternUnion(const CasADi::CRSSparsity &y, vector< unsigned char > &mapping) const
Possible candidates:
  CRSSparsity CasADi::CRSSparsity::patternUnion(const CRSSparsity &y, std::vector< unsigned char > &mapping) const 
  CRSSparsity CasADi::CRSSparsity::patternUnion(const CRSSparsity &y) const 

/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity.cpp:344: warning: no matching class member found for 
  CRSSparsity CasADi::CRSSparsity::patternIntersection(const CasADi::CRSSparsity &y, vector< unsigned char > &mapping) const
Possible candidates:
  CRSSparsity CasADi::CRSSparsity::patternIntersection(const CRSSparsity &y, std::vector< unsigned char > &mapping) const 
  CRSSparsity CasADi::CRSSparsity::patternIntersection(const CRSSparsity &y) const 

/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity.cpp:356: warning: no uniquely matching class member found for 
  CRSSparsity CasADi::CRSSparsity::patternProduct(const CasADi::CRSSparsity &y_trans, vector< vector< pair< int, int > > > &mapping) const
Possible candidates:
  CRSSparsity CasADi::CRSSparsity::patternProduct(const CRSSparsity &y_trans, std::vector< std::vector< std::pair< int, int > > > &mapping) const ' at line 314 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity.hpp
  CRSSparsity CasADi::CRSSparsity::patternProduct(const CRSSparsity &y_trans) const ' at line 315 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity_internal.cpp:120: warning: no uniquely matching class member found for 
  CRSSparsity CasADi::CRSSparsityInternal::transpose(vector< int > &mapping, bool invert_mapping) const
Possible candidates:
  CRSSparsity CasADi::CRSSparsityInternal::transpose() const ' at line 51 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity_internal.hpp
  CRSSparsity CasADi::CRSSparsityInternal::transpose(std::vector< int > &mapping, bool invert_mapping=false) const ' at line 54 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity_internal.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity_internal.cpp:1941: warning: no uniquely matching class member found for 
  CRSSparsity CasADi::CRSSparsityInternal::patternProduct(const CasADi::CRSSparsity &y_trans, vector< vector< pair< int, int > > > &mapping) const
Possible candidates:
  CRSSparsity CasADi::CRSSparsityInternal::patternProduct(const CRSSparsity &y_trans, std::vector< std::vector< std::pair< int, int > > > &mapping) const ' at line 181 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity_internal.hpp
  CRSSparsity CasADi::CRSSparsityInternal::patternProduct(const CRSSparsity &y_trans) const ' at line 182 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity_internal.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity_internal.cpp:2149: warning: no uniquely matching class member found for 
  vector< int > CasADi::CRSSparsityInternal::getNZ(const vector< int > &ii, const vector< int > &jj) const
Possible candidates:
  int CasADi::CRSSparsityInternal::getNZ(int i, int j) const ' at line 231 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity_internal.hpp
  std::vector< int > CasADi::CRSSparsityInternal::getNZ(const std::vector< int > &ii, const std::vector< int > &jj) const ' at line 234 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity_internal.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity_internal.cpp:2338: warning: no uniquely matching class member found for 
  CRSSparsity CasADi::CRSSparsityInternal::patternCombine(const CasADi::CRSSparsity &y, bool f0x_is_zero, bool fx0_is_zero, vector< unsigned char > &mapping) const
Possible candidates:
  CRSSparsity CasADi::CRSSparsityInternal::patternCombine(const CRSSparsity &y, bool f0x_is_zero, bool fx0_is_zero, std::vector< unsigned char > &mapping) const ' at line 187 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity_internal.hpp
  CRSSparsity CasADi::CRSSparsityInternal::patternCombine(const CRSSparsity &y, bool f0x_is_zero, bool fx0_is_zero) const ' at line 188 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity_internal.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.cpp:53: warning: no matching class member found for 
  CasADi::MX::MX(const vector< double > &x)
Possible candidates:
  CasADi::MX::MX()
  CasADi::MX::MX(const std::string &name, int n=1, int m=1)
  CasADi::MX::MX(const std::string &name, const std::pair< int, int > &nm)
  CasADi::MX::MX(const std::string &name, const CRSSparsity &sp)
  CasADi::MX::MX(const CRSSparsity &sp, const MX &val=0)
  CasADi::MX::MX(double x)
  CasADi::MX::MX(const MX &x)
  CasADi::MX::MX(const std::vector< double > &x)
  CasADi::MX::MX(const Matrix< double > &x)
  CasADi::MX::MX(int nrow, int ncol)
  CasADi::MX::MX(int nrow, int ncol, const MX &val)

/home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.cpp:57: warning: no matching class member found for 
  CasADi::MX::MX(const string &name, int n, int m)
Possible candidates:
  CasADi::MX::MX()
  CasADi::MX::MX(const std::string &name, int n=1, int m=1)
  CasADi::MX::MX(const std::string &name, const std::pair< int, int > &nm)
  CasADi::MX::MX(const std::string &name, const CRSSparsity &sp)
  CasADi::MX::MX(const CRSSparsity &sp, const MX &val=0)
  CasADi::MX::MX(double x)
  CasADi::MX::MX(const MX &x)
  CasADi::MX::MX(const std::vector< double > &x)
  CasADi::MX::MX(const Matrix< double > &x)
  CasADi::MX::MX(int nrow, int ncol)
  CasADi::MX::MX(int nrow, int ncol, const MX &val)

/home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.cpp:65: warning: no matching class member found for 
  CasADi::MX::MX(const string &name, const CRSSparsity &sp)
Possible candidates:
  CasADi::MX::MX()
  CasADi::MX::MX(const std::string &name, int n=1, int m=1)
  CasADi::MX::MX(const std::string &name, const std::pair< int, int > &nm)
  CasADi::MX::MX(const std::string &name, const CRSSparsity &sp)
  CasADi::MX::MX(const CRSSparsity &sp, const MX &val=0)
  CasADi::MX::MX(double x)
  CasADi::MX::MX(const MX &x)
  CasADi::MX::MX(const std::vector< double > &x)
  CasADi::MX::MX(const Matrix< double > &x)
  CasADi::MX::MX(int nrow, int ncol)
  CasADi::MX::MX(int nrow, int ncol, const MX &val)

/home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.cpp:120: warning: no uniquely matching class member found for 
  const MX CasADi::MX::sub(const vector< int > &ii, const vector< int > &jj) const
Possible candidates:
  const MX CasADi::MX::sub(int i, int j) const ' at line 355 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  const MX CasADi::MX::sub(int i, const std::vector< int > &j) const ' at line 356 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  const MX CasADi::MX::sub(const std::vector< int > &i, int j) const ' at line 357 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  const MX CasADi::MX::sub(const std::vector< int > &i, const std::vector< int > &j) const ' at line 358 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  const MX CasADi::MX::sub(const Matrix< int > &k, int dummy=0) const ' at line 359 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  const MX CasADi::MX::sub(const CRSSparsity &sp, int dummy=0) const ' at line 360 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  const MX CasADi::MX::sub(const std::vector< int > &i, const Matrix< int > &j) const ' at line 361 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  const MX CasADi::MX::sub(const Matrix< int > &k, const std::vector< int > &j) const ' at line 362 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  const MX CasADi::MX::sub(const Slice &i, int j) const ' at line 363 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  const MX CasADi::MX::sub(int i, const Slice &j) const ' at line 364 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  const MX CasADi::MX::sub(const Slice &i, const Slice &j) const ' at line 365 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  const MX CasADi::MX::sub(const Slice &i, const Matrix< int > &j) const ' at line 366 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  const MX CasADi::MX::sub(const Matrix< int > &i, const Slice &j) const ' at line 367 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  const MX CasADi::MX::sub(const Matrix< int > &i, const Matrix< int > &j) const ' at line 368 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.cpp:252: warning: no uniquely matching class member found for 
  void CasADi::MX::setSub(const CasADi::MX &m, const vector< int > &ii, const vector< int > &jj)
Possible candidates:
  void CasADi::MX::setSub(const MX &m, int i, int j)' at line 370 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  void CasADi::MX::setSub(const MX &m, int i, const std::vector< int > &j)' at line 371 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  void CasADi::MX::setSub(const MX &m, const std::vector< int > &i, int j)' at line 372 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  void CasADi::MX::setSub(const MX &m, const std::vector< int > &i, const std::vector< int > &j)' at line 373 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  void CasADi::MX::setSub(const MX &m, const Matrix< int > &k)' at line 374 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  void CasADi::MX::setSub(const MX &m, const std::vector< int > &i, const Matrix< int > &k)' at line 375 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  void CasADi::MX::setSub(const MX &m, const Matrix< int > &k, const std::vector< int > &j)' at line 376 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  void CasADi::MX::setSub(const MX &m, const Slice &i, const Slice &j)' at line 377 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  void CasADi::MX::setSub(const MX &m, const Matrix< int > &i, const Matrix< int > &j)' at line 380 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  void CasADi::MX::setSub(const MX &m, const CRSSparsity &sp, int dummy)' at line 381 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.cpp:404: warning: no uniquely matching class member found for 
  MX CasADi::MX::getNZ(const vector< int > &k) const
Possible candidates:
  MX CasADi::MX::getNZ(int k) const ' at line 383 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  MX CasADi::MX::getNZ(const std::vector< int > &k) const ' at line 384 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  MX CasADi::MX::getNZ(const Slice &k) const ' at line 385 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  MX CasADi::MX::getNZ(const Matrix< int > &k) const ' at line 386 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.cpp:427: warning: no uniquely matching class member found for 
  void CasADi::MX::setNZ(const vector< int > &k, const MX &el)
Possible candidates:
  void CasADi::MX::setNZ(int k, const MX &el)' at line 387 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  void CasADi::MX::setNZ(const std::vector< int > &k, const MX &el)' at line 388 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  void CasADi::MX::setNZ(const Slice &k, const MX &m)' at line 389 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp
  void CasADi::MX::setNZ(const Matrix< int > &k, const MX &m)' at line 390 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/options_functionality.cpp:117: warning: no uniquely matching class member found for 
  void CasADi::OptionsFunctionalityNode::setOption(const string &name, const GenericType &op)
Possible candidates:
  void CasADi::OptionsFunctionalityNode::setOption(const std::string &str, const GenericType &val)' at line 158 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/options_functionality.hpp
  void CasADi::OptionsFunctionalityNode::setOption(const Dictionary &dict, bool skipUnknown=false)' at line 165 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/options_functionality.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/options_functionality.cpp:229: warning: no matching class member found for 
  void CasADi::OptionsFunctionalityNode::addOption(const string &name, const opt_type &type, const GenericType &def_val, const string &desc, const std::string &allowed_vals, bool inherit)
Possible candidates:
  void CasADi::OptionsFunctionalityNode::addOption(const std::string &str, const opt_type &type, const GenericType &def_val=GenericType(), const std::string &desc="n/a", const std::vector< GenericType > &allowed_vals=std::vector< GenericType >(), bool inherit=false, std::vector< int > enum_values=std::vector< int >(), std::vector< std::string > enum_descr=std::vector< std::string >())
  void CasADi::OptionsFunctionalityNode::addOption(const std::string &str, const opt_type &type, const GenericType &def_val, const std::string &desc, const std::string &allowed_vals, bool inherit=false)

/home/casadibot/slaves/linuxbot/full/source/symbolic/options_functionality.cpp:263: warning: no matching class member found for 
  void CasADi::OptionsFunctionalityNode::addOption(const string &name, const opt_type &type, const GenericType &def_val, const string &desc, const std::vector< GenericType > &allowed_vals, bool inherit, std::vector< int > enum_values, std::vector< std::string > enum_descr)
Possible candidates:
  void CasADi::OptionsFunctionalityNode::addOption(const std::string &str, const opt_type &type, const GenericType &def_val=GenericType(), const std::string &desc="n/a", const std::vector< GenericType > &allowed_vals=std::vector< GenericType >(), bool inherit=false, std::vector< int > enum_values=std::vector< int >(), std::vector< std::string > enum_descr=std::vector< std::string >())
  void CasADi::OptionsFunctionalityNode::addOption(const std::string &str, const opt_type &type, const GenericType &def_val, const std::string &desc, const std::string &allowed_vals, bool inherit=false)

/home/casadibot/slaves/linuxbot/full/source/symbolic/options_functionality.cpp:400: warning: no uniquely matching class member found for 
  void CasADi::OptionsFunctionality::setOption(const string &str, const GenericType &op)
Possible candidates:
  void CasADi::OptionsFunctionality::setOption(const std::string &str, const GenericType &val)' at line 73 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/options_functionality.hpp
  void CasADi::OptionsFunctionality::setOption(const Dictionary &dict, bool skipUnknown=false)' at line 81 of file /home/casadibot/slaves/linuxbot/full/source/symbolic/options_functionality.hpp

/home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx.cpp:783: warning: no matching class member found for 
  SX std::numeric_limits::infinity()

/home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx.cpp:787: warning: no matching class member found for 
  SX std::numeric_limits::quiet_NaN()

/home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx.cpp:791: warning: no uniquely matching class member found for 
  SX std::numeric_limits::min()

/home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx.cpp:795: warning: no uniquely matching class member found for 
  SX std::numeric_limits::max()

/home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx.cpp:799: warning: no matching class member found for 
  SX std::numeric_limits::epsilon()

/home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx.cpp:803: warning: no matching class member found for 
  SX std::numeric_limits::round_error()

/home/casadibot/slaves/linuxbot/full/source/optimal_control/variable.cpp:32: warning: no matching class member found for 
  CasADi::Variable::Variable(const string &name, bool create_expression)
Possible candidates:
  CasADi::Variable::Variable()
  CasADi::Variable::Variable(const std::string &name, bool create_expression=true)

/home/casadibot/slaves/linuxbot/full/source/optimal_control/xml_node.cpp:56: warning: no uniquely matching class member found for 
  XMLNode & CasADi::XMLNode::operator[](const string &childname)
Possible candidates:
  const XMLNode & CasADi::XMLNode::operator[](int i) const ' at line 67 of file /home/casadibot/slaves/linuxbot/full/source/optimal_control/xml_node.hpp
  XMLNode & CasADi::XMLNode::operator[](int i)' at line 70 of file /home/casadibot/slaves/linuxbot/full/source/optimal_control/xml_node.hpp
  const XMLNode & CasADi::XMLNode::operator[](const std::string &childname) const ' at line 73 of file /home/casadibot/slaves/linuxbot/full/source/optimal_control/xml_node.hpp
  XMLNode & CasADi::XMLNode::operator[](const std::string &childname)' at line 76 of file /home/casadibot/slaves/linuxbot/full/source/optimal_control/xml_node.hpp

/home/casadibot/slaves/linuxbot/full/source/optimal_control/xml_node.cpp:69: warning: no uniquely matching class member found for 
  const XMLNode & CasADi::XMLNode::operator[](const string &childname) const
Possible candidates:
  const XMLNode & CasADi::XMLNode::operator[](int i) const ' at line 67 of file /home/casadibot/slaves/linuxbot/full/source/optimal_control/xml_node.hpp
  XMLNode & CasADi::XMLNode::operator[](int i)' at line 70 of file /home/casadibot/slaves/linuxbot/full/source/optimal_control/xml_node.hpp
  const XMLNode & CasADi::XMLNode::operator[](const std::string &childname) const ' at line 73 of file /home/casadibot/slaves/linuxbot/full/source/optimal_control/xml_node.hpp
  XMLNode & CasADi::XMLNode::operator[](const std::string &childname)' at line 76 of file /home/casadibot/slaves/linuxbot/full/source/optimal_control/xml_node.hpp

le /home/casadibot/slaves/linuxbot/full/source/documentation/examples/SX/SXFunction_constr_py.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/examples/SX/symbolicsubstitution.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/examples/SX/symbolicsubstitution.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/a0_schemes.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/b0_options.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/b0_options.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/c0_monitors.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/c0_monitors.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/d0_stats.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/d0_stats.hpp...
Preprocessing /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/e0_diagram.hpp...
Parsing file /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/e0_diagram.hpp...
Building group list...
Building directory list...
Building namespace list...
Building file list...
Building class list...
Associating documentation with classes...
Computing nesting relations for classes...
Building example list...
Searching for enumerations...
Searching for documented typedefs...
Searching for members imported via using declarations...
Searching for included using directives...
Searching for documented variables...
Building interface member list...
Building member list...
Searching for friends...
Searching for documented defines...
Computing class inheritance relations...
Computing class usage relations...
Flushing cached template relations that have become invalid...
Creating members for template instances...
Computing class relations...
Add enum values to enums...
Searching for member function documentation...
Building page list...
Search for main page...
Computing page relations...
Determining the scope of groups...
Sorting lists...
Freeing entry tree
Determining which enums are documented
Computing member relations...
Building full member lists recursively...
Adding members to member groups.
Distributing member group documentation.
Computing member references...
Inheriting documentation...
Generating disk names...
Adding source references...
Adding xrefitems...
Sorting member lists...
Computing dependencies between directories...
Generating citations page...
Counting data structures...
Resolving user defined references...
Finding anchors and sections in the documentation...
Transferring function references...
Combining using relations...
Adding members to index pages...
Generating style sheet...
Generating search indices...
Generating example documentation...
Generating docs for example algebra/LinearSolver.py...
Generating docs for example FX/customfunction.py...
Generating docs for example FX/customfunction_c.cc...
Generating docs for example FX/expand.py...
Generating docs for example FX/parallelizer.py...
Generating docs for example integrators/controlsimulator.py...
Generating docs for example integrators/idas.py...
Generating docs for example integrators/simulator.py...
Generating docs for example integrators/tolerance.py...
Generating docs for example matrix/coloring.py...
Generating docs for example matrix/dulmageMendelsohn.py...
Generating docs for example matrix/stronglyConnectedComponents.py...
Generating docs for example misc/all.cc...
Generating docs for example misc/assertion.py...
Generating docs for example misc/dotdraw.py...
Generating docs for example misc/limitPrinting.py...
Generating docs for example misc/limitPrinting_c.cc...
Generating docs for example misc/printme.py...
Generating docs for example misc/range.cc...
Generating docs for example MX/createParent.py...
Generating docs for example MX/matrix_expand.py...
Generating docs for example MX/veccat.py...
Generating docs for example solvers/callback.py...
Generating docs for example solvers/exacthessian.py...
Generating docs for example solvers/ipopt.py...
Generating docs for example solvers/KinsolSolver.py...
Generating docs for example solvers/NewtonImplicitSolver.py...
Generating docs for example solvers/NLPImplicitSolver.py...
Generating docs for example SX/countNodes.py...
Generating docs for example SX/generateCode.py...
Generating docs for example SX/jacSparsity.py...
Generating docs for example SX/ssym.py...
Generating docs for example SX/SXaddition.cc...
Generating docs for example SX/SXFunction_constr_oct.m...
Generating docs for example SX/SXFunction_constr_py.py...
Generating docs for example SX/symbolicsubstitution.py...
Generating file sources...
Parsing code for file 01.dox...
Parsing code for file 02.dox...
Parsing code for file 03.dox...
Parsing code for file 04.dox...
Parsing code for file 05.dox...
Parsing code for file 06.dox...
Generating code for file a0_schemes.hpp...
Generating code for file acado_ocp_internal.cpp...
Generating code for file acado_ocp_internal.hpp...
Generating code for file all.hpp...
Generating code for file assertion.cpp...
Generating code for file assertion.hpp...
Generating code for file assertion.hpp...
Generating code for file autogenerated.cpp...
Generating code for file b0_options.hpp...
Generating code for file binary_mx.hpp...
Generating code for file binary_mx_impl.hpp...
Generating code for file binary_sx.hpp...
Generating code for file c0_monitors.hpp...
Generating code for file call_fx.cpp...
Generating code for file call_fx.hpp...
Generating code for file callback.hpp...
Generating code for file casadi.hpp...
Generating code for file casadi_calculus.hpp...
Generating code for file casadi_exception.hpp...
Generating code for file casadi_limits.hpp...
Generating code for file casadi_math.hpp...
Generating code for file casadi_meta.cpp...
Generating code for file casadi_meta.hpp...
Generating code for file casadi_options.cpp...
Generating code for file casadi_options.hpp...
Generating code for file casadi_types.hpp...
Generating code for file code_generator.cpp...
Generating code for file code_generator.hpp...
Generating code for file coloring.hpp...
Generating code for file constant_mx.cpp...
Generating code for file constant_mx.hpp...
Generating code for file constant_sx.hpp...
Generating code for file control_simulator.cpp...
Generating code for file control_simulator.hpp...
Generating code for file control_simulator_internal.cpp...
Generating code for file control_simulator_internal.hpp...
Generating code for file controlsimulator.hpp...
Generating code for file countNodes.hpp...
Generating code for file cplex_internal.cpp...
Generating code for file cplex_internal.hpp...
Generating code for file cplex_solver.cpp...
Generating code for file cplex_solver.hpp...
Generating code for file createParent.hpp...
Generating code for file crs_sparsity.cpp...
Generating code for file crs_sparsity.hpp...
Generating code for file crs_sparsity_internal.cpp...
Generating code for file crs_sparsity_internal.hpp...
Generating code for file csparse.cpp...
Generating code for file csparse.hpp...
Generating code for file csparse_cholesky.cpp...
Generating code for file csparse_cholesky.hpp...
Generating code for file csparse_cholesky_internal.cpp...
Generating code for file csparse_cholesky_internal.hpp...
Generating code for file csparse_internal.cpp...
Generating code for file csparse_internal.hpp...
Generating code for file ctemplate.cpp...
Generating code for file custom_function.cpp...
Generating code for file custom_function.hpp...
Generating code for file custom_function_internal.cpp...
Generating code for file custom_function_internal.hpp...
Generating code for file customfunction.hpp...
Generating code for file customfunction_c.hpp...
Generating code for file cvodes_integrator.cpp...
Generating code for file cvodes_integrator.hpp...
Generating code for file cvodes_internal.cpp...
Generating code for file cvodes_internal.hpp...
Generating code for file d0_stats.hpp...
Generating code for file determinant.cpp...
Generating code for file determinant.hpp...
Generating code for file direct_collocation.cpp...
Generating code for file direct_collocation.hpp...
Generating code for file direct_collocation_internal.cpp...
Generating code for file direct_collocation_internal.hpp...
Generating code for file direct_multiple_shooting.cpp...
Generating code for file direct_multiple_shooting.hpp...
Generating code for file direct_multiple_shooting_internal.cpp...
Generating code for file direct_multiple_shooting_internal.hpp...
Generating code for file direct_single_shooting.cpp...
Generating code for file direct_single_shooting.hpp...
Generating code for file direct_single_shooting_internal.cpp...
Generating code for file direct_single_shooting_internal.hpp...
Generating code for file dotdraw.hpp...
Generating code for file dple_internal.cpp...
Generating code for file dple_internal.hpp...
Generating code for file dple_solver.cpp...
Generating code for file dple_solver.hpp...
Generating code for file dsdp_internal.cpp...
Generating code for file dsdp_internal.hpp...
Generating code for file dsdp_solver.cpp...
Generating code for file dsdp_solver.hpp...
Generating code for file dulmageMendelsohn.hpp...
Generating code for file e0_diagram.hpp...
Generating code for file exacthessian.hpp...
Generating code for file expand.hpp...
Generating code for file expression_tools.hpp...
Generating code for file external_function.cpp...
Generating code for file external_function.hpp...
Generating code for file external_function_internal.cpp...
Generating code for file external_function_internal.hpp...
Generating code for file fixed_step_integrator.cpp...
Generating code for file fixed_step_integrator.hpp...
Generating code for file fixed_step_integrator_internal.cpp...
Generating code for file fixed_step_integrator_internal.hpp...
Generating code for file functor.cpp...
Generating code for file functor.hpp...
Generating code for file functor_internal.cpp...
Generating code for file functor_internal.hpp...
Generating code for file fx.cpp...
Generating code for file fx.hpp...
Generating code for file fx_internal.cpp...
Generating code for file fx_internal.hpp...
Generating code for file fx_tools.cpp...
Generating code for file fx_tools.hpp...
Generating code for file generateCode.hpp...
Generating code for file generic_expression.hpp...
Generating code for file generic_expression_tools.hpp...
Generating code for file generic_integrator.cpp...
Generating code for file generic_integrator.hpp...
Generating code for file generic_integrator_internal.cpp...
Generating code for file generic_integrator_internal.hpp...
Generating code for file generic_matrix.hpp...
Generating code for file generic_matrix_tools.hpp...
Generating code for file generic_type.cpp...
Generating code for file generic_type.hpp...
Generating code for file generic_type_internal.hpp...
Generating code for file getnonzeros.cpp...
Generating code for file getnonzeros.hpp...
Generating code for file idas.hpp...
Generating code for file idas_integrator.cpp...
Generating code for file idas_integrator.hpp...
Generating code for file idas_internal.cpp...
Generating code for file idas_internal.hpp...
Generating code for file implicit_fixed_step_integrator.cpp...
Generating code for file implicit_fixed_step_integrator.hpp...
Generating code for file implicit_fixed_step_integrator_internal.cpp...
Generating code for file implicit_fixed_step_integrator_internal.hpp...
Generating code for file implicit_function.cpp...
Generating code for file implicit_function.hpp...
Generating code for file implicit_function_internal.cpp...
Generating code for file implicit_function_internal.hpp...
Generating code for file inner_prod.cpp...
Generating code for file inner_prod.hpp...
Generating code for file integration_tools.cpp...
Generating code for file integration_tools.hpp...
Generating code for file integrator.cpp...
Generating code for file integrator.hpp...
Generati/home/casadibot/slaves/linuxbot/full/source/interfaces/knitro/knitro_solver.hpp:74: warning: Found unknown command `\Joris'
ng code for file integrator_internal.cpp...
Generating code for file integrator_internal.hpp...
Generating code for file inverse.cpp...
Generating code for file inverse.hpp...
Generating code for file io_interface.hpp...
Generating code for file io_scheme.cpp...
Generating code for file io_scheme.hpp...
Generating code for file io_scheme_internal.cpp...
Generating code for file io_scheme_internal.hpp...
Generating code for file io_scheme_vector.hpp...
Generating code for file ipopt.hpp...
Generating code for file ipopt_internal.cpp...
Generating code for file ipopt_internal.hpp...
Generating code for file ipopt_nlp.cpp...
Generating code for file ipopt_nlp.hpp...
Generating code for file ipopt_solver.cpp...
Generating code for file ipopt_solver.hpp...
Generating code for file irk_integrator.cpp...
Generating code for file irk_integrator.hpp...
Generating code for file irk_integrator_internal.cpp...
Generating code for file irk_integrator_internal.hpp...
Generating code for file jacSparsity.hpp...
Generating code for file kinsol_internal.cpp...
Generating code for file kinsol_internal.hpp...
Generating code for file kinsol_solver.cpp...
Generating code for file kinsol_solver.hpp...
Generating code for file KinsolSolver.hpp...
Generating code for file knitro_internal.cpp...
Generating code for file knitro_internal.hpp...
Generating code for file knitro_solver.cpp...
Generating code for file knitro_solver.hpp...
Generating code for file lapack_lu_dense.cpp...
Generating code for file lapack_lu_dense.hpp...
Generating code for file lapack_qr_dense.cpp...
Generating code for file lapack_qr_dense.hpp...
Generating code for file limitPrinting.hpp...
Generating code for file limitPrinting_c.hpp...
Generating code for file linear_solver.cpp...
Generating code for file linear_solver.hpp...
Generating code for file linear_solver_internal.cpp...
Generating code for file linear_solver_internal.hpp...
Generating code for file LinearSolver.hpp...
Generating code for file lp_internal.cpp...
Generating code for file lp_internal.hpp...
Generating code for file lp_solver.cpp...
Generating code for file lp_solver.hpp...
Parsing code for file main.dox...
Generating code for file matrix.hpp...
Generating code for file matrix_expand.hpp...
Generating code for file matrix_impl.hpp...
Generating code for file matrix_tools.cpp...
Generating code for file matrix_tools.hpp...
Generating code for file multiple_output.cpp...
Generating code for file multiple_output.hpp...
Generating code for file multiplication.hpp...
Generating code for file multiplication_impl.hpp...
Generating code for file mx.cpp...
Generating code for file mx.hpp...
Generating code for file mx_function.cpp...
Generating code for file mx_function.hpp...
Generating code for file mx_function_internal.cpp...
Generating code for file mx_function_internal.hpp...
Generating code for file mx_node.cpp...
Generating code for file mx_node.hpp...
Generating code for file mx_tools.cpp...
Generating code for file mx_tools.hpp...
Generating code for file newton_implicit_internal.cpp...
Generating code for file newton_implicit_internal.hpp...
Generating code for file newton_implicit_solver.cpp...
Generating code for file newton_implicit_solver.hpp...
Generating code for file NewtonImplicitSolver.hpp...
Generating code for file nlp_implicit_internal.cpp...
Generating code for file nlp_implicit_internal.hpp...
Generating code for file nlp_implicit_solver.cpp...
Generating code for file nlp_implicit_solver.hpp...
Generating code for file nlp_qp_internal.cpp...
Generating code for file nlp_qp_internal.hpp...
Generating code for file nlp_qp_solver.cpp...
Generating code for file nlp_qp_solver.hpp...
Generating code for file nlp_solver.cpp...
Generating code for file nlp_solver.hpp...
Generating code for file nlp_solver_internal.cpp...
Generating code for file nlp_solver_internal.hpp...
Generating code for file NLPImplicitSolver.hpp...
Generating code for file nonzeros.hpp...
Generating code for file norm.cpp...
Generating code for file norm.hpp...
Generating code for file ocp_solver.cpp...
Generating code for file ocp_solver.hpp...
Generating code for file ocp_solver_internal.cpp...
Generating code for file ocp_solver_internal.hpp...
Generating code for file ocp_tools.cpp...
Generating code for file ocp_tools.hpp...
Generating code for file old_collocation_integrator.cpp...
Generating code for file old_collocation_integrator.hpp...
Generating code for file old_collocation_integrator_internal.cpp...
Generating code for file old_collocation_integrator_internal.hpp...
Generating code for file ooqp_internal.cpp...
Generating code for file ooqp_internal.hpp...
Generating code for file ooqp_solver.cpp...
Generating code for file ooqp_solver.hpp...
Generating code for file options_functionality.cpp...
Generating code for file options_functionality.hpp...
Generating code for file parallelizer.cpp...
Generating code for file parallelizer.hpp...
Generating code for file parallelizer.hpp...
Generating code for file parallelizer_internal.cpp...
Generating code for file parallelizer_internal.hpp...
Generating code for file polynomial.cpp...
Generating code for file polynomial.hpp...
Generating code for file printable_object.cpp...
Generating code for file printable_object.hpp...
Generating code for file printme.hpp...
Generating code for file profiling.cpp...
Generating code for file profiling.hpp...
Generating code for file psd_indef_dple_internal.cpp...
Generating code for file psd_indef_dple_internal.hpp...
Generating code for file psd_indef_dple_solver.cpp...
Generating code for file psd_indef_dple_solver.hpp...
Generating code for file qcqp_qp_internal.cpp...
Generating code for file qcqp_qp_internal.hpp...
Generating code for file qcqp_qp_solver.cpp...
Generating code for file qcqp_qp_solver.hpp...
Generating code for file qcqp_solver.cpp...
Generating code for file qcqp_solver.hpp...
Generating code for file qcqp_solver_internal.cpp...
Generating code for file qcqp_solver_internal.hpp...
Generating code for file qp_lp_internal.cpp...
Generating code for file qp_lp_internal.hpp...
Generating code for file qp_lp_solver.cpp...
Generating code for file qp_lp_solver.hpp...
Generating code for file qp_solver.cpp...
Generating code for file qp_solver.hpp...
Generating code for file qp_solver_internal.cpp...
Generating code for file qp_solver_internal.hpp...
Generating code for file qp_stabilizer.cpp...
Generating code for file qp_stabilizer.hpp...
Generating code for file qp_stabilizer_internal.cpp...
Generating code for file qp_stabilizer_internal.hpp...
Generating code for file qpoases_internal.cpp...
Generating code for file qpoases_internal.hpp...
Generating code for file qpoases_solver.cpp...
Generating code for file qpoases_solver.hpp...
Generating code for file range.hpp...
Generating code for file reshape.cpp...
Generating code for file reshape.hpp...
Generating code for file rk_integrator.cpp...
Generating code for file rk_integrator.hpp...
Generating code for file rk_integrator_internal.cpp...
Generating code for file rk_integrator_internal.hpp...
Generating code for file runtime.hpp...
Generating code for file schemes_helpers.hpp...
Generating code for file schemes_metadata.cpp...
Generating code for file schemes_metadata.hpp...
Generating code for file scpgen.cpp...
Generating code for file scpgen.hpp...
Generating code for file scpgen_internal.cpp...
Generating code for file scpgen_internal.hpp...
Generating code for file sdp_sdqp_internal.cpp...
Generating code for file sdp_sdqp_internal.hpp...
Generating code for file sdp_sdqp_solver.cpp...
Generating code for file sdp_sdqp_solver.hpp...
Generating code for file sdp_socp_internal.cpp...
Generating code for file sdp_socp_internal.hpp...
Generating code for file sdp_socp_solver.cpp...
Generating code for file sdp_socp_solver.hpp...
Generating code for file sdp_solver.cpp...
Generating code for file sdp_solver.hpp...
Generating code for file sdp_solver_internal.cpp...
Generating code for file sdp_solver_internal.hpp...
Generating code for file sdqp_solver.cpp...
Generating code for file sdqp_solver.hpp...
Generating code for file sdqp_solver_internal.cpp...
Generating code for file sdqp_solver_internal.hpp...
Generating code for file set_sparse.cpp...
Generating code for file set_sparse.hpp...
Generating code for file setnonzeros.hpp...
Generating code for file setnonzeros_impl.hpp...
Generating code for file shared_object.cpp...
Generating code for file shared_object.hpp...
Generating code for file simple_indef_dple_internal.cpp...
Generating code for file simple_indef_dple_internal.hpp...
Generating code for file simple_indef_dple_solver.cpp...
Generating code for file simple_indef_dple_solver.hpp...
Generating code for file simulator.cpp...
Generating code for file simulator.hpp...
Generating code for file simulator.hpp...
Generating code for file simulator_internal.cpp...
Generating code for file simulator_internal.hpp...
Generating code for file slice.cpp...
Generating code for file slice.hpp...
Generating code for file slicot_tools.cpp...
Generating code for file slicot_tools.hpp...
Generating code for file snopt_internal.cpp...
Generating code for file snopt_internal.hpp...
Generating code for file snopt_solver.cpp...
Generating code for file snopt_solver.hpp...
Generating code for file socp_qcqp_internal.cpp...
Generating code for file socp_qcqp_internal.hpp...
Generating code for file socp_qcqp_solver.cpp...
Generating code for file socp_qcqp_solver.hpp...
Generating code for file socp_solver.cpp...
Generating code for file socp_solver.hpp...
Generating code for file socp_solver_internal.cpp...
Generating code for file socp_solver_internal.hpp...
Generating code for file solve.hpp...
Generating code for file solve_impl.hpp...
Generating code for file sparsity_tools.cpp...
Generating code for file sparsity_tools.hpp...
Generating code for file sqic_internal.cpp...
Generating code for file sqic_internal.hpp...
Generating code for file sqic_solver.cpp...
Generating code for file sqic_solver.hpp...
Generating code for file sqp_internal.cpp...
Generating code for file sqp_internal.hpp...
Generating code for file sqp_method.cpp...
Generating code for file sqp_method.hpp...
Generating code for file ssym.hpp...
Generating code for file stabilized_qp_solver.cpp...
Generating code for file stabilized_qp_solver.hpp...
Generating code for file stabilized_qp_solver_internal.cpp...
Generating code for file stabilized_qp_solver_internal.hpp...
Generating code for file stabilized_sqic_internal.cpp...
Generating code for file stabilized_sqic_internal.hpp...
Generating code for file stabilized_sqic_solver.cpp...
Generating code for file stabilized_sqic_solver.hpp...
Generating code for file stabilized_sqp_internal.cpp...
Generating code for file stabilized_sqp_internal.hpp...
Generating code for file stabilized_sqp_method.cpp...
Generating code for file stabilized_sqp_method.hpp...
Generating code for file stl_vector_tools.cpp...
Generating code for file stl_vector_tools.hpp...
Generating code for file stronglyConnectedComponents.hpp...
Generating code for file subassign.cpp...
Generating code for file subassign.hpp...
Generating code for file submatrix.hpp...
Generating code for file subref.cpp...
Generating code for file subref.hpp...
Generating code for file sundials_integrator.cpp...
Generating code for file sundials_integrator.hpp...
Generating code for file sundials_internal.cpp...
Generating code for file sundials_internal.hpp...
Generating code for file sx.cpp...
Generating code for file sx.hpp...
Generating code for file sx_function.cpp...
Generating code for file sx_function.hpp...
Generating code for file sx_function_internal.cpp...
Generating code for file sx_function_internal.hpp...
Generating code for file sx_node.cpp...
Generating code for file sx_node.hpp...
Generating code for file sx_tools.cpp...
Generating code for file sx_tools.hpp...
Generating code for file SXaddition.hpp...
Generating code for file SXFunction_constr_oct.hpp...
Generating code for file SXFunction_constr_py.hpp...
Generating code for file symbolic_mx.cpp...
Generating code for file symbolic_mx.hpp...
Generating code for file symbolic_nlp.cpp...
Generating code for file symbolic_nlp.hpp...
Generating cod/home/casadibot/slaves/linuxbot/full/source/integration/integration_tools.hpp:48: warning: Found unknown command `\collPoint'
/home/casadibot/slaves/linuxbot/full/source/integration/integration_tools.hpp:48: warning: Found unknown command `\collPoint'
/home/casadibot/slaves/linuxbot/full/source/integration/integration_tools.hpp:35: warning: The following parameters of CasADi::collocationPoints(int order, const std::string &scheme="radau") are not documented:
  parameter 'order'
/home/casadibot/slaves/linuxbot/full/source/integration/integration_tools.hpp:35: warning: The following parameters of CasADi::collocationPointsL(int order, const std::string &scheme) are not documented:
  parameter 'order'
/home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx_tools.hpp:61: warning: The following parameters of CasADi::horzsplit(const MX &x, const std::vector< int > &output_offset) are not documented:
  parameter 'x'
/home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx_tools.hpp:69: warning: The following parameters of CasADi::horzsplit(const MX &x, int incr=1) are not documented:
  parameter 'x'
/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/matrix_tools.hpp:200: warning: argument 'output_offset' of command @param is not found in the argument list of CasADi::horzsplit(const Matrix< T > &v, const std::vector< int > &offset)
/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/matrix_tools.hpp:200: warning: The following parameters of CasADi::horzsplit(const Matrix< T > &v, const std::vector< int > &offset) are not documented:
  parameter 'v'
  parameter 'offset'
/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/matrix_tools.hpp:209: warning: The following parameters of CasADi::horzsplit(const Matrix< T > &v, int incr=1) are not documented:
  parameter 'v'
/home/casadibot/slaves/linuxbot/full/source/integration/integration_tools.hpp:100: warning: The following parameters of CasADi::implicitRK(FX &f, implicitFunctionCreator impl, const Dictionary &dict=Dictionary(), const MX &tf=1, int order=4, const std::string &scheme="radau", int ne=1) are not documented:
  parameter 'impl'
  parameter 'dict'
/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/sparsity_tools.hpp:129: warning: The following parameters of CasADi::lowerSparsity(const CRSSparsity &a, bool includeDiagonal=true) are not documented:
  parameter 'a'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_tools.hpp:60: warning: argument 'a' of command @param is not found in the argument list of CasADi::numSample1D(FX &fx, const Matrix< double > &grid)
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_tools.hpp:60: warning: The following parameters of CasADi::numSample1D(FX &fx, const Matrix< double > &grid) are not documented:
  parameter 'grid'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_tools.hpp:72: warning: argument 'a' of command @param is not found in the argument list of CasADi::numSample1DT(FX &fx, const Matrix< double > &grid)
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_tools.hpp:72: warning: The following parameters of CasADi::numSample1DT(FX &fx, const Matrix< double > &grid) are not documented:
  parameter 'grid'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_tools.hpp:82: warning: argument 'a' of command @param is not found in the argument list of CasADi::numSample2D(FX &fx, const Matrix< double > &grid)
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_tools.hpp:82: warning: The following parameters of CasADi::numSample2D(FX &fx, const Matrix< double > &grid) are not documented:
  parameter 'grid'
/home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx_tools.hpp:383: warning: Found unknown command `\parameter'
/home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx_tools.hpp:384: warning: Found unknown command `\paramater'
/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/sparsity_tools.hpp:88: warning: The following parameters of CasADi::sp_band(int n, int p) are not documented:
  parameter 'n'
/home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx_tools.hpp:40: warning: The following parameters of CasADi::vertsplit(const MX &x, const std::vector< int > &output_offset) are not documented:
  parameter 'x'
/home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx_tools.hpp:48: warning: The following parameters of CasADi::vertsplit(const MX &x, int incr=1) are not documented:
  parameter 'x'
/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/matrix_tools.hpp:175: warning: The following parameters of CasADi::vertsplit(const Matrix< T > &v, const std::vector< int > &offset) are not documented:
  parameter 'v'
/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/matrix_tools.hpp:184: warning: The following parameters of CasADi::vertsplit(const Matrix< T > &v, int incr=1) are not documented:
  parameter 'v'
e for file symbolic_ocp.cpp...
Generating code for file symbolic_ocp.hpp...
Generating code for file symbolic_qr.cpp...
Generating code for file symbolic_qr.hpp...
Generating code for file symbolic_qr_internal.cpp...
Generating code for file symbolic_qr_internal.hpp...
Generating code for file symbolic_sx.hpp...
Generating code for file symbolicsubstitution.hpp...
Generating code for file tolerance.hpp...
Generating code for file transpose.cpp...
Generating code for file transpose.hpp...
Generating code for file unary_mx.cpp...
Generating code for file unary_mx.hpp...
Generating code for file unary_sx.hpp...
Generating code for file variable.cpp...
Generating code for file variable.hpp...
Generating code for file variable_internal.cpp...
Generating code for file variable_internal.hpp...
Generating code for file variable_tools.cpp...
Generating code for file variable_tools.hpp...
Generating code for file veccat.hpp...
Generating code for file vertcat.cpp...
Generating code for file vertcat.hpp...
Generating code for file vertsplit.cpp...
Generating code for file vertsplit.hpp...
Generating code for file weak_ref.cpp...
Generating code for file weak_ref.hpp...
Generating code for file worhp_internal.cpp...
Generating code for file worhp_internal.hpp...
Generating code for file worhp_solver.cpp...
Generating code for file worhp_solver.hpp...
Generating code for file wsnopt.hpp...
Generating code for file wsqic.cpp...
Generating code for file wsqic.hpp...
Generating code for file x_function_internal.hpp...
Generating code for file xfunction_tools.cpp...
Generating code for file xfunction_tools.hpp...
Generating code for file xml_node.cpp...
Generating code for file xml_node.hpp...
Generating file documentation...
Generating page documentation...
Generating docs for page chapter1...
Generating docs for page chapter2...
Generating docs for page chapter3...
Generating docs for page chapter4...
Generating docs for page chapter5...
Generating docs for page chapter6...
Generating group documentation...
Generating class documentation...
Generating namespace index...
Generating docs for namespace CasADi
Generating docs for compound CasADi::UnaryOperation...
Generating docs for compound CasADi::BinaryOperation...
Generating docs for compound CasADi::BinaryOperationE...
Generating docs for compound CasADi::DerBinaryOpertion...
Generating docs for compound CasADi::BinaryOperationSS...
Generating docs for compound CasADi::BinaryOperationVV...
Generating docs for compound CasADi::BinaryOperationVS...
Generating docs for compound CasADi::BinaryOperationSV...
Generating docs for compound CasADi::SmoothChecker...
Generating docs for compound CasADi::SmoothChecker< OP_LT >...
Generating docs for compound CasADi::SmoothChecker< OP_LE >...
Generating docs for compound CasADi::SmoothChecker< OP_FLOOR >...
Generating docs for compound CasADi::SmoothChecker< OP_CEIL >...
Generating docs for compound CasADi::SmoothChecker< OP_EQ >...
Generating docs for compound CasADi::SmoothChecker< OP_NE >...
Generating docs for compound CasADi::SmoothChecker< OP_SIGN >...
Generating docs for compound CasADi::SmoothChecker< OP_NOT >...
Generating docs for compound CasADi::SmoothChecker< OP_AND >...
Generating docs for compound CasADi::SmoothChecker< OP_OR >...
Generating docs for compound CasADi::SmoothChecker< OP_IF_ELSE_ZERO >...
Generating docs for compound CasADi::F0XChecker...
Generating docs for compound CasADi::F0XChecker< OP_ASSIGN >...
Generating docs for compound CasADi::F0XChecker< OP_MUL >...
Generating docs for compound CasADi::F0XChecker< OP_DIV >...
Generating docs for compound CasADi::F0XChecker< OP_NEG >...
Generating docs for compound CasADi::F0XChecker< OP_POW >...
Generating docs for compound CasADi::F0XChecker< OP_CONSTPOW >...
Generating docs for compound CasADi::F0XChecker< OP_SQRT >...
Generating docs for compound CasADi::F0XChecker< OP_SQ >...
Generating docs for compound CasADi::F0XChecker< OP_TWICE >...
Generating docs for compound CasADi::F0XChecker< OP_SIN >...
Generating docs for compound CasADi::F0XChecker< OP_TAN >...
Generating docs for compound CasADi::F0XChecker< OP_ATAN >...
Generating docs for compound CasADi::F0XChecker< OP_ASIN >...
Generating docs for compound CasADi::F0XChecker< OP_FLOOR >...
Generating docs for compound CasADi::F0XChecker< OP_CEIL >...
Generating docs for compound CasADi::F0XChecker< OP_FABS >...
Generating docs for compound CasADi::F0XChecker< OP_SIGN >...
Generating docs for compound CasADi::F0XChecker< OP_ERF >...
Generating docs for compound CasADi::F0XChecker< OP_SINH >...
Generating docs for compound CasADi::F0XChecker< OP_TANH >...
Generating docs for compound CasADi::F0XChecker< OP_ASINH >...
Generating docs for compound CasADi::F0XChecker< OP_ATANH >...
Generating docs for compound CasADi::F0XChecker< OP_ERFINV >...
Generating docs for compound CasADi::F0XChecker< OP_AND >...
Generating docs for compound CasADi::F0XChecker< OP_IF_ELSE_ZERO >...
Generating docs for compound CasADi::FX0Checker...
Generating docs for compound CasADi::FX0Checker< OP_MUL >...
Generating docs for compound CasADi::FX0Checker< OP_AND >...
Generating docs for compound CasADi::FX0Checker< OP_IF_ELSE_ZERO >...
Generating docs for compound CasADi::F00Checker...
Generating docs for compound CasADi::F00Checker< OP_ADD >...
Generating docs for compound CasADi::F00Checker< OP_SUB >...
Generating docs for compound CasADi::F00Checker< OP_FMIN >...
Generating docs for compound CasADi::F00Checker< OP_FMAX >...
Generating docs for compound CasADi::F00Checker< OP_AND >...
Generating docs for compound CasADi::F00Checker< OP_OR >...
Generating docs for compound CasADi::CommChecker...
Generating docs for compound CasADi::CommChecker< OP_ADD >...
Generating docs for compound CasADi::CommChecker< OP_MUL >...
Generating docs for compound CasADi::CommChecker< OP_EQ >...
Generating docs for compound CasADi::CommChecker< OP_NE >...
Generating docs for compound CasADi::CommChecker< OP_AND >...
Generating docs for compound CasADi::CommChecker< OP_OR >...
Generating docs for compound CasADi::NonnegativeChecker...
Generating docs for compound CasADi::NonnegativeChecker< OP_SQRT >...
Generating docs for compound CasADi::NonnegativeChecker< OP_SQ >...
Generating docs for compound CasADi::NonnegativeChecker< OP_EXP >...
Generating docs for compound CasADi::NonnegativeChecker< OP_LT >...
Generating docs for compound CasADi::NonnegativeChecker< OP_LE >...
Generating docs for compound CasADi::NonnegativeChecker< OP_EQ >...
Generating docs for compound CasADi::NonnegativeChecker< OP_NE >...
Generating docs for compound CasADi::NonnegativeChecker< OP_NOT >...
Generating docs for compound CasADi::NonnegativeChecker< OP_AND >...
Generating docs for compound CasADi::NonnegativeChecker< OP_OR >...
Generating docs for compound CasADi::BinaryChecker...
Generating docs for compound CasADi::BinaryChecker< OP_ADD >...
Generating docs for compound CasADi::BinaryChecker< OP_SUB >...
Generating docs for compound CasADi::BinaryChecker< OP_MUL >...
Generating docs for compound CasADi::BinaryChecker< OP_DIV >...
Generating docs for compound CasADi::BinaryChecker< OP_POW >...
Generating docs for compound CasADi::BinaryChecker< OP_CONSTPOW >...
Generating docs for compound CasADi::BinaryChecker< OP_EQ >...
Generating docs for compound CasADi::BinaryChecker< OP_NE >...
Generating docs for compound CasADi::BinaryChecker< OP_AND >...
Generating docs for compound CasADi::BinaryChecker< OP_OR >...
Generating docs for compound CasADi::BinaryChecker< OP_FMIN >...
Generating docs for compound CasADi::BinaryChecker< OP_FMAX >...
Generating docs for compound CasADi::BinaryChecker< OP_PRINTME >...
Generating docs for compound CasADi::BinaryChecker< OP_ATAN2 >...
Generating docs for compound CasADi::BinaryChecker< OP_IF_ELSE_ZERO >...
Generating docs for compound CasADi::UnaryOperation< OP_ASSIGN >...
Generating docs for compound CasADi::BinaryOperation< OP_ADD >...
Generating docs for compound CasADi::BinaryOperation< OP_SUB >...
Generating docs for compound CasADi::BinaryOperation< OP_MUL >...
Generating docs for compound CasADi::BinaryOperation< OP_DIV >...
Generating docs for compound CasADi::/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/code_generator.hpp:60: warning: Found unknown command `\bried'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/control_simulator.hpp:94: warning: argument 'ffcn' of command @param is not found in the argument list of CasADi::ControlSimulator::ControlSimulator(const FX &dae, const FX &output_fcn, const std::vector< double > &grid)
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/control_simulator.hpp:94: warning: The following parameters of CasADi::ControlSimulator::ControlSimulator(const FX &dae, const FX &output_fcn, const std::vector< double > &grid) are not documented:
  parameter 'dae'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
UnaryOperation< OP_NEG >...
Generating docs for compound CasADi::UnaryOperation< OP_EXP >...
Generating docs for compound CasADi::UnaryOperation< OP_LOG >...
Generating docs for compound CasADi::BinaryOperation< OP_POW >...
Generating docs for compound CasADi::BinaryOperation< OP_CONSTPOW >...
Generating docs for compound CasADi::UnaryOperation< OP_SQRT >...
Generating docs for compound CasADi::UnaryOperation< OP_SQ >...
Generating docs for compound CasADi::UnaryOperation< OP_TWICE >...
Generating docs for compound CasADi::UnaryOperation< OP_SIN >...
Generating docs for compound CasADi::UnaryOperation< OP_COS >...
Generating docs for compound CasADi::UnaryOperation< OP_TAN >...
Generating docs for compound CasADi::UnaryOperation< OP_ASIN >...
Generating docs for compound CasADi::UnaryOperation< OP_ACOS >...
Generating docs for compound CasADi::UnaryOperation< OP_ATAN >...
Generating docs for compound CasADi::BinaryOperation< OP_LT >...
Generating docs for compound CasADi::BinaryOperation< OP_LE >...
Generating docs for compound CasADi::UnaryOperation< OP_FLOOR >...
Generating docs for compound CasADi::UnaryOperation< OP_CEIL >...
Generating docs for compound CasADi::BinaryOperation< OP_EQ >...
Generating docs for compound CasADi::BinaryOperation< OP_NE >...
Generating docs for compound CasADi::UnaryOperation< OP_NOT >...
Generating docs for compound CasADi::BinaryOperation< OP_AND >...
Generating docs for compound CasADi::BinaryOperation< OP_OR >...
Generating docs for compound CasADi::UnaryOperation< OP_ERF >...
Generating docs for compound CasADi::UnaryOperation< OP_FABS >...
Generating docs for compound CasADi::UnaryOperation< OP_SIGN >...
Generating docs for compound CasADi::BinaryOperation< OP_FMIN >...
Generating docs for compound CasADi::BinaryOperation< OP_FMAX >...
Generating docs for compound CasADi::UnaryOperation< OP_INV >...
Generating docs for compound CasADi::UnaryOperation< OP_SINH >...
Generating docs for compound CasADi::UnaryOperation< OP_COSH >...
Generating docs for compound CasADi::UnaryOperation< OP_TANH >...
Generating docs for compound CasADi::UnaryOperation< OP_ASINH >...
Generating docs for compound CasADi::UnaryOperation< OP_ACOSH >...
Generating docs for compound CasADi::UnaryOperation< OP_ATANH >...
Generating docs for compound CasADi::UnaryOperation< OP_ERFINV >...
Generating docs for compound CasADi::BinaryOperation< OP_PRINTME >...
Generating docs for compound CasADi::BinaryOperation< OP_ATAN2 >...
Generating docs for compound CasADi::BinaryOperation< OP_IF_ELSE_ZERO >...
Generating docs for compound CasADi::BinaryOperation< OP_LIFT >...
Generating docs for compound CasADi::CasadiException...
Generating docs for compound CasADi::casadi_limits...
Generating docs for compound CasADi::casadi_math...
Generating docs for compound CasADi::casadi_math< int >...
Generating docs for compound CasADi::CasadiMeta...
Generating docs for compound CasADi::CasadiOptions...
Generating docs for compound CasADi::Matrix...
Generating docs for compound CasADi::LPStructIOSchemeVector...
Generating docs for compound CasADi::QPStructIOSchemeVector...
Generating docs for compound CasADi::QCQPStructIOSchemeVector...
Generating docs for compound CasADi::SDPStructIOSchemeVector...
Generating docs for compound CasADi::SOCPStructIOSchemeVector...
Generating docs for compound CasADi::SDQPStructIOSchemeVector...
Generating docs for compound CasADi::Functor...
Generating docs for compound CasADi::CustomEvaluate...
Generating docs for compound CasADi::Callback...
Generating docs for compound CasADi::FunctorInternal...
Generating docs for compound CasADi::FunctorCInternal...
Generating docs for compound CasADi::CustomEvaluateInternal...
Generating docs for compound CasADi::CustomEvaluateCInternal...
Generating docs for compound CasADi::CallbackInternal...
Generating docs for compound CasADi::CallbackCInternal...
Generating docs for compound CasADi::CodeGenerator...
Generating docs for compound CasADi::ControlSimulator...
Generating docs for compound CasADi::ControlSimulatorInternal...
Generating docs for compound CasADi::C/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/implicit_function_internal.hpp:38: warning: The following parameters of CasADi::ImplicitFunctionInternal::ImplicitFunctionInternal(const FX &f, const FX &J, const LinearSolver &linsol) are not documented:
  parameter 'J'
  parameter 'linsol'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
ustomFunction...
Generating docs for compound CasADi::CustomFunctionInternal...
Generating docs for compound CasADi::ExternalFunction...
Generating docs for compound CasADi::ExternalFunctionInternal...
Generating docs for compound CasADi::FX...
Generating docs for compound CasADi::FXInternal...
Generating docs for compound CasADi::GenericIntegrator...
Generating docs for compound CasADi::GenericIntegratorInternal...
Generating docs for compound CasADi::ImplicitFunction...
Generating docs for compound CasADi::ImplicitFunctionInternal...
Generating docs for compound CasADi::Integrator...
Generating docs for compound CasADi::IntegratorInternal...
Generating docs for nested compound CasADi::IntegratorInternal::AugOffset...
Generating docs for compound CasADi::IOInterface...
Generating docs for compound CasADi::IOScheme...
Generating docs for compound CasADi::IOSchemeInternal...
Generating docs for compound CasADi::IOSchemeBuiltinInternal...
Generating docs for compound CasADi::IOSchemeCustomInternal...
Generating docs for compound CasADi::IOSchemeVector...
Generating docs for compound CasADi::LinearSolver...
Generating docs for compound CasADi::LinearSolverInternal...
Generating docs for compound CasADi::LPSolverInternal...
Generating docs for compound CasADi::LPSolver...
Generating docs for compound CasADi::MXAlgEl...
Generating docs for compound CasADi::MXFunction...
Generating docs for compound CasADi::MXFunctionInternal...
Generating docs for compound CasADi::NLPSolver...
Generating docs for compound CasADi::NLPSolverInternal...
Generating docs for compound CasADi::OCPSolver...
Generating docs for compound CasADi::OCPSolverInternal...
Generating docs for compound CasADi::Parallelizer...
Generating docs for compound CasADi::ParallelizerInternal...
Generating docs for compound CasADi::QCQPSolver...
Generating docs for compound CasADi::QCQPSolverInternal...
Generating docs for compound CasADi::QPSolver...
Generating docs for compound CasADi::QPSolverInternal...
Generating docs for compound CasADi::DPLEInputIOSchemeVector...
Generating docs for compound CasADi::DPLEOutputIOSchemeVector...
Generating docs for compound CasADi::ControlledDAEInputIOSchemeVector...
Generating docs for compound CasADi::ControlSimulatorInputIOSchemeVector...
Generating docs for compound CasADi::DAEInputIOSchemeVector...
Generating docs for compound CasADi::DAEOutputIOSchemeVector...
Generating docs for compound CasADi::RDAEInputIOSchemeVector...
Generating docs for compound CasADi::RDAEOutputIOSchemeVector...
Generating docs for compound CasADi::IntegratorInputIOSchemeVector...
Generating docs for compound CasADi::IntegratorOutputIOSchemeVector...
Generating docs for compound CasADi::LinsolInputIOSchemeVector...
Generating docs for compound CasADi::LinsolOutputIOSchemeVector...
Generating docs for compound CasADi::LPSolverInputIOSchemeVector...
Generating docs for compound CasADi::LPSolverOutputIOSchemeVector...
Generating docs for compound CasADi::NLPInputIOSchemeVector...
Generating docs for compound CasADi::NLPOutputIOSchemeVector...
Generating docs for compound CasADi::GradFInputIOSchemeVector...
Generating docs for compound CasADi::GradFOutputIOSchemeVector...
Generating docs for compound CasADi::JacGInputIOSchemeVector...
Generating docs for compound CasADi::JacGOutputIOSchemeVector...
Generating docs for compound CasADi::HessLagInputIOSchemeVector...
Generating docs for compound CasADi::HessLagOutputIOSchemeVector...
Generating docs for compound CasADi::NLPSolverInputIOSchemeVector...
Generating docs for compound CasADi::NLPSolverOutputIOSchemeVector...
Generating docs for compound CasADi::MayerInputIOSchemeVector...
Generating docs for compound CasADi::OCPInputIOSchemeVector...
Generating docs for compound CasADi::OCPOutputIOSchemeVector...
Generating docs for compound CasADi::QCQPSolverInputIOSchemeVector...
Generating docs for compound CasADi::QCQPSolverOutputIOSchemeVector...
Generating docs for compound CasADi::QPSolverInputIOSchemeVector...
Generating docs for compound CasADi::QPSolverOutputIOSchemeVector...
Generating docs for compoun/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/simulator.hpp:53: warning: The following parameters of CasADi::Simulator::Simulator(const Integrator &integrator, const FX &output_fcn, const std::vector< double > &grid) are not documented:
  parameter 'integrator'
  parameter 'grid'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
d CasADi::SDPInputIOSchemeVector...
Generating docs for compound CasADi::SDPOutputIOSchemeVector...
Generating docs for compound CasADi::SDQPInputIOSchemeVector...
Generating docs for compound CasADi::SDQPOutputIOSchemeVector...
Generating docs for compound CasADi::SOCPInputIOSchemeVector...
Generating docs for compound CasADi::SOCPOutputIOSchemeVector...
Generating docs for compound CasADi::StabilizedQPSolverInputIOSchemeVector...
Generating docs for compound CasADi::SDPSolver...
Generating docs for compound CasADi::SDPSolverInternal...
Generating docs for compound CasADi::SDQPSolver...
Generating docs for compound CasADi::SDQPSolverInternal...
Generating docs for compound CasADi::Simulator...
Generating docs for compound CasADi::SimulatorInternal...
Generating docs for compound CasADi::SOCPSolver...
Generating docs for compound CasADi::SOCPSolverInternal...
Generating docs for compound CasADi::StabilizedQPSolver...
Generating docs for compound CasADi::StabilizedQPSolverInternal...
Generating docs for compound CasADi::ScalarAtomic...
Generating docs for compound CasADi::SXFunction...
Generating docs for compound CasADi::SXFunctionInternal...
Generating docs for nested compound CasADi::SXFunctionInternal::int_compiletime...
Generating docs for nested compound CasADi::SXFunctionInternal::int_runtime...
Generating docs for nested compound CasADi::SXFunctionInternal::TapeEl...
Generating docs for compound CasADi::SymbolicQR...
Generating docs for compound CasADi::SymbolicQRInternal...
Generating docs for compound CasADi::XFunctionInternal...
Generating docs for compound CasADi::GenericType...
Generating docs for compound CasADi::GenericTypeInternal...
Generating docs for compound CasADi::EmptySparsity...
Generating docs for compound CasADi::ScalarSparsity...
Generating docs for compound CasADi::ScalarSparseSparsity...
Generating docs for compound CasADi::CRSSparsity...
Generating docs for compound CasADi::CRSSparsityInternal...
Generating docs for compound CasADi::GenericExpression...
Generating docs for compound CasADi::GenericMatrix...
Generating docs for compound CasADi::NonZero...
Generating docs for compound CasADi::NonZeroIterator...
Generating docs for compound CasADi::NonZeros...
Generating docs for compound CasADi::Slice...
Generating docs for compound CasADi::IndexSet...
Generating docs for compound CasADi::IndexList...
Generating docs for compound CasADi::SubMatrix...
Generating docs for compound CasADi::Assertion...
Generating docs for compound CasADi::BinaryMX...
Generating docs for compound CasADi::CallFX...
Generating docs for compound CasADi::ConstantMX...
Generating docs for compound CasADi::ConstantDMatrix...
Generating docs for compound CasADi::RuntimeConst...
Generating docs for compound CasADi::CompiletimeConst...
Generating docs for compound CasADi::Constant...
Generating docs for compound CasADi::Determinant...
Generating docs for compound CasADi::GetNonzeros...
Generating docs for compound CasADi::GetNonzerosVector...
Generating docs for compound CasADi::GetNonzerosSlice...
Generating docs for compound CasADi::GetNonzerosSlice2...
Generating docs for compound CasADi::InnerProd...
Generating docs for compound CasADi::Inverse...
Generating docs for compound CasADi::MultipleOutput...
Generating docs for compound CasADi::OutputNode...
Generating docs for compound CasADi::Multiplication...
Generating docs for compound CasADi::DenseMultiplication...
Generating docs for compound CasADi::MX...
Generating docs for compound CasADi::MXNode...
Generating docs for compound CasADi::Norm...
Generating docs for compound CasADi::NormF...
Generating docs for compound CasADi::Norm2...
Generating docs for compound CasADi::Norm1...
Generating docs for compound CasADi::NormInf...
Generating docs for compound CasADi::Reshape...
Generating docs for compound CasADi::SetSparse...
Generating docs for compound CasADi::SetNonzeros...
Generating docs for compound CasADi::SetNonzerosVector...
Generating docs for compound CasADi::SetNonzerosSlice...
Generating docs for compound CasADi::SetNonzerosSlice2...
Generating docs for compo/home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx.hpp:89: warning: argument 'Name' of command @param is not found in the argument list of CasADi::SX::SX(SXNode *node, bool dummy)
/home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx.hpp:89: warning: The following parameters of CasADi::SX::SX(SXNode *node, bool dummy) are not documented:
  parameter 'node'
  parameter 'dummy'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/interfaces/knitro/knitro_solver.hpp:74: warning: Found unknown command `\Joris'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/interfaces/slicot/psd_indef_dple_internal.hpp:39: warning: The following parameters of CasADi::PsdIndefDpleInternal::PsdIndefDpleInternal(const std::vector< CRSSparsity > &A, const std::vector< CRSSparsity > &V, int nwfd=0, int nadj=0) are not documented:
  parameter 'nwfd'
  parameter 'nadj'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/kinsol_solver.hpp:59: warning: The following parameters of CasADi::KinsolSolver::KinsolSolver(const FX &f, const FX &jac=FX(), const LinearSolver &linsol=LinearSolver()) are not documented:
  parameter 'jac'
  parameter 'linsol'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
und CasADi::Solve...
Generating docs for compound CasADi::SubAssign...
Generating docs for compound CasADi::SubRef...
Generating docs for compound CasADi::SymbolicMX...
Generating docs for compound CasADi::Transpose...
Generating docs for compound CasADi::DenseTranspose...
Generating docs for compound CasADi::UnaryMX...
Generating docs for compound CasADi::Vertcat...
Generating docs for compound CasADi::Vertsplit...
Generating docs for compound CasADi::mysortclass...
Generating docs for compound CasADi::OptionsFunctionality...
Generating docs for compound CasADi::OptionsFunctionalityNode...
Generating docs for compound CasADi::Polynomial...
Generating docs for compound CasADi::PrintableObject...
Generating docs for compound CasADi::SharedObject...
Generating docs for compound CasADi::SharedObjectNode...
Generating docs for compound CasADi::BinarySX...
Generating docs for compound CasADi::ConstantSX...
Generating docs for compound CasADi::RealtypeSX...
Generating docs for compound CasADi::IntegerSX...
Generating docs for compound CasADi::ZeroSX...
Generating docs for compound CasADi::OneSX...
Generating docs for compound CasADi::MinusOneSX...
Generating docs for compound CasADi::InfSX...
Generating docs for compound CasADi::MinusInfSX...
Generating docs for compound CasADi::NanSX...
Generating docs for compound CasADi::SX...
Generating docs for compound CasADi::casadi_limits< SX >...
Generating docs for compound CasADi::SXNode...
Generating docs for compound CasADi::SymbolicSX...
Generating docs for compound CasADi::UnarySX...
Generating docs for compound CasADi::WeakRef...
Generating docs for compound CasADi::WeakRefInternal...
Generating docs for compound CasADi::AcadoOCPInternal...
Generating docs for compound CasADi::CplexInternal...
Generating docs for compound CasADi::CplexSolver...
Generating docs for compound CasADi::CSparse...
Generating docs for compound CasADi::CSparseCholesky...
Generating docs for compound CasADi::CSparseCholeskyInternal...
Generating docs for compound CasADi::CSparseInternal...
Generating docs for compound CasADi::DSDPInternal...
Generating docs for compound CasADi::DSDPSolver...
Generating docs for compound CasADi::IpoptInternal...
Generating docs for compound CasADi::IpoptUserClass...
Generating docs for compound CasADi::IpoptSolver...
Generating docs for compound CasADi::KnitroInternal...
Generating docs for compound CasADi::KnitroSolver...
Generating docs for compound CasADi::LapackLUDense...
Generating docs for compound CasADi::LapackLUDenseInternal...
Generating docs for compound CasADi::LapackQRDense...
Generating docs for compound CasADi::LapackQRDenseInternal...
Generating docs for compound CasADi::OOQPInternal...
Generating docs for compound CasADi::OOQPSolver...
Generating docs for compound CasADi::QPOasesInternal...
Generating docs for compound CasADi::QPOasesSolver...
Generating docs for compound CasADi::PsdIndefDpleInternal...
Generating docs for compound CasADi::PsdIndefDpleSolver...
Generating docs for compound CasADi::SnoptInternal...
Generating docs for compound CasADi::SnoptSolver...
Generating docs for compound CasADi::SQICInternal...
Generating docs for compound CasADi::SQICSolver...
Generating docs for compound CasADi::StabilizedSQICInternal...
Generating docs for compound CasADi::StabilizedSQICSolver...
Generating docs for compound CasADi::CVodesIntegrator...
Generating docs for compound CasADi::CVodesInternal...
Generating docs for compound CasADi::IdasIntegrator...
Generating docs for compound CasADi::IdasInternal...
Generating docs for compound CasADi::KinsolInternal...
Generating docs for compound CasADi::KinsolSolver...
Generating docs for compound CasADi::SundialsIntegrator...
Generating docs for compound CasADi::SundialsInternal...
Generating docs for nested compound CasADi::SundialsInternal::LinSolDataDense...
Generating docs for compound CasADi::WorhpInternal...
Generating docs for compound CasADi::WorhpSolver...
Generating docs for compound CasADi::DirectCollocation...
Generating docs for compound CasADi::DirectCollocationInternal...
Generating docs for compo/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/control/dple_internal.hpp:40: warning: The following parameters of CasADi::DpleInternal::DpleInternal(const std::vector< CRSSparsity > &A, const std::vector< CRSSparsity > &V, int nfwd=0, int nadj=0) are not documented:
  parameter 'nfwd'
  parameter 'nadj'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
und CasADi::DirectMultipleShooting...
Generating docs for compound CasADi::DirectMultipleShootingInternal...
Generating docs for compound CasADi::DirectSingleShooting...
Generating docs for compound CasADi::DirectSingleShootingInternal...
Generating docs for compound CasADi::SymbolicOCP...
Generating docs for compound CasADi::Variable...
Generating docs for compound CasADi::VariableInternal...
Generating docs for compound CasADi::XMLNode...
Generating docs for compound CasADi::DpleInternal...
Generating docs for compound CasADi::DpleSolver...
Generating docs for compound CasADi::SimpleIndefDpleInternal...
Generating docs for compound CasADi::SimpleIndefDpleSolver...
Generating docs for compound CasADi::FixedStepIntegrator...
Generating docs for compound CasADi::FixedStepIntegratorInternal...
Generating docs for compound CasADi::ImplicitFixedStepIntegrator...
Generating docs for compound CasADi::ImplicitFixedStepIntegratorInternal...
Generating docs for compound CasADi::IRKIntegrator...
Generating docs for compound CasADi::IRKIntegratorInternal...
Generating docs for compound CasADi::OldCollocationIntegrator...
Generating docs for compound CasADi::OldCollocationIntegratorInternal...
Generating docs for compound CasADi::RKIntegrator...
Generating docs for compound CasADi::RKIntegratorInternal...
Generating docs for compound CasADi::NewtonImplicitInternal...
Generating docs for compound CasADi::NewtonImplicitSolver...
Generating docs for compound CasADi::NLPImplicitInternal...
Generating docs for compound CasADi::NLPImplicitSolver...
Generating docs for compound CasADi::NLPQPInternal...
Generating docs for compound CasADi::NLPQPSolver...
Generating docs for compound CasADi::SCPgen...
Generating docs for compound CasADi::SCPgenInternal...
Generating docs for nested compound CasADi::SCPgenInternal::Var...
Generating docs for compound CasADi::SQPInternal...
Generating docs for compound CasADi::SQPMethod...
Generating docs for compound CasADi::StabilizedSQPInternal...
Generating docs for compound CasADi::StabilizedSQPMethod...
Generating docs for compound CasADi::SymbolicNLP...
Generating docs for compound CasADi::QCQPQPInternal...
Generating docs for compound CasADi::QCQPQPSolver...
Generating docs for compound CasADi::QPLPInternal...
Generating docs for compound CasADi::QPLPSolver...
Generating docs for compound CasADi::QPStabilizer...
Generating docs for compound CasADi::QPStabilizerInternal...
Generating docs for compound CasADi::SDPSDQPInternal...
Generating docs for compound CasADi::SDPSDQPSolver...
Generating docs for compound CasADi::SDPSOCPInternal...
Generating docs for compound CasADi::SDPSOCPSolver...
Generating docs for compound CasADi::SOCPQCQPInternal...
Generating docs for compound CasADi::SOCPQCQPSolver...
Generating docs for compound CasADi::CollocationIntegratorInternal...
Generating docs for compound CasADi::CollocationIntegrator...
Generating docs for compound CasADi::RKBaseInternal...
Generating docs for compound CasADi::RKBase...
Generating docs for namespace std
Generating docs for compound std::numeric_limits< CasADi::SX >...
Generating graph info page...
Generating directory documentation...
Generating dependency graph for directory acado
Generating dependency graph for directory algebra
Generating dependency graph for directory control
Generating dependency graph for directory convex_programming
Generating dependency graph for directory cplex
Generating dependency graph for directory csparse
Generating dependency graph for directory ctemplate
Generating dependency graph for directory dsdp
Generating dependency graph for directory examples
Generating dependency graph for directory extra
Generating dependency graph for directory FX
Generating dependency graph for directory fx
Generating dependency graph for directory integration
Generating dependency graph for directory integrators
Generating dependency graph for directory interfaces
Generating dependency graph for directory ipopt
Generating dependency graph for directory knitro
Generating dependency graph for directory lapack
Generating dependency graph for directory matrix
Generating dependency graph for directory matrix
Generating dependency graph for directory misc
Generating dependency graph for directory MX
Generating dependency graph for directory mx
Generating dependency graph for directory nonlinear_programming
Generating dependency graph for directory ooqp
Generating dependency graph for directory optimal_control
Generating dependency graph for directory qpoases
Generating dependency graph for directory runtime
Generating dependency graph for directory slicot
Generating dependency graph for directory snopt
Generating dependency graph for directory solvers
Generating dependency graph for directory sqic
Generating dependency graph for directory sundials
Generating dependency graph for directory SX
Generating dependency graph for directory sx
Generating dependency graph for directory symbolic
Generating dependency graph for directory worhp
Generating bitmaps for formulas in HTML...
Generating index page...
Generating page index...
Generating module index...
Generating namespace index...
Generating namespace member index...
Generating annotated compound index...
Generating alphabetical compound index...
Generating hierarchical class index...
Generating graphical class hierarchy...
Generating member index...
Generating file member index...
Generating example index...
finalizing index lists...
Generating XML output...
Generating XML output for class CasADi::AcadoOCPInternal
Generating XML output for class CasADi::Assertion
Generating XML output for class CasADi::IntegratorInternal::AugOffset
Generating XML output for class CasADi::BinaryChecker
Generating XML output for class CasADi::BinaryChecker< OP_ADD >
Generating XML output for class CasADi::BinaryChecker< OP_AND >
Generating XML output for class CasADi::BinaryChecker< OP_ATAN2 >
Generating XML output for class CasADi::BinaryChecker< OP_CONSTPOW >
Generating XML output for class CasADi::BinaryChecker< OP_DIV >
Generating XML output for class CasADi::BinaryChecker< OP_EQ >
Generating XML output for class CasADi::BinaryChecker< OP_FMAX >
Generating XML output for class CasADi::BinaryChecker< OP_FMIN >
Generating XML output for class CasADi::BinaryChecker< OP_IF_ELSE_ZERO >
Generating XML output for class CasADi::BinaryChecker< OP_MUL >
Generating XML output for class CasADi::BinaryChecker< OP_NE >
Generating XML output for class CasADi::BinaryChecker< OP_OR >
Generating XML output for class CasADi::BinaryChecker< OP_POW >
Generating XML output for class CasADi::BinaryChecker< OP_PRINTME >
Generating XML output for class CasADi::BinaryChecker< OP_SUB >
Generating XML output for class CasADi::BinaryMX
Generating XML output for class CasADi::BinaryOperation
Generating XML output for class CasADi::BinaryOperation< OP_ADD >
Generating XML output for class CasADi::BinaryOperation< OP_AND >
Generating XML output for class CasADi::BinaryOperation< OP_ATAN2 >
Generating XML output for class CasADi::BinaryOperation< OP_CONSTPOW >
Generating XML output for class CasADi::BinaryOperation< OP_DIV >
Generating XML output for class CasADi::BinaryOperation< OP_EQ >
Generating XML output for class CasADi::BinaryOperation< OP_FMAX >
Generating XML output for class CasADi::BinaryOperation< OP_FMIN >
Generating XML output for class CasADi::BinaryOperation< OP_IF_ELSE_ZERO >
Generating XML output for class CasADi::BinaryOperation< OP_LE >
Generating XML output for class CasADi::BinaryOperation< OP_LIFT >
Generating XML output for class CasADi::BinaryOperation< OP_LT >
Generating XML output for class CasADi::BinaryOperation< OP_MUL >
Generating XML output for class CasADi::BinaryOperation< OP_NE >
Generating XML output for class CasADi::BinaryOperation< OP_OR >
Generating XML output for class CasADi::BinaryOperation< OP_POW >
Generating XML output for class CasADi::BinaryOperation< OP_PRINTME >
Generating XML output for class CasADi::BinaryOperation< OP_SUB >
Generating XML output for class CasADi::BinaryOperationE
Generating XML output for class CasADi::BinaryOperationSS
Generating XML output for class CasADi::BinaryOperationSV
Gener/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/code_generator.hpp:60: warning: Found unknown command `\bried'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/control_simulator.hpp:94: warning: argument 'ffcn' of command @param is not found in the argument list of CasADi::ControlSimulator::ControlSimulator(const FX &dae, const FX &output_fcn, const std::vector< double > &grid)
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/control_simulator.hpp:94: warning: The following parameters of CasADi::ControlSimulator::ControlSimulator(const FX &dae, const FX &output_fcn, const std::vector< double > &grid) are not documented:
  parameter 'dae'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/control/dple_internal.hpp:40: warning: The following parameters of CasADi::DpleInternal::DpleInternal(const std::vector< CRSSparsity > &A, const std::vector< CRSSparsity > &V, int nfwd=0, int nadj=0) are not documented:
  parameter 'nfwd'
  parameter 'nadj'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
ating XML output for class CasADi::BinaryOperationVS
Generating XML output for class CasADi::BinaryOperationVV
Generating XML output for class CasADi::BinarySX
Generating XML output for class CasADi::Callback
Generating XML output for class CasADi::CallbackCInternal
Generating XML output for class CasADi::CallbackInternal
Generating XML output for class CasADi::CallFX
Generating XML output for class CasADi::casadi_limits
Generating XML output for class CasADi::casadi_limits< SX >
Generating XML output for class CasADi::casadi_math
Generating XML output for class CasADi::casadi_math< int >
Generating XML output for class CasADi::CasadiException
Generating XML output for class CasADi::CasadiMeta
Generating XML output for class CasADi::CasadiOptions
Generating XML output for class CasADi::CodeGenerator
Generating XML output for class CasADi::CollocationIntegrator
Generating XML output for class CasADi::CollocationIntegratorInternal
Generating XML output for class CasADi::CommChecker
Generating XML output for class CasADi::CommChecker< OP_ADD >
Generating XML output for class CasADi::CommChecker< OP_AND >
Generating XML output for class CasADi::CommChecker< OP_EQ >
Generating XML output for class CasADi::CommChecker< OP_MUL >
Generating XML output for class CasADi::CommChecker< OP_NE >
Generating XML output for class CasADi::CommChecker< OP_OR >
Generating XML output for class CasADi::CompiletimeConst
Generating XML output for class CasADi::Constant
Generating XML output for class CasADi::ConstantDMatrix
Generating XML output for class CasADi::ConstantMX
Generating XML output for class CasADi::ConstantSX
Generating XML output for class CasADi::ControlledDAEInputIOSchemeVector
Generating XML output for class CasADi::ControlSimulator
Generating XML output for class CasADi::ControlSimulatorInputIOSchemeVector
Generating XML output for class CasADi::ControlSimulatorInternal
Generating XML output for class CasADi::CplexInternal
Generating XML output for class CasADi::CplexSolver
Generating XML output for class CasADi::CRSSparsity
Generating XML output for class CasADi::CRSSparsityInternal
Generating XML output for class CasADi::CSparse
Generating XML output for class CasADi::CSparseCholesky
Generating XML output for class CasADi::CSparseCholeskyInternal
Generating XML output for class CasADi::CSparseInternal
Generating XML output for class CasADi::CustomEvaluate
Generating XML output for class CasADi::CustomEvaluateCInternal
Generating XML output for class CasADi::CustomEvaluateInternal
Generating XML output for class CasADi::CustomFunction
Generating XML output for class CasADi::CustomFunctionInternal
Generating XML output for class CasADi::CVodesIntegrator
Generating XML output for class CasADi::CVodesInternal
Generating XML output for class CasADi::DAEInputIOSchemeVector
Generating XML output for class CasADi::DAEOutputIOSchemeVector
Generating XML output for class CasADi::DenseMultiplication
Generating XML output for class CasADi::DenseTranspose
Generating XML output for class CasADi::DerBinaryOpertion
Generating XML output for class CasADi::Determinant
Generating XML output for class CasADi::DirectCollocation
Generating XML output for class CasADi::DirectCollocationInternal
Generating XML output for class CasADi::DirectMultipleShooting
Generating XML output for class CasADi::DirectMultipleShootingInternal
Generating XML output for class CasADi::DirectSingleShooting
Generating XML output for class CasADi::DirectSingleShootingInternal
Generating XML output for class CasADi::DPLEInputIOSchemeVector
Generating XML output for class CasADi::DpleInternal
Generating XML output for class CasADi::DPLEOutputIOSchemeVector
Generating XML output for class CasADi::DpleSolver
Generating XML output for class CasADi::DSDPInternal
Generating XML output for class CasADi::DSDPSolver
Generating XML output for class CasADi::EmptySparsity
Generating XML output for class CasADi::ExternalFunction
Generating XML output for class CasADi::ExternalFunctionInternal
Generating XML output for class CasADi::F00Checker
Generating XML output for class CasADi:/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/implicit_function_internal.hpp:38: warning: The following parameters of CasADi::ImplicitFunctionInternal::ImplicitFunctionInternal(const FX &f, const FX &J, const LinearSolver &linsol) are not documented:
  parameter 'J'
  parameter 'linsol'
:F00Checker< OP_ADD >
Generating XML output for class CasADi::F00Checker< OP_AND >
Generating XML output for class CasADi::F00Checker< OP_FMAX >
Generating XML output for class CasADi::F00Checker< OP_FMIN >
Generating XML output for class CasADi::F00Checker< OP_OR >
Generating XML output for class CasADi::F00Checker< OP_SUB >
Generating XML output for class CasADi::F0XChecker
Generating XML output for class CasADi::F0XChecker< OP_AND >
Generating XML output for class CasADi::F0XChecker< OP_ASIN >
Generating XML output for class CasADi::F0XChecker< OP_ASINH >
Generating XML output for class CasADi::F0XChecker< OP_ASSIGN >
Generating XML output for class CasADi::F0XChecker< OP_ATAN >
Generating XML output for class CasADi::F0XChecker< OP_ATANH >
Generating XML output for class CasADi::F0XChecker< OP_CEIL >
Generating XML output for class CasADi::F0XChecker< OP_CONSTPOW >
Generating XML output for class CasADi::F0XChecker< OP_DIV >
Generating XML output for class CasADi::F0XChecker< OP_ERF >
Generating XML output for class CasADi::F0XChecker< OP_ERFINV >
Generating XML output for class CasADi::F0XChecker< OP_FABS >
Generating XML output for class CasADi::F0XChecker< OP_FLOOR >
Generating XML output for class CasADi::F0XChecker< OP_IF_ELSE_ZERO >
Generating XML output for class CasADi::F0XChecker< OP_MUL >
Generating XML output for class CasADi::F0XChecker< OP_NEG >
Generating XML output for class CasADi::F0XChecker< OP_POW >
Generating XML output for class CasADi::F0XChecker< OP_SIGN >
Generating XML output for class CasADi::F0XChecker< OP_SIN >
Generating XML output for class CasADi::F0XChecker< OP_SINH >
Generating XML output for class CasADi::F0XChecker< OP_SQ >
Generating XML output for class CasADi::F0XChecker< OP_SQRT >
Generating XML output for class CasADi::F0XChecker< OP_TAN >
Generating XML output for class CasADi::F0XChecker< OP_TANH >
Generating XML output for class CasADi::F0XChecker< OP_TWICE >
Generating XML output for class CasADi::FixedStepIntegrator
Generating XML output for class CasADi::FixedStepIntegratorInternal
Generating XML output for class CasADi::Functor
Generating XML output for class CasADi::FunctorCInternal
Generating XML output for class CasADi::FunctorInternal
Generating XML output for class CasADi::FX
Generating XML output for class CasADi::FX0Checker
Generating XML output for class CasADi::FX0Checker< OP_AND >
Generating XML output for class CasADi::FX0Checker< OP_IF_ELSE_ZERO >
Generating XML output for class CasADi::FX0Checker< OP_MUL >
Generating XML output for class CasADi::FXInternal
Generating XML output for class CasADi::GenericExpression
Generating XML output for class CasADi::GenericIntegrator
Generating XML output for class CasADi::GenericIntegratorInternal
Generating XML output for class CasADi::GenericMatrix
Generating XML output for class CasADi::GenericType
Generating XML output for class CasADi::GenericTypeInternal
Generating XML output for class CasADi::GetNonzeros
Generating XML output for class CasADi::GetNonzerosSlice
Generating XML output for class CasADi::GetNonzerosSlice2
Generating XML output for class CasADi::GetNonzerosVector
Generating XML output for class CasADi::GradFInputIOSchemeVector
Generating XML output for class CasADi::GradFOutputIOSchemeVector
Generating XML output for class CasADi::HessLagInputIOSchemeVector
Generating XML output for class CasADi::HessLagOutputIOSchemeVector
Generating XML output for class CasADi::IdasIntegrator
Generating XML output for class CasADi::IdasInternal
Generating XML output for class CasADi::ImplicitFixedStepIntegrator
Generating XML output for class CasADi::ImplicitFixedStepIntegratorInternal
Generating XML output for class CasADi::ImplicitFunction
Generating XML output for class CasADi::ImplicitFunctionInternal
Generating XML output for class CasADi::IndexList
Generating XML output for class CasADi::IndexSet
Generating XML output for class CasADi::InfSX
Generating XML output for class CasADi::InnerProd
Generating XML output for class CasADi::SXFunctionInternal::int_compiletime
Generating XML output for class CasADi::SXFunct/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/kinsol_solver.hpp:59: warning: The following parameters of CasADi::KinsolSolver::KinsolSolver(const FX &f, const FX &jac=FX(), const LinearSolver &linsol=LinearSolver()) are not documented:
  parameter 'jac'
  parameter 'linsol'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/interfaces/knitro/knitro_solver.hpp:74: warning: Found unknown command `\Joris'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
ionInternal::int_runtime
Generating XML output for class CasADi::IntegerSX
Generating XML output for class CasADi::Integrator
Generating XML output for class CasADi::IntegratorInputIOSchemeVector
Generating XML output for class CasADi::IntegratorInternal
Generating XML output for class CasADi::IntegratorOutputIOSchemeVector
Generating XML output for class CasADi::Inverse
Generating XML output for class CasADi::IOInterface
Generating XML output for class CasADi::IOScheme
Generating XML output for class CasADi::IOSchemeBuiltinInternal
Generating XML output for class CasADi::IOSchemeCustomInternal
Generating XML output for class CasADi::IOSchemeInternal
Generating XML output for class CasADi::IOSchemeVector
Generating XML output for class CasADi::IpoptInternal
Generating XML output for class CasADi::IpoptSolver
Generating XML output for class CasADi::IpoptUserClass
Generating XML output for class CasADi::IRKIntegrator
Generating XML output for class CasADi::IRKIntegratorInternal
Generating XML output for class CasADi::JacGInputIOSchemeVector
Generating XML output for class CasADi::JacGOutputIOSchemeVector
Generating XML output for class CasADi::KinsolInternal
Generating XML output for class CasADi::KinsolSolver
Generating XML output for class CasADi::KnitroInternal
Generating XML output for class CasADi::KnitroSolver
Generating XML output for class CasADi::LapackLUDense
Generating XML output for class CasADi::LapackLUDenseInternal
Generating XML output for class CasADi::LapackQRDense
Generating XML output for class CasADi::LapackQRDenseInternal
Generating XML output for class CasADi::LinearSolver
Generating XML output for class CasADi::LinearSolverInternal
Generating XML output for class CasADi::SundialsInternal::LinSolDataDense
Generating XML output for class CasADi::LinsolInputIOSchemeVector
Generating XML output for class CasADi::LinsolOutputIOSchemeVector
Generating XML output for class CasADi::LPSolver
Generating XML output for class CasADi::LPSolverInputIOSchemeVector
Generating XML output for class CasADi::LPSolverInternal
Generating XML output for class CasADi::LPSolverOutputIOSchemeVector
Generating XML output for class CasADi::LPStructIOSchemeVector
Generating XML output for class CasADi::Matrix
Generating XML output for class CasADi::MayerInputIOSchemeVector
Generating XML output for class CasADi::MinusInfSX
Generating XML output for class CasADi::MinusOneSX
Generating XML output for class CasADi::MultipleOutput
Generating XML output for class CasADi::Multiplication
Generating XML output for class CasADi::MX
Generating XML output for class CasADi::MXAlgEl
Generating XML output for class CasADi::MXFunction
Generating XML output for class CasADi::MXFunctionInternal
Generating XML output for class CasADi::MXNode
Generating XML output for class CasADi::mysortclass
Generating XML output for class CasADi::NanSX
Generating XML output for class CasADi::NewtonImplicitInternal
Generating XML output for class CasADi::NewtonImplicitSolver
Generating XML output for class CasADi::NLPImplicitInternal
Generating XML output for class CasADi::NLPImplicitSolver
Generating XML output for class CasADi::NLPInputIOSchemeVector
Generating XML output for class CasADi::NLPOutputIOSchemeVector
Generating XML output for class CasADi::NLPQPInternal
Generating XML output for class CasADi::NLPQPSolver
Generating XML output for class CasADi::NLPSolver
Generating XML output for class CasADi::NLPSolverInputIOSchemeVector
Generating XML output for class CasADi::NLPSolverInternal
Generating XML output for class CasADi::NLPSolverOutputIOSchemeVector
Generating XML output for class CasADi::NonnegativeChecker
Generating XML output for class CasADi::NonnegativeChecker< OP_AND >
Generating XML output for class CasADi::NonnegativeChecker< OP_EQ >
Generating XML output for class CasADi::NonnegativeChecker< OP_EXP >
Generating XML output for class CasADi::NonnegativeChecker< OP_LE >
Generating XML output for class CasADi::NonnegativeChecker< OP_LT >
Generating XML output for class CasADi::NonnegativeChecker< OP_NE >
Generating XML output for class CasADi::/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/interfaces/slicot/psd_indef_dple_internal.hpp:39: warning: The following parameters of CasADi::PsdIndefDpleInternal::PsdIndefDpleInternal(const std::vector< CRSSparsity > &A, const std::vector< CRSSparsity > &V, int nwfd=0, int nadj=0) are not documented:
  parameter 'nwfd'
  parameter 'nadj'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
NonnegativeChecker< OP_NOT >
Generating XML output for class CasADi::NonnegativeChecker< OP_OR >
Generating XML output for class CasADi::NonnegativeChecker< OP_SQ >
Generating XML output for class CasADi::NonnegativeChecker< OP_SQRT >
Generating XML output for class CasADi::NonZero
Generating XML output for class CasADi::NonZeroIterator
Generating XML output for class CasADi::NonZeros
Generating XML output for class CasADi::Norm
Generating XML output for class CasADi::Norm1
Generating XML output for class CasADi::Norm2
Generating XML output for class CasADi::NormF
Generating XML output for class CasADi::NormInf
Generating XML output for class std::numeric_limits< CasADi::SX >
Generating XML output for class CasADi::OCPInputIOSchemeVector
Generating XML output for class CasADi::OCPOutputIOSchemeVector
Generating XML output for class CasADi::OCPSolver
Generating XML output for class CasADi::OCPSolverInternal
Generating XML output for class CasADi::OldCollocationIntegrator
Generating XML output for class CasADi::OldCollocationIntegratorInternal
Generating XML output for class CasADi::OneSX
Generating XML output for class CasADi::OOQPInternal
Generating XML output for class CasADi::OOQPSolver
Generating XML output for class CasADi::OptionsFunctionality
Generating XML output for class CasADi::OptionsFunctionalityNode
Generating XML output for class CasADi::OutputNode
Generating XML output for class CasADi::Parallelizer
Generating XML output for class CasADi::ParallelizerInternal
Generating XML output for class CasADi::Polynomial
Generating XML output for class CasADi::PrintableObject
Generating XML output for class CasADi::PsdIndefDpleInternal
Generating XML output for class CasADi::PsdIndefDpleSolver
Generating XML output for class CasADi::QCQPQPInternal
Generating XML output for class CasADi::QCQPQPSolver
Generating XML output for class CasADi::QCQPSolver
Generating XML output for class CasADi::QCQPSolverInputIOSchemeVector
Generating XML output for class CasADi::QCQPSolverInternal
Generating XML output for class CasADi::QCQPSolverOutputIOSchemeVector
Generating XML output for class CasADi::QCQPStructIOSchemeVector
Generating XML output for class CasADi::QPLPInternal
Generating XML output for class CasADi::QPLPSolver
Generating XML output for class CasADi::QPOasesInternal
Generating XML output for class CasADi::QPOasesSolver
Generating XML output for class CasADi::QPSolver
Generating XML output for class CasADi::QPSolverInputIOSchemeVector
Generating XML output for class CasADi::QPSolverInternal
Generating XML output for class CasADi::QPSolverOutputIOSchemeVector
Generating XML output for class CasADi::QPStabilizer
Generating XML output for class CasADi::QPStabilizerInternal
Generating XML output for class CasADi::QPStructIOSchemeVector
Generating XML output for class CasADi::RDAEInputIOSchemeVector
Generating XML output for class CasADi::RDAEOutputIOSchemeVector
Generating XML output for class CasADi::RealtypeSX
Generating XML output for class CasADi::Reshape
Generating XML output for class CasADi::RKBase
Generating XML output for class CasADi::RKBaseInternal
Generating XML output for class CasADi::RKIntegrator
Generating XML output for class CasADi::RKIntegratorInternal
Generating XML output for class CasADi::RuntimeConst
Generating XML output for class CasADi::ScalarAtomic
Generating XML output for class CasADi::ScalarSparseSparsity
Generating XML output for class CasADi::ScalarSparsity
Generating XML output for class CasADi::SCPgen
Generating XML output for class CasADi::SCPgenInternal
Generating XML output for class CasADi::SDPInputIOSchemeVector
Generating XML output for class CasADi::SDPOutputIOSchemeVector
Generating XML output for class CasADi::SDPSDQPInternal
Generating XML output for class CasADi::SDPSDQPSolver
Generating XML output for class CasADi::SDPSOCPInternal
Generating XML output for class CasADi::SDPSOCPSolver
Generating XML output for class CasADi::SDPSolver
Generating XML output for class CasADi::SDPSolverInternal
Generating XML output for class CasADi::SDPStructIOSchemeVector
Generating XML output for/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/simulator.hpp:53: warning: The following parameters of CasADi::Simulator::Simulator(const Integrator &integrator, const FX &output_fcn, const std::vector< double > &grid) are not documented:
  parameter 'integrator'
  parameter 'grid'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx.hpp:89: warning: argument 'Name' of command @param is not found in the argument list of CasADi::SX::SX(SXNode *node, bool dummy)
/home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx.hpp:89: warning: The following parameters of CasADi::SX::SX(SXNode *node, bool dummy) are not documented:
  parameter 'node'
  parameter 'dummy'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
 class CasADi::SDQPInputIOSchemeVector
Generating XML output for class CasADi::SDQPOutputIOSchemeVector
Generating XML output for class CasADi::SDQPSolver
Generating XML output for class CasADi::SDQPSolverInternal
Generating XML output for class CasADi::SDQPStructIOSchemeVector
Generating XML output for class CasADi::SetNonzeros
Generating XML output for class CasADi::SetNonzerosSlice
Generating XML output for class CasADi::SetNonzerosSlice2
Generating XML output for class CasADi::SetNonzerosVector
Generating XML output for class CasADi::SetSparse
Generating XML output for class CasADi::SharedObject
Generating XML output for class CasADi::SharedObjectNode
Generating XML output for class CasADi::SimpleIndefDpleInternal
Generating XML output for class CasADi::SimpleIndefDpleSolver
Generating XML output for class CasADi::Simulator
Generating XML output for class CasADi::SimulatorInternal
Generating XML output for class CasADi::Slice
Generating XML output for class CasADi::SmoothChecker
Generating XML output for class CasADi::SmoothChecker< OP_AND >
Generating XML output for class CasADi::SmoothChecker< OP_CEIL >
Generating XML output for class CasADi::SmoothChecker< OP_EQ >
Generating XML output for class CasADi::SmoothChecker< OP_FLOOR >
Generating XML output for class CasADi::SmoothChecker< OP_IF_ELSE_ZERO >
Generating XML output for class CasADi::SmoothChecker< OP_LE >
Generating XML output for class CasADi::SmoothChecker< OP_LT >
Generating XML output for class CasADi::SmoothChecker< OP_NE >
Generating XML output for class CasADi::SmoothChecker< OP_NOT >
Generating XML output for class CasADi::SmoothChecker< OP_OR >
Generating XML output for class CasADi::SmoothChecker< OP_SIGN >
Generating XML output for class CasADi::SnoptInternal
Generating XML output for class CasADi::SnoptSolver
Generating XML output for class CasADi::SOCPInputIOSchemeVector
Generating XML output for class CasADi::SOCPOutputIOSchemeVector
Generating XML output for class CasADi::SOCPQCQPInternal
Generating XML output for class CasADi::SOCPQCQPSolver
Generating XML output for class CasADi::SOCPSolver
Generating XML output for class CasADi::SOCPSolverInternal
Generating XML output for class CasADi::SOCPStructIOSchemeVector
Generating XML output for class CasADi::Solve
Generating XML output for class CasADi::SQICInternal
Generating XML output for class CasADi::SQICSolver
Generating XML output for class CasADi::SQPInternal
Generating XML output for class CasADi::SQPMethod
Generating XML output for class CasADi::StabilizedQPSolver
Generating XML output for class CasADi::StabilizedQPSolverInputIOSchemeVector
Generating XML output for class CasADi::StabilizedQPSolverInternal
Generating XML output for class CasADi::StabilizedSQICInternal
Generating XML output for class CasADi::StabilizedSQICSolver
Generating XML output for class CasADi::StabilizedSQPInternal
Generating XML output for class CasADi::StabilizedSQPMethod
Generating XML output for class CasADi::SubAssign
Generating XML output for class CasADi::SubMatrix
Generating XML output for class CasADi::SubRef
Generating XML output for class CasADi::SundialsIntegrator
Generating XML output for class CasADi::SundialsInternal
Generating XML output for class CasADi::SX
Generating XML output for class CasADi::SXFunction
Generating XML output for class CasADi::SXFunctionInternal
Generating XML output for class CasADi::SXNode
Generating XML output for class CasADi::SymbolicMX
Generating XML output for class CasADi::SymbolicNLP
Generating XML output for class CasADi::SymbolicOCP
Generating XML output for class CasADi::SymbolicQR
Generating XML output for class CasADi::SymbolicQRInternal
Generating XML output for class CasADi::SymbolicSX
Generating XML output for class CasADi::SXFunctionInternal::TapeEl
Generating XML output for class CasADi::Transpose
Generating XML output for class CasADi::UnaryMX
Generating XML output for class CasADi::UnaryOperation
Generating XML output for class CasADi::UnaryOperation< OP_ACOS >
Generating XML output for class CasADi::UnaryOperation< OP_ACOSH >
Generating XML output for clas/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind=0, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, int oind=0, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(int iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx.hpp:145: warning: The following parameters of CasADi::FX::jacobian(const std::string &iind, const std::string &oind, bool compact=false, bool symmetric=false) are not documented:
  parameter 'compact'
  parameter 'symmetric'
/home/casadibot/slaves/linuxbot/full/source/integration/integration_tools.hpp:35: warning: The following parameters of CasADi::collocationPoints(int order, const std::string &scheme="radau") are not documented:
  parameter 'order'
/home/casadibot/slaves/linuxbot/full/source/integration/integration_tools.hpp:35: warning: The following parameters of CasADi::collocationPointsL(int order, const std::string &scheme) are not documented:
  parameter 'order'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_tools.hpp:60: warning: argument 'a' of command @param is not found in the argument list of CasADi::numSample1D(FX &fx, const Matrix< double > &grid)
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_tools.hpp:60: warning: The following parameters of CasADi::numSample1D(FX &fx, const Matrix< double > &grid) are not documented:
  parameter 'grid'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_tools.hpp:72: warning: argument 'a' of command @param is not found in the argument list of CasADi::numSample1DT(FX &fx, const Matrix< double > &grid)
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_tools.hpp:72: warning: The following parameters of CasADi::numSample1DT(FX &fx, const Matrix< double > &grid) are not documented:
  parameter 'grid'
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_tools.hpp:82: warning: argument 'a' of command @param is not found in the argument list of CasADi::numSample2D(FX &fx, const Matrix< double > &grid)
/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/fx_tools.hpp:82: warning: The following parameters of CasADi::numSample2D(FX &fx, const Matrix< double > &grid) are not documented:
  parameter 'grid'
/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/matrix_tools.hpp:175: warning: The following parameters of CasADi::vertsplit(const Matrix< T > &v, const std::vector< int > &offset) are not documented:
  parameter 'v'
/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/matrix_tools.hpp:184: warning: The following parameters of CasADi::vertsplit(const Matrix< T > &v, int incr=1) are not documented:
  parameter 'v'
/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/matrix_tools.hpp:200: warning: argument 'output_offset' of command @param is not found in the argument list of CasADi::horzsplit(const Matrix< T > &v, const std::vector< int > &offset)
/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/matrix_tools.hpp:200: warning: The following parameters of CasADi::horzsplit(const Matrix< T > &v, const std::vector< int > &offset) are not documented:
  parameter 'v'
  parameter 'offset'
/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/matrix_tools.hpp:209: warning: The following parameters of CasADi::horzsplit(const Matrix< T > &v, int incr=1) are not documented:
  parameter 'v'
/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/sparsity_tools.hpp:88: warning: The following parameters of CasADi::sp_band(int n, int p) are not documented:
  parameter 'n'
/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/sparsity_tools.hpp:129: warning: The following parameters of CasADi::lowerSparsity(const CRSSparsity &a, bool includeDiagonal=true) are not documented:
  parameter 'a'
/home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx_tools.hpp:40: warning: The following parameters of CasADi::vertsplit(const MX &x, const std::vector< int > &output_offset) are not documented:
  parameter 'x'
/home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx_tools.hpp:48: warning: The following parameters of CasADi::vertsplit(const MX &x, int incr=1) are not documented:
  parameter 'x'
/home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx_tools.hpp:61: warning: The following parameters of CasADi::horzsplit(const MX &x, const std::vector< int > &output_offset) are not documented:
  parameter 'x'
/home/casadibot/slaves/linuxbot/full/source/symbolic/mx/mx_tools.hpp:69: warning: The following parameters of CasADi::horzsplit(const MX &x, int incr=1) are not documented:
  parameter 'x'
/home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx_tools.hpp:383: warning: Found unknown command `\parameter'
/home/casadibot/slaves/linuxbot/full/source/symbolic/sx/sx_tools.hpp:384: warning: Found unknown command `\paramater'
/home/casadibot/slaves/linuxbot/full/source/integration/integration_tools.hpp:48: warning: Found unknown command `\collPoint'
/home/casadibot/slaves/linuxbot/full/source/integration/integration_tools.hpp:48: warning: Found unknown command `\collPoint'
/home/casadibot/slaves/linuxbot/full/source/integration/integration_tools.hpp:100: warning: The following parameters of CasADi::implicitRK(FX &f, implicitFunctionCreator impl, const Dictionary &dict=Dictionary(), const MX &tf=1, int order=4, const std::string &scheme="radau", int ne=1) are not documented:
  parameter 'impl'
  parameter 'dict'
s CasADi::UnaryOperation< OP_ASIN >
Generating XML output for class CasADi::UnaryOperation< OP_ASINH >
Generating XML output for class CasADi::UnaryOperation< OP_ASSIGN >
Generating XML output for class CasADi::UnaryOperation< OP_ATAN >
Generating XML output for class CasADi::UnaryOperation< OP_ATANH >
Generating XML output for class CasADi::UnaryOperation< OP_CEIL >
Generating XML output for class CasADi::UnaryOperation< OP_COS >
Generating XML output for class CasADi::UnaryOperation< OP_COSH >
Generating XML output for class CasADi::UnaryOperation< OP_ERF >
Generating XML output for class CasADi::UnaryOperation< OP_ERFINV >
Generating XML output for class CasADi::UnaryOperation< OP_EXP >
Generating XML output for class CasADi::UnaryOperation< OP_FABS >
Generating XML output for class CasADi::UnaryOperation< OP_FLOOR >
Generating XML output for class CasADi::UnaryOperation< OP_INV >
Generating XML output for class CasADi::UnaryOperation< OP_LOG >
Generating XML output for class CasADi::UnaryOperation< OP_NEG >
Generating XML output for class CasADi::UnaryOperation< OP_NOT >
Generating XML output for class CasADi::UnaryOperation< OP_SIGN >
Generating XML output for class CasADi::UnaryOperation< OP_SIN >
Generating XML output for class CasADi::UnaryOperation< OP_SINH >
Generating XML output for class CasADi::UnaryOperation< OP_SQ >
Generating XML output for class CasADi::UnaryOperation< OP_SQRT >
Generating XML output for class CasADi::UnaryOperation< OP_TAN >
Generating XML output for class CasADi::UnaryOperation< OP_TANH >
Generating XML output for class CasADi::UnaryOperation< OP_TWICE >
Generating XML output for class CasADi::UnarySX
Generating XML output for class CasADi::SCPgenInternal::Var
Generating XML output for class CasADi::Variable
Generating XML output for class CasADi::VariableInternal
Generating XML output for class CasADi::Vertcat
Generating XML output for class CasADi::Vertsplit
Generating XML output for class CasADi::WeakRef
Generating XML output for class CasADi::WeakRefInternal
Generating XML output for class CasADi::WorhpInternal
Generating XML output for class CasADi::WorhpSolver
Generating XML output for class CasADi::XFunctionInternal
Generating XML output for class CasADi::XMLNode
Generating XML output for class CasADi::ZeroSX
Generating XML output for namespace CasADi
Generating XML output for namespace Ipopt
Generating XML output for namespace std
Generating XML output for file 01.dox
Generating XML output for file 02.dox
Generating XML output for file 03.dox
Generating XML output for file 04.dox
Generating XML output for file 05.dox
Generating XML output for file 06.dox
Generating XML output for file a0_schemes.hpp
Generating XML output for file acado_ocp_internal.cpp
Generating XML output for file acado_ocp_internal.hpp
Generating XML output for file all.hpp
Generating XML output for file assertion.cpp
Generating XML output for file symbolic/mx/assertion.hpp
Generating XML output for file documentation/examples/misc/assertion.hpp
Generating XML output for file autogenerated.cpp
Generating XML output for file b0_options.hpp
Generating XML output for file binary_mx.hpp
Generating XML output for file binary_mx_impl.hpp
Generating XML output for file binary_sx.hpp
Generating XML output for file c0_monitors.hpp
Generating XML output for file call_fx.cpp
Generating XML output for file call_fx.hpp
Generating XML output for file callback.hpp
Generating XML output for file casadi.hpp
Generating XML output for file casadi_calculus.hpp
Generating XML output for file casadi_exception.hpp
Generating XML output for file casadi_limits.hpp
Generating XML output for file casadi_math.hpp
Generating XML output for file casadi_meta.cpp
Generating XML output for file casadi_meta.hpp
Generating XML output for file casadi_options.cpp
Generating XML output for file casadi_options.hpp
Generating XML output for file casadi_types.hpp
Generating XML output for file code_generator.cpp
Generating XML output for file code_generator.hpp
Generating XML output for file coloring.hpp
Generating XML output for file constant_mx.cpp
Generating XML output for file constant_mx.hpp
Generating XML output for file constant_sx.hpp
Generating XML output for file control_simulator.cpp
Generating XML output for file control_simulator.hpp
Generating XML output for file control_simulator_internal.cpp
Generating XML output for file control_simulator_internal.hpp
Generating XML output for file controlsimulator.hpp
Generating XML output for file countNodes.hpp
Generating XML output for file cplex_internal.cpp
Generating XML output for file cplex_internal.hpp
Generating XML output for file cplex_solver.cpp
Generating XML output for file cplex_solver.hpp
Generating XML output for file createParent.hpp
Generating XML output for file crs_sparsity.cpp
Generating XML output for file crs_sparsity.hpp
Generating XML output for file crs_sparsity_internal.cpp
Generating XML output for file crs_sparsity_internal.hpp
Generating XML output for file csparse.cpp
Generating XML output for file csparse.hpp
Generating XML output for file csparse_cholesky.cpp
Generating XML output for file csparse_cholesky.hpp
Generating XML output for file csparse_cholesky_internal.cpp
Generating XML output for file csparse_cholesky_internal.hpp
Generating XML output for file csparse_internal.cpp
Generating XML output for file csparse_internal.hpp
Generating XML output for file ctemplate.cpp
Generating XML output for file custom_function.cpp
Generating XML output for file custom_function.hpp
Generating XML output for file custom_function_internal.cpp
Generating XML output for file custom_function_internal.hpp
Generating XML output for file customfunction.hpp
Generating XML output for file customfunction_c.hpp
Generating XML output for file cvodes_integrator.cpp
Generating XML output for file cvodes_integrator.hpp
Generating XML output for file cvodes_internal.cpp
Generating XML output for file cvodes_internal.hpp
Generating XML output for file d0_stats.hpp
Generating XML output for file determinant.cpp
Generating XML output for file determinant.hpp
Generating XML output for file direct_collocation.cpp
Generating XML output for file direct_collocation.hpp
Generating XML output for file direct_collocation_internal.cpp
Generating XML output for file direct_collocation_internal.hpp
Generating XML output for file direct_multiple_shooting.cpp
Generating XML output for file direct_multiple_shooting.hpp
Generating XML output for file direct_multiple_shooting_internal.cpp
Generating XML output for file direct_multiple_shooting_internal.hpp
Generating XML output for file direct_single_shooting.cpp
Generating XML output for file direct_single_shooting.hpp
Generating XML output for file direct_single_shooting_internal.cpp
Generating XML output for file direct_single_shooting_internal.hpp
Generating XML output for file dotdraw.hpp
Generating XML output for file dple_internal.cpp
Generating XML output for file dple_internal.hpp
Generating XML output for file dple_solver.cpp
Generating XML output for file dple_solver.hpp
Generating XML output for file dsdp_internal.cpp
Generating XML output for file dsdp_internal.hpp
Generating XML output for file dsdp_solver.cpp
Generating XML output for file dsdp_solver.hpp
Generating XML output for file dulmageMendelsohn.hpp
Generating XML output for file e0_diagram.hpp
Generating XML output for file exacthessian.hpp
Generating XML output for file expand.hpp
Generating XML output for file expression_tools.hpp
Generating XML output for file external_function.cpp
Generating XML output for file external_function.hpp
Generating XML output for file external_function_internal.cpp
Generating XML output for file external_function_internal.hpp
Generating XML output for file fixed_step_integrator.cpp
Generating XML output for file fixed_step_integrator.hpp
Generating XML output for file fixed_step_integrator_internal.cpp
Generating XML output for file fixed_step_integrator_internal.hpp
Generating XML output for file functor.cpp
Generating XML output for file functor.hpp
Generating XML output for file functor_internal.cpp
Generating XML output for file functor_internal.hpp
Generating XML output for file fx.cpp
Generating XML output for file fx.hpp
Generating XML output for file fx_internal.cpp
Generating XML output for file fx_internal.hpp
Generating XML output for file fx_tools.cpp
Generating XML output for file fx_tools.hpp
Generating XML output for file generateCode.hpp
Generating XML output for file generic_expression.hpp
Generating XML output for file generic_expression_tools.hpp
Generating XML output for file generic_integrator.cpp
Generating XML output for file generic_integrator.hpp
Generating XML output for file generic_integrator_internal.cpp
Generating XML output for file generic_integrator_internal.hpp
Generating XML output for file generic_matrix.hpp
Generating XML output for file generic_matrix_tools.hpp
Generating XML output for file generic_type.cpp
Generating XML output for file generic_type.hpp
Generating XML output for file generic_type_internal.hpp
Generating XML output for file getnonzeros.cpp
Generating XML output for file getnonzeros.hpp
Generating XML output for file idas.hpp
Generating XML output for file idas_integrator.cpp
Generating XML output for file idas_integrator.hpp
Generating XML output for file idas_internal.cpp
Generating XML output for file idas_internal.hpp
Generating XML output for file implicit_fixed_step_integrator.cpp
Generating XML output for file implicit_fixed_step_integrator.hpp
Generating XML output for file implicit_fixed_step_integrator_internal.cpp
Generating XML output for file implicit_fixed_step_integrator_internal.hpp
Generating XML output for file implicit_function.cpp
Generating XML output for file implicit_function.hpp
Generating XML output for file implicit_function_internal.cpp
Generating XML output for file implicit_function_internal.hpp
Generating XML output for file inner_prod.cpp
Generating XML output for file inner_prod.hpp
Generating XML output for file integration_tools.cpp
Generating XML output for file integration_tools.hpp
Generating XML output for file integrator.cpp
Generating XML output for file integrator.hpp
Generating XML output for file integrator_internal.cpp
Generating XML output for file integrator_internal.hpp
Generating XML output for file inverse.cpp
Generating XML output for file inverse.hpp
Generating XML output for file io_interface.hpp
Generating XML output for file io_scheme.cpp
Generating XML output for file io_scheme.hpp
Generating XML output for file io_scheme_internal.cpp
Generating XML output for file io_scheme_internal.hpp
Generating XML output for file io_scheme_vector.hpp
Generating XML output for file ipopt.hpp
Generating XML output for file ipopt_internal.cpp
Generating XML output for file ipopt_internal.hpp
Generating XML output for file ipopt_nlp.cpp
Generating XML output for file ipopt_nlp.hpp
Generating XML output for file ipopt_solver.cpp
Generating XML output for file ipopt_solver.hpp
Generating XML output for file irk_integrator.cpp
Generating XML output for file irk_integrator.hpp
Generating XML output for file irk_integrator_internal.cpp
Generating XML output for file irk_integrator_internal.hpp
Generating XML output for file jacSparsity.hpp
Generating XML output for file kinsol_internal.cpp
Generating XML output for file kinsol_internal.hpp
Generating XML output for file kinsol_solver.cpp
Generating XML output for file kinsol_solver.hpp
Generating XML output for file KinsolSolver.hpp
Generating XML output for file knitro_internal.cpp
Generating XML output for file knitro_internal.hpp
Generating XML output for file knitro_solver.cpp
Generating XML output for file knitro_solver.hpp
Generating XML output for file lapack_lu_dense.cpp
Generating XML output for file lapack_lu_dense.hpp
Generating XML output for file lapack_qr_dense.cpp
Generating XML output for file lapack_qr_dense.hpp
Generating XML output for file limitPrinting.hpp
Generating XML output for file limitPrinting_c.hpp
Generating XML output for file linear_solver.cpp
Generating XML output for file linear_solver.hpp
Generating XML output for file linear_solver_internal.cpp
Generating XML output for file linear_solver_internal.hpp
Generating XML output for file LinearSolver.hpp
Generating XML output for file lp_internal.cpp
Generating XML output for file lp_internal.hpp
Generating XML output for file lp_solver.cpp
Generating XML output for file lp_solver.hpp
Generating XML output for file main.dox
Generating XML output for file matrix.hpp
Generating XML output for file matrix_expand.hpp
Generating XML output for file matrix_impl.hpp
Generating XML output for file matrix_tools.cpp
Generating XML output for file matrix_tools.hpp
Generating XML output for file multiple_output.cpp
Generating XML output for file multiple_output.hpp
Generating XML output for file multiplication.hpp
Generating XML output for file multiplication_impl.hpp
Generating XML output for file mx.cpp
Generating XML output for file mx.hpp
Generating XML output for file mx_function.cpp
Generating XML output for file mx_function.hpp
Generating XML output for file mx_function_internal.cpp
Generating XML output for file mx_function_internal.hpp
Generating XML output for file mx_node.cpp
Generating XML output for file mx_node.hpp
Generating XML output for file mx_tools.cpp
Generating XML output for file mx_tools.hpp
Generating XML output for file newton_implicit_internal.cpp
Generating XML output for file newton_implicit_internal.hpp
Generating XML output for file newton_implicit_solver.cpp
Generating XML output for file newton_implicit_solver.hpp
Generating XML output for file NewtonImplicitSolver.hpp
Generating XML output for file nlp_implicit_internal.cpp
Generating XML output for file nlp_implicit_internal.hpp
Generating XML output for file nlp_implicit_solver.cpp
Generating XML output for file nlp_implicit_solver.hpp
Generating XML output for file nlp_qp_internal.cpp
Generating XML output for file nlp_qp_internal.hpp
Generating XML output for file nlp_qp_solver.cpp
Generating XML output for file nlp_qp_solver.hpp
Generating XML output for file nlp_solver.cpp
Generating XML output for file nlp_solver.hpp
Generating XML output for file nlp_solver_internal.cpp
Generating XML output for file nlp_solver_internal.hpp
Generating XML output for file NLPImplicitSolver.hpp
Generating XML output for file nonzeros.hpp
Generating XML output for file norm.cpp
Generating XML output for file norm.hpp
Generating XML output for file ocp_solver.cpp
Generating XML output for file ocp_solver.hpp
Generating XML output for file ocp_solver_internal.cpp
Generating XML output for file ocp_solver_internal.hpp
Generating XML output for file ocp_tools.cpp
Generating XML output for file ocp_tools.hpp
Generating XML output for file old_collocation_integrator.cpp
Generating XML output for file old_collocation_integrator.hpp
Generating XML output for file old_collocation_integrator_internal.cpp
Generating XML output for file old_collocation_integrator_internal.hpp
Generating XML output for file ooqp_internal.cpp
Generating XML output for file ooqp_internal.hpp
Generating XML output for file ooqp_solver.cpp
Generating XML output for file ooqp_solver.hpp
Generating XML output for file options_functionality.cpp
Generating XML output for file options_functionality.hpp
Generating XML output for file parallelizer.cpp
Generating XML output for file symbolic/fx/parallelizer.hpp
Generating XML output for file documentation/examples/FX/parallelizer.hpp
Generating XML output for file parallelizer_internal.cpp
Generating XML output for file parallelizer_internal.hpp
Generating XML output for file polynomial.cpp
Generating XML output for file polynomial.hpp
Generating XML output for file printable_object.cpp
Generating XML output for file printable_object.hpp
Generating XML output for file printme.hpp
Generating XML output for file profiling.cpp
Generating XML output for file profiling.hpp
Generating XML output for file psd_indef_dple_internal.cpp
Generating XML output for file psd_indef_dple_internal.hpp
Generating XML output for file psd_indef_dple_solver.cpp
Generating XML output for file psd_indef_dple_solver.hpp
Generating XML output for file qcqp_qp_internal.cpp
Generating XML output for file qcqp_qp_internal.hpp
Generating XML output for file qcqp_qp_solver.cpp
Generating XML output for file qcqp_qp_solver.hpp
Generating XML output for file qcqp_solver.cpp
Generating XML output for file qcqp_solver.hpp
Generating XML output for file qcqp_solver_internal.cpp
Generating XML output for file qcqp_solver_internal.hpp
Generating XML output for file qp_lp_internal.cpp
Generating XML output for file qp_lp_internal.hpp
Generating XML output for file qp_lp_solver.cpp
Generating XML output for file qp_lp_solver.hpp
Generating XML output for file qp_solver.cpp
Generating XML output for file qp_solver.hpp
Generating XML output for file qp_solver_internal.cpp
Generating XML output for file qp_solver_internal.hpp
Generating XML output for file qp_stabilizer.cpp
Generating XML output for file qp_stabilizer.hpp
Generating XML output for file qp_stabilizer_internal.cpp
Generating XML output for file qp_stabilizer_internal.hpp
Generating XML output for file qpoases_internal.cpp
Generating XML output for file qpoases_internal.hpp
Generating XML output for file qpoases_solver.cpp
Generating XML output for file qpoases_solver.hpp
Generating XML output for file range.hpp
Generating XML output for file reshape.cpp
Generating XML output for file reshape.hpp
Generating XML output for file rk_integrator.cpp
Generating XML output for file rk_integrator.hpp
Generating XML output for file rk_integrator_internal.cpp
Generating XML output for file rk_integrator_internal.hpp
Generating XML output for file runtime.hpp
Generating XML output for file schemes_helpers.hpp
Generating XML output for file schemes_metadata.cpp
Generating XML output for file schemes_metadata.hpp
Generating XML output for file scpgen.cpp
Generating XML output for file scpgen.hpp
Generating XML output for file scpgen_internal.cpp
Generating XML output for file scpgen_internal.hpp
Generating XML output for file sdp_sdqp_internal.cpp
Generating XML output for file sdp_sdqp_internal.hpp
Generating XML output for file sdp_sdqp_solver.cpp
Generating XML output for file sdp_sdqp_solver.hpp
Generating XML output for file sdp_socp_internal.cpp
Generating XML output for file sdp_socp_internal.hpp
Generating XML output for file sdp_socp_solver.cpp
Generating XML output for file sdp_socp_solver.hpp
Generating XML output for file sdp_solver.cpp
Generating XML output for file sdp_solver.hpp
Generating XML output for file sdp_solver_internal.cpp
Generating XML output for file sdp_solver_internal.hpp
Generating XML output for file sdqp_solver.cpp
Generating XML output for file sdqp_solver.hpp
Generating XML output for file sdqp_solver_internal.cpp
Generating XML output for file sdqp_solver_internal.hpp
Generating XML output for file set_sparse.cpp
Generating XML output for file set_sparse.hpp
Generating XML output for file setnonzeros.hpp
Generating XML output for file setnonzeros_impl.hpp
Generating XML output for file shared_object.cpp
Generating XML output for file shared_object.hpp
Generating XML output for file simple_indef_dple_internal.cpp
Generating XML output for file simple_indef_dple_internal.hpp
Generating XML output for file simple_indef_dple_solver.cpp
Generating XML output for file simple_indef_dple_solver.hpp
Generating XML output for file simulator.cpp
Generating XML output for file symbolic/fx/simulator.hpp
Generating XML output for file documentation/examples/integrators/simulator.hpp
Generating XML output for file simulator_internal.cpp
Generating XML output for file simulator_internal.hpp
Generating XML output for file slice.cpp
Generating XML output for file slice.hpp
Generating XML output for file slicot_tools.cpp
Generating XML output for file slicot_tools.hpp
Generating XML output for file snopt_internal.cpp
Generating XML output for file snopt_internal.hpp
Generating XML output for file snopt_solver.cpp
Generating XML output for file snopt_solver.hpp
Generating XML output for file socp_qcqp_internal.cpp
Generating XML output for file socp_qcqp_internal.hpp
Generating XML output for file socp_qcqp_solver.cpp
Generating XML output for file socp_qcqp_solver.hpp
Generating XML output for file socp_solver.cpp
Generating XML output for file socp_solver.hpp
Generating XML output for file socp_solver_internal.cpp
Generating XML output for file socp_solver_internal.hpp
Generating XML output for file solve.hpp
Generating XML output for file solve_impl.hpp
Generating XML output for file sparsity_tools.cpp
Generating XML output for file sparsity_tools.hpp
Generating XML output for file sqic_internal.cpp
Generating XML output for file sqic_internal.hpp
Generating XML output for file sqic_solver.cpp
Generating XML output for file sqic_solver.hpp
Generating XML output for file sqp_internal.cpp
Generating XML output for file sqp_internal.hpp
Generating XML output for file sqp_method.cpp
Generating XML output for file sqp_method.hpp
Generating XML output for file ssym.hpp
Generating XML output for file stabilized_qp_solver.cpp
Generating XML output for file stabilized_qp_solver.hpp
Generating XML output for file stabilized_qp_solver_internal.cpp
Generating XML output for file stabilized_qp_solver_internal.hpp
Generating XML output for file stabilized_sqic_internal.cpp
Generating XML output for file stabilized_sqic_internal.hpp
Generating XML output for file stabilized_sqic_solver.cpp
Generating XML output for file stabilized_sqic_solver.hpp
Generating XML output for file stabilized_sqp_internal.cpp
Generating XML output for file stabilized_sqp_internal.hpp
Generating XML output for file stabilized_sqp_method.cpp
Generating XML output for file stabilized_sqp_method.hpp
Generating XML output for file stl_vector_tools.cpp
Generating XML output for file stl_vector_tools.hpp
Generating XML output for file stronglyConnectedComponents.hpp
Generating XML output for file subassign.cpp
Generating XML output for file subassign.hpp
Generating XML output for file submatrix.hpp
Generating XML output for file subref.cpp
Generating XML output for file subref.hpp
Generating XML output for file sundials_integrator.cpp
Generating XML output for file sundials_integrator.hpp
Generating XML output for file sundials_internal.cpp
Generating XML output for file sundials_internal.hpp
Generating XML output for file sx.cpp
Generating XML output for file sx.hpp
Generating XML output for file sx_function.cpp
Generating XML output for file sx_function.hpp
Generating XML output for file sx_function_internal.cpp
Generating XML output for file sx_function_internal.hpp
Generating XML output for file sx_node.cpp
Generating XML output for file sx_node.hpp
Generating XML output for file sx_tools.cpp
Generating XML output for file sx_tools.hpp
Generating XML output for file SXaddition.hpp
Generating XML output for file SXFunction_constr_oct.hpp
Generating XML output for file SXFunction_constr_py.hpp
Generating XML output for file symbolic_mx.cpp
Generating XML output for file symbolic_mx.hpp
Generating XML output for file symbolic_nlp.cpp
Generating XML output for file symbolic_nlp.hpp
Generating XML output for file symbolic_ocp.cpp
Generating XML output for file symbolic_ocp.hpp
Generating XML output for file symbolic_qr.cpp
Generating XML output for file symbolic_qr.hpp
Generating XML output for file symbolic_qr_internal.cpp
Generating XML output for file symbolic_qr_internal.hpp
Generating XML output for file symbolic_sx.hpp
Generating XML output for file symbolicsubstitution.hpp
Generating XML output for file tolerance.hpp
Generating XML output for file transpose.cpp
Generating XML output for file transpose.hpp
Generating XML output for file unary_mx.cpp
Generating XML output for file unary_mx.hpp
Generating XML output for file unary_sx.hpp
Generating XML output for file variable.cpp
Generating XML output for file variable.hpp
Generating XML output for file variable_internal.cpp
Generating XML output for file variable_internal.hpp
Generating XML output for file variable_tools.cpp
Generating XML output for file variable_tools.hpp
Generating XML output for file veccat.hpp
Generating XML output for file vertcat.cpp
Generating XML output for file vertcat.hpp
Generating XML output for file vertsplit.cpp
Generating XML output for file vertsplit.hpp
Generating XML output for file weak_ref.cpp
Generating XML output for file weak_ref.hpp
Generating XML output for file worhp_internal.cpp
Generating XML output for file worhp_internal.hpp
Generating XML output for file worhp_solver.cpp
Generating XML output for file worhp_solver.hpp
Generating XML output for file wsnopt.hpp
Generating XML output for file wsqic.cpp
Generating XML output for file wsqic.hpp
Generating XML output for file x_function_internal.hpp
Generating XML output for file xfunction_tools.cpp
Generating XML output for file xfunction_tools.hpp
Generating XML output for file xml_node.cpp
Generating XML output for file xml_node.hpp
Generating XML output for group ImplicitFunction_doc
Generating XML output for group DAE_doc
Generating XML output for group LinearSolver_doc
Generating XML output for group LPSolver_doc
Generating XML output for group NLPSolver_doc
Generating XML output for group QCQPSolver_doc
Generating XML output for group QPSolver_doc
Generating XML output for group SDPSolver_doc
Generating XML output for group SDQPSolver_doc
Generating XML output for group SOCPSolver_doc
Generating XML output for group StabilizedQPSolver_doc
Generating XML output for group IdasIntegrator_doc
Generating XML output for group DPLE_doc
Generating XML output for group scheme_IntegratorOutput
Generating XML output for group scheme_QCQPSolverInput
Generating XML output for group scheme_HessLagOutput
Generating XML output for group scheme_LinsolInput
Generating XML output for group scheme_SOCPOutput
Generating XML output for group scheme_NLPSolverOutput
Generating XML output for group scheme_SDPInput
Generating XML output for group scheme_LPSolverInput
Generating XML output for group scheme_RDAEInput
Generating XML output for group scheme_DPLEInput
Generating XML output for group scheme_NLPOutput
Generating XML output for group scheme_SOCPInput
Generating XML output for group scheme_SDPOutput
Generating XML output for group scheme_NLPSolverInput
Generating XML output for group scheme_DAEInput
Generating XML output for group scheme_DAEOutput
Generating XML output for group scheme_InputOutputScheme
Generating XML output for group scheme_StabilizedQPSolverInput
Generating XML output for group scheme_GradFInput
Generating XML output for group scheme_LPSolverOutput
Generating XML output for group scheme_GradFOutput
Generating XML output for group scheme_SDQPInput
Generating XML output for group scheme_OCPInput
Generating XML output for group scheme_QCQPSolverOutput
Generating XML output for group scheme_MayerInput
Generating XML output for group scheme_ControlledDAEInput
Generating XML output for group scheme_NLPInput
Generating XML output for group scheme_IntegratorInput
Generating XML output for group scheme_QPSolverInput
Generating XML output for group scheme_OCPOutput
Generating XML output for group scheme_RDAEOutput
Generating XML output for group scheme_JacGOutput
Generating XML output for group scheme_LinsolOutput
Generating XML output for group scheme_SDQPOutput
Generating XML output for group scheme_ControlSimulatorInput
Generating XML output for group scheme_JacGInput
Generating XML output for group scheme_DPLEOutput
Generating XML output for group scheme_HessLagInput
Generating XML output for group scheme_QPSolverOutput
Generating XML output for page chapter1
Generating XML output for page chapter2
Generating XML output for page chapter3
Generating XML output for page chapter4
Generating XML output for page chapter5
Generating XML output for page chapter6
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/interfaces/acado/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/documentation/examples/algebra/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/control/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/convex_programming/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/interfaces/cplex/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/interfaces/csparse/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/documentation/examples/ctemplate/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/interfaces/dsdp/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/documentation/examples/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/documentation/api-doc/extra/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/documentation/examples/FX/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/symbolic/fx/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/integration/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/documentation/examples/integrators/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/interfaces/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/interfaces/ipopt/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/interfaces/knitro/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/interfaces/lapack/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/documentation/examples/matrix/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/documentation/examples/misc/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/documentation/examples/MX/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/symbolic/mx/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/interfaces/ooqp/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/optimal_control/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/interfaces/qpoases/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/symbolic/runtime/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/interfaces/slicot/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/interfaces/snopt/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/documentation/examples/solvers/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/interfaces/sqic/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/interfaces/sundials/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/documentation/examples/SX/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/symbolic/sx/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/symbolic/
Generate XML output for dir /home/casadibot/slaves/linuxbot/full/source/interfaces/worhp/
Generating XML output for example algebra/LinearSolver.py
Generating XML output for example FX/customfunction.py
Generating XML output for example FX/customfunction_c.cc
Generating XML output for example FX/expand.py
Generating XML output for example FX/parallelizer.py
Generating XML output for example integrators/controlsimulator.py
Generating XML output for example integrators/idas.py
Generating XML output for example integrators/simulator.py
Generating XML output for example integrators/tolerance.py
Generating XML output for example matrix/coloring.py
Generating XML output for example matrix/dulmageMendelsohn.py
Generating XML output for example matrix/stronglyConnectedComponents.py
Generating XML output for example misc/all.cc
Generating XML output for example misc/assertion.py
Generating XML output for example misc/dotdraw.py
Generating XML output for example misc/limitPrinting.py
Generating XML output for example misc/limitPrinting_c.cc
Generating XML output for example misc/printme.py
Generating XML output for example misc/range.cc
Generating XML output for example MX/createParent.py
Generating XML output for example MX/matrix_expand.py
Generating XML output for example MX/veccat.py
Generating XML output for example solvers/callback.py
Generating XML output for example solvers/exacthessian.py
Generating XML output for example solvers/ipopt.py
Generating XML output for example solvers/KinsolSolver.py
Generating XML output for example solvers/NewtonImplicitSolver.py
Generating XML output for example solvers/NLPImplicitSolver.py
Generating XML output for example SX/countNodes.py
Generating XML output for example SX/generateCode.py
Generating XML output for example SX/jacSparsity.py
Generating XML output for example SX/ssym.py
Generating XML output for example SX/SXaddition.cc
Generating XML output for example SX/SXFunction_constr_oct.m
Generating XML output for example SX/SXFunction_constr_py.py
Generating XML output for example SX/symbolicsubstitution.py
Generating search index
Running dot...
lookup cache used 58554/65536 hits=1290079 misses=59136
finished...
cp style/casadi.png html/casadi.png
find -name *-example.html | xargs perl -n -i~ -w -e 'print unless /<div class="line"><span class="comment">#[^\!].*?\/span>\n?/;'
find -name *-example.html | xargs perl -p -i~ -w -e 's/<span class="comment">#[^\!].*?\/span>\n?//g;'
cd ../examples && make
make[1]: Entering directory `/home/casadibot/slaves/linuxbot/full/source/documentation/examples'
make[1]: Nothing to be done for `all'.
make[1]: Leaving directory `/home/casadibot/slaves/linuxbot/full/source/documentation/examples'
cd ../documents && make
make[1]: Entering directory `/home/casadibot/slaves/linuxbot/full/source/documentation/documents'
make[1]: Nothing to be done for `all'.
make[1]: Leaving directory `/home/casadibot/slaves/linuxbot/full/source/documentation/documents'
cd ../tutorials/python && python make_tutorials.py
Running python script /home/casadibot/slaves/linuxbot/full/source/documentation/tutorials/python/temp.py:

(Matrix<SX>(
[[Y_0,  Y_1 ]
 [Y_2,  Y_3 ]]
),)

Outputing report to /home/casadibot/slaves/linuxbot/full/source/documentation/tutorials/python/temp.pdf
Compiling document to pdf
Ran script in 0.43s
Running python script /home/casadibot/slaves/linuxbot/full/source/documentation/tutorials/python/temp.py:

Matrix<double>(rows = 3, cols = 4, nnz = 0)

Matrix<double>(rows = 3, cols = 4, nnz = 3):
[0,1] -> 3
[0,2] -> 2.3
[2,1] -> 8


row offsets:  [4](0,2,2,3)

columns:  [3](1,2,1)

nonzeros:  [3](3,2.3,8)

[3.0, 2.3, 8.0]

(3.0, 2.3, 8.0)

[[ 0.   3.   2.3  0. ]
 [ 0.   0.   0.   0. ]
 [ 0.   8.   0.   0. ]]

[[ 0.   3.   2.3  0. ]
 [ 0.   0.   0.   0. ]
 [ 0.   8.   0.   0. ]]

[[ 0.   3.   2.3  0. ]
 [ 0.   0.   0.   0. ]
 [ 0.   8.   0.   0. ]]

[[ 0.   3.   2.3  0. ]
 [ 0.   0.   0.   0. ]
 [ 0.   8.   0.   0. ]]

  (0, 1)	3.0
  (0, 2)	2.3
  (2, 1)	8.0

Outputing report to /home/casadibot/slaves/linuxbot/full/source/documentation/tutorials/python/temp.pdf
Compiling document to pdf
Ran script in 0.56s
Running python script /home/casadibot/slaves/linuxbot/full/source/documentation/tutorials/python/temp.py:

x

x[0]
x[1]
x[2]
x[3]
x[4]
x[5]

x[0,0] = x[0]
x[0,1] = x[1]
x[0,2] = x[2]
x[1,0] = x[3]
x[1,1] = x[4]
x[1,2] = x[5]

x[4]

x[3]

||x||_2

(Const<0>(2x2: dense)+mul(x,y''))

Matrix<double>(rows = 2, cols = 2):
[[1,  42 ]
 [4,  96 ]]


[[ 10.  51.]
 [ 14.  66.]]

Matrix<double>(rows = 2, cols = 3):
[[1,  2,  3 ]
 [4,  5,  6 ]]


(Const<0>(2x2: dense)+mul(Matrix<double>(rows = 2, cols = 3):
[[1,  2,  3 ]
 [4,  5,  6 ]]
,Matrix<double>(rows = 2, cols = 3):
[[1,  2,  3 ]
 [4,  5,  6 ]]
'))

Matrix<double>(rows = 1, cols = 3):
[[1,  2,  3 ]]


[1,2,3]

Matrix<double>(rows = 2, cols = 3):
[[1,  2,  3 ]
 [4,  5,  6 ]]


(x[0] = 5)

Outputing report to /home/casadibot/slaves/linuxbot/full/source/documentation/tutorials/python/temp.pdf
Compiling document to pdf
Ran script in 0.61s
Running python script /home/casadibot/slaves/linuxbot/full/source/documentation/tutorials/python/temp.py:

(sin(sq(x))+sq(x))

1 -> 1

(Matrix<SX>(x),) <type 'tuple'>

(Matrix<SX>((sin(sq(x))+sq(x))),) <type 'tuple'>

3.2432

<class 'casadi.casadi.DMatrix'>

9.41212

(Matrix<SX>((sin(sq(sq(x)))+sq(sq(x)))),)

(Matrix<SX>(3.2432),)

((x+x)*(1+cos(sq(x))))

2 -> 2

[Matrix<double>(6), Matrix<double>(5)]

[[Matrix<SX>(y), Matrix<SX>(x)], [Matrix<SX>(1), Matrix<SX>(1)]]

(Matrix<SX>(((a*x)+b)),)

(Matrix<SX>((a+b)),)

(Matrix<SX>(((c*x)+d)),)

(Matrix<SX>(((nan*c)+d)),)

(Matrix<SX>(((a*x)+b)),)

(Matrix<SX>(((c*x)+d)),)

1 -> 1

[6,5]

Matrix<SX>(rows = 2, cols = 2):
[[y,  1 ]
 [x,  1 ]]


[33,13]

Matrix<SX>(rows = 2, cols = 2):
[[(x_0*y_0),  (x_1*y_1) ]
 [(x_2*y_2),  (x_3*y_3) ]]


2 -> 1

(Matrix<SX>(
[[(x_0*y_0),  (x_1*y_1) ]
 [(x_2*y_2),  (x_3*y_3) ]]
),)

Matrix<double>(rows = 2, cols = 2):
[[4,  10 ]
 [18,  28 ]]


Matrix<SX>(rows = 4, cols = 4, nnz = 4):
[0,0] -> y_0
[1,1] -> y_1
[2,2] -> y_2
[3,3] -> y_3


Matrix<SX>(rows = 4, cols = 4, nnz = 4):
[0,0] -> x_0
[1,1] -> x_1
[2,2] -> x_2
[3,3] -> x_3


12

<class 'casadi.casadi.SXMatrix'>

(Matrix<SX>(
[[(x_0*y_0),  (x_1*y_1) ]
 [(x_2*y_2),  (x_3*y_3) ]]
), Matrix<SX>(
[[(x_0+y_0),  (x_1+y_1) ]
 [(x_2+y_2),  (x_3+y_3) ]]
))

<type 'tuple'>

<class 'casadi.casadi.SXMatrix'>

<class 'casadi.casadi.SXMatrix'>

<class 'casadi.casadi.SXMatrix'>

(Matrix<SX>(
[[(x_0+y_0),  (x_1+y_1) ]
 [(x_2+y_2),  (x_3+y_3) ]]
),)

<type 'tuple'>

<class 'casadi.casadi.SXMatrix'>

<class 'casadi.casadi.SXMatrix'>

Outputing report to /home/casadibot/slaves/linuxbot/full/source/documentation/tutorials/python/temp.pdf
Compiling document to pdf
Ran script in 0.91s
Running python script /home/casadibot/slaves/linuxbot/full/source/documentation/tutorials/python/temp.py:

(Matrix<SX>(sq(w)),)

(Matrix<SX>(sq(w)),)

(Matrix<SX>(sq(w)),)

(Matrix<SX>(sq(w)),)

(Matrix<SX>(sq(x)),)

Outputing report to /home/casadibot/slaves/linuxbot/full/source/documentation/tutorials/python/temp.pdf
Compiling document to pdf
Ran script in 0.49s
Running python script /home/casadibot/slaves/linuxbot/full/source/documentation/tutorials/python/temp.py:

<class 'casadi.casadi.SX'>

z

5

<class 'casadi.casadi.SX'>

(x+y)

((2*(x+y))+x)

(2*(x+y))

None

12

0

x

object address before: 35306576

(2*(x+y))

object address after: 35306960

(2*x)

(x+y)

((2*x)+y)

sq(x)

sq(w)

sq(x)

<class 'casadi.casadi.SX'>

(((0<x)?-10:0)+((!(0<x))?10:0))

Outputing report to /home/casadibot/slaves/linuxbot/full/source/documentation/tutorials/python/temp.pdf
Compiling document to pdf
Ran script in 0.66s
Running python script /home/casadibot/slaves/linuxbot/full/source/documentation/tutorials/python/temp.py:

True

4 -> 4

Here goes figure temp_pyreport_0.pdf

0.0

Here goes figure temp_pyreport_1.pdf

Here goes figure temp_pyreport_2.pdf

Here goes figure temp_pyreport_3.pdf

[[-2.54395395]
 [-0.43932676]]

[[-0.25397819]
 [ 1.39637624]]

Here goes figure temp_pyreport_4.pdf

Outputing report to /home/casadibot/slaves/linuxbot/full/source/documentation/tutorials/python/temp.pdf
<string>:4: (ERROR/3) Unexpected indentation.
Error reading rst on literate comment line 
falling back to plain text
Compiling document to pdf
Ran script in 1.86s
Running python script /home/casadibot/slaves/linuxbot/full/source/documentation/tutorials/python/temp.py:

Couldn't import dot_parser, loading of dot files will not be possible.

ssym with following structure:
Structure with total size 3.
Structure holding 3 entries.
  Order: ['x', 'y', 'z']
  y = 1-by-1 (dense)
  x = 1-by-1 (dense)
  z = 1-by-1 (dense)


y

[x,y,z]

3 = (3, 1)

[x_0,x_1,x_2]

Matrix<SX>(rows = 2, cols = 2):
[[y_0,  y_1 ]
 [y_2,  y_3 ]]


Matrix<SX>(rows = 2, cols = 2, nnz = 3):
[0,0] -> z_0
[1,0] -> z_1
[1,1] -> z_2


[x_0,x_1,x_2,y_0,y_1,y_2,y_3,z_0,z_1,z_2]

[Matrix<SX>(w_0), Matrix<SX>(w_1)]

[[Matrix<SX>(v_0_0), Matrix<SX>(v_0_1), Matrix<SX>(v_0_2)], [Matrix<SX>(v_1_0), Matrix<SX>(v_1_1), Matrix<SX>(v_1_2)]]

0 [w,0,0]
1 [w,1,0]
2 [v,0,0,0]
3 [v,0,1,0]
4 [v,0,2,0]
5 [v,1,0,0]
6 [v,1,1,0]
7 [v,1,2,0]

0 [a,0]
1 [w,0,0]
2 [v,0,0,0]
3 [v,0,1,0]
4 [v,0,2,0]
5 [w,1,0]
6 [v,1,0,0]
7 [v,1,1,0]
8 [v,1,2,0]
9 [b,0]

94

X_0_0_x

[Matrix<SX>(X_0_0_x), Matrix<SX>(X_1_0_x), Matrix<SX>(X_2_0_x), Matrix<SX>(X_3_0_x), Matrix<SX>(X_4_0_x)]

[0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]

[0,0,0,0,0,0,0,0,0,0,0,0,0,12,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0]

[13]

12

('X', 0, 2, 'y', 0)

[X,0,2,y,0]

Oops: 'ssymStruct' object does not support item assignment

[sq(x),(y*x),(-q_0),(-q_1),(-q_2),(-q_3)]

[sq(x),(x*y),(-q_0),(-q_1),(-q_2),(-q_3)]

msym with following structure:
Structure with total size 94.
Structure holding 2 entries.
  Order: ['X', 'U']
  X = repeated([5, 3]): {y: 1-by-1 (dense),x: 1-by-1 (dense),q: 4-by-1 (dense)}
  U = repeated([4]): 1-by-1 (dense)


V

(94, 1)

V[13]

[x,y,quaternion_0,quaternion_1,quaternion_2,quaternion_3]

[[Matrix<double>(0), Matrix<double>(0), Matrix<double>(0)], [Matrix<double>(0), Matrix<double>(0), Matrix<double>(0)], [Matrix<double>(0), Matrix<double>(0), Matrix<double>(0)], [Matrix<double>(0), Matrix<double>(0), Matrix<double>(0)], [Matrix<double>(0), Matrix<double>(0), Matrix<double>(0)]]

[[Matrix<double>(0), Matrix<double>(1), Matrix<double>(2)], [Matrix<double>(0), Matrix<double>(1), Matrix<double>(2)], [Matrix<double>(0), Matrix<double>(1), Matrix<double>(2)], [Matrix<double>(0), Matrix<double>(1), Matrix<double>(2)], [Matrix<double>(0), Matrix<double>(1), Matrix<double>(2)]]

[Matrix<double>(
[[0,  1,  2 ]]
), Matrix<double>(
[[0,  1,  2 ]]
), Matrix<double>(
[[0,  1,  2 ]]
), Matrix<double>(
[[0,  1,  2 ]]
), Matrix<double>(
[[0,  1,  2 ]]
)]

Matrix<double>(rows = 5, cols = 3):
[[0,  1,  2 ]
 [0,  1,  2 ]
 [0,  1,  2 ]
 [0,  1,  2 ]
 [0,  1,  2 ]]


Matrix<double>(rows = 5, cols = 3):
[[0,  1,  2 ]
 [0,  1,  2 ]
 [0,  1,  2 ]
 [0,  1,  2 ]
 [0,  1,  2 ]]


[{'y': Matrix<double>(9), 'x': Matrix<double>(0), 'q': Matrix<double>([1,0,0,0])}, {'y': Matrix<double>(9), 'x': Matrix<double>(0), 'q': Matrix<double>([1,0,0,0])}, {'y': Matrix<double>(9), 'x': Matrix<double>(0), 'q': Matrix<double>([1,0,0,0])}, {'y': Matrix<double>(9), 'x': Matrix<double>(0), 'q': Matrix<double>([1,0,0,0])}, {'y': Matrix<double>(9), 'x': Matrix<double>(0), 'q': Matrix<double>([1,0,0,0])}]

[[Matrix<SX>(X_0_0_x), Matrix<SX>(X_0_1_x)], [Matrix<SX>(X_1_0_x), Matrix<SX>(X_1_1_x)]]

[[Matrix<SX>(X_0_0_x), Matrix<SX>(X_0_0_y)], [Matrix<SX>(X_1_0_x), Matrix<SX>(X_1_0_y)]]

{'X': [[{'y': Matrix<double>(9), 'x': Matrix<double>(0), 'q': Matrix<double>([1,0,0,0])}, {'y': Matrix<double>(0), 'x': Matrix<double>(1), 'q': Matrix<double>([1,0,0,0])}, {'y': Matrix<double>(12), 'x': Matrix<double>(2), 'q': Matrix<double>([1,0,0,0])}], [{'y': Matrix<double>(9), 'x': Matrix<double>(0), 'q': Matrix<double>([1,0,0,0])}, {'y': Matrix<double>(0), 'x': Matrix<double>(1), 'q': Matrix<double>([1,0,0,0])}, {'y': Matrix<double>(0), 'x': Matrix<double>(2), 'q': Matrix<double>([1,0,0,0])}], [{'y': Matrix<double>(9), 'x': Matrix<double>(0), 'q': Matrix<double>([1,0,0,0])}, {'y': Matrix<double>(0), 'x': Matrix<double>(1), 'q': Matrix<double>([1,0,0,0])}, {'y': Matrix<double>(0), 'x': Matrix<double>(2), 'q': Matrix<double>([1,0,0,0])}], [{'y': Matrix<double>(9), 'x': Matrix<double>(0), 'q': Matrix<double>([1,0,0,0])}, {'y': Matrix<double>(0), 'x': Matrix<double>(1), 'q': Matrix<double>([1,0,0,0])}, {'y': Matrix<double>(0), 'x': Matrix<double>(2), 'q': Matrix<double>([1,0,0,0])}], [{'y': Matrix<double>(9), 'x': Matrix<double>(0), 'q': Matrix<double>([1,0,0,0])}, {'y': Matrix<double>(0), 'x': Matrix<double>(1), 'q': Matrix<double>([1,0,0,0])}, {'y': Matrix<double>(0), 'x': Matrix<double>(2), 'q': Matrix<double>([1,0,0,0])}]], 'U': [Matrix<double>(0), Matrix<double>(0), Matrix<double>(0), Matrix<double>(0)]}

[[Matrix<double>(0), Matrix<double>(9), Matrix<double>([1,0,0,0])], [Matrix<double>(0), Matrix<double>(9), Matrix<double>([1,0,0,0])], [Matrix<double>(0), Matrix<double>(9), Matrix<double>([1,0,0,0])], [Matrix<double>(0), Matrix<double>(9), Matrix<double>([1,0,0,0])], [Matrix<double>(0), Matrix<double>(9), Matrix<double>([1,0,0,0])]]

[0,9,1,0,0,0]

Matrix<double>(rows = 5, cols = 3):
[[1,  1,  1 ]
 [1,  1,  1 ]
 [1,  1,  1 ]
 [1,  1,  1 ]
 [1,  1,  1 ]]


Matrix<double>(rows = 5, cols = 3):
[[1,  1,  1 ]
 [1,  1,  1 ]
 [1,  1,  1 ]
 [1,  1,  1 ]
 [1,  1,  1 ]]


Matrix<SX>(rows = 4, cols = 4):
[[P_0_0,  P_0_1,  P_0_2,  P_0_3 ]
 [P_0_4,  P_0_5,  P_0_6,  P_0_7 ]
 [P_0_8,  P_0_9,  P_0_10,  P_0_11 ]
 [P_0_12,  P_0_13,  P_0_14,  P_0_15 ]]


Matrix<SX>(rows = 2, cols = 2):
[[P_0_0,  P_0_1 ]
 [P_0_4,  P_0_5 ]]


Matrix<SX>(rows = 2, cols = 2):
[[P_0_10,  P_0_11 ]
 [P_0_14,  P_0_15 ]]


Matrix<SX>(rows = 2, cols = 2):
[[P_0_10,  P_0_11 ]
 [P_0_14,  P_0_15 ]]


Matrix<double>(rows = 8, cols = 3):
[[0,  0,  0 ]
 [1,  0,  0 ]
 [2,  0,  0 ]
 [3,  0,  0 ]
 [4,  0,  0 ]
 [5,  0,  0 ]
 [6,  0,  0 ]
 [7,  2,  3 ]]


{'y': Matrix<double>(0), 'x': Matrix<double>(5), 'z': Matrix<double>(0)}

Matrix<double>(rows = 3, cols = 3):
[[0,  2,  0 ]
 [3,  0,  0 ]
 [0,  0,  0 ]]


prefix( ('t',),Mutable DMatrix ({t: 3-by-3 (dense)}))

Matrix<double>(rows = 3, cols = 3):
[[0,  2,  0 ]
 [3,  0,  0 ]
 [0,  0,  0 ]]


Matrix<double>(rows = 6, cols = 3):
[[0,  2,  0 ]
 [3,  0,  0 ]
 [0,  0,  0 ]
 [1,  1,  1 ]
 [3,  1,  1 ]
 [1,  1,  1 ]]


Outputing report to /home/casadibot/slaves/linuxbot/full/source/documentation/tutorials/python/temp.pdf
Compiling document to pdf
Ran script in 1.64s
Running python script /home/casadibot/slaves/linuxbot/full/source/documentation/tutorials/python/temp.py:

[[ 3.5]]

"Option name" [type] = value
> "accept_after_max_steps"          [OT_INTEGER] (not set)
     "Accept a trial point after maximal this number of steps. (see IPOPT documentation)"
> "accept_every_trial_step"          [OT_STRING] (not set)
     "Always accept the first trial step. (see IPOPT documentation)"
> "acceptable_compl_inf_tol"          [OT_REAL] (not set)
     ""Acceptance" threshold for the complementarity conditions. (see IPOPT documentation)"
> "acceptable_constr_viol_tol"          [OT_REAL] (not set)
     ""Acceptance" threshold for the constraint violation. (see IPOPT documentation)"
> "acceptable_dual_inf_tol"          [OT_REAL] (not set)
     ""Acceptance" threshold for the dual infeasibility. (see IPOPT documentation)"
> "acceptable_iter"          [OT_INTEGER] (not set)
     "Number of "acceptable" iterates before triggering termination. (see IPOPT documentation)"
> "acceptable_obj_change_tol"          [OT_REAL] (not set)
     ""Acceptance" stopping criterion based on objective function change. (see IPOPT documentation)"
> "acceptable_tol"          [OT_REAL] (not set)
     ""Acceptable" convergence tolerance (relative). (see IPOPT documentation)"
> "ad_mode"          [OT_STRING] = automatic
     "How to calculate the Jacobians."
     Allowed values:  'forward' 'reverse' 'automatic'
> "adaptive_mu_globalization"          [OT_STRING] (not set)
     "Globalization strategy for the adaptive mu selection mode. (see IPOPT documentation)"
> "adaptive_mu_kkt_norm_type"          [OT_STRING] (not set)
     "Norm used for the KKT error in the adaptive mu globalization strategies. (see IPOPT documentation)"
> "adaptive_mu_kkterror_red_fact"          [OT_REAL] (not set)
     "Sufficient decrease factor for "kkt-error" globalization strategy. (see IPOPT documentation)"
> "adaptive_mu_kkterror_red_iters"          [OT_INTEGER] (not set)
     "Maximum number of iterations requiring sufficient progress. (see IPOPT documentation)"
> "adaptive_mu_monotone_init_factor"          [OT_REAL] (not set)
     "Determines the initial value of the barrier parameter when switching to the monotone mode. (see IPOPT documentation)"
> "adaptive_mu_restore_previous_iterate"          [OT_STRING] (not set)
     "Indicates if the previous iterate should be restored if the monotone mode is entered. (see IPOPT documentation)"
> "adaptive_mu_safeguard_factor"          [OT_REAL] (not set)
     " (see IPOPT documentation)"
> "alpha_for_y"          [OT_STRING] (not set)
     "Method to determine the step size for constraint multipliers. (see IPOPT documentation)"
> "alpha_for_y_tol"          [OT_REAL] (not set)
     "Tolerance for switching to full equality multiplier steps. (see IPOPT documentation)"
> "alpha_min_frac"          [OT_REAL] (not set)
     "Safety factor for the minimal step size (before switching to restoration phase). (see IPOPT documentation)"
> "alpha_red_factor"          [OT_REAL] (not set)
     "Fractional reduction of the trial step size in the backtracking line search. (see IPOPT documentation)"
> "barrier_tol_factor"          [OT_REAL] (not set)
     "Factor for mu in barrier stop test. (see IPOPT documentation)"
> "bound_frac"          [OT_REAL] (not set)
     "Desired minimum relative distance from the initial point to bound. (see IPOPT documentation)"
> "bound_mult_init_method"          [OT_STRING] (not set)
     "Initialization method for bound multipliers (see IPOPT documentation)"
> "bound_mult_init_val"          [OT_REAL] (not set)
     "Initial value for the bound multipliers. (see IPOPT documentation)"
> "bound_mult_reset_threshold"          [OT_REAL] (not set)
     "Threshold for resetting bound multipliers after the restoration phase. (see IPOPT documentation)"
> "bound_push"          [OT_REAL] (not set)
     "Desired minimum absolute distance from the initial point to bound. (see IPOPT documentation)"
> "bound_relax_factor"          [OT_REAL] (not set)
     "Factor for initial relaxation of the bounds. (see IPOPT documentation)"
> "check_derivatives_for_naninf"          [OT_STRING] (not set)
     "Indicates whether it is desired to check for Nan/Inf in derivative matrices (see IPOPT documentation)"
> "chi_cup"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "chi_hat"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "chi_tilde"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "compl_inf_tol"          [OT_REAL] (not set)
     "Desired threshold for the complementarity conditions. (see IPOPT documentation)"
> "con_integer_md"          [OT_DICTIONARY] (not set)
     "Integer metadata (a dictionary with lists of integers) about constraints to be passed to IPOPT"
> "con_numeric_md"          [OT_DICTIONARY] (not set)
     "Numeric metadata (a dictionary with lists of reals) about constraints to be passed to IPOPT"
> "con_string_md"          [OT_DICTIONARY] (not set)
     "String metadata (a dictionary with lists of strings) about constraints to be passed to IPOPT"
> "constr_mult_init_max"          [OT_REAL] (not set)
     "Maximum allowed least-square guess of constraint multipliers. (see IPOPT documentation)"
> "constr_mult_reset_threshold"          [OT_REAL] (not set)
     "Threshold for resetting equality and inequality multipliers after restoration phase. (see IPOPT documentation)"
> "constr_viol_tol"          [OT_REAL] (not set)
     "Desired threshold for the constraint violation. (see IPOPT documentation)"
> "constraint_violation_norm_type"          [OT_STRING] (not set)
     "Norm to be used for the constraint violation in the line search. (see IPOPT documentation)"
> "corrector_compl_avrg_red_fact"          [OT_REAL] (not set)
     "Complementarity tolerance factor for accepting corrector step (unsupported!). (see IPOPT documentation)"
> "corrector_type"          [OT_STRING] (not set)
     "The type of corrector steps that should be taken (unsupported!). (see IPOPT documentation)"
> "delta"          [OT_REAL] (not set)
     "Multiplier for constraint violation in the switching rule. (see IPOPT documentation)"
> "delta_y_max"          [OT_REAL] (not set)
     "a parameter used to check if the fast direction can be used asthe line search direction (for Chen-Goldfarb line search). (see IPOPT documentation)"
> "dependency_detection_with_rhs"          [OT_STRING] (not set)
     "Indicates if the right hand sides of the constraints should be considered during dependency detection (see IPOPT documentation)"
> "dependency_detector"          [OT_STRING] (not set)
     "Indicates which linear solver should be used to detect linearly dependent equality constraints. (see IPOPT documentation)"
> "derivative_test"          [OT_STRING] (not set)
     "Enable derivative checker (see IPOPT documentation)"
> "derivative_test_first_index"          [OT_INTEGER] (not set)
     "Index of first quantity to be checked by derivative checker (see IPOPT documentation)"
> "derivative_test_perturbation"          [OT_REAL] (not set)
     "Size of the finite difference perturbation in derivative test. (see IPOPT documentation)"
> "derivative_test_print_all"          [OT_STRING] (not set)
     "Indicates whether information for all estimated derivatives should be printed. (see IPOPT documentation)"
> "derivative_test_tol"          [OT_REAL] (not set)
     "Threshold for indicating wrong derivative. (see IPOPT documentation)"
> "diverging_iterates_tol"          [OT_REAL] (not set)
     "Threshold for maximal value of primal iterates. (see IPOPT documentation)"
> "dual_inf_tol"          [OT_REAL] (not set)
     "Desired threshold for the dual infeasibility. (see IPOPT documentation)"
> "epsilon_c"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "eta_min"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "eta_penalty"          [OT_REAL] (not set)
     "Relaxation factor in the Armijo condition for the penalty function. (see IPOPT documentation)"
> "eta_phi"          [OT_REAL] (not set)
     "Relaxation factor in the Armijo condition. (see IPOPT documentation)"
> "evaluate_orig_obj_at_resto_trial"          [OT_STRING] (not set)
     "Determines if the original objective function should be evaluated at restoration phase trial points. (see IPOPT documentation)"
> "expand"          [OT_BOOLEAN] = 0
     "Expand the NLP function in terms of scalar operations, i.e. MX->SX"
> "expand_f"          [OT_BOOLEAN] (not set)
     "Expand the objective function in terms of scalar operations, i.e. MX->SX. Deprecated, use "expand" instead."
> "expand_g"          [OT_BOOLEAN] (not set)
     "Expand the constraint function in terms of scalar operations, i.e. MX->SX. Deprecated, use "expand" instead."
> "expect_infeasible_problem"          [OT_STRING] (not set)
     "Enable heuristics to quickly detect an infeasible problem. (see IPOPT documentation)"
> "expect_infeasible_problem_ctol"          [OT_REAL] (not set)
     "Threshold for disabling "expect_infeasible_problem" option. (see IPOPT documentation)"
> "expect_infeasible_problem_ytol"          [OT_REAL] (not set)
     "Multiplier threshold for activating "expect_infeasible_problem" option. (see IPOPT documentation)"
> "fast_des_fact"          [OT_REAL] (not set)
     "a parameter used to check if the fast direction can be used asthe line search direction (for Chen-Goldfarb line search). (see IPOPT documentation)"
> "fast_step_computation"          [OT_STRING] (not set)
     "Indicates if the linear system should be solved quickly. (see IPOPT documentation)"
> "file_print_level"          [OT_INTEGER] (not set)
     "Verbosity level for output file. (see IPOPT documentation)"
> "filter_margin_fact"          [OT_REAL] (not set)
     "Factor determining width of margin for obj-constr-filter adaptive globalization strategy. (see IPOPT documentation)"
> "filter_max_margin"          [OT_REAL] (not set)
     "Maximum width of margin in obj-constr-filter adaptive globalization strategy. (see IPOPT documentation)"
> "filter_reset_trigger"          [OT_INTEGER] (not set)
     "Number of iterations that trigger the filter reset. (see IPOPT documentation)"
> "findiff_perturbation"          [OT_REAL] (not set)
     "Size of the finite difference perturbation for derivative approximation. (see IPOPT documentation)"
> "first_hessian_perturbation"          [OT_REAL] (not set)
     "Size of first x-s perturbation tried. (see IPOPT documentation)"
> "fixed_mu_oracle"          [OT_STRING] (not set)
     "Oracle for the barrier parameter when switching to fixed mode. (see IPOPT documentation)"
> "fixed_variable_treatment"          [OT_STRING] (not set)
     "Determines how fixed variables should be handled. (see IPOPT documentation)"
> "gamma_hat"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "gamma_phi"          [OT_REAL] (not set)
     "Relaxation factor in the filter margin for the barrier function. (see IPOPT documentation)"
> "gamma_theta"          [OT_REAL] (not set)
     "Relaxation factor in the filter margin for the constraint violation. (see IPOPT documentation)"
> "gamma_tilde"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "gather_stats"          [OT_BOOLEAN] = 0
     "Flag to indicate wether statistics must be gathered"
> "gauss_newton"          [OT_BOOLEAN] (not set)
     "Deprecated option. Use Gauss Newton Hessian approximation"
> "generate_gradient"          [OT_BOOLEAN] (not set)
     "Deprecated option. Generate a function for calculating the gradient of the objective."
> "generate_hessian"          [OT_BOOLEAN] (not set)
     "Deprecated option. Generate an exact Hessian of the Lagrangian if not supplied."
> "generate_jacobian"          [OT_BOOLEAN] (not set)
     "Deprecated option. Generate an exact Jacobian of the constraints if not supplied."
> "grad_f"          [OT_FX] (not set)
     "Function for calculating the gradient of the objective (autogenerated by default)"
> "grad_lag"          [OT_FX] (not set)
     "Function for calculating the gradient of the Lagrangian (autogenerated by default)"
> "hess_lag"          [OT_FX] (not set)
     "Function for calculating the Hessian of the Lagrangian (autogenerated by default)"
> "hessian_approximation"          [OT_STRING] (not set)
     "Indicates what Hessian information is to be used. (see IPOPT documentation)"
> "hessian_approximation_space"          [OT_STRING] (not set)
     "Indicates in which subspace the Hessian information is to be approximated. (see IPOPT documentation)"
> "hessian_constant"          [OT_STRING] (not set)
     "Indicates whether the problem is a quadratic problem (see IPOPT documentation)"
> "honor_original_bounds"          [OT_STRING] (not set)
     "Indicates whether final points should be projected into original bounds. (see IPOPT documentation)"
> "ignore_check_vec"          [OT_BOOLEAN] = 0
     "If set to true, the input shape of F will not be checked."
> "inf_pr_output"          [OT_STRING] (not set)
     "Determines what value is printed in the "inf_pr" output column. (see IPOPT documentation)"
> "inputs_check"          [OT_BOOLEAN] = 1
     "Throw exceptions when the numerical values of the inputs don't make sense"
> "iteration_callback"          [OT_CALLBACK] (not set)
     "A function that will be called at each iteration with the solver as input. Check documentation of Callback."
> "iteration_callback_ignore_errors"          [OT_BOOLEAN] = 0
     "If set to true, errors thrown by iteration_callback will be ignored."
> "iteration_callback_step"          [OT_INTEGER] = 1
     "Only call the callback function every few iterations."
> "jac_c_constant"          [OT_STRING] (not set)
     "Indicates whether all equality constraints are linear (see IPOPT documentation)"
> "jac_d_constant"          [OT_STRING] (not set)
     "Indicates whether all inequality constraints are linear (see IPOPT documentation)"
> "jac_g"          [OT_FX] (not set)
     "Function for calculating the Jacobian of the constraints (autogenerated by default)"
> "jacobian_approximation"          [OT_STRING] (not set)
     "Specifies technique to compute constraint Jacobian (see IPOPT documentation)"
> "jacobian_regularization_exponent"          [OT_REAL] (not set)
     "Exponent for mu in the regularization for rank-deficient constraint Jacobians. (see IPOPT documentation)"
> "jacobian_regularization_value"          [OT_REAL] (not set)
     "Size of the regularization for rank-deficient constraint Jacobians. (see IPOPT documentation)"
> "kappa_d"          [OT_REAL] (not set)
     "Weight for linear damping term (to handle one-sided bounds). (see IPOPT documentation)"
> "kappa_sigma"          [OT_REAL] (not set)
     "Factor limiting the deviation of dual variables from primal estimates. (see IPOPT documentation)"
> "kappa_soc"          [OT_REAL] (not set)
     "Factor in the sufficient reduction rule for second order correction. (see IPOPT documentation)"
> "kappa_x_dis"          [OT_REAL] (not set)
     "a parameter used to check if the fast direction can be used asthe line search direction (for Chen-Goldfarb line search). (see IPOPT documentation)"
> "kappa_y_dis"          [OT_REAL] (not set)
     "a parameter used to check if the fast direction can be used asthe line search direction (for Chen-Goldfarb line search). (see IPOPT documentation)"
> "least_square_init_duals"          [OT_STRING] (not set)
     "Least square initialization of all dual variables (see IPOPT documentation)"
> "least_square_init_primal"          [OT_STRING] (not set)
     "Least square initialization of the primal variables (see IPOPT documentation)"
> "limited_memory_aug_solver"          [OT_STRING] (not set)
     "Strategy for solving the augmented system for low-rank Hessian. (see IPOPT documentation)"
> "limited_memory_init_val"          [OT_REAL] (not set)
     "Value for B0 in low-rank update. (see IPOPT documentation)"
> "limited_memory_init_val_max"          [OT_REAL] (not set)
     "Upper bound on value for B0 in low-rank update. (see IPOPT documentation)"
> "limited_memory_init_val_min"          [OT_REAL] (not set)
     "Lower bound on value for B0 in low-rank update. (see IPOPT documentation)"
> "limited_memory_initialization"          [OT_STRING] (not set)
     "Initialization strategy for the limited memory quasi-Newton approximation. (see IPOPT documentation)"
> "limited_memory_max_history"          [OT_INTEGER] (not set)
     "Maximum size of the history for the limited quasi-Newton Hessian approximation. (see IPOPT documentation)"
> "limited_memory_max_skipping"          [OT_INTEGER] (not set)
     "Threshold for successive iterations where update is skipped. (see IPOPT documentation)"
> "limited_memory_special_for_resto"          [OT_STRING] (not set)
     "Determines if the quasi-Newton updates should be special during the restoration phase. (see IPOPT documentation)"
> "limited_memory_update_type"          [OT_STRING] (not set)
     "Quasi-Newton update formula for the limited memory approximation. (see IPOPT documentation)"
> "line_search_method"          [OT_STRING] (not set)
     "Globalization method used in backtracking line search (see IPOPT documentation)"
> "linear_scaling_on_demand"          [OT_STRING] (not set)
     "Flag indicating that linear scaling is only done if it seems required. (see IPOPT documentation)"
> "linear_solver"          [OT_STRING] (not set)
     "Linear solver used for step computations. (see IPOPT documentation)"
> "linear_system_scaling"          [OT_STRING] (not set)
     "Method for scaling the linear system. (see IPOPT documentation)"
> "ma27_ignore_singularity"          [OT_STRING] (not set)
     "Enables MA27's ability to solve a linear system even if the matrix is singular. (see IPOPT documentation)"
> "ma27_la_init_factor"          [OT_REAL] (not set)
     "Real workspace memory for MA27. (see IPOPT documentation)"
> "ma27_liw_init_factor"          [OT_REAL] (not set)
     "Integer workspace memory for MA27. (see IPOPT documentation)"
> "ma27_meminc_factor"          [OT_REAL] (not set)
     "Increment factor for workspace size for MA27. (see IPOPT documentation)"
> "ma27_pivtol"          [OT_REAL] (not set)
     "Pivot tolerance for the linear solver MA27. (see IPOPT documentation)"
> "ma27_pivtolmax"          [OT_REAL] (not set)
     "Maximum pivot tolerance for the linear solver MA27. (see IPOPT documentation)"
> "ma27_skip_inertia_check"          [OT_STRING] (not set)
     "Always pretend inertia is correct. (see IPOPT documentation)"
> "ma28_pivtol"          [OT_REAL] (not set)
     "Pivot tolerance for linear solver MA28. (see IPOPT documentation)"
> "ma57_automatic_scaling"          [OT_STRING] (not set)
     "Controls MA57 automatic scaling (see IPOPT documentation)"
> "ma57_block_size"          [OT_INTEGER] (not set)
     "Controls block size used by Level 3 BLAS in MA57BD (see IPOPT documentation)"
> "ma57_node_amalgamation"          [OT_INTEGER] (not set)
     "Node amalgamation parameter (see IPOPT documentation)"
> "ma57_pivot_order"          [OT_INTEGER] (not set)
     "Controls pivot order in MA57 (see IPOPT documentation)"
> "ma57_pivtol"          [OT_REAL] (not set)
     "Pivot tolerance for the linear solver MA57. (see IPOPT documentation)"
> "ma57_pivtolmax"          [OT_REAL] (not set)
     "Maximum pivot tolerance for the linear solver MA57. (see IPOPT documentation)"
> "ma57_pre_alloc"          [OT_REAL] (not set)
     "Safety factor for work space memory allocation for the linear solver MA57. (see IPOPT documentation)"
> "ma57_small_pivot_flag"          [OT_INTEGER] (not set)
     "If set to 1, then when small entries defined by CNTL(2) are detected they are removed and the corresponding pivots placed at the end of the factorization.  This can be particularly efficient if the matrix is highly rank deficient. (see IPOPT documentation)"
> "ma86_nemin"          [OT_INTEGER] (not set)
     "Node Amalgamation parameter (see IPOPT documentation)"
> "ma86_print_level"          [OT_INTEGER] (not set)
     "Debug printing level for the linear solver MA86 (see IPOPT documentation)"
> "ma86_small"          [OT_REAL] (not set)
     "Zero Pivot Threshold (see IPOPT documentation)"
> "ma86_static"          [OT_REAL] (not set)
     "Static Pivoting Threshold (see IPOPT documentation)"
> "ma86_u"          [OT_REAL] (not set)
     "Pivoting Threshold (see IPOPT documentation)"
> "ma86_umax"          [OT_REAL] (not set)
     "Maximum Pivoting Threshold (see IPOPT documentation)"
> "magic_steps"          [OT_STRING] (not set)
     "Enables magic steps. (see IPOPT documentation)"
> "max_cpu_time"          [OT_REAL] (not set)
     "Maximum number of CPU seconds. (see IPOPT documentation)"
> "max_filter_resets"          [OT_INTEGER] (not set)
     "Maximal allowed number of filter resets (see IPOPT documentation)"
> "max_hessian_perturbation"          [OT_REAL] (not set)
     "Maximum value of regularization parameter for handling negative curvature. (see IPOPT documentation)"
> "max_iter"          [OT_INTEGER] (not set)
     "Maximum number of iterations. (see IPOPT documentation)"
> "max_refinement_steps"          [OT_INTEGER] (not set)
     "Maximum number of iterative refinement steps per linear system solve. (see IPOPT documentation)"
> "max_resto_iter"          [OT_INTEGER] (not set)
     "Maximum number of successive iterations in restoration phase. (see IPOPT documentation)"
> "max_soc"          [OT_INTEGER] (not set)
     "Maximum number of second order correction trial steps at each iteration. (see IPOPT documentation)"
> "max_soft_resto_iters"          [OT_INTEGER] (not set)
     "Maximum number of iterations performed successively in soft restoration phase. (see IPOPT documentation)"
> "mehrotra_algorithm"          [OT_STRING] (not set)
     "Indicates if we want to do Mehrotra's algorithm. (see IPOPT documentation)"
> "min_alpha_primal"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "min_hessian_perturbation"          [OT_REAL] (not set)
     "Smallest perturbation of the Hessian block. (see IPOPT documentation)"
> "min_refinement_steps"          [OT_INTEGER] (not set)
     "Minimum number of iterative refinement steps per linear system solve. (see IPOPT documentation)"
> "monitor"          [OT_STRINGVECTOR] (not set)
     "Monitors to be activated"
     Allowed values:  'inputs' 'outputs' 'eval_f' 'eval_g' 'eval_jac_g' 'eval_grad_f'
> "mu_allow_fast_monotone_decrease"          [OT_STRING] (not set)
     "Allow skipping of barrier problem if barrier test is already met. (see IPOPT documentation)"
> "mu_init"          [OT_REAL] (not set)
     "Initial value for the barrier parameter. (see IPOPT documentation)"
> "mu_linear_decrease_factor"          [OT_REAL] (not set)
     "Determines linear decrease rate of barrier parameter. (see IPOPT documentation)"
> "mu_max"          [OT_REAL] (not set)
     "Maximum value for barrier parameter. (see IPOPT documentation)"
> "mu_max_fact"          [OT_REAL] (not set)
     "Factor for initialization of maximum value for barrier parameter. (see IPOPT documentation)"
> "mu_min"          [OT_REAL] (not set)
     "Minimum value for barrier parameter. (see IPOPT documentation)"
> "mu_oracle"          [OT_STRING] (not set)
     "Oracle for a new barrier parameter in the adaptive strategy. (see IPOPT documentation)"
> "mu_strategy"          [OT_STRING] (not set)
     "Update strategy for barrier parameter. (see IPOPT documentation)"
> "mu_superlinear_decrease_power"          [OT_REAL] (not set)
     "Determines superlinear decrease rate of barrier parameter. (see IPOPT documentation)"
> "mu_target"          [OT_REAL] (not set)
     "Desired value of complementarity. (see IPOPT documentation)"
> "mult_diverg_feasibility_tol"          [OT_REAL] (not set)
     "tolerance for deciding if the multipliers are diverging (see IPOPT documentation)"
> "mult_diverg_y_tol"          [OT_REAL] (not set)
     "tolerance for deciding if the multipliers are diverging (see IPOPT documentation)"
> "mumps_dep_tol"          [OT_REAL] (not set)
     "Pivot threshold for detection of linearly dependent constraints in MUMPS. (see IPOPT documentation)"
> "mumps_mem_percent"          [OT_INTEGER] (not set)
     "Percentage increase in the estimated working space for MUMPS. (see IPOPT documentation)"
> "mumps_permuting_scaling"          [OT_INTEGER] (not set)
     "Controls permuting and scaling in MUMPS (see IPOPT documentation)"
> "mumps_pivot_order"          [OT_INTEGER] (not set)
     "Controls pivot order in MUMPS (see IPOPT documentation)"
> "mumps_pivtol"          [OT_REAL] (not set)
     "Pivot tolerance for the linear solver MUMPS. (see IPOPT documentation)"
> "mumps_pivtolmax"          [OT_REAL] (not set)
     "Maximum pivot tolerance for the linear solver MUMPS. (see IPOPT documentation)"
> "mumps_scaling"          [OT_INTEGER] (not set)
     "Controls scaling in MUMPS (see IPOPT documentation)"
> "name"          [OT_STRING] = unnamed NLP solver
> "neg_curv_test_tol"          [OT_REAL] (not set)
     "Tolerance for heuristic to ignore wrong inertia. (see IPOPT documentation)"
> "never_use_fact_cgpen_direction"          [OT_STRING] (not set)
     "Toggle to switch off the fast Chen-Goldfarb direction (see IPOPT documentation)"
> "never_use_piecewise_penalty_ls"          [OT_STRING] (not set)
     "Toggle to switch off the piecewise penalty method (see IPOPT documentation)"
> "nlp_lower_bound_inf"          [OT_REAL] (not set)
     "any bound less or equal this value will be considered -inf (i.e. not lower bounded). (see IPOPT documentation)"
> "nlp_scaling_constr_target_gradient"          [OT_REAL] (not set)
     "Target value for constraint function gradient size. (see IPOPT documentation)"
> "nlp_scaling_max_gradient"          [OT_REAL] (not set)
     "Maximum gradient after NLP scaling. (see IPOPT documentation)"
> "nlp_scaling_method"          [OT_STRING] (not set)
     "Select the technique used for scaling the NLP. (see IPOPT documentation)"
> "nlp_scaling_min_value"          [OT_REAL] (not set)
     "Minimum value of gradient-based scaling values. (see IPOPT documentation)"
> "nlp_scaling_obj_target_gradient"          [OT_REAL] (not set)
     "Target value for objective function gradient size. (see IPOPT documentation)"
> "nlp_upper_bound_inf"          [OT_REAL] (not set)
     "any bound greater or this value will be considered +inf (i.e. not upper bounded). (see IPOPT documentation)"
> "nu_inc"          [OT_REAL] (not set)
     "Increment of the penalty parameter. (see IPOPT documentation)"
> "nu_init"          [OT_REAL] (not set)
     "Initial value of the penalty parameter. (see IPOPT documentation)"
> "num_linear_variables"          [OT_INTEGER] (not set)
     "Number of linear variables (see IPOPT documentation)"
> "obj_max_inc"          [OT_REAL] (not set)
     "Determines the upper bound on the acceptable increase of barrier objective function. (see IPOPT documentation)"
> "obj_scaling_factor"          [OT_REAL] (not set)
     "Scaling factor for the objective function. (see IPOPT documentation)"
> "option_file_name"          [OT_STRING] (not set)
     "File name of options file (to overwrite default). (see IPOPT documentation)"
> "output_file"          [OT_STRING] (not set)
     "File name of desired output file (leave unset for no file output). (see IPOPT documentation)"
> "parametric"          [OT_BOOLEAN] (not set)
     "Deprecated option. Expect F, G, H, J to have an additional input argument appended at the end, denoting fixed parameters."
> "pardiso_iter_coarse_size"          [OT_INTEGER] (not set)
     "Maximum Size of Coarse Grid Matrix (see IPOPT documentation)"
> "pardiso_iter_dropping_factor"          [OT_REAL] (not set)
     "dropping value for incomplete factor (see IPOPT documentation)"
> "pardiso_iter_dropping_schur"          [OT_REAL] (not set)
     "dropping value for sparsify schur complement factor (see IPOPT documentation)"
> "pardiso_iter_inverse_norm_factor"          [OT_REAL] (not set)
     " (see IPOPT documentation)"
> "pardiso_iter_max_levels"          [OT_INTEGER] (not set)
     "Maximum Size of Grid Levels (see IPOPT documentation)"
> "pardiso_iter_max_row_fill"          [OT_INTEGER] (not set)
     "max fill for each row (see IPOPT documentation)"
> "pardiso_iter_relative_tol"          [OT_REAL] (not set)
     "Relative Residual Convergence (see IPOPT documentation)"
> "pardiso_iterative"          [OT_STRING] (not set)
     "Switch on iterative solver in Pardiso library (see IPOPT documentation)"
> "pardiso_matching_strategy"          [OT_STRING] (not set)
     "Matching strategy to be used by Pardiso (see IPOPT documentation)"
> "pardiso_max_droptol_corrections"          [OT_INTEGER] (not set)
     "Maximal number of decreases of drop tolerance during one solve. (see IPOPT documentation)"
> "pardiso_max_iter"          [OT_INTEGER] (not set)
     "Maximum number of Krylov-Subspace Iteration (see IPOPT documentation)"
> "pardiso_msglvl"          [OT_INTEGER] (not set)
     "Pardiso message level (see IPOPT documentation)"
> "pardiso_out_of_core_power"          [OT_INTEGER] (not set)
     "Enables out-of-core variant of Pardiso (see IPOPT documentation)"
> "pardiso_redo_symbolic_fact_only_if_inertia_wrong"          [OT_STRING] (not set)
     "Toggle for handling case when elements were perturbed by Pardiso. (see IPOPT documentation)"
> "pardiso_repeated_perturbation_means_singular"          [OT_STRING] (not set)
     "Interpretation of perturbed elements. (see IPOPT documentation)"
> "pardiso_skip_inertia_check"          [OT_STRING] (not set)
     "Always pretend inertia is correct. (see IPOPT documentation)"
> "pass_nonlinear_variables"          [OT_BOOLEAN] = 0
> "pen_des_fact"          [OT_REAL] (not set)
     "a parameter used in penalty parameter computation (for Chen-Goldfarb line search). (see IPOPT documentation)"
> "pen_init_fac"          [OT_REAL] (not set)
     "a parameter used to choose initial penalty parameterswhen the regularized Newton method is used. (see IPOPT documentation)"
> "pen_theta_max_fact"          [OT_REAL] (not set)
     "Determines upper bound for constraint violation in the filter. (see IPOPT documentation)"
> "penalty_init_max"          [OT_REAL] (not set)
     "Maximal value for the intial penalty parameter (for Chen-Goldfarb line search). (see IPOPT documentation)"
> "penalty_init_min"          [OT_REAL] (not set)
     "Minimal value for the intial penalty parameter for line search(for Chen-Goldfarb line search). (see IPOPT documentation)"
> "penalty_max"          [OT_REAL] (not set)
     "Maximal value for the penalty parameter (for Chen-Goldfarb line search). (see IPOPT documentation)"
> "penalty_update_compl_tol"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "penalty_update_infeasibility_tol"          [OT_REAL] (not set)
     "Threshold for infeasibility in penalty parameter update test. (see IPOPT documentation)"
> "perturb_always_cd"          [OT_STRING] (not set)
     "Active permanent perturbation of constraint linearization. (see IPOPT documentation)"
> "perturb_dec_fact"          [OT_REAL] (not set)
     "Decrease factor for x-s perturbation. (see IPOPT documentation)"
> "perturb_inc_fact"          [OT_REAL] (not set)
     "Increase factor for x-s perturbation. (see IPOPT documentation)"
> "perturb_inc_fact_first"          [OT_REAL] (not set)
     "Increase factor for x-s perturbation for very first perturbation. (see IPOPT documentation)"
> "piecewisepenalty_gamma_infeasi"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "piecewisepenalty_gamma_obj"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "point_perturbation_radius"          [OT_REAL] (not set)
     "Maximal perturbation of an evaluation point. (see IPOPT documentation)"
> "print_info_string"          [OT_STRING] (not set)
     "Enables printing of additional info string at end of iteration output. (see IPOPT documentation)"
> "print_level"          [OT_INTEGER] (not set)
     "Output verbosity level. (see IPOPT documentation)"
> "print_options_documentation"          [OT_STRING] (not set)
     "Switch to print all algorithmic options. (see IPOPT documentation)"
> "print_options_latex_mode"          [OT_STRING] (not set)
     "Undocumented (see IPOPT documentation)"
> "print_time"          [OT_BOOLEAN] = 1
     "print information about execution time"
> "print_timing_statistics"          [OT_STRING] (not set)
     "Switch to print timing statistics. (see IPOPT documentation)"
> "print_user_options"          [OT_STRING] (not set)
     "Print all options set by the user. (see IPOPT documentation)"
> "quality_function_balancing_term"          [OT_STRING] (not set)
     "The balancing term included in the quality function for centrality. (see IPOPT documentation)"
> "quality_function_centrality"          [OT_STRING] (not set)
     "The penalty term for centrality that is included in quality function. (see IPOPT documentation)"
> "quality_function_max_section_steps"          [OT_INTEGER] (not set)
     "Maximum number of search steps during direct search procedure determining the optimal centering parameter. (see IPOPT documentation)"
> "quality_function_norm_type"          [OT_STRING] (not set)
     "Norm used for components of the quality function. (see IPOPT documentation)"
> "quality_function_section_qf_tol"          [OT_REAL] (not set)
     "Tolerance for the golden section search procedure determining the optimal centering parameter (in the function value space). (see IPOPT documentation)"
> "quality_function_section_sigma_tol"          [OT_REAL] (not set)
     "Tolerance for the section search procedure determining the optimal centering parameter (in sigma space). (see IPOPT documentation)"
> "recalc_y"          [OT_STRING] (not set)
     "Tells the algorithm to recalculate the equality and inequality multipliers as least square estimates. (see IPOPT documentation)"
> "recalc_y_feas_tol"          [OT_REAL] (not set)
     "Feasibility threshold for recomputation of multipliers. (see IPOPT documentation)"
> "regularity_check"          [OT_BOOLEAN] = 1
     "Throw exceptions when NaN or Inf appears during evaluation"
> "replace_bounds"          [OT_STRING] (not set)
     "Indicates if all variable bounds should be replaced by inequality constraints (see IPOPT documentation)"
> "required_infeasibility_reduction"          [OT_REAL] (not set)
     "Required reduction of infeasibility before leaving restoration phase. (see IPOPT documentation)"
> "residual_improvement_factor"          [OT_REAL] (not set)
     "Minimal required reduction of residual test ratio in iterative refinement. (see IPOPT documentation)"
> "residual_ratio_max"          [OT_REAL] (not set)
     "Iterative refinement tolerance (see IPOPT documentation)"
> "residual_ratio_singular"          [OT_REAL] (not set)
     "Threshold for declaring linear system singular after failed iterative refinement. (see IPOPT documentation)"
> "resto_failure_feasibility_threshold"          [OT_REAL] (not set)
     "Threshold for primal infeasibility to declare failure of restoration phase. (see IPOPT documentation)"
> "resto_penalty_parameter"          [OT_REAL] (not set)
     "Penalty parameter in the restoration phase objective function. (see IPOPT documentation)"
> "resto_proximity_weight"          [OT_REAL] (not set)
     "Weighting factor for the proximity term in restoration phase objective. (see IPOPT documentation)"
> "rho"          [OT_REAL] (not set)
     "Value in penalty parameter update formula. (see IPOPT documentation)"
> "s_max"          [OT_REAL] (not set)
     "Scaling threshold for the NLP error. (see IPOPT documentation)"
> "s_phi"          [OT_REAL] (not set)
     "Exponent for linear barrier function model in the switching rule. (see IPOPT documentation)"
> "s_theta"          [OT_REAL] (not set)
     "Exponent for current constraint violation in the switching rule. (see IPOPT documentation)"
> "sb"          [OT_STRING] (not set)
     " (see IPOPT documentation)"
> "sigma_max"          [OT_REAL] (not set)
     "Maximum value of the centering parameter. (see IPOPT documentation)"
> "sigma_min"          [OT_REAL] (not set)
     "Minimum value of the centering parameter. (see IPOPT documentation)"
> "skip_corr_if_neg_curv"          [OT_STRING] (not set)
     "Skip the corrector step in negative curvature iteration (unsupported!). (see IPOPT documentation)"
> "skip_corr_in_monotone_mode"          [OT_STRING] (not set)
     "Skip the corrector step during monotone barrier parameter mode (unsupported!). (see IPOPT documentation)"
> "skip_finalize_solution_call"          [OT_STRING] (not set)
     "Indicates if call to NLP::FinalizeSolution after optimization should be suppressed (see IPOPT documentation)"
> "slack_bound_frac"          [OT_REAL] (not set)
     "Desired minimum relative distance from the initial slack to bound. (see IPOPT documentation)"
> "slack_bound_push"          [OT_REAL] (not set)
     "Desired minimum absolute distance from the initial slack to bound. (see IPOPT documentation)"
> "slack_move"          [OT_REAL] (not set)
     "Correction size for very small slacks. (see IPOPT documentation)"
> "soft_resto_pderror_reduction_factor"          [OT_REAL] (not set)
     "Required reduction in primal-dual error in the soft restoration phase. (see IPOPT documentation)"
> "start_with_resto"          [OT_STRING] (not set)
     "Tells algorithm to switch to restoration phase in first iteration. (see IPOPT documentation)"
> "suppress_all_output"          [OT_STRING] (not set)
     "Undocumented (see IPOPT documentation)"
> "tau_min"          [OT_REAL] (not set)
     "Lower bound on fraction-to-the-boundary parameter tau. (see IPOPT documentation)"
> "theta_max_fact"          [OT_REAL] (not set)
     "Determines upper bound for constraint violation in the filter. (see IPOPT documentation)"
> "theta_min"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "theta_min_fact"          [OT_REAL] (not set)
     "Determines constraint violation threshold in the switching rule. (see IPOPT documentation)"
> "tiny_step_tol"          [OT_REAL] (not set)
     "Tolerance for detecting numerically insignificant steps. (see IPOPT documentation)"
> "tiny_step_y_tol"          [OT_REAL] (not set)
     "Tolerance for quitting because of numerically insignificant steps. (see IPOPT documentation)"
> "tol"          [OT_REAL] (not set)
     "Desired convergence tolerance (relative). (see IPOPT documentation)"
> "user_data"          [OT_VOIDPTR] (not set)
     "A user-defined field that can be used to identify the function or pass additional information"
> "var_integer_md"          [OT_DICTIONARY] (not set)
     "Integer metadata (a dictionary with lists of integers) about variables to be passed to IPOPT"
> "var_numeric_md"          [OT_DICTIONARY] (not set)
     "Numeric metadata (a dictionary with lists of reals) about variables to be passed to IPOPT"
> "var_string_md"          [OT_DICTIONARY] (not set)
     "String metadata (a dictionary with lists of strings) about variables to be passed to IPOPT"
> "vartheta"          [OT_REAL] (not set)
     "a parameter used to check if the fast direction can be used asthe line search direction (for Chen-Goldfarb line search). (see IPOPT documentation)"
> "verbose"          [OT_BOOLEAN] = 0
     "Verbose evaluation -- for debugging"
> "warm_start_bound_frac"          [OT_REAL] (not set)
     "same as bound_frac for the regular initializer. (see IPOPT documentation)"
> "warm_start_bound_push"          [OT_REAL] (not set)
     "same as bound_push for the regular initializer. (see IPOPT documentation)"
> "warm_start_entire_iterate"          [OT_STRING] (not set)
     "Tells algorithm whether to use the GetWarmStartIterate method in the NLP. (see IPOPT documentation)"
> "warm_start_init_point"          [OT_STRING] (not set)
     "Warm-start for initial point (see IPOPT documentation)"
> "warm_start_mult_bound_push"          [OT_REAL] (not set)
     "same as mult_bound_push for the regular initializer. (see IPOPT documentation)"
> "warm_start_mult_init_max"          [OT_REAL] (not set)
     "Maximum initial value for the equality multipliers. (see IPOPT documentation)"
> "warm_start_same_structure"          [OT_STRING] (not set)
     "Indicates whether a problem with a structure identical to the previous one is to be solved. (see IPOPT documentation)"
> "warm_start_slack_bound_frac"          [OT_REAL] (not set)
     "same as slack_bound_frac for the regular initializer. (see IPOPT documentation)"
> "warm_start_slack_bound_push"          [OT_REAL] (not set)
     "same as slack_bound_push for the regular initializer. (see IPOPT documentation)"
> "warm_start_target_mu"          [OT_REAL] (not set)
     "Unsupported! (see IPOPT documentation)"
> "warn_initial_bounds"          [OT_BOOLEAN] = 0
     "Warn if the initial guess does not satisfy LBX and UBX"
> "watchdog_shortened_iter_trigger"          [OT_INTEGER] (not set)
     "Number of shortened iterations that trigger the watchdog. (see IPOPT documentation)"
> "watchdog_trial_iter_max"          [OT_INTEGER] (not set)
     "Maximum number of watchdog iterations. (see IPOPT documentation)"
> "wsmp_inexact_droptol"          [OT_REAL] (not set)
     "Drop tolerance for inexact factorization preconditioner in WISMP. (see IPOPT documentation)"
> "wsmp_inexact_fillin_limit"          [OT_REAL] (not set)
     "Fill-in limit for inexact factorization preconditioner in WISMP. (see IPOPT documentation)"
> "wsmp_iterative"          [OT_STRING] (not set)
     "Switches to iterative solver in WSMP. (see IPOPT documentation)"
> "wsmp_max_iter"          [OT_INTEGER] (not set)
     "Maximal number of iterations in iterative WISMP (see IPOPT documentation)"
> "wsmp_no_pivoting"          [OT_STRING] (not set)
     "Use the static pivoting option of WSMP. (see IPOPT documentation)"
> "wsmp_num_threads"          [OT_INTEGER] (not set)
     "Number of threads to be used in WSMP (see IPOPT documentation)"
> "wsmp_ordering_option"          [OT_INTEGER] (not set)
     "Determines how ordering is done in WSMP (IPARM(16) (see IPOPT documentation)"
> "wsmp_ordering_option2"          [OT_INTEGER] (not set)
     "Determines how ordering is done in WSMP (IPARM(20) (see IPOPT documentation)"
> "wsmp_pivtol"          [OT_REAL] (not set)
     "Pivot tolerance for the linear solver WSMP. (see IPOPT documentation)"
> "wsmp_pivtolmax"          [OT_REAL] (not set)
     "Maximum pivot tolerance for the linear solver WSMP. (see IPOPT documentation)"
> "wsmp_scaling"          [OT_INTEGER] (not set)
     "Determines how the matrix is scaled by WSMP. (see IPOPT documentation)"
> "wsmp_singularity_threshold"          [OT_REAL] (not set)
     "WSMP's singularity threshold. (see IPOPT documentation)"
> "wsmp_skip_inertia_check"          [OT_STRING] (not set)
     "Always pretent inertia is correct. (see IPOPT documentation)"
> "wsmp_write_matrix_iteration"          [OT_INTEGER] (not set)
     "Iteration in which the matrices are written to files. (see IPOPT documentation)"



******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
 Ipopt is released as open source code under the Eclipse Public License (EPL).
         For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        5
Number of nonzeros in Lagrangian Hessian.............:       15

Total number of variables............................:        5
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        5
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        5
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        5
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 4.00e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -2.0566913e-01 0.00e+00 1.06e-01  -1.0 4.74e-01    -  7.21e-01 1.00e+00f  1
   2 -4.7229068e-01 0.00e+00 4.83e-03  -1.0 1.72e+00    -  9.85e-01 1.00e+00f  1
   3 -4.9584561e-01 0.00e+00 1.60e-17  -1.7 1.56e-01    -  1.00e+00 1.00e+00f  1
   4 -4.9997299e-01 0.00e+00 8.07e-17  -3.8 8.21e-02    -  1.00e+00 1.00e+00f  1
   5 -4.9999979e-01 0.00e+00 4.74e-17  -3.8 6.70e-03    -  1.00e+00 1.00e+00f  1
   6 -5.0000000e-01 0.00e+00 3.04e-18  -5.7 6.32e-04    -  1.00e+00 1.00e+00f  1
   7 -5.0000000e-01 0.00e+00 8.31e-17  -8.6 7.70e-06    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -5.0000000000000000e-01   -5.0000000000000000e-01
Dual infeasibility......:   8.3072011839414208e-17    8.3072011839414208e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   2.5208665731321178e-09    2.5208665731321178e-09
Overall NLP error.......:   2.5208665731321178e-09    2.5208665731321178e-09


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 8
Number of Lagrangian Hessian evaluations             = 7
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s. (8 calls, 0 ms. average)
time spent in eval_grad_f: 0 s. (9 calls, 0 ms. average)
time spent in eval_g: 0 s. (8 calls, 0 ms. average)
time spent in eval_jac_g: 0 s. (10 calls, 0 ms. average)
time spent in eval_h: 0 s. (8 calls, 0 ms. average)
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.

[-1,-4.99162e-09,-4.99162e-09,-4.99162e-09,-4.99162e-09]

Outputing report to /home/casadibot/slaves/linuxbot/full/source/documentation/tutorials/python/temp.pdf
Compiling document to pdf
Ran script in 1.30s
grep -v "^#[^\!]" src/symbolics/withnumpy.py > temp.py && pyreport -d -l temp.py
grep -v "^#[^\!]" src/symbolics/matrix.py > temp.py && pyreport -d -l temp.py
grep -v "^#[^\!]" src/symbolics/mx.py > temp.py && pyreport -d -l temp.py
grep -v "^#[^\!]" src/symbolics/sxfunction.py > temp.py && pyreport -d -l temp.py
grep -v "^#[^\!]" src/symbolics/sx_advanced.py > temp.py && pyreport -d -l temp.py
grep -v "^#[^\!]" src/symbolics/sx.py > temp.py && pyreport -d -l temp.py
grep -v "^#[^\!]" src/integration/sundials.py > temp.py && pyreport -d -l temp.py
grep -v "^#[^\!]" src/tools/structure.py > temp.py && pyreport -d -l temp.py
grep -v "^#[^\!]" src/nlp/ipopt.py > temp.py && pyreport -d -l temp.py
#cd ../tutorials/cpp && make
cd ../users_guide && make
make[1]: Entering directory `/home/casadibot/slaves/linuxbot/full/source/documentation/users_guide'
rm -f pytex_*
pdflatex -interaction=nonstopmode casadi-users_guide.tex
This is pdfTeX, Version 3.1415926-2.4-1.40.13 (TeX Live 2012/Debian)
 restricted \write18 enabled.
entering extended mode
(./casadi-users_guide.tex
LaTeX2e <2011/06/27>
Babel <v3.8m> and hyphenation patterns for english, dumylang, nohyphenation, lo
aded.
(/usr/share/texlive/texmf-dist/tex/latex/base/book.cls
Document Class: book 2007/10/19 v1.4h Standard LaTeX document class
(/usr/share/texlive/texmf-dist/tex/latex/base/bk12.clo))
(/usr/share/texlive/texmf-dist/tex/latex/graphics/graphicx.sty
(/usr/share/texlive/texmf-dist/tex/latex/graphics/keyval.sty)
(/usr/share/texlive/texmf-dist/tex/latex/graphics/graphics.sty
(/usr/share/texlive/texmf-dist/tex/latex/graphics/trig.sty)
(/usr/share/texlive/texmf-dist/tex/latex/latexconfig/graphics.cfg)
(/usr/share/texlive/texmf-dist/tex/latex/pdftex-def/pdftex.def
(/usr/share/texlive/texmf-dist/tex/generic/oberdiek/infwarerr.sty)
(/usr/share/texlive/texmf-dist/tex/generic/oberdiek/ltxcmds.sty))))
(/usr/share/texlive/texmf-dist/tex/latex/tools/tabularx.sty
(/usr/share/texlive/texmf-dist/tex/latex/tools/array.sty))
(/usr/share/texlive/texmf-dist/tex/latex/a4wide/a4wide.sty
(/usr/share/texlive/texmf-dist/tex/latex/ntgclass/a4.sty))
(/usr/share/texlive/texmf-dist/tex/latex/amsfonts/amsfonts.sty)
(/usr/share/texlive/texmf-dist/tex/latex/amsmath/amsmath.sty
For additional information on amsmath, use the `?' option.
(/usr/share/texlive/texmf-dist/tex/latex/amsmath/amstext.sty
(/usr/share/texlive/texmf-dist/tex/latex/amsmath/amsgen.sty))
(/usr/share/texlive/texmf-dist/tex/latex/amsmath/amsbsy.sty)
(/usr/share/texlive/texmf-dist/tex/latex/amsmath/amsopn.sty))
(/usr/share/texlive/texmf-dist/tex/latex/graphics/color.sty
(/usr/share/texlive/texmf-dist/tex/latex/latexconfig/color.cfg)
(/usr/share/texlive/texmf-dist/tex/latex/graphics/dvipsnam.def))
(/usr/share/texmf/tex/latex/html/html.sty
(/usr/share/texlive/texmf-dist/tex/latex/hyperref/hyperref.sty
(/usr/share/texlive/texmf-dist/tex/generic/oberdiek/hobsub-hyperref.sty
(/usr/share/texlive/texmf-dist/tex/generic/oberdiek/hobsub-generic.sty))
(/usr/share/texlive/texmf-dist/tex/generic/ifxetex/ifxetex.sty)
(/usr/share/texlive/texmf-dist/tex/latex/oberdiek/kvoptions.sty)
(/usr/share/texlive/texmf-dist/tex/latex/hyperref/pd1enc.def)
(/usr/share/texlive/texmf-dist/tex/latex/latexconfig/hyperref.cfg)
(/usr/share/texlive/texmf-dist/tex/latex/url/url.sty))

Package hyperref Message: Driver: hpdftex.

(/usr/share/texlive/texmf-dist/tex/latex/hyperref/hpdftex.def
(/usr/share/texlive/texmf-dist/tex/latex/oberdiek/rerunfilecheck.sty)))
(/usr/share/texlive/texmf-dist/tex/latex/tools/verbatim.sty) (./pytex.sty
(/usr/share/texlive/texmf-dist/tex/latex/fancyvrb/fancyvrb.sty
Style option: `fancyvrb' v2.7a, with DG/SPQR fixes, and firstline=lastline fix 
<2008/02/07> (tvz))
(/usr/share/texlive/texmf-dist/tex/latex/listings/listings.sty
(/usr/share/texlive/texmf-dist/tex/latex/listings/lstmisc.sty)
(/usr/share/texlive/texmf-dist/tex/latex/listings/listings.cfg))
(/usr/share/texlive/texmf-dist/tex/latex/etoolbox/etoolbox.sty
(/usr/share/texlive/texmf-dist/tex/latex/etex-pkg/etex.sty)

Package etoolbox Warning: Patching '\begin' failed!
(etoolbox)                '\AtBeginEnvironment' will not work.

)) (./casadi-users_guide.aux)
(/usr/share/texlive/texmf-dist/tex/context/base/supp-pdf.mkii
[Loading MPS to PDF converter (version 2006.09.02).]
) (/usr/share/texlive/texmf-dist/tex/latex/oberdiek/epstopdf-base.sty
(/usr/share/texlive/texmf-dist/tex/latex/oberdiek/grfext.sty)
(/usr/share/texlive/texmf-dist/tex/latex/latexconfig/epstopdf-sys.cfg))
(/usr/share/texlive/texmf-dist/tex/latex/hyperref/nameref.sty
(/usr/share/texlive/texmf-dist/tex/generic/oberdiek/gettitlestring.sty))
(./casadi-users_guide.out) (./casadi-users_guide.out)
(/usr/share/texlive/texmf-dist/tex/latex/amsfonts/umsa.fd)
(/usr/share/texlive/texmf-dist/tex/latex/amsfonts/umsb.fd) [1{/var/lib/texmf/fo
nts/map/pdftex/updmap/pdftex.map}] [2] (./casadi-users_guide.toc [3]) [4]
Chapter 1.
[5] [6]
Chapter 2.
[7] [8]
Chapter 3.
(/usr/share/texlive/texmf-dist/tex/latex/base/omscmr.fd)
(/usr/share/texlive/texmf-dist/tex/latex/listings/lstlang1.sty)
(./temp_pytex.py) [9] (./temp_pytex.py) (./temp_pytex.py) (./temp_pytex.py)
(./temp_pytex.py) (./temp_pytex.py) [10] (./temp_pytex.py) [11] [12]
Underfull \hbox (badness 10000) in paragraph at lines 369--370

(./temp_pytex.py) (./temp_pytex.py) [13] (./temp_pytex.py) (./temp_pytex.py)
(./temp_pytex.py) [14] (./temp_pytex.py)
Underfull \hbox (badness 10000) in paragraph at lines 483--485

<mxdraw.pdf, id=338, 587.19376pt x 442.65375pt> <use mxdraw.pdf> [15 <./mxdraw.
pdf>]
Overfull \hbox (1.7628pt too wide) in paragraph at lines 511--512
\OT1/cmr/m/n/12 trix mul-ti-pli-ca-tions and calls to \OT1/cmtt/m/n/12 SXFuncti
on \OT1/cmr/m/n/12 in-stances, can be con-verted into an \OT1/cmtt/m/n/12 SXFun
ction
[16]
Chapter 4.
(./temp_pytex.py) (./temp_pytex.py [17]) (./temp_pytex.py) (./temp_pytex.py)
(./temp_pytex.py) [18] (./temp_pytex.py) (./temp_pytex.py) (./temp_pytex.py)
(./temp_pytex.py) (./temp_pytex.py) [19] (./temp_pytex.py
Overfull \hbox (8.57594pt too wide) in paragraph at lines 1--2
[][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][
][][][][][][][] 
)
Overfull \hbox (8.579pt too wide) in paragraph at lines 2--700
[][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][
][][][][] 
(./temp_pytex.py) (./temp_pytex.py) (./temp_pytex.py) (./temp_pytex.py)
(./temp_pytex.py) (./temp_pytex.py) (./temp_pytex.py) [20]
Chapter 5.
[21] [22]
Overfull \hbox (2.40399pt too wide) in paragraph at lines 817--817
[]                           \OT1/cmtt/m/n/12 # of the oind-th output w.r.t. th
e iind-th input[] 
[23] [24]
Chapter 6.
(./temp_pytex.py) [25] [26] [27] [28]
Chapter 7.
[29] [30]
Chapter 8.

Underfull \vbox (badness 1796) has occurred while \output is active [31]
[32] [33] [34]
Chapter 9.
[35] [36]
Chapter 10.

Underfull \hbox (badness 10000) in paragraph at lines 1129--1129
[]|[]\OT1/cmtt/m/n/8 #include \

Underfull \hbox (badness 10000) in paragraph at lines 1129--1129
[]\OT1/cmtt/m/n/8 "casadi/casadi.hpp"

Underfull \hbox (badness 1303) in paragraph at lines 1130--1130
\OT1/cmr/m/n/8 (string rep-re-sen-ta-tion in-

Underfull \hbox (badness 10000) in paragraph at lines 1130--1130
[]|[]\OT1/cmtt/m/n/8 A <ENTER> \OT1/cmr/m/n/8 (in-ter-ac-tive),

Underfull \hbox (badness 4913) in paragraph at lines 1131--1131
[]|\OT1/cmr/m/n/8 Printing the \OT1/cmr/m/it/8 de-scrip-tion

Underfull \hbox (badness 1303) in paragraph at lines 1131--1131
\OT1/cmr/m/n/8 (string rep-re-sen-ta-tion in-

Underfull \hbox (badness 10000) in paragraph at lines 1131--1131
[]|[]\OT1/cmtt/m/n/8 A.print(); \OT1/cmr/m/n/8 or

Underfull \hbox (badness 10000) in paragraph at lines 1133--1133
[]|[]\OT1/cmtt/m/n/8 ClassName \OT1/cmr/m/n/8 or

Underfull \hbox (badness 10000) in paragraph at lines 1143--1143
[]|[]\OT1/cmtt/m/n/8 d = {'opt1':opt1} \OT1/cmr/m/n/8 or

Overfull \hbox (2.41682pt too wide) in paragraph at lines 1143--1143
[]\OT1/cmtt/m/n/8 d = {}; a['opt1'] = opt1| 

Underfull \hbox (badness 10000) in paragraph at lines 1143--1143
[]|[]\OT1/cmtt/m/n/8 a = Dictionary();

Underfull \hbox (badness 10000) in paragraph at lines 1143--1143
[]|[]\OT1/cmtt/m/n/8 a = Dictionary();

Overfull \hbox (23.66713pt too wide) in paragraph at lines 1144--1144
[]|[]\OT1/cmtt/m/n/8 DMatrix out; f.getOutput(out)| 
[37] (./casadi-users_guide.aux) )
(\end occurred inside a group at level 1)

### simple group (level 1) entered at line 167 ({)
### bottom level
(see the transcript file for additional information)</usr/share/texlive/texmf-d
ist/fonts/type1/public/amsfonts/cm/cmbx10.pfb></usr/share/texlive/texmf-dist/fo
nts/type1/public/amsfonts/cm/cmbx12.pfb></usr/share/texlive/texmf-dist/fonts/ty
pe1/public/amsfonts/cm/cmex10.pfb></usr/share/texlive/texmf-dist/fonts/type1/pu
blic/amsfonts/cm/cmitt10.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/
amsfonts/cm/cmmi10.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfon
ts/cm/cmmi12.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/
cmmi6.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmmi8.p
fb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmr10.pfb></us
r/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmr12.pfb></usr/share
/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmr17.pfb></usr/share/texliv
e/texmf-dist/fonts/type1/public/amsfonts/cm/cmr6.pfb></usr/share/texlive/texmf-
dist/fonts/type1/public/amsfonts/cm/cmr7.pfb></usr/share/texlive/texmf-dist/fon
ts/type1/public/amsfonts/cm/cmr8.pfb></usr/share/texlive/texmf-dist/fonts/type1
/public/amsfonts/cm/cmsl12.pfb></usr/share/texlive/texmf-dist/fonts/type1/publi
c/amsfonts/cm/cmsltt10.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/am
sfonts/cm/cmsy10.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts
/cm/cmsy8.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmt
i10.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmti12.pf
b></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmti8.pfb></usr
/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmtt10.pfb></usr/share
/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmtt12.pfb></usr/share/texli
ve/texmf-dist/fonts/type1/public/amsfonts/cm/cmtt8.pfb></usr/share/texlive/texm
f-dist/fonts/type1/public/amsfonts/symbols/msbm10.pfb>
Output written on casadi-users_guide.pdf (37 pages, 429931 bytes).
Transcript written on casadi-users_guide.log.
python pytex.py
pdflatex -interaction=nonstopmode casadi-users_guide.tex
This is pdfTeX, Version 3.1415926-2.4-1.40.13 (TeX Live 2012/Debian)
 restricted \write18 enabled.
entering extended mode
(./casadi-users_guide.tex
LaTeX2e <2011/06/27>
Babel <v3.8m> and hyphenation patterns for english, dumylang, nohyphenation, lo
aded.
(/usr/share/texlive/texmf-dist/tex/latex/base/book.cls
Document Class: book 2007/10/19 v1.4h Standard LaTeX document class
(/usr/share/texlive/texmf-dist/tex/latex/base/bk12.clo))
(/usr/share/texlive/texmf-dist/tex/latex/graphics/graphicx.sty
(/usr/share/texlive/texmf-dist/tex/latex/graphics/keyval.sty)
(/usr/share/texlive/texmf-dist/tex/latex/graphics/graphics.sty
(/usr/share/texlive/texmf-dist/tex/latex/graphics/trig.sty)
(/usr/share/texlive/texmf-dist/tex/latex/latexconfig/graphics.cfg)
(/usr/share/texlive/texmf-dist/tex/latex/pdftex-def/pdftex.def
(/usr/share/texlive/texmf-dist/tex/generic/oberdiek/infwarerr.sty)
(/usr/share/texlive/texmf-dist/tex/generic/oberdiek/ltxcmds.sty))))
(/usr/share/texlive/texmf-dist/tex/latex/tools/tabularx.sty
(/usr/share/texlive/texmf-dist/tex/latex/tools/array.sty))
(/usr/share/texlive/texmf-dist/tex/latex/a4wide/a4wide.sty
(/usr/share/texlive/texmf-dist/tex/latex/ntgclass/a4.sty))
(/usr/share/texlive/texmf-dist/tex/latex/amsfonts/amsfonts.sty)
(/usr/share/texlive/texmf-dist/tex/latex/amsmath/amsmath.sty
For additional information on amsmath, use the `?' option.
(/usr/share/texlive/texmf-dist/tex/latex/amsmath/amstext.sty
(/usr/share/texlive/texmf-dist/tex/latex/amsmath/amsgen.sty))
(/usr/share/texlive/texmf-dist/tex/latex/amsmath/amsbsy.sty)
(/usr/share/texlive/texmf-dist/tex/latex/amsmath/amsopn.sty))
(/usr/share/texlive/texmf-dist/tex/latex/graphics/color.sty
(/usr/share/texlive/texmf-dist/tex/latex/latexconfig/color.cfg)
(/usr/share/texlive/texmf-dist/tex/latex/graphics/dvipsnam.def))
(/usr/share/texmf/tex/latex/html/html.sty
(/usr/share/texlive/texmf-dist/tex/latex/hyperref/hyperref.sty
(/usr/share/texlive/texmf-dist/tex/generic/oberdiek/hobsub-hyperref.sty
(/usr/share/texlive/texmf-dist/tex/generic/oberdiek/hobsub-generic.sty))
(/usr/share/texlive/texmf-dist/tex/generic/ifxetex/ifxetex.sty)
(/usr/share/texlive/texmf-dist/tex/latex/oberdiek/kvoptions.sty)
(/usr/share/texlive/texmf-dist/tex/latex/hyperref/pd1enc.def)
(/usr/share/texlive/texmf-dist/tex/latex/latexconfig/hyperref.cfg)
(/usr/share/texlive/texmf-dist/tex/latex/url/url.sty))

Package hyperref Message: Driver: hpdftex.

(/usr/share/texlive/texmf-dist/tex/latex/hyperref/hpdftex.def
(/usr/share/texlive/texmf-dist/tex/latex/oberdiek/rerunfilecheck.sty)))
(/usr/share/texlive/texmf-dist/tex/latex/tools/verbatim.sty) (./pytex.sty
(/usr/share/texlive/texmf-dist/tex/latex/fancyvrb/fancyvrb.sty
Style option: `fancyvrb' v2.7a, with DG/SPQR fixes, and firstline=lastline fix 
<2008/02/07> (tvz))
(/usr/share/texlive/texmf-dist/tex/latex/listings/listings.sty
(/usr/share/texlive/texmf-dist/tex/latex/listings/lstmisc.sty)
(/usr/share/texlive/texmf-dist/tex/latex/listings/listings.cfg))
(/usr/share/texlive/texmf-dist/tex/latex/etoolbox/etoolbox.sty
(/usr/share/texlive/texmf-dist/tex/latex/etex-pkg/etex.sty)

Package etoolbox Warning: Patching '\begin' failed!
(etoolbox)                '\AtBeginEnvironment' will not work.

)) (./casadi-users_guide.aux)
(/usr/share/texlive/texmf-dist/tex/context/base/supp-pdf.mkii
[Loading MPS to PDF converter (version 2006.09.02).]
) (/usr/share/texlive/texmf-dist/tex/latex/oberdiek/epstopdf-base.sty
(/usr/share/texlive/texmf-dist/tex/latex/oberdiek/grfext.sty)
(/usr/share/texlive/texmf-dist/tex/latex/latexconfig/epstopdf-sys.cfg))
(/usr/share/texlive/texmf-dist/tex/latex/hyperref/nameref.sty
(/usr/share/texlive/texmf-dist/tex/generic/oberdiek/gettitlestring.sty))
(./casadi-users_guide.out) (./casadi-users_guide.out)
(/usr/share/texlive/texmf-dist/tex/latex/amsfonts/umsa.fd)
(/usr/share/texlive/texmf-dist/tex/latex/amsfonts/umsb.fd) [1{/var/lib/texmf/fo
nts/map/pdftex/updmap/pdftex.map}] [2] (./casadi-users_guide.toc [3]) [4]
Chapter 1.
[5] [6]
Chapter 2.
[7] [8]
Chapter 3.
(/usr/share/texlive/texmf-dist/tex/latex/base/omscmr.fd)
(/usr/share/texlive/texmf-dist/tex/latex/listings/lstlang1.sty)
(./temp_pytex.py) (./pytex_a_1.log [9] [10]) (./temp_pytex.py) (./temp_pytex.py
) [11] (./temp_pytex.py) (./temp_pytex.py) (./pytex_b_4.log) (./temp_pytex.py)
(./temp_pytex.py) (./pytex_b_6.log) [12] [13] [14] (./pytex_b_7.log)
Underfull \hbox (badness 10000) in paragraph at lines 369--370

(./pytex_b_8.log
Overfull \hbox (5.51505pt too wide) in paragraph at lines 2--3
[][][][][] 

Overfull \hbox (5.51505pt too wide) in paragraph at lines 4--5
[][][][][] 

Overfull \hbox (5.51505pt too wide) in paragraph at lines 6--7
[][][][][] 

Overfull \hbox (5.51505pt too wide) in paragraph at lines 8--9
[][][][][] 
)
Overfull \hbox (5.51505pt too wide) in paragraph at lines 10--376
[][][][][] 
(./temp_pytex.py) (./pytex_b_9.log
Overfull \hbox (66.03038pt too wide) in paragraph at lines 1--2
[][][][][][][][][][][][][][][][][][][][][][][][][] 

Overfull \hbox (66.03038pt too wide) in paragraph at lines 2--3
[][][][][][][][][][][][][][][][][][][][][][][][][][][] 
)
Overfull \hbox (66.03038pt too wide) in paragraph at lines 3--384
[][][][][][][][][][][][][][][][][][][][][][][][][][][][][] 
(./pytex_b_10.log [15]) (./pytex_b_11.log
Overfull \hbox (45.03522pt too wide) in paragraph at lines 2--3
[][][][][] 

Overfull \hbox (45.03522pt too wide) in paragraph at lines 4--5
[][][][][] 

Overfull \hbox (7.98291pt too wide) in paragraph at lines 5--6
[][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][] 

Overfull \hbox (45.03522pt too wide) in paragraph at lines 20--21
[][][][][] 

Overfull \hbox (7.98291pt too wide) in paragraph at lines 21--22
[][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][] 

Overfull \hbox (45.03522pt too wide) in paragraph at lines 27--28
[][][][][] 

Overfull \hbox (7.98291pt too wide) in paragraph at lines 28--29
[][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][] 
[16]
Overfull \hbox (45.03522pt too wide) in paragraph at lines 36--37
[][][][][] 

Overfull \hbox (17.24599pt too wide) in paragraph at lines 37--38
[][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][] 

Overfull \hbox (11.07098pt too wide) in paragraph at lines 38--39
[][][][][][][][][][][][][][][][][][][][][][][][][][][][] 

Overfull \hbox (45.03522pt too wide) in paragraph at lines 44--45
[][][][][] 

Overfull \hbox (7.98291pt too wide) in paragraph at lines 45--46
[][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][] 

Overfull \hbox (7.98291pt too wide) in paragraph at lines 46--47
[][][][][][][][][][][][][][][][][][][][][][][][][][][][][] 
) (./temp_pytex.py) (./pytex_b_12.log
Overfull \hbox (44.41768pt too wide) in paragraph at lines 8--9
[][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][] 

Overfull \hbox (56.76768pt too wide) in paragraph at lines 10--11
[][][][][][][][][][][][][][][][][][][][][][][][][][][] 

Overfull \hbox (130.86772pt too wide) in paragraph at lines 12--13
[][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][] 
[17]
Overfull \hbox (167.91774pt too wide) in paragraph at lines 25--26
[][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][] 
) (./pytex_b_13.log
Overfull \hbox (45.03522pt too wide) in paragraph at lines 2--3
[][][][][] 

Overfull \hbox (45.03522pt too wide) in paragraph at lines 4--5
[][][][][] 

Overfull \hbox (7.98291pt too wide) in paragraph at lines 5--6
[][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][] 
) (./pytex_b_14.log [18]) (./temp_pytex.py) (./pytex_c_1.log) (./temp_pytex.py)
 (./pytex_c_2.log) [19] (./temp_pytex.py) (./pytex_c_3.log) (./temp_pytex.py)
(./pytex_c_4.log)
Underfull \hbox (badness 10000) in paragraph at lines 483--485

<mxdraw.pdf, id=586, 587.19376pt x 442.65375pt> <use mxdraw.pdf> [20 <./mxdraw.
pdf>]
Overfull \hbox (1.7628pt too wide) in paragraph at lines 511--512
\OT1/cmr/m/n/12 trix mul-ti-pli-ca-tions and calls to \OT1/cmtt/m/n/12 SXFuncti
on \OT1/cmr/m/n/12 in-stances, can be con-verted into an \OT1/cmtt/m/n/12 SXFun
ction
[21] [22]
Chapter 4.
(./temp_pytex.py) (./pytex_d_1.log [23]) (./temp_pytex.py) (./pytex_d_2.log)
(./temp_pytex.py) (./pytex_d_3.log) (./temp_pytex.py) (./pytex_d_4.log)
(./pytex_d_5.log [24]) (./pytex_d_6.log) (./pytex_d_7.log [25])
(./pytex_d_8.log) (./temp_pytex.py) [26] (./pytex_d_9.log) (./temp_pytex.py)
(./pytex_d_10.log) (./temp_pytex.py) (./pytex_d_11.log) (./temp_pytex.py
[27]) (./pytex_d_12.log) (./temp_pytex.py) (./pytex_d_13.log) (./temp_pytex.py)
 (./pytex_d_14.log) [28] (./temp_pytex.py
Overfull \hbox (8.57594pt too wide) in paragraph at lines 1--2
[][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][
][][][][][][][] 
)
Overfull \hbox (8.579pt too wide) in paragraph at lines 2--700
[][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][][
][][][][] 
(./pytex_d_15.log) (./temp_pytex.py) (./pytex_d_16.log) (./temp_pytex.py)
(./pytex_d_17.log) (./temp_pytex.py) (./pytex_d_18.log [29]) (./temp_pytex.py)
(./pytex_d_19.log) (./temp_pytex.py) (./pytex_d_20.log) (./temp_pytex.py)
(./pytex_d_21.log) (./temp_pytex.py) (./pytex_d_22.log) [30]
Chapter 5.
[31] [32]
Overfull \hbox (2.40399pt too wide) in paragraph at lines 817--817
[]                           \OT1/cmtt/m/n/12 # of the oind-th output w.r.t. th
e iind-th input[] 
[33] [34]
Chapter 6.
(./temp_pytex.py) (./pytex_d_23.log) [35] [36] [37] [38]
Chapter 7.
[39] [40]
Chapter 8.

Underfull \vbox (badness 1796) has occurred while \output is active [41]
[42] [43] [44]
Chapter 9.
[45] [46]
Chapter 10.

Underfull \hbox (badness 10000) in paragraph at lines 1129--1129
[]|[]\OT1/cmtt/m/n/8 #include \

Underfull \hbox (badness 10000) in paragraph at lines 1129--1129
[]\OT1/cmtt/m/n/8 "casadi/casadi.hpp"

Underfull \hbox (badness 1303) in paragraph at lines 1130--1130
\OT1/cmr/m/n/8 (string rep-re-sen-ta-tion in-

Underfull \hbox (badness 10000) in paragraph at lines 1130--1130
[]|[]\OT1/cmtt/m/n/8 A <ENTER> \OT1/cmr/m/n/8 (in-ter-ac-tive),

Underfull \hbox (badness 4913) in paragraph at lines 1131--1131
[]|\OT1/cmr/m/n/8 Printing the \OT1/cmr/m/it/8 de-scrip-tion

Underfull \hbox (badness 1303) in paragraph at lines 1131--1131
\OT1/cmr/m/n/8 (string rep-re-sen-ta-tion in-

Underfull \hbox (badness 10000) in paragraph at lines 1131--1131
[]|[]\OT1/cmtt/m/n/8 A.print(); \OT1/cmr/m/n/8 or

Underfull \hbox (badness 10000) in paragraph at lines 1133--1133
[]|[]\OT1/cmtt/m/n/8 ClassName \OT1/cmr/m/n/8 or

Underfull \hbox (badness 10000) in paragraph at lines 1143--1143
[]|[]\OT1/cmtt/m/n/8 d = {'opt1':opt1} \OT1/cmr/m/n/8 or

Overfull \hbox (2.41682pt too wide) in paragraph at lines 1143--1143
[]\OT1/cmtt/m/n/8 d = {}; a['opt1'] = opt1| 

Underfull \hbox (badness 10000) in paragraph at lines 1143--1143
[]|[]\OT1/cmtt/m/n/8 a = Dictionary();

Underfull \hbox (badness 10000) in paragraph at lines 1143--1143
[]|[]\OT1/cmtt/m/n/8 a = Dictionary();

Overfull \hbox (23.66713pt too wide) in paragraph at lines 1144--1144
[]|[]\OT1/cmtt/m/n/8 DMatrix out; f.getOutput(out)| 
[47] (./casadi-users_guide.aux)

LaTeX Warning: Label(s) may have changed. Rerun to get cross-references right.

 )
(\end occurred inside a group at level 1)

### simple group (level 1) entered at line 167 ({)
### bottom level
(see the transcript file for additional information)</usr/share/texlive/texmf-d
ist/fonts/type1/public/amsfonts/cm/cmbx10.pfb></usr/share/texlive/texmf-dist/fo
nts/type1/public/amsfonts/cm/cmbx12.pfb></usr/share/texlive/texmf-dist/fonts/ty
pe1/public/amsfonts/cm/cmex10.pfb></usr/share/texlive/texmf-dist/fonts/type1/pu
blic/amsfonts/cm/cmitt10.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/
amsfonts/cm/cmmi10.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfon
ts/cm/cmmi12.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/
cmmi6.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmmi8.p
fb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmr10.pfb></us
r/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmr12.pfb></usr/share
/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmr17.pfb></usr/share/texliv
e/texmf-dist/fonts/type1/public/amsfonts/cm/cmr6.pfb></usr/share/texlive/texmf-
dist/fonts/type1/public/amsfonts/cm/cmr7.pfb></usr/share/texlive/texmf-dist/fon
ts/type1/public/amsfonts/cm/cmr8.pfb></usr/share/texlive/texmf-dist/fonts/type1
/public/amsfonts/cm/cmsl12.pfb></usr/share/texlive/texmf-dist/fonts/type1/publi
c/amsfonts/cm/cmsltt10.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/am
sfonts/cm/cmsy10.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts
/cm/cmsy8.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmt
i10.pfb></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmti12.pf
b></usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmti8.pfb></usr
/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmtt10.pfb></usr/share
/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmtt12.pfb></usr/share/texli
ve/texmf-dist/fonts/type1/public/amsfonts/cm/cmtt8.pfb></usr/share/texlive/texm
f-dist/fonts/type1/public/amsfonts/symbols/msbm10.pfb>
Output written on casadi-users_guide.pdf (47 pages, 455267 bytes).
Transcript written on casadi-users_guide.log.
rm -f *.aux *.out *.toc #pytex_*
latex2html -local_icons -info "" -bottom_navigation -no_math -show_section_numbers -scalable_fonts -split 3 casadi-users_guide.tex
This is LaTeX2HTML Version 2008 (1.71)
by Nikos Drakos, Computer Based Learning Unit, University of Leeds.

Revised and extended by:
 Marcus Hennecke, Ross Moore, Herb Swan and others
...producing markup for HTML version 4.0  



Extension: loading /usr/share/latex2html/versions/latin1.pl
HTML version: loading /usr/share/latex2html/versions/html4_0.pl

 *** processing declarations ***

OPENING /home/casadibot/slaves/linuxbot/full/source/documentation/users_guide/casadi-users_guide.tex 

Cannot create directory casadi-users_guide/: File exists, reusing it.
Reusing directory casadi-users_guide/:

Note: Working directory is /home/casadibot/slaves/linuxbot/full/source/documentation/users_guide/casadi-users_guide
Note: Images will be generated in /tmp/l2h7107

texexpand V2008 (Revision 1.12)



Loading /usr/share/latex2html/styles/texdefs.perl...
Package: loading /usr/share/latex2html/styles/book.perl
Package: loading /usr/share/latex2html/styles/graphixx.perl
Package: loading /usr/share/latex2html/styles/graphics-support.perl
Package: loading /usr/share/latex2html/styles/getimagesize.perl
Package: loading /usr/share/latex2html/styles/amsfonts.perl
Loading AMS-fonts...
Package: loading /usr/share/latex2html/styles/amsmath.perl
Package: loading /usr/share/latex2html/styles/more_amsmath.perl
Package: loading /usr/share/latex2html/styles/color.perl
 *** initialising colors ***

(reading colors from /usr/share/latex2html/styles/crayola.txt)

Package: loading /usr/share/latex2html/styles/html.perl
Package: loading /usr/share/latex2html/styles/verbatim.perl
Reading ...
%%%%%%%%%%%%%%%%%%%%%%%'''''''''''''''''''''''''''''''''''''''''''
 *** opening brace #766  is unmatched ***
 preceding: 
\begin<<80>>tex2html_preform<<80>><tex2html_verbatim_mark>verbatim35#\end<<81>>tex2html_preform<<81>>
\codeend
\par
Go to directory of the source tree, create a directory called \texttt<<82>>build<<82>> where all compilation-related files will be created.
\par
\codebegin
\begin<<83>>tex2html_preform<<83>><tex2html_verbatim_mark>verbatim36#\end<<84>>tex2html_preform<<84>>
\codeend
Generate the \texttt<<85>>Makefile<<85>> by typing
\par
\codebegin
\begin<<86>>tex2html_preform<<86>><tex2html_verbatim_mark>verbatim37#\end<<87>>tex2html_preform<<87>>
\codeend
Check the output of CMake if the dependencies are correctly located. The interfaces without underlying libraries and headers won't be compiled.
Now compile the C++ libraries.
\par
\codebegin
\begin<<88>>tex2html_preform<<88>><tex2html_verbatim_mark>verbatim38#\end<<89>>tex2html_preform<<89>>
\codeend
If you wish to use the python interface you can compile it with the \texttt<<90>>python<<90>> target and install it with the \texttt<<91>>install\_python<<91>> target.
\par
\codebegin
\begin<<92>>tex2html_preform<<92>><tex2html_verbatim_mark>verbatim39#\end<<93>>tex2html_preform<<93>>
\codeend

\chapter<<94>>Structure of CasADi<<94>>
In CasADi a powerful symbolic abstraction of mathematical functions is implemented.
In this chapter we will learn how to create general functions out of our model equations, 
how to evaluate them and optionally their derivatives. We also give some instructional
examples to make it more easily understandable.

The backbone of CasADi is centered around some fundamental classes:
\begin<<95>>itemize<<95>>
 \item \texttt<<96>>SX<<96>> -- \emph<<97>>scalar symbolic type<<97>>
 \item \texttt<<98>>SXMatrix<<98>> -- \emph<<728>>sparse matrix with elements of type \texttt<<99>>SX<<99>><<728>>
 \item \texttt<<100>>DMatrix<<100>>  -- \emph<<729>>same as \texttt<<101>>SXMatrix<<101>> but with elements of floating point type<<729>>
 \item \texttt<<102>>FX<<102>> and derived classes -- \emph<<103>>functions<<103>>
 \item \texttt<<104>>MX<<104>> -- \emph<<105>>matrix symbolic type<<105>>
\end<<106>>itemize<<106>>

\begin<<107>>pytexTemplate<<107>><<108>>main<<108>>
from casadi import *
\end<<109>>pytexTemplate<<109>>

\begin<<110>>pytexTemplate<<110>><<111>>maintools<<111>>
from casadi import *
from casadi.tools import *
\end<<112>>pytexTemplate<<112>>

\pytexStart<<113>>empty<<113>>

The following is a listing of available subclasses of FX:
\begin<<114>>pytex<<114>>
import casadi
import casadi.tools
casadi.tools.print_subclasses(casadi.FX)
\end<<115>>pytex<<115>>

\section<<730>>\texttt<<116>>SX<<116>> and \texttt<<117>>SXMatrix<<117>><<730>>
The \texttt<<118>>SX<<118>> type is used to represent symbolic expressions made up by a sequence of unary and binary operations. It uses a syntax similar to a numeric type such as \texttt<<119>>float<<119>> in Python or a \texttt<<120>>double<<120>> in C/C++, but instead of calculating the expressions numerically, the \texttt<<121>>SX<<121>> will build up an expression. The type overloads most common operations and can also be used instead of container classes such as \texttt<<122>>numpy.array<<122>> in Python or \texttt<<123>>std::vector;SPMlt;;SPMgt;<<123>> in C++'s Standard Template Library (STL).

Though it is possible and somtimes benificial, we shall not work with the \texttt<<124>>SX<<124>> type directly in this tutorial. Instead we shall work with a \emph<<125>>sparse matrix type<<125>> called \texttt<<126>>SXMatrix<<126>>, whose elements are \texttt<<127>>SX<<127>> instances. \texttt<<128>>SXMatrix<<128>> uses an everything-is-a-matrix type syntax that should be familiar to Matlab users, which means that scalars can be represented as 1-by-1 matrices and vectors as $n$-by-1 matrices. To store its element, it uses a general sparse matrix format comparible to that used for sparse matrices in Matlab\footnote<<731>>To be more precise, the storage format used is \emph<<129>>compressed row storage<<129>><<731>>.

To see how it works in practice, start an interactive Python shell (e.g. by typing \texttt<<130>>ipython<<130>> from a Linux terminal or inside a integrated development environment such as Spyder) and import CasADi using the command:\footnote<<732>>In C++, include the core header files through ''\texttt<<131>>\#include ;SPMquot;symbolic/casadi.hpp;SPMquot;<<131>>''. Classes and functions are defined in the namespace \texttt<<132>>CasADi<<132>>. In Octave, the CasADi module is imported by simply invoking \texttt<<133>>casadi<<133>><<732>>

\pytexStart<<134>>empty<<134>>

\begin<<135>>pytex<<135>>
from casadi import *
\end<<136>>pytex<<136>>

Now create the variable \texttt<<137>>x<<137>> using the syntax (cf. the function \texttt<<138>>sym<<138>> in Matlab's Symbolic Toolbox)\footnote<<733>>In C++, since it is statically typed, you need to specify the return type, here \texttt<<139>>SXMatrix<<139>>. To find the return types for a CasADi function, use the C++ API docs on the website<<733>>:

\begin<<140>>pytex<<140>>
x = ssym(;SPMquot;x;SPMquot;)
\end<<141>>pytex<<141>>

Note that the string passed is only the display name, not the identifier. Multiple variables can have the same name, but still be different. You can also create vectors or matrices of variables using by supplying additional arguments to \texttt<<142>>ssym<<142>>:
\begin<<143>>pytex<<143>>
y = ssym(;SPMquot;y;SPMquot;,5)   # A 5-by-1 matrix, i.e. a vector, with symbolic variables
Z = ssym(;SPMquot;Z;SPMquot;,4,2) # A 4-by-2 matrix with symbolic variables
\end<<144>>pytex<<144>>

Note that \texttt<<145>>ssym<<145>> is a function which returns an \texttt<<146>>SXMatrix<<146>> instance. When variables have been declared, expressions can now be formed in an intuitive way:
\begin<<147>>pytex<<147>>
f = x**2 + 10  # ;SPMquot;x**y;SPMquot; corresponds to ;SPMquot;pow(x,y);SPMquot; in C++
f = sqrt(f)
print ;SPMquot;f = ;SPMquot;, f
\end<<148>>pytex<<148>>

You can also create \texttt<<149>>SXMatrix<<149>> instances \emph<<150>>without<<150>> any symbolic variables\footnote<<151>>In C++, class<<151>>:
\begin<<152>>pytex<<152>> 
B1 = SXMatrix.zeros(4,5)  # a dense 4-by-5 empty matrix with all zeros
B2 = SXMatrix.sparse(4,5) # a sparse 4-by-5 empty matrix with all zeros
B3 = SXMatrix.ones(4,5)   # a dense 4-by-5 matrix filled with ones
B4 = SXMatrix.eye(4)      # a sparse 4-by-4 matrix with ones on the diagonal
\end<<153>>pytex<<153>>

Note the difference between a sparse matrix with \emph<<154>>structural<<154>> zeros and a dense matrix with \emph<<155>>actual<<155>> zeros. When printing an expression with structural zeros, these will be represented as $00$ to distinguish them from actual zeros $0$.

Elements are accessed and set using a bracket syntax, which also updates the sparsity pattern. Note that in C++ and Python (and thus also in CasADi) indices start with zero:
\begin<<156>>pytex<<156>> 
print B1[0,0]   # print elements [0,0] (Python is zero-based!)
print B2[-1,-1] # print the last element of the last row
print B3[:,2]   # print all elements in the 3rd column
B4[2:4,1]=[7,3] # set [2,1] to 7 and [3,1] to 3
print B4
\end<<157>>pytex<<157>>

Remember to pass two arguments if you wish to access a matrix entry. If you call the same function using \emph<<158>>one<<158>> index, is interpreted as accesssing the (structural) nonzeros of the matrix:
\begin<<159>>tex2html_preform<<159>><tex2html_verbatim_mark>verbatim40#\end<<160>>tex2html_preform<<160>>

There is a growing set of operations that can be performed with the \texttt<<161>>SXMatrix<<161>>, including:
\begin<<162>>itemize<<162>>
 \item Calculus: E.g. <tex2html_verb_mark>1<tex2html_verb_mark>: Jacobian of expression \texttt<<163>>f<<163>> with respect to expression \texttt<<164>>x<<164>>, see also the \texttt<<165>>FX<<165>> member \emph<<166>>function<<166>> \texttt<<167>>jacobian<<167>> below.
 \item Algebra: E.g. <tex2html_verb_mark>2<tex2html_verb_mark>: Can be used to give a symbolic expression for $x = A^<<168>>-1<<168>> \, b$.
\end<<169>>itemize<<169>>
It is typically uncomplicated to add new such functions whenever they appear in applications.

\section<<734>>\texttt<<170>>DMatrix<<170>><<734>>
\texttt<<171>>DMatrix<<171>> is very similar to \texttt<<172>>SXMatrix<<172>> (in fact, they are just two template instantiations of the same C++ class \texttt<<173>>CasADi::Matrix;SPMlt;\,T\,;SPMgt;<<173>>), but with the difference that the nonzero elements are numerical values and not \texttt<<174>>SX<<174>> expressions. The syntax is also the same, except for functions such as \texttt<<175>>ssym<<175>> or \texttt<<176>>jacobian<<176>> which has no equivalent.

\texttt<<177>>DMatrix<<177>> is mainly used for storing matrices in CasADi and as inputs and outputs of functions. It is \emph<<178>>not<<178>> intended to be used for computationally intensive calculations. For this purpose, use \texttt<<179>>numpy<<179>> or \texttt<<180>>scipy<<180>> matrices in Python or an expression template based library such as \texttt<<181>>eigen<<181>>, \texttt<<182>>ublas<<182>> or \texttt<<183>>MTL<<183>> in C++. Conversion between the types is usually straightforward:
\begin<<184>>tex2html_preform<<184>><tex2html_verbatim_mark>verbatim41#\end<<185>>tex2html_preform<<185>>

More usage examples for \texttt<<186>>SX<<186>> can be found in the tutorials at \texttt<<187>>casadi.org<<187>>. For documentation of particular functions of this class (and others), find the ``C++ API docs'' on the website and search for information about \texttt<<188>>CasADi::Matrix;SPMlt;\,T\,;SPMgt;<<188>>.

\section<<735>>\texttt<<189>>FX<<189>> and derived classes<<735>> \label<<190>>sec:fx<<190>>
CasADi contains a number of functions that all derive from the \texttt<<191>>FX<<191>> base class. This includes functions that are defined by a symbolic expression, ODE/DAE integrators, QP solvers, NLP solvers etc.

The basic usage skeleton of all these functions are:
\begin<<192>>tex2html_preform<<192>><tex2html_verbatim_mark>verbatim42#\end<<193>>tex2html_preform<<193>>

In Section \ref<<194>>sec:ad_numeric<<194>>, we extend this skeleton to also includes derivatives.

As an alternative to calling \texttt<<195>>getOutput<<195>> etc., you can also directly access the internal matrices (which are of type \texttt<<196>>DMatrix<<196>>). This can decrease overhead and shorten the code, but must be used with caution, since changing the \emph<<197>>structure<<197>> of these matrices can cause CasADi to crash.
\begin<<198>>tex2html_preform<<198>><tex2html_verbatim_mark>verbatim43#\end<<199>>tex2html_preform<<199>>

Evaluating \texttt<<200>>f<<200>> again, will change the output matrix internal to f and hence the reference \texttt<<201>>f.output()<<201>>. If you wish to retain the old matrix, make a deep copy first. In fact, \texttt<<202>>f.getOutput()<<202>> behaves as \texttt<<203>>DMatrix(f.output())<<203>>.
\begin<<204>>tex2html_preform<<204>><tex2html_verbatim_mark>verbatim44#\end<<205>>tex2html_preform<<205>>

Note that all functions are multiple (sparse, matrix-valued) input, multiple (sparse, matrix-valued) output.

One of the \texttt<<206>>FX<<206>> derived classes is \texttt<<207>>SXFunction<<207>>, which defines a function given a symbolic expression. Its constructor is:
\begin<<208>>tex2html_preform<<208>><tex2html_verbatim_mark>verbatim45#\end<<209>>tex2html_preform<<209>>

There is no mechanism to distinguish the nature of \texttt<<210>>FX<<210>> functions. For example, any \texttt<<211>>FX<<211>> with \texttt<<212>>DAE\_NUM\_IN<<212>> inputs and \texttt<<213>>DAE\_NUM\_OUT<<213>> outputs can be considered to represent a dae function. The CasADi used to generate this documentation has:
\begin<<214>>pytexoutput<<214>>
print ;SPMquot;DAE_NUM_IN = ;SPMquot;, DAE_NUM_IN
print ;SPMquot;DAE_NUM_OUT = ;SPMquot;, DAE_NUM_OUT
\end<<215>>pytexoutput<<215>>
There are a couple of global constants starting with \texttt<<216>>DAE\_<<216>> that together constitute the \emph<<217>>input/output scheme<<217>> of a dae. You can look these up in the API documentation or the python docstrings. You should use these constants and not replace them by the numerical values they happen to have in your version of CasADi, as they might change in the future.\\ 

For example, here is an excerpt from the documentation for the constructor of a \texttt<<218>>CVodesIntegrator<<218>>:
\begin<<219>>pytexoutput<<219>>
docs = CVodesIntegrator.__init__.__doc__.split(;SPMquot;\n;SPMquot;)
start = docs.index(filter(lambda x: ;SPMquot;DAEOutput;SPMquot; in x,docs)[0])
print ;SPMquot;\n;SPMquot;.join(docs[start:start+4+2*DAE_NUM_OUT])
\end<<220>>pytexoutput<<220>>

Helper functions are available to construct lists of objects that adhere to a particular scheme. For example, to create a list of a \texttt<<221>>DAEOutput<<221>> scheme, you use \texttt<<222>>daeOut<<222>>:

\begin<<223>>pytex<<223>>
print daeOut()
print daeOut(ode=ssym(;SPMquot;fx;SPMquot;))
print daeOut(alg=ssym(;SPMquot;fz;SPMquot;),ode=ssym(;SPMquot;fx;SPMquot;))
\end<<224>>pytex<<224>>

Consult the python docstrings for more information of how to use these helper functions:
\begin<<225>>pytexoutput<<225>>
print daeOut.__doc__
\end<<226>>pytexoutput<<226>>

All derived classes of \texttt<<227>>FX<<227>> come with a range of options that can be set. The API documentation shows the list of available options, along with their default values and descriptions. For example, here is an excerpt from the documentation for \texttt<<228>>SXFunction<<228>>:

\begin<<229>>pytexoutput<<229>>
docs = SXFunction.__doc__.split(;SPMquot;\n;SPMquot;)
start = docs.index(filter(lambda x: ;SPMquot;List of available options;SPMquot; in x,docs)[0])
print ;SPMquot;\n;SPMquot;.join(docs[start:start+50])
print ;SPMquot;...;SPMquot;
\end<<230>>pytexoutput<<230>>

You can also query such a list from any object:
\begin<<231>>pytex<<231>>
x = ssym(;SPMquot;x;SPMquot;)
f = SXFunction([x],[x])
f.init()
f.printOptions()
\end<<232>>pytex<<232>>

\begin<<233>>pytexoutput<<233>>
docs = SXFunction.__doc__.split(;SPMquot;\n;SPMquot;)
start = docs.index(filter(lambda x: ;SPMquot;List of available options;SPMquot; in x,docs)[0])
print ;SPMquot;\n;SPMquot;.join(docs[start:start+15])
print ;SPMquot;...;SPMquot;
\end<<234>>pytexoutput<<234>>

Two options commonly used during debugging, are ;SPMquot;verbose;SPMquot; (a boolean) and ;SPMquot;monitor;SPMquot;.
The latter allows to specify a list of keywords that each trigger some numerical output to be dumped to the screen when the function is evaluated. A classic example to monitor the objective and constraint function values during NLP solution is as follows:
\begin<<235>>tex2html_preform<<235>><tex2html_verbatim_mark>verbatim46#\end<<236>>tex2html_preform<<236>>

Again check the API documentation for details. For example, here is an excerpt from the documentation for of \texttt<<237>>IpoptSolver<<237>>:
\begin<<238>>pytexoutput<<238>>
docs = IpoptSolver.__doc__.split(;SPMquot;\n;SPMquot;)
start = docs.index(filter(lambda x: ;SPMquot;List of available monitors;SPMquot; in x,docs)[0])
print ;SPMquot;\n;SPMquot;.join(docs[start:start+15])
print ;SPMquot;...;SPMquot;
\end<<239>>pytexoutput<<239>>

\section<<736>>The \texttt<<240>>MX<<240>> symbolics<<736>>

\pytexStart<<241>>main<<241>>

Let us perform a simple operation using the \texttt<<242>>SXMatrix<<242>> above:
\begin<<243>>pytex<<243>>
x = ssym(;SPMquot;x;SPMquot;,2,2)
y = ssym(;SPMquot;y;SPMquot;)
f = 3*x + y
print ;SPMquot;f = ;SPMquot;, f
\end<<244>>pytex<<244>>

As you can see, the output of this operaton is a 2-by-2 matrix.

Note how the multiplication and the addition were performed elementwise and new expressions (of type $SX$) were created for each entry of the result matrix.

We shall now introduce a second, more general \emph<<245>>matrix expression<<245>> type \texttt<<246>>MX<<246>>. The \texttt<<247>>MX<<247>> type allows, like \texttt<<248>>SX<<248>>, to build up expressions consisting of a sequence of elementary operations. But unlike \texttt<<249>>SX<<249>>, these elementary operations are not restricted to be scalar unary or binary operations ($\mathbb<<250>>R<<250>> \rightarrow \mathbb<<251>>R<<251>>$ or $\mathbb<<252>>R<<252>> \times \mathbb<<253>>R<<253>> \rightarrow \mathbb<<254>>R<<254>>$. Instead the elementary operations that are used to form \texttt<<255>>MX<<255>> expressions are allowed to be general \emph<<256>>multiple sparse-matrix valued<<256>> input, \emph<<257>>multiple sparse-matrix valued<<257>> output functions: $\mathbb<<258>>R<<258>>^<<259>>n_1 \times m_1<<259>> \times \ldots \times \mathbb<<260>>R<<260>>^<<261>>n_N \times m_N<<261>> \rightarrow \mathbb<<262>>R<<262>>^<<263>>p_1 \times q_1<<263>> \times \ldots \times \mathbb<<264>>R<<264>>^<<265>>p_M \times q_M<<265>>$. In particular, we allow \emph<<266>>calls<<266>> to functions of type \texttt<<267>>FX<<267>> (including calls to ODE integrators and \texttt<<268>>SXFunction<<268>> instances).

The syntax of \texttt<<269>>MX<<269>> is intended to mirror that of \texttt<<270>>SXMatrix<<270>>:
\begin<<271>>pytex<<271>>
x = msym(;SPMquot;x;SPMquot;,2,2)
y = msym(;SPMquot;y;SPMquot;)
f = 3*x + y
print ;SPMquot;f = ;SPMquot;, f
\end<<272>>pytex<<272>>

where \texttt<<273>>msym<<273>> has replaced \texttt<<274>>ssym<<274>>.

Note that this operation required only 2 elementary operations (one multiplication and one addition) using \texttt<<275>>MX<<275>> symbolics, whereas the \texttt<<276>>SX<<276>> symbolics required 8 (2 for each element of the resulting matrix). \texttt<<277>>MX<<277>> is thus more economical when working with operations that are naturally vector or matrix valued. It is also much more general since we allow calls to arbitrary functions that cannot be expanded in terms of elementary operations (like a call to CVodes). <tex2html_comment_mark>20

\texttt<<278>>MX<<278>> supports getting and setting elements, using the same syntax as \texttt<<279>>SXMatrix<<279>>, but the way it is implemented is very different. Test, for example, to print the first column of a 2-by-2 symbolic variable:
\begin<<280>>pytex<<280>>
x = msym(;SPMquot;x;SPMquot;,2,2)
print x[:,0] 
\end<<281>>pytex<<281>>

The output should be understood as a (linear) mapping from nonzeros 0 and 2 of the expression \texttt<<282>>x<<282>> to a new expression of dimension 2-by-1.

Similar outputs can be expected when trying to set elements:
\begin<<283>>pytex<<283>>
x = msym(;SPMquot;x;SPMquot;,2)
A = MX.sparse(2,2)
A[0,0] = x[0]
A[1,1] = x[0]+x[1]
print A
\end<<284>>pytex<<284>>

This time expression \texttt<<285>>A<<285>> becomes a mapping from \texttt<<286>>x<<286>> to a sparse 2-by-2 matrix. The interpretation of the cryptic output is that \texttt<<287>>A<<287>> is a linear mapping from $x$ and $x[0]+x[1]$ onto the diagonal of a (sparse) 2-by-2 matrix. The first nonzero of this mapping is the 0th nonzero of the 0th dependency ($x$) and the second nonzero is the 0th nonzero of the first dependency ($x[0]+x[1]$). 

Linear mappings, of the type you have seen here, is also the the result of several other operations that you might perform on an expression, including (but not limited to) matrix transposes, horizontal and vertical concatenations, resizings and reshapings.

This output tend to become quite hard to understand. An alternative (but not always better) way is to represent the function is as a graph:

\begin<<288>>minipage<<288>>[t]<<289>>0.45\textwidth<<289>>
\texttt<<290>>from casadi import tools<<290>> \\ 
\texttt<<291>>tools.dotdraw(A)<<291>> \\ 
\end<<292>>minipage<<292>>
\begin<<293>>minipage<<293>>[t]<<294>>0.45\textwidth<<294>>
\begin<<295>>center<<295>>
\includegraphics[width=\textwidth]<<296>>mxdraw<<296>>
\end<<297>>center<<297>>
\end<<298>>minipage<<298>>

Using this feature, which is still under development, requires that you have installed the Python package \emph<<299>>pydot<<299>>. We actively work on getting the expressions more easier to grasp.

\texttt<<300>>MX<<300>> expressions may contain calls to CasADi functions. To embed a call to an \texttt<<301>>FX<<301>>-derived function (e.g. \texttt<<302>>SXFunction<<302>> or \texttt<<303>>CVodesIntegrator<<303>>, see Section \ref<<304>>chapter:integrators<<304>>), you use the syntax:
\begin<<305>>tex2html_preform<<305>><tex2html_verbatim_mark>verbatim47#\end<<306>>tex2html_preform<<306>>

Remember to put the brackets around the output even if the function only has a single output.

Expressions formulated using \texttt<<307>>MX<<307>> expressions can be used to formulate functions of type \texttt<<308>>MXFunction<<308>>:
\begin<<309>>tex2html_preform<<309>><tex2html_verbatim_mark>verbatim48#\end<<310>>tex2html_preform<<310>>

\section<<737>>Mixing \texttt<<311>>SX<<311>> and \texttt<<312>>MX<<312>><<737>>
You can \emph<<313>>not<<313>> multiply an \texttt<<314>>SXMatrix<<314>> with a \texttt<<315>>MX<<315>>, or perform any other operation to mix the two in the same expression graph. You can, however, as mentioned above, include calls to an \texttt<<316>>SXFunction<<316>> in an \texttt<<317>>MX<<317>> graph. This is often a good idea since \texttt<<318>>SXFunction<<318>> is several times faster than \texttt<<319>>MXFunction<<319>> when dealing with small to medium size expressions (up to some thousands of variables). It is also much more stable and contains fewer bugs. 

The \texttt<<320>>SX<<320>> expressions is thus intended to be used for low level operations (for example the DAE right hand side), whereas the \texttt<<321>>MX<<321>> expressions act as a glue and enables the formulation of e.g. the constraint function of an NLP (which might contain calls to ODE/DAE integrators, or might simply be too large to expand as one big expression).

An \texttt<<322>>MXFunction<<322>> which only contains built-in operations (e.g. +, *, linear mappings, matrix multiplications and calls to \texttt<<323>>SXFunction<<323>> instances, can be converted into an \texttt<<324>>SXFunction<<324>> using the syntax:
\begin<<325>>tex2html_preform<<325>><tex2html_verbatim_mark>verbatim49#\end<<326>>tex2html_preform<<326>>

This might speed up the calculations significantly, but might also cause extra memory overhead.

\chapter<<327>>Working with CasADi's types<<327>>

This chapter aims to give you an in-depth overview of available manipulations on the CasADi primitives, with a focus on the matrix types \texttt<<328>>MX<<328>> and \texttt<<329>>SXMatrix<<329>>.

\section<<330>>Indexing and slicing<<330>>
CasADi offers a variety of different ways to get or set specific elements or blocks of elements in matrix types. Most slicing techniques fall into one of the following two categories:

\begin<<331>>description<<331>>
\item[nonzero access] aims at non-zeros, specified by their (single) index 
\item[full access] aims at elements in general -- which may well be structural zeros --  specified by a (row, col) pair.
\end<<332>>description<<332>>

This section gives an exhaustive overview of the possibilities of indexing and slicing. The methods can be used both for setting and getting and they apply to all matrix types: \texttt<<333>>MX<<333>>, \texttt<<334>>SMatrix<<334>>, \texttt<<335>>DMatrix<<335>>, \texttt<<336>>IMatrix<<336>>.

In python and C++ indexing starts from zero, while in octave indexing starts from 1.
In python, it is customary to use negative indices to specify an index counted from the end of a list. CasADi supports this, too.

\subsection<<337>>Getting and setting<<337>>

\pytexStart<<338>>main<<338>>

Each type of slicing comes with a get or set variant.
\begin<<339>>pytex<<339>>
M = DMatrix([[3,7],[4,5]])
print M[0,:]  # Get variant
M[0,:] = 1    # Set variant
print M
\end<<340>>pytex<<340>>

Unlike numpy, CasADi slices are not views into the data of the left hand side; rather, a slice access copies the data. As a result, the matrix $M$ is not changed in the following examples: 
\begin<<341>>pytex<<341>>
M = DMatrix([[3,7],[4,5]])
A = M[0,:]
A.set([1,1])
print A
print M
\end<<342>>pytex<<342>>

\begin<<343>>pytex<<343>>
M = DMatrix([[3,7],[4,5]])
M[0,:].set([1,1])
print M
\end<<344>>pytex<<344>>

\begin<<345>>pytex<<345>>
M = DMatrix([[3,7],[4,5]])
M[0,:][0,0] = 1 
print M
\end<<346>>pytex<<346>>

\subsection<<347>>Flavours of slices<<347>>

\paragraph<<348>>Scalar access<<348>> is used to target individual elements. The \emph<<349>>nonzero access<<349>> flavour uses one number, the non-zero index, in rectangular brackets. The \emph<<350>>full access<<350>> flavour uses two.

An example with a dense matrix:
\begin<<351>>pytexoutput<<351>>
M = DMatrix([[3,7],[4,5]])

def lprint(s):
  print s,;SPMquot;=;SPMquot;, eval(s)
 
def lprints(): 
  lprint(;SPMquot;M;SPMquot;)
  lprint(;SPMquot;M[0];SPMquot;)
  lprint(;SPMquot;M[1];SPMquot;)
  lprint(;SPMquot;M[2];SPMquot;)
  lprint(;SPMquot;M[3];SPMquot;)
  lprint(;SPMquot;M[-1];SPMquot;)
  lprint(;SPMquot;M[-2];SPMquot;)
  lprint(;SPMquot;M[0,0];SPMquot;)
  lprint(;SPMquot;M[0,1];SPMquot;)
  lprint(;SPMquot;M[1,0];SPMquot;)
  lprint(;SPMquot;M[1,1];SPMquot;)
  lprint(;SPMquot;M[-1,-1];SPMquot;)
  
lprints()
\end<<352>>pytexoutput<<352>>

An example with a sparse matrix:
\begin<<353>>pytexoutput<<353>>
M = diag([3,4,5,6])

lprints()
\end<<354>>pytexoutput<<354>>

\paragraph<<355>>Slice access<<355>> is the most common way to access a range of elements at once.
The distinction between \emph<<356>>nonzero access<<356>> and \emph<<357>>full access<<357>> is given, again, by the use of either one or two items in the rectangular brackets.
CasADi supports the full range of python slices.

\begin<<358>>pytexoutput<<358>>
M = DMatrix([[3,7,8,9],[4,5,6,1]])
lprint(;SPMquot;M;SPMquot;)
lprint(;SPMquot;M[:];SPMquot;)    # [3,7,8,9,4,5,6,1]
lprint(;SPMquot;M[1:];SPMquot;)   # [  7,8,9,4,5,6,1]
lprint(;SPMquot;M[:-1];SPMquot;)  # [3,7,8,9,4,5,6  ]
lprint(;SPMquot;M[1:4];SPMquot;)  # [  7,8,9        ]
lprint(;SPMquot;M[::3];SPMquot;)  # [3,    9,    6  ]
lprint(;SPMquot;M[1,:];SPMquot;)  # [[4,  5,  6,  1 ]]
lprint(;SPMquot;M[:,0];SPMquot;)  # [[3],[4]]
lprint(;SPMquot;M[0,1];SPMquot;)  # 7
lprint(;SPMquot;M[:,1:];SPMquot;) # [[7,8,9],[5,6,1]]
\end<<359>>pytexoutput<<359>>

\paragraph<<360>>List access<<360>> are similar to slices in effect, but more flexible.

\begin<<361>>pytexoutput<<361>>
M = DMatrix([[3,7,8,9],[4,5,6,1]])
lprint(;SPMquot;M;SPMquot;)
lprint(;SPMquot;M[[0,1,2]];SPMquot;)      # [3,7,8]
lprint(;SPMquot;M[[6,1,3]];SPMquot;)      # [6,7,9]
lprint(;SPMquot;M[0,[0,3]];SPMquot;)      # [[3,  9]]
lprint(;SPMquot;M[[1,0],[0,3]];SPMquot;)  # [[4,  1],[3,  9]]
\end<<362>>pytexoutput<<362>>

\paragraph<<363>>Simple IMatrix access<<363>> does repeated scalar access with a custom result shape. The user specifies \texttt<<364>>IMatrix<<364>>'es as item(s) in the rectangular brackets.  The result takes over the shape/sparsity of the supplied \texttt<<365>>IMatrix<<365>>.

In the \emph<<366>>nonzero access<<366>> style, each number of the \texttt<<367>>IMatrix<<367>> supplied is used as non-zero index into the left hand side matrix. In the \emph<<368>>full access<<368>> style, both \texttt<<369>>IMatrix<<369>>'es must have the same sparsity. Common non-zeros of the Imatrix'es form (row,col) pairs to access the left hand side.

\begin<<370>>pytex<<370>>
M = DMatrix([[3,7,8,9],[4,5,6,1]])
k = IMatrix([[0],[1]])
print M[k]    # [[3],[7]]
k = IMatrix([[0,1],[3,6]])
print M[k]    # [[3,  7 ],[9,  6 ]]
k = diag(range(4))
print M[k]    # diag([3,7,8,9])
\end<<371>>pytex<<371>>

\begin<<372>>pytex<<372>>
M = DMatrix([[3,7,8,9],[4,5,6,1]])
i = IMatrix([[0],[1]])
j = IMatrix([[2],[3]])
print M[i,j]    # [[8,1]]
i = diag([0,0,1,1])
j = diag([0,1,2,3])
print M[i,j]    # diag([3,7,6,1])
\end<<373>>pytex<<373>>

\paragraph<<738>>Mixed \texttt<<374>>IMatrix<<374>> access<<738>> deals with \emph<<375>>nonzero access<<375>> in a row or column wise fashion. Given a slice in the rows place and an \texttt<<376>>IMatrix<<376>> in the columns place, this flavour lets act \emph<<739>>simple \texttt<<377>>IMatrix<<377>> access<<739>> on each row individually. The results of all these \emph<<740>>simple \texttt<<378>>IMatrix<<378>> access<<740>> are concatenated vertically.

A similar definition holds for an IMatrix in the columns place, and a slice in the rows place of the double element rectangular bracket.

\begin<<379>>pytex<<379>>
M = DMatrix([[3,7,8,9],[4,5,6,1]])
j = IMatrix([[0],[1]])
print M[0,j]    # [[3],[7]]
print M[1,j]    # [[4],[5]]
print M[:,j]    # [[3],[7],[4],[5]]
\end<<380>>pytex<<380>>
\begin<<381>>pytex<<381>>
j = diag([0,2])
print M[:,j]    # [[3,  00 ],[00,  8 ],[4,  00 ],[00,  6 ]]
i = IMatrix([[0,1],[1,0]])
print M[i,:2]   # [[3,  4,  7,  5 ],[4,  3,  5,  7 ]]
\end<<382>>pytex<<382>>

\paragraph<<383>>Sparsity access<<383>> involves slicing with a sparsity pattern o fthe same shape as the left hand side. For each non-zero in the slice item, the element of the left hand side with the same (row, col) pair is selected.
\begin<<384>>pytex<<384>>
M = DMatrix([[3,7,8],[4,5,6],[1,2,9]])
print M[sp_diag(3)]   # diag([3,5,9])
\end<<385>>pytex<<385>>

\section<<386>>Sparsity tools<<386>>

Sparsities are easily visualised with the \texttt<<387>>spy<<387>> command:

\begin<<388>>pytex<<388>>
sp_diag(3).spy()
\end<<389>>pytex<<389>>

\subsection<<390>>Sparsity constructors<<390>>
There are several options to build sparse CasADi matrix types:

\begin<<391>>itemize<<391>>
 \item Start from an empty matrix and add elements by using indexing/slicing in a setting mode.
 \item Use sparsity contructors
 \item Convert from scipy sparse matrices
\end<<392>>itemize<<392>>

\begin<<393>>pytex<<393>>
print DMatrix(sp_tril(3),1)          # [[1,  00,  00 ], [1,  1,  00 ], [1,  1,  1 ]]
print DMatrix(sp_tril(3),range(6))  # [[0,  00,  00 ], [1,  2,  00 ], [3,  4,  5 ]]
\end<<394>>pytex<<394>>

\paragraph<<395>>diagonal<<395>>
\begin<<396>>pytex<<396>>
sp_diag(3).spy()
\end<<397>>pytex<<397>>

\paragraph<<398>>triangular<<398>>

\begin<<399>>pytex<<399>>
sp_tril(3).spy()
\end<<400>>pytex<<400>>

\paragraph<<401>>banded<<401>>
\begin<<402>>pytex<<402>>
sp_band(3,1).spy()
print ;SPMquot;;SPMquot;
sp_band(3,-1).spy()
\end<<403>>pytex<<403>>

\paragraph<<404>>row and columsn slices<<404>>
\begin<<405>>pytex<<405>>
sp_rowcol([0,3],[1,2],4,4).spy()
\end<<406>>pytex<<406>>

\paragraph<<407>>(row,col) pairs<<407>>
\begin<<408>>pytex<<408>>
sp_triplet(2,4,[0,1,0,0],[0,1,2,3]).spy()
\end<<409>>pytex<<409>>

\subsection<<410>>Sparsity operators<<410>>

The \texttt<<411>>+<<411>> operator is overloaded for sparsity patterns to perform an \emph<<412>>or<<412>> operation:

\begin<<413>>pytex<<413>>
(sp_diag(3)+sp_band(3,1)).spy()
\end<<414>>pytex<<414>>

The \texttt<<415>>*<<415>> operator is overloaded for sparsity patterns to perform an \emph<<416>>and<<416>> operation:

\begin<<417>>pytex<<417>>
(sp_tril(4)*sp_rowcol([2,3],range(4),4,4)).spy()
\end<<418>>pytex<<418>>

\chapter<<741>>Automatic differentiation\label<<419>>chapter:ad<<419>><<741>>
The most central functionality of CasADi is \emph<<420>>algorithmic (or automatic) differentiation<<420>> (AD).

Assume a function $\mathbf<<421>>R<<421>>^N \rightarrow \mathbf<<422>>R<<422>>^M$:
\begin<<423>>equation<<423>>
 y = f(x)
\end<<424>>equation<<424>>

\emph<<425>>Forward mode<<425>> directional derivatives can be used to calculate Jacobian-times-vector products:
\begin<<426>>equation<<426>>
 y_<<742>>\text<<427>>fsens<<427>><<742>> = \frac<<428>>\partial f<<428>><<429>>\partial x<<429>> \, x_<<743>>\text<<430>>fseed<<430>><<743>>
\end<<431>>equation<<431>>
We will refer to the mulitplying vector as the \emph<<432>>seed<<432>> vector and the result as the \emph<<433>>sensitivity<<433>> vector.

Similarily, \emph<<434>>adjoint mode<<434>> directional derivatives can be used to calculate Jacobian-transposed-times-vector products:
\begin<<435>>equation<<435>>
 x_<<744>>\text<<436>>asens<<436>><<744>> = \left(\frac<<437>>\partial f<<437>><<438>>\partial x<<438>>\right)^<<745>>\text<<439>>T<<439>><<745>> \, y_<<746>>\text<<440>>aseed<<440>><<746>>
\end<<441>>equation<<441>>

Both forward and adjoint directional derivatives are calculated at a cost proportinal to evaluating $f(x)$, \emph<<442>>regardless of the dimension of $x$<<442>>.

CasADi is also able to generate complete, \emph<<443>>sparse<<443>> Jacobians efficiently. Internally, the algorithm it will use for this depends on the particular \texttt<<444>>FX<<444>> class but in most cases consists of the following steps:
\begin<<445>>itemize<<445>>
 \item Automatically detect the sparsity pattern of the Jacobian
 \item Use graph coloring techniques to find a small number of forward and/or directional derivatives needed to construct the complete Jacobian
 \item Calculate the directional derivatives numerically or symbolically
 \item Assemble the complete Jacobian
\end<<446>>itemize<<446>>

Hessians are calculated by first calcuating the gradient and then performing the same steps as above to calculate the Jacobian of the gradient in the same way as above, while exploiting symmetry.

\section<<447>>Calculating directional derivatives numerically<<447>> \label<<448>>sec:ad_numeric<<448>>
Forward and adjoint derivatives can be calculated when a function is numerically evaluated as described in Section \ref<<449>>sec:fx<<449>>. To achieve this, we extend the usage skeleton as follows:

\begin<<450>>tex2html_preform<<450>><tex2html_verbatim_mark>verbatim50#\end<<451>>tex2html_preform<<451>>

Forward and adjoint seeds are set hence together with the function inputs and forward and adjoint sensitivities are collected together with the the function outputs. Multiple forward and/or adjoint derivative directions can be handled simultaneously, that is you can simultaneously multiply the Jacobian from the left or right with multiple vectors.

The number of directional derivatives that be calculated simultaneously is controlled by setting the options <tex2html_verb_mark>3<tex2html_verb_mark> and <tex2html_verb_mark>4<tex2html_verb_mark> (default is 1). If the function is passed as input to another CasADi function (e.g. an ODE integrator or an NLP solver), the number of directional derivatives is allowed to the value set by the options <tex2html_verb_mark>5<tex2html_verb_mark> and <tex2html_verb_mark>6<tex2html_verb_mark> respectively (default is 64).

As mentioned before, there are ways to access the internal matrices directly:
\begin<<452>>tex2html_preform<<452>><tex2html_verbatim_mark>verbatim51#\end<<453>>tex2html_preform<<453>>

\section<<454>>Calculating complete Jacobians and Hessians numerically<<454>>
You can generate a new function for calculating the Jacobian by calling the \texttt<<455>>FX::jacobian<<455>> member function:
\begin<<456>>tex2html_preform<<456>><tex2html_verbatim_mark>verbatim52#\end<<457>>tex2html_preform<<457>>
This will generate a function with the same input scheme as the function \texttt<<458>>f<<458>> but with the (sparse) Jacobian as well as all the original function outputs as outputs.

Similarily, the gradient of a scalar output can be called by calling the \texttt<<459>>FX::gradient<<459>> member function:
\begin<<460>>tex2html_preform<<460>><tex2html_verbatim_mark>verbatim53#\end<<461>>tex2html_preform<<461>>
which will generate a function with the same input scheme as the function \texttt<<462>>f<<462>> but with the (sparse) gradient and all the original function outputs as outputs.

Lastly, Hessians of a scalar output can be called by calling the \texttt<<463>>FX::hessian<<463>> member function:
\begin<<464>>tex2html_preform<<464>><tex2html_verbatim_mark>verbatim54#\end<<465>>tex2html_preform<<465>>
which will generate a function with the same input scheme as the function \texttt<<466>>f<<466>> but with the (sparse) Hessian, the gradient and all the original function outputs as outputs.

\section<<467>>Calculating derivatives symbolically<<467>>
Directional derivatives can also be calculated symbolically, i.e. you can generate new expressions corresponding to directional derivatives for further manipulation. This is only possible for the \texttt<<468>>SXFunction<<468>> and \texttt<<469>>MXFunction<<469>> classes.
This is achieved by passing additional arguments to the \texttt<<470>>FX::eval<<470>> member function.

Similarily, expressions corresponding to complete Jacobians and Hessians can be obtained by calling the \texttt<<471>>SXFunction::jac<<471>> and \texttt<<472>>MXFunction::jac<<472>> functions.

We refer to the API documentation for details.

\chapter<<473>>ODE/DAE integration and sensitivity analysis<<473>> \label<<474>>chapter:integrators<<474>>
\section<<475>>ODE/DAE formulation<<475>>
The integrators interfaced with CasADi assumes a DAE residual function of the fully implicit form:
\begin<<476>>equation<<476>>
 f(t,x,p,\dot<<477>>x<<477>>) = 0
\end<<478>>equation<<478>>

Solvers for \emph<<479>>ordinary<<479>> differential equations will make the additional assumption that the structure of the function is:
\begin<<480>>equation<<480>>
 f_<<747>>\text<<481>>ode<<481>><<747>>(t,x,p) - \dot<<482>>x<<482>> = 0
\end<<483>>equation<<483>>
the explicit equation for $\dot<<484>>x<<484>>$ can thus be retrieved by simply evaluating the DAE function with $\dot<<485>>x<<485>> = 0$.

An example dae construction is:

\begin<<486>>pytex<<486>>
states = ssym(;SPMquot;x;SPMquot;)
z = ssym(;SPMquot;z;SPMquot;)
rhs = -z*states
C = z*z-2

dae = SXFunction(daeIn(x=states,z=z),daeOut(ode=rhs,alg=C))
print dae
\end<<487>>pytex<<487>>

This particular problem is actually troublesome. During integration, the rootfinding problem $C(z) = 0$ will be solved, and the initial guess is $z=0$. Since $\frac<<488>>dC<<488>><<489>>dz<<489>>(z=0)=0$, the rootfinding will fail. You cannot force a different inital guess directly, but you can transform the $z$ variable:
$z \rightarrow z + 1$ -- $C=z^2+2z-1$, which will work fine.

An integrator in CasADi is a function that take the state at the initial time, guesses for the algebraic states and state derivatives (only important for DAEs) and evaluates the state vector at the final time. The time horizon is assumed to be fixed\footnote<<490>>for problems with free end time, you can always scale time by introducing an extra parameter and substitute $t$ for a dimensionless time variable that goes from 0 to 1<<490>> and can be set with the option:
\begin<<491>>tex2html_preform<<491>><tex2html_verbatim_mark>verbatim55#\end<<492>>tex2html_preform<<492>>

\section<<493>>Sundials integrators<<493>>
The Sundials suite contains the two popular integrators CVodes and IDAS for ODEs and DAEs respectively. These two integrators supports forward and adjoint sensitivities and when used via CasADi's Sundials interface, CasADi will automatically formulate the Jacobian information, which is needed by the backward differentiation formula (BDF) that CVodes and IDAS use. Also automatically formulated will be the forward and adjoint sensitivitiy equations. This means that the only information that the user needs to provide is the DAE residual function:
\begin<<494>>tex2html_preform<<494>><tex2html_verbatim_mark>verbatim56#\end<<495>>tex2html_preform<<495>>
for CVodes and IDAS respectively.

For a list of options for the integrators, as well as the input and output schemes of this \emph<<496>>function<<496>>, check the documentation directly from Python:
\begin<<497>>tex2html_preform<<497>><tex2html_verbatim_mark>verbatim57#\end<<498>>tex2html_preform<<498>>
or by consulting the online C++ API docs on the website.

\section<<499>>Sensitivity analysis<<499>>
From evaluation point of view, an integrator behaves just like the \texttt<<500>>SXFunction<<500>> introduced in the previous session. You set inputs, forward/adjoint seeds, evaluate and obtain the outputs and forward/adjoint sensitivities.

\section<<748>>The \texttt<<501>>Simulator<<501>> class<<748>>
As already mentioned, integrators in CasADi are functions that calculates the state at the final time. Often, however, a user is interested in obtaining the solution at multiple time points. This can often be done more efficiently than by repeatedly calling \texttt<<502>>integrator.evaluate()<<502>>. The easiest way to use this functionality is to use the \texttt<<503>>Simulator<<503>> class.

A \texttt<<504>>Simulator<<504>> can be created using the syntax:
\begin<<505>>tex2html_preform<<505>><tex2html_verbatim_mark>verbatim58#\end<<506>>tex2html_preform<<506>>

A \texttt<<507>>Simulator<<507>> can be used just like an integrator, and its input scheme is the same. Its output is now matrix valued, with the the columns corresponding to different time points. The class can also be used to evaluate a particular function of the state at a set of time points. See the API documentation for more information.

\chapter<<508>>Nonlinear Programming<<508>>
The NLP solvers interfaced with CasADi solves parametric NLPs of the following form:
\begin<<509>>equation<<509>>
\begin<<510>>array<<510>><<511>>cc<<511>>
\begin<<512>>array<<512>><<513>>c<<513>>
\text<<514>>minimize:<<514>> \\ 
x \in \mathbb<<515>>R<<515>>^<<516>>nx<<516>>, p \in \mathbb<<517>>R<<517>>^<<518>>np<<518>>
\end<<519>>array<<519>>
;SPMamp;
f(x)
\\ 
\begin<<520>>array<<520>><<521>>c<<521>>
\text<<522>>subject to:<<522>>
\end<<523>>array<<523>>
;SPMamp;
\begin<<524>>array<<524>><<525>>c<<525>>
x_<<526>>\min<<526>> \le x \le x_<<527>>\max<<527>> \\ 
g_<<528>>\min<<528>> \le g(x,p) \le g_<<529>>\max<<529>>
\end<<530>>array<<530>>
\end<<531>>array<<531>>
\end<<532>>equation<<532>>

With a function \texttt<<533>>nlp<<533>>, which given $x$ and $p$, gives $f$ and $g$, an NLP solver instance can be allocated by:
\begin<<534>>tex2html_preform<<534>><tex2html_verbatim_mark>verbatim59#\end<<535>>tex2html_preform<<535>>

The interface will then automatically generate the information that it might need to solve the NLP, which may be solver and option dependent. Typically an NLP solver will need a function that gives the Jacobian of the constraint function and a Hessian of the Lagrangian function ($L(x,\lambda) = f(x) + \lambda^<<749>>\text<<536>>T<<536>><<749>> \, g(x))$ with respect to $x$. The interface will generate this kind of information automatically and provide to the solver.

NLP solvers, like ODE/DAE integrators are functions in CasADi (though taking derivatives of them is currently not supported). You will find the input and output schemes in the CasADi API documentation on the website or by using the question mark in Python.

\chapter<<537>>Optimal control<<537>>

\section<<538>>Optimal control with CasADi<<538>>
CasADi can be used to solve optimal control problem using a variety of methods. As a user, there are two ways to attack the problem:
\begin<<539>>itemize<<539>>
  \item Use an existing OCP solver
  \item Write your own OCP solver
\end<<540>>itemize<<540>>

Using an existing OCP solver is attractive for the user who has a relatively simple problem that he wants to test using different methods. In the next exercise, you will get some experience on using such solvers within the JModelica.org framework. Some of these solvers use CasADi.

The option to using an existing solver is to write your own OCP solver. While definitely more involved than using JModelica.org's solver, it is a viable alternative especially when adressing a challenging problem, or a problem using a nonstandard problem formulation. Doing this,   CasADi will take care of things like Jacobian and Hessian generation, sparsity exploitation and all that is left to the user is to perform the reformulation from the infinite dimensional optimal control problem to a finite dimensional NLP.

\section<<541>>Optimization of a Van der Pol oscillator<<541>>
In CasADi's examples collection, you find codes which all try to solve a simple optimal control problem, a problem borrowed from JModelica.org's examples collection, namely that of driving a \emph<<542>>Van der Pol<<542>> oscillator to the origin, while trying to minimize a quadratic cost:
\begin<<543>>equation<<543>>
\begin<<544>>array<<544>><<545>>lc<<545>>
\begin<<546>>array<<546>><<547>>l<<547>>
\text<<548>>minimize:<<548>> \\ 
x(\cdot) \in \mathbb<<549>>R<<549>>^2, \, u(\cdot) \in \mathbb<<550>>R<<550>>
\end<<551>>array<<551>>
\quad \displaystyle \int_<<552>>t=0<<552>>^<<553>>10<<553>><<554>>(x_0^2 + x_1^2 + u^2) \, dt<<554>>
\\ 
\\ 
\text<<555>>subject to:<<555>> \\ 
\\ 
\begin<<556>>array<<556>><<557>>ll<<557>>
\lefttex2html_escaped_opening_bracket
\begin<<558>>array<<558>><<559>>l<<559>>
\dot<<560>>x<<560>>_0 = (1-x_1^2) \, x_0 - x_1 + u \\ 
\dot<<561>>x<<561>>_1 = x_0 \\ 
-0.75 \le u \le 1.0
\end<<562>>array<<562>> \right. ;SPMamp; \text<<563>>for $0 \le t \le 10$<<563>> \\ 
x_0(0)=0, \quad x_0(10)=0  \\ 
x_1(0)=1, \quad x_1(10)=0  
\end<<564>>array<<564>>
\end<<565>>array<<565>>
\label<<566>>eq:vdp<<566>>
\end<<567>>equation<<567>>

\section<<568>>Direct single-shooting<<568>>
The simplest OCP method to implement in CasADi is single-shooting. In fact, it can be implemented in just 30 lines of code, which the script <<750>>\texttt<<569>>vdp\_single\_shooting.py<<569>><<750>> in CasADi's examples collection demonstrates. Please go through the code carefully and make sure that you understand the principle. The most important part of the code are the lines:
\begin<<570>>tex2html_preform<<570>><tex2html_verbatim_mark>verbatim60#\end<<571>>tex2html_preform<<571>>

Here, we recursively construct a symbolic expression for the state at the final time. This expression is then used in the formulation of the NLP objective and constraint functions.

\section<<572>>Direct multiple-shooting<<572>>
The second optimal control method we shall consider is multiple shooting. In multiple shooting, the states at each ''shooting node'' are degrees of freedom in the NLP. The script \\  \texttt<<573>>vdp\_multiple\_shooting.py<<573>> demonstrates how the VDP problem can be solved using direct multiple shooting in CasADi.

Note how the symbolic variable in the NLP functions now contains both the control and states for each of the \texttt<<574>>nk<<574>> intervals:
\begin<<575>>tex2html_preform<<575>><tex2html_verbatim_mark>verbatim61#\end<<576>>tex2html_preform<<576>>

Also note how the recursive overwriting of \texttt<<577>>X<<577>> has been replaced with:
\begin<<578>>tex2html_preform<<578>><tex2html_verbatim_mark>verbatim62#\end<<579>>tex2html_preform<<579>>

\section<<580>>Direct collocation<<580>>
When we went from direct single shooting to direct multiple shooting we essentially traded nonlinearity for problem size. The NLP in single shooting is small, but often highly nonlinear, whereas the NLP for multiple-shooting is larger, but less nonlinear.

Direct collocation is to take one more step in the same direction: we achieve an even less nonlinear NLP, at the cost of an even larger NLP.

While multiple shooting only includes the state at the beginning of each control interval as a degree of freedom in the NLP (in addition to the discretized control and the parameters), in direct collocation the state at a set of \emph<<581>>collocation points<<581>> (in addition to the beginning of the interval) enters in the NLP as variables. An example of a choice of time points are the \emph<<582>>Legendre points<<582>> of order $d=3$ :
\begin<<583>>equation<<583>>
 \tau = [0,0.112702,0.500000,0.887298]
\end<<584>>equation<<584>>

Keeping the same control discretization as in single and multiple shooting:
\begin<<585>>equation<<585>>
 u(t) = u_k, \quad \text<<751>>for $t \in [t_k, t_<<586>>k+1<<586>>], \quad k=0,\ldots,n_k-1$<<751>>
\end<<587>>equation<<587>>

the complete list of time points, with $h_k := t_<<588>>k+1<<588>>-t_k$, is:
\begin<<589>>equation<<589>>
 t_<<590>>k,j<<590>> := t_k + h_k \, \tau_j, \quad \text<<591>>for $k=0,\ldots,n_k-1$ and $j=0,\ldots,d$<<591>>
\end<<592>>equation<<592>>
as well as the final time $t_<<593>>n_k,0<<593>>$. Also let $x_<<594>>k,j<<594>>$ denote the states at these time points.

On each control interval, we shall define a Lagrangian polynomial basis:
\begin<<595>>equation<<595>>
 L_j(\tau) = \prod_<<596>>r=0, \, r \ne j<<596>>^<<597>>d<<597>> \frac<<752>>\tau - \tau_<<598>>r<<598>><<752>><<599>>\tau_j - \tau_r<<599>>
\end<<600>>equation<<600>>

Since the Lagrangian basis satisfies:
\begin<<601>>equation<<601>>
 L_j(\tau_r) = \lefttex2html_escaped_opening_bracket
 \begin<<602>>array<<602>><<603>>l<<603>>
  1, \qquad \text<<604>>if $j=r$<<604>> \\ 
  0, \qquad \text<<605>>otherwise<<605>>
 \end<<606>>array<<606>>
  \right.
\end<<607>>equation<<607>>
we can approximate the state trajectory approximation as a linear combination of these basis functions:
\begin<<608>>equation<<608>>
\tilde<<609>>x<<609>>_k(t) = \sum_<<610>>r=0<<610>>^<<611>>d<<611>><<753>>L_r\left(\frac<<612>>t-t_k<<612>><<613>>h_k<<613>>\right) \, x_<<614>>k,r<<614>><<753>>
\end<<615>>equation<<615>>

In particular we get approximations of the state time derivative at each collocation point (not including $\tau_0$):
\begin<<616>>equation<<616>>
\tilde<<754>>\dot<<617>>x<<617>><<754>>_k(t_<<618>>k,j<<618>>) = \frac<<619>>1<<619>><<620>>h_k<<620>> \, \sum_<<621>>r=0<<621>>^<<622>>d<<622>><<755>>\dot<<623>>L<<623>>_r(\tau_j) \, x_<<624>>k,r<<624>><<755>> := \frac<<625>>1<<625>><<626>>h_k<<626>> \, \sum_<<627>>r=0<<627>>^<<628>>d<<628>><<756>>C_<<629>>r,j<<629>> \, x_<<630>>k,r<<630>><<756>>
\label<<631>>eq:colldef<<631>>
\end<<632>>equation<<632>>

as well as an approximation of the state at the end of the control interval:
\begin<<633>>equation<<633>>
\tilde<<634>>x<<634>>_<<635>>k+1,0<<635>> = \sum_<<636>>r=0<<636>>^<<637>>d<<637>><<757>>L_r(1) \, x_<<638>>k,r<<638>><<757>> := \sum_<<639>>r=0<<639>>^<<640>>d<<640>><<758>>D_r \, x_<<641>>k,r<<641>><<758>>
\label<<642>>eq:contdef<<642>>
\end<<643>>equation<<643>>

Plugging in the approximation of the state derivative (\ref<<644>>eq:colldef<<644>>) into the ODE gives us a set of \emph<<645>>collocation equations<<645>> that needs to be satisfied for every state at every collocation point:
\begin<<646>>equation<<646>>
h_k \, f(t_<<647>>k,j<<647>>,x_<<648>>k,j<<648>>,u_k) - \sum_<<649>>r=0<<649>>^<<650>>d<<650>><<759>>C_<<651>>r,j<<651>> \, x_<<652>>k,r<<652>><<759>> = 0, \qquad k=0,\ldots,n_k-1, \quad j=1,\ldots,d
\end<<653>>equation<<653>>

And the approximation of the end state (\ref<<654>>eq:contdef<<654>>) gives us a set of \emph<<655>>continuity equations<<655>> that must be satisfied for every control interval:
\begin<<656>>equation<<656>>
x_<<657>>k+1,0<<657>> - \sum_<<658>>r=0<<658>>^<<659>>d<<659>><<760>>D_r \, x_<<660>>k,r<<660>><<760>> = 0, \qquad k=0,\ldots,n_k-1, 
\end<<661>>equation<<661>>

These two sets of equations take the place of the continuity equation (represented by the integrator call) in direct multiple shooting. The above equations have been implemented in the script \texttt<<662>>vdp\_collocation.py<<662>>.

\chapter<<663>>Model import from Modelica<<663>>\label<<664>>sec:modelica<<664>>
CasADi contains a facility to import dynamic system models formulated in the Modelica modelling language as well as in the Optimica extension of Modelica to optimal control. The import facility currently works with the open-source \htmladdnormallink<<665>>JModelica.org<<665>><<666>>http://www.jmodelica.org/<<666>> compiler.

For instructions on how to install and use JModelica.org, we refer to their \htmladdnormallink<<667>>website<<667>><<668>>http://www.jmodelica.org/<<668>>. CasADi currently comes bundled with JModelica.org and the JModelica.org trunk is synchronized with CasADi's trunk, simplifying the installation procedure. Pre-built JModelica.org binaries that include CasADi are available for Windows users.

\section<<669>>Compiling the Modelica code<<669>> \label<<670>>sec:modelica_compilation<<670>>
To see how to use the Modelica import, look at \htmladdnormallink<<671>>thermodynamics\_example.py<<671>><<672>>https://github.com/casadi/casadi/blob/tested/examples/python/modelica/fritzson_application_examples/thermodynamics_example.py<<672>> and \htmladdnormallink<<673>>cstr.cpp<<673>><<674>>https://github.com/casadi/casadi/blob/tested/examples/cplusplus/cstr.cpp<<674>> in CasADi's example collection. 

Assuming that the Modelica/Optimica model \texttt<<675>>ModelicaClass.ModelicaModel<<675>> is defined in the files \texttt<<676>>file1.mo<<676>> and \texttt<<677>>file2.mop<<677>>, the compile command is:
\begin<<678>>tex2html_preform<<678>><tex2html_verbatim_mark>verbatim63#\end<<679>>tex2html_preform<<679>>

This will generate a \texttt<<680>>jmu<<680>>-file, which is essentially a zipfile containing, among other things, the file \texttt<<681>>modelDescription.xml<<681>>. This XML-file contains a symbolic representation of the optimal control problem and can be inspected in a standard XML editor.
\begin<<682>>tex2html_preform<<682>><tex2html_verbatim_mark>verbatim64#\end<<683>>tex2html_preform<<683>>

\section<<684>>The SymbolicOCP class<<684>> \label<<685>>sec:modelica_import<<685>>
The symbolic optimal control problem representation (or just model description) contained in \texttt<<686>>modelDescription.xml<<686>> can be imported into CasADi in the form of the SymbolicOCP class:
\begin<<687>>tex2html_preform<<687>><tex2html_verbatim_mark>verbatim65#\end<<688>>tex2html_preform<<688>>

The SymbolicOCP class contains symbolic representation of the optimal control problem designed to be general and allow manipulation. The basic usage of this class is to call the member function \texttt<<689>>parseFMI<<689>> with the XML file name and a set of options\footnote<<761>>In C++, the dictionary with options corresponds to a \texttt<<690>>CasADi::Dictionary<<690>> object<<761>>:
\begin<<691>>tex2html_preform<<691>><tex2html_verbatim_mark>verbatim66#\end<<692>>tex2html_preform<<692>>

For a more detailed description of this class and its functionalities, we refer to the API documentation.

\chapter<<693>>Syntax differences between CasADi in Python, C++ and Octave<<693>>\label<<694>>sec:syntax_differences<<694>>
\scriptsize
\begin<<695>>center<<695>>
  \begin<<696>>tabular<<696>><<762>>| p<<697>>3.5cm<<697>> | p<<698>>3.5cm<<698>> | p<<699>>3.5cm<<699>> | p<<700>>3.5cm<<700>> | <<762>>
    \hline
      ;SPMamp; Python ;SPMamp; C++ ;SPMamp; Octave \\  \hline
    Starting CasADi ;SPMamp; <tex2html_verb_mark>7<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>8<tex2html_verb_mark> <tex2html_verb_mark>9<tex2html_verb_mark> <tex2html_verb_mark>10<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>11<tex2html_verb_mark> \\  \hline
    Printing the \emph<<701>>representation<<701>> (string representation intended to be \emph<<702>>unambiguous<<702>>) ;SPMamp; <tex2html_verb_mark>12<tex2html_verb_mark> (interactive), <tex2html_verb_mark>13<tex2html_verb_mark> (in scripts) ;SPMamp; <tex2html_verb_mark>14<tex2html_verb_mark>;SPMamp; <tex2html_verb_mark>15<tex2html_verb_mark> or <tex2html_verb_mark>16<tex2html_verb_mark>\\  \hline
    Printing the \emph<<703>>description<<703>> (string representation intended to be \emph<<704>>readable<<704>>) ;SPMamp; <tex2html_verb_mark>17<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>18<tex2html_verb_mark> or <tex2html_verb_mark>19<tex2html_verb_mark>;SPMamp; <tex2html_verb_mark>20<tex2html_verb_mark> \\  \hline
    Calling a class function ;SPMamp; <tex2html_verb_mark>21<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>22<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>23<tex2html_verb_mark>\\  \hline
    Reference to a class (e.g. passed to a function as an option) ;SPMamp; <tex2html_verb_mark>24<tex2html_verb_mark> or <tex2html_verb_mark>25<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>26<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>27<tex2html_verb_mark>\\  \hline
    Element access ;SPMamp; <tex2html_verb_mark>28<tex2html_verb_mark>, \emph<<705>>0-based<<705>> ;SPMamp; <tex2html_verb_mark>29<tex2html_verb_mark> and <tex2html_verb_mark>30<tex2html_verb_mark>, \emph<<706>>0-based<<706>> ;SPMamp; <tex2html_verb_mark>31<tex2html_verb_mark>, \emph<<707>>1-based<<707>> \\  \hline
    Element assignment ;SPMamp; <tex2html_verb_mark>32<tex2html_verb_mark>, \emph<<708>>0-based<<708>> ;SPMamp; <tex2html_verb_mark>33<tex2html_verb_mark> and <tex2html_verb_mark>34<tex2html_verb_mark>, \linebreak \emph<<709>>0-based<<709>> ;SPMamp; <tex2html_verb_mark>35<tex2html_verb_mark>, \emph<<710>>1-based<<710>> \\  \hline
    Nonzero access ;SPMamp; <tex2html_verb_mark>36<tex2html_verb_mark>, \emph<<711>>0-based<<711>> ;SPMamp; <tex2html_verb_mark>37<tex2html_verb_mark>, \emph<<712>>0-based<<712>> ;SPMamp; <tex2html_verb_mark>38<tex2html_verb_mark>, \emph<<713>>1-based<<713>> \\  \hline
    Nonzero assignment ;SPMamp; <tex2html_verb_mark>39<tex2html_verb_mark>, \emph<<714>>0-based<<714>> ;SPMamp; <tex2html_verb_mark>40<tex2html_verb_mark>, \emph<<715>>0-based<<715>> ;SPMamp; <tex2html_verb_mark>41<tex2html_verb_mark>, \emph<<716>>1-based<<716>> \\  \hline
    Matrix multiplication ;SPMamp; <tex2html_verb_mark>42<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>43<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>44<tex2html_verb_mark> or <tex2html_verb_mark>45<tex2html_verb_mark> \\  \hline
    Elementwise multiplication ;SPMamp; <tex2html_verb_mark>46<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>47<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>48<tex2html_verb_mark> \\  \hline
    Elementwise division ;SPMamp; <tex2html_verb_mark>49<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>50<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>51<tex2html_verb_mark> \\  \hline
    Power ;SPMamp; <tex2html_verb_mark>52<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>53<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>54<tex2html_verb_mark> or <tex2html_verb_mark>55<tex2html_verb_mark> \\  \hline
    Transpose ;SPMamp; <tex2html_verb_mark>56<tex2html_verb_mark> or <tex2html_verb_mark>57<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>58<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>59<tex2html_verb_mark> or <tex2html_verb_mark>60<tex2html_verb_mark> or <tex2html_verb_mark>61<tex2html_verb_mark> \\  \hline
    Creating a dictionary (e.g. for options) ;SPMamp; <tex2html_verb_mark>62<tex2html_verb_mark> or <tex2html_verb_mark>63<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>64<tex2html_verb_mark> <tex2html_verb_mark>65<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>66<tex2html_verb_mark> <tex2html_verb_mark>67<tex2html_verb_mark> (?) \\  \hline
    Getting function output by value ;SPMamp; <tex2html_verb_mark>68<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>69<tex2html_verb_mark> ;SPMamp; <tex2html_verb_mark>70<tex2html_verb_mark> \\  \hline
  \end<<717>>tabular<<717>>
\end<<718>>center<<718>>

\end<<719>>document<<719>>
 
,,,,,,,,,,+,{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{},{}
 44 new environments replaced
+................
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

Cannot open casadi-users_guide.aux No such file or directory

Translating ...
0/48:top of casadi-users_guide: for casadi-users_guide.html

 *** translating preamble ***
...............
Warning: No implementation found for package: graphicx
Warning: No implementation found for package: tabularx..
Warning: No implementation found for package: a4wide.......
Warning: No implementation found for package: pytex.
 *** preamble done ***
;.;...

1/48:chapter:.."1. Introduction" for node1.html
;....;.

2/48:chapter:.."2. Installation" for node2.html
;.;

3/48:section:..."2.1 Software requirements" for node2.html
;,.,.........;

4/48:section:..."2.2 Compilation" for node2.html
;.,....
Cannot find matching bracket for 766,..,.,.,..,.;.......

5/48:chapter:.."3. Structure of CasADi" for node3.html
;.,...........;..........

6/48:section:....."3.1 SX and SXMatrix" for node3.html
;.,.......................................,,....,.,,.;.............................

7/48:section:...."3.2 DMatrix" for node3.html
;...,....;................

8/48:section:....."3.3 FX and derived classes" for node3.html
;.,..,.,..,.............................,....;................................

9/48:section:...."3.4 The MX symbolics" for node3.html
;........,.,,,.............,,,,...,....,,...,..,.;....................................

10/48:section:....."3.5 Mixing SX and MX" for node3.html
;..,..;............

11/48:chapter:.."4. Working with CasADi's types" for node4.html
;..;..

12/48:section:..."4.1 Indexing and slicing" for node4.html
;.,...;....

13/48:subsection:...."4.1.1 Getting and setting" for node4.html
;.......,.........;.

14/48:subsection:...."4.1.2 Flavours of slices" for node4.html
;.;

15/48:paragraph:......"4.1.2.0.1 Scalar access" for node4.html
;...........;..

16/48:paragraph:......"4.1.2.0.2 Slice access" for node4.html
;....;..

17/48:paragraph:......"4.1.2.0.3 List access" for node4.html
;....;

18/48:paragraph:......"4.1.2.0.4 Simple IMatrix access" for node4.html
;........;......

19/48:paragraph:......."4.1.2.0.5 Mixed IMatrix access" for node4.html
;.........;....

20/48:paragraph:......"4.1.2.0.6 Sparsity access" for node4.html
;...;

21/48:section:..."4.2 Sparsity tools" for node4.html
;.....;.

22/48:subsection:...."4.2.1 Sparsity constructors" for node4.html
;.,....;

23/48:paragraph:......"4.2.1.0.1 diagonal" for node4.html
;...;

24/48:paragraph:......"4.2.1.0.2 triangular" for node4.html
;....;

25/48:paragraph:......"4.2.1.0.3 banded" for node4.html
;...;

26/48:paragraph:......"4.2.1.0.4 row and columsn slices" for node4.html
;...;

27/48:paragraph:......"4.2.1.0.5 (row,col) pairs" for node4.html
;...;

28/48:subsection:...."4.2.2 Sparsity operators" for node4.html
;.........;....

29/48:chapter:..."5. Automatic differentiation" for node5.html
;.,,...,...,...,,.,..;........

30/48:section:...."5.1 Calculating directional derivatives numerically" for node5.html
;.,...,.;.

31/48:section:..."5.2 Calculating complete Jacobians and Hessians numerically" for node5.html
;,.,.,.;......

32/48:section:..."5.3 Calculating derivatives symbolically" for node5.html
;...;.....

33/48:chapter:..."6. ODE/DAE integration and sensitivity analysis" for node6.html
;;

34/48:section:..."6.1 ODE/DAE formulation" for node6.html
;,...,..,,......,,,,,,....,.,.;.....

35/48:section:..."6.2 Sundials integrators" for node6.html
;,.,.;.

36/48:section:..."6.3 Sensitivity analysis" for node6.html
;.;.

37/48:section:...."6.4 The Simulator class" for node6.html
;.,..;....

38/48:chapter:.."7. Nonlinear Programming" for node7.html
;,...,,,,,.,,..;....

39/48:chapter:.."8. Optimal control" for node8.html
;.;

40/48:section:..."8.1 Optimal control with CasADi" for node8.html
;,...;

41/48:section:..."8.2 Optimization of a Van der Pol oscillator" for node8.html
;,...;.

42/48:section:..."8.3 Direct single-shooting" for node8.html
;...,..;

43/48:section:..."8.4 Direct multiple-shooting" for node8.html
;...,.,.;....

44/48:section:..."8.5 Direct collocation" for node8.html
;..,,...,..,.,,..,,.,,.,...,..,...,,...,...,...,.....;.........

45/48:chapter:..."9. Model import from Modelica" for node9.html
;..;..

46/48:section:...."9.1 Compiling the Modelica code" for node9.html
;..,.,.;.......

47/48:section:...."9.2 The SymbolicOCP class" for node9.html
;,.....,..;..

48/48:chapter:..."10. Syntax differences between CasADi in Python, C++ and Octave" for node10.html
;.,,..................;
.
Doing footnotes ...
Doing section links .......,,..,,,,,..,,,,,,,,,,,,,,,,,..,,,..,,,,....,,,,,..,,...
Copying navigation icons ...

*********** WARNINGS ***********  
No implementation found for style `graphicx'
No implementation found for style `a4wide'
No implementation found for style `pytex'

The casadi-users_guide.aux file was not found, so sections will not be numbered 
and cross-references will be shown as icons.
No file <pytex_\alph<<774>>pytexcount<<774>>_\arabic<<775>>pytexsubcount<<775>>.log.tex> for verbatim input.
No file <pytex_\alph<<779>>pytexcount<<779>>_\arabic<<780>>pytexsubcount<<780>>.log.tex> for verbatim input.
No file <pytex_\alph<<784>>pytexcount<<784>>_\arabic<<785>>pytexsubcount<<785>>.log.tex> for verbatim input.
No file <pytex_\alph<<789>>pytexcount<<789>>_\arabic<<790>>pytexsubcount<<790>>.log.tex> for verbatim input.
No file <pytex_\alph<<794>>pytexcount<<794>>_\arabic<<795>>pytexsubcount<<795>>.log.tex> for verbatim input.
No file <pytex_\alph<<799>>pytexcount<<799>>_\arabic<<800>>pytexsubcount<<800>>.log.tex> for verbatim input.
No file <pytex_\alph<<804>>pytexcount<<804>>_\arabic<<805>>pytexsubcount<<805>>.log.tex> for verbatim input.
No file <pytex_\alph<<809>>pytexcount<<809>>_\arabic<<810>>pytexsubcount<<810>>.log.tex> for verbatim input.
No file <pytex_\alph<<814>>pytexcount<<814>>_\arabic<<815>>pytexsubcount<<815>>.log.tex> for verbatim input.
No file <pytex_\alph<<819>>pytexcount<<819>>_\arabic<<820>>pytexsubcount<<820>>.log.tex> for verbatim input.
No file <pytex_\alph<<824>>pytexcount<<824>>_\arabic<<825>>pytexsubcount<<825>>.log.tex> for verbatim input.
No file <pytex_\alph<<829>>pytexcount<<829>>_\arabic<<830>>pytexsubcount<<830>>.log.tex> for verbatim input.
No file <pytex_\alph<<834>>pytexcount<<834>>_\arabic<<835>>pytexsubcount<<835>>.log.tex> for verbatim input.
No file <pytex_\alph<<839>>pytexcount<<839>>_\arabic<<840>>pytexsubcount<<840>>.log.tex> for verbatim input.
No file <pytex_\alph<<844>>pytexcount<<844>>_\arabic<<845>>pytexsubcount<<845>>.log.tex> for verbatim input.
No file <pytex_\alph<<849>>pytexcount<<849>>_\arabic<<850>>pytexsubcount<<850>>.log.tex> for verbatim input.
No file <pytex_\alph<<854>>pytexcount<<854>>_\arabic<<855>>pytexsubcount<<855>>.log.tex> for verbatim input.
No file <pytex_\alph<<859>>pytexcount<<859>>_\arabic<<860>>pytexsubcount<<860>>.log.tex> for verbatim input.
No file <pytex_\alph<<864>>pytexcount<<864>>_\arabic<<865>>pytexsubcount<<865>>.log.tex> for verbatim input.
No file <pytex_\alph<<869>>pytexcount<<869>>_\arabic<<870>>pytexsubcount<<870>>.log.tex> for verbatim input.
No file <pytex_\alph<<874>>pytexcount<<874>>_\arabic<<875>>pytexsubcount<<875>>.log.tex> for verbatim input.
No file <pytex_\alph<<879>>pytexcount<<879>>_\arabic<<880>>pytexsubcount<<880>>.log.tex> for verbatim input.
No file <pytex_\alph<<884>>pytexcount<<884>>_\arabic<<885>>pytexsubcount<<885>>.log.tex> for verbatim input.
No file <pytex_\alph<<889>>pytexcount<<889>>_\arabic<<890>>pytexsubcount<<890>>.log.tex> for verbatim input.
No file <pytex_\alph<<894>>pytexcount<<894>>_\arabic<<895>>pytexsubcount<<895>>.log.tex> for verbatim input.
No file <pytex_\alph<<899>>pytexcount<<899>>_\arabic<<900>>pytexsubcount<<900>>.log.tex> for verbatim input.
No file <pytex_\alph<<904>>pytexcount<<904>>_\arabic<<905>>pytexsubcount<<905>>.log.tex> for verbatim input.
No file <pytex_\alph<<909>>pytexcount<<909>>_\arabic<<910>>pytexsubcount<<910>>.log.tex> for verbatim input.
No file <pytex_\alph<<914>>pytexcount<<914>>_\arabic<<915>>pytexsubcount<<915>>.log.tex> for verbatim input.
No file <pytex_\alph<<919>>pytexcount<<919>>_\arabic<<920>>pytexsubcount<<920>>.log.tex> for verbatim input.
No file <pytex_\alph<<924>>pytexcount<<924>>_\arabic<<925>>pytexsubcount<<925>>.log.tex> for verbatim input.
No file <pytex_\alph<<929>>pytexcount<<929>>_\arabic<<930>>pytexsubcount<<930>>.log.tex> for verbatim input.
No file <pytex_\alph<<934>>pytexcount<<934>>_\arabic<<935>>pytexsubcount<<935>>.log.tex> for verbatim input.
No file <pytex_\alph<<939>>pytexcount<<939>>_\arabic<<940>>pytexsubcount<<940>>.log.tex> for verbatim input.
No file <pytex_\alph<<944>>pytexcount<<944>>_\arabic<<945>>pytexsubcount<<945>>.log.tex> for verbatim input.
No file <pytex_\alph<<949>>pytexcount<<949>>_\arabic<<950>>pytexsubcount<<950>>.log.tex> for verbatim input.
No file <pytex_\alph<<954>>pytexcount<<954>>_\arabic<<955>>pytexsubcount<<955>>.log.tex> for verbatim input.
No file <pytex_\alph<<959>>pytexcount<<959>>_\arabic<<960>>pytexsubcount<<960>>.log.tex> for verbatim input.
No file <pytex_\alph<<964>>pytexcount<<964>>_\arabic<<965>>pytexsubcount<<965>>.log.tex> for verbatim input.
No file <pytex_\alph<<969>>pytexcount<<969>>_\arabic<<970>>pytexsubcount<<970>>.log.tex> for verbatim input.
No file <pytex_\alph<<974>>pytexcount<<974>>_\arabic<<975>>pytexsubcount<<975>>.log.tex> for verbatim input.
No file <pytex_\alph<<979>>pytexcount<<979>>_\arabic<<980>>pytexsubcount<<980>>.log.tex> for verbatim input.

Unknown commands: n
Done.
make[1]: Leaving directory `/home/casadibot/slaves/linuxbot/full/source/documentation/users_guide'
cd ../cheatsheet && make
make[1]: Entering directory `/home/casadibot/slaves/linuxbot/full/source/documentation/cheatsheet'
make[1]: Nothing to be done for `all'.
make[1]: Leaving directory `/home/casadibot/slaves/linuxbot/full/source/documentation/cheatsheet'
python extra/generate_options_doc.py
Traceback (most recent call last):
  File "extra/generate_options_doc.py", line 104, in <module>
    metadata[k]['hierarchy']=parents(k)
  File "extra/generate_options_doc.py", line 100, in parents
    return metadata[name]['parents'] + sum(map(parents,metadata[name]['parents']),[])
  File "extra/generate_options_doc.py", line 100, in parents
    return metadata[name]['parents'] + sum(map(parents,metadata[name]['parents']),[])
KeyError: 'TNLP'
make: *** [full] Error 1

```
