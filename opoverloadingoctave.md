On the [basic octave level](http://www.gnu.org/software/octave/doc/interpreter/Operator-Overloading.html#Operator-Overloading), operator overloading happens with global functions such as `times`, `add`.

SWIG octave uses a refined dispatching strategy. Whenever either of the arguments is a swig_ref, there is `dispatch_binary_op` logic going on, defined in `octrun.swg`.

Consider the addition operation `a+b`, with `a` an octave scalar and `b` an SXMatrix.

This dispatching logic goes as follows:
 * verbify the operator name: addition -\> 'add'
 * try to call the operator from the left `lhs.__add__(rhs)`
 * if that fails, attempt to call `op_scalar_add_SXMatrix`
 * if that fails, attempt to call `op_scalar_add_any`
 * if that fails, attempt to call `op_any_add_SXMatrix`

Note that there is, sadly, no logic to call the operator from the right `rhs.__radd__(lhs)`. This feature would certainly simplify things. (NOTE: this feature exists in SWIG 2.0)

The way we deal with now is by adding the following line to [[xcasadi]]:
```
global op_scalar_add_any = @(a,b) b.__radd__(a)
```
The function must be a global.

Scalar operations have other names. For example:
`.*` -\> `el_mul`

## Concatenation 

Concatenation (horzcat, vertcat) is the operation performed when doing [a b] or [a;b]. This section describes the way we*suspect* that concatenation works in octave 3.2.4.


 * It all starts with a call to "DEFUN(vertcat" or "DEFUN(horzcat"  in `data.cc`
 * The operation get's passed on to `do_cat` in `data.cc`, which will query `dims()` on all arguments to see if they match up for concatenation. When they match up, the first argument is copied and resize to size 0-0 and then again resized to the final concatenated shape. The last step is a whole series of `do_cat_op(v1,v2,ra_idx)` operations.
 * A `do_cat_op(v1,v2,ra_idx)` must place v2 into v1 (which is the resized first argument in the above paragraph). ra_idx is an offset in (rows, cols) to put the block v2 at in v1. The octave statement [a b c] will lead to three seperate `do_cat_op(v1,v2,ra_idx)` calls.
 * `do_cat_op` does a `octave_value_typeinfo::lookup_cat_op()` on the type_id()'s of v1 and v2
 * `octave_value_typeinfo::lookup_cat_op()` calls `octave_value_typeinfo::do_lookup_cat_op`
 * `octave_value_typeinfo::do_lookup_cat_op()` calls cat_ops.checkelem (t1, t2)}}};
 * `cat_ops` is a `Array2<void *>`;
 * `cat_ops` is built up with `INSTALL_CATOP` maro calls, which invokes `octave_value_typeinfo::do_register_cat_op`


It follows from above that we must extend octave SWIG with at least:
 * `dims()`
