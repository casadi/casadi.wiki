The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [8f4411a4c8cc05a756313fb7626332289e6a2080](https://github.com/casadi/casadi/commit/8f4411a4c8cc05a756313fb7626332289e6a2080), changelist 6f089e5, 97d4d47, 8f4411a. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -passoptions="--ignore_memory_light --run_slow"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. control.py
05. misc.py
06. homotopynlp.py
07. qpsolver.py
08. typemaps.py
09. sparsity.py
10. symbolic.py
11. sdp.py
12. implicitfunction.py
13. integration.py
14. simulator.py
15. typemaps_futurediv.py
16. matrix.py
17. ocp.py
18. mx.py
19. nlp.py
20. vectortools.py
21. function.py
22. lpsolver.py
23. ad.py
24. socpsolver.py
25. sx.py
26. mx_jacobian_sparsity.py
Ran 26 tests, 0 fails.
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="--ignore_memory_heavy --run_slow"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. control.py
05. misc.py
06. homotopynlp.py
07. qpsolver.py
08. typemaps.py
09. sparsity.py
10. symbolic.py
11. sdp.py
12. implicitfunction.py
13. integration.py
14. simulator.py
15. typemaps_futurediv.py
16. matrix.py
17. ocp.py
18. mx.py
19. nlp.py
20. vectortools.py
21. function.py
22. lpsolver.py
23. ad.py
24. socpsolver.py
25. sx.py
26. mx_jacobian_sparsity.py
Ran 26 tests, 0 fails.
python internal/test_py.py '../docs/api/examples'
Running test in ../docs/api/examples
01. ssym.py
02. jacSparsity.py
03. generateCode.py
04. SXFunction_constr_py.py
05. symbolicsubstitution.py
06. countNodes.py
07. tolerance.py
08. simulator.py
09. controlsimulator.py
10. monodromy.py
11. idas.py
12. jacobian.py
13. dulmageMendelsohn.py
14. coloring.py
15. stronglyConnectedComponents.py
16. createParent.py
17. matrix_expand.py
18. veccat.py
19. expand.py
20. customfunction.py
21. parallelizer.py
22. limitPrinting.py
23. assertion.py
24. printme.py
25. dotdraw.py
26. callback.py
27. KinsolSolver.py
28. NewtonImplicitSolver.py
29. NLPImplicitSolver.py
30. exacthessian.py
31. ipopt.py
32. LinearSolver.py
Ran 32 tests, 0 fails.
python internal/test_cpp.py '../docs/api/examples' -memcheck
Running test in ../docs/api/examples
01. SXaddition.run
02. customfunction_c.run
03. limitPrinting_c.run
04. range.run
05. all.run
Ran 5 tests, 0 fails.
python internal/test_py.py '../docs/tutorials/python/src' -memcheck
Running test in ../docs/tutorials/python/src
01. withnumpy.py
02. matrix.py
03. mx.py
04. sxfunction.py
05. sx_advanced.py
06. sx.py
07. sundials.py
08. modelica_ms.py
09. structure.py
10. ipopt.py
In ../docs/tutorials/python/src/nlp, ipopt.py failed:
==============================
returncode:  1
[[ 3.5]]
"Option name" [type] = value
> "accept_after_max_steps"          [OT_INTEGER] (not set)
     "Accept a trial point after maximal this number of steps. (see IPOPT documentation)"
> "accept_every_trial_step"          [OT_STRING] (not set)
     "Always accept the first trial step. (see IPOPT documentation)"
> "acceptable_compl_inf_tol"          [OT_REAL] (not set)
     ""Acceptance" threshold for the complementarity conditions. (see IPOPT documentation)"
> "acceptable_constr_viol_tol"          [OT_REAL] (not set)
     ""Acceptance" threshold for the constraint violation. (see IPOPT documentation)"
> "acceptable_dual_inf_tol"          [OT_REAL] (not set)
     ""Acceptance" threshold for the dual infeasibility. (see IPOPT documentation)"
> "acceptable_iter"          [OT_INTEGER] (not set)
     "Number of "acceptable" iterates before triggering termination. (see IPOPT documentation)"
> "acceptable_obj_change_tol"          [OT_REAL] (not set)
     ""Acceptance" stopping criterion based on objective function change. (see IPOPT documentation)"
> "acceptable_tol"          [OT_REAL] (not set)
     ""Acceptable" convergence tolerance (relative). (see IPOPT documentation)"
> "ad_mode"          [OT_STRING] = automatic
     "How to calculate the Jacobians."
     Allowed values:  'forward' 'reverse' 'automatic'
> "adaptive_mu_globalization"          [OT_STRING] (not set)
     "Globalization strategy for the adaptive mu selection mode. (see IPOPT documentation)"
> "adaptive_mu_kkt_norm_type"          [OT_STRING] (not set)
     "Norm used for the KKT error in the adaptive mu globalization strategies. (see IPOPT documentation)"
> "adaptive_mu_kkterror_red_fact"          [OT_REAL] (not set)
     "Sufficient decrease factor for "kkt-error" globalization strategy. (see IPOPT documentation)"
> "adaptive_mu_kkterror_red_iters"          [OT_INTEGER] (not set)
     "Maximum number of iterations requiring sufficient progress. (see IPOPT documentation)"
> "adaptive_mu_monotone_init_factor"          [OT_REAL] (not set)
     "Determines the initial value of the barrier parameter when switching to the monotone mode. (see IPOPT documentation)"
> "adaptive_mu_restore_previous_iterate"          [OT_STRING] (not set)
     "Indicates if the previous iterate should be restored if the monotone mode is entered. (see IPOPT documentation)"
> "adaptive_mu_safeguard_factor"          [OT_REAL] (not set)
     " (see IPOPT documentation)"
> "alpha_for_y"          [OT_STRING] (not set)
     "Method to determine the step size for constraint multipliers. (see IPOPT documentation)"
> "alpha_for_y_tol"          [OT_REAL] (not set)
     "Tolerance for switching to full equality multiplier steps. (see IPOPT documentation)"
> "alpha_min_frac"          [OT_REAL] (not set)
     "Safety factor for the minimal step size (before switching to restoration phase). (see IPOPT documentation)"
> "alpha_red_factor"          [OT_REAL] (not set)
     "Fractional reduction of the trial step size in the backtracking line search. (see IPOPT documentation)"
> "barrier_tol_factor"          [OT_REAL] (not set)
     "Factor for mu in barrier stop test. (see IPOPT documentation)"
> "bound_frac"          [OT_REAL] (not set)
     "Desired minimum relative distance from the initial point to bound. (see IPOPT documentation)"
> "bound_mult_init_method"          [OT_STRING] (not set)
     "Initialization method for bound multipliers (see IPOPT documentation)"
> "bound_mult_init_val"          [OT_REAL] (not set)
     "Initial value for the bound multipliers. (see IPOPT documentation)"
> "bound_mult_reset_threshold"          [OT_REAL] (not set)
     "Threshold for resetting bound multipliers after the restoration phase. (see IPOPT documentation)"
> "bound_push"          [OT_REAL] (not set)
     "Desired minimum absolute distance from the initial point to bound. (see IPOPT documentation)"
> "bound_relax_factor"          [OT_REAL] (not set)
     "Factor for initial relaxation of the bounds. (see IPOPT documentation)"
> "check_derivatives_for_naninf"          [OT_STRING] (not set)
     "Indicates whether it is desired to check for Nan/Inf in derivative matrices (see IPOPT documentation)"
> "chi_cup"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "chi_hat"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "chi_tilde"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "compl_inf_tol"          [OT_REAL] (not set)
     "Desired threshold for the complementarity conditions. (see IPOPT documentation)"
> "con_integer_md"          [OT_DICTIONARY] (not set)
     "Integer metadata (a dictionary with lists of integers) about constraints to be passed to IPOPT"
> "con_numeric_md"          [OT_DICTIONARY] (not set)
     "Numeric metadata (a dictionary with lists of reals) about constraints to be passed to IPOPT"
> "con_string_md"          [OT_DICTIONARY] (not set)
     "String metadata (a dictionary with lists of strings) about constraints to be passed to IPOPT"
> "constr_mult_init_max"          [OT_REAL] (not set)
     "Maximum allowed least-square guess of constraint multipliers. (see IPOPT documentation)"
> "constr_mult_reset_threshold"          [OT_REAL] (not set)
     "Threshold for resetting equality and inequality multipliers after restoration phase. (see IPOPT documentation)"
> "constr_viol_tol"          [OT_REAL] (not set)
     "Desired threshold for the constraint violation. (see IPOPT documentation)"
> "constraint_violation_norm_type"          [OT_STRING] (not set)
     "Norm to be used for the constraint violation in the line search. (see IPOPT documentation)"
> "corrector_compl_avrg_red_fact"          [OT_REAL] (not set)
     "Complementarity tolerance factor for accepting corrector step (unsupported!). (see IPOPT documentation)"
> "corrector_type"          [OT_STRING] (not set)
     "The type of corrector steps that should be taken (unsupported!). (see IPOPT documentation)"
> "delta"          [OT_REAL] (not set)
     "Multiplier for constraint violation in the switching rule. (see IPOPT documentation)"
> "delta_y_max"          [OT_REAL] (not set)
     "a parameter used to check if the fast direction can be used asthe line search direction (for Chen-Goldfarb line search). (see IPOPT documentation)"
> "dependency_detection_with_rhs"          [OT_STRING] (not set)
     "Indicates if the right hand sides of the constraints should be considered during dependency detection (see IPOPT documentation)"
> "dependency_detector"          [OT_STRING] (not set)
     "Indicates which linear solver should be used to detect linearly dependent equality constraints. (see IPOPT documentation)"
> "derivative_generator"          [OT_DERIVATIVEGENERATOR] (not set)
     "Function that returns a derivative function given a number of forward and reverse directional derivative, overrides internal routines. Check documentation of DerivativeGenerator."
> "derivative_test"          [OT_STRING] (not set)
     "Enable derivative checker (see IPOPT documentation)"
> "derivative_test_first_index"          [OT_INTEGER] (not set)
     "Index of first quantity to be checked by derivative checker (see IPOPT documentation)"
> "derivative_test_perturbation"          [OT_REAL] (not set)
     "Size of the finite difference perturbation in derivative test. (see IPOPT documentation)"
> "derivative_test_print_all"          [OT_STRING] (not set)
     "Indicates whether information for all estimated derivatives should be printed. (see IPOPT documentation)"
> "derivative_test_tol"          [OT_REAL] (not set)
     "Threshold for indicating wrong derivative. (see IPOPT documentation)"
> "diverging_iterates_tol"          [OT_REAL] (not set)
     "Threshold for maximal value of primal iterates. (see IPOPT documentation)"
> "dual_inf_tol"          [OT_REAL] (not set)
     "Desired threshold for the dual infeasibility. (see IPOPT documentation)"
> "epsilon_c"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "eta_min"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "eta_penalty"          [OT_REAL] (not set)
     "Relaxation factor in the Armijo condition for the penalty function. (see IPOPT documentation)"
> "eta_phi"          [OT_REAL] (not set)
     "Relaxation factor in the Armijo condition. (see IPOPT documentation)"
> "evaluate_orig_obj_at_resto_trial"          [OT_STRING] (not set)
     "Determines if the original objective function should be evaluated at restoration phase trial points. (see IPOPT documentation)"
> "expand"          [OT_BOOLEAN] = 0
     "Expand the NLP function in terms of scalar operations, i.e. MX->SX"
> "expect_infeasible_problem"          [OT_STRING] (not set)
     "Enable heuristics to quickly detect an infeasible problem. (see IPOPT documentation)"
> "expect_infeasible_problem_ctol"          [OT_REAL] (not set)
     "Threshold for disabling "expect_infeasible_problem" option. (see IPOPT documentation)"
> "expect_infeasible_problem_ytol"          [OT_REAL] (not set)
     "Multiplier threshold for activating "expect_infeasible_problem" option. (see IPOPT documentation)"
> "fast_des_fact"          [OT_REAL] (not set)
     "a parameter used to check if the fast direction can be used asthe line search direction (for Chen-Goldfarb line search). (see IPOPT documentation)"
> "fast_step_computation"          [OT_STRING] (not set)
     "Indicates if the linear system should be solved quickly. (see IPOPT documentation)"
> "file_print_level"          [OT_INTEGER] (not set)
     "Verbosity level for output file. (see IPOPT documentation)"
> "filter_margin_fact"          [OT_REAL] (not set)
     "Factor determining width of margin for obj-constr-filter adaptive globalization strategy. (see IPOPT documentation)"
> "filter_max_margin"          [OT_REAL] (not set)
     "Maximum width of margin in obj-constr-filter adaptive globalization strategy. (see IPOPT documentation)"
> "filter_reset_trigger"          [OT_INTEGER] (not set)
     "Number of iterations that trigger the filter reset. (see IPOPT documentation)"
> "findiff_perturbation"          [OT_REAL] (not set)
     "Size of the finite difference perturbation for derivative approximation. (see IPOPT documentation)"
> "first_hessian_perturbation"          [OT_REAL] (not set)
     "Size of first x-s perturbation tried. (see IPOPT documentation)"
> "fixed_mu_oracle"          [OT_STRING] (not set)
     "Oracle for the barrier parameter when switching to fixed mode. (see IPOPT documentation)"
> "fixed_variable_treatment"          [OT_STRING] (not set)
     "Determines how fixed variables should be handled. (see IPOPT documentation)"
> "gamma_hat"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "gamma_phi"          [OT_REAL] (not set)
     "Relaxation factor in the filter margin for the barrier function. (see IPOPT documentation)"
> "gamma_theta"          [OT_REAL] (not set)
     "Relaxation factor in the filter margin for the constraint violation. (see IPOPT documentation)"
> "gamma_tilde"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "gather_stats"          [OT_BOOLEAN] = 0
     "Flag to indicate whether statistics must be gathered"
> "grad_f"          [OT_FUNCTION] (not set)
     "Function for calculating the gradient of the objective (column, autogenerated by default)"
> "grad_lag"          [OT_FUNCTION] (not set)
     "Function for calculating the gradient of the Lagrangian (autogenerated by default)"
> "hess_lag"          [OT_FUNCTION] (not set)
     "Function for calculating the Hessian of the Lagrangian (autogenerated by default)"
> "hessian_approximation"          [OT_STRING] (not set)
     "Indicates what Hessian information is to be used. (see IPOPT documentation)"
> "hessian_approximation_space"          [OT_STRING] (not set)
     "Indicates in which subspace the Hessian information is to be approximated. (see IPOPT documentation)"
> "hessian_constant"          [OT_STRING] (not set)
     "Indicates whether the problem is a quadratic problem (see IPOPT documentation)"
> "honor_original_bounds"          [OT_STRING] (not set)
     "Indicates whether final points should be projected into original bounds. (see IPOPT documentation)"
> "ignore_check_vec"          [OT_BOOLEAN] = 0
     "If set to true, the input shape of F will not be checked."
> "inf_pr_output"          [OT_STRING] (not set)
     "Determines what value is printed in the "inf_pr" output column. (see IPOPT documentation)"
> "inputs_check"          [OT_BOOLEAN] = 1
     "Throw exceptions when the numerical values of the inputs don't make sense"
> "iteration_callback"          [OT_CALLBACK] (not set)
     "A function that will be called at each iteration with the solver as input. Check documentation of Callback."
> "iteration_callback_ignore_errors"          [OT_BOOLEAN] = 0
     "If set to true, errors thrown by iteration_callback will be ignored."
> "iteration_callback_step"          [OT_INTEGER] = 1
     "Only call the callback function every few iterations."
> "jac_c_constant"          [OT_STRING] (not set)
     "Indicates whether all equality constraints are linear (see IPOPT documentation)"
> "jac_d_constant"          [OT_STRING] (not set)
     "Indicates whether all inequality constraints are linear (see IPOPT documentation)"
> "jac_f"          [OT_FUNCTION] (not set)
     "Function for calculating the jacobian of the objective (sparse row, autogenerated by default)"
> "jac_g"          [OT_FUNCTION] (not set)
     "Function for calculating the Jacobian of the constraints (autogenerated by default)"
> "jacobian_approximation"          [OT_STRING] (not set)
     "Specifies technique to compute constraint Jacobian (see IPOPT documentation)"
> "jacobian_regularization_exponent"          [OT_REAL] (not set)
     "Exponent for mu in the regularization for rank-deficient constraint Jacobians. (see IPOPT documentation)"
> "jacobian_regularization_value"          [OT_REAL] (not set)
     "Size of the regularization for rank-deficient constraint Jacobians. (see IPOPT documentation)"
> "kappa_d"          [OT_REAL] (not set)
     "Weight for linear damping term (to handle one-sided bounds). (see IPOPT documentation)"
> "kappa_sigma"          [OT_REAL] (not set)
     "Factor limiting the deviation of dual variables from primal estimates. (see IPOPT documentation)"
> "kappa_soc"          [OT_REAL] (not set)
     "Factor in the sufficient reduction rule for second order correction. (see IPOPT documentation)"
> "kappa_x_dis"          [OT_REAL] (not set)
     "a parameter used to check if the fast direction can be used asthe line search direction (for Chen-Goldfarb line search). (see IPOPT documentation)"
> "kappa_y_dis"          [OT_REAL] (not set)
     "a parameter used to check if the fast direction can be used asthe line search direction (for Chen-Goldfarb line search). (see IPOPT documentation)"
> "least_square_init_duals"          [OT_STRING] (not set)
     "Least square initialization of all dual variables (see IPOPT documentation)"
> "least_square_init_primal"          [OT_STRING] (not set)
     "Least square initialization of the primal variables (see IPOPT documentation)"
> "limited_memory_aug_solver"          [OT_STRING] (not set)
     "Strategy for solving the augmented system for low-rank Hessian. (see IPOPT documentation)"
> "limited_memory_init_val"          [OT_REAL] (not set)
     "Value for B0 in low-rank update. (see IPOPT documentation)"
> "limited_memory_init_val_max"          [OT_REAL] (not set)
     "Upper bound on value for B0 in low-rank update. (see IPOPT documentation)"
> "limited_memory_init_val_min"          [OT_REAL] (not set)
     "Lower bound on value for B0 in low-rank update. (see IPOPT documentation)"
> "limited_memory_initialization"          [OT_STRING] (not set)
     "Initialization strategy for the limited memory quasi-Newton approximation. (see IPOPT documentation)"
> "limited_memory_max_history"          [OT_INTEGER] (not set)
     "Maximum size of the history for the limited quasi-Newton Hessian approximation. (see IPOPT documentation)"
> "limited_memory_max_skipping"          [OT_INTEGER] (not set)
     "Threshold for successive iterations where update is skipped. (see IPOPT documentation)"
> "limited_memory_special_for_resto"          [OT_STRING] (not set)
     "Determines if the quasi-Newton updates should be special during the restoration phase. (see IPOPT documentation)"
> "limited_memory_update_type"          [OT_STRING] (not set)
     "Quasi-Newton update formula for the limited memory approximation. (see IPOPT documentation)"
> "line_search_method"          [OT_STRING] (not set)
     "Globalization method used in backtracking line search (see IPOPT documentation)"
> "linear_scaling_on_demand"          [OT_STRING] (not set)
     "Flag indicating that linear scaling is only done if it seems required. (see IPOPT documentation)"
> "linear_solver"          [OT_STRING] = ma57
     "Linear solver used for step computations. (see IPOPT documentation)"
> "linear_system_scaling"          [OT_STRING] (not set)
     "Method for scaling the linear system. (see IPOPT documentation)"
> "ma27_ignore_singularity"          [OT_STRING] (not set)
     "Enables MA27's ability to solve a linear system even if the matrix is singular. (see IPOPT documentation)"
> "ma27_la_init_factor"          [OT_REAL] (not set)
     "Real workspace memory for MA27. (see IPOPT documentation)"
> "ma27_liw_init_factor"          [OT_REAL] (not set)
     "Integer workspace memory for MA27. (see IPOPT documentation)"
> "ma27_meminc_factor"          [OT_REAL] (not set)
     "Increment factor for workspace size for MA27. (see IPOPT documentation)"
> "ma27_pivtol"          [OT_REAL] (not set)
     "Pivot tolerance for the linear solver MA27. (see IPOPT documentation)"
> "ma27_pivtolmax"          [OT_REAL] (not set)
     "Maximum pivot tolerance for the linear solver MA27. (see IPOPT documentation)"
> "ma27_skip_inertia_check"          [OT_STRING] (not set)
     "Always pretend inertia is correct. (see IPOPT documentation)"
> "ma28_pivtol"          [OT_REAL] (not set)
     "Pivot tolerance for linear solver MA28. (see IPOPT documentation)"
> "ma57_automatic_scaling"          [OT_STRING] (not set)
     "Controls MA57 automatic scaling (see IPOPT documentation)"
> "ma57_block_size"          [OT_INTEGER] (not set)
     "Controls block size used by Level 3 BLAS in MA57BD (see IPOPT documentation)"
> "ma57_node_amalgamation"          [OT_INTEGER] (not set)
     "Node amalgamation parameter (see IPOPT documentation)"
> "ma57_pivot_order"          [OT_INTEGER] (not set)
     "Controls pivot order in MA57 (see IPOPT documentation)"
> "ma57_pivtol"          [OT_REAL] (not set)
     "Pivot tolerance for the linear solver MA57. (see IPOPT documentation)"
> "ma57_pivtolmax"          [OT_REAL] (not set)
     "Maximum pivot tolerance for the linear solver MA57. (see IPOPT documentation)"
> "ma57_pre_alloc"          [OT_REAL] (not set)
     "Safety factor for work space memory allocation for the linear solver MA57. (see IPOPT documentation)"
> "ma57_small_pivot_flag"          [OT_INTEGER] (not set)
     "If set to 1, then when small entries defined by CNTL(2) are detected they are removed and the corresponding pivots placed at the end of the factorization.  This can be particularly efficient if the matrix is highly rank deficient. (see IPOPT documentation)"
> "ma77_buffer_lpage"          [OT_INTEGER] (not set)
     "Number of scalars per MA77 buffer page (see IPOPT documentation)"
> "ma77_buffer_npage"          [OT_INTEGER] (not set)
     "Number of pages that make up MA77 buffer (see IPOPT documentation)"
> "ma77_file_size"          [OT_INTEGER] (not set)
     "Target size of each temporary file for MA77, scalars per type (see IPOPT documentation)"
> "ma77_maxstore"          [OT_INTEGER] (not set)
     "Maximum storage size for MA77 in-core mode (see IPOPT documentation)"
> "ma77_nemin"          [OT_INTEGER] (not set)
     "Node Amalgamation parameter (see IPOPT documentation)"
> "ma77_order"          [OT_STRING] (not set)
     "Controls type of ordering used by HSL_MA77 (see IPOPT documentation)"
> "ma77_print_level"          [OT_INTEGER] (not set)
     "Debug printing level for the linear solver MA77 (see IPOPT documentation)"
> "ma77_small"          [OT_REAL] (not set)
     "Zero Pivot Threshold (see IPOPT documentation)"
> "ma77_static"          [OT_REAL] (not set)
     "Static Pivoting Threshold (see IPOPT documentation)"
> "ma77_u"          [OT_REAL] (not set)
     "Pivoting Threshold (see IPOPT documentation)"
> "ma77_umax"          [OT_REAL] (not set)
     "Maximum Pivoting Threshold (see IPOPT documentation)"
> "ma86_nemin"          [OT_INTEGER] (not set)
     "Node Amalgamation parameter (see IPOPT documentation)"
> "ma86_order"          [OT_STRING] (not set)
     "Controls type of ordering used by HSL_MA86 (see IPOPT documentation)"
> "ma86_print_level"          [OT_INTEGER] (not set)
     "Debug printing level for the linear solver MA86 (see IPOPT documentation)"
> "ma86_scaling"          [OT_STRING] (not set)
     "Controls scaling of matrix (see IPOPT documentation)"
> "ma86_small"          [OT_REAL] (not set)
     "Zero Pivot Threshold (see IPOPT documentation)"
> "ma86_static"          [OT_REAL] (not set)
     "Static Pivoting Threshold (see IPOPT documentation)"
> "ma86_u"          [OT_REAL] (not set)
     "Pivoting Threshold (see IPOPT documentation)"
> "ma86_umax"          [OT_REAL] (not set)
     "Maximum Pivoting Threshold (see IPOPT documentation)"
> "ma97_nemin"          [OT_INTEGER] (not set)
     "Node Amalgamation parameter (see IPOPT documentation)"
> "ma97_order"          [OT_STRING] (not set)
     "Controls type of ordering used by HSL_MA97 (see IPOPT documentation)"
> "ma97_print_level"          [OT_INTEGER] (not set)
     "Debug printing level for the linear solver MA97 (see IPOPT documentation)"
> "ma97_scaling"          [OT_STRING] (not set)
     "Specifies strategy for scaling in HSL_MA97 linear solver (see IPOPT documentation)"
> "ma97_scaling1"          [OT_STRING] (not set)
     "First scaling. (see IPOPT documentation)"
> "ma97_scaling2"          [OT_STRING] (not set)
     "Second scaling. (see IPOPT documentation)"
> "ma97_scaling3"          [OT_STRING] (not set)
     "Third scaling. (see IPOPT documentation)"
> "ma97_small"          [OT_REAL] (not set)
     "Zero Pivot Threshold (see IPOPT documentation)"
> "ma97_solve_blas3"          [OT_STRING] (not set)
     "Controls if blas2 or blas3 routines are used for solve (see IPOPT documentation)"
> "ma97_switch1"          [OT_STRING] (not set)
     "First switch, determine when ma97_scaling1 is enabled. (see IPOPT documentation)"
> "ma97_switch2"          [OT_STRING] (not set)
     "Second switch, determine when ma97_scaling2 is enabled. (see IPOPT documentation)"
> "ma97_switch3"          [OT_STRING] (not set)
     "Third switch, determine when ma97_scaling3 is enabled. (see IPOPT documentation)"
> "ma97_u"          [OT_REAL] (not set)
     "Pivoting Threshold (see IPOPT documentation)"
> "ma97_umax"          [OT_REAL] (not set)
     "Maximum Pivoting Threshold (see IPOPT documentation)"
> "magic_steps"          [OT_STRING] (not set)
     "Enables magic steps. (see IPOPT documentation)"
> "max_cpu_time"          [OT_REAL] (not set)
     "Maximum number of CPU seconds. (see IPOPT documentation)"
> "max_filter_resets"          [OT_INTEGER] (not set)
     "Maximal allowed number of filter resets (see IPOPT documentation)"
> "max_hessian_perturbation"          [OT_REAL] (not set)
     "Maximum value of regularization parameter for handling negative curvature. (see IPOPT documentation)"
> "max_iter"          [OT_INTEGER] (not set)
     "Maximum number of iterations. (see IPOPT documentation)"
> "max_refinement_steps"          [OT_INTEGER] (not set)
     "Maximum number of iterative refinement steps per linear system solve. (see IPOPT documentation)"
> "max_resto_iter"          [OT_INTEGER] (not set)
     "Maximum number of successive iterations in restoration phase. (see IPOPT documentation)"
> "max_soc"          [OT_INTEGER] (not set)
     "Maximum number of second order correction trial steps at each iteration. (see IPOPT documentation)"
> "max_soft_resto_iters"          [OT_INTEGER] (not set)
     "Maximum number of iterations performed successively in soft restoration phase. (see IPOPT documentation)"
> "mehrotra_algorithm"          [OT_STRING] (not set)
     "Indicates if we want to do Mehrotra's algorithm. (see IPOPT documentation)"
> "min_alpha_primal"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "min_hessian_perturbation"          [OT_REAL] (not set)
     "Smallest perturbation of the Hessian block. (see IPOPT documentation)"
> "min_refinement_steps"          [OT_INTEGER] (not set)
     "Minimum number of iterative refinement steps per linear system solve. (see IPOPT documentation)"
> "monitor"          [OT_STRINGVECTOR] (not set)
     "Monitors to be activated"
     Allowed values:  'inputs' 'outputs' 'eval_f' 'eval_g' 'eval_jac_g' 'eval_grad_f' 'eval_h'
> "mu_allow_fast_monotone_decrease"          [OT_STRING] (not set)
     "Allow skipping of barrier problem if barrier test is already met. (see IPOPT documentation)"
> "mu_init"          [OT_REAL] (not set)
     "Initial value for the barrier parameter. (see IPOPT documentation)"
> "mu_linear_decrease_factor"          [OT_REAL] (not set)
     "Determines linear decrease rate of barrier parameter. (see IPOPT documentation)"
> "mu_max"          [OT_REAL] (not set)
     "Maximum value for barrier parameter. (see IPOPT documentation)"
> "mu_max_fact"          [OT_REAL] (not set)
     "Factor for initialization of maximum value for barrier parameter. (see IPOPT documentation)"
> "mu_min"          [OT_REAL] (not set)
     "Minimum value for barrier parameter. (see IPOPT documentation)"
> "mu_oracle"          [OT_STRING] (not set)
     "Oracle for a new barrier parameter in the adaptive strategy. (see IPOPT documentation)"
> "mu_strategy"          [OT_STRING] (not set)
     "Update strategy for barrier parameter. (see IPOPT documentation)"
> "mu_superlinear_decrease_power"          [OT_REAL] (not set)
     "Determines superlinear decrease rate of barrier parameter. (see IPOPT documentation)"
> "mu_target"          [OT_REAL] (not set)
     "Desired value of complementarity. (see IPOPT documentation)"
> "mult_diverg_feasibility_tol"          [OT_REAL] (not set)
     "tolerance for deciding if the multipliers are diverging (see IPOPT documentation)"
> "mult_diverg_y_tol"          [OT_REAL] (not set)
     "tolerance for deciding if the multipliers are diverging (see IPOPT documentation)"
> "mumps_dep_tol"          [OT_REAL] (not set)
     "Pivot threshold for detection of linearly dependent constraints in MUMPS. (see IPOPT documentation)"
> "mumps_mem_percent"          [OT_INTEGER] (not set)
     "Percentage increase in the estimated working space for MUMPS. (see IPOPT documentation)"
> "mumps_permuting_scaling"          [OT_INTEGER] (not set)
     "Controls permuting and scaling in MUMPS (see IPOPT documentation)"
> "mumps_pivot_order"          [OT_INTEGER] (not set)
     "Controls pivot order in MUMPS (see IPOPT documentation)"
> "mumps_pivtol"          [OT_REAL] (not set)
     "Pivot tolerance for the linear solver MUMPS. (see IPOPT documentation)"
> "mumps_pivtolmax"          [OT_REAL] (not set)
     "Maximum pivot tolerance for the linear solver MUMPS. (see IPOPT documentation)"
> "mumps_scaling"          [OT_INTEGER] (not set)
     "Controls scaling in MUMPS (see IPOPT documentation)"
> "name"          [OT_STRING] = unnamed NLP solver
> "neg_curv_test_tol"          [OT_REAL] (not set)
     "Tolerance for heuristic to ignore wrong inertia. (see IPOPT documentation)"
> "never_use_fact_cgpen_direction"          [OT_STRING] (not set)
     "Toggle to switch off the fast Chen-Goldfarb direction (see IPOPT documentation)"
> "never_use_piecewise_penalty_ls"          [OT_STRING] (not set)
     "Toggle to switch off the piecewise penalty method (see IPOPT documentation)"
> "nlp_lower_bound_inf"          [OT_REAL] (not set)
     "any bound less or equal this value will be considered -inf (i.e. not lower bounded). (see IPOPT documentation)"
> "nlp_scaling_constr_target_gradient"          [OT_REAL] (not set)
     "Target value for constraint function gradient size. (see IPOPT documentation)"
> "nlp_scaling_max_gradient"          [OT_REAL] (not set)
     "Maximum gradient after NLP scaling. (see IPOPT documentation)"
> "nlp_scaling_method"          [OT_STRING] (not set)
     "Select the technique used for scaling the NLP. (see IPOPT documentation)"
> "nlp_scaling_min_value"          [OT_REAL] (not set)
     "Minimum value of gradient-based scaling values. (see IPOPT documentation)"
> "nlp_scaling_obj_target_gradient"          [OT_REAL] (not set)
     "Target value for objective function gradient size. (see IPOPT documentation)"
> "nlp_upper_bound_inf"          [OT_REAL] (not set)
     "any bound greater or this value will be considered +inf (i.e. not upper bounded). (see IPOPT documentation)"
> "nu_inc"          [OT_REAL] (not set)
     "Increment of the penalty parameter. (see IPOPT documentation)"
> "nu_init"          [OT_REAL] (not set)
     "Initial value of the penalty parameter. (see IPOPT documentation)"
> "num_linear_variables"          [OT_INTEGER] (not set)
     "Number of linear variables (see IPOPT documentation)"
> "obj_max_inc"          [OT_REAL] (not set)
     "Determines the upper bound on the acceptable increase of barrier objective function. (see IPOPT documentation)"
> "obj_scaling_factor"          [OT_REAL] (not set)
     "Scaling factor for the objective function. (see IPOPT documentation)"
> "option_file_name"          [OT_STRING] (not set)
     "File name of options file. (see IPOPT documentation)"
> "output_file"          [OT_STRING] (not set)
     "File name of desired output file (leave unset for no file output). (see IPOPT documentation)"
> "pardiso_iter_coarse_size"          [OT_INTEGER] (not set)
     "Maximum Size of Coarse Grid Matrix (see IPOPT documentation)"
> "pardiso_iter_dropping_factor"          [OT_REAL] (not set)
     "dropping value for incomplete factor (see IPOPT documentation)"
> "pardiso_iter_dropping_schur"          [OT_REAL] (not set)
     "dropping value for sparsify schur complement factor (see IPOPT documentation)"
> "pardiso_iter_inverse_norm_factor"          [OT_REAL] (not set)
     " (see IPOPT documentation)"
> "pardiso_iter_max_levels"          [OT_INTEGER] (not set)
     "Maximum Size of Grid Levels (see IPOPT documentation)"
> "pardiso_iter_max_row_fill"          [OT_INTEGER] (not set)
     "max fill for each row (see IPOPT documentation)"
> "pardiso_iter_relative_tol"          [OT_REAL] (not set)
     "Relative Residual Convergence (see IPOPT documentation)"
> "pardiso_iterative"          [OT_STRING] (not set)
     "Switch on iterative solver in Pardiso library (see IPOPT documentation)"
> "pardiso_matching_strategy"          [OT_STRING] (not set)
     "Matching strategy to be used by Pardiso (see IPOPT documentation)"
> "pardiso_max_droptol_corrections"          [OT_INTEGER] (not set)
     "Maximal number of decreases of drop tolerance during one solve. (see IPOPT documentation)"
> "pardiso_max_iter"          [OT_INTEGER] (not set)
     "Maximum number of Krylov-Subspace Iteration (see IPOPT documentation)"
> "pardiso_msglvl"          [OT_INTEGER] (not set)
     "Pardiso message level (see IPOPT documentation)"
> "pardiso_out_of_core_power"          [OT_INTEGER] (not set)
     "Enables out-of-core variant of Pardiso (see IPOPT documentation)"
> "pardiso_redo_symbolic_fact_only_if_inertia_wrong"          [OT_STRING] (not set)
     "Toggle for handling case when elements were perturbed by Pardiso. (see IPOPT documentation)"
> "pardiso_repeated_perturbation_means_singular"          [OT_STRING] (not set)
     "Interpretation of perturbed elements. (see IPOPT documentation)"
> "pardiso_skip_inertia_check"          [OT_STRING] (not set)
     "Always pretend inertia is correct. (see IPOPT documentation)"
> "pass_nonlinear_variables"          [OT_BOOLEAN] = 0
> "pen_des_fact"          [OT_REAL] (not set)
     "a parameter used in penalty parameter computation (for Chen-Goldfarb line search). (see IPOPT documentation)"
> "pen_init_fac"          [OT_REAL] (not set)
     "a parameter used to choose initial penalty parameterswhen the regularized Newton method is used. (see IPOPT documentation)"
> "pen_theta_max_fact"          [OT_REAL] (not set)
     "Determines upper bound for constraint violation in the filter. (see IPOPT documentation)"
> "penalty_init_max"          [OT_REAL] (not set)
     "Maximal value for the intial penalty parameter (for Chen-Goldfarb line search). (see IPOPT documentation)"
> "penalty_init_min"          [OT_REAL] (not set)
     "Minimal value for the intial penalty parameter for line search(for Chen-Goldfarb line search). (see IPOPT documentation)"
> "penalty_max"          [OT_REAL] (not set)
     "Maximal value for the penalty parameter (for Chen-Goldfarb line search). (see IPOPT documentation)"
> "penalty_update_compl_tol"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "penalty_update_infeasibility_tol"          [OT_REAL] (not set)
     "Threshold for infeasibility in penalty parameter update test. (see IPOPT documentation)"
> "perturb_always_cd"          [OT_STRING] (not set)
     "Active permanent perturbation of constraint linearization. (see IPOPT documentation)"
> "perturb_dec_fact"          [OT_REAL] (not set)
     "Decrease factor for x-s perturbation. (see IPOPT documentation)"
> "perturb_inc_fact"          [OT_REAL] (not set)
     "Increase factor for x-s perturbation. (see IPOPT documentation)"
> "perturb_inc_fact_first"          [OT_REAL] (not set)
     "Increase factor for x-s perturbation for very first perturbation. (see IPOPT documentation)"
> "piecewisepenalty_gamma_infeasi"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "piecewisepenalty_gamma_obj"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "point_perturbation_radius"          [OT_REAL] (not set)
     "Maximal perturbation of an evaluation point. (see IPOPT documentation)"
> "print_frequency_iter"          [OT_INTEGER] (not set)
     "Determines at which iteration frequency the summarizing iteration output line should be printed. (see IPOPT documentation)"
> "print_frequency_time"          [OT_REAL] (not set)
     "Determines at which time frequency the summarizing iteration output line should be printed. (see IPOPT documentation)"
> "print_info_string"          [OT_STRING] (not set)
     "Enables printing of additional info string at end of iteration output. (see IPOPT documentation)"
> "print_level"          [OT_INTEGER] (not set)
     "Output verbosity level. (see IPOPT documentation)"
> "print_options_documentation"          [OT_STRING] (not set)
     "Switch to print all algorithmic options. (see IPOPT documentation)"
> "print_options_latex_mode"          [OT_STRING] (not set)
     "Undocumented (see IPOPT documentation)"
> "print_time"          [OT_BOOLEAN] = 1
     "print information about execution time"
> "print_timing_statistics"          [OT_STRING] (not set)
     "Switch to print timing statistics. (see IPOPT documentation)"
> "print_user_options"          [OT_STRING] (not set)
     "Print all options set by the user. (see IPOPT documentation)"
> "quality_function_balancing_term"          [OT_STRING] (not set)
     "The balancing term included in the quality function for centrality. (see IPOPT documentation)"
> "quality_function_centrality"          [OT_STRING] (not set)
     "The penalty term for centrality that is included in quality function. (see IPOPT documentation)"
> "quality_function_max_section_steps"          [OT_INTEGER] (not set)
     "Maximum number of search steps during direct search procedure determining the optimal centering parameter. (see IPOPT documentation)"
> "quality_function_norm_type"          [OT_STRING] (not set)
     "Norm used for components of the quality function. (see IPOPT documentation)"
> "quality_function_section_qf_tol"          [OT_REAL] (not set)
     "Tolerance for the golden section search procedure determining the optimal centering parameter (in the function value space). (see IPOPT documentation)"
> "quality_function_section_sigma_tol"          [OT_REAL] (not set)
     "Tolerance for the section search procedure determining the optimal centering parameter (in sigma space). (see IPOPT documentation)"
> "recalc_y"          [OT_STRING] (not set)
     "Tells the algorithm to recalculate the equality and inequality multipliers as least square estimates. (see IPOPT documentation)"
> "recalc_y_feas_tol"          [OT_REAL] (not set)
     "Feasibility threshold for recomputation of multipliers. (see IPOPT documentation)"
> "regularity_check"          [OT_BOOLEAN] = 1
     "Throw exceptions when NaN or Inf appears during evaluation"
> "replace_bounds"          [OT_STRING] (not set)
     "Indicates if all variable bounds should be replaced by inequality constraints (see IPOPT documentation)"
> "required_infeasibility_reduction"          [OT_REAL] (not set)
     "Required reduction of infeasibility before leaving restoration phase. (see IPOPT documentation)"
> "residual_improvement_factor"          [OT_REAL] (not set)
     "Minimal required reduction of residual test ratio in iterative refinement. (see IPOPT documentation)"
> "residual_ratio_max"          [OT_REAL] (not set)
     "Iterative refinement tolerance (see IPOPT documentation)"
> "residual_ratio_singular"          [OT_REAL] (not set)
     "Threshold for declaring linear system singular after failed iterative refinement. (see IPOPT documentation)"
> "resto_failure_feasibility_threshold"          [OT_REAL] (not set)
     "Threshold for primal infeasibility to declare failure of restoration phase. (see IPOPT documentation)"
> "resto_penalty_parameter"          [OT_REAL] (not set)
     "Penalty parameter in the restoration phase objective function. (see IPOPT documentation)"
> "resto_proximity_weight"          [OT_REAL] (not set)
     "Weighting factor for the proximity term in restoration phase objective. (see IPOPT documentation)"
> "rho"          [OT_REAL] (not set)
     "Value in penalty parameter update formula. (see IPOPT documentation)"
> "s_max"          [OT_REAL] (not set)
     "Scaling threshold for the NLP error. (see IPOPT documentation)"
> "s_phi"          [OT_REAL] (not set)
     "Exponent for linear barrier function model in the switching rule. (see IPOPT documentation)"
> "s_theta"          [OT_REAL] (not set)
     "Exponent for current constraint violation in the switching rule. (see IPOPT documentation)"
> "sb"          [OT_STRING] (not set)
     " (see IPOPT documentation)"
> "sigma_max"          [OT_REAL] (not set)
     "Maximum value of the centering parameter. (see IPOPT documentation)"
> "sigma_min"          [OT_REAL] (not set)
     "Minimum value of the centering parameter. (see IPOPT documentation)"
> "skip_corr_if_neg_curv"          [OT_STRING] (not set)
     "Skip the corrector step in negative curvature iteration (unsupported!). (see IPOPT documentation)"
> "skip_corr_in_monotone_mode"          [OT_STRING] (not set)
     "Skip the corrector step during monotone barrier parameter mode (unsupported!). (see IPOPT documentation)"
> "skip_finalize_solution_call"          [OT_STRING] (not set)
     "Indicates if call to NLP::FinalizeSolution after optimization should be suppressed (see IPOPT documentation)"
> "slack_bound_frac"          [OT_REAL] (not set)
     "Desired minimum relative distance from the initial slack to bound. (see IPOPT documentation)"
> "slack_bound_push"          [OT_REAL] (not set)
     "Desired minimum absolute distance from the initial slack to bound. (see IPOPT documentation)"
> "slack_move"          [OT_REAL] (not set)
     "Correction size for very small slacks. (see IPOPT documentation)"
> "soft_resto_pderror_reduction_factor"          [OT_REAL] (not set)
     "Required reduction in primal-dual error in the soft restoration phase. (see IPOPT documentation)"
> "start_with_resto"          [OT_STRING] (not set)
     "Tells algorithm to switch to restoration phase in first iteration. (see IPOPT documentation)"
> "suppress_all_output"          [OT_STRING] (not set)
     "Undocumented (see IPOPT documentation)"
> "tau_min"          [OT_REAL] (not set)
     "Lower bound on fraction-to-the-boundary parameter tau. (see IPOPT documentation)"
> "theta_max_fact"          [OT_REAL] (not set)
     "Determines upper bound for constraint violation in the filter. (see IPOPT documentation)"
> "theta_min"          [OT_REAL] (not set)
     "LIFENG WRITES THIS. (see IPOPT documentation)"
> "theta_min_fact"          [OT_REAL] (not set)
     "Determines constraint violation threshold in the switching rule. (see IPOPT documentation)"
> "tiny_step_tol"          [OT_REAL] (not set)
     "Tolerance for detecting numerically insignificant steps. (see IPOPT documentation)"
> "tiny_step_y_tol"          [OT_REAL] (not set)
     "Tolerance for quitting because of numerically insignificant steps. (see IPOPT documentation)"
> "tol"          [OT_REAL] (not set)
     "Desired convergence tolerance (relative). (see IPOPT documentation)"
> "user_data"          [OT_VOIDPTR] (not set)
     "A user-defined field that can be used to identify the function or pass additional information"
> "var_integer_md"          [OT_DICTIONARY] (not set)
     "Integer metadata (a dictionary with lists of integers) about variables to be passed to IPOPT"
> "var_numeric_md"          [OT_DICTIONARY] (not set)
     "Numeric metadata (a dictionary with lists of reals) about variables to be passed to IPOPT"
> "var_string_md"          [OT_DICTIONARY] (not set)
     "String metadata (a dictionary with lists of strings) about variables to be passed to IPOPT"
> "vartheta"          [OT_REAL] (not set)
     "a parameter used to check if the fast direction can be used asthe line search direction (for Chen-Goldfarb line search). (see IPOPT documentation)"
> "verbose"          [OT_BOOLEAN] = 0
     "Verbose evaluation -- for debugging"
> "warm_start_bound_frac"          [OT_REAL] (not set)
     "same as bound_frac for the regular initializer. (see IPOPT documentation)"
> "warm_start_bound_push"          [OT_REAL] (not set)
     "same as bound_push for the regular initializer. (see IPOPT documentation)"
> "warm_start_entire_iterate"          [OT_STRING] (not set)
     "Tells algorithm whether to use the GetWarmStartIterate method in the NLP. (see IPOPT documentation)"
> "warm_start_init_point"          [OT_STRING] (not set)
     "Warm-start for initial point (see IPOPT documentation)"
> "warm_start_mult_bound_push"          [OT_REAL] (not set)
     "same as mult_bound_push for the regular initializer. (see IPOPT documentation)"
> "warm_start_mult_init_max"          [OT_REAL] (not set)
     "Maximum initial value for the equality multipliers. (see IPOPT documentation)"
> "warm_start_same_structure"          [OT_STRING] (not set)
     "Indicates whether a problem with a structure identical to the previous one is to be solved. (see IPOPT documentation)"
> "warm_start_slack_bound_frac"          [OT_REAL] (not set)
     "same as slack_bound_frac for the regular initializer. (see IPOPT documentation)"
> "warm_start_slack_bound_push"          [OT_REAL] (not set)
     "same as slack_bound_push for the regular initializer. (see IPOPT documentation)"
> "warm_start_target_mu"          [OT_REAL] (not set)
     "Unsupported! (see IPOPT documentation)"
> "warn_initial_bounds"          [OT_BOOLEAN] = 0
     "Warn if the initial guess does not satisfy LBX and UBX"
> "watchdog_shortened_iter_trigger"          [OT_INTEGER] (not set)
     "Number of shortened iterations that trigger the watchdog. (see IPOPT documentation)"
> "watchdog_trial_iter_max"          [OT_INTEGER] (not set)
     "Maximum number of watchdog iterations. (see IPOPT documentation)"
> "wsmp_iterative"          [OT_STRING] (not set)
     "Switches to iterative solver in WSMP. (see IPOPT documentation)"


Traceback (most recent call last):
  File "ipopt.py", line 91, in <module>
    solver.solve()
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi_ipopt_interface.py", line 4034, in <lambda>
    __getattr__ = lambda self, name: _swig_getattr(self, IpoptSolver, name)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi_ipopt_interface.py", line 57, in _swig_getattr
    raise AttributeError(name)
AttributeError: solve

==============================
Ran 10 tests, 1 fails.
make: *** [tutorials] Error 1

```
