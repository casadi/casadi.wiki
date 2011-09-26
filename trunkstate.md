The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 3b9f0573bc7a1cb232586350e1faa735d194c8ce -\> 529e70e44727d6eb71f358a26a660acee52ec0f6. 
Here's the log file: 
```
== Testing started Mon, 26 Sep 2011 12:34:35 +0000 ==
make unittests_py in /test 
Error occured during 'make unittests_py' in /test.
=== begin STDERR ===
Traceback (most recent call last):
File "internal/test_py.py", line 34, in <module>
t.run()
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 153, in run
self.test(root,name,self.command)
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 174, in test
signal(signal.SIGALRM, alarm_handler)
AttributeError: 'builtin_function_or_method' object has no attribute 'SIGALRM'
make: *** [unittests_py] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck
Running test in python
01. matrix.py
=== end STDOUT ===
make unittests_oct in /test 
Error occured during 'make unittests_oct' in /test.
=== begin STDERR ===
Traceback (most recent call last):
File "internal/test_oct.py", line 16, in <module>
t.run()
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 153, in run
self.test(root,name,self.command)
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 174, in test
signal(signal.SIGALRM, alarm_handler)
AttributeError: 'builtin_function_or_method' object has no attribute 'SIGALRM'
make: *** [unittests_oct] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_oct.py octave
Running test in octave
01. test.m
=== end STDOUT ===
make examples_indoc_py in /test 
Error occured during 'make examples_indoc_py' in /test.
=== begin STDERR ===
Traceback (most recent call last):
File "internal/test_py.py", line 34, in <module>
t.run()
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 153, in run
self.test(root,name,self.command)
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 174, in test
signal(signal.SIGALRM, alarm_handler)
AttributeError: 'builtin_function_or_method' object has no attribute 'SIGALRM'
make: *** [examples_indoc_py] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py '../documentation/examples'
Running test in ../documentation/examples
01. expand.py
=== end STDOUT ===
make examples_indoc_oct in /test 
Error occured during 'make examples_indoc_oct' in /test.
=== begin STDERR ===
Traceback (most recent call last):
File "internal/test_oct.py", line 16, in <module>
t.run()
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 153, in run
self.test(root,name,self.command)
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 174, in test
signal(signal.SIGALRM, alarm_handler)
AttributeError: 'builtin_function_or_method' object has no attribute 'SIGALRM'
make: *** [examples_indoc_oct] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_oct.py '../documentation/examples'
Running test in ../documentation/examples
01. SXFunction_constr_oct.m
=== end STDOUT ===
make examples_indoc_cpp in /test 
Error occured during 'make examples_indoc_cpp' in /test.
=== begin STDERR ===
Traceback (most recent call last):
File "internal/test_cpp.py", line 26, in <module>
t.run()
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 153, in run
self.test(root,name,self.command)
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 174, in test
signal(signal.SIGALRM, alarm_handler)
AttributeError: 'builtin_function_or_method' object has no attribute 'SIGALRM'
make: *** [examples_indoc_cpp] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_cpp.py '../documentation/examples' -memcheck
Running test in ../documentation/examples
01. limitPrinting_c.run
Compiling
Done compiling
=== end STDOUT ===
make tutorials in /test 
Error occured during 'make tutorials' in /test.
=== begin STDERR ===
Traceback (most recent call last):
File "internal/test_py.py", line 34, in <module>
t.run()
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 153, in run
self.test(root,name,self.command)
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 174, in test
signal(signal.SIGALRM, alarm_handler)
AttributeError: 'builtin_function_or_method' object has no attribute 'SIGALRM'
make: *** [tutorials] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py '../documentation/tutorials/python/src' -memcheck
Running test in ../documentation/tutorials/python/src
01. ipopt.py
=== end STDOUT ===
make examples_code_py in /test 
Error occured during 'make examples_code_py' in /test.
=== begin STDERR ===
Traceback (most recent call last):
File "internal/test_py.py", line 34, in <module>
t.run()
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 153, in run
self.test(root,name,self.command)
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 174, in test
signal(signal.SIGALRM, alarm_handler)
AttributeError: 'builtin_function_or_method' object has no attribute 'SIGALRM'
make: *** [examples_code_py] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py '../examples/python' -skipfiles="c_code_generation.py"
Running test in ../examples/python
01. simple_dae.py
=== end STDOUT ===
make examples_code_cpp in /test 
Error occured during 'make examples_code_cpp' in /test.
=== begin STDERR ===
Traceback (most recent call last):
File "internal/test_cppcmake.py", line 21, in <module>
t.run()
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 153, in run
self.test(root,name,self.command)
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 174, in test
signal(signal.SIGALRM, alarm_handler)
AttributeError: 'builtin_function_or_method' object has no attribute 'SIGALRM'
make: *** [examples_code_cpp] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_cppcmake.py '../examples' -skipfiles="test_liftopt.cpp casadi_error_handling.cpp"
Running test in ../examples
01. multiple_shooting_from_scratch.cpp
=== end STDOUT ===
== Testing ended Mon, 26 Sep 2011 12:35:02 +0000 ==

