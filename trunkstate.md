The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was af5c52e0456cfe741c65a82beb58f00af1656bc9, changelist . 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" # No memory checks
Running test in python
01. tools.py
In python, tools.py failed:
==============================
returncode:  -11
Collection
Variables

..
==============================
02. misc.py
In python, misc.py failed:
==============================
returncode:  -11
Shallow copy for non-refcounted classes
Shallow copy for refcounted classes
Shallow copy for refcounted classes - lazy
Copy constructor for non-refcounted classes
Copy constructor for refcounted classes
Copy constructor for refcounted classes - lazy
Deep copy for non-refcounted classes
Deep copy for refcounted classes
Deep copy for refcounted classes - lazy
Regression test #179 (A)
[1]((2*x))
Regression test #179 (B)
monotonicity tests
options introspection
Segfault regression check
regression test for segfaukt when printing
"Option name" [type] = value
> "ad_mode"          [OT_STRING] = automatic
     "How to calculate the Jacobians: "forward" (only forward mode) "reverse" (only adjoint mode) or "automatic" (a heuristic decides which is more appropriate)"
     Allowed values:  'forward' 'reverse' 'automatic'
> "control_endpoint"          [OT_BOOLEAN] = 0
     "Include a control value at the end of the simulation domain. Used for interpolation."
> "control_interpolation"          [OT_STRING] = none
     "none|nearest|linear"
> "gather_stats"          [OT_BOOLEAN] = 0
     "Flag to indicate wether statistics must be gathered"
> "integrator"          [OT_INTEGRATOR] (not set)
     "An integrator creator function"
> "integrator_options"          [OT_DICTIONARY] = {"abstol": 0.0001}
     "Options to be passed to the integrator"
> "jacobian_generator"          [OT_JACOBIANGENERATOR] (not set)
     "Function pointer that returns a Jacobian function given a set of desired Jacobian blocks, overrides internal routines"
> "max_number_of_adj_dir"          [OT_INTEGER] = 64
     "Allow "number_of_adj_dir" to grow until it reaches this number"
> "max_number_of_fwd_dir"          [OT_INTEGER] = 64
     "Allow "number_of_fwd_dir" to grow until it reaches this number"
> "minor_grid"          [OT_INTEGERVECTOR] (not set)
     "The local grid used on each major interval, with time normalized to 1. By default, option 'nf' is used to construct a linearly spaced grid."
> "monitor"          [OT_STRINGVECTOR] (not set)
     "Monitors to be activated"
     Allowed values:  'inputs' 'outputs'
> "name"          [OT_STRING] = unnamed controlsimulator
> "nf"          [OT_INTEGER] = 1
     "Number of minor grained integration steps per major interval. nf>0 must hold. This option is not used when 'minor_grid' is provided."
> "number_of_adj_dir"          [OT_INTEGER] = 1
     "number of adjoint derivatives to be calculated simultanously"
> "number_of_fwd_dir"          [OT_INTEGER] = 1
     "number of forward derivatives to be calculated simultanously"
> "numeric_hessian"          [OT_BOOLEAN] = 0
     "Calculate Hessians numerically (using directional derivatives) rather than with the built-in method"
> "numeric_jacobian"          [OT_BOOLEAN] = 0
     "Calculate Jacobians numerically (using directional derivatives) rather than with the built-in method"
> "regularity_check"          [OT_BOOLEAN] = 1
     "Throw exceptions when NaN or Inf appears during evaluation"
> "simulator_options"          [OT_DICTIONARY] (not set)
     "Options to be passed to the simulator"
> "sparse"          [OT_BOOLEAN] = 1
     "function is sparse"
> "sparsity_generator"          [OT_SPARSITYGENERATOR] (not set)
     "Function that provides sparsity for a given input output block, overrides internal routines"
> "store_jacobians"          [OT_BOOLEAN] = 0
     "keep references to generated Jacobians in order to avoid generating identical Jacobians multiple times"
> "user_data"          [OT_VOIDPTR] (not set)
     "A user-defined field that can be used to identify the function or pass additional information"
> "verbose"          [OT_BOOLEAN] = 0
     "verbose evaluation -- for debugging"

option errors

................
==============================
03. qpsolver.py
In python, qpsolver.py failed:
==============================
returncode:  -11
Badly scaled problem

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
 Ipopt is released as open source code under the Eclipse Public License (EPL).
         For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:       50

Total number of variables............................:       50
                     variables with only lower bounds:        0
                variables with lower and upper bounds:       50
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 1.00e+02  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -7.7052359e+05 0.00e+00 5.49e-03  -1.0 4.90e+01    -  9.44e-01 1.00e+00f  1
   2 -7.7052500e+05 0.00e+00 8.25e-04  -1.0 4.80e-02    -  9.91e-01 1.00e+00f  1
   3 -7.7052500e+05 0.00e+00 1.82e-14  -1.7 3.48e-05    -  1.00e+00 1.00e+00f  1
   4 -7.7052500e+05 0.00e+00 2.01e-14  -3.8 9.55e-07    -  1.00e+00 1.00e+00f  1
   5 -7.7052500e+05 0.00e+00 1.25e-14  -5.7 7.15e-09    -  1.00e+00 1.00e+00f  1
   6 -7.7052500e+05 0.00e+00 8.30e-15  -8.6 8.87e-11    -  1.00e+00 1.00e+00f  1
   7 -7.7052500e+05 0.00e+00 1.85e-14 -12.9 1.24e-13    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -3.1449999999999996e+04   -7.7052500000000000e+05
Dual infeasibility......:   1.8549551132315421e-14    4.5446400274172791e-13
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544302826390351e-13    3.0733541924656363e-12
Overall NLP error.......:   1.2544302826390351e-13    3.0733541924656363e-12


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
Degenerate hessian
degenerate hessian: <class 'casadi.casadi.NLPQPSolver'>
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        3
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        3
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        3
                     variables with only upper bounds:        0
Total number of equality constraints.................:        1
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 5.00e-01 3.67e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.5475725e+01 1.78e-15 8.41e-01  -1.0 8.89e+00    -  5.27e-01 1.00e+00f  1
   2 -3.8346812e+01 0.00e+00 3.78e-01  -1.0 2.32e+00    -  9.31e-01 4.75e-01f  1
   3 -3.8256180e+01 0.00e+00 6.70e-16  -1.0 3.63e-02    -  1.00e+00 1.00e+00f  1
   4 -3.8372142e+01 0.00e+00 3.50e-16  -2.5 4.63e-02    -  1.00e+00 1.00e+00f  1
   5 -3.8374850e+01 0.00e+00 9.30e-16  -3.8 1.08e-03    -  1.00e+00 1.00e+00f  1
   6 -3.8374998e+01 1.78e-15 3.49e-16  -5.7 5.94e-05    -  1.00e+00 1.00e+00f  1
   7 -3.8375000e+01 1.78e-15 6.06e-17  -8.6 7.37e-07    -  1.00e+00 1.00e+00f  1
   8 -3.8375000e+01 1.78e-15 2.94e-16 -12.9 1.00e-09    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -3.8375000249999871e+01   -3.8375000249999871e+01
Dual infeasibility......:   2.9447940467491527e-16    2.9447940467491527e-16
Constraint violation....:   1.7763568394002505e-15    1.7763568394002505e-15
Complementarity.........:   1.2544336996410673e-13    1.2544336996410673e-13
Overall NLP error.......:   1.2544336996410673e-13    1.2544336996410673e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 9
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 1
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
degenerate hessian: <class 'casadi.casadi.OOQPSolver'>
degenerate hessian: <class 'casadi.casadi.QPOasesSolver'>
Regression 452 test: equality constraints give wrong multipliers


qpOASES -- An Implementation of the Online Active Set Strategy.
Copyright (C) 2007-2012 by Hans Joachim Ferreau, Andreas Potschka,
Christian Kirches et al. All rights reserved.

qpOASES is distributed under the terms of the 
GNU Lesser General Public License 2.1 in the hope that it will be 
useful, but WITHOUT ANY WARRANTY; without even the implied warranty 
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
See the GNU Lesser General Public License for more details.

WARNING:   Stepsize is 0.000000e+00


#################   qpOASES  --  QP NO.   1   ##################

    Iter   |    StepLength    |       Info       |   nFX    
 ----------+------------------+------------------+--------- 
       0   |   0.000000e+00   |   REM BND    0   |    49   
       1   |   1.906541e-05   |   REM BND   49   |    48   
       2   |   2.089487e-07   |   REM BND   48   |    47   
       3   |   2.173036e-07   |   REM BND   47   |    46   
       4   |   2.261907e-07   |   REM BND   46   |    45   
       5   |   2.356564e-07   |   REM BND   45   |    44   
       6   |   2.457520e-07   |   REM BND   44   |    43   
       7   |   2.565349e-07   |   REM BND   43   |    42   
       8   |   2.680688e-07   |   REM BND   42   |    41   
       9   |   2.804255e-07   |   REM BND   41   |    40   
      10   |   2.936851e-07   |   REM BND   40   |    39   
      11   |   3.079379e-07   |   REM BND   39   |    38   
      12   |   3.232859e-07   |   REM BND   38   |    37   
      13   |   3.398441e-07   |   REM BND   37   |    36   
      14   |   3.577436e-07   |   REM BND   36   |    35   
      15   |   3.771332e-07   |   REM BND   35   |    34   
      16   |   3.981834e-07   |   REM BND   34   |    33   
      17   |   4.210895e-07   |   REM BND   33   |    32   
      18   |   4.460763e-07   |   REM BND   32   |    31   
      19   |   4.734040e-07   |   REM BND   31   |    30   
      20   |   5.033747e-07   |   REM BND   30   |    29   
      21   |   5.363407e-07   |   REM BND   29   |    28   
      22   |   5.727152e-07   |   REM BND   28   |    27   
      23   |   6.129850e-07   |   REM BND   27   |    26   
      24   |   6.577273e-07   |   REM BND   26   |    25   
      25   |   7.076301e-07   |   REM BND   25   |    24   
      26   |   7.635190e-07   |   REM BND   24   |    23   
      27   |   8.263918e-07   |   REM BND   23   |    22   
      28   |   8.974630e-07   |   REM BND   22   |    21   
      29   |   9.782232e-07   |   REM BND   21   |    20   
      30   |   1.070518e-06   |   REM BND   20   |    19   
      31   |   1.176654e-06   |   REM BND   19   |    18   
      32   |   1.299545e-06   |   REM BND   18   |    17   
      33   |   1.442915e-06   |   REM BND   17   |    16   
      34   |   1.611582e-06   |   REM BND   16   |    15   
      35   |   1.811869e-06   |   REM BND   15   |    14   
      36   |   2.052211e-06   |   REM BND   14   |    13   
      37   |   2.344048e-06   |   REM BND   13   |    12   
      38   |   2.703228e-06   |   REM BND   12   |    11   
      39   |   3.152195e-06   |   REM BND   11   |    10   
      40   |   3.723601e-06   |   REM BND   10   |     9   
      41   |   4.466417e-06   |   REM BND    9   |     8   
      42   |   5.456825e-06   |   REM BND    8   |     7   
      43   |   6.818617e-06   |   REM BND    7   |     6   
      44   |   8.764001e-06   |   REM BND    6   |     5   
      45   |   1.168202e-05   |   REM BND    5   |     4   
      46   |   1.635074e-05   |   REM BND    4   |     3   
      47   |   2.452071e-05   |   REM BND    3   |     2   
      48   |   4.085978e-05   |   REM BND    2   |     1   
      49   |   8.170323e-05   |   REM BND    1   |     0   
      50   |   1.000000e+00   |    QP SOLVED     |     0   
.
qpOASES -- An Implementation of the Online Active Set Strategy.
Copyright (C) 2007-2012 by Hans Joachim Ferreau, Andreas Potschka,
Christian Kirches et al. All rights reserved.

qpOASES is distributed under the terms of the 
GNU Lesser General Public License 2.1 in the hope that it will be 
useful, but WITHOUT ANY WARRANTY; without even the implied warranty 
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
See the GNU Lesser General Public License for more details.



####################   qpOASES  --  QP NO.   1   #####################

    Iter   |    StepLength    |       Info       |   nFX   |   nAC    
 ----------+------------------+------------------+---------+--------- 
       0   |   2.288330e-02   |   ADD CON    0   |     2   |     1   
       1   |   3.222768e-03   |   REM BND    0   |     1   |     1   
       2   |   3.133347e-01   |   REM CON    0   |     1   |     0   
       3   |   1.129944e-01   |   ADD CON    0   |     1   |     1   
       4   |   1.000000e+00   |    QP SOLVED     |     1   |     1   
.
==============================
04. typemaps.py
In python, typemaps.py failed:
==============================
returncode:  -11
Generic type
Generic type 2
Generic type 3
Typemap array -> DMatrix
DMatrix -> DMatrix
crs_matrix -> DMatrix
Casting DMatrix to MX
Casting DMatrix to MX
Casting DMatrix to SXMatrix
Casting DMatrix to SXMatrix
Auto conversion DMatrix
Auto conversion MX
z = x, s = [[1 2]
 [3 4]]
  z = <class 'casadi.casadi.SX'>, s = <type 'numpy.ndarray'>
z = x, s = [[1 2]
 [3 4]]
  z = <class 'casadi.casadi.SXMatrix'>, s = <type 'numpy.ndarray'>
z = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]
, s = [[1 2]
 [3 4]]
  z = <class 'casadi.casadi.SXMatrix'>, s = <type 'numpy.ndarray'>
z = x, s = Matrix<double>(rows = 2, cols = 2):
[[1,  2 ]
 [3,  4 ]]

  z = <class 'casadi.casadi.SX'>, s = <class 'casadi.casadi.DMatrix'>
z = x, s = Matrix<double>(rows = 2, cols = 2):
[[1,  2 ]
 [3,  4 ]]

  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'casadi.casadi.DMatrix'>
z = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]
, s = Matrix<double>(rows = 2, cols = 2):
[[1,  2 ]
 [3,  4 ]]

  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'casadi.casadi.DMatrix'>
z = x, s = 4
  z = <class 'casadi.casadi.SX'>, s = <class 'casadi.casadi.DMatrix'>
z = x, s = 4
  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'casadi.casadi.DMatrix'>
z = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]
, s = 4
  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'casadi.casadi.DMatrix'>
z = x, s = 4
  z = <class 'casadi.casadi.SX'>, s = <type 'numpy.ndarray'>
z = x, s = 4
  z = <class 'casadi.casadi.SXMatrix'>, s = <type 'numpy.ndarray'>
z = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]
, s = 4
  z = <class 'casadi.casadi.SXMatrix'>, s = <type 'numpy.ndarray'>
z = x, s = 4.0
  z = <class 'casadi.casadi.SX'>, s = <type 'float'>
z = x, s = 4.0
  z = <class 'casadi.casadi.SXMatrix'>, s = <type 'float'>
z = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]
, s = 4.0
  z = <class 'casadi.casadi.SXMatrix'>, s = <type 'float'>
z = x, s = 4
  z = <class 'casadi.casadi.SX'>, s = <type 'int'>
z = x, s = 4
  z = <class 'casadi.casadi.SXMatrix'>, s = <type 'int'>
z = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]
, s = 4
  z = <class 'casadi.casadi.SXMatrix'>, s = <type 'int'>
z = x, s = [[1 2]
 [3 4]]
  z = <class 'casadi.casadi.MX'>, s = <type 'numpy.ndarray'>
z = x, s = Matrix<double>(rows = 2, cols = 2):
[[1,  2 ]
 [3,  4 ]]

  z = <class 'casadi.casadi.MX'>, s = <class 'casadi.casadi.DMatrix'>
