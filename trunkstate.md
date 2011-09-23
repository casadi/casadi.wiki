The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 5261e11b713c25985928bb5ab3584931fde78832 -\> 1da6e9ec5089c15ba3404332472b6a17ee6f99af. 
Here's the log file: 
```
== Testing started Fri, 23 Sep 2011 09:50:28 +0000 ==
make unittests_py in /test 
make unittests_oct in /test 
make examples_indoc_py in /test 
make examples_indoc_oct in /test 
make examples_indoc_cpp in /test 
make tutorials in /test 
make examples_code_py in /test 
make examples_code_cpp in /test 
Error occured during 'make examples_code_cpp' in /test.
=== begin STDERR ===
make: *** [examples_code_cpp] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_cppcmake.py '../examples' -skipfiles="test_liftopt.cpp casadi_error_handling.cpp"
Running test in ../examples
01. multiple_shooting_from_scratch.cpp
02. sundials_testing.cpp
03. rocket_mx_and_sx.cpp
04. rocket_ipopt_sundials.cpp
05. test_csparse_casadi.cpp
06. rocket_ipopt.cpp
07. det_minor_mx.cpp
Timout.
=== end STDOUT ===
== Testing ended Fri, 23 Sep 2011 12:09:58 +0000 ==

