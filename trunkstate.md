The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was cd0a8fb1b09f5f9d5f06aaf573e87783e332cc69 -\> 232eb15c1c7d1b490a7fde045aba8c48b1c70807. 
Here's the log file: 
```
== Testing started Tue, 29 Nov 2011 10:01:11 +0000 ==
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
Build step.
Error occured during Visual studio build. Return code 1.
==== BEGIN STDOUT ====

==== END STDOUT ====
==== BEGIN STDOUT ====
Microsoft (R) Build Engine Version 4.0.30319.1
[Microsoft .NET Framework, Version 4.0.30319.239]
Copyright (C) Microsoft Corporation 2007. All rights reserved.

Build started 29/11/2011 11:48:36.
Project "X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln" on node 1 (ALL_BUILD target(s)).
ValidateSolutionConfiguration:
Building solution configuration "Debug|Win32".
ZERO_CHECK:
c:\Program Files (x86)\Microsoft Visual Studio 9.0\Common7\IDE\..\..\vc\vcpackages\vcbuild.exe X:\programs\casadi\trunktester\testbed\.buildwin\ZERO_CHECK.vcproj "Debug|Win32" 
casadi:
c:\Program Files (x86)\Microsoft Visual Studio 9.0\Common7\IDE\..\..\vc\vcpackages\vcbuild.exe X:\programs\casadi\trunktester\testbed\.buildwin\casadi\casadi.tmp_Debug_Win32.vcproj "Debug|Win32" 
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1950): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\fx\function_io.cpp(37): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\fx\function_io.cpp(39): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(749): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(750): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1756): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1950): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1916): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1916): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1950): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1950): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1916): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1916): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1996): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(2000): warning C4800: 'int' : forcing value to bool 'true' or 'false' (performance warning) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(2001): warning C4800: 'int' : forcing value to bool 'true' or 'false' (performance warning) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1996): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(2000): warning C4800: 'int' : forcing value to bool 'true' or 'false' (performance warning) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(2001): warning C4800: 'int' : forcing value to bool 'true' or 'false' (performance warning) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(721): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(1950): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(749): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(750): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(1916): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(1756): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\sparsity_tools.cpp(112): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\sparsity_tools.cpp(121): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\sparsity_tools.cpp(132): warning C4101: 'oor' : unreferenced local variable [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\sparsity_tools.cpp(155): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\sparsity_tools.cpp(165): warning C4101: 'oor' : unreferenced local variable [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\sparsity_tools.cpp(226): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\sparsity_tools.cpp(232): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\sparsity_tools.cpp(252): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\sparsity_tools.cpp(257): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\sparsity_tools.cpp(289): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(57): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(69): warning C4018: '>' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(77): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(732): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(2127): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(2139): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(2140): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(2141): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(2304): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity_internal.cpp(2349): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\matrix\crs_sparsity.cpp(314): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\mx\mx.cpp(432): warning C4715: 'CasADi::MX::repmat' : not all control paths return a value [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\options_functionality.cpp(85): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\options_functionality.cpp(96): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\options_functionality.cpp(126): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\options_functionality.cpp(206): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\shared_object.cpp(129): warning C4800: 'const CasADi::SharedObjectNode *' : forcing value to bool 'true' or 'false' (performance warning) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\options_functionality.cpp(100): error C4716: 'CasADi::OptionsFunctionalityNode::getBestMatches' : must return a value [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
Done Building Project "X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln" (ALL_BUILD target(s)) -- FAILED.

Build FAILED.

"X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln" (ALL_BUILD target) (1) ->
(casadi target) -> 
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1950): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\fx\function_io.cpp(37): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\fx\function_io.cpp(39): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(749): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(750): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1756): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1950): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1916): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1916): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1950): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1950): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1916): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1916): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1996): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(2000): warning C4800: 'int' : forcing value to bool 'true' or 'false' (performance warning) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(2001): warning C4800: 'int' : forcing value to bool 'true' or 'false' (performance warning) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1996): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(2000): warning C4800: 'int' : forcing value to bool 'true' or 'false' (performance warning) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(2001): warning C4800: 'int' : forcing value to bool 'true' or 'false' (performance warning) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(721): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(1950): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(749): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(750): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(1916): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(1756): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\sparsity_tools.cpp(112): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\sparsity_tools.cpp(121): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\sparsity_tools.cpp(132): warning C4101: 'oor' : unreferenced local variable [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\sparsity_tools.cpp(155): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\sparsity_tools.cpp(165): warning C4101: 'oor' : unreferenced local variable [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\sparsity_tools.cpp(226): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\sparsity_tools.cpp(232): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\sparsity_tools.cpp(252): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\sparsity_tools.cpp(257): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\sparsity_tools.cpp(289): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(57): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(69): warning C4018: '>' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(77): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(732): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(2127): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(2139): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(2140): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(2141): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(2304): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity_internal.cpp(2349): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\matrix\crs_sparsity.cpp(314): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\mx\mx.cpp(432): warning C4715: 'CasADi::MX::repmat' : not all control paths return a value [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\options_functionality.cpp(85): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\options_functionality.cpp(96): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\options_functionality.cpp(126): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\options_functionality.cpp(206): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\shared_object.cpp(129): warning C4800: 'const CasADi::SharedObjectNode *' : forcing value to bool 'true' or 'false' (performance warning) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]


"X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln" (ALL_BUILD target) (1) ->
(casadi target) -> 
x:\programs\casadi\trunktester\testbed\casadi\options_functionality.cpp(100): error C4716: 'CasADi::OptionsFunctionalityNode::getBestMatches' : must return a value [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]

52 Warning(s)
1 Error(s)

Time Elapsed 00:05:15.93

==== END STDOUT ====

=== end STDOUT ===
== Testing ended Tue, 29 Nov 2011 10:53:53 +0000 ==

