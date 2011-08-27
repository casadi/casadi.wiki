The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was ebef27950fdcd63f10a83877dc1e65c21adfc59a -\> 0d3f0e7b379ea41acd60c4707d019811c1ae7914. 
Here's the log file: 
```
== Testing started Sat, 27 Aug 2011 02:07:14 +0000 ==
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
04. vdp_single_shooting.py
05. vdp_multiple_shooting.py
06. vdp_collocation.py
In ../examples/python, vdp_collocation.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "vdp_collocation.py", line 263, in <module>
HL = lfcn.hessian()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 13218, in hessian
return _casadi.SXFunction_hessian(self, iind, oind)
RuntimeError: The assertion "isInit()" on line 190 of file "/home/jg/programs/casadi/trunktester/testbed/casadi/fx/fx.cpp" failed. Please notify the CasADi developers.

==============================
07. thermodynamics_example.py
Ran 7 tests, 1 fails.
=== end STDOUT ===
make examples_code_cpp in /test 
== Testing ended Sat, 27 Aug 2011 02:26:03 +0000 ==

