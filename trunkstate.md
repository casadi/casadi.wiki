The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [ebcd4b0c1075b92056cf930b70db736c19a6f58d](https://github.com/casadi/casadi/commit/ebcd4b0c1075b92056cf930b70db736c19a6f58d), changelist b1ed73e, c8fea3c, 93bf2f4, c5d7fbb, cc01ffa, de58d5a, 6ef3e6e, ae09b5f, 7ae533b, eaa5a85, 2f99911, 39b22b2, 692ba93, ff19536, 6624b7b, 5fc01a3, 08e5d59, 3eeea6e, a2d69b3, 87ce194, fb9d0d8, afb1077, e5afe0b, 5e1e583, b2bb2ee, 2cc3d83, 1dd5b16, 8deb116, ddcd057, 8989699, 7203096, 0c14a7d, ebcd4b0. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -passoptions="--ignore_memory_light"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. misc.py
05. qpsolver.py
06. typemaps.py
07. sparsity.py
08. symbolic.py
09. sdp.py
10. implicitfunction.py
11. integration.py
12. simulator.py
13. typemaps_futurediv.py
14. matrix.py
15. ocp.py
16. mx.py
17. nlp.py
18. vectortools.py
19. fx.py
20. lpsolver.py
21. ad.py
22. socpsolver.py
23. sx.py
24. mx_jacobian_sparsity.py
Ran 24 tests, 0 fails.
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="--ignore_memory_heavy"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. misc.py
05. qpsolver.py
06. typemaps.py
07. sparsity.py
08. symbolic.py
09. sdp.py
10. implicitfunction.py
11. integration.py
12. simulator.py
13. typemaps_futurediv.py
14. matrix.py
15. ocp.py
16. mx.py
17. nlp.py
18. vectortools.py
19. fx.py
20. lpsolver.py
21. ad.py
22. socpsolver.py
23. sx.py
24. mx_jacobian_sparsity.py
Ran 24 tests, 0 fails.
python internal/test_oct.py octave
Running test in octave
01. concat.m
stderr_trigger 'error' was raised.
In octave, concat.m failed:
==============================
returncode:  1
GNU Octave, version 3.6.4
Copyright (C) 2013 John W. Eaton and others.
This is free software; see the source code for copying conditions.
There is ABSOLUTELY NO WARRANTY; not even for MERCHANTABILITY or
FITNESS FOR A PARTICULAR PURPOSE.  For details, type `warranty'.

Octave was configured for "x86_64-pc-linux-gnu".

Additional information about Octave is available at http://www.octave.org.

Please contribute if you find this software useful.
For more information, visit http://www.octave.org/get-involved.html

Read http://www.octave.org/bugs.html to learn how to submit bug reports.

For information about changes from previous versions, type `news'.

a =

   0   0   0
   0   0   0

b =

Matrix<double>(rows = 2, cols = 3):
[[1,  1,  1 ]
 [1,  1,  1 ]]

c =

Matrix<SX>(rows = 2, cols = 3):
[[x_0,  x_1,  x_2 ]
 [x_3,  x_4,  x_5 ]]

d =

x
ans =

   1   1

n =

   0   0   0
   0   0   0

s =

Matrix<SX>(rows = 2, cols = 3):
[[x_0,  x_1,  x_2 ]
 [x_3,  x_4,  x_5 ]]


warning: X11 DISPLAY environment variable not set
warning: function ./test.m shadows a core library function
warning: dispatch is obsolete and will be removed from a future version of Octave; please use classes instead
error: horizontal dimensions mismatch (2x3 vs 1x1)
error: called from:
error:   /home/casadibot/slaves/linuxbot/full/source/test/octave/concat.m at line -1, column -1

==============================
02. test.m
stderr_trigger 'error' was raised.
In octave, test.m failed:
==============================
returncode:  1
GNU Octave, version 3.6.4
Copyright (C) 2013 John W. Eaton and others.
This is free software; see the source code for copying conditions.
There is ABSOLUTELY NO WARRANTY; not even for MERCHANTABILITY or
FITNESS FOR A PARTICULAR PURPOSE.  For details, type `warranty'.

Octave was configured for "x86_64-pc-linux-gnu".

Additional information about Octave is available at http://www.octave.org.

Please contribute if you find this software useful.
For more information, visit http://www.octave.org/get-involved.html

Read http://www.octave.org/bugs.html to learn how to submit bug reports.

For information about changes from previous versions, type `news'.

operators on SX
x =

x
ans =

sq(x)
ans =

sin(x)
ans =

acos(x)
operators on SXMatrix
x =

x
ans =

sq(x)
ans =

sin(x)
ans =

acos(x)
SX typemaps
x =

x
ans =

(sq(sq(x))+(x*((sq(x)+sq(x))*(x+x))))
ans =

(sq(sq(x))+(x*((sq(x)+sq(x))*(x+x))))
ans =

Matrix<SX>(rows = 1, cols = 1, nnz = 0)
y =

y
ans =

(sq(sq(y))+(y*((sq(y)+sq(y))*(y+y))))
ans =

 Input: 1-by-1 (dense)
 Output: 1-by-1 (dense)
Function not initialized

ans =

 Input: 1-by-1 (dense)
 Output: 1-by-1 (dense)
Function not initialized

ans =

 Input: 1-by-1 (dense)
 Output: 1-by-2 (dense)
Function not initialized

ans =

 Input: 1-by-1 (dense)
 Output: 2-by-1 (dense)
Function not initialized

ans =

 Input: 1-by-1 (dense)
 Output: 1-by-2 (dense)
Function not initialized

ans =

 Input: 1-by-1 (dense)
 Output: 2-by-2 (dense)
Function not initialized

ans =

 Input: 1-by-1 (dense)
 Output: 1-by-1 (dense)
Function not initialized

ans =

 Inputs (2):
  0. 1-by-1 (dense)
  1. 1-by-1 (dense)
 Outputs (2):
  0. 1-by-1 (dense)
  1. 1-by-1 (dense)
Function not initialized

MX typemaps
x =

x
ans =

 Input: 1-by-1 (dense)
 Outputs (2):
  0. 1-by-1 (dense)
  1. 1-by-1 (dense)

ans =

 Input: 1-by-1 (dense)
 Outputs (2):
  0. 1-by-1 (dense)
  1. 1-by-1 (dense)

function usage
x =

x
f =

 Input: 1-by-1 (dense)
 Outputs (2):
  0. 1-by-1 (dense)
  1. 1-by-1 (dense)
Function not initialized

ans =

0
ans =

sq(x)
ans =

5.29
ans =

0.745705
sq(x)f =

 Input: 1-by-1 (dense)
 Output: 2-by-1 (dense)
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

 Input: 2-by-2 (dense)
 Output: 2-by-2 (dense)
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

x[:24]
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

warning: X11 DISPLAY environment variable not set
warning: function ./test.m shadows a core library function
warning: dispatch is obsolete and will be removed from a future version of Octave; please use classes instead
error: 'daeIn' undefined near line 308 column 16
error: evaluating argument list element number 1
error: called from:
error:   /home/casadibot/slaves/linuxbot/full/source/test/octave/test.m at line 308, column 3

==============================
Ran 2 tests, 2 fails.
make: *** [unittests_oct] Error 1

```
