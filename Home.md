![](https://sourceforge.net/apps/trac/casadi/raw-attachment/wiki/TitleIndex/casadi.png)<br/>

# Welcome to the CasADi wiki!

In the following pages, you will find instructions on how to install and use [CasADi](http://casadi.org), as well as pointers to how to get more help.

Help and support:
 * [Installation instructions](wiki/InstallationInstructions)
 * [[FAQ]]
 * [Forum](http://sourceforge.net/projects/casadi/forums/forum/1271244)
 * [IRC #casadi on freenode](http://webchat.freenode.net/?channels=casadi)
 * [Known issues](wiki/knownissues)
 * [Additional support](wiki/support)
 
Getting Started:: 
 * [Users' guide](wiki/users_guide)
 * [Tutorials](wiki/tutorials)
 * [Examples](wiki/examples)
 * [Workshops](wiki/workshops)
 * [Cheatsheets](wiki/cheatsheets)
 * [Usage patterns](wiki/usagepatterns)
 * [Tips and tricks](wiki/tipsandtricks)

References:
 * [C++ API docs](http://casadi.sourceforge.net/api/html/annotated.html) A good reference when using CasADi. The Python and Octave APIs, being automatically generated, follow the C++ API very closely.
 * [List of concepts](wiki/listofconcepts)
 * [List of interfaces](wiki/interfaces)
 * [[Publications]]
 * [Design decisions](wiki/designdecisions)

Mailing lists:
 * [Announcements](https://lists.sourceforge.net/mailman/listinfo/casadi-announcements) for new releases of CasADi and other major events (few mails per year)
 * [Developers](https://lists.sourceforge.net/mailman/listinfo/casadi-developers)
 * No*users* mailing list, please use the [forum](http://sourceforge.net/projects/casadi/forums/forum/1271244)

[Admin howto](wiki/adminhowto) | [Repo structure](wiki/repostructure)

----
**NEWS**

*7 October 2012:*<br>
Version 1.5.0beta has now been released. See the [list of changes](wiki/changes_1_5_0) for a list of changes from the previous release. Also see the [changes from the release to the current trunk version](wiki/changes_1_6_0). Check the [documentation for this release](http://casadi.sourceforge.net/v1.5.0beta/api/html/annotated.html).

New or improved features include:
 * Extensive bug fixes.
 * Major improvements to the build system. In addition to compiling on Linux and Windows, CasADi has now compiles well on Mac OS X.
 * A major update of the support for embedding ODE/DAE integrators into symbolic expressions. Forward and adjoint sensitivities to an arbitrary degree is now supported. The integrator formulation has been extended to contain a DAE with initial conditions coupled to another DAE with terminal constraints.
 * [Sundials](https://computation.llnl.gov/casc/sundials/main.html) (version 2.5.0) and [qpOASES](http://www.qpoases.org) (version 3.0) are now distributed with CasADi.
 * An interface to the NLP-solver [WORHP](http://worhp.de) has been added.
 * The IPOPT interface has been extended to support calculations of parametric sensitivities using [sIPOPT](https://projects.coin-or.org/Ipopt/wiki/sIpopt).
 * Vast improvements to the `CasADi::SQPMethod` class, CasADi's in-house NLP solver based on sequential quadratic programming. Thanks to Attila Kozma for these improvements!

*6 July 2012:*<br>
Version 1.4.0beta has now been released. See the [list of changes](wiki/changes_1_4_0) for a list of changes from the previous release. Check the [documentation for this release](http://casadi.sourceforge.net/v1.4.0beta/api/html/annotated.html).

New or improved features include:
 * Extensive bug fixes
 * Major performance improvements, in particular related to the matrix-valued expression type (CasAD::MX)
 * Added (still experimental) support for just-in-time compilation using the LLVM framework.
 * Major changes to the CasAD::Integrator. The new DAE syntax is based on a semi-explicit form, although the ODE part of the DAE is allowed to be implicit.

*10 October 2011:*<br>
Version 1.3.0beta has now been released. See the [list of changes](wiki/changes_1_3_0) for a list of changes from the previous release. Check the [documentation for this release](http://casadi.sourceforge.net/v1.3.0beta/api/html/annotated.html).

New or improved features include:
 * Extensive bug fixes
 * Interfaces to several new tools, including the OOQP, qpOASES and the ACADO integrators
 * A feature complete Octave front-end (though not as stable as the Python front-end)
 * Faster, more economical symbolic and numeric Jacobians through graph coloring
 * Symbolic Jacobian generation for the MX class, using both forward and adjoint mode (still beta)
 * An automated test robot compiles the trunk and runs the test suit after every commit with GCC as well as Visual C++, making the trunk notably more stable than before. Thanks Joris for this great feature!
 * Automatic transformation of certain MX graphs to the (less economical but more efficient) SX graph.

*1 June 2011:*<br>
Version 1.2.0beta has now been released. See the [list of changes](wiki/changes_1_2_0) for a list of changes from the previous release.

New or improved features include:
 * Extensive bug fixes
 * A major documentation effort (thanks Joris and Attila!)
 * A Python-based test suite 
 * A first version of a symbolic Jacobian generation for the MX class
 * An Octave front-end (working but not yet completed)

*8 February 2011:*<br>
Version 1.1.0beta has now been released, the first completely public release. You will find it in the Sourceforge SVN, where the code is now located. Enjoy!
