The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [17bcee08fc4a4b9463e5770e3acfc3f90d5aba7e](https://github.com/casadi/casadi/commit/17bcee08fc4a4b9463e5770e3acfc3f90d5aba7e), changelist a26e2fb, c99c18c, 264f3b1, e540e89, 813434c, 631d72d, 50c4e26, b5cf4f5, b07f2a3, 17bcee0. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -passoptions="--ignore_memory_light"
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. symbolic.py
07. sdp.py
08. implicitfunction.py
09. integration.py
10. simulator.py
11. typemaps_futurediv.py
12. matrix.py
13. ocp.py
14. mx.py
15. nlp.py
16. vectortools.py
17. fx.py
18. ad.py
19. sx.py
20. mx_jacobian_sparsity.py
Ran 20 tests, 0 fails.
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="--ignore_memory_heavy"
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. symbolic.py
07. sdp.py
08. implicitfunction.py
09. integration.py
10. simulator.py
11. typemaps_futurediv.py
12. matrix.py
13. ocp.py
14. mx.py
15. nlp.py
16. vectortools.py
17. fx.py
18. ad.py
19. sx.py
20. mx_jacobian_sparsity.py
Ran 20 tests, 0 fails.
python internal/test_oct.py octave
Running test in octave
01. concat.m
02. test.m
stderr_trigger 'error' was raised.
In octave, test.m failed:
==============================
returncode:  1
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

Matrix<double>(rows = 2, cols = 2):
[[5,  6 ]
 [4,  9 ]]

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


warning: X11 DISPLAY environment variable not set
warning: function ./test.m shadows a core library function
warning: dispatch is obsolete and will be removed from a future version of Octave; please use classes instead
error: assert (all (full (result) == full (eye (2)))) failed
error: called from:
error:   /usr/share/octave/3.6.2/m/testfun/assert.m at line 72, column 1
error:   /home/casadibot/slaves/linuxbot/full/source/test/octave/test.m at line 203, column 1

==============================
Ran 2 tests, 1 fails.
make: *** [unittests_oct] Error 1

```
