
# Standard documentation for `GenericMatrixCommon`:
> 
>      [INTERNAL] 
> 
>    ::
> 
>      GenericMatrixCommon() -> 
> 
>     Matrix base class.
> 
>    This is a common base class for  MX and Matrix<>, introducing a uniform 
>    syntax and implementing common 
>    functionality using the curiously recurring 
>    template pattern (CRTP) 
>    idiom.
>     The class is designed with the idea that 
>    "everything is a matrix",
>     that is, also scalars and vectors.
>    This 
>    philosophy makes it easy to use and to interface in particularly
>     with 
>    Python and Matlab/Octave.
>     The syntax tries to stay as close as possible to 
>    the ublas syntax 
>    when it comes to vector/matrix operations.
>     Index starts 
>    with 0.
>    Index vec happens as follows: (rr, cc) -> k = rr+cc*size1()
>    Vectors 
>    are column vectors.
>     The storage format is Compressed Column Storage (CCS), 
>    similar to 
>    that used for sparse matrices in Matlab, 
>    but unlike this 
>    format, we do allow for elements to be structurally 
>    non-zero but 
>    numerically zero.
>     The sparsity pattern, which is reference counted and 
>    cached, can be 
>    accessed with Sparsity&  sparsity()
>    Joel Andersson
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1am
> 
>    C++ includes: generic_matrix.hpp
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

