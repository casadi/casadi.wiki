Changes v2.1.0 to v2.2.0

* `Sparsity::triu(n)` and `Sparsity::tril(n)` has been replaced by `Sparsity::upper(n)` and `Sparsity::lower(n)`, respectively. The syntax `triu(A)` and `tril(A)` continues to mean obtaining the lower/upper triangular part of a matrix.