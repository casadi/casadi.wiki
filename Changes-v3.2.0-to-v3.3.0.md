# API changes
## Refactored printing of function objects
The default printout of Function instances is now shorter and consistent across different Function derived classes (SX/MX functions, NLP solvers, integrators, etc.). The new syntax is:
```python
from casadi import *
x = SX.sym('x')
y = SX.sym('x',2)
f = Function('f', [x,y],[sin(x)+y], ['x', 'y'], ['r'])
print(f) # f:(x,y[2])->(r[2]) SXFunction
f.disp() # Equivalent syntax (MATLAB style)
f.disp(True) # Print algorithm
```
I.e. you get a list of inputs, with dimension if non-scalar, and a name of the internal class (here SXFunction).
You can also get the name as a string: `str(f)` or `f.str()`. If you want to print the algorithm, pass an optional argument "True", i.e. `f.str(True)` or `f.disp(True)`.

## Other changes
 * `inv()` is now more efficient for large `SX`/`DM` matrices, and is evaluatable for `MX` (`cparse` by default).
    The old variant is still available for `SX`/`MX` as `inv_minor`, and for `MX` as `inv_node`.
 * Linear solver-related defaults are now set to `csparse` as opposed to `symbolicqr`
 * In Matlab, when the CasADi result is a `vector<bool>`, this gets mapped to a logical matrix. E.g. `which_depends` is affected by this change.
 * The sum-of-squares operator is now called `sumsqr` instead of `sum_square`.

# New and improved features


 * `A\y` and `y'/A` now work in Matlab/Octave
 * Matrix power works
 * First major release with [Opti](http://labs.casadi.org/Opti)
 * `shell` compiler now works on Windows, allowing to do `jit` using Visual Studio
 * Added introspection methods `instruction_*` that work for SX/MX Functions. See `accessing_mx_algorithm` example to see how you can walk an MX `graph`.
 * Experimental feature to export SX/MX functions to pure-Matlab code.

# Distribution/build system
 * Python interface no longer searches for/links to Python libraries (on Linux, OSX)
 * Python interface no longer depends on Numpy at compile-time; CasADi works for any numpy version now
 * Python binaries and wheels have come a step closer to true `manylinux`.
   CasADi should now run on CentOS 5.