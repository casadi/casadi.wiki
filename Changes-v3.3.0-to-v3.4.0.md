## Credit where credit is due: Proper attribution of linear solver routines, reimplementation of code generation for linear solvers [#2158](https://github.com/casadi/casadi/issues/2158), [#2134](https://github.com/casadi/casadi/issues/2134)

CasADi 3.3 introduced support for two sparse direct linear solvers relying based on sparse direct QR factorization and sparse direct LDL factorization, respectively. In the release notes and in the code, it was not made clear enough that part of these routines could be considered derivative works of CSparse and LDL, respectively, both under copyright of Tim Davis. In the current release, routines derived from CSparse and LDL are clearly marked as such and to be considered derivative work under LGPL. All these routines reside inside the `casadi::Sparsity` class.
Since CasADi, CSparse and LDL all have the same open-source license (LGPL), this will not introduce any additional restrictions for users.

Since C code generated from CasADi is *not* LGPL (allowing CasADi users to use the generated code freely), all CSparse and LDL derived routines have been removed or replaced in CasADi's C runtime. This means that code generation for CasADi's 'qr' and 'ldl' is now possible without any additional license restrictions.


##
 * Some CasADi operations failed when the product of rows and columns of a matrix was larger then `2^31-1`.
   This limit has been raised to `2^63-1` by changing CasADi integer types to `casadi_int` (`long long`).
   The change is hidden for Python/Octave/Matlab users, but C++ users may be affected.


 * Fixed various bottlenecks in large scale MX Function initialization
 * SX Functions can be serialized/pickled/saved now.
 * Added `for-loop equivalents` to the users guide
 * New backend for parallel maps: "thread" target, shipped in the binaries.
 * Binaries now come with a larger set of plugins enabled.
 * Uniform 'success' flag in `solver.stats()` for NLP, conic
 * Added `evalf` function to numerically evaluate an SX/MX matrix that does not depend on any symbols
 * Added `diff` and `cumsum` (follows the Matlab convention)
 