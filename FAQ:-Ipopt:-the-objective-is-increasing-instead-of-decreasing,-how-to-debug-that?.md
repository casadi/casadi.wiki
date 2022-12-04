1. Check if you specified constraints. It can be that your initial values for the decision variables does not meet the constraints, that's why the solver wants to walk into a region that meets the constraints, even if the value of the objective there is higher.

![image](https://user-images.githubusercontent.com/5903408/205511146-0caa7f40-cbf7-4d95-93ae-29d8459dde1c.png)

2. Use `derivative_test` option of Ipopt:

https://coin-or.github.io/Ipopt/OPTIONS.html#OPT_derivative_test  