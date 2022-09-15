
# Standard documentation for `Sparsity.pmult`:
> 
>      Permute rows and/or columns.
> 
>      pmult(self, [int] p, bool permute_rows, bool permute_columns, bool invert_permutation) -> Sparsity
> 
> 
>    Multiply the sparsity with a permutation matrix from the left and/or 
>    from 
>    the right P * A * trans(P), A * trans(P) or A * trans(P) with P 
>    defined by 
>    an index vector containing the row for each col. As an 
>    alternative, P can 
>    be transposed (inverted).
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_df
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/sparsity.hpp#L987
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/sparsity.cpp#L745-L748
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

