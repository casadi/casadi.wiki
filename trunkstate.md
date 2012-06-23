The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 7b52dd744b1fa87100fa6531a9b4c9c9819a23f8, 2800, 2801, 2803]. 
Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. integration.py
07. simulator.py
08. matrix.py
09. ocp.py
10. mx.py
11. nlp.py
12. vectortools.py
13. fx.py
14. ad.py
15. sx.py
16. mx_jacobian_sparsity.py
Ran 16 tests, 0 fails.
python internal/test_oct.py octave
Running test in octave
01. concat.m
02. test.m
stderr_trigger 'error' was raised.
In octave, test.m failed:
==============================
returncode:  127
GNU Octave, version 3.2.4
Copyright (C) 2009 John W. Eaton and others.
This is free software; see the source code for copying conditions.
There is ABSOLUTELY NO WARRANTY; not even for MERCHANTABILITY or
FITNESS FOR A PARTICULAR PURPOSE.  For details, type `warranty'.

Octave was configured for "x86_64-pc-linux-gnu".

Additional information about Octave is available at http://www.octave.org.

Please contribute if you find this software useful.
For more information, visit http://www.octave.org/help-wanted.html

Report bugs to <bug@octave.org> (but first, please read
http://www.octave.org/bugs.html to learn how to write a helpful report).

For information about changes from previous versions, type `news'.

operators on SX
x =

x
ans =

(x*x)
ans =

sin(x)
ans =

acos(x)
operators on SXMatrix
x =

x
ans =

(x*x)
ans =

sin(x)
ans =

acos(x)
SX typemaps
x =

x
ans =

(((x*x)*(x*x))+(x*(((x*x)*(x+x))+((x*x)*(x+x)))))
ans =

(((x*x)*(x*x))+(x*(((x*x)*(x+x))+((x*x)*(x+x)))))
ans =

Matrix<SX>(rows = 1, cols = 1, nnz = 0)
y =

y
ans =

(((y*y)*(y*y))+(y*(((y*y)*(y+y))+((y*y)*(y+y)))))
ans =

Input: (1 x 1 dense)
Output: (1 x 1 dense)

ans =

Input: (1 x 1 dense)
Output: (1 x 1 dense)

ans =

Input: (1 x 1 dense)
Output: (1 x 2 dense)

ans =

Input: (1 x 1 dense)
Output: (2 x 1 dense)

ans =

Input: (1 x 1 dense)
Output: (1 x 2 dense)

ans =

Input: (1 x 1 dense)
Output: (2 x 2 = 4 dense)

ans =

Input: (1 x 1 dense)
Output: (1 x 1 dense)

ans =

Inputs (2):
1. (1 x 1 dense)
2. (1 x 1 dense)
Outputs (2):
1. (1 x 1 dense)
2. (1 x 1 dense)

MX typemaps
x =

x
ans =

Input: (1 x 1 dense)
Outputs (2):
1. (1 x 1 dense)
2. (1 x 1 dense)

ans =

Input: (1 x 1 dense)
Outputs (2):
1. (1 x 1 dense)
2. (1 x 1 dense)

function usage
x =

x
f =

Input: (1 x 1 dense)
Outputs (2):
1. (1 x 1 dense)
2. (1 x 1 dense)

ans =

0
ans =

(x*x)
ans =

5.29
ans =

0.745705
(x*x)f =

Input: (1 x 1 dense)
Output: (2 x 1 dense)

ans =

0
ans =

[5.29,0.745705]
y =

Matrix<SX>(rows = 2, cols = 2):
[[y_0_0,  y_0_1 ]
 [y_1_0,  y_1_1 ]]

f =

Input: (2 x 2 = 4 dense)
Output: (2 x 2 = 4 dense)

ans =

Matrix<double>(rows = 2, cols = 2):
[[0,  0 ]
 [0,  0 ]]

ans =

Matrix<double>(rows = 2, cols = 2):
[[1,  4 ]
 [9,  16 ]]

dense arrays
s =

Matrix<double>(rows = 2, cols = 2):
[[5,  6 ]
 [4,  9 ]]

ans =

5   6
4   9

sparse arrays
s =

Matrix<double>(rows = 3, cols = 4, nnz = 3):[0,1] -> 0.738
[0,2] -> 0.1
[2,1] -> 0.99

bar
ans =

Compressed Column Sparse (rows = 3, cols = 4, nnz = 3 [25%])

  (1, 2) ->  0.73800
  (3, 2) ->  0.99000
  (1, 3) ->  0.10000

foo
slicing
s =

