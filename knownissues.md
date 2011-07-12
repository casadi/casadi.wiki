See the [report:1 ticket system], for a detailed list.

**Build system**
 * After updating CasADi, if some SWIG interfaced header files have been edited, it might be necessary to manually delete the "swig" subdirectory in your build directory. make clean should also work, but probably takes longer.

**CasADi core**
 * Sparsity detection does not work for MXFunction with sparse inputs

**Python frontend**

**Octave frontend**
