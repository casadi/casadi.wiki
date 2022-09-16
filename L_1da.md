
# Standard documentation for `GenDM_sym`,`GenSX_sym`,`GenMX_sym`:
> 
>      Create a vector of length r of vectors of length p.
> 
>      sym(str name, int nrow, int ncol) -> DM
>      sym(str name, (int,int) rc) -> DM
>      sym(str name, Sparsity sp) -> DM
>      sym(str name, Sparsity sp, int p) -> [DM]
>      sym(str name, int nrow, int ncol, int p) -> [DM]
>      sym(str name, Sparsity sp, int p, int r) -> [[DM]]
>      sym(str name, int nrow, int ncol, int p, int r) -> [[DM]]
> 
> 
>    with nrow-by-ncol symbolic primitives
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1dg
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1060
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1060-L1062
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1020
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1020-L1022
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1041
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1041-L1044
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1013
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1013-L1015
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1036
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1162-L1172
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1052
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1175-L1185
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1060
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1060-L1062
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1027
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1027-L1029
> 
> 
> 
>    .............
> 
> 
> 
>    
> 
>      Create a vector of length r of vectors of length p.
> 
>      sym(str name, int nrow, int ncol) -> SX
>      sym(str name, (int,int) rc) -> SX
>      sym(str name, Sparsity sp) -> SX
>      sym(str name, Sparsity sp, int p) -> [SX]
>      sym(str name, int nrow, int ncol, int p) -> [SX]
>      sym(str name, Sparsity sp, int p, int r) -> [[SX]]
>      sym(str name, int nrow, int ncol, int p, int r) -> [[SX]]
> 
> 
>    with nrow-by-ncol symbolic primitives
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1dg
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1060
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1060-L1062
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1020
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1020-L1022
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1041
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1041-L1044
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1013
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1013-L1015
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1036
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1162-L1172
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1052
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1175-L1185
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1060
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1060-L1062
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1027
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1027-L1029
> 
> 
> 
>    .............
> 
> 
> 
>    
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1060
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1060-L1062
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1020
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1020-L1022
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1041
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1041-L1044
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1013
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1013-L1015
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1036
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1162-L1172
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1052
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1175-L1185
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1060
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1060-L1062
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
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1027
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/generic_matrix.hpp#L1027-L1029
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