Matrix<double>(rows = 2, cols = 2):
[[5,  6 ]
 [4,  9 ]]

q =

[5,6]
q =

Matrix<double>(rows = 2, cols = 2):
[[5,  6 ]
 [4,  9 ]]

q =

[6,9]
q =

Matrix<double>(rows = 2, cols = 2):
[[5,  6 ]
 [4,  9 ]]

q =

[5,4]
q =

Matrix<double>(rows = 1, cols = 2):
[[5,  6 ]]

slicing assigment
s =

Matrix<double>(rows = 2, cols = 2):
[[5,  6 ]
 [4,  9 ]]

MX indexing
x =

x
q =

mapping(dense 3-by-8 matrix, dependencies: [x], nonzeros: [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,])
overloaded methods
X =

Matrix<double>(rows = 2, cols = 2):
[[2,  1 ]
 [1,  4 ]]

ans =

Matrix<double>(rows = 2, cols = 2):
[[0.571429,  -0.142857 ]
 [-0.142857,  0.285714 ]]

Operator overloading
Here we go
s =

Matrix<double>(rows = 2, cols = 2):
[[1,  2 ]
 [3,  4 ]]

z =

x
no
yes
yes
Here we go
s =

Matrix<double>(rows = 2, cols = 2):
[[1,  2 ]
 [3,  4 ]]

z =

x
no
yes
yes
Here we go
s =  3
z =

Matrix<SX>(rows = 2, cols = 2):
[[x_0_0,  x_0_1 ]
 [x_1_0,  x_1_1 ]]

no
yes
yes
Here we go
s =  3
z =

x
no
yes
yes
Here we go
s =

3
z =

Matrix<SX>(rows = 2, cols = 2):
[[x_0_0,  x_0_1 ]
 [x_1_0,  x_1_1 ]]

no
yes
yes
Here we go
s =

3
z =

y
no
yes
yes
Here we go
s =

1   2
3   4

z =

x
no
yes
yes
Here we go
s =

1   2
3   4

z =

x
no
yes
yes
num =

{
  [1,1] =  6
  [1,2] =

6
}

sc =

3
rhs =  6
sc =

3
rhs =

6
sc =

Matrix<SX>(rows = 2, cols = 2):
[[x_0_0,  x_0_1 ]
 [x_1_0,  x_1_1 ]]

rhs =  6
sc =

Matrix<SX>(rows = 2, cols = 2):
[[x_0_0,  x_0_1 ]
 [x_1_0,  x_1_1 ]]

rhs =

6
sc =

x
rhs =  6
sc =

x
rhs =

6
sc =

x
rhs =  6
sc =

x
rhs =

6
ans =

[(x*y_0);
INSERT INTO `wiki` VALUES (x*y_1)]
ans =

[(y_0*x);
INSERT INTO `wiki` VALUES (y_1*x)]
ans =

(x*y)
ans =

(x/y)
Generic_type
is_differential_gentype =

5
ans = 0
is_differential_gentype =

5.4
ans =  1
m =  2
is_differential_gentype =

[0,0,0,0]
is_differential_gentype =

[3,4]
is_differential_gentype =

[3.2,4]
is_differential_ivec =

3.2000   4.0000

is_differential_gentype =

[3.2,4]
x =

x
f =

Input: (1 x 1 dense)
Output: (1 x 1 dense)

integrator =

Inputs (0):
Outputs (0):


error:  on line 199 of file "/home/casadibot/slaves/trunktesterbot/full/source/casadi/options_functionality.cpp"
Unknown option: is_differential

Did you mean one of the following?
> "fsens_sensitiviy_parameters"          [OT_INTEGERVECTOR] (not set)
> "numeric_hessian"          [OT_BOOLEAN] = 0
     "Calculate Hessians numerically (using directional derivatives) rather than with the built-in method"
> "jac_for_sens"          [OT_BOOLEAN] = 0
     "Create the a Jacobian function and use this to calculate forward sensitivities"
> "asens_iterative_solver"          [OT_STRING] = gmres
     ""
Allowed values:  'gmres' 'bcgstab' 'tfqmr'
> "asens_lower_bandwidth"          [OT_INTEGER] (not set)
Use printOptions() to get a full list of options.

 (SWIG_RuntimeError)
error: called from:
error:   test.m at line 312, column 1
Inconsistency detected by ld.so: dl-close.c: 736: _dl_close: Assertion `map->l_init_called' failed!

==============================
Ran 2 tests, 1 fails.
make: *** [unittests_oct] Error 1

