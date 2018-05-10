# List of interfaced software packages 
----
 * NLP solvers
   * [IPOPT](http://www.coin-or.org/Ipopt/) (primal-dual interior point) [Ipopt tips](ipopttips)
   * [WORHP](http://www.worhp.de/) (SQP)
   * [KNITRO](http://www.ziena.com/knitro.htm) (Different interior point or active set methods)
   * [SNOPT](http://www.sbsi-sol-optimize.com/asp/sol_product_snopt.htm) (SQP)

 * Linear solvers
   * LAPACK (LU and QR dense)
   * [CSparse](http://www.cise.ufl.edu/research/sparse/CSparse/) (sparse direct) (*)

 * QP solvers
   * [OOQP](http://pages.cs.wisc.edu/~swright/ooqp/)
   * [qpOASES](http://www.kuleuven.be/optec/software/qpOASES) (source included)
   * [CPLEX](http://www-01.ibm.com/software/integration/optimization/cplex-optimizer/)
   * [GUROBI](http://www.gurobi.com/)

 * Integrators
   * CVODES and IDAS from the [Sundials suite, version 2.5](https://computation.llnl.gov/casc/sundials/main.html) (sensitivity capable multi-step methods for ODE:s and DAE:s)

 *  Nonlinear algebraic solver
   * KINSOL from the [Sundials suite](https://computation.llnl.gov/casc/sundials/main.html) (Note: Extended with sensitivity capabilities)

Currently disabled:
 * SOCP solvers
   * [MOSEK](https://www.mosek.com/)
   * [ECOS](https://www.embotech.com/ECOS)

 * SDP solvers
   * [DSDP](http://www.mcs.anl.gov/hs/software/DSDP/)


