![](https://sourceforge.net/apps/trac/casadi/raw-attachment/wiki/TitleIndex/casadi.png)<br/>

CasADi is a minimalistic computer algebra system implementing
[automatic differentiation](http://en.wikipedia.org/wiki/Automatic_differentiation) in forward and
adjoint modes by means of a hybrid symbolic/numeric approach. 
It is designed to be a low-level tool for quick,
yet highly efficient implementation of algorithms for numerical
optimization. Of particular interest is dynamic
optimization, using either a collocation approach, or a shooting-based
approach using embedded ODE/DAE-integrators. In either case, CasADi
relieves the user from the work of efficiently calculating the
relevant derivative or ODE/DAE sensitivity information to an arbitrary
degree, as needed by the NLP solver. This together a full-featured [Python](http://www.python.org/) front end, 
and back ends to state-of-the art codes such as [Sundials](https://computation.llnl.gov/casc/sundials/main.html) and [IPOPT](http://www.coin-or.org/Ipopt/), drastically reduces the effort of implementing the methods compared to a pure C/C++/Fortran approach.

Whereas conventional AD tools are designed to be applied black-box to C
or Fortran code, CasADi allows the user to build up symbolic
representations of functions in the form of computational graphs,
and then apply the automatic differentiation code to the graph
directly. These graphs are allowed to be more general than those
normally used in AD tools, including (sparse) matrix-valued
operations, switches and integrator calls. To prevent that this added
generality comes to the cost of lower numerical efficiency, CasADi
also includes a second, more restricted graph formulation with
only scalar, built-in unary and binary operations and no branches,
similar to the ones found in conventional AD tools.

CasADi is an open-source tool, written in self-contained
C++ code, depending only on the Standard Template Library.

[[FAQ]]

[Installation instructions](wiki/InstallationInstructions)

[[tutorials]]

[API docs](http://casadi.sourceforge.net/api/html/annotated.html)
[Python API docs](http://casadi.sourceforge.net/api/python/html/index.html)

[[Publications]]

