On the [basic octave level](http://www.gnu.org/software/octave/doc/interpreter/Operator-Overloading.html#Operator-Overloading), operator overloading happens with global functions such as `times`, `add`.

SWIG octave uses a refined dispatching strategy. Whenever either of the arguments is a swig_ref, there is `dispatch_binary_op` logic going on, defined in `octrun.swg`.

Consider the addition operation `a+b`, with `a` an octave scalar and `b` an SXMatrix.

This dispatching logic goes as follows:
 * verbify the operator name: addition -\> 'add'
 * try to call the operator from the left `lhs.__add__(rhs)`
 * if that fails, attempt to call `op_scalar_add_SXMatrix`
 * if that fails, attempt to call `op_scalar_add_any`
 * if that fails, attempt to call `op_any_add_SXMatrix`

Note that there is, sadly, no logic to call the operator from the right `rhs.__radd__(lhs)`. This feature would certainly simplify things.

The way we deal with `a+b` when a is an octave scalar, b is an SXMatrix is by adding the following line to [[xcasadi]]:
```
global op_scalar_add_any = @(a,b) b.__radd__(a)
```
The function must be a global.

Scalar operations have other names. For example:
