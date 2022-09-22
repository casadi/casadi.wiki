
# Standard documentation for `evalf`:
> 
>      Evaluates the expression numerically.
> 
>      evalf(DM x) -> DM
>      evalf(SX x) -> DM
>      evalf(MX x) -> DM
> 
> 
>    An error is raised when the expression contains symbols
> 
>    Extra doc: https://github.com/casadi/casadi/wiki/L_rf
> 
>    Doc source: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/mx.hpp#L798
> 
>    Implementation: 
>    https://github.com/casadi/casadi/blob/develop/casadi/core/mx.hpp#L798-L800
> 
> 
> 
> 
>    

# Extra documentation

Evaluate an SX or MX expression and returns the result as a DM variable if the expression doesn't contain any symbols.

# Example:

```
a = cs.MX([1,2])
b = cs.exp(a)
```
```
b.to_DM()
```
This throws an exception since b is not yet evaluated.

```
cs.evalf(b)
```
Result: DM([2.71828, 7.38906])


`