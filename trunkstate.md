The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 673c1aa1c5fb4148f13326b483ddf06ef0d3e684 -\> 1bae2b2ec63f342115d774a6a8c5de7ce5efcd9d. 
Here's the log file: 
```
== Testing started Fri, 25 Nov 2011 03:07:55 +0000 ==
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
=== end STDERR ===
=== begin STDOUT ===
python internal/test_cppcmake.py '../examples/cplusplus' -skipfiles="test_liftopt.cpp casadi_error_handling.cpp"
Running test in ../examples/cplusplus
01. multiple_shooting_from_scratch.cpp
02. sundials_testing.cpp
03. rocket_mx_and_sx.cpp
04. rocket_ipopt_sundials.cpp
05. test_csparse_casadi.cpp
06. rocket_ipopt.cpp
07. det_minor_mx.cpp
08. vdp_multiple_shooting.cpp
09. cstr.cpp
In ../examples/cplusplus, cstr.cpp failed:
==============================
returncode:  -6

terminate called after throwing an instance of 'CasADi::CasadiException'
what():  XMLParser::loadFile: Cound not open ../../examples/xml_files/cstr.xml

==============================
10. test_superlu_casadi.cpp
Ran 10 tests, 1 fails.
=== end STDOUT ===
== Testing ended Fri, 25 Nov 2011 03:46:07 +0000 ==