z = x, s = 4
  z = <class 'casadi.casadi.MX'>, s = <class 'casadi.casadi.DMatrix'>
z = x, s = 4
  z = <class 'casadi.casadi.MX'>, s = <type 'numpy.ndarray'>
z = x, s = 4.0
  z = <class 'casadi.casadi.MX'>, s = <type 'float'>
z = x, s = 4
  z = <class 'casadi.casadi.MX'>, s = <type 'int'>
z = x, s = x
  z = <class 'casadi.casadi.SX'>, s = <class 'casadi.casadi.SX'>
z = x, s = x
  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'casadi.casadi.SX'>
z = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]
, s = x
  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'casadi.casadi.SX'>
z = x, s = x
  z = <class 'casadi.casadi.SX'>, s = <class 'casadi.casadi.SXMatrix'>
z = x, s = x
  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'casadi.casadi.SXMatrix'>
z = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]
, s = x
  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'casadi.casadi.SXMatrix'>
z = x, s = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]

  z = <class 'casadi.casadi.SX'>, s = <class 'casadi.casadi.SXMatrix'>
z = x, s = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]

  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'casadi.casadi.SXMatrix'>
z = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]
, s = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]

  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'casadi.casadi.SXMatrix'>
z = x, s = x
  z = <class 'casadi.casadi.MX'>, s = <class 'casadi.casadi.MX'>
z = x, s = x
  z = <class 'casadi.casadi.MX'>, s = <class 'casadi.casadi.MX'>
z = x, s = x
  z = <class 'casadi.casadi.MX'>, s = <class 'casadi.casadi.MX'>
z = x, s = x
  z = <class 'casadi.casadi.MX'>, s = <class 'casadi.casadi.MX'>
z = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]
, s = [[1 2]
 [3 4]]
  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'numpy.matrixlib.defmatrix.matrix'>
z = x, s = [[1 2]
 [3 4]]
  z = <class 'casadi.casadi.MX'>, s = <class 'numpy.matrixlib.defmatrix.matrix'>
DMatrix conversions
COnversion operations
z = x, s = [[1 2]
 [3 4]]
  z = <class 'casadi.casadi.SX'>, s = <type 'numpy.ndarray'>
z = x, s = [[1 2]
 [3 4]]
  z = <class 'casadi.casadi.SXMatrix'>, s = <type 'numpy.ndarray'>
z = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]
, s = [[1 2]
 [3 4]]
  z = <class 'casadi.casadi.SXMatrix'>, s = <type 'numpy.ndarray'>
z = x, s = Matrix<double>(rows = 2, cols = 2):
[[1,  2 ]
 [3,  4 ]]

  z = <class 'casadi.casadi.SX'>, s = <class 'casadi.casadi.DMatrix'>
z = x, s = Matrix<double>(rows = 2, cols = 2):
[[1,  2 ]
 [3,  4 ]]

  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'casadi.casadi.DMatrix'>
z = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]
, s = Matrix<double>(rows = 2, cols = 2):
[[1,  2 ]
 [3,  4 ]]

  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'casadi.casadi.DMatrix'>
z = x, s = 4
  z = <class 'casadi.casadi.SX'>, s = <class 'casadi.casadi.DMatrix'>
z = x, s = 4
  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'casadi.casadi.DMatrix'>
z = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]
, s = 4
  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'casadi.casadi.DMatrix'>
z = x, s = 4
  z = <class 'casadi.casadi.SX'>, s = <type 'numpy.ndarray'>
z = x, s = 4
  z = <class 'casadi.casadi.SXMatrix'>, s = <type 'numpy.ndarray'>
z = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]
, s = 4
  z = <class 'casadi.casadi.SXMatrix'>, s = <type 'numpy.ndarray'>
z = x, s = 4.0
  z = <class 'casadi.casadi.SX'>, s = <type 'float'>
z = x, s = 4.0
  z = <class 'casadi.casadi.SXMatrix'>, s = <type 'float'>
z = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]
, s = 4.0
  z = <class 'casadi.casadi.SXMatrix'>, s = <type 'float'>
z = x, s = 4
  z = <class 'casadi.casadi.SX'>, s = <type 'int'>
z = x, s = 4
  z = <class 'casadi.casadi.SXMatrix'>, s = <type 'int'>
z = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]
, s = 4
  z = <class 'casadi.casadi.SXMatrix'>, s = <type 'int'>
z = x, s = [[1 2]
 [3 4]]
  z = <class 'casadi.casadi.MX'>, s = <type 'numpy.ndarray'>
z = x, s = Matrix<double>(rows = 2, cols = 2):
[[1,  2 ]
 [3,  4 ]]

  z = <class 'casadi.casadi.MX'>, s = <class 'casadi.casadi.DMatrix'>
z = x, s = 4
  z = <class 'casadi.casadi.MX'>, s = <class 'casadi.casadi.DMatrix'>
z = x, s = 4
  z = <class 'casadi.casadi.MX'>, s = <type 'numpy.ndarray'>
z = x, s = 4.0
  z = <class 'casadi.casadi.MX'>, s = <type 'float'>
z = x, s = 4
  z = <class 'casadi.casadi.MX'>, s = <type 'int'>
z = x, s = x
  z = <class 'casadi.casadi.SX'>, s = <class 'casadi.casadi.SX'>
z = x, s = x
  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'casadi.casadi.SX'>
z = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]
, s = x
  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'casadi.casadi.SX'>
z = x, s = x
  z = <class 'casadi.casadi.SX'>, s = <class 'casadi.casadi.SXMatrix'>
z = x, s = x
  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'casadi.casadi.SXMatrix'>
z = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]
, s = x
  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'casadi.casadi.SXMatrix'>
z = x, s = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]

  z = <class 'casadi.casadi.SX'>, s = <class 'casadi.casadi.SXMatrix'>
z = x, s = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]

  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'casadi.casadi.SXMatrix'>
z = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]
, s = Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]

  z = <class 'casadi.casadi.SXMatrix'>, s = <class 'casadi.casadi.SXMatrix'>
z = x, s = x
  z = <class 'casadi.casadi.MX'>, s = <class 'casadi.casadi.MX'>
z = x, s = x
  z = <class 'casadi.casadi.MX'>, s = <class 'casadi.casadi.MX'>
z = x, s = x
  z = <class 'casadi.casadi.MX'>, s = <class 'casadi.casadi.MX'>
z = x, s = x
  z = <class 'casadi.casadi.MX'>, s = <class 'casadi.casadi.MX'>
IMatrix
std::vector<double> typemap.
regression test issue #190
regression test for #314: SXMatrix sparsity constructor
Issue #570: long int
<type 'long'>
(x+1e+50)
(1e+50+x)
(x+1e+50)
(1e+50+x)
Ticket #533
{'max_number_of_adj_dir': 64, 'number_of_adj_dir': 1, 'extra_fsens_calc_ic': False, 'verbose': False, 'adj_via_sct': True, 'calc_ic': True, 'numeric_hessian': False, 'finite_difference_fsens': False, 'exact_jacobian': True, 'linear_solver_type': 'dense', 'suppress_algebraic': False, 'max_multistep_order': 5, 'sensitivity_method': 'simultaneous', 'init_xdot': None, 'use_preconditioner': False, 'store_jacobians': False, 'max_num_steps': 10000, 'tf': 2.3, 'reltol': 1e-06, 'fwd_via_sct': True, 'gather_stats': False, 'max_number_of_fwd_dir': 64, 'max_step_size': 0, 'max_krylov': 10, 'disable_internal_warnings': False, 'numeric_jacobian': False, 'quad_err_con': False, 'steps_per_checkpoint': 20, 'cj_scaling': False, 'regularity_check': True, 'number_of_fwd_dir': 1, 'calc_icB': True, 'iterative_solver': 'gmres', 'abstol': 1e-08, 'name': 'unnamed_integrator', 'pretype': 'none', 't0': 0.2, 'ad_mode': 'automatic', 'print_stats': False, 'interpolation_type': 'hermite', 'stop_at_end': True, 'sparse': True, 'fsens_err_con': True}
{'max_number_of_adj_dir': 64, 'number_of_adj_dir': 1, 'extra_fsens_calc_ic': False, 'verbose': False, 'adj_via_sct': True, 'calc_ic': True, 'numeric_hessian': False, 'finite_difference_fsens': False, 'exact_jacobian': True, 'linear_solver_type': 'dense', 'suppress_algebraic': False, 'max_multistep_order': 5, 'sensitivity_method': 'simultaneous', 'init_xdot': None, 'use_preconditioner': False, 'store_jacobians': False, 'max_num_steps': 10000, 'tf': 2.3, 'reltol': 1e-06, 'fwd_via_sct': True, 'gather_stats': False, 'max_number_of_fwd_dir': 64, 'max_step_size': 0, 'max_krylov': 10, 'disable_internal_warnings': False, 'numeric_jacobian': False, 'quad_err_con': False, 'steps_per_checkpoint': 20, 'cj_scaling': False, 'regularity_check': True, 'number_of_fwd_dir': 1, 'calc_icB': True, 'iterative_solver': 'gmres', 'abstol': 1e-08, 'name': 'unnamed_integrator', 'pretype': 'none', 't0': 0.2, 'ad_mode': 'automatic', 'print_stats': False, 'interpolation_type': 'hermite', 'stop_at_end': True, 'sparse': True, 'fsens_err_con': True}
{'max_number_of_adj_dir': 64, 'number_of_adj_dir': 1, 'extra_fsens_calc_ic': False, 'verbose': False, 'adj_via_sct': True, 'calc_ic': True, 'numeric_hessian': False, 'finite_difference_fsens': False, 'exact_jacobian': True, 'linear_solver_type': 'dense', 'suppress_algebraic': False, 'max_multistep_order': 5, 'sensitivity_method': 'simultaneous', 'init_xdot': (7.1,), 'use_preconditioner': False, 'store_jacobians': False, 'max_num_steps': 10000, 'tf': 2.3, 'reltol': 1e-06, 'fwd_via_sct': True, 'gather_stats': False, 'iterative_solver': 'gmres', 'max_step_size': 0, 'max_number_of_fwd_dir': 64, 'augmented_options': {'init_xdot': None}, 'disable_internal_warnings': False, 'numeric_jacobian': False, 'quad_err_con': False, 'steps_per_checkpoint': 20, 'cj_scaling': False, 'regularity_check': True, 'number_of_fwd_dir': 1, 'calc_icB': True, 'max_krylov': 10, 'abstol': 1e-08, 'name': 'unnamed_integrator', 'pretype': 'none', 't0': 0.2, 'ad_mode': 'automatic', 'print_stats': False, 'interpolation_type': 'hermite', 'stop_at_end': True, 'sparse': True, 'fsens_err_con': True}
{'max_number_of_adj_dir': 64, 'number_of_adj_dir': 1, 'extra_fsens_calc_ic': False, 'verbose': False, 'adj_via_sct': True, 'calc_ic': True, 'numeric_hessian': False, 'finite_difference_fsens': False, 'exact_jacobian': True, 'linear_solver_type': 'dense', 'suppress_algebraic': False, 'max_multistep_order': 5, 'sensitivity_method': 'simultaneous', 'init_xdot': (7.1,), 'use_preconditioner': False, 'store_jacobians': False, 'max_num_steps': 10000, 'tf': 2.3, 'reltol': 1e-06, 'fwd_via_sct': True, 'gather_stats': False, 'iterative_solver': 'gmres', 'max_step_size': 0, 'max_number_of_fwd_dir': 64, 'augmented_options': {'init_xdot': None}, 'disable_internal_warnings': False, 'numeric_jacobian': False, 'quad_err_con': False, 'steps_per_checkpoint': 20, 'cj_scaling': False, 'regularity_check': True, 'number_of_fwd_dir': 1, 'calc_icB': True, 'max_krylov': 10, 'abstol': 1e-08, 'name': 'unnamed_integrator', 'pretype': 'none', 't0': 0.2, 'ad_mode': 'automatic', 'print_stats': False, 'interpolation_type': 'hermite', 'stop_at_end': True, 'sparse': True, 'fsens_err_con': True}
Test operators on mixed numpy.array/Matrix
:SXMatrix

......................
==============================
05. sparsity.py
In python, sparsity.py failed:
==============================
returncode:  -11
NZ constructor
diag
Dulmage-Mendelsohn
enlarge
:dense

