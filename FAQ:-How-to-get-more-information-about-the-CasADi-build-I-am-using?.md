Type `casadi.CasadiMeta.` and press <kbd>Tab</kbd> to see all options.

```
 
>> casadi.CasadiMeta.build_type

ans =

    'Release'

>> casadi.CasadiMeta.compiler

ans =

    '/opt/rh/devtoolset-2/root/usr/bin/g++'

>> casadi.CasadiMeta.compiler_flags

ans =

    ' -std=c++11 -pthread -fPIC -fvisibility=hidden -fvisibility-inlines-hidden -Wall -Wextra -Wno-unused-parameter -Wno-sign-compare -Wno-attributes   -DUSE_CXX11 -DHAS_COPYSIGN -DHAS_ERF -DHAVE_SIMPLE_MKSTEMPS -DCASADI_WITH_THREAD -DWITH_DEEPBIND -DCASADI_VERSION=31 -D_USE_MATH_DEFINES -D_SCL_SECURE_NO_WARNINGS -DWITH_DL -DWITH_DEPRECATED_FEATURES'

>> casadi.CasadiMeta.compiler_id

ans =

    'GNU'

>> casadi.CasadiMeta.feature_list

ans =

    '
      * dynamic-loading, Compile with support for dynamic loading of generated functions (needed for ExternalFunction)
      * sundials-interface, Interface to the ODE/DAE integrator suite SUNDIALS.
      * csparse-interface, Interface to the sparse direct linear solver CSparse.
      * superscs-interface, Interface to Conic solver SuperSCS.
      * osqp-interface, Interface to QP solver OSQP.
      * tinyxml-interface, Interface to the XML parser TinyXML.
      * clang-interface, Interface to the Clang JIT compiler.
      * lapack-interface, Interface to LAPACK.
      * qpoases-interface, Interface to the active-set QP solver qpOASES.
      * blocksqp-interface, Interface to the NLP solver blockSQP.
      * ipopt-interface, Interface to the NLP solver Ipopt.
      * bonmin-interface, Interface to the MINLP framework Bonmin.
      * knitro-interface, Interface to the NLP solver KNITRO.
      * cplex-interface, Interface to the QP solver CPLEX.
      * clp-interface, Interface to the LP solver CLP.
      * cbc-interface, Interface to the LP solver CBC.
      * hsl-interface, Interface to HSL.
      * gurobi-interface, Interface to the (mixed-integer) QP solver GUROBI
      * ampl-interface, Interface to the AMPL solver library.
      * slicot-interface, Interface to the controls library SLICOT.
      * worhp-interface, Interface to the NLP solver Worhp (requires gfortran, gomp).
     '

>> casadi.CasadiMeta.git_describe

ans =

    '3.3.0-312.fadc86444'

>> casadi.CasadiMeta.git_revision

ans =

    'fadc86444f3c7ab824dc3f2d91d4c0cfe7f9dad5'

>> casadi.CasadiMeta.install_prefix

ans =

    '/home/travis/build/casadi/binaries/casadi/matlab_install'

>> casadi.CasadiMeta.modules

ans =

    'casadi;casadi_linsol_lapacklu;casadi_linsol_lapackqr;casadi_sundials_common;casadi_integrator_cvodes;casadi_integrator_idas;casadi_rootfinder_kinsol;casadi_nlpsol_ipopt;casadi_nlpsol_bonmin;casadi_conic_qpoases;casadi_nlpsol_knitro;casadi_conic_cplex;casadi_conic_clp;casadi_conic_cbc;casadi_linsol_csparse;casadi_linsol_csparsecholesky;casadi_importer_clang;casadi_linsol_ma27;casadi_conic_gurobi;casadi_nlpsol_worhp;casadi_xmlfile_tinyxml;casadi_nlpsol_blocksqp;casadi_conic_superscs;casadi_dple_slicot;casadi_expm_slicot;casadi_nlpsol_ampl;casadi_conic_osqp;casadi_conic_nlpsol;casadi_conic_qrqp;casadi_nlpsol_qrsqp;casadi_importer_shell;casadi_integrator_rk;casadi_integrator_collocation;casadi_interpolant_linear;casadi_interpolant_bspline;casadi_linsol_symbolicqr;casadi_linsol_qr;casadi_linsol_ldl;casadi_linsol_tridiag;casadi_linsol_lsqr;casadi_nlpsol_sqpmethod;casadi_nlpsol_scpgen;casadi_rootfinder_newton;casadi_rootfinder_fast_newton;casadi_rootfinder_nlpsol'

>> casadi.CasadiMeta.plugins

ans =

    'Linsol::lapacklu;Linsol::lapackqr;Integrator::cvodes;Integrator::idas;Rootfinder::kinsol;Nlpsol::ipopt;Nlpsol::bonmin;Conic::qpoases;Nlpsol::knitro;Conic::cplex;Conic::clp;Conic::cbc;Linsol::csparse;Linsol::csparsecholesky;Importer::clang;Linsol::ma27;Conic::gurobi;Nlpsol::worhp;XmlFile::tinyxml;Nlpsol::blocksqp;Conic::superscs;Dple::slicot;Expm::slicot;Nlpsol::ampl;Conic::osqp;Conic::nlpsol;Conic::qrqp;Nlpsol::qrsqp;Importer::shell;Integrator::rk;Integrator::collocation;Interpolant::linear;Interpolant::bspline;Linsol::symbolicqr;Linsol::qr;Linsol::ldl;Linsol::tridiag;Linsol::lsqr;Nlpsol::sqpmethod;Nlpsol::scpgen;Rootfinder::newton;Rootfinder::fast_newton;Rootfinder::nlpsol'

>> casadi.CasadiMeta.version

ans =

    '3.5.5'

```