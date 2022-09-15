
# Standard documentation for `Linsol`:
> 
>      Linear solver.
> 
> 
> 
>    Create a solver for linear systems of equations Solves the linear 
>    system 
>    A*X = B or A^T*X = B for X with A square and non-singular
> 
>    If A is structurally singular, an error will be thrown during init. If
>     A is
>     numerically singular, the prepare step will fail.
>    General information \n
>     @copydoc general_Linsol \n @copydoc 
>    scheme_LinsolInput \n @copydoc 
>    scheme_LinsolOutput \nList of plugins \n @copydoc pluginlist_Linsol 
>    \n \n Note: 
>    some of the plugins in this list might not be available 
>    on your 
>    system. \n Also, there might be extra plugins available to you 
>    that
>     are not listed here. You can obtain their documentation with 
> 
>    <tt>Linsol.doc("myextraplugin")</tt> \n @copydoc plugins_Linsol
> 
>    Joel Andersson
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_1kh
> 
>    C++ includes: linsol.hpp
> 
> 
> 
>    

# Extra documentation

_To edit, see [writing tips](Extra-doc-tips)_.

