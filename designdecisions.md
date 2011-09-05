Ordered from very important to minor, here are some design decisions on which CasADi is based:

## MX should mirror SXMatrix as close as possible 
This is why indexing into SXMatrix returns a 1x1 matrix, rather than SX. The same holds for DMatrix
## CasADi core classes should have a limited and stable set of methods 
[source:trunk/casadi CasADi core] classes should quickly become stable. Casadi should stay feature minimal, small, easy to maintain. Extra features should go in the *_tools.{c,h}pp files. These "tools collections" can grow larger and larger, and eventually can be split into multiple files.
Growth on [source:trunk/interfaces CasADi interfaces] has no restrictions.

## The mapping from CasADi C++ to a hosted language should be close to 1-to-1 

## No external dependencies are allowed in the core 
It is important that the core of CasADi remains completely stand-alone.

## casadi Octave syntax mirror that of symbolic matlab syntax as much as possible 

## casadi should throw helpful and information-loaded error messages for new/confused users 
e.g. When multiplying matrices of inequal size:
```
RuntimeError: matrix_matrix: dimension mismatch.
Left argument has shape (2 x 2 = 4 | 4), right has shape (5 x 5 = 25 | 25)
```

## Non-public C++ data members should have names starting with lower case and end with underscore "_" 


## CasADi is a C++ package - C syntax must be avoided 
E.g. for printing, error handling, macros, malloc/free etc.

lasses must have one constructor only, use of the implicit copy constructor is encouraged 