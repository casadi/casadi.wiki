# Changes from version 3.8.0 to 3.9.0

## Symbolic expressions
 * New `which_jump(expr, var, tr)` and `jumps_in(expr, var)` report through which
   variables an expression may be discontinuous
   ([#4443](https://github.com/casadi/casadi/issues/4443)). Jumps arise from
   operations such as `floor`, `ceil`, `sign`, `fmod`, `remainder`, `atan2`,
   comparisons, logical operators and the condition of `if_else`. The arguments
   mirror `which_depends`: the result is per entry of `var` by default, and per
   entry of `expr` with `tr` true. The analysis is conservative: false positives
   are possible, false negatives are not.
   ```python
   x = MX.sym("x"); y = MX.sym("y")
   e = vertcat(floor(x)+y, 3*x, if_else(x>0, y, 2*y))
   which_jump(e, vertcat(x, y))        # [True, False]: e may jump in x, not in y
   which_jump(e, vertcat(x, y), True)  # [True, False, True]: which entries of e may jump
   jumps_in(e, y)                      # False
   ```
 * New `is_continuous(expr, var, order)` tells whether an expression is continuous
   in a variable, together with its derivatives up to `order` (default 0)
   ([#4443](https://github.com/casadi/casadi/issues/4443)). It is conservative
   in the other direction: it may answer false for an expression that is in fact
   continuous, never true for one that is not.
   ```python
   is_continuous(fabs(x), x)      # True
   is_continuous(fabs(x), x, 1)   # False: the derivative sign(x) jumps
   is_continuous(floor(x)*y, y)   # True: the jump is in x, not in y
   ```
 * **breaking**: `is_linear` and `is_quadratic` now return false when the
   expression may jump in the variable
   ([#4443](https://github.com/casadi/casadi/issues/4443)). Before,
   `is_linear(floor(x), x)` returned true, because the derivative of `floor` is
   zero wherever it exists. `which_depends(expr, var, 2)` is unchanged: it still
   only describes the derivative structure.

## Function
 * `Function.which_jump(s_in, s_out, tr)` and `Function.jump_sparsity(oind, iind)`
   are the Function counterparts of `which_jump`, next to the existing
   `which_depends` and `jac_sparsity`.
 * A `Callback` can declare where it may jump by overriding
   `has_jump_sparsity(oind, iind)` and `get_jump_sparsity(oind, iind)`, laid out
   like `has_jac_sparsity`/`get_jac_sparsity`. An all-zero pattern declares the
   block jump-free.
 * **breaking**: a `Callback` or `external` Function that does not declare its
   jump sparsity is assumed to jump in every input. As a consequence,
   `is_linear` now returns false for an expression that calls such a Function,
   even when it supplies a constant Jacobian. Declare the jump sparsity to
   restore the old outcome:
   ```python
   class Linear(Callback):
     ...
     def has_jacobian(self): return True
     def get_jacobian(self, name, inames, onames, opts): ...  # constant Jacobian
     def has_jump_sparsity(self, oind, iind): return True
     def get_jump_sparsity(self, oind, iind): return Sparsity(2, 2)  # jump-free
   ```

## Code generation
 * `CodeGenerator.add(f, opts)` accepts an options dictionary, with entries
   `with_jac_sparsity` and `with_jump_sparsity`. The existing
   `add(f, with_jac_sparsity)` signature remains available.
   ```python
   cg = CodeGenerator("gen")
   cg.add(f, dict(with_jac_sparsity=True, with_jump_sparsity=True))
   ```
 * With `with_jump_sparsity`, the generated code exports the jump sparsity of `f`
   as `jump_<name>_sparsity_out`, like `jac_<name>_sparsity_out` for the Jacobian.
   `external` picks it up, so a loaded Function is not assumed to jump everywhere.

## Solvers / plugins
 * `detect_simple_bounds` no longer treats a constraint that may jump as a simple
   bound ([#4443](https://github.com/casadi/casadi/issues/4443)).
 * Knitro (`detect_linear_constraints`) and Bonmin (`pass_nonlinear_constraints`)
   no longer declare a constraint that may jump as linear to the solver. Bonmin's
   B-OA algorithm reported infeasibility for a constraint like `floor(x)+y<=4`.

## Opti
 * **breaking**: `opti.set_initial` and `opti.set_value` now reject an expression
   that may jump in the symbols, such as `floor(x)`.
