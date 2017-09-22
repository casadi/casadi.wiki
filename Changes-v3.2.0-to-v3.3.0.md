# Currently no changes

# API changes
 * `inv()` is now more efficient for large `SX`/`DM` matrices, and is evaluatable for `MX` (`cparse` by default).
    The old variant is still available for `SX`/`MX` as `inv_minor`, and for `MX` as `inv_node`.
 * Linear solver-related defaults are now set to `csparse` as opposed to `symbolicqr`
 * Printing got an overhaul. To print the body a `Function`, use `f.disp(true)`
 
# Added features
 * `A\y` and `y'/A` now work in Matlab/Octave
 * Matrix power works
 * First major release with [Opti](http://labs.casadi.org/Opti)
