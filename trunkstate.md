The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was d9fa8ce87783b451410ea4c889c7caff613d4ed1 -\> 5f3d2069a6482fb8fccf634d146090cefce2b79f. 
Here's the log file: 
```
== Testing started Sun, 23 Oct 2011 02:07:36 +0000 ==
make unittests_py in /test 
make unittests_oct in /test 
make examples_indoc_py in /test 
make examples_indoc_oct in /test 
make examples_indoc_cpp in /test 
make tutorials in /test 
make examples_code_py in /test 
Error occured during 'make examples_code_py' in /test.
=== begin STDERR ===
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py '../examples/python' -skipfiles="c_code_generation.py"
Running test in ../examples/python
01. simple_dae.py
02. sundials_testing.py
03. biegler_10_1.py
04. vdp_single_shooting.py
05. vdp_multiple_shooting.py
06. vdp_indirect_single_shooting.py
07. vdp_collocation.py
08. thermodynamics_example.py
In ../examples/python/modelica/fritzson_application_examples, thermodynamics_example.py failed:
==============================
returncode:  1
JVM started.

Traceback (most recent call last):
File "thermodynamics_example.py", line 35, in <module>
parser = FMIParser('BasicVolumeMassConservation.xml')
NameError: name 'FMIParser' is not defined

==============================
Ran 8 tests, 1 fails.
=== end STDOUT ===
make examples_code_cpp in /test 
== Testing ended Sun, 23 Oct 2011 02:43:24 +0000 ==