...
==============================
06. symbolic.py
07. sdp.py
08. implicitfunction.py
09. integration.py
In python, integration.py failed:
==============================
returncode:  -11
Will test these integrators:
CVodesIntegrator  :  ['ode']
IdasIntegrator  :  ['dae', 'ode']
CollocationIntegrator  :  ['dae', 'ode']
Extensive integrator tests
CVodesIntegrator
(['ode'], {'x': Matrix<SX>(x)}, {'ode': 0}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'xf': Matrix<SX>(x)}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x)} => {'ode': 0}, {} => {}, explicit ({'xf': Matrix<SX>(x)}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'ode': 1}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'xf': Matrix<SX>((x+(tstart-tstart)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x)} => {'ode': 1}, {} => {}, explicit ({'xf': Matrix<SX>((x+(tstart-tstart)))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'ode': Matrix<SX>(x)}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'xf': Matrix<SX>((x*exp((tstart-tstart))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x)} => {'ode': Matrix<SX>(x)}, {} => {}, explicit ({'xf': Matrix<SX>((x*exp((tstart-tstart))))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>(t)}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'xf': Matrix<SX>((x+(((tstart*tstart)/2)-((tstart*tstart)/2))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>(t)}, {} => {}, explicit ({'xf': Matrix<SX>((x+(((tstart*tstart)/2)-((tstart*tstart)/2))))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>((x*t))}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'xf': Matrix<SX>((x*exp((((tstart*tstart)/2)-((tstart*tstart)/2)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>((x*t))}, {} => {}, explicit ({'xf': Matrix<SX>((x*exp((((tstart*tstart)/2)-((tstart*tstart)/2)))))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 'p': Matrix<SX>(p)}, {'ode': Matrix<SX>((x/p))}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'xf': Matrix<SX>((x*exp(((tstart-tstart)/p))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x), 'p': Matrix<SX>(p)} => {'ode': Matrix<SX>((x/p))}, {} => {}, explicit ({'xf': Matrix<SX>((x*exp(((tstart-tstart)/p))))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'quad': 0, 'ode': Matrix<SX>(x)}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'qf': 0}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x)} => {'quad': 0, 'ode': Matrix<SX>(x)}, {} => {}, explicit ({'qf': 0}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'quad': 1, 'ode': Matrix<SX>(x)}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'qf': Matrix<SX>((tstart-tstart))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x)} => {'quad': 1, 'ode': Matrix<SX>(x)}, {} => {}, explicit ({'qf': Matrix<SX>((tstart-tstart))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'quad': Matrix<SX>(x), 'ode': 0}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'qf': Matrix<SX>((x*(tstart-tstart)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x)} => {'quad': Matrix<SX>(x), 'ode': 0}, {} => {}, explicit ({'qf': Matrix<SX>((x*(tstart-tstart)))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'quad': Matrix<SX>(x), 'ode': Matrix<SX>(x)}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'qf': Matrix<SX>((x*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x)} => {'quad': Matrix<SX>(x), 'ode': Matrix<SX>(x)}, {} => {}, explicit ({'qf': Matrix<SX>((x*(exp((tstart-tstart))-1)))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'quad': Matrix<SX>(t), 'ode': Matrix<SX>(x)}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'qf': Matrix<SX>((((tstart*tstart)/2)-((tstart*tstart)/2)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'quad': Matrix<SX>(t), 'ode': Matrix<SX>(x)}, {} => {}, explicit ({'qf': Matrix<SX>((((tstart*tstart)/2)-((tstart*tstart)/2)))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'quad': Matrix<SX>((x*t)), 'ode': Matrix<SX>(x)}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'qf': Matrix<SX>((x*((exp((tstart-tstart))*(tstart-1))-(tstart-1))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'quad': Matrix<SX>((x*t)), 'ode': Matrix<SX>(x)}, {} => {}, explicit ({'qf': Matrix<SX>((x*((exp((tstart-tstart))*(tstart-1))-(tstart-1))))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 'p': Matrix<SX>(p)}, {'quad': Matrix<SX>((x/p)), 'ode': Matrix<SX>(x)}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'qf': Matrix<SX>(((x*(exp((tstart-tstart))-1))/p))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x), 'p': Matrix<SX>(p)} => {'quad': Matrix<SX>((x/p)), 'ode': Matrix<SX>(x)}, {} => {}, explicit ({'qf': Matrix<SX>(((x*(exp((tstart-tstart))-1))/p))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)}, {'ode': 0}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rxf': Matrix<SX>(rx)}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)} => {'ode': 0}, explicit ({'rxf': Matrix<SX>(rx)}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)}, {'ode': 1}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rxf': Matrix<SX>(((rx+tstart)-tstart))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)} => {'ode': 1}, explicit ({'rxf': Matrix<SX>(((rx+tstart)-tstart))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>(t)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rxf': Matrix<SX>(((rx+((tstart*tstart)/2))-((tstart*tstart)/2)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>(t)}, explicit ({'rxf': Matrix<SX>(((rx+((tstart*tstart)/2))-((tstart*tstart)/2)))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)}, {'ode': Matrix<SX>(rx)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rxf': Matrix<SX>((rx*exp((tstart-tstart))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)} => {'ode': Matrix<SX>(rx)}, explicit ({'rxf': Matrix<SX>((rx*exp((tstart-tstart))))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)}, {'ode': Matrix<SX>(x)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rxf': Matrix<SX>((rx+(x*(exp((tstart-tstart))-1))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)} => {'ode': Matrix<SX>(x)}, explicit ({'rxf': Matrix<SX>((rx+(x*(exp((tstart-tstart))-1))))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>((x*t))}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rxf': Matrix<SX>((rx+(x*((exp((tstart-tstart))*(tstart-1))-(tstart-1)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>((x*t))}, explicit ({'rxf': Matrix<SX>((rx+(x*((exp((tstart-tstart))*(tstart-1))-(tstart-1)))))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>((rx*t))}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rxf': Matrix<SX>((rx*exp((((tstart*tstart)/2)-((tstart*tstart)/2)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>((rx*t))}, explicit ({'rxf': Matrix<SX>((rx*exp((((tstart*tstart)/2)-((tstart*tstart)/2)))))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)}, {'quad': 0, 'ode': Matrix<SX>(rx)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': 0}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)} => {'quad': 0, 'ode': Matrix<SX>(rx)}, explicit ({'rqf': 0}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)}, {'quad': 1, 'ode': Matrix<SX>(rx)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': Matrix<SX>((tstart-tstart))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)} => {'quad': 1, 'ode': Matrix<SX>(rx)}, explicit ({'rqf': Matrix<SX>((tstart-tstart))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)}, {'quad': Matrix<SX>(rx), 'ode': Matrix<SX>(rx)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': Matrix<SX>((rx*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)} => {'quad': Matrix<SX>(rx), 'ode': Matrix<SX>(rx)}, explicit ({'rqf': Matrix<SX>((rx*(exp((tstart-tstart))-1)))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)}, {'quad': Matrix<SX>(x), 'ode': Matrix<SX>(rx)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': Matrix<SX>((x*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)} => {'quad': Matrix<SX>(x), 'ode': Matrix<SX>(rx)}, explicit ({'rqf': Matrix<SX>((x*(exp((tstart-tstart))-1)))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)}, {'quad': Matrix<SX>(t), 'ode': Matrix<SX>(rx)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': Matrix<SX>((((tstart*tstart)/2)-((tstart*tstart)/2)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)} => {'quad': Matrix<SX>(t), 'ode': Matrix<SX>(rx)}, explicit ({'rqf': Matrix<SX>((((tstart*tstart)/2)-((tstart*tstart)/2)))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)}, {'quad': Matrix<SX>((x*t)), 'ode': Matrix<SX>(rx)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': Matrix<SX>((x*((exp((tstart-tstart))*(tstart-1))-(tstart-1))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)} => {'quad': Matrix<SX>((x*t)), 'ode': Matrix<SX>(rx)}, explicit ({'rqf': Matrix<SX>((x*((exp((tstart-tstart))*(tstart-1))-(tstart-1))))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)}, {'quad': Matrix<SX>((rx*t)), 'ode': Matrix<SX>(rx)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': Matrix<SX>((rx*((exp((tstart-tstart))*(tstart+1))-(tstart+1))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)} => {'quad': Matrix<SX>((rx*t)), 'ode': Matrix<SX>(rx)}, explicit ({'rqf': Matrix<SX>((rx*((exp((tstart-tstart))*(tstart+1))-(tstart+1))))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 'p': Matrix<SX>(p)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 'p': Matrix<SX>(p)}, {'quad': Matrix<SX>(p), 'ode': Matrix<SX>(rx)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': Matrix<SX>((p*(tstart-tstart)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x), 'p': Matrix<SX>(p)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 'p': Matrix<SX>(p)} => {'quad': Matrix<SX>(p), 'ode': Matrix<SX>(rx)}, explicit ({'rqf': Matrix<SX>((p*(tstart-tstart)))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 'p': Matrix<SX>(p)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx': Matrix<SX>(rx), 'p': Matrix<SX>(p)}, {'quad': Matrix<SX>(rp), 'ode': Matrix<SX>(rx)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': Matrix<SX>((rp*(tstart-tstart)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x), 'p': Matrix<SX>(p)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx': Matrix<SX>(rx), 'p': Matrix<SX>(p)} => {'quad': Matrix<SX>(rp), 'ode': Matrix<SX>(rx)}, explicit ({'rqf': Matrix<SX>((rp*(tstart-tstart)))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>((rx*t))}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rxf': Matrix<SX>((rx*exp((((tstart*tstart)/2)-((tstart*tstart)/2)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>((rx*t))}, explicit ({'rxf': Matrix<SX>((rx*exp((((tstart*tstart)/2)-((tstart*tstart)/2)))))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>((x*t))}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rxf': Matrix<SX>((rx+(x*((exp((tstart-tstart))*(tstart-1))-(tstart-1)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
CVodesIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>((x*t))}, explicit ({'rxf': Matrix<SX>((rx+(x*((exp((tstart-tstart))*(tstart-1))-(tstart-1)))))}) tstart = 0.200000
(['dae'], {'x': Matrix<SX>(x), 'z': Matrix<SX>(z)}, {'alg': Matrix<SX>((-0.8*(z-x))), 'ode': Matrix<SX>(z), 'quad': Matrix<SX>(z)}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'qf': Matrix<SX>((x*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
(['dae'], {'x': Matrix<SX>(x), 'z': Matrix<SX>(z)}, {'alg': Matrix<SX>((-0.8*(z-x))), 'ode': Matrix<SX>(z)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(z), 'rx': Matrix<SX>(rx), 'rz': Matrix<SX>(rz)}, {'alg': Matrix<SX>((-0.7*(rz-rx))), 'ode': Matrix<SX>(rz), 'quad': Matrix<SX>(rz)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': Matrix<SX>((rx*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
(['dae'], {'x': Matrix<SX>(x), 'z': Matrix<SX>(z)}, {'alg': Matrix<SX>((-0.8*(z-x))), 'ode': Matrix<SX>(z)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(z), 'rx': Matrix<SX>(rx), 'rz': Matrix<SX>(rz)}, {'alg': Matrix<SX>((-0.7*(rz-rx))), 'ode': Matrix<SX>(rz), 'quad': Matrix<SX>(z)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': Matrix<SX>((x*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
(['ode'], {'x': Matrix<SX>([y_0,y_1]), 'p': Matrix<SX>(p)}, {'ode': Matrix<SX>([y_1,(p+(y_1*y_1))])}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>([y_0,y_1])}, {'xf': Matrix<SX>([((((2*y_0)-log((((y_1*y_1)/p)+1)))/2)-log(cos((atan((y_1/sqrt(p)))+(sqrt(p)*(tstart-tstart)))))),(sqrt(p)*tan((atan((y_1/sqrt(p)))+(sqrt(p)*(tstart-tstart)))))])}, {'p': 1.13, 'x0': array([ 1. ,  0.1])}, (0, 0.4))
CVodesIntegrator: {'x': Matrix<SX>([y_0,y_1]), 'p': Matrix<SX>(p)} => {'ode': Matrix<SX>([y_1,(p+(y_1*y_1))])}, {} => {}, explicit ({'xf': Matrix<SX>([((((2*y_0)-log((((y_1*y_1)/p)+1)))/2)-log(cos((atan((y_1/sqrt(p)))+(sqrt(p)*(tstart-tstart)))))),(sqrt(p)*tan((atan((y_1/sqrt(p)))+(sqrt(p)*(tstart-tstart)))))])}) tstart = 0.000000
IdasIntegrator
(['ode'], {'x': Matrix<SX>(x)}, {'ode': 0}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'xf': Matrix<SX>(x)}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x)} => {'ode': 0}, {} => {}, explicit ({'xf': Matrix<SX>(x)}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x)} => {'alg': Matrix<SX>((-0.8*(-x))), 'ode': Matrix<SX>(x)}, {} => {}, explicit ({'xf': Matrix<SX>(x)}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'ode': 1}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'xf': Matrix<SX>((x+(tstart-tstart)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x)} => {'ode': 1}, {} => {}, explicit ({'xf': Matrix<SX>((x+(tstart-tstart)))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x)} => {'alg': Matrix<SX>((-0.8*(1-x))), 'ode': Matrix<SX>(x)}, {} => {}, explicit ({'xf': Matrix<SX>((x+2.1))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'ode': Matrix<SX>(x)}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'xf': Matrix<SX>((x*exp((tstart-tstart))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x)} => {'ode': Matrix<SX>(x)}, {} => {}, explicit ({'xf': Matrix<SX>((x*exp((tstart-tstart))))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x)} => {'alg': Matrix<SX>((-0.8*(x-x))), 'ode': Matrix<SX>(x)}, {} => {}, explicit ({'xf': Matrix<SX>((8.16617*x))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>(t)}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'xf': Matrix<SX>((x+(((tstart*tstart)/2)-((tstart*tstart)/2))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>(t)}, {} => {}, explicit ({'xf': Matrix<SX>((x+(((tstart*tstart)/2)-((tstart*tstart)/2))))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'alg': Matrix<SX>((-0.8*(t-x))), 'ode': Matrix<SX>(x)}, {} => {}, explicit ({'xf': Matrix<SX>((x+2.625))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>((x*t))}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'xf': Matrix<SX>((x*exp((((tstart*tstart)/2)-((tstart*tstart)/2)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>((x*t))}, {} => {}, explicit ({'xf': Matrix<SX>((x*exp((((tstart*tstart)/2)-((tstart*tstart)/2)))))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'alg': Matrix<SX>((-0.8*((x*t)-x))), 'ode': Matrix<SX>(x)}, {} => {}, explicit ({'xf': Matrix<SX>((13.8046*x))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 'p': Matrix<SX>(p)}, {'ode': Matrix<SX>((x/p))}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'xf': Matrix<SX>((x*exp(((tstart-tstart)/p))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x), 'p': Matrix<SX>(p)} => {'ode': Matrix<SX>((x/p))}, {} => {}, explicit ({'xf': Matrix<SX>((x*exp(((tstart-tstart)/p))))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'p': Matrix<SX>(p)} => {'alg': Matrix<SX>((-0.8*((x/p)-x))), 'ode': Matrix<SX>(x)}, {} => {}, explicit ({'xf': Matrix<SX>((x*exp((2.1/p))))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'quad': 0, 'ode': Matrix<SX>(x)}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'qf': 0}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x)} => {'quad': 0, 'ode': Matrix<SX>(x)}, {} => {}, explicit ({'qf': 0}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x)} => {'quad': 0, 'ode': Matrix<SX>(x), 'alg': Matrix<SX>((-0.8*(x-x)))}, {} => {}, explicit ({'qf': Matrix<SX>(0)}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'quad': 1, 'ode': Matrix<SX>(x)}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'qf': Matrix<SX>((tstart-tstart))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x)} => {'quad': 1, 'ode': Matrix<SX>(x)}, {} => {}, explicit ({'qf': Matrix<SX>((tstart-tstart))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x)} => {'quad': 1, 'ode': Matrix<SX>(x), 'alg': Matrix<SX>((-0.8*(x-x)))}, {} => {}, explicit ({'qf': Matrix<SX>(2.1)}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'quad': Matrix<SX>(x), 'ode': 0}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'qf': Matrix<SX>((x*(tstart-tstart)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x)} => {'quad': Matrix<SX>(x), 'ode': 0}, {} => {}, explicit ({'qf': Matrix<SX>((x*(tstart-tstart)))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x)} => {'quad': Matrix<SX>(x), 'ode': Matrix<SX>(x), 'alg': Matrix<SX>((-0.8*(-x)))}, {} => {}, explicit ({'qf': Matrix<SX>((2.1*x))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'quad': Matrix<SX>(x), 'ode': Matrix<SX>(x)}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'qf': Matrix<SX>((x*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x)} => {'quad': Matrix<SX>(x), 'ode': Matrix<SX>(x)}, {} => {}, explicit ({'qf': Matrix<SX>((x*(exp((tstart-tstart))-1)))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x)} => {'quad': Matrix<SX>(x), 'ode': Matrix<SX>(x), 'alg': Matrix<SX>((-0.8*(x-x)))}, {} => {}, explicit ({'qf': Matrix<SX>((7.16617*x))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'quad': Matrix<SX>(t), 'ode': Matrix<SX>(x)}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'qf': Matrix<SX>((((tstart*tstart)/2)-((tstart*tstart)/2)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'quad': Matrix<SX>(t), 'ode': Matrix<SX>(x)}, {} => {}, explicit ({'qf': Matrix<SX>((((tstart*tstart)/2)-((tstart*tstart)/2)))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'quad': Matrix<SX>(t), 'ode': Matrix<SX>(x), 'alg': Matrix<SX>((-0.8*(x-x)))}, {} => {}, explicit ({'qf': Matrix<SX>(2.625)}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'quad': Matrix<SX>((x*t)), 'ode': Matrix<SX>(x)}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'qf': Matrix<SX>((x*((exp((tstart-tstart))*(tstart-1))-(tstart-1))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'quad': Matrix<SX>((x*t)), 'ode': Matrix<SX>(x)}, {} => {}, explicit ({'qf': Matrix<SX>((x*((exp((tstart-tstart))*(tstart-1))-(tstart-1))))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'quad': Matrix<SX>((x*t)), 'ode': Matrix<SX>(x), 'alg': Matrix<SX>((-0.8*(x-x)))}, {} => {}, explicit ({'qf': Matrix<SX>((11.416*x))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 'p': Matrix<SX>(p)}, {'quad': Matrix<SX>((x/p)), 'ode': Matrix<SX>(x)}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'qf': Matrix<SX>(((x*(exp((tstart-tstart))-1))/p))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x), 'p': Matrix<SX>(p)} => {'quad': Matrix<SX>((x/p)), 'ode': Matrix<SX>(x)}, {} => {}, explicit ({'qf': Matrix<SX>(((x*(exp((tstart-tstart))-1))/p))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'p': Matrix<SX>(p)} => {'quad': Matrix<SX>((x/p)), 'ode': Matrix<SX>(x), 'alg': Matrix<SX>((-0.8*(x-x)))}, {} => {}, explicit ({'qf': Matrix<SX>(((7.16617*x)/p))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)}, {'ode': 0}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rxf': Matrix<SX>(rx)}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)} => {'ode': 0}, explicit ({'rxf': Matrix<SX>(rx)}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x)} => {'alg': Matrix<SX>((-0.8*(x-x))), 'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 'rz': Matrix<SX>(rx)} => {'alg': Matrix<SX>((-0.7*(-rx))), 'ode': Matrix<SX>(rx)}, explicit ({'rxf': Matrix<SX>(rx)}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)}, {'ode': 1}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rxf': Matrix<SX>(((rx+tstart)-tstart))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)} => {'ode': 1}, explicit ({'rxf': Matrix<SX>(((rx+tstart)-tstart))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x)} => {'alg': Matrix<SX>((-0.8*(x-x))), 'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 'rz': Matrix<SX>(rx)} => {'alg': Matrix<SX>((-0.7*(1-rx))), 'ode': Matrix<SX>(rx)}, explicit ({'rxf': Matrix<SX>(((rx+2.3)-0.2))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>(t)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rxf': Matrix<SX>(((rx+((tstart*tstart)/2))-((tstart*tstart)/2)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>(t)}, explicit ({'rxf': Matrix<SX>(((rx+((tstart*tstart)/2))-((tstart*tstart)/2)))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'alg': Matrix<SX>((-0.8*(x-x))), 'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t), 'rz': Matrix<SX>(rx)} => {'alg': Matrix<SX>((-0.7*(t-rx))), 'ode': Matrix<SX>(rx)}, explicit ({'rxf': Matrix<SX>(((rx+2.645)-0.02))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)}, {'ode': Matrix<SX>(rx)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rxf': Matrix<SX>((rx*exp((tstart-tstart))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)} => {'ode': Matrix<SX>(rx)}, explicit ({'rxf': Matrix<SX>((rx*exp((tstart-tstart))))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x)} => {'alg': Matrix<SX>((-0.8*(x-x))), 'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 'rz': Matrix<SX>(rx)} => {'alg': Matrix<SX>((-0.7*(rx-rx))), 'ode': Matrix<SX>(rx)}, explicit ({'rxf': Matrix<SX>((8.16617*rx))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)}, {'ode': Matrix<SX>(x)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rxf': Matrix<SX>((rx+(x*(exp((tstart-tstart))-1))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)} => {'ode': Matrix<SX>(x)}, explicit ({'rxf': Matrix<SX>((rx+(x*(exp((tstart-tstart))-1))))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x)} => {'alg': Matrix<SX>((-0.8*(x-x))), 'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 'rz': Matrix<SX>(rx)} => {'alg': Matrix<SX>((-0.7*(x-rx))), 'ode': Matrix<SX>(rx)}, explicit ({'rxf': Matrix<SX>((rx+(7.16617*x)))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>((x*t))}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rxf': Matrix<SX>((rx+(x*((exp((tstart-tstart))*(tstart-1))-(tstart-1)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>((x*t))}, explicit ({'rxf': Matrix<SX>((rx+(x*((exp((tstart-tstart))*(tstart-1))-(tstart-1)))))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'alg': Matrix<SX>((-0.8*(x-x))), 'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t), 'rz': Matrix<SX>(rx)} => {'alg': Matrix<SX>((-0.7*((x*t)-rx))), 'ode': Matrix<SX>(rx)}, explicit ({'rxf': Matrix<SX>((rx+(11.416*x)))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>((rx*t))}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rxf': Matrix<SX>((rx*exp((((tstart*tstart)/2)-((tstart*tstart)/2)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>((rx*t))}, explicit ({'rxf': Matrix<SX>((rx*exp((((tstart*tstart)/2)-((tstart*tstart)/2)))))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'alg': Matrix<SX>((-0.8*(x-x))), 'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t), 'rz': Matrix<SX>(rx)} => {'alg': Matrix<SX>((-0.7*((rx*t)-rx))), 'ode': Matrix<SX>(rx)}, explicit ({'rxf': Matrix<SX>((13.8046*rx))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)}, {'quad': 0, 'ode': Matrix<SX>(rx)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': 0}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)} => {'quad': 0, 'ode': Matrix<SX>(rx)}, explicit ({'rqf': 0}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x)} => {'alg': Matrix<SX>((-0.8*(x-x))), 'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 'rz': Matrix<SX>(rx)} => {'quad': 0, 'ode': Matrix<SX>(rx), 'alg': Matrix<SX>((-0.7*(rx-rx)))}, explicit ({'rqf': Matrix<SX>(0)}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)}, {'quad': 1, 'ode': Matrix<SX>(rx)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': Matrix<SX>((tstart-tstart))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)} => {'quad': 1, 'ode': Matrix<SX>(rx)}, explicit ({'rqf': Matrix<SX>((tstart-tstart))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x)} => {'alg': Matrix<SX>((-0.8*(x-x))), 'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 'rz': Matrix<SX>(rx)} => {'quad': 1, 'ode': Matrix<SX>(rx), 'alg': Matrix<SX>((-0.7*(rx-rx)))}, explicit ({'rqf': Matrix<SX>(2.1)}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)}, {'quad': Matrix<SX>(rx), 'ode': Matrix<SX>(rx)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': Matrix<SX>((rx*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)} => {'quad': Matrix<SX>(rx), 'ode': Matrix<SX>(rx)}, explicit ({'rqf': Matrix<SX>((rx*(exp((tstart-tstart))-1)))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x)} => {'alg': Matrix<SX>((-0.8*(x-x))), 'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 'rz': Matrix<SX>(rx)} => {'quad': Matrix<SX>(rx), 'ode': Matrix<SX>(rx), 'alg': Matrix<SX>((-0.7*(rx-rx)))}, explicit ({'rqf': Matrix<SX>((7.16617*rx))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)}, {'quad': Matrix<SX>(x), 'ode': Matrix<SX>(rx)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': Matrix<SX>((x*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx)} => {'quad': Matrix<SX>(x), 'ode': Matrix<SX>(rx)}, explicit ({'rqf': Matrix<SX>((x*(exp((tstart-tstart))-1)))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x)} => {'alg': Matrix<SX>((-0.8*(x-x))), 'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 'rz': Matrix<SX>(rx)} => {'quad': Matrix<SX>(x), 'ode': Matrix<SX>(rx), 'alg': Matrix<SX>((-0.7*(rx-rx)))}, explicit ({'rqf': Matrix<SX>((7.16617*x))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)}, {'quad': Matrix<SX>(t), 'ode': Matrix<SX>(rx)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': Matrix<SX>((((tstart*tstart)/2)-((tstart*tstart)/2)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)} => {'quad': Matrix<SX>(t), 'ode': Matrix<SX>(rx)}, explicit ({'rqf': Matrix<SX>((((tstart*tstart)/2)-((tstart*tstart)/2)))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'alg': Matrix<SX>((-0.8*(x-x))), 'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t), 'rz': Matrix<SX>(rx)} => {'quad': Matrix<SX>(t), 'ode': Matrix<SX>(rx), 'alg': Matrix<SX>((-0.7*(rx-rx)))}, explicit ({'rqf': Matrix<SX>(2.625)}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)}, {'quad': Matrix<SX>((x*t)), 'ode': Matrix<SX>(rx)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': Matrix<SX>((x*((exp((tstart-tstart))*(tstart-1))-(tstart-1))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)} => {'quad': Matrix<SX>((x*t)), 'ode': Matrix<SX>(rx)}, explicit ({'rqf': Matrix<SX>((x*((exp((tstart-tstart))*(tstart-1))-(tstart-1))))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'alg': Matrix<SX>((-0.8*(x-x))), 'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t), 'rz': Matrix<SX>(rx)} => {'quad': Matrix<SX>((x*t)), 'ode': Matrix<SX>(rx), 'alg': Matrix<SX>((-0.7*(rx-rx)))}, explicit ({'rqf': Matrix<SX>((11.416*x))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)}, {'quad': Matrix<SX>((rx*t)), 'ode': Matrix<SX>(rx)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': Matrix<SX>((rx*((exp((tstart-tstart))*(tstart+1))-(tstart+1))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)} => {'quad': Matrix<SX>((rx*t)), 'ode': Matrix<SX>(rx)}, explicit ({'rqf': Matrix<SX>((rx*((exp((tstart-tstart))*(tstart+1))-(tstart+1))))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'alg': Matrix<SX>((-0.8*(x-x))), 'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t), 'rz': Matrix<SX>(rx)} => {'quad': Matrix<SX>((rx*t)), 'ode': Matrix<SX>(rx), 'alg': Matrix<SX>((-0.7*(rx-rx)))}, explicit ({'rqf': Matrix<SX>((6.4994*rx))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 'p': Matrix<SX>(p)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 'p': Matrix<SX>(p)}, {'quad': Matrix<SX>(p), 'ode': Matrix<SX>(rx)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': Matrix<SX>((p*(tstart-tstart)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x), 'p': Matrix<SX>(p)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 'p': Matrix<SX>(p)} => {'quad': Matrix<SX>(p), 'ode': Matrix<SX>(rx)}, explicit ({'rqf': Matrix<SX>((p*(tstart-tstart)))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'p': Matrix<SX>(p)} => {'alg': Matrix<SX>((-0.8*(x-x))), 'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 'rz': Matrix<SX>(rx), 'p': Matrix<SX>(p)} => {'quad': Matrix<SX>(p), 'ode': Matrix<SX>(rx), 'alg': Matrix<SX>((-0.7*(rx-rx)))}, explicit ({'rqf': Matrix<SX>((2.1*p))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 'p': Matrix<SX>(p)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx': Matrix<SX>(rx), 'p': Matrix<SX>(p)}, {'quad': Matrix<SX>(rp), 'ode': Matrix<SX>(rx)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': Matrix<SX>((rp*(tstart-tstart)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x), 'p': Matrix<SX>(p)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx': Matrix<SX>(rx), 'p': Matrix<SX>(p)} => {'quad': Matrix<SX>(rp), 'ode': Matrix<SX>(rx)}, explicit ({'rqf': Matrix<SX>((rp*(tstart-tstart)))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'p': Matrix<SX>(p)} => {'alg': Matrix<SX>((-0.8*(x-x))), 'ode': Matrix<SX>(x)}, {'rp': Matrix<SX>(rp), 'rx': Matrix<SX>(rx), 'rz': Matrix<SX>(rx), 'p': Matrix<SX>(p), 'x': Matrix<SX>(x), 'z': Matrix<SX>(x)} => {'quad': Matrix<SX>(rp), 'ode': Matrix<SX>(rx), 'alg': Matrix<SX>((-0.7*(rx-rx)))}, explicit ({'rqf': Matrix<SX>((2.1*rp))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>((rx*t))}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rxf': Matrix<SX>((rx*exp((((tstart*tstart)/2)-((tstart*tstart)/2)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>((rx*t))}, explicit ({'rxf': Matrix<SX>((rx*exp((((tstart*tstart)/2)-((tstart*tstart)/2)))))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'alg': Matrix<SX>((-0.8*(x-x))), 'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t), 'rz': Matrix<SX>(rx)} => {'alg': Matrix<SX>((-0.7*((rx*t)-rx))), 'ode': Matrix<SX>(rx)}, explicit ({'rxf': Matrix<SX>((13.8046*rx))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>(x), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)}, {'ode': Matrix<SX>((x*t))}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rxf': Matrix<SX>((rx+(x*((exp((tstart-tstart))*(tstart-1))-(tstart-1)))))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t)} => {'ode': Matrix<SX>((x*t))}, explicit ({'rxf': Matrix<SX>((rx+(x*((exp((tstart-tstart))*(tstart-1))-(tstart-1)))))}) tstart = 0.200000
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 't': Matrix<SX>(t)} => {'alg': Matrix<SX>((-0.8*(x-x))), 'ode': Matrix<SX>(x)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(x), 'rx': Matrix<SX>(rx), 't': Matrix<SX>(t), 'rz': Matrix<SX>(rx)} => {'alg': Matrix<SX>((-0.7*((x*t)-rx))), 'ode': Matrix<SX>(rx)}, explicit ({'rxf': Matrix<SX>((rx+(11.416*x)))}) tstart = 0.200000
(['dae'], {'x': Matrix<SX>(x), 'z': Matrix<SX>(z)}, {'alg': Matrix<SX>((-0.8*(z-x))), 'ode': Matrix<SX>(z), 'quad': Matrix<SX>(z)}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'qf': Matrix<SX>((x*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(z)} => {'alg': Matrix<SX>((-0.8*(z-x))), 'ode': Matrix<SX>(z), 'quad': Matrix<SX>(z)}, {} => {}, explicit ({'qf': Matrix<SX>((x*(exp((tstart-tstart))-1)))}) tstart = 0.200000
(['dae'], {'x': Matrix<SX>(x), 'z': Matrix<SX>(z)}, {'alg': Matrix<SX>((-0.8*(z-x))), 'ode': Matrix<SX>(z)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(z), 'rx': Matrix<SX>(rx), 'rz': Matrix<SX>(rz)}, {'alg': Matrix<SX>((-0.7*(rz-rx))), 'ode': Matrix<SX>(rz), 'quad': Matrix<SX>(rz)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': Matrix<SX>((rx*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(z)} => {'alg': Matrix<SX>((-0.8*(z-x))), 'ode': Matrix<SX>(z)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(z), 'rx': Matrix<SX>(rx), 'rz': Matrix<SX>(rz)} => {'alg': Matrix<SX>((-0.7*(rz-rx))), 'ode': Matrix<SX>(rz), 'quad': Matrix<SX>(rz)}, explicit ({'rqf': Matrix<SX>((rx*(exp((tstart-tstart))-1)))}) tstart = 0.200000
(['dae'], {'x': Matrix<SX>(x), 'z': Matrix<SX>(z)}, {'alg': Matrix<SX>((-0.8*(z-x))), 'ode': Matrix<SX>(z)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(z), 'rx': Matrix<SX>(rx), 'rz': Matrix<SX>(rz)}, {'alg': Matrix<SX>((-0.7*(rz-rx))), 'ode': Matrix<SX>(rz), 'quad': Matrix<SX>(z)}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>(x), 'rp': Matrix<SX>(rp), 'rx0': Matrix<SX>(rx)}, {'rqf': Matrix<SX>((x*(exp((tstart-tstart))-1)))}, {'p': 2, 'x0': 7.1, 'rp': 0.127, 'rx0': 0.13}, (0.2, 2.3))
IdasIntegrator: {'x': Matrix<SX>(x), 'z': Matrix<SX>(z)} => {'alg': Matrix<SX>((-0.8*(z-x))), 'ode': Matrix<SX>(z)}, {'x': Matrix<SX>(x), 'z': Matrix<SX>(z), 'rx': Matrix<SX>(rx), 'rz': Matrix<SX>(rz)} => {'alg': Matrix<SX>((-0.7*(rz-rx))), 'ode': Matrix<SX>(rz), 'quad': Matrix<SX>(z)}, explicit ({'rqf': Matrix<SX>((x*(exp((tstart-tstart))-1)))}) tstart = 0.200000
(['ode'], {'x': Matrix<SX>([y_0,y_1]), 'p': Matrix<SX>(p)}, {'ode': Matrix<SX>([y_1,(p+(y_1*y_1))])}, {}, {}, {'p': Matrix<SX>(p), 'x0': Matrix<SX>([y_0,y_1])}, {'xf': Matrix<SX>([((((2*y_0)-log((((y_1*y_1)/p)+1)))/2)-log(cos((atan((y_1/sqrt(p)))+(sqrt(p)*(tstart-tstart)))))),(sqrt(p)*tan((atan((y_1/sqrt(p)))+(sqrt(p)*(tstart-tstart)))))])}, {'p': 1.13, 'x0': array([ 1. ,  0.1])}, (0, 0.4))
IdasIntegrator: {'x': Matrix<SX>([y_0,y_1]), 'p': Matrix<SX>(p)} => {'ode': Matrix<SX>([y_1,(p+(y_1*y_1))])}, {} => {}, explicit ({'xf': Matrix<SX>([((((2*y_0)-log((((y_1*y_1)/p)+1)))/2)-log(cos((atan((y_1/sqrt(p)))+(sqrt(p)*(tstart-tstart)))))),(sqrt(p)*tan((atan((y_1/sqrt(p)))+(sqrt(p)*(tstart-tstart)))))])}) tstart = 0.000000
IdasIntegrator: {'x': Matrix<SX>([y_0,y_1]), 'z': Matrix<SX>([x_0,x_1]), 'p': Matrix<SX>(p)} => {'alg': Matrix<SX>([(-0.8*(y_1-x_0)),(-0.8*((p+(y_1*y_1))-x_1))]), 'ode': Matrix<SX>([x_0,x_1])}, {} => {}, explicit ({'xf': Matrix<SX>([((((2*y_0)-log((((y_1*y_1)/p)+1)))/2)-log(cos((atan((y_1/sqrt(p)))+(0.4*sqrt(p)))))),(sqrt(p)*tan((atan((y_1/sqrt(p)))+(0.4*sqrt(p)))))])}) tstart = 0.000000
CollocationIntegrator


==============================
10. simulator.py
In python, simulator.py failed:
==============================
returncode:  -11
ControlSimulator: inputs
CVodes integration: outputs
Simulator inputs
Simulator: outputs
Forward sensitivities

.....
==============================
11. typemaps_futurediv.py
12. matrix.py
In python, matrix.py failed:
==============================
returncode:  -11
IMatrix IMatrix index
IMatrix IMatrix index assignment
IMatrix combined with slice
IMatrix combined with slice assignment
IMatrix
IMatrix operations
blkdiag
List of list constructor
Determinant

..........
==============================
13. ocp.py
In python, ocp.py failed:
==============================
returncode:  -11
CasADi multiple shooting class: simple example


==============================
14. mx.py
In python, mx.py failed:
==============================
returncode:  -11
IMatrix IMatrix index
IMatrix combined with slice
MX constructor
MXFunction single input, single output
MX(1,1) unary operation, jacobian
SXMatrix(1,1) unary operation, jacobian
MX(3,1) unary operation, jacobian
:MX unary operations, jacobian:sqrt
:MX unary operations, jacobian:sqrt
:MX unary operations, jacobian:sin
:MX unary operations, jacobian:sin
:MX unary operations, jacobian:cos
:MX unary operations, jacobian:cos
:MX unary operations, jacobian:tan
:MX unary operations, jacobian:tan
:MX unary operations, jacobian:arctan
:MX unary operations, jacobian:arctan
:MX unary operations, jacobian:arcsin
:MX unary operations, jacobian:arcsin
:MX unary operations, jacobian:arccos
:MX unary operations, jacobian:arccos
:MX unary operations, jacobian:exp
:MX unary operations, jacobian:exp
:MX unary operations, jacobian:log
:MX unary operations, jacobian:log
:MX unary operations, jacobian:x^0
:MX unary operations, jacobian:x^0
:MX unary operations, jacobian:^1
:MX unary operations, jacobian:^1
:MX unary operations, jacobian:^-2
:MX unary operations, jacobian:^-2
:MX unary operations, jacobian:^0.3
:MX unary operations, jacobian:^0.3
:MX unary operations, jacobian:sqrt
:MX unary operations, jacobian:sqrt
:MX unary operations, jacobian:sin
:MX unary operations, jacobian:sin
:MX unary operations, jacobian:cos
:MX unary operations, jacobian:cos
:MX unary operations, jacobian:tan
:MX unary operations, jacobian:tan
:MX unary operations, jacobian:arctan
:MX unary operations, jacobian:arctan
:MX unary operations, jacobian:arcsin
:MX unary operations, jacobian:arcsin
:MX unary operations, jacobian:arccos
:MX unary operations, jacobian:arccos
:MX unary operations, jacobian:exp
:MX unary operations, jacobian:exp
:MX unary operations, jacobian:log
:MX unary operations, jacobian:log
:MX unary operations, jacobian:x^0
:MX unary operations, jacobian:x^0
:MX unary operations, jacobian:^1
:MX unary operations, jacobian:^1
:MX unary operations, jacobian:^-2
:MX unary operations, jacobian:^-2
:MX unary operations, jacobian:^0.3
:MX unary operations, jacobian:^0.3
MX unary operations, sparse
:MX:sqrt
:MX:sqrt
:MX:sin
:MX:sin
:MX:cos
:MX:cos
:MX:tan
:MX:tan
:MX:arctan
:MX:arctan
:MX:arcsin
:MX:arcsin
:MX:arccos
:MX:arccos
:MX:exp
:MX:exp
:MX:log
:MX:log
:MX:x^0
:MX:x^0
:MX:^1
:MX:^1
:MX:^-2
:MX:^-2
:MX:^0.3
:MX:^0.3
:MX:floor
:MX:floor
:MX:ceil
:MX:ceil
Test some dense algebraic properties of matrices
Test some sparse algebraic properties of matrices
Test some sparse algebraic properties of matrices
MX binary operations
:MX:Matrix+Matrix
:MX:Matrix+Matrix
:MX:Matrix-Matrix
:MX:Matrix-Matrix
:MX:Matrix*Matrix
:MX:Matrix*Matrix
:MX:mul(Matrix,Matrix.T)
:MX:mul(Matrix,Matrix.T)
SXMatrix binary operations
:MX:Matrix+Matrix
:MX:Matrix+Matrix
:MX:Matrix-Matrix
:MX:Matrix-Matrix
:MX:Matrix*Matrix
:MX:Matrix*Matrix
:MX:mul(Matrix,Matrix.T)
:MX:mul(Matrix,Matrix.T)
bool
compositions of flatten, trans, reshape with vertcat
compositions of flatten, trans, reshape with horzcat
compositions of flatten, trans, reshape with vertcat
compositions of horzcat + vertcat
mapping jac

....../home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py:215: RuntimeWarning: divide by zero encountered in log
  frx=fr(x0)
mx.py:100: RuntimeWarning: divide by zero encountered in power
  self.pool.append(lambda x: x[0]**(-2),lambda x : x**(-2),"^-2")
...........
==============================
15. nlp.py
In python, nlp.py failed:
==============================
returncode:  -11
Will test IpoptSolver
Will test SQPMethod
trivial <class 'casadi.casadi.IpoptSolver'>

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
 Ipopt is released as open source code under the Eclipse Public License (EPL).
         For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
trivial <class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               1
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         1
Number of nonzeros in Lagrangian Hessian:          1

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 2.00e+00 0.00e+00      -  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        1
Number of nonzeros in Lagrangian Hessian.............:        1

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 1.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.8367347e+00 0.00e+00 3.60e-02  -1.0 1.43e+00    -  8.74e-01 1.00e+00f  1
   2 -1.9992385e+00 0.00e+00 2.78e-17  -1.0 5.32e-01    -  1.00e+00 1.00e+00f  1
   3 -1.9999981e+00 0.00e+00 4.68e-17  -1.7 3.71e-02    -  1.00e+00 1.00e+00f  1
   4 -2.0000000e+00 0.00e+00 3.74e-17  -3.8 1.93e-03    -  1.00e+00 1.00e+00f  1
   5 -2.0000000e+00 0.00e+00 3.20e-17  -5.7 1.42e-05    -  1.00e+00 1.00e+00f  1
   6 -2.0000000e+00 0.00e+00 1.18e-17  -8.6 1.54e-07    -  1.00e+00 1.00e+00f  1
   7 -2.0000000e+00 0.00e+00 1.75e-17 -12.9 2.09e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -2.0000000000000000e+00   -2.0000000000000000e+00
Dual infeasibility......:   1.7512659663641619e-17    1.7512659663641619e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544309367384073e-13    1.2544309367384073e-13
Overall NLP error.......:   1.2544309367384073e-13    1.2544309367384073e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   1  3.600000e-01 0.00e+00 1.20e+00 2.00e+00      -  2 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        1
Number of nonzeros in Lagrangian Hessian.............:        1

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 6.00e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.5010870e-01 0.00e+00 5.48e-03  -1.0 5.01e-01    -  9.45e-01 1.00e+00f  1
   2 -3.5999863e-01 0.00e+00 4.34e-17  -1.0 1.01e-01    -  1.00e+00 1.00e+00f  1
   3 -3.6000000e-01 0.00e+00 1.01e-16  -2.5 1.11e-03    -  1.00e+00 1.00e+00f  1
   4 -3.6000000e-01 0.00e+00 1.02e-17  -3.8 5.64e-05    -  1.00e+00 1.00e+00f  1
   5 -3.6000000e-01 0.00e+00 5.72e-17  -5.7 3.00e-06    -  1.00e+00 1.00e+00f  1
   6 -3.6000000e-01 0.00e+00 4.01e-18  -8.6 3.72e-08    -  1.00e+00 1.00e+00f  1
   7 -3.6000000e-01 0.00e+00 3.86e-17 -12.9 5.06e-11    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -3.5999999999998994e-01   -3.5999999999998994e-01
Dual infeasibility......:   3.8615521723972523e-17    3.8615521723972523e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544304235769161e-13    1.2544304235769161e-13
Overall NLP error.......:   1.2544304235769161e-13    1.2544304235769161e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2  6.520428e-30 0.00e+00 3.86e-17 6.00e-01      -  1 

CasADi::SQPMethod: Convergence achieved after 2 iterations.
trivial <class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
trivial <class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               1
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         1
Number of nonzeros in Lagrangian Hessian:          1

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 2.00e+00 0.00e+00      -  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        1
Number of nonzeros in Lagrangian Hessian.............:        1

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 1.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.8367347e+00 0.00e+00 3.60e-02  -1.0 1.43e+00    -  8.74e-01 1.00e+00f  1
   2 -1.9992385e+00 0.00e+00 2.78e-17  -1.0 5.32e-01    -  1.00e+00 1.00e+00f  1
   3 -1.9999981e+00 0.00e+00 4.68e-17  -1.7 3.71e-02    -  1.00e+00 1.00e+00f  1
   4 -2.0000000e+00 0.00e+00 3.74e-17  -3.8 1.93e-03    -  1.00e+00 1.00e+00f  1
   5 -2.0000000e+00 0.00e+00 3.20e-17  -5.7 1.42e-05    -  1.00e+00 1.00e+00f  1
   6 -2.0000000e+00 0.00e+00 1.18e-17  -8.6 1.54e-07    -  1.00e+00 1.00e+00f  1
   7 -2.0000000e+00 0.00e+00 1.75e-17 -12.9 2.09e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -2.0000000000000000e+00   -2.0000000000000000e+00
Dual infeasibility......:   1.7512659663641619e-17    1.7512659663641619e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544309367384073e-13    1.2544309367384073e-13
Overall NLP error.......:   1.2544309367384073e-13    1.2544309367384073e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   1  3.600000e-01 0.00e+00 1.20e+00 2.00e+00      -  2 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        1
Number of nonzeros in Lagrangian Hessian.............:        1

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 6.00e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.5010870e-01 0.00e+00 5.48e-03  -1.0 5.01e-01    -  9.45e-01 1.00e+00f  1
   2 -3.5999863e-01 0.00e+00 4.34e-17  -1.0 1.01e-01    -  1.00e+00 1.00e+00f  1
   3 -3.6000000e-01 0.00e+00 1.01e-16  -2.5 1.11e-03    -  1.00e+00 1.00e+00f  1
   4 -3.6000000e-01 0.00e+00 1.02e-17  -3.8 5.64e-05    -  1.00e+00 1.00e+00f  1
   5 -3.6000000e-01 0.00e+00 5.72e-17  -5.7 3.00e-06    -  1.00e+00 1.00e+00f  1
   6 -3.6000000e-01 0.00e+00 4.01e-18  -8.6 3.72e-08    -  1.00e+00 1.00e+00f  1
   7 -3.6000000e-01 0.00e+00 3.86e-17 -12.9 5.06e-11    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -3.5999999999998994e-01   -3.5999999999998994e-01
Dual infeasibility......:   3.8615521723972523e-17    3.8615521723972523e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544304235769161e-13    1.2544304235769161e-13
Overall NLP error.......:   1.2544304235769161e-13    1.2544304235769161e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0.01 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2  6.520428e-30 0.00e+00 3.86e-17 6.00e-01      -  1 

CasADi::SQPMethod: Convergence achieved after 2 iterations.
trivial, overconstrained
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               1
Number of constraints:                             3
Number of nonzeros in constraint Jacobian:         3
Number of nonzeros in Lagrangian Hessian:          1

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 2.00e+00 0.00e+00      -  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        3
Number of nonzeros in Lagrangian Hessian.............:        1

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        3
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 5.00e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.6049383e+00 0.00e+00 2.24e-02  -1.0 1.11e+00    -  8.99e-01 1.00e+00f  1
   2 -1.9961684e+00 0.00e+00 1.42e-16  -1.0 8.01e-01    -  1.00e+00 1.00e+00f  1
   3 -1.9999892e+00 0.00e+00 1.07e-16  -1.7 8.29e-02    -  1.00e+00 1.00e+00f  1
   4 -2.0000000e+00 0.00e+00 1.93e-17  -3.8 4.61e-03    -  1.00e+00 1.00e+00f  1
   5 -2.0000000e+00 0.00e+00 1.02e-16  -5.7 3.36e-05    -  1.00e+00 1.00e+00f  1
   6 -2.0000000e+00 0.00e+00 9.55e-17  -8.6 3.08e-07    -  1.00e+00 1.00e+00f  1
   7 -2.0000000e+00 0.00e+00 3.51e-17 -12.9 4.18e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -2.0000000000000000e+00   -2.0000000000000000e+00
Dual infeasibility......:   3.5072566229511041e-17    3.5072566229511041e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544315909390200e-13    1.2544315909390200e-13
Overall NLP error.......:   1.2544315909390200e-13    1.2544315909390200e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   1  3.600000e-01 0.00e+00 1.20e+00 2.00e+00      -  2 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        3
Number of nonzeros in Lagrangian Hessian.............:        1

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        3
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 3.00e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.3111187e-01 0.00e+00 4.03e-03  -1.0 4.30e-01    -  9.53e-01 1.00e+00f  1
   2 -3.5999532e-01 0.00e+00 1.06e-16  -1.7 1.68e-01    -  1.00e+00 1.00e+00f  1
   3 -3.5999999e-01 0.00e+00 4.38e-17  -2.5 2.28e-03    -  1.00e+00 1.00e+00f  1
   4 -3.6000000e-01 0.00e+00 9.99e-17  -3.8 1.06e-04    -  1.00e+00 1.00e+00f  1
   5 -3.6000000e-01 0.00e+00 4.12e-17  -5.7 6.01e-06    -  1.00e+00 1.00e+00f  1
   6 -3.6000000e-01 0.00e+00 1.07e-16  -8.6 7.45e-08    -  1.00e+00 1.00e+00f  1
   7 -3.6000000e-01 0.00e+00 7.72e-17 -12.9 1.01e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -3.5999999999998006e-01   -3.5999999999998006e-01
Dual infeasibility......:   7.7220585196665384e-17    7.7220585196665384e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544305645315959e-13    1.2544305645315959e-13
Overall NLP error.......:   1.2544305645315959e-13    1.2544305645315959e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2  2.608171e-29 0.00e+00 7.72e-17 6.00e-01      -  1 

CasADi::SQPMethod: Convergence achieved after 2 iterations.
trivial2, overconstrained
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               1
Number of constraints:                             3
Number of nonzeros in constraint Jacobian:         3
Number of nonzeros in Lagrangian Hessian:          1

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 2.00e+00 0.00e+00      -  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        3
Number of nonzeros in Lagrangian Hessian.............:        1

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        3
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 5.71e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.3194445e+00 0.00e+00 4.80e-02  -1.0 1.67e+00    -  8.56e-01 1.00e+00f  1
   2 -1.9721179e+00 0.00e+00 1.25e-16  -1.0 1.86e+00    -  1.00e+00 1.00e+00f  1
   3 -1.9998177e+00 0.00e+00 2.34e-17  -1.7 4.34e-01    -  1.00e+00 1.00e+00f  1
   4 -1.9999995e+00 0.00e+00 2.60e-18  -2.5 3.62e-02    -  1.00e+00 1.00e+00f  1
   5 -2.0000000e+00 0.00e+00 3.42e-17  -3.8 1.94e-03    -  1.00e+00 1.00e+00f  1
   6 -2.0000000e+00 0.00e+00 8.85e-17  -5.7 9.48e-05    -  1.00e+00 1.00e+00f  1
   7 -2.0000000e+00 0.00e+00 9.43e-17  -8.6 1.17e-06    -  1.00e+00 1.00e+00f  1
   8 -2.0000000e+00 0.00e+00 5.07e-17 -12.9 1.58e-09    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -2.0000000000000000e+00   -2.0000000000000000e+00
Dual infeasibility......:   5.0742885831741792e-17    5.0742885831741792e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544368882048487e-13    1.2544368882048487e-13
Overall NLP error.......:   1.2544368882048487e-13    1.2544368882048487e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 9
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   1  3.600000e-01 0.00e+00 1.20e+00 2.00e+00      -  2 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        3
Number of nonzeros in Lagrangian Hessian.............:        1

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        3
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 3.43e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -2.9702180e-01 0.00e+00 1.34e-02  -1.0 6.98e-01    -  9.10e-01 1.00e+00f  1
   2 -3.5998375e-01 0.00e+00 2.08e-17  -1.0 4.94e-01    -  1.00e+00 1.00e+00f  1
   3 -3.5999997e-01 0.00e+00 8.67e-17  -2.5 8.40e-03    -  1.00e+00 1.00e+00f  1
   4 -3.6000000e-01 0.00e+00 2.37e-17  -3.8 3.14e-04    -  1.00e+00 1.00e+00f  1
   5 -3.6000000e-01 0.00e+00 7.12e-17  -5.7 2.14e-05    -  1.00e+00 1.00e+00f  1
   6 -3.6000000e-01 0.00e+00 6.70e-18  -8.6 2.65e-07    -  1.00e+00 1.00e+00f  1
   7 -3.6000000e-01 0.00e+00 7.06e-17 -12.9 3.61e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -3.5999999999996229e-01   -3.5999999999996229e-01
Dual infeasibility......:   7.0649141477391159e-17    7.0649141477391159e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544314125111483e-13    1.2544314125111483e-13
Overall NLP error.......:   1.2544314125111483e-13    1.2544314125111483e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2  8.087057e-29 0.00e+00 7.06e-17 6.00e-01      -  1 

CasADi::SQPMethod: Convergence achieved after 2 iterations.
trivial , overconstrained, using MX
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               1
Number of constraints:                             3
Number of nonzeros in constraint Jacobian:         3
Number of nonzeros in Lagrangian Hessian:          1

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 2.00e+00 0.00e+00      -  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        3
Number of nonzeros in Lagrangian Hessian.............:        1

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        3
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 2.67e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -5.3061225e-01 0.00e+00 2.37e-02  -1.0 1.14e+00    -  8.97e-01 1.00e+00f  1
   2 -1.7295318e+00 0.00e+00 4.11e-03  -1.0 3.92e+00    -  9.61e-01 1.00e+00f  1
   3 -1.9663162e+00 0.00e+00 9.37e-17  -1.7 1.90e+00    -  1.00e+00 1.00e+00f  1
   4 -1.9980465e+00 0.00e+00 6.74e-17  -2.5 7.88e-01    -  1.00e+00 1.00e+00f  1
   5 -1.9999819e+00 0.00e+00 3.85e-17  -3.8 2.26e-01    -  1.00e+00 1.00e+00f  1
   6 -1.9999999e+00 0.00e+00 2.24e-19  -3.8 2.23e-02    -  1.00e+00 1.00e+00f  1
   7 -2.0000000e+00 0.00e+00 6.54e-17  -5.7 1.76e-03    -  1.00e+00 1.00e+00f  1
   8 -2.0000000e+00 0.00e+00 9.38e-17  -8.6 2.04e-05    -  1.00e+00 1.00e+00f  1
   9 -2.0000000e+00 0.00e+00 8.19e-17 -12.9 2.60e-08    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 9

                                   (scaled)                 (unscaled)
Objective...............:  -2.0000000000000000e+00   -2.0000000000000000e+00
Dual infeasibility......:   8.1947763501180145e-17    8.1947763501180145e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2547584021987503e-13    1.2547584021987503e-13
Overall NLP error.......:   1.2547584021987503e-13    1.2547584021987503e-13


Number of objective function evaluations             = 10
Number of objective gradient evaluations             = 10
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 10
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.008
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   1  3.600000e-01 0.00e+00 1.20e+00 2.00e+00      -  2 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        3
Number of nonzeros in Lagrangian Hessian.............:        1

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        3
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        3
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 1.60e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.3303895e-01 0.00e+00 1.57e-02  -1.0 4.94e-01    -  8.92e-01 1.00e+00f  1
   2 -3.5816689e-01 0.00e+00 4.16e-17  -1.0 1.73e+00    -  1.00e+00 1.00e+00f  1
   3 -3.5997820e-01 0.00e+00 7.46e-17  -1.7 1.90e-01    -  1.00e+00 1.00e+00f  1
   4 -3.5999999e-01 0.00e+00 3.04e-17  -3.8 1.83e-02    -  1.00e+00 1.00e+00f  1
   5 -3.6000000e-01 0.00e+00 8.74e-17  -5.7 3.52e-04    -  1.00e+00 1.00e+00h  1
   6 -3.6000000e-01 0.00e+00 6.99e-17  -8.6 2.54e-06    -  1.00e+00 1.00e+00h  1
   7 -3.6000000e-01 0.00e+00 1.03e-16 -12.9 3.42e-09    -  1.00e+00 1.00e+00h  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -3.5999999999969023e-01   -3.5999999999969023e-01
Dual infeasibility......:   1.0321554273158485e-16    1.0321554273158485e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544445758426701e-13    1.2544445758426701e-13
Overall NLP error.......:   1.2544445758426701e-13    1.2544445758426701e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2  1.827014e-27 0.00e+00 1.03e-16 6.00e-01      -  1 

CasADi::SQPMethod: Convergence achieved after 2 iterations.
degenerate optimization IPOPT
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               2
Number of constraints:                             2
Number of nonzeros in constraint Jacobian:         3
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  0.000000e+00 3.00e+00 0.00e+00 0.00e+00      -  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        3
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        2
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 3.00e+00 0.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  9.0000000e+00 0.00e+00 1.40e-01  -1.0 3.00e+00    -  7.67e-01 1.00e+00h  1

Number of Iterations....: 1

                                   (scaled)                 (unscaled)
Objective...............:   9.0000000000000000e+00    9.0000000000000000e+00
Dual infeasibility......:   0.0000000000000000e+00    0.0000000000000000e+00
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   0.0000000000000000e+00    0.0000000000000000e+00
Overall NLP error.......:   0.0000000000000000e+00    0.0000000000000000e+00


Number of objective function evaluations             = 2
Number of objective gradient evaluations             = 2
Number of equality constraint evaluations            = 2
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 1
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   1  0.000000e+00 0.00e+00 6.00e+00 6.00e+00      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        3
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        2
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 0.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0

Number of Iterations....: 0

                                   (scaled)                 (unscaled)
Objective...............:   0.0000000000000000e+00    0.0000000000000000e+00
Dual infeasibility......:   0.0000000000000000e+00    0.0000000000000000e+00
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   0.0000000000000000e+00    0.0000000000000000e+00
Overall NLP error.......:   0.0000000000000000e+00    0.0000000000000000e+00


Number of objective function evaluations             = 1
Number of objective gradient evaluations             = 1
Number of equality constraint evaluations            = 1
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 1
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2  0.000000e+00 0.00e+00 0.00e+00 0.00e+00      -  1 

CasADi::SQPMethod: Convergence achieved after 2 iterations.
degenerate optimization IPOPT, overconstrained
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               2
Number of constraints:                             3
Number of nonzeros in constraint Jacobian:         5
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  0.000000e+00 3.00e+00 0.00e+00 0.00e+00      -  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        3
Number of nonzeros in inequality constraint Jacobian.:        2
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        2
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 3.00e+00 0.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  9.0000000e+00 0.00e+00 4.53e-01  -1.0 6.00e+00    -  6.23e-01 1.00e+00h  1

Number of Iterations....: 1

                                   (scaled)                 (unscaled)
Objective...............:   9.0000000000000000e+00    9.0000000000000000e+00
Dual infeasibility......:   0.0000000000000000e+00    0.0000000000000000e+00
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   0.0000000000000000e+00    0.0000000000000000e+00
Overall NLP error.......:   0.0000000000000000e+00    0.0000000000000000e+00


Number of objective function evaluations             = 2
Number of objective gradient evaluations             = 2
Number of equality constraint evaluations            = 2
Number of inequality constraint evaluations          = 2
Number of equality constraint Jacobian evaluations   = 1
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   1  0.000000e+00 0.00e+00 6.00e+00 6.00e+00      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        3
Number of nonzeros in inequality constraint Jacobian.:        2
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        2
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 0.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0

Number of Iterations....: 0

                                   (scaled)                 (unscaled)
Objective...............:   0.0000000000000000e+00    0.0000000000000000e+00
Dual infeasibility......:   0.0000000000000000e+00    0.0000000000000000e+00
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   0.0000000000000000e+00    0.0000000000000000e+00
Overall NLP error.......:   0.0000000000000000e+00    0.0000000000000000e+00


Number of objective function evaluations             = 1
Number of objective gradient evaluations             = 1
Number of equality constraint evaluations            = 1
Number of inequality constraint evaluations          = 1
Number of equality constraint Jacobian evaluations   = 1
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2  0.000000e+00 0.00e+00 0.00e+00 0.00e+00      -  1 

CasADi::SQPMethod: Convergence achieved after 2 iterations.
trivial IPOPT, infinity bounds
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               1
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         1
Number of nonzeros in Lagrangian Hessian:          1

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 2.00e+00 0.00e+00      -  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        1
Number of nonzeros in Lagrangian Hessian.............:        1

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        0
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 1.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -2.0000000e+00 0.00e+00 0.00e+00  -1.7 2.00e+00    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 1

                                   (scaled)                 (unscaled)
Objective...............:  -2.0000000000000000e+00   -2.0000000000000000e+00
Dual infeasibility......:   0.0000000000000000e+00    0.0000000000000000e+00
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   0.0000000000000000e+00    0.0000000000000000e+00
Overall NLP error.......:   0.0000000000000000e+00    0.0000000000000000e+00


Number of objective function evaluations             = 2
Number of objective gradient evaluations             = 2
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 2
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   1  3.600000e-01 0.00e+00 1.20e+00 2.00e+00      -  2 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        1
Number of nonzeros in Lagrangian Hessian.............:        1

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        0
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 6.00e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.6000000e-01 0.00e+00 0.00e+00  -1.7 6.00e-01    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 1

                                   (scaled)                 (unscaled)
Objective...............:  -3.6000000000000010e-01   -3.6000000000000010e-01
Dual infeasibility......:   0.0000000000000000e+00    0.0000000000000000e+00
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   0.0000000000000000e+00    0.0000000000000000e+00
Overall NLP error.......:   0.0000000000000000e+00    0.0000000000000000e+00


Number of objective function evaluations             = 2
Number of objective gradient evaluations             = 2
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 2
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2  0.000000e+00 0.00e+00 0.00e+00 6.00e-01      -  1 

CasADi::SQPMethod: Convergence achieved after 2 iterations.
trivial IPOPT, using MX
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               1
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         1
Number of nonzeros in Lagrangian Hessian:          1

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 2.00e+00 0.00e+00      -  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        1
Number of nonzeros in Lagrangian Hessian.............:        1

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 8.00e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.5000000e+00 0.00e+00 6.72e-02  -1.0 2.00e+00    -  8.32e-01 1.00e+00f  1
   2 -1.9831670e+00 0.00e+00 2.78e-17  -1.0 1.63e+00    -  1.00e+00 1.00e+00f  1
   3 -1.9999023e+00 0.00e+00 3.64e-17  -1.7 3.39e-01    -  1.00e+00 1.00e+00f  1
   4 -1.9999997e+00 0.00e+00 8.41e-17  -2.5 2.65e-02    -  1.00e+00 1.00e+00f  1
   5 -2.0000000e+00 0.00e+00 7.05e-18  -3.8 1.39e-03    -  1.00e+00 1.00e+00f  1
   6 -2.0000000e+00 0.00e+00 1.07e-16  -5.7 6.96e-05    -  1.00e+00 1.00e+00f  1
   7 -2.0000000e+00 0.00e+00 9.08e-17  -8.6 8.57e-07    -  1.00e+00 1.00e+00f  1
   8 -2.0000000e+00 0.00e+00 3.31e-17 -12.9 1.16e-09    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -2.0000000000000000e+00   -2.0000000000000000e+00
Dual infeasibility......:   3.3083730646310048e-17    3.3083730646310048e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544351428464851e-13    1.2544351428464851e-13
Overall NLP error.......:   1.2544351428464851e-13    1.2544351428464851e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 9
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   1  3.600000e-01 0.00e+00 1.20e+00 2.00e+00      -  2 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        1
Number of nonzeros in Lagrangian Hessian.............:        1

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 4.80e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.1723277e-01 0.00e+00 1.69e-02  -1.0 7.86e-01    -  8.99e-01 1.00e+00f  1
   2 -3.5999744e-01 0.00e+00 4.16e-17  -1.0 4.10e-01    -  1.00e+00 1.00e+00f  1
   3 -3.5999998e-01 0.00e+00 3.97e-17  -2.5 3.47e-03    -  1.00e+00 1.00e+00f  1
   4 -3.6000000e-01 0.00e+00 8.50e-17  -3.8 2.55e-04    -  1.00e+00 1.00e+00f  1
   5 -3.6000000e-01 0.00e+00 2.03e-17  -5.7 1.54e-05    -  1.00e+00 1.00e+00f  1
   6 -3.6000000e-01 0.00e+00 2.96e-18  -8.6 1.91e-07    -  1.00e+00 1.00e+00f  1
   7 -3.6000000e-01 0.00e+00 1.09e-16 -12.9 2.59e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -3.5999999999997218e-01   -3.5999999999997218e-01
Dual infeasibility......:   1.0923719427805490e-16    1.0923719427805490e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544310953204670e-13    1.2544310953204670e-13
Overall NLP error.......:   1.2544310953204670e-13    1.2544310953204670e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2  4.146450e-29 0.00e+00 1.09e-16 6.00e-01      -  1 

CasADi::SQPMethod: Convergence achieved after 2 iterations.
trivial IPOPT, no constraints
<class 'casadi.casadi.IpoptSolver'>
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        0

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  1.0000000e+00 0.00e+00 2.00e+00   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  4.4444445e-01 0.00e+00 1.62e+00  -5.0 1.67e+00    -  8.49e-01 1.00e+00f  1
   2  1.0294554e-04 0.00e+00 1.43e-02  -1.0 6.57e-01    -  9.53e-01 1.00e+00f  1
   3  4.1837062e-13 0.00e+00 2.42e-05  -3.3 1.01e-02    -  9.96e-01 1.00e+00f  1
   4  8.7456296e-24 0.00e+00 2.51e-08  -9.1 6.47e-07    -  9.99e-01 1.00e+00f  1
   5  3.8913290e-17 0.00e+00 2.44e-17  -6.2 6.24e-09    -  1.00e+00 1.00e+00f  1
   6  8.4323185e-23 0.00e+00 2.04e-17  -9.0 6.23e-09    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:   8.4323185147689726e-23    8.4323185147689726e-23
Dual infeasibility......:   2.0387037484116742e-17    2.0387037484116742e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   9.0909133587782574e-10    9.0909133587782574e-10
Overall NLP error.......:   9.0909133587782574e-10    9.0909133587782574e-10


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.008
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        0

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  1.0000000e+00 0.00e+00 2.00e+00   0.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  4.4444445e-01 0.00e+00 1.62e+00  -5.0 1.67e+00    -  8.49e-01 1.00e+00f  1
   2  1.0294554e-04 0.00e+00 1.43e-02  -1.0 6.57e-01    -  9.53e-01 1.00e+00f  1
   3  4.1837062e-13 0.00e+00 2.42e-05  -3.3 1.01e-02    -  9.96e-01 1.00e+00f  1
   4  8.7456296e-24 0.00e+00 2.51e-08  -9.1 6.47e-07    -  9.99e-01 1.00e+00f  1
   5  3.8913290e-17 0.00e+00 2.44e-17  -6.2 6.24e-09    -  1.00e+00 1.00e+00f  1
   6  8.4323185e-23 0.00e+00 2.04e-17  -9.0 6.23e-09    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:   8.4323185147689726e-23    8.4323185147689726e-23
Dual infeasibility......:   2.0387037484116742e-17    2.0387037484116742e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   9.0909133587782574e-10    9.0909133587782574e-10
Overall NLP error.......:   9.0909133587782574e-10    9.0909133587782574e-10


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 0
Total CPU secs in IPOPT (w/o function evaluations)   =      0.008
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
IPOPT min ||x||^2_2

CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.CasADi warning: "The SQP method is under development" issued  on line 42 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.
==============================
16. vectortools.py
17. fx.py
In python, fx.py failed:
==============================
returncode:  -11
MXFunctionSeed
Parallelizer
Parallelizer
MX parallel call

.CasADi warning: "OpenMP parallelization is not available, switching to serial mode. Recompile CasADi setting the option WITH_OPENMP to ON." issued  on line 58 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/fx/parallelizer_internal.cpp". 
.CasADi warning: "OpenMP parallelization is not available, switching to serial mode. Recompile CasADi setting the option WITH_OPENMP to ON." issued  on line 58 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/fx/parallelizer_internal.cpp". 
...
==============================
18. ad.py
In python, ad.py failed:
==============================
returncode:  -11
 forward Jacobian on SX. Input dense column, Output dense column
 reverse Jacobian on SX. Input dense column, Output dense column
 forward Jacobian on SX. Input dense column, Output sparse column
 reverse Jacobian on SX. Input dense column, Output sparse column
 forward Jacobian on SX. Input sparse column, Output dense column
 reverse Jacobian on SX. Input sparse column, Output dense column
 forward Jacobian on SX. Input sparse column, Output sparse column
 reverse Jacobian on SX. Input sparse column, Output sparse column
 forward Jacobian on SX. Input dense column, Output dense row
 reverse Jacobian on SX. Input dense column, Output dense row
 forward Jacobian on SX. Input dense column, Output sparse row
 reverse Jacobian on SX. Input dense column, Output sparse row
 forward Jacobian on SX. Input sparse column, Output dense row
 reverse Jacobian on SX. Input sparse column, Output dense row
 forward Jacobian on SX. Input sparse column, Output sparse row
 reverse Jacobian on SX. Input sparse column, Output sparse row
 forward Jacobian on SX. Input dense column, Output dense matrix
 reverse Jacobian on SX. Input dense column, Output dense matrix
 forward Jacobian on SX. Input dense column, Output sparse matrix
 reverse Jacobian on SX. Input dense column, Output sparse matrix
 forward Jacobian on SX. Input sparse column, Output dense matrix
 reverse Jacobian on SX. Input sparse column, Output dense matrix
 forward Jacobian on SX. Input sparse column, Output sparse matrix
 reverse Jacobian on SX. Input sparse column, Output sparse matrix
 forward Jacobian on SX. Input dense row, Output dense column
 reverse Jacobian on SX. Input dense row, Output dense column
 forward Jacobian on SX. Input dense row, Output sparse column
 reverse Jacobian on SX. Input dense row, Output sparse column
 forward Jacobian on SX. Input sparse row, Output dense column
 reverse Jacobian on SX. Input sparse row, Output dense column
 forward Jacobian on SX. Input sparse row, Output sparse column
 reverse Jacobian on SX. Input sparse row, Output sparse column
 forward Jacobian on SX. Input dense row, Output dense row
 reverse Jacobian on SX. Input dense row, Output dense row
 forward Jacobian on SX. Input dense row, Output sparse row
 reverse Jacobian on SX. Input dense row, Output sparse row
 forward Jacobian on SX. Input sparse row, Output dense row
 reverse Jacobian on SX. Input sparse row, Output dense row
 forward Jacobian on SX. Input sparse row, Output sparse row
 reverse Jacobian on SX. Input sparse row, Output sparse row
 forward Jacobian on SX. Input dense row, Output dense matrix
 reverse Jacobian on SX. Input dense row, Output dense matrix
 forward Jacobian on SX. Input dense row, Output sparse matrix
 reverse Jacobian on SX. Input dense row, Output sparse matrix
 forward Jacobian on SX. Input sparse row, Output dense matrix
 reverse Jacobian on SX. Input sparse row, Output dense matrix
 forward Jacobian on SX. Input sparse row, Output sparse matrix
 reverse Jacobian on SX. Input sparse row, Output sparse matrix
 forward Jacobian on SX. Input dense matrix, Output dense column
 reverse Jacobian on SX. Input dense matrix, Output dense column
 forward Jacobian on SX. Input dense matrix, Output sparse column
 reverse Jacobian on SX. Input dense matrix, Output sparse column
 forward Jacobian on SX. Input sparse matrix, Output dense column
 reverse Jacobian on SX. Input sparse matrix, Output dense column
 forward Jacobian on SX. Input sparse matrix, Output sparse column
 reverse Jacobian on SX. Input sparse matrix, Output sparse column
 forward Jacobian on SX. Input dense matrix, Output dense row
 reverse Jacobian on SX. Input dense matrix, Output dense row
 forward Jacobian on SX. Input dense matrix, Output sparse row
 reverse Jacobian on SX. Input dense matrix, Output sparse row
 forward Jacobian on SX. Input sparse matrix, Output dense row
 reverse Jacobian on SX. Input sparse matrix, Output dense row
 forward Jacobian on SX. Input sparse matrix, Output sparse row
 reverse Jacobian on SX. Input sparse matrix, Output sparse row
 forward Jacobian on SX. Input dense matrix, Output dense matrix
 reverse Jacobian on SX. Input dense matrix, Output dense matrix
 forward Jacobian on SX. Input dense matrix, Output sparse matrix
 reverse Jacobian on SX. Input dense matrix, Output sparse matrix
 forward Jacobian on SX. Input sparse matrix, Output dense matrix
 reverse Jacobian on SX. Input sparse matrix, Output dense matrix
 forward Jacobian on SX. Input sparse matrix, Output sparse matrix
 reverse Jacobian on SX. Input sparse matrix, Output sparse matrix
adj AD on MX. Input dense column, Output dense column
adj AD on MX. Input dense column, Output dense column
adj AD on MX. Input dense column, Output sparse column
adj AD on MX. Input dense column, Output sparse column
adj AD on MX. Input sparse column, Output dense column
adj AD on MX. Input sparse column, Output dense column
adj AD on MX. Input sparse column, Output sparse column
adj AD on MX. Input sparse column, Output sparse column
adj AD on MX. Input dense column, Output dense row
adj AD on MX. Input dense column, Output dense row
adj AD on MX. Input dense column, Output sparse row
adj AD on MX. Input dense column, Output sparse row
adj AD on MX. Input sparse column, Output dense row
adj AD on MX. Input sparse column, Output dense row
adj AD on MX. Input sparse column, Output sparse row
adj AD on MX. Input sparse column, Output sparse row
adj AD on MX. Input dense column, Output dense matrix
adj AD on MX. Input dense column, Output dense matrix
adj AD on MX. Input dense column, Output sparse matrix
adj AD on MX. Input dense column, Output sparse matrix
adj AD on MX. Input sparse column, Output dense matrix
adj AD on MX. Input sparse column, Output dense matrix
adj AD on MX. Input sparse column, Output sparse matrix
adj AD on MX. Input sparse column, Output sparse matrix
adj AD on MX. Input dense row, Output dense column
adj AD on MX. Input dense row, Output dense column
adj AD on MX. Input dense row, Output sparse column
adj AD on MX. Input dense row, Output sparse column
adj AD on MX. Input sparse row, Output dense column
adj AD on MX. Input sparse row, Output dense column
adj AD on MX. Input sparse row, Output sparse column
adj AD on MX. Input sparse row, Output sparse column
adj AD on MX. Input dense row, Output dense row
adj AD on MX. Input dense row, Output dense row
adj AD on MX. Input dense row, Output sparse row
adj AD on MX. Input dense row, Output sparse row
adj AD on MX. Input sparse row, Output dense row
adj AD on MX. Input sparse row, Output dense row
adj AD on MX. Input sparse row, Output sparse row
adj AD on MX. Input sparse row, Output sparse row
adj AD on MX. Input dense row, Output dense matrix
adj AD on MX. Input dense row, Output dense matrix
adj AD on MX. Input dense row, Output sparse matrix
adj AD on MX. Input dense row, Output sparse matrix
adj AD on MX. Input sparse row, Output dense matrix
adj AD on MX. Input sparse row, Output dense matrix
adj AD on MX. Input sparse row, Output sparse matrix
adj AD on MX. Input sparse row, Output sparse matrix
adj AD on MX. Input dense matrix, Output dense column
adj AD on MX. Input dense matrix, Output dense column
adj AD on MX. Input dense matrix, Output sparse column
adj AD on MX. Input dense matrix, Output sparse column
adj AD on MX. Input sparse matrix, Output dense column
adj AD on MX. Input sparse matrix, Output dense column
adj AD on MX. Input sparse matrix, Output sparse column
adj AD on MX. Input sparse matrix, Output sparse column
adj AD on MX. Input dense matrix, Output dense row
adj AD on MX. Input dense matrix, Output dense row
adj AD on MX. Input dense matrix, Output sparse row
adj AD on MX. Input dense matrix, Output sparse row
adj AD on MX. Input sparse matrix, Output dense row
adj AD on MX. Input sparse matrix, Output dense row
adj AD on MX. Input sparse matrix, Output sparse row
adj AD on MX. Input sparse matrix, Output sparse row
adj AD on MX. Input dense matrix, Output dense matrix
adj AD on MX. Input dense matrix, Output dense matrix
adj AD on MX. Input dense matrix, Output sparse matrix
adj AD on MX. Input dense matrix, Output sparse matrix
adj AD on MX. Input sparse matrix, Output dense matrix
adj AD on MX. Input sparse matrix, Output dense matrix
adj AD on MX. Input sparse matrix, Output sparse matrix
adj AD on MX. Input sparse matrix, Output sparse matrix
adj AD on SX. Input sparse column, Output sparse column
adj AD on SX. Input sparse column, Output dense column
adj AD on SX. Input dense column, Output sparse column
adj AD on SX. Input dense column, Output dense column
adj AD on SX. Input sparse column, Output sparse row
adj AD on SX. Input sparse column, Output dense row
adj AD on SX. Input dense column, Output sparse row
adj AD on SX. Input dense column, Output dense row
adj AD on SX. Input sparse column, Output sparse matrix
adj AD on SX. Input sparse column, Output dense matrix
adj AD on SX. Input dense column, Output sparse matrix
adj AD on SX. Input dense column, Output dense matrix
adj AD on SX. Input sparse row, Output sparse column
adj AD on SX. Input sparse row, Output dense column
adj AD on SX. Input dense row, Output sparse column
adj AD on SX. Input dense row, Output dense column
adj AD on SX. Input sparse row, Output sparse row
adj AD on SX. Input sparse row, Output dense row
adj AD on SX. Input dense row, Output sparse row
adj AD on SX. Input dense row, Output dense row
adj AD on SX. Input sparse row, Output sparse matrix
adj AD on SX. Input sparse row, Output dense matrix
adj AD on SX. Input dense row, Output sparse matrix
adj AD on SX. Input dense row, Output dense matrix
adj AD on SX. Input sparse matrix, Output sparse column
adj AD on SX. Input sparse matrix, Output dense column
adj AD on SX. Input dense matrix, Output sparse column
adj AD on SX. Input dense matrix, Output dense column
adj AD on SX. Input sparse matrix, Output sparse row
adj AD on SX. Input sparse matrix, Output dense row
adj AD on SX. Input dense matrix, Output sparse row
adj AD on SX. Input dense matrix, Output dense row
adj AD on SX. Input sparse matrix, Output sparse matrix
adj AD on SX. Input sparse matrix, Output dense matrix
adj AD on SX. Input dense matrix, Output sparse matrix
adj AD on SX. Input dense matrix, Output dense matrix
adj AD on MX. Input dense column, Output dense column
adj AD on MX. Input dense column, Output sparse column
adj AD on MX. Input sparse column, Output dense column
adj AD on MX. Input sparse column, Output sparse column
adj AD on MX. Input dense column, Output dense row
adj AD on MX. Input dense column, Output sparse row
adj AD on MX. Input sparse column, Output dense row
adj AD on MX. Input sparse column, Output sparse row
adj AD on MX. Input dense column, Output dense matrix
adj AD on MX. Input dense column, Output sparse matrix
adj AD on MX. Input sparse column, Output dense matrix
adj AD on MX. Input sparse column, Output sparse matrix
adj AD on MX. Input dense row, Output dense column
adj AD on MX. Input dense row, Output sparse column
adj AD on MX. Input sparse row, Output dense column
adj AD on MX. Input sparse row, Output sparse column
adj AD on MX. Input dense row, Output dense row
adj AD on MX. Input dense row, Output sparse row
adj AD on MX. Input sparse row, Output dense row
adj AD on MX. Input sparse row, Output sparse row
adj AD on MX. Input dense row, Output dense matrix
adj AD on MX. Input dense row, Output sparse matrix
adj AD on MX. Input sparse row, Output dense matrix
adj AD on MX. Input sparse row, Output sparse matrix
adj AD on MX. Input dense matrix, Output dense column
adj AD on MX. Input dense matrix, Output sparse column
adj AD on MX. Input sparse matrix, Output dense column
adj AD on MX. Input sparse matrix, Output sparse column
adj AD on MX. Input dense matrix, Output dense row
adj AD on MX. Input dense matrix, Output sparse row
adj AD on MX. Input sparse matrix, Output dense row
adj AD on MX. Input sparse matrix, Output sparse row
adj AD on MX. Input dense matrix, Output dense matrix
adj AD on MX. Input dense matrix, Output sparse matrix
adj AD on MX. Input sparse matrix, Output dense matrix
adj AD on MX. Input sparse matrix, Output sparse matrix
Code that used to throw a glibc error
(5, 1)
shape bug
fwd AD on SX. Input sparse column, Output sparse column
fwd AD on SX. Input sparse column, Output dense column
fwd AD on SX. Input dense column, Output sparse column
fwd AD on SX. Input dense column, Output dense column
fwd AD on SX. Input sparse column, Output sparse row
fwd AD on SX. Input sparse column, Output dense row
fwd AD on SX. Input dense column, Output sparse row
fwd AD on SX. Input dense column, Output dense row
fwd AD on SX. Input sparse column, Output sparse matrix
fwd AD on SX. Input sparse column, Output dense matrix
fwd AD on SX. Input dense column, Output sparse matrix
fwd AD on SX. Input dense column, Output dense matrix
fwd AD on SX. Input sparse row, Output sparse column
fwd AD on SX. Input sparse row, Output dense column
fwd AD on SX. Input dense row, Output sparse column
fwd AD on SX. Input dense row, Output dense column
fwd AD on SX. Input sparse row, Output sparse row
fwd AD on SX. Input sparse row, Output dense row
fwd AD on SX. Input dense row, Output sparse row
fwd AD on SX. Input dense row, Output dense row
fwd AD on SX. Input sparse row, Output sparse matrix
fwd AD on SX. Input sparse row, Output dense matrix
fwd AD on SX. Input dense row, Output sparse matrix
fwd AD on SX. Input dense row, Output dense matrix
fwd AD on SX. Input sparse matrix, Output sparse column
fwd AD on SX. Input sparse matrix, Output dense column
fwd AD on SX. Input dense matrix, Output sparse column
fwd AD on SX. Input dense matrix, Output dense column
fwd AD on SX. Input sparse matrix, Output sparse row
fwd AD on SX. Input sparse matrix, Output dense row
fwd AD on SX. Input dense matrix, Output sparse row
fwd AD on SX. Input dense matrix, Output dense row
fwd AD on SX. Input sparse matrix, Output sparse matrix
fwd AD on SX. Input sparse matrix, Output dense matrix
fwd AD on SX. Input dense matrix, Output sparse matrix
fwd AD on SX. Input dense matrix, Output dense matrix
fwd AD on MX. Input dense column, Output dense column
fwd AD on MX. Input dense column, Output sparse column
fwd AD on MX. Input sparse column, Output dense column
fwd AD on MX. Input sparse column, Output sparse column
fwd AD on MX. Input dense column, Output dense row
fwd AD on MX. Input dense column, Output sparse row
fwd AD on MX. Input sparse column, Output dense row
fwd AD on MX. Input sparse column, Output sparse row
fwd AD on MX. Input dense column, Output dense matrix
fwd AD on MX. Input dense column, Output sparse matrix
fwd AD on MX. Input sparse column, Output dense matrix
fwd AD on MX. Input sparse column, Output sparse matrix
fwd AD on MX. Input dense row, Output dense column
fwd AD on MX. Input dense row, Output sparse column
fwd AD on MX. Input sparse row, Output dense column
fwd AD on MX. Input sparse row, Output sparse column
fwd AD on MX. Input dense row, Output dense row
fwd AD on MX. Input dense row, Output sparse row
fwd AD on MX. Input sparse row, Output dense row
fwd AD on MX. Input sparse row, Output sparse row
fwd AD on MX. Input dense row, Output dense matrix
fwd AD on MX. Input dense row, Output sparse matrix
fwd AD on MX. Input sparse row, Output dense matrix
fwd AD on MX. Input sparse row, Output sparse matrix
fwd AD on MX. Input dense matrix, Output dense column
fwd AD on MX. Input dense matrix, Output sparse column
fwd AD on MX. Input sparse matrix, Output dense column
fwd AD on MX. Input sparse matrix, Output sparse column
fwd AD on MX. Input dense matrix, Output dense row
fwd AD on MX. Input dense matrix, Output sparse row
fwd AD on MX. Input sparse matrix, Output dense row
fwd AD on MX. Input sparse matrix, Output sparse row
fwd AD on MX. Input dense matrix, Output dense matrix
fwd AD on MX. Input dense matrix, Output sparse matrix
fwd AD on MX. Input sparse matrix, Output dense matrix
fwd AD on MX. Input sparse matrix, Output sparse matrix
Jacobian chaining

........
==============================
19. sx.py
In python, sx.py failed:
==============================
returncode:  -11
SXFunction evaluation
SXFunction jacobian evaluation
SXFunction evalution + forward and adjoint seeds
SXFunction constructors
SXmatrix typemaps constructors
:SX
:number
:SXMatrix
:numpy.ndarray1D(SX)
:numpy.ndarray(SX)
:numpy.ndarray(SX,number)
vector(SXmatrix) typemaps constructors
SXMatrix unary operations
:SXMatrix:sqrt
:SXMatrix:sqrt
:SXMatrix:sin
:SXMatrix:sin
:SXMatrix:cos
:SXMatrix:cos
:SXMatrix:tan
:SXMatrix:tan
:SXMatrix:fabs
:SXMatrix:fabs
:SXMatrix:sign
:SXMatrix:sign
:SXMatrix:arctan
:SXMatrix:arctan
:SXMatrix:arcsin
:SXMatrix:arcsin
:SXMatrix:arccos
:SXMatrix:arccos
:SXMatrix:exp
:SXMatrix:exp
:SXMatrix:log
:SXMatrix:log
:SXMatrix:x^0
:SXMatrix:x^0
:SXMatrix:^1
:SXMatrix:^1
:SXMatrix:^-2
:SXMatrix:^-2
:SXMatrix:^0.3
:SXMatrix:^0.3
:SXMatrix:floor
:SXMatrix:floor
:SXMatrix:ceil
:SXMatrix:ceil
:det(SXMatrix)
:det(SXMatrix)
:inv(SXMatrix)
:inv(SXMatrix)
SXMatrix(1,1) unary operation, jac
:SXMatrix unary operations, jac:sqrt
:SXMatrix unary operations, jac:sqrt
:SXMatrix unary operations, jac:sin
:SXMatrix unary operations, jac:sin
:SXMatrix unary operations, jac:fabs
:SXMatrix unary operations, jac:fabs
:SXMatrix unary operations, jac:fabs
:SXMatrix unary operations, jac:fabs
:SXMatrix unary operations, jac:cos
:SXMatrix unary operations, jac:cos
:SXMatrix unary operations, jac:tan
:SXMatrix unary operations, jac:tan
:SXMatrix unary operations, jac:arctan
:SXMatrix unary operations, jac:arctan
:SXMatrix unary operations, jac:arcsin
:SXMatrix unary operations, jac:arcsin
:SXMatrix unary operations, jac:arccos
:SXMatrix unary operations, jac:arccos
:SXMatrix unary operations, jac:exp
:SXMatrix unary operations, jac:exp
:SXMatrix unary operations, jac:log
:SXMatrix unary operations, jac:log
:SXMatrix unary operations, jac:x^0
:SXMatrix unary operations, jac:x^0
:SXMatrix unary operations, jac:^1
:SXMatrix unary operations, jac:^1
:SXMatrix unary operations, jac:^-2
:SXMatrix unary operations, jac:^-2
:SXMatrix unary operations, jac:^0.3
:SXMatrix unary operations, jac:^0.3
SXMatrix(1,1) unary operation, jacobian
:SXMatrix unary operations, jacobian:sqrt
:SXMatrix unary operations, jacobian:sqrt
:SXMatrix unary operations, jacobian:sin
:SXMatrix unary operations, jacobian:sin
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:cos
:SXMatrix unary operations, jacobian:cos
:SXMatrix unary operations, jacobian:tan
:SXMatrix unary operations, jacobian:tan
:SXMatrix unary operations, jacobian:arctan
:SXMatrix unary operations, jacobian:arctan
:SXMatrix unary operations, jacobian:arcsin
:SXMatrix unary operations, jacobian:arcsin
:SXMatrix unary operations, jacobian:arccos
:SXMatrix unary operations, jacobian:arccos
:SXMatrix unary operations, jacobian:exp
:SXMatrix unary operations, jacobian:exp
:SXMatrix unary operations, jacobian:log
:SXMatrix unary operations, jacobian:log
:SXMatrix unary operations, jacobian:x^0
:SXMatrix unary operations, jacobian:x^0
:SXMatrix unary operations, jacobian:^1
:SXMatrix unary operations, jacobian:^1
:SXMatrix unary operations, jacobian:^-2
:SXMatrix unary operations, jacobian:^-2
:SXMatrix unary operations, jacobian:^0.3
:SXMatrix unary operations, jacobian:^0.3
:MX unary operations, jacobian:sqrt
:MX unary operations, jacobian:sqrt
:MX unary operations, jacobian:sin
:MX unary operations, jacobian:sin
:MX unary operations, jacobian:fabs
:MX unary operations, jacobian:fabs
:MX unary operations, jacobian:fabs
:MX unary operations, jacobian:fabs
:MX unary operations, jacobian:cos
:MX unary operations, jacobian:cos
:MX unary operations, jacobian:tan
:MX unary operations, jacobian:tan
:MX unary operations, jacobian:arctan
:MX unary operations, jacobian:arctan
:MX unary operations, jacobian:arcsin
:MX unary operations, jacobian:arcsin
:MX unary operations, jacobian:arccos
:MX unary operations, jacobian:arccos
:MX unary operations, jacobian:exp
:MX unary operations, jacobian:exp
:MX unary operations, jacobian:log
:MX unary operations, jacobian:log
:MX unary operations, jacobian:x^0
:MX unary operations, jacobian:x^0
:MX unary operations, jacobian:^1
:MX unary operations, jacobian:^1
:MX unary operations, jacobian:^-2
:MX unary operations, jacobian:^-2
:MX unary operations, jacobian:^0.3
:MX unary operations, jacobian:^0.3
:MX unary operations, jacobian:sqrt
:MX unary operations, jacobian:sqrt
:MX unary operations, jacobian:sin
:MX unary operations, jacobian:sin
:MX unary operations, jacobian:fabs
:MX unary operations, jacobian:fabs
:MX unary operations, jacobian:fabs
:MX unary operations, jacobian:fabs
:MX unary operations, jacobian:cos
:MX unary operations, jacobian:cos
:MX unary operations, jacobian:tan
:MX unary operations, jacobian:tan
:MX unary operations, jacobian:arctan
:MX unary operations, jacobian:arctan
:MX unary operations, jacobian:arcsin
:MX unary operations, jacobian:arcsin
:MX unary operations, jacobian:arccos
:MX unary operations, jacobian:arccos
:MX unary operations, jacobian:exp
:MX unary operations, jacobian:exp
:MX unary operations, jacobian:log
:MX unary operations, jacobian:log
:MX unary operations, jacobian:x^0
:MX unary operations, jacobian:x^0
:MX unary operations, jacobian:^1
:MX unary operations, jacobian:^1
:MX unary operations, jacobian:^-2
:MX unary operations, jacobian:^-2
:MX unary operations, jacobian:^0.3
:MX unary operations, jacobian:^0.3
SXMatrix(3,1) unary operation, jacobian
:SXMatrix unary operations, jacobian:sqrt
:SXMatrix unary operations, jacobian:sqrt
:SXMatrix unary operations, jacobian:sin
:SXMatrix unary operations, jacobian:sin
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:cos
:SXMatrix unary operations, jacobian:cos
:SXMatrix unary operations, jacobian:tan
:SXMatrix unary operations, jacobian:tan
:SXMatrix unary operations, jacobian:arctan
:SXMatrix unary operations, jacobian:arctan
:SXMatrix unary operations, jacobian:arcsin
:SXMatrix unary operations, jacobian:arcsin
:SXMatrix unary operations, jacobian:arccos
:SXMatrix unary operations, jacobian:arccos
:SXMatrix unary operations, jacobian:exp
:SXMatrix unary operations, jacobian:exp
:SXMatrix unary operations, jacobian:log
:SXMatrix unary operations, jacobian:log
:SXMatrix unary operations, jacobian:x^0
:SXMatrix unary operations, jacobian:x^0
:SXMatrix unary operations, jacobian:^1
:SXMatrix unary operations, jacobian:^1
:SXMatrix unary operations, jacobian:^-2
:SXMatrix unary operations, jacobian:^-2
:SXMatrix unary operations, jacobian:^0.3
:SXMatrix unary operations, jacobian:^0.3
SXMatrix(1,3) unary operation, jacobian
:SXMatrix unary operations, jacobian:sqrt
:SXMatrix unary operations, jacobian:sqrt
:SXMatrix unary operations, jacobian:sin
:SXMatrix unary operations, jacobian:sin
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:fabs
:SXMatrix unary operations, jacobian:cos
:SXMatrix unary operations, jacobian:cos
:SXMatrix unary operations, jacobian:tan
:SXMatrix unary operations, jacobian:tan
:SXMatrix unary operations, jacobian:arctan
:SXMatrix unary operations, jacobian:arctan
:SXMatrix unary operations, jacobian:arcsin
:SXMatrix unary operations, jacobian:arcsin
:SXMatrix unary operations, jacobian:arccos
:SXMatrix unary operations, jacobian:arccos
:SXMatrix unary operations, jacobian:exp
:SXMatrix unary operations, jacobian:exp
:SXMatrix unary operations, jacobian:log
:SXMatrix unary operations, jacobian:log
:SXMatrix unary operations, jacobian:x^0
:SXMatrix unary operations, jacobian:x^0
:SXMatrix unary operations, jacobian:^1
:SXMatrix unary operations, jacobian:^1
:SXMatrix unary operations, jacobian:^-2
:SXMatrix unary operations, jacobian:^-2
:SXMatrix unary operations, jacobian:^0.3
:SXMatrix unary operations, jacobian:^0.3
SXMatrix unary operations, sparse
:SXMatrix:sqrt
:SXMatrix:sqrt
:SXMatrix:sin
:SXMatrix:sin
:SXMatrix:cos
:SXMatrix:cos
:SXMatrix:tan
:SXMatrix:tan
:SXMatrix:fabs
:SXMatrix:fabs
:SXMatrix:sign
:SXMatrix:sign
:SXMatrix:arctan
:SXMatrix:arctan
:SXMatrix:arcsin
:SXMatrix:arcsin
:SXMatrix:arccos
:SXMatrix:arccos
:SXMatrix:exp
:SXMatrix:exp
:SXMatrix:log
:SXMatrix:log
:SXMatrix:x^0
:SXMatrix:x^0
:SXMatrix:^1
:SXMatrix:^1
:SXMatrix:^-2
:SXMatrix:^-2
:SXMatrix:^0.3
:SXMatrix:^0.3
:SXMatrix:floor
:SXMatrix:floor
:SXMatrix:ceil
:SXMatrix:ceil
SXMatrix binary operations
:SXMatrix:Matrix+Matrix
:SXMatrix:Matrix+Matrix
:SXMatrix:Matrix-Matrix
:SXMatrix:Matrix-Matrix
:SXMatrix:Matrix*Matrix
:SXMatrix:Matrix*Matrix
:SXMatrix:dot(Matrix,Matrix.T)
:SXMatrix:dot(Matrix,Matrix.T)
SXMatrix binary operations

........../home/casadibot/slaves/trunktesterbot/full/source/test/python/helpers.py:215: RuntimeWarning: divide by zero encountered in log
  frx=fr(x0)
sx.py:52: RuntimeWarning: divide by zero encountered in power
  self.pool.append(lambda x: x[0]**(-2),lambda x : x**(-2),"^-2")
..
==============================
20. mx_jacobian_sparsity.py
Ran 20 tests, 14 fails.
make: *** [unittests_py] Error 1

```
