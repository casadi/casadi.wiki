A front-end MATLAB is under development in CasADi. Below you find instructions about how to install the front-end as well as current limitations. For more details and discussion, we refer to Github issue [#176](https://github.com/casadi/casadi/issues/176). **Note that the front-end is still very rudimentary and the recommendation is to instead use the (stable) Python front-end.**

# Installation instructions
CasADi's MATLAB front-end uses an extension of [SWIG](http://swig.org) - the software used to generate CasADi's Python front-end. The work on extending the SWIG to support MATLAB is a collaborate effort and we refer to the swig-devel mailing list (cf. [this page](http://www.swig.org/mail.html)) for detailed discussions on how this work is progressing.

To be able to generate the effort, it is therefore necessary to compile the SWIG extension, which can be done as follows:
 1. Make sure that no other SWIG installation is in your path. On Ubuntu, you can uninstall your current SWIG installation with the command `sudo apt-get remove swig`. On OS X and Homebrew, you should be able to keep your existing SWIG installation, just removing it from the path by issuing `brew unlink swig`.
 2. Clone the repository https://github.com/jaeandersson/swig and check out the branch matlab.
 3. In the SWIG repo, issue `sh autogen.sh` in the root to update the configure files.
 4. Compile SWIG using the standard configure-make-make install procedure as described in the installation instructions in the SWIG repo. Make sure the installation was successful and that the compiled swig is in your path.
 5. Check out the latest revision of the **develop branch** of CasADI, cf. https://github.com/casadi/casadi/commits/develop.
 6. Compile CasADi from sources as described on the page https://github.com/casadi/casadi/wiki/InstallationInstructions, but setting 
the flags WITH_MATLAB=ON, e.g. `cmake -DWITH_MATLAB=ON -DWITH_PYTHON=ON (+other arguments) ..`. Inspect the generated CMakeCache.txt and make sure the MATLAB/MEX related variables point to your MATLAB installation. The MATLAB interface will be installed to `${CMAKE_INSTALL_PREFIX}/matlab`.
 7. Start MATLAB and run the command `pathtool`. Add the path to the MATLAB interface (e.g. /home/myname/local/matlab).

# Syntax and usage
The syntax of the MATLAB interface follows the Python interface closely. The major differences are summarized in the user guide: http://casadi.sourceforge.net/users_guide/html/node9.html

# Implementation status and current limitations

This is an incomplete list of missing or broken features in the MATLAB interface. For more details, we refer to the Github issue [#176](https://github.com/casadi/casadi/issues/176): 

 * The generated interface is not deleted properly if you close MATLAB with existing CasADi objects. Always run the command `clean` before closing MATLAB. This is a SWIG issue.
 * Some print-out, in particular from interfaced third-party tools such as IPOPT, will be done to "standard out" and not to the MATLAB command line using the `mexPrintf` command. We recommend you start MATLAB from the command line, using e.g. `matlab -nodesktop`, since the "standard out" and the MATLAB command line then coincide.
 * Slicing and indexing has not yet been implemented, i.e. you can't currently do "A(2,3)" or "B(3) = C" on CasADi objects.
 * Vertical concatenation ([a;b;c] in MATLAB) and horizontal concatenation ([a b c] in MATLAB) is not working using the expected syntax. The interim syntax `SX.casadi_vertcat({a,b,c})`, `SX.casadi_horzcat({a,b,c})` can be used to achieve the same thing.
 * Automatic type conversion works if the converted object is on the right, but not on the left. I.e. if `a = SX.sym('a')`, then `a - 3` works but `3 - a` doesn't. The workaround is to use an explicit type cast: `SX(3) - a`.
 * Dictionaries (i.e. to hold options) has not been implemented.
 * IO scheme vectors currently uses the same syntax as CasADi C++. I.e. `nlp(x=v)` in Python corresponds to `nlpIn('x',v)` in MATLAB.
 * Callback functions have not been implemented.
 * Operator overloading of `&`, `|` and `~` (`and`, `or` and  `not` in MATLAB) is not working
 * To transpose an expression, use `A.'`. `A'` does not give the expected result.

# Examples:
 * Solve the Rosenbrock problem: [rosenbrock.m](https://github.com/casadi/casadi/blob/develop/test/matlab/rosenbrock.m)
 