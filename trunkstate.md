The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [1af32b7ab5182b43bed60d37ff0268a796343fc2](https://github.com/casadi/casadi/commit/1af32b7ab5182b43bed60d37ff0268a796343fc2), changelist 03a9b0a, 61d8d6d, 896fe11, 76beea4, 1af32b7. 
 Here's the log file for step 'test modules': 
```
['casadi_core', 'casadi_lapack_interface', 'casadi_sundials_interface', 'casadi_ipopt_interface', 'casadi_qpoases_interface', 'casadi_knitro_interface', 'casadi_cplex_interface', 'casadi_csparse_interface', 'casadi_dsdp_interface', 'casadi_ooqp_interface', 'casadi_worhp_interface', 'casadi_sqic_interface', 'casadi_slicot_interface', 'casadi_nonlinear_programming', 'casadi_convex_programming', 'casadi_integration', 'casadi_optimal_control', 'casadi_control']
{'casadi_snopt_interface': 'libsnopt7.so: cannot open shared object file: No such file or directory'}
Traceback (most recent call last):
  File "<string>", line 1, in <module>
AssertionError

```
