The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was b91989e4a2d7822b2f6701240af51e3443119ac4 -\> c2dd64c8d1dcb25d7c6bf9c1d5dccec41ae3145e. 
Here's the log file: 
```
== Testing started Wed, 16 Nov 2011 17:23:34 +0000 ==
make unittests_py in /test 
make unittests_oct in /test 
Error occured during 'make unittests_oct' in /test.
=== begin STDERR ===
make: *** [unittests_oct] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_oct.py octave
Running test in octave
01. test.m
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

1-by-1 matrix:
[[(x*x) ]]

ans =

sin(x)
ans =

acos(x)
operators on SXMatrix
x =

1-by-1 matrix:
[[x ]]

ans =

1-by-1 matrix:
[[(x*x) ]]

ans =

1-by-1 matrix:
[[sin(x) ]]

ans =

1-by-1 matrix:
[[acos(x) ]]

SX typemaps
x =

x
ans =

1-by-1 matrix:
[[(((x*x)*(x*x))+(x*(((x*x)*(x+x))+((x*x)*(x+x))))) ]]

ans =

1-by-1 matrix:
[[(((x*x)*(x*x))+(x*(((x*x)*(x+x))+((x*x)*(x+x))))) ]]

ans =

Sparse 1-by-1 matrix with 0 structural non-zeros:

y =

1-by-1 matrix:
[[y ]]

ans =

1-by-1 matrix:
[[(((y*y)*(y*y))+(y*(((y*y)*(y+y))+((y*y)*(y+y))))) ]]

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

1-by-1 matrix:
[[0 ]]

ans =

1-by-1 matrix:
[[(x*x) ]]

ans =

1-by-1 matrix:
[[5.29 ]]

ans =

1-by-1 matrix:
[[0.745705 ]]

1-by-1 matrix:
[[(x*x) ]]
f =

Input: (1 x 1 dense)
Output: (2 x 1 dense)

ans =

1-by-1 matrix:
[[0 ]]

ans =

2-by-1 matrix:
[[5.29 ]
 [0.745705 ]]

y =

2-by-2 matrix:
[[y_0_0,  y_0_1 ]
 [y_1_0,  y_1_1 ]]

f =

Input: (2 x 2 = 4 dense)
Output: (2 x 2 = 4 dense)

ans =

2-by-2 matrix:
[[0,  0 ]
 [0,  0 ]]

ans =

2-by-2 matrix:
[[1,  4 ]
 [9,  16 ]]

dense arrays
s =

2-by-2 matrix:
[[5,  6 ]
 [4,  9 ]]

ans =

5   6
4   9

sparse arrays
s =

Sparse 3-by-4 matrix with 3 structural non-zeros:
(0,1): 0.738
(0,2): 0.1
(2,1): 0.99

bar
ans =

Compressed Column Sparse (rows = 3, cols = 4, nnz = 3 [25%])

  (1, 2) ->  0.73800
  (3, 2) ->  0.99000
  (1, 3) ->  0.10000

foo
slicing
s =

2-by-2 matrix:
[[5,  6 ]
 [4,  9 ]]

q =

2-by-1 matrix:
[[5 ]
 [6 ]]

q =

2-by-2 matrix:
[[5,  6 ]
 [4,  9 ]]

q =

2-by-1 matrix:
[[6 ]
 [9 ]]

q =

2-by-2 matrix:
[[5,  6 ]
 [4,  9 ]]

q =

2-by-1 matrix:
[[5 ]
 [4 ]]

q =

1-by-2 matrix:
[[5,  6 ]]

slicing assigment
s =

2-by-2 matrix:
[[5,  6 ]
 [4,  9 ]]

MX indexing
x =

x
q =

mapping(dense 3-by-8 matrix, dependencies: [x], nonzeros: [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23])
overloaded methods
X =

2-by-2 matrix:
[[2,  1 ]
 [1,  4 ]]

ans =

2-by-2 matrix:
[[0.571429,  -0.142857 ]
 [-0.142857,  0.285714 ]]

Operator overloading
Here we go
s =

2-by-2 matrix:
[[1,  2 ]
 [3,  4 ]]

z =

x
no
yes
yes
Here we go
s =

2-by-2 matrix:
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

2-by-2 matrix:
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

1-by-1 matrix:
[[3 ]]

z =

2-by-2 matrix:
[[x_0_0,  x_0_1 ]
 [x_1_0,  x_1_1 ]]

no
yes
yes
Here we go
s =

1-by-1 matrix:
[[3 ]]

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

1-by-1 matrix:
[[6 ]]

}

sc =

1-by-1 matrix:
[[3 ]]

rhs =  6

error: member not found
error: called from:
error:    at line -1, column -1
error:   test.m at line 228, column 8

==============================
02. concat.m
Ran 2 tests, 1 fails.
=== end STDOUT ===
make examples_indoc_py in /test 
make examples_indoc_oct in /test 
make examples_indoc_cpp in /test 
make tutorials in /test 
make examples_code_py in /test 
make examples_code_cpp in /test 
== Testing ended Wed, 16 Nov 2011 18:40:03 +0000 ==

