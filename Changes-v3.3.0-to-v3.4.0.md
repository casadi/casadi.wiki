## Credit where credit is due: Proper attribution of linear solver routines, reimplementation of code generation for linear solvers [#2158](https://github.com/casadi/casadi/issues/2158), [#2134](https://github.com/casadi/casadi/issues/2134)

CasADi 3.3 introduced support for two sparse direct linear solvers relying based on sparse direct QR factorization and sparse direct LDL factorization, respectively. In the release notes and in the code, it was not made clear enough that part of these routines could be considered derivative works of CSparse and LDL, respectively, both under copyright of Tim Davis. In the current release, routines derived from CSparse and LDL are clearly marked as such and to be considered derivative work under LGPL. All these routines reside inside the `casadi::Sparsity` class.
Since CasADi, CSparse and LDL all have the same open-source license (LGPL), this will not introduce any additional restrictions for users.

Since C code generated from CasADi is *not* LGPL (allowing CasADi users to use the generated code freely), all CSparse and LDL derived routines have been removed or replaced in CasADi's C runtime. This means that code generation for CasADi's 'qr' and 'ldl' is now possible without any additional license restrictions.


##

 * Fixed various bottlenecks in large scale MX Function initialization
 * SX Functions can be serialized/pickled/saved now.
 * New backend for parallel maps: "thread" target, shipped in the binaries.
 * Binaries now come with a larger set of plugins enabled.
 