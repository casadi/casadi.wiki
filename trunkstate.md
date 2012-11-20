The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [4affa5b, 1b283dd, 12d9515, f79dc41, 1a09516, e7953d7, 8a31632, 9d691c9, 85f0995, 90d6737, a2de573, c0a159b, 96b8a14]. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py symbolic.py" -memcheck
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. integration.py
07. simulator.py
08. typemaps_futurediv.py
09. matrix.py
10. ocp.py
11. mx.py
12. nlp.py
13. vectortools.py
14. fx.py
15. ad.py
16. sx.py
17. mx_jacobian_sparsity.py
Ran 17 tests, 0 fails.
python internal/test_py.py python -skipfiles="ad.py alltests.py complexity.py fx.py helpers.py integration.py matrix.py misc.py mx.py nlp.py ocp.py qpsolver.py simulator.py sparsity.py sx.py tools.py typemaps_futurediv.py typemaps.py vectortools.py complexity.py speed.py mx_jacobian_sparsity.py"
Running test in python
01. symbolic.py
Ran 1 tests, 0 fails.
python internal/test_oct.py octave
Running test in octave
01. concat.m
02. test.m
In octave, test.m failed:
==============================
returncode:  -11
GNU Octave, version 3.6.2
Copyright (C) 2012 John W. Eaton and others.
This is free software; see the source code for copying conditions.
There is ABSOLUTELY NO WARRANTY; not even for MERCHANTABILITY or
FITNESS FOR A PARTICULAR PURPOSE.  For details, type `warranty'.

Octave was configured for "x86_64-pc-linux-gnu".

Additional information about Octave is available at http://www.octave.org.

Please contribute if you find this software useful.
For more information, visit http://www.octave.org/help-wanted.html

Read http://www.octave.org/bugs.html to learn how to submit bug reports.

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
Function not initialized

ans =

 Input: (1 x 1 dense)
 Output: (1 x 1 dense)
Function not initialized

ans =

 Input: (1 x 1 dense)
 Output: (1 x 2 dense)
Function not initialized

ans =

 Input: (1 x 1 dense)
 Output: (2 x 1 dense)
Function not initialized

ans =

 Input: (1 x 1 dense)
 Output: (1 x 2 dense)
Function not initialized

ans =

 Input: (1 x 1 dense)
 Output: (2 x 2 = 4 dense)
Function not initialized

ans =

 Input: (1 x 1 dense)
 Output: (1 x 1 dense)
Function not initialized

ans =

 Inputs (2):
  1. (1 x 1 dense)
  2. (1 x 1 dense)
 Outputs (2):
  1. (1 x 1 dense)
  2. (1 x 1 dense)
Function not initialized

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
Function not initialized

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
Function not initialized

ans =

0
ans =

[5.29,0.745705]
y =

Matrix<SX>(rows = 2, cols = 2):
[[y_0,  y_1 ]
 [y_2,  y_3 ]]

f =

 Input: (2 x 2 = 4 dense)
 Output: (2 x 2 = 4 dense)
Function not initialized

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

Matrix<double>(rows = 3, cols = 4, nnz = 3):
[0,1] -> 0.738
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
[[x_0,  x_1 ]
 [x_2,  x_3 ]]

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
[[x_0,  x_1 ]
 [x_2,  x_3 ]]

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
[[x_0,  x_1 ]
 [x_2,  x_3 ]]

rhs =  6
sc =

Matrix<SX>(rows = 2, cols = 2):
[[x_0,  x_1 ]
 [x_2,  x_3 ]]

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

[(x*y_0),(x*y_1)]
ans =

[(y_0*x),(y_1*x)]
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

 Inputs (5):
  1. (1 x 1 dense)
  2. (0 x 0 = 0 dense)
  3. (0 x 0 = 0 dense)
  4. (0 x 0 = 0 dense)
  5. (0 x 0 = 0 dense)
 Outputs (3):
  1. (1 x 1 dense)
  2. (0 x 0 = 0 dense)
  3. (0 x 0 = 0 dense)
Function not initialized

integrator =

 Inputs (0):
 Outputs (0):

x =

Matrix<SX>(rows = 3, cols = 4):
[[x_0,  x_1,  x_2,  x_3 ]
 [x_4,  x_5,  x_6,  x_7 ]
 [x_8,  x_9,  x_10,  x_11 ]]

ans =

   3   4

Issue 145
t =

t
T =

T
T_dot =

T_dot
ffcn_in = 
{
  [1,1] =

T
  [1,2] = [](0x0)
  [1,3] = [](0x0)
  [1,4] =

t
  [1,5] =

T_dot
}
ans =

 Inputs (5):
  1. (1 x 1 dense)
  2. (0 x 0 = 0 dense)
  3. (0 x 0 = 0 dense)
  4. (1 x 1 dense)
  5. (1 x 1 dense)
 Output: (1 x 1 dense)
Function not initialized

x =

Matrix<SX>(rows = 3, cols = 4):
[[x_0,  x_1,  x_2,  x_3 ]
 [x_4,  x_5,  x_6,  x_7 ]
 [x_8,  x_9,  x_10,  x_11 ]]

ans =

   3   4

sparsity ref #147
X =

Matrix<double>(rows = 4, cols = 4, nnz = 10):
[0,0] -> 5
[1,0] -> 5
[1,1] -> 5
[2,0] -> 5
[2,1] -> 5
[2,2] -> 5
[3,0] -> 5
[3,1] -> 5
[3,2] -> 5
[3,3] -> 5

s =


warning: unable to open X11 DISPLAY
warning: function ./test.m shadows a core library function
warning: dispatch is obsolete and will be removed from a future version of Octave; please use classes instead
panic: Segmentation fault -- stopping myself...
attempting to save variables to `octave-core'...
save to `octave-core' complete

==============================
Ran 2 tests, 1 fails.
make: *** [unittests_oct] Error 1

```
