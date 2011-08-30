The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 8b4064f497e0c18d5cd0b0c5448896e8d21294d7 -\> fffea87f389e1108e8ef2fbb9ff4632df066e8a1. 
Here's the log file: 
```
== Testing started Tue, 30 Aug 2011 13:16:56 +0000 ==
make unittests_py in /test 
Error occured during 'make unittests_py' in /test.
=== begin STDERR ===
Traceback (most recent call last):
File "internal/test_py.py", line 6, in <module>
from testsuite import TestSuite
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 101
t0 = time.clock()z
                     ^
SyntaxError: invalid syntax
make: *** [unittests_py] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck
=== end STDOUT ===
make unittests_oct in /test 
Error occured during 'make unittests_oct' in /test.
=== begin STDERR ===
Traceback (most recent call last):
File "internal/test_oct.py", line 5, in <module>
from testsuite import TestSuite
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 101
t0 = time.clock()z
                     ^
SyntaxError: invalid syntax
make: *** [unittests_oct] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_oct.py octave
=== end STDOUT ===
make examples_indoc_py in /test 
Error occured during 'make examples_indoc_py' in /test.
=== begin STDERR ===
Traceback (most recent call last):
File "internal/test_py.py", line 6, in <module>
from testsuite import TestSuite
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 101
t0 = time.clock()z
                     ^
SyntaxError: invalid syntax
make: *** [examples_indoc_py] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py '../documentation/examples'
=== end STDOUT ===
make examples_indoc_oct in /test 
Error occured during 'make examples_indoc_oct' in /test.
=== begin STDERR ===
Traceback (most recent call last):
File "internal/test_oct.py", line 5, in <module>
from testsuite import TestSuite
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 101
t0 = time.clock()z
                     ^
SyntaxError: invalid syntax
make: *** [examples_indoc_oct] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_oct.py '../documentation/examples'
=== end STDOUT ===
make examples_indoc_cpp in /test 
Error occured during 'make examples_indoc_cpp' in /test.
=== begin STDERR ===
Traceback (most recent call last):
File "internal/test_cpp.py", line 5, in <module>
from testsuite import TestSuite
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 101
t0 = time.clock()z
                     ^
SyntaxError: invalid syntax
make: *** [examples_indoc_cpp] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_cpp.py '../documentation/examples' -memcheck
=== end STDOUT ===
make tutorials in /test 
Error occured during 'make tutorials' in /test.
=== begin STDERR ===
Traceback (most recent call last):
File "internal/test_py.py", line 6, in <module>
from testsuite import TestSuite
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 101
t0 = time.clock()z
                     ^
SyntaxError: invalid syntax
make: *** [tutorials] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py '../documentation/tutorials/python/src' -memcheck
=== end STDOUT ===
make examples_code_py in /test 
Error occured during 'make examples_code_py' in /test.
=== begin STDERR ===
Traceback (most recent call last):
File "internal/test_py.py", line 6, in <module>
from testsuite import TestSuite
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 101
t0 = time.clock()z
                     ^
SyntaxError: invalid syntax
make: *** [examples_code_py] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py '../examples/python' -skipfiles="c_code_generation.py"
=== end STDOUT ===
make examples_code_cpp in /test 
Error occured during 'make examples_code_cpp' in /test.
=== begin STDERR ===
Traceback (most recent call last):
File "internal/test_cppcmake.py", line 9, in <module>
from testsuite import TestSuite
File "/home/jg/programs/casadi/trunktester/testbed/test/internal/testsuite.py", line 101
t0 = time.clock()z
                     ^
SyntaxError: invalid syntax
make: *** [examples_code_cpp] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_cppcmake.py '../examples' -skipfiles="test_liftopt.cpp casadi_error_handling.cpp"
=== end STDOUT ===
== Testing ended Tue, 30 Aug 2011 13:34:35 +0000 ==

