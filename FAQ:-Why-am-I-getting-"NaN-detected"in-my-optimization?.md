## What does it mean?

NaN are typically produced by division-by-zero or functions evaluated outside their domain (e.g. square root of a negative number, arcsin of a number greater than 1, logarithm of a negative number, ...).

## At iteration 0
Typical error message: `Error evaluating Jacobian of equality constraints at user provided starting point.`
The following is a very common case:

Suppose you have decision variables `x`,`y` and a constraint that `[x y]` should lie on the outside of a circle:
`sqrt(xˆ2+yˆ2)>=3`.

This is not innocent. Consider the partial derivative of this constraint with respect to x: `x/sqrt(xˆ2+yˆ2)`.
When a solver, such as IPOPT, requests CasADi to evaluate the constraint Jacobian (`nlp_jac_g`),
this Jacobian will contain a NaN when `x=0,y=0`.
The situation `x=0,y=0` very easily occurs since the default initial guess for decision variables is zero.

The fix is easy: initialize the decision variables in a valid point.

The same problem might occur with such a square root in the objective (`nlp_grad_f`).

See also: [video](https://www.youtube.com/watch?v=7iQKhmx7gQA)

## At subsequent iterations

Sometimes, the initial guess is fine, but NaN warnings pop up during iteration.
This is usually harmless: it means the solver plans to take a step that ends up outside of the validatity domain.
The solver will simply backtrack (linesearch) and take a step that does not step outside.

Remember, during iterations, optimization solvers may not be respecting constraints or bounds. e.g. constraint `sqrt(p)<=2` may still lead to a NaN even when a constraint `p>=1` is present.

This may become a problem if the linesearch backtracking maxes out.
Perhaps a poor initial guess made the solver end up in a very weird spot in search space; try more thoughtful initial guesses.

Maybe a reformulation can help (e.g. get rid of a square root), or some extra constraints.

## Debugging

If you suspect `sqrt(xˆ2+yˆ2)`to be a problem, you could monitor it: replace it by `sqrt(printme(xˆ2+yˆ2,0))` (Matlab) or `(x**2+y**2).printme(0)` (Python) in the symbolic construction of Optimization problem. When the numerical evaluation starts, you will see floating point results prepended with "0". The integer `0` serves as an identifier to distinguish between multiple instances of printme.


The error message typically tells you row and column of the constraint Jacobian.
Rows correspond to constraints (scalarized) and columns to variables (scalarized).
If you were using `Opti`, you m ay use `c_describe`/`g_describe` to find out the line number in your code of where the offending variable and constraint are defined.

