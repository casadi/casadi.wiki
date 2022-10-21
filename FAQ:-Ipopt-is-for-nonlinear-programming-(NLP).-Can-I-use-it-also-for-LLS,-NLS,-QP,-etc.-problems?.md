The NLP formulation is very general, and you can formulate any kind of problem with `nlpsol` that fits into it: 

![image](https://user-images.githubusercontent.com/5903408/197147077-85b2511a-50d8-46ca-af94-f6b1519abff8.png)

Of course a linear least squares problem also fits into this, and you can solve it with CasADi and Ipopt, but unless you have a good reason to do so, you should probably use `A\b` (see [mldivide](https://nl.mathworks.com/help/matlab/ref/mldivide.html) or `numpy.linalg.lstsq`).

For QPs, CasADi has a specific interface: `qpsol`, see [here](https://web.casadi.org/docs/#quadratic-programming). It's then best to use any of the QP solvers available. 

In general, use a solver specific for a problem type for best (and fastest) results. CasADi + Ipopt is nevertheless nice for quick prototyping, sometimes it's faster to implement a problem in `Opti` as an NLP than using the specific solver.


