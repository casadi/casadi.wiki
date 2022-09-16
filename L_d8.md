
# Standard documentation for `Sparsity.amd`:
> 
>      Approximate minimal degree preordering.
> 
>      amd(self) -> [int]
> 
> 
>    Fill-reducing ordering applied to the sparsity pattern of a linear 
>    system 
>    prior to factorization. The system must be symmetric, for an 
>    unsymmetric 
>    matrix A, first form the square of the pattern, A'*A.
> 
>    The implementation is a modified version of cs_amd in CSparse 
>    Copyright(c) 
>    Timothy A. Davis, 2006-2009 Licensed as a derivative work
>     under the GNU 
>    LGPL
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_d8
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/sparsity.hpp#L913
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/sparsity.cpp#L683-L685
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

