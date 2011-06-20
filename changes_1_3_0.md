Changes from version 1.2.0beta to trunk

 * In the Matrix\<\> class, the behavior of operator() and operator[] have changed for integer arguments. If A is a matrix A[k] and A(i,j) return 1-by-1 matrices rather than the underlying datatype.
