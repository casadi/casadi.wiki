Changes v2.1.0 to v2.2.0

* `Sparsity::triu(n)` and `Sparsity::tril(n)` has been replaced by `Sparsity::upper(n)` and `Sparsity::lower(n)`, respectively. The syntax `triu(A)` and `tril(A)` continues to mean obtaining the lower/upper triangular part of a matrix. Cf. [#1285](https://github.com/casadi/casadi/issues/1285)
* The Python interface is no longer built by default. If you wish to build the Python interface, you should pass `-DWITH_PYTHON=ON` to the cake command (e.g. `cmake -DWITH_PYTHON=ON ..`) or edit the CMakeCache.txt file. Cf. [#1202](https://github.com/casadi/casadi/issues/1202)