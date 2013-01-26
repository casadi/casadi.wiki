The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was e1c79cbc2575637fed2388d2bc0530d6ca7acfbe, changelist 5990365, c510999, 4b49b4c, 5f11b5c, 8fbdb03, 8cdf46d, e1c79cb. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" # No memory checks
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
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="memcheck-memcheck"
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
  1. 1-by-1 (dense)
  2. 1-by-1 (dense)
 Outputs (2):
  1. 1-by-1 (dense)
  2. 1-by-1 (dense)
Function not initialized

MX typemaps
x =

x
ans =

 Input: 1-by-1 (dense)
 Outputs (2):
  1. 1-by-1 (dense)
  2. 1-by-1 (dense)

ans =

 Input: 1-by-1 (dense)
 Outputs (2):
  1. 1-by-1 (dense)
  2. 1-by-1 (dense)

function usage
x =

x
f =

 Input: 1-by-1 (dense)
 Outputs (2):
  1. 1-by-1 (dense)
  2. 1-by-1 (dense)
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


warning: X11 DISPLAY environment variable not set
warning: function ./test.m shadows a core library function
warning: dispatch is obsolete and will be removed from a future version of Octave; please use classes instead
error: member not found
error: evaluating argument list element number 1
error: called from:
error:   casadi_full at line 83, column 5
error: evaluating argument list element number 1
error: evaluating argument list element number 1
error:   /home/casadibot/slaves/trunktesterbot/full/source/test/octave/test.m at line 203, column 1

==============================
Ran 2 tests, 1 fails.
make: *** [unittests_oct] Error 1

```
