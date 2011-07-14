See the [report:1 ticket system], for a detailed list.

**Build system**
 * After updating CasADi, if some SWIG interfaced header files have been edited, it might be necessary to manually delete the "swig" subdirectory in your build directory. make clean should also work, but probably takes longer.
 * When building with Visual studio, make install_python does not work. Instead, the files need to be manually copied to the correct location (#159).

**CasADi core**
 * Sparsity detection does not work for MXFunction with sparse inputs

**Python frontend**
 * Deep copying expressions using copy.deepcopy(x) does not work in general #156.
 * Segfault possible when getting saving references to internal variables belonging to temporary variables #179