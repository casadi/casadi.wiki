### Coding guidelines for CasADi 

    * Keep a clear separation between public classes and internal classes. Public classes should be interfaced to Python/Octave.
    * `SX` should be avoided in examples and tutorials in favor of `SXMatrix` too keep the number of new concepts introduced to users low.
    * `MX` should mirror `SXMatrix` as close as possible
      - This is why indexing into `SXMatrix` returns a 1x1 matrix, rather than `SX`. The same holds for `DMatrix`
      - When `MX` becomes as mature and efficient as `SXMatrix`, it makes sense for users to work only with `MX`.
    * CasADi core classes should have a limited and stable set of methods
      - [source:trunk/symbolic CasADi core] classes should quickly become stable. Casadi should stay feature minimal, small, easy to maintain. 
      - Extra features should go in the `*_tools.{c,h}pp` files. These "tools collections" can grow larger and larger, and eventually can be split into multiple files.
      - Growth on [source:trunk/interfaces CasADi interfaces] has no restrictions, but should only interact with each other through base-classes in the CasADi core.
    * The mapping from CasADi C++ to a hosted language should be close to 1-to-1
    * No external dependencies are allowed in the core
      - It is important that the core of CasADi remains completely stand-alone.
      - There is one exception to this rule: LLVM is now an optional dependency
    * CasADi Octave syntax mirror that of Symbolic Toolbox for Matlab as much as possible
    * CasADi should throw helpful and information-loaded error messages for new/confused users
      - E.g. When multiplying matrices of inequal size
        {{{
RuntimeError: matrix_matrix: dimension mismatch.
Left argument has shape (2 x 2 = 4 | 4), right has shape (5 x 5 = 25 | 25)
        
```
    * CasADi using the following naming convensions:
      - Non-public data members should have lower-case names and end with underscore "_"
      - Public data members should have lower-case names
      - Local variables have lower-case names, this includes function arguments
      - Classes use `CamelCase`
      - Function (member functions and other) have lower-case names
      - Abreviations "QP", "NLP" etc. are written in upper-case
      - Constants are written in `UPPER_CASE`
      - Options using the `OptionsFunctionality` class are written in lower-case
    * CasADi is a C++ package,  C syntax is not permitted, e.g.
      - No "printf" for printing, use input/output streams
      - Error handling by exceptions not return flags
      - Avoid macros and defines, use typedefs and constants instead
      - Use new/delete instead of malloc/free, or better avoid it altogether and use CasADi's reference counting
implicit copy constructor (and hence also operator=) is strongly encouraged