The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 1508f224e882067e34d868019d3f1ac21de486b5 -\> 661e579a2b9e07a059627079de405d0b8a55d261. 
Here's the log file: 
```
== Testing started Sat, 17 Mar 2012 03:07:15 +0000 ==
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
python internal/test_cppcmake.py '../examples/cplusplus' -skipfiles="test_liftopt.cpp casadi_error_handling.cpp"
Running test in ../examples/cplusplus
01. multiple_shooting_from_scratch.cpp
02. sundials_testing.cpp
03. rocket_mx_and_sx.cpp
04. rocket_single_shooting.cpp
05. ipopt_nl.cpp
In ../examples/cplusplus, ipopt_nl.cpp failed:
==============================
returncode:  -6

terminate called after throwing an instance of 'CasADi::CasadiException'
what():  The assertion "argc==2" on line 40 of file "/home/jg/programs/casadi/trunktester/testbed/examples/cplusplus/ipopt_nl.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


==============================
06. test_csparse_casadi.cpp
07. rocket_ipopt.cpp
08. det_minor_mx.cpp
09. vdp_multiple_shooting.cpp
10. cstr.cpp
11. test_superlu_casadi.cpp
Ran 11 tests, 1 fails.
=== end STDOUT ===
== Testing ended Sat, 17 Mar 2012 06:54:55 +0000 ==

```