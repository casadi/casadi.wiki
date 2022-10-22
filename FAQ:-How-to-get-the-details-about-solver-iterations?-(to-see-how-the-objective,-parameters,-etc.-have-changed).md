After calling the solver, check `solver.stats`:

```matlab
casadi.nlpsol('solver','ipopt', nlp, opts);
sol = solver(<your arguments here>);
sol.stats.iterations
```

In the case of Ipopt, you will get all the values printed in the table, like `alpha_du`, `alpha_pr`, `obj`, etc.

FAQTODO how to get how the parameters changed.