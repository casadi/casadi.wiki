## Function::factory

* Hessian blocks are now symmetric by default instead of returning only the upper triangular part. Prefix with `:triu` to get the old behavior. Cf. [this issue](https://github.com/casadi/casadi/issues/2696).

## DaeBuilder

The dependent parameters `d` and local dependent variables `w` have been replaced by the single dependent variables `v`.