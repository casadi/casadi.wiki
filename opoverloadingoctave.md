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

Concatenation (horzcat, vertcat) is the operation performed when doing [a b] or [a;b]. This section how we get concatenation to work.

Every object (string, matrix, number, class instance, swig object, ...) in octave is an instance of `octave_base_value`, thinly wrapped by `octave_value`.

For class instances, concatenation works automagically when you have `vertcat.m` and `horzcat.m` defined in an '@' subfolder. This magic requires `octave_base_value::is_object()`, a virtual function, to return 1. (it's not enough to have an `isobject.m` function).

SWIG objects are represented by `octave_swig_ref` and `octave_swig_type` instances. Both inherit from `octave_base_value` and are defined in `octrun.swg`. Adding an extra virtual function declaration for `is_object()` in `octrun.swg` does the trick. There is a [[experimental/joris/patch-1.3.40.patch](/casadi/casadi/blob/f9c764346aeba3abcab1e057d0f9958c5c406fbe/experimental/joris/patch-1.3.40.patch) patchfile] that does exactly this.

SWIG happily allows for internal header files to be [overruled](http://permalink.gmane.org/gmane.comp.programming.swig/17588) by local ones. So adding a patch copy of octrun.swg in the casadi repository would in principle work. However, since SWIG is GPL, we cannot just include such a file. That's why there is an on-the-fly-patch mechanism.

The patch mechanism relies on CMAKE's `copy` , `copy_directory` and `ADD_CUSTOM_COMMAND` directives. The actual patching is done with an [[swig/swig_lib/octrun_patch.m octave script]. The mechanism is*hoped* to be platform independant.](/casadi/casadi/blob/master/swig/swig_lib/octrun_patch.m octave script]. The mechanism is*hoped* to be platform independant.)


### Obsolete 

The information below is correct afaik, but we didn't use it in the end.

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
