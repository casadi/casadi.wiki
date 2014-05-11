The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [06831f51c4ef986a4ffb1ab2b80a5ce378f6c66e](https://github.com/casadi/casadi/commit/06831f51c4ef986a4ffb1ab2b80a5ce378f6c66e), changelist 7d1b634, e89d0b5, 0376244, 06831f5. 
 Here's the log file for step 'test modules': 
```
['casadi_core', 'casadi_lapack_interface', 'casadi_sundials_interface', 'casadi_ipopt_interface', 'casadi_qpoases_interface', 'casadi_knitro_interface', 'casadi_cplex_interface', 'casadi_csparse_interface', 'casadi_dsdp_interface', 'casadi_ooqp_interface', 'casadi_worhp_interface', 'casadi_sqic_interface', 'casadi_slicot_interface', 'casadi_nonlinear_programming', 'casadi_convex_programming', 'casadi_integration', 'casadi_optimal_control', 'casadi_control']
{'casadi_snopt_interface': 'libsnopt7.so: cannot open shared object file: No such file or directory'}
Traceback (most recent call last):
  File "<string>", line 1, in <module>
AssertionError

```
