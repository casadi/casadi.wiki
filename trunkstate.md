The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 4ba43b8715a14fd178695ef481123c5b17e60e26 -\> c13d4938c4fd06886c43d87a89716ae90dc109b1. 
Here's the log file: 
```
== Testing started Thu, 01 Mar 2012 03:07:16 +0000 ==
make unittests_py in /test 
make unittests_oct in /test 
make examples_indoc_py in /test 
make examples_indoc_oct in /test 
make examples_indoc_cpp in /test 
make tutorials in /test 
make examples_code_py in /test 
make examples_code_cpp in /test 
Error occured during 'visualstudio'.
=== begin STDERR ===
=== end STDERR ===
=== begin STDOUT ===
fail
builddir is there. Cleaning it up.
Cmake step.
Error occured during cmake generation phase. Return code 1.
==== BEGIN STDERR ====
CMake Error at cmake_modules/FindLLVM.cmake:14 (string):
string sub-command REPLACE requires at least four arguments.
Call Stack (most recent call first):
experimental/joel/CMakeLists.txt:8 (find_package)


CMake Error at cmake_modules/FindLLVM.cmake:27 (string):
string sub-command REPLACE requires at least four arguments.
Call Stack (most recent call first):
experimental/joel/CMakeLists.txt:8 (find_package)



==== END STDERR ====
==== BEGIN STDOUT ====
-- Check for working C compiler using: Visual Studio 9 2008
-- Check for working C compiler using: Visual Studio 9 2008 -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working CXX compiler using: Visual Studio 9 2008
-- Check for working CXX compiler using: Visual Studio 9 2008 -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Try OpenMP C flag = [-fopenmp]
-- Performing Test OpenMP_FLAG_DETECTED
-- Performing Test OpenMP_FLAG_DETECTED - Failed
-- Try OpenMP C flag = [/openmp]
-- Performing Test OpenMP_FLAG_DETECTED
-- Performing Test OpenMP_FLAG_DETECTED - Failed
-- Try OpenMP C flag = [-Qopenmp]
-- Performing Test OpenMP_FLAG_DETECTED
-- Performing Test OpenM
=== end STDOUT ===
== Testing ended Thu, 01 Mar 2012 04:25:54 +0000 ==

