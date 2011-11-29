The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was cd0a8fb1b09f5f9d5f06aaf573e87783e332cc69 -\> a6eb5d5d82f68711e067c3ab1400f8a8b4f7f9b0. 
Here's the log file: 
```
== Testing started Tue, 29 Nov 2011 11:00:55 +0000 ==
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

Build started 29/11/2011 12:47:43.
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
..\..\casadi\options_functionality.cpp(128): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\options_functionality.cpp(208): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\shared_object.cpp(129): warning C4800: 'const CasADi::SharedObjectNode *' : forcing value to bool 'true' or 'false' (performance warning) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
fx_tools.obj : warning LNK4221: no public symbols found; archive member will be inaccessible [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
matrix.obj : warning LNK4221: no public symbols found; archive member will be inaccessible [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
generic_type_internal.obj : warning LNK4221: no public symbols found; archive member will be inaccessible [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
casadi_types.obj : warning LNK4221: no public symbols found; archive member will be inaccessible [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
Deleting file "X:\programs\casadi\trunktester\testbed\.buildwin\casadi\casadi.tmp_Debug_Win32.vcproj".
del "X:\programs\casadi\trunktester\testbed\.buildwin\casadi\casadi.tmp_Debug_Win32.vcproj"
casadi_error_handling:
c:\Program Files (x86)\Microsoft Visual Studio 9.0\Common7\IDE\..\..\vc\vcpackages\vcbuild.exe X:\programs\casadi\trunktester\testbed\.buildwin\examples\cplusplus\casadi_error_handling.tmp_Debug_Win32.vcproj "Debug|Win32" 
Deleting file "X:\programs\casadi\trunktester\testbed\.buildwin\examples\cplusplus\casadi_error_handling.tmp_Debug_Win32.vcproj".
del "X:\programs\casadi\trunktester\testbed\.buildwin\examples\cplusplus\casadi_error_handling.tmp_Debug_Win32.vcproj"
csparse:
c:\Program Files (x86)\Microsoft Visual Studio 9.0\Common7\IDE\..\..\vc\vcpackages\vcbuild.exe X:\programs\casadi\trunktester\testbed\.buildwin\external_packages\CSparse\csparse.tmp_Debug_Win32.vcproj "Debug|Win32" 
..\..\..\external_packages\CSparse\Source\cs_qr.c(13): warning C4244: '=' : conversion from 'const double' to 'int', possible loss of data [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\..\external_packages\CSparse\Source\cs_qr.c(13): warning C4244: '=' : conversion from 'const double' to 'int', possible loss of data [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\..\external_packages\CSparse\Source\cs_lu.c(11): warning C4244: '=' : conversion from 'const double' to 'int', possible loss of data [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\..\external_packages\CSparse\Source\cs_lu.c(11): warning C4244: '=' : conversion from 'const double' to 'int', possible loss of data [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\..\external_packages\CSparse\Source\cs_amd.c(31): warning C4244: '=' : conversion from 'double' to 'int', possible loss of data [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
Deleting file "X:\programs\casadi\trunktester\testbed\.buildwin\external_packages\CSparse\csparse.tmp_Debug_Win32.vcproj".
del "X:\programs\casadi\trunktester\testbed\.buildwin\external_packages\CSparse\csparse.tmp_Debug_Win32.vcproj"
csparse_interface:
c:\Program Files (x86)\Microsoft Visual Studio 9.0\Common7\IDE\..\..\vc\vcpackages\vcbuild.exe X:\programs\casadi\trunktester\testbed\.buildwin\interfaces\csparse\csparse_interface.tmp_Debug_Win32.vcproj "Debug|Win32" 
Deleting file "X:\programs\casadi\trunktester\testbed\.buildwin\interfaces\csparse\csparse_interface.tmp_Debug_Win32.vcproj".
del "X:\programs\casadi\trunktester\testbed\.buildwin\interfaces\csparse\csparse_interface.tmp_Debug_Win32.vcproj"
det_minor_mx:
c:\Program Files (x86)\Microsoft Visual Studio 9.0\Common7\IDE\..\..\vc\vcpackages\vcbuild.exe X:\programs\casadi\trunktester\testbed\.buildwin\examples\cplusplus\det_minor_mx.tmp_Debug_Win32.vcproj "Debug|Win32" 
Deleting file "X:\programs\casadi\trunktester\testbed\.buildwin\examples\cplusplus\det_minor_mx.tmp_Debug_Win32.vcproj".
del "X:\programs\casadi\trunktester\testbed\.buildwin\examples\cplusplus\det_minor_mx.tmp_Debug_Win32.vcproj"
integration:
c:\Program Files (x86)\Microsoft Visual Studio 9.0\Common7\IDE\..\..\vc\vcpackages\vcbuild.exe X:\programs\casadi\trunktester\testbed\.buildwin\integration\integration.tmp_Debug_Win32.vcproj "Debug|Win32" 
Deleting file "X:\programs\casadi\trunktester\testbed\.buildwin\integration\integration.tmp_Debug_Win32.vcproj".
del "X:\programs\casadi\trunktester\testbed\.buildwin\integration\integration.tmp_Debug_Win32.vcproj"
nonlinear_programming:
c:\Program Files (x86)\Microsoft Visual Studio 9.0\Common7\IDE\..\..\vc\vcpackages\vcbuild.exe X:\programs\casadi\trunktester\testbed\.buildwin\
onlinear_programming\
onlinear_programming.tmp_Debug_Win32.vcproj "Debug|Win32" 
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1950): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1916): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
Deleting file "X:\programs\casadi\trunktester\testbed\.buildwin\
onlinear_programming\
onlinear_programming.tmp_Debug_Win32.vcproj".
del "X:\programs\casadi\trunktester\testbed\.buildwin\
onlinear_programming\
onlinear_programming.tmp_Debug_Win32.vcproj"
ooqp_interface:
c:\Program Files (x86)\Microsoft Visual Studio 9.0\Common7\IDE\..\..\vc\vcpackages\vcbuild.exe X:\programs\casadi\trunktester\testbed\.buildwin\interfaces\ooqp\ooqp_interface.tmp_Debug_Win32.vcproj "Debug|Win32" 
x:\programs\casadi\trunktester\testbed\interfaces\ooqp\ooqp_internal.hpp(27): fatal error C1083: Cannot open include file: 'QpGenData.h': No such file or directory [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\interfaces\ooqp\ooqp_internal.hpp(27): fatal error C1083: Cannot open include file: 'QpGenData.h': No such file or directory [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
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
  ..\..\casadi\options_functionality.cpp(128): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\options_functionality.cpp(208): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\shared_object.cpp(129): warning C4800: 'const CasADi::SharedObjectNode *' : forcing value to bool 'true' or 'false' (performance warning) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
fx_tools.obj : warning LNK4221: no public symbols found; archive member will be inaccessible [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
matrix.obj : warning LNK4221: no public symbols found; archive member will be inaccessible [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
generic_type_internal.obj : warning LNK4221: no public symbols found; archive member will be inaccessible [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
casadi_types.obj : warning LNK4221: no public symbols found; archive member will be inaccessible [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]


"X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln" (ALL_BUILD target) (1) ->
(csparse target) -> 
  ..\..\..\external_packages\CSparse\Source\cs_qr.c(13): warning C4244: '=' : conversion from 'const double' to 'int', possible loss of data [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\..\external_packages\CSparse\Source\cs_qr.c(13): warning C4244: '=' : conversion from 'const double' to 'int', possible loss of data [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\..\external_packages\CSparse\Source\cs_lu.c(11): warning C4244: '=' : conversion from 'const double' to 'int', possible loss of data [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\..\external_packages\CSparse\Source\cs_lu.c(11): warning C4244: '=' : conversion from 'const double' to 'int', possible loss of data [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\..\external_packages\CSparse\Source\cs_amd.c(31): warning C4244: '=' : conversion from 'double' to 'int', possible loss of data [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]


"X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln" (ALL_BUILD target) (1) ->
(nonlinear_programming target) -> 
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1950): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1916): warning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]


"X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln" (ALL_BUILD target) (1) ->
(ooqp_interface target) -> 
x:\programs\casadi\trunktester\testbed\interfaces\ooqp\ooqp_internal.hpp(27): fatal error C1083: Cannot open include file: 'QpGenData.h': No such file or directory [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\interfaces\ooqp\ooqp_internal.hpp(27): fatal error C1083: Cannot open include file: 'QpGenData.h': No such file or directory [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]

63 Warning(s)
2 Error(s)

Time Elapsed 00:06:54.77

==== END STDOUT ====

=== end STDOUT ===
== Testing ended Tue, 29 Nov 2011 11:54:11 +0000 ==

