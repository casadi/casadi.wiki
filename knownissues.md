See the [issues](/casadi/casadi/issues), for a detailed list.

**Build system**
 * After updating CasADi, if some SWIG interfaced header files have been edited, it might be necessary to manually delete the "swig" subdirectory in your build directory. make clean should also work, but probably takes longer.
 * When building with Visual studio, make install_python does not work. Instead, the files need to be manually copied to the correct location (#159).

**CasADi core**
 * Sparsity detection does not work for MXFunction with sparse inputs
 * SXFunction.jacobian only works for dense outputs (in forward mode)

**Python front-end**
 * Deep copying expressions using copy.deepcopy(x) does not work in general #156.
 * `a+=b` will not work when a is a numpy type and b a casadi type. This is a limitation of numpy #213. An error will be thrown.

**Octave front-end**
 * The Octave front-end does not work with the trunk version of SWIG. This is due to the fact that the Octave patcher currently cannot detect if a patch has already been applied or not. See #240.

**Ipopt interface**
