
# Standard documentation for `GenMX_sym`:
> 
>      Create a vector of length r of vectors of length p.
> 
>      sym(str name, int nrow, int ncol) -> MX
>      sym(str name, (int,int) rc) -> MX
>      sym(str name, Sparsity sp) -> MX
>      sym(str name, Sparsity sp, int p) -> [MX]
>      sym(str name, int nrow, int ncol, int p) -> [MX]
>      sym(str name, Sparsity sp, int p, int r) -> [[MX]]
>      sym(str name, int nrow, int ncol, int p, int r) -> [[MX]]
> 
> 
>    with nrow-by-ncol symbolic primitives
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1dg
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1031
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1031-L1033
> 
> 
> 
>    .......
> 
>    ::
> 
>      sym(str name, (int,int) rc)
> 
> 
> 
>    Construct a symbolic primitive with given dimensions.
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1db
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L991
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L991-L993
> 
> 
> 
>    .............
> 
> 
>    .......
> 
>    ::
> 
>      sym(str name, int nrow, int ncol, int p)
> 
> 
> 
>    Create a vector of length p with nrow-by-ncol symbolic primitives.
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1de
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1012
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1012-L1015
> 
> 
> 
>    .............
> 
> 
>    .......
> 
>    ::
> 
>      sym(str name, int nrow, int ncol)
> 
> 
> 
>    Create an nrow-by-ncol symbolic primitive.
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1da
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L984
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L984-L986
> 
> 
> 
>    .............
> 
> 
>    .......
> 
>    ::
> 
>      sym(str name, Sparsity sp, int p)
> 
> 
> 
>    Create a vector of length p with with matrices.
> 
>    with symbolic primitives of given sparsity
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1dd
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1007
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1133-L1143
> 
> 
> 
>    .............
> 
> 
>    .......
> 
>    ::
> 
>      sym(str name, Sparsity sp, int p, int r)
> 
> 
> 
>    Create a vector of length r of vectors of length p with.
> 
>    symbolic primitives with given sparsity
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1df
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1023
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1146-L1156
> 
> 
> 
>    .............
> 
> 
>    .......
> 
>    ::
> 
>      sym(str name, int nrow, int ncol, int p, int r)
> 
> 
> 
>    Create a vector of length r of vectors of length p.
> 
>    with nrow-by-ncol symbolic primitives
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1dg
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1031
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1031-L1033
> 
> 
> 
>    .............
> 
> 
>    .......
> 
>    ::
> 
>      sym(str name, Sparsity sp)
> 
> 
> 
>    Create symbolic primitive with a given sparsity pattern.
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1dc
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L998
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L998-L1000
> 
> 
> 
>    .............
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

