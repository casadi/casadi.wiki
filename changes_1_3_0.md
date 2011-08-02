Changes from version 1.2.0beta to trunk

 * In the Matrix\<\> class, the behavior of operator() and operator[] have changed for integer arguments. If A is a matrix A[k] and A(i,j) return 1-by-1 matrices rather than the underlying datatype.
 * The signature of the Simulator class has changed and is now identical to that of the Integrator class by default. Instead of SIMULATOR_X0 etc the user can use INTEGRATOR_X0, etc.
 * Moved eval(...) member functions from SXFunction to XFunction, meaning that they are now available for both SXFunction and MXFunction
 * Created a function expand() in MXFunction which expands a matrix valued graph into a scalar valued graph, i.e. transforms and MXFunction to an SXFunction
