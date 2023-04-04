
# Standard documentation for `MX_einstein`,`einstein`:
> 
>      [INTERNAL] 
> 
>    ::
> 
>      einstein(MX A, MX B, [int] dim_a, [int] dim_b, [int] dim_c, [int] a, [int] b, [int] c) -> MX
>      einstein(MX A, MX B, MX C, [int] dim_a, [int] dim_b, [int] dim_c, [int] a, [int] b, [int] c) -> MX
> 
>    Computes an einstein dense tensor contraction.
> 
>    Computes the product: C_c = A_a + B_b where a b c are index/einstein 
> 
>    notation in an encoded form
> 
>    For example, an matrix-matrix product may be written as: C_ij = A_ik 
>    B_kj
> 
>    The encoded form uses strictly negative numbers to indicate labels. 
>    For the
>     above example, we would have: a {-1, -3} b {-3, -2} c {-1 -2}
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_r5
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/mx.hpp#L520
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/mx.cpp#L646-L652
> 
> 
> 
>    .......
> 
>    ::
> 
>      einstein(MX A, MX B, [int] dim_a, [int] dim_b, [int] dim_c, [int] a, [int] b, [int] c)
> 
> 
> 
>    [INTERNAL] 
>    Computes an einstein dense tensor contraction.
> 
>    Computes the product: C_c = A_a + B_b where a b c are index/einstein 
> 
>    notation in an encoded form
> 
>    For example, an matrix-matrix product may be written as: C_ij = A_ik 
>    B_kj
> 
>    The encoded form uses strictly negative numbers to indicate labels. 
>    For the
>     above example, we would have: a {-1, -3} b {-3, -2} c {-1 -2}
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_r5
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/mx.hpp#L520
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/mx.cpp#L646-L652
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
>      einstein(MX A, MX B, MX C, [int] dim_a, [int] dim_b, [int] dim_c, [int] a, [int] b, [int] c)
> 
> 
> 
>    [INTERNAL] 
>    Computes an einstein dense tensor contraction.
> 
>    Computes the product: C_c = A_a + B_b where a b c are index/einstein 
> 
>    notation in an encoded form
> 
>    For example, an matrix-matrix product may be written as: C_ij = A_ik 
>    B_kj
> 
>    The encoded form uses strictly negative numbers to indicate labels. 
>    For the
>     above example, we would have: a {-1, -3} b {-3, -2} c {-1 -2}
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_r5
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/mx.hpp#L514
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/mx.cpp#L638-L644
> 
> 
> 
>    .............
> 
> 
> 
>    
> 
>      Computes an einstein dense tensor contraction.
> 
>    ::
> 
>      einstein(DM A, DM B, [int] dim_a, [int] dim_b, [int] dim_c, [int] a, [int] b, [int] c) -> DM
>      einstein(SX A, SX B, [int] dim_a, [int] dim_b, [int] dim_c, [int] a, [int] b, [int] c) -> SX
>      einstein(MX A, MX B, [int] dim_a, [int] dim_b, [int] dim_c, [int] a, [int] b, [int] c) -> MX
>      einstein(DM A, DM B, DM C, [int] dim_a, [int] dim_b, [int] dim_c, [int] a, [int] b, [int] c) -> DM
>      einstein(SX A, SX B, SX C, [int] dim_a, [int] dim_b, [int] dim_c, [int] a, [int] b, [int] c) -> SX
>      einstein(MX A, MX B, MX C, [int] dim_a, [int] dim_b, [int] dim_c, [int] a, [int] b, [int] c) -> MX
> 
> 
>    Computes the product: C_c = A_a + B_b where a b c are index/einstein 
> 
>    notation in an encoded form
> 
>    For example, an matrix-matrix product may be written as: C_ij = A_ik 
>    B_kj
> 
>    The encoded form uses strictly negative numbers to indicate labels. 
>    For the
>     above example, we would have: a {-1, -3} b {-3, -2} c {-1 -2}
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_r5
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/mx.hpp#L520
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/mx.cpp#L646-L652
> 
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

