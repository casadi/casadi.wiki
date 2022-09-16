
# Standard documentation for `Sparsity.enlarge`,`Sparsity.hash`:
> 
>      Enlarge matrix.
> 
>      enlarge(self, int nrow, int ncol, [int] rr, [int] cc, bool ind1)
> 
> 
>    Make the matrix larger by inserting empty rows and columns, keeping 
>    the 
>    existing non-zeros
> 
>    For the matrices A to B A(m, n) length(jj)=m , length(ii)=n B(nrow, 
>    ncol)
> 
>    A=enlarge(m, n, ii, jj) makes sure that
> 
>    B[jj, ii] == A
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_cr
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/sparsity.hpp#L693
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/sparsity.cpp#L520-L524
> 
> 
> 
> 
>    
> 
>      Enlarge matrix.
> 
>      hash(self) -> std::size_t
> 
> 
>    Make the matrix larger by inserting empty rows and columns, keeping 
>    the 
>    existing non-zeros
> 
>    For the matrices A to B A(m, n) length(jj)=m , length(ii)=n B(nrow, 
>    ncol)
> 
>    A=enlarge(m, n, ii, jj) makes sure that
> 
>    B[jj, ii] == A
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_cr
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/sparsity.hpp#L1041
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/sparsity.cpp#L771-L773
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

