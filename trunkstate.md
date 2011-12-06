The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was a655a7916e090a170deedb8e067b07bd41fae073 -\> 9500ba3ca77468faeacaf4c39a83ab8a70db1a4e. 
Here's the log file: 
```
== Testing started Tue, 06 Dec 2011 03:07:14 +0000 ==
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
CMake Error at C:/Program Files (x86)/CMake 2.8/share/cmake-2.8/Modules/CMakeTestCCompiler.cmake:52 (MESSAGE):
The C compiler "cl" is not able to compile a simple test program.

It fails with the following output:

Change Dir: X:/programs/casadi/trunktester/testbed/.buildwin/CMakeFiles/CMakeTmp

  

Run Build Command:c:\PROGRA~2\MICROS~1.0\Common7\IDE\VCExpress.exe
CMAKE_TRY_COMPILE.sln /build Debug /project cmTryCompileExec

  

Microsoft (R) Visual C++ Express Edition Version 9.0.30729.1.

Copyright (C) Microsoft Corp 2007.  All rights reserved.

1>------ Build started: Project: cmTryCompileExec, Configuration: Debug
Win32 ------

1>Compiling...

1>Microsoft (R) 32-bit C/C++ Optimizing Compiler Version 15.00.30729.01 for
80x86

1>Copyright (C) Microsoft Corporation.  All rights reserved.

1>cl /Od /D "WIN32" /D "_WINDOWS" /D "_DEBUG" /D "CMAKE_INTDIR=\"Debug\""
  /D "_MBCS" /FD /RTC1 /MDd /Fo"cmTryCompileExec.dir\Debug\\"
  /Fd"X:\programs\casadi\trunktester\testbed\.buildwin\CMakeFiles\CMakeTmp\Debug/cmTryCompileExec.pdb"
  /W3 /c /Zi /TC /Zm1000

1> .\testCCompiler.c

1>testCCompiler.c

1>Compiling manifest to resources...

1>Microsoft (R) Windows (R) Resource Compiler Version 6.1.6723.1

1>Copyright (C) Microsoft Corporation.  All rights reserved.

1>Linking...

1>Embedding manifest...

1>Microsoft (R) Windows (R) Resource Compiler Version 6.1.6723.1

1>Copyright (C) Microsoft Corporation.  All rights reserved.

1>Build log was saved at
  "file://x:\programs\casadi\trunktester\testbed\.buildwin\CMakeFiles\CMakeTmp\cmTryCompileExec.dir\Debug\BuildLog.htm"


1>cmTryCompileExec - 0 error(s), 0 warning(s)

  ========== Build: 1 succeeded, 0 failed, 0 up-to-date, 0 skipped
  ==========

  

  

CMake will not be able to correctly generate this project.
Call Stack (most recent call first):
CMakeLists.txt:2 (project)



==== END STDERR ====
==== BEGIN STDOUT ====
-- Check for working C compiler using: Visual Studio 9 2008
-- Check for working C compiler using: Visual Studio 9 2008 -- broken
-- Configuring incomplete, errors occurred!

==== END STDOUT ====

=== end STDOUT ===
== Testing ended Tue, 06 Dec 2011 05:02:28 +0000 ==

