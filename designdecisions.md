Ordered from very important to minor, here are some design decisions on which CasADi is based:

## MX should mirror SXMatrix as close as possible 
This is why indexing into SXMatrix returns a 1x1 matrix, rather than SX. The same holds for DMatrix
## CasADi core classes should have a limited and stable set of methods 
