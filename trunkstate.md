The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was d0f41b04fda6dbbd0a4d246956c1a4add0fa0848 -\> 8586d32dac78a7af503b27b693228b7130f9a650. 
Here's the log file: 
```
== Testing started Wed, 05 Oct 2011 02:07:08 +0000 ==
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
builddir is there.
Error occured during Visual studio build. Return code 1.
==== BEGIN STDOUT ====

==== END STDOUT ====
==== BEGIN STDOUT ====
Microsoft (R) Build Engine Version 4.0.30319.1
[Microsoft .NET Framework, Version 4.0.30319.237]
Copyright (C) Microsoft Corporation 2007. All rights reserved.

Build started 5/10/2011 4:44:01.
Project "X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln" on node 1 (ALL_BUILD target(s)).
ValidateSolutionConfiguration:
Building solution configuration "Debug|Win32".
ZERO_CHECK:
c:\Program Files (x86)\Microsoft Visual Studio 9.0\Common7\IDE\..\..\vc\vcpackages\vcbuild.exe X:\programs\casadi\trunktester\testbed\.buildwin\ZERO_CHECK.vcproj "Debug|Win32" 
casadi:
c:\Program Files (x86)\Microsoft Visual Studio 9.0\Common7\IDE\..\..\vc\vcpackages\vcbuild.exe X:\programs\casadi\trunktester\testbed\.buildwin\casadi\casadi.tmp_Debug_Win32.vcproj "Debug|Win32" 
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(691): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(1922): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(719): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(720): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(1888): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(1735): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\sparsity_tools.cpp(112): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\sparsity_tools.cpp(121): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\sparsity_tools.cpp(132): warning C4101: 'oor' : unreferenced local variable [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\sparsity_tools.cpp(157): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\sparsity_tools.cpp(167): warning C4101: 'oor' : unreferenced local variable [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\sparsity_tools.cpp(230): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\sparsity_tools.cpp(236): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\sparsity_tools.cpp(256): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\sparsity_tools.cpp(261): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\sparsity_tools.cpp(293): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(57): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(73): warning C4018: '>' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(81): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(736): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(1164): error C2276: '&' : illegal operation on bound member function expression [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(2133): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(2145): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(2146): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(2147): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(2310): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(2355): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity.cpp(314): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
Done Building Project "X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln" (ALL_BUILD target(s)) -- FAILED.

Build FAILED.

"X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln" (ALL_BUILD target) (1) ->
(casadi target) -> 
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(691): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(1922): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(719): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(720): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(1888): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(1735): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\sparsity_tools.cpp(112): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\sparsity_tools.cpp(121): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\sparsity_tools.cpp(132): warning C4101: 'oor' : unreferenced local variable [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\sparsity_tools.cpp(157): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\sparsity_tools.cpp(167): warning C4101: 'oor' : unreferenced local variable [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\sparsity_tools.cpp(230): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\sparsity_tools.cpp(236): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\sparsity_tools.cpp(256): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\sparsity_tools.cpp(261): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\sparsity_tools.cpp(293): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(57): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(73): warning C4018: '>' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(81): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(736): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(2133): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(2145): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(2146): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(2147): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(2310): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(2355): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity.cpp(314): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]


"X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln" (ALL_BUILD target) (1) ->
(casadi target) -> 
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(1164): error C2276: '&' : illegal operation on bound member function expression [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]

27 Warning(s)
1 Error(s)

Time Elapsed 00:00:32.46

==== END STDOUT ====

=== end STDOUT ===
== Testing ended Wed, 05 Oct 2011 02:44:34 +0000 ==

