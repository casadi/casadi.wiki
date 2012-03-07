The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was dbf7346ea577dad76377c4c9c52d08eba05b7caa -\> a0cd2fb1c08b91f21b1529c11caf4d7e45c526d6. 
Here's the log file: 
```
== Testing started Wed, 07 Mar 2012 03:07:13 +0000 ==
make unittests_py in /test 
make unittests_oct in /test 
make examples_indoc_py in /test 
make examples_indoc_oct in /test 
make examples_indoc_cpp in /test 
make tutorials in /test 
make examples_code_py in /test 
Error occured during 'make examples_code_py' in /test.
=== begin STDERR ===
make: *** [examples_code_py] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py '../examples/python' -skipfiles="c_code_generation.py"
Running test in ../examples/python
01. simple_dae.py
02. sundials_testing.py
03. biegler_10_1.py
04. dae_collocation.py
In ../examples/python, dae_collocation.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "dae_collocation.py", line 254, in <module>
    [ick] = icfcn.call([0., XD[0][0][0], XA[0][0][0], U[0], P])
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 12312, in call
return _casadi.FX_call(self, *args)
RuntimeError: The assertion "dep[i].size1()==fcn.input(i).size1() && dep[i].size2()==fcn.input(i).size2()" on line 46 of file "/home/jg/programs/casadi/trunktester/testbed/casadi/mx/evaluation.cpp" failed. 
Evaluation::shapes of passed-in dependencies should match shapes of inputs of function.
Input argument 2 has shape (0,0) while a shape (0,1) was supplied.


==============================
05. vdp_single_shooting.py
06. vdp_multiple_shooting.py
07. vdp_indirect_single_shooting.py
08. lqr_control.py
09. vdp_collocation.py
10. thermodynamics_example.py
Ran 10 tests, 1 fails.
=== end STDOUT ===
make examples_code_cpp in /test 
== Testing ended Wed, 07 Mar 2012 04:36:57 +0000 ==

