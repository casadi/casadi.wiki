<br/>

Things to look at in this Wiki: 

- 👉 [[Onboarding Guide]]
- 👉 [Python API with editable wiki pages](https://web.casadi.org/python-api/index2.html) for additional documentation

Below you can find the old homepage. Our new homepage is here: http://casadi.org

<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

![CasADi](https://github.com/casadi/casadi/blob/master/docs/api/style/casadi.png)<br/>

_[jump to install instructions](InstallationInstructions)_

# Welcome to CasADi!
CasADi is a symbolic framework for [algorithmic (a.k.a. automatic) differentiation](http://en.wikipedia.org/wiki/Automatic_differentiation) and numeric optimization. Using the syntax of computer algebra systems, it allows users to construct symbolic expressions consisting of either scalar- or (sparse) matrix-valued operations. These expressions can then be efficiently differentiated using state-of-the-art algorithms for algorithmic differentiation in forward and reverse modes and graph coloring techniques for generating complete, large and sparse Jacobians and Hessians.

The main purpose of the tool is to be a low-level tool for quick, yet highly efficient implementation of algorithms for nonlinear numerical optimization. Of particular interest is dynamic optimization, using either a collocation approach, or a shooting-based approach using embedded ODE/DAE-integrators. In either case, CasADi relieves the user from the work of efficiently calculating the relevant derivative or ODE/DAE sensitivity information to an arbitrary degree, as needed by the NLP solver. This together with a full-featured [Python](http://www.python.org/) front end, as well as back ends to state-of-the-art codes such as [Sundials](https://computation.llnl.gov/casc/sundials/main.html) (CVODES, IDAS and KINSOL), [IPOPT](http://www.coin-or.org/Ipopt/), [WORHP](http://www.worhp.de/), [SNOPT](http://www.sbsi-sol-optimize.com/asp/sol_product_snopt.htm) and [KNITRO](http://artelys.com/knitro), drastically reduces the effort of implementing the methods compared to a pure C/C++/Fortran approach.

Every feature of CasADi (with very few exceptions) is available in C++ and Python with little to no difference in performance, so the user has the possibility of working completely in C++, Python or mixing the languages. We recommend new users to try out the Python version first, since it allows interactivity and is better documented than the C++ front-end.

CasADi is an open-source tool, written in self-contained C++ code, depending only on the C++ Standard Library. It is developed by Joel Andersson and Joris Gillis at the [Optimization in Engineering Center, OPTEC](http://www.kuleuven.be/optec/) of the K.U. Leuven under supervision of [Moritz Diehl](http://homes.esat.kuleuven.be/~mdiehl/). CasADi is distributed under the [LGPL](http://www.gnu.org/licenses/lgpl.html) license, meaning the code can be used royalty-free even in commercial applications.

# Pointers

In the following pages, you will find instructions on how to install and use [CasADi](http://casadi.org), as well as pointers to how to get more help.

Help and support:
 * [Download/Installation instructions](wiki/InstallationInstructions)
 * [[FAQ]]
 * [Forum](https://groups.google.com/forum/?fromgroups=#!forum/casadi-users)
 * [Additional/professional support](wiki/support)


***
<a href="http://www.youtube.com/watch?feature=player_embedded&v=Xfcp5RK7XZQ" target="_blank"><img src="http://img.youtube.com/vi/Xfcp5RK7XZQ/0.jpg" 
alt="Code demo of CasADi" width="240" height="180" border="10" /><br/>
CasADi 3 talk
***

Getting Started:
 * [User guide](wiki/User-guide)
 * [Examples](wiki/examples)
 * [Workshops](wiki/workshops) | [Talks](wiki/talks)
 * [Cheatsheets](wiki/cheatsheets)
 * [Tips and tricks](wiki/tipsandtricks)
 * [Contribute to the project](wiki/contribute)

References:
 * [C++ API docs](http://docs.casadi.org) A good reference when using CasADi. The Python/Matlab API, being automatically generated, follows the C++ API very closely. For developers, there is an [internal API](http://docslatest.casadi.org/api/internal).
 * [List of interfaces](wiki/interfaces)
 * [Publications & how to cite](Publications)
 * [Coding guidelines](wiki/codingguidelines)
 * [Versioning](wiki/versioning)
 * [Blog](http://labs.casadi.org)
 * [List of changes from the release to the current trunk version](wiki/Changes-v3.3.0-to-v3.4.0). 

[Admin howto](wiki/adminhowto) | [Repo structure](wiki/repostructure)

# News
*6 March 2018:*<br>
CasADi 3.4.0 has been released. 
See the [list of changes](wiki/Changes-v3.3.0-to-v3.4.0) for a list of changes from the previous release. Check the [documentation for this release](http://docs.casadi.org/3.4.0).

*14 November 2017:*<br>
CasADi 3.3.0 has been released. 
See the [list of changes](wiki/Changes-v3.2.0-to-v3.3.0) for a list of changes from the previous release. Check the [documentation for this release](http://docs.casadi.org/3.3.0).

*26 May 2017:*<br>
CasADi 3.2.0 has been released. 
See the [list of changes](wiki/Changes-v3.1.0-to-v3.2.0) for a list of changes from the previous release. Check the [documentation for this release](http://docs.casadi.org/3.2.0).

*13 November 2016:*<br>
CasADi 3.1.0 has been released. See the [list of changes](wiki/Changes-v3.0.0-to-v3.1.0) for a list of changes from the previous release. Check the [documentation for this release](http://docs.casadi.org/3.1.0).

*17 August 2016:*<br>
Release candidate 1 for version 3.1 is now available. See the [list of changes](wiki/Changes-v3.0.0-to-v3.1.0) for a list of changes from the previous release. Check the [documentation for this release](http://docs.casadi.org/3.1.0-rc1).

*23 March 2016:*<br>
CasADi 3.0.0 has been released. See the [list of changes](wiki/Changes-v2.4.0-to-v3.0.0) for a list of changes from the previous release. Check the [documentation for this release](http://docs.casadi.org/3.0.0).

*24 January 2016:*<br>
Release candidate 1 for version 3.0 is now available.

*December 2015:*<br>
Version 2.4.2 brings binaries for OSX for the first time (Python and Matlab)

*22 September 2015:*<br>
Version 2.4.0 has now been released. See the [list of changes](wiki/Changes-v2.3.0-to-v2.4.0) for a list of changes from the previous release. Check the [documentation for this release](http://casadi.sourceforge.net/v2.4.0-rc1/api/html/).

*3 August 2015:*<br>
Release candidate 1 for version 2.4.0 is now available.

*19 March 2015:*<br>
Release candidate 1 for version 2.3.0 is now available. See the [list of changes](wiki/Changes-v2.2.0-to-v2.3.0) for a list of changes from the previous release. Check the [documentation for this release](http://casadi.sourceforge.net/v2.3.0-rc1/api/html/).

*23 January 2015:*<br>
Version 2.2.0 has now been released. For this release we put a major effort towards a [Matlab interface](wiki/matlab). See the [list of changes](wiki/Changes-v2.1.0-to-v2.2.0) for a list of changes from the previous release. Check the [documentation for this release](http://docs.casadi.org/2.2.0).

*11 October 2014:*<br>
Version 2.1.0 has now been released. See the [list of changes](wiki/Changes-v2.0.0-to-v2.1.0) for a list of changes from the previous release. Check the [documentation for this release](http://docs.casadi.org/2.1.0).

*25 July 2014:*<br>
Version 2.0.0 has now been released. See the [list of changes](wiki/Changes-v1.9.0-to-v2.0.0) for a list of changes from the previous release. Check the [documentation for this release](http://docs.casadi.org/2.0.0).

*2 April 2014:*<br>
Version 1.9.0beta has now been released. See the [list of changes](wiki/Changes-v1.8.0-to-v1.9.0) for a list of changes from the previous release. Check the [documentation for this release](http://docs.casadi.org/1.9.0).

*16 February 2014:*<br>
Version 1.8.0beta has now been released. See the [list of changes](wiki/changes_1_8_0) for a list of changes from the previous release. Check the [documentation for this release](http://docs.casadi.org/1.8.0).

*19 July 2013:*<br>
Version 1.7.1beta has now been released. This is a maintenance release with various bugfixes. Check the [documentation for this release](http://casadi.sourceforge.net/v1.7.1/api/html/annotated.html).

*28 June 2013:*<br>
Version 1.7.0beta has now been released. See the [list of changes](wiki/changes_1_7_0) for a list of changes from the previous release. Check the [documentation for this release](http://casadi.sourceforge.net/v1.7.0/api/html/annotated.html).

New or improved features include:
 * Extensive bug fixes.
 * Nightly builds and binary distribution of the code for Windows and Linux.
 * AD with matrix-valued atomic operations (`MX`) has reached a stable state. Vast improvements in speed over older previous versions of the code.
 * C-code generation has now been extended to expressions with matrix-valued atomic operations (`MX`).
 * Major, non-backwards compatible update to the NLP solver syntax. See the [list of changes](wiki/changes_1_7_0) for details on conversion from previous versions

*7 March 2013:*<br>
Version 1.6.0beta has now been released. See the [list of changes](wiki/changes_1_6_0) for a list of changes from the previous release. Check the [documentation for this release](http://casadi.sourceforge.net/v1.6.0/api/html/annotated.html).

*7 October 2012:*<br>
Version 1.5.0beta has now been released. See the [list of changes](wiki/changes_1_5_0) for a list of changes from the previous release. Check the [documentation for this release](http://casadi.sourceforge.net/v1.5.0beta/api/html/annotated.html).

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