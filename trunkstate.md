The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was eb75e5bcda8cc027177a183341f94f12583062ed -\> a778240099b633dbc7e364d9cb3749eff38908fd. 
Here's the log file: 
```
== Testing started Mon, 14 Nov 2011 10:00:53 +0000 ==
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
==== BEGIN STDOUT ====Microsoft (R) Build Engine Version 4.0.30319.1
[Microsoft .NET Framework, Version 4.0.30319.239]
Copyright (C) Microsoft Corporation 2007. All rights reserved.

Build started 14/11/2011 10:44:26.
Project "X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln" on node 1
 (ALL_BUILD target(s)).
ValidateSolutionConfiguration:
Building solution configuration "Debug|Win32".
ZERO_CHECK:
c:\Program Files (x86)\Microsoft Visual Studio 9.0\Common7\IDE\..\..\vc\vcpack
ages\vcbuild.exe X:\programs\casadi\trunktester\testbed\.buildwin\ZERO_CHECK.vcp
roj "Debug|Win32"
casadi:
c:\Program Files (x86)\Microsoft Visual Studio 9.0\Common7\IDE\..\..\vc\vcpack
ages\vcbuild.exe X:\programs\casadi\trunktester\testbed\.buildwin\casadi\casadi.
tmp_Debug_Win32.vcproj "Debug|Win32"
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(732): warning C4
018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.bui
ldwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(733): warning C4
018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.bui
ldwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1748): warning C
4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.bu
ildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1942): warning C
4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.bu
ildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1908): warning C
4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.bu
ildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1908): warning C
4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.bu
ildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1942): warning C
4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.bu
ildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1942): warning C
4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.bu
ildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1988): warning C
4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.bu
ildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1992): warning C
4800: 'int' : forcing value to bool 'true' or 'false' (performance warning) [X:\
programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1993): warning C
4800: 'int' : forcing value to bool 'true' or 'false' (performance warning) [X:\
programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1988): warning C
4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.bu
ildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1992): warning C
4800: 'int' : forcing value to bool 'true' or 'false' (performance warning) [X:\
programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1993): warning C
4800: 'int' : forcing value to bool 'true' or 'false' (performance warning) [X:\
programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(704): warn
ing C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbe
d\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(1942): war
ning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testb
ed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(732): warn
ing C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbe
d\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(733): warn
ing C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbe
d\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(1908): war
ning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testb
ed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(1748): war
ning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testb
ed\.buildwin\opticon.sln]
..\..\casadi\generic_type.cpp(128): warning C4800: 'int' : forcing value to bool
 'true' or 'false' (performance warning) [X:\programs\casadi\trunktester\testbed
\.buildwin\opticon.sln]
..\..\casadi\generic_type.cpp(203): warning C4018: '<' : signed/unsigned mismatc
h [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
..\..\casadi\generic_type.cpp(212): warning C4018: '<' : signed/unsigned mismatc
h [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
generic_type_internal.obj : warning LNK4221: no public symbols found; archive me
mber will be inaccessible [X:\programs\casadi\trunktester\testbed\.buildwin\opti
con.sln]
casadi_types.obj : warning LNK4221: no public symbols found; archive member will
be inaccessible [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
Deleting file "X:\programs\casadi\trunktester\testbed\.buildwin\casadi\casadi.
tmp_Debug_Win32.vcproj".
del "X:\programs\casadi\trunktester\testbed\.buildwin\casadi\casadi.tmp_Debug_
Win32.vcproj"
casadi_error_handling:
c:\Program Files (x86)\Microsoft Visual Studio 9.0\Common7\IDE\..\..\vc\vcpack
ages\vcbuild.exe X:\programs\casadi\trunktester\testbed\.buildwin\examples\casad
i_error_handling.tmp_Debug_Win32.vcproj "Debug|Win32"
Deleting file "X:\programs\casadi\trunktester\testbed\.buildwin\examples\casad
i_error_handling.tmp_Debug_Win32.vcproj".
del "X:\programs\casadi\trunktester\testbed\.buildwin\examples\casadi_error_ha
ndling.tmp_Debug_Win32.vcproj"
csparse:
c:\Program Files (x86)\Microsoft Visual Studio 9.0\Common7\IDE\..\..\vc\vcpack
ages\vcbuild.exe X:\programs\casadi\trunktester\testbed\.buildwin\external_packa
ges\CSparse\csparse.tmp_Debug_Win32.vcproj "Debug|Win32"
Deleting file "X:\programs\casadi\trunktester\testbed\.buildwin\external_packa
ges\CSparse\csparse.tmp_Debug_Win32.vcproj".
del "X:\programs\casadi\trunktester\testbed\.buildwin\external_packages\CSpars
e\csparse.tmp_Debug_Win32.vcproj"
csparse_interface:
c:\Program Files (x86)\Microsoft Visual Studio 9.0\Common7\IDE\..\..\vc\vcpack
ages\vcbuild.exe X:\programs\casadi\trunktester\testbed\.buildwin\interfaces\csp
arse\csparse_interface.tmp_Debug_Win32.vcproj "Debug|Win32"
Deleting file "X:\programs\casadi\trunktester\testbed\.buildwin\interfaces\csp
arse\csparse_interface.tmp_Debug_Win32.vcproj".
del "X:\programs\casadi\trunktester\testbed\.buildwin\interfaces\csparse\cspar
se_interface.tmp_Debug_Win32.vcproj"
det_minor_mx:
c:\Program Files (x86)\Microsoft Visual Studio 9.0\Common7\IDE\..\..\vc\vcpack
ages\vcbuild.exe X:\programs\casadi\trunktester\testbed\.buildwin\examples\det_m
inor_mx.tmp_Debug_Win32.vcproj "Debug|Win32"
casadi.lib(jacobian_reference.obj) : error LNK2001: unresolved external symbol "
public: virtual class CasADi::MX __thiscall CasADi::MXNode::jac(int)" (?jac@MXNo
de@CasADi@@UAE?AVMX@2@H@Z) [X:\programs\casadi\trunktester\testbed\.buildwin\opt
icon.sln]
casadi.lib(evaluation.obj) : error LNK2001: unresolved external symbol "public:
virtual class CasADi::MX __thiscall CasADi::MXNode::jac(int)" (?jac@MXNode@CasAD
i@@UAE?AVMX@2@H@Z) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln
]
casadi.lib(norm.obj) : error LNK2001: unresolved external symbol "public: virtua
l class CasADi::MX __thiscall CasADi::MXNode::jac(int)" (?jac@MXNode@CasADi@@UAE
?AVMX@2@H@Z) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
casadi.lib(if_else_node.obj) : error LNK2001: unresolved external symbol "public
: virtual class CasADi::MX __thiscall CasADi::MXNode::jac(int)" (?jac@MXNode@Cas
ADi@@UAE?AVMX@2@H@Z) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.s
ln]
casadi.lib(densification.obj) : error LNK2001: unresolved external symbol "publi
c: virtual class CasADi::MX __thiscall CasADi::MXNode::jac(int)" (?jac@MXNode@Ca
sADi@@UAE?AVMX@2@H@Z) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.
sln]
casadi.lib(mx_constant.obj) : error LNK2001: unresolved external symbol "public:
virtual class CasADi::MX __thiscall CasADi::MXNode::jac(int)" (?jac@MXNode@CasA
Di@@UAE?AVMX@2@H@Z) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sl
n]
casadi.lib(mapping.obj) : error LNK2001: unresolved external symbol "public: vir
tual class CasADi::MX __thiscall CasADi::MXNode::jac(int)" (?jac@MXNode@CasADi@@
UAE?AVMX@2@H@Z) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
casadi.lib(multiplication.obj) : error LNK2001: unresolved external symbol "publ
ic: virtual class CasADi::MX __thiscall CasADi::MXNode::jac(int)" (?jac@MXNode@C
asADi@@UAE?AVMX@2@H@Z) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon
.sln]
casadi.lib(multiple_output.obj) : error LNK2001: unresolved external symbol "pub
lic: virtual class CasADi::MX __thiscall CasADi::MXNode::jac(int)" (?jac@MXNode@
CasADi@@UAE?AVMX@2@H@Z) [X:\programs\casadi\trunktester\testbed\.buildwin\optico
n.sln]
X:\programs\casadi\trunktester\testbed\.buildwin\bin\Debug\det_minor_mx.exe : fa
tal error LNK1120: 1 unresolved externals [X:\programs\casadi\trunktester\testbe
d\.buildwin\opticon.sln]
Done Building Project "X:\programs\casadi\trunktester\testbed\.buildwin\opticon.
sln" (ALL_BUILD target(s)) -- FAILED.

Build FAILED.

"X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln" (ALL_BUILD target
) (1) ->
(casadi target) ->
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(732): warning
C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.b
uildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(733): warning
C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.b
uildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1748): warning
C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.
buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1942): warning
C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.
buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1908): warning
C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.
buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1908): warning
C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.
buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1942): warning
C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.
buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1942): warning
C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.
buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1988): warning
C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.
buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1992): warning
C4800: 'int' : forcing value to bool 'true' or 'false' (performance warning) [X
:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1993): warning
C4800: 'int' : forcing value to bool 'true' or 'false' (performance warning) [X
:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1988): warning
C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\testbed\.
buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1992): warning
C4800: 'int' : forcing value to bool 'true' or 'false' (performance warning) [X
:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\matrix\matrix.hpp(1993): warning
C4800: 'int' : forcing value to bool 'true' or 'false' (performance warning) [X
:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(704): wa
rning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\test
bed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(1942): w
arning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\tes
tbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(732): wa
rning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\test
bed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(733): wa
rning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\test
bed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(1908): w
arning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\tes
tbed\.buildwin\opticon.sln]
x:\programs\casadi\trunktester\testbed\casadi\fx\../matrix/matrix.hpp(1748): w
arning C4018: '<' : signed/unsigned mismatch [X:\programs\casadi\trunktester\tes
tbed\.buildwin\opticon.sln]
  ..\..\casadi\generic_type.cpp(128): warning C4800: 'int' : forcing value to bo
ol 'true' or 'false' (performance warning) [X:\programs\casadi\trunktester\testb
ed\.buildwin\opticon.sln]
  ..\..\casadi\generic_type.cpp(203): warning C4018: '<' : signed/unsigned misma
tch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
  ..\..\casadi\generic_type.cpp(212): warning C4018: '<' : signed/unsigned misma
tch [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
generic_type_internal.obj : warning LNK4221: no public symbols found; archive
member will be inaccessible [X:\programs\casadi\trunktester\testbed\.buildwin\op
ticon.sln]
casadi_types.obj : warning LNK4221: no public symbols found; archive member wi
ll be inaccessible [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln
]


"X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln" (ALL_BUILD target
) (1) ->
(det_minor_mx target) ->
casadi.lib(jacobian_reference.obj) : error LNK2001: unresolved external symbol
 "public: virtual class CasADi::MX __thiscall CasADi::MXNode::jac(int)" (?jac@MX
Node@CasADi@@UAE?AVMX@2@H@Z) [X:\programs\casadi\trunktester\testbed\.buildwin\o
pticon.sln]
casadi.lib(evaluation.obj) : error LNK2001: unresolved external symbol "public
: virtual class CasADi::MX __thiscall CasADi::MXNode::jac(int)" (?jac@MXNode@Cas
ADi@@UAE?AVMX@2@H@Z) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.s
ln]
casadi.lib(norm.obj) : error LNK2001: unresolved external symbol "public: virt
ual class CasADi::MX __thiscall CasADi::MXNode::jac(int)" (?jac@MXNode@CasADi@@U
AE?AVMX@2@H@Z) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]
casadi.lib(if_else_node.obj) : error LNK2001: unresolved external symbol "publ
ic: virtual class CasADi::MX __thiscall CasADi::MXNode::jac(int)" (?jac@MXNode@C
asADi@@UAE?AVMX@2@H@Z) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon
.sln]
casadi.lib(densification.obj) : error LNK2001: unresolved external symbol "pub
lic: virtual class CasADi::MX __thiscall CasADi::MXNode::jac(int)" (?jac@MXNode@
CasADi@@UAE?AVMX@2@H@Z) [X:\programs\casadi\trunktester\testbed\.buildwin\optico
n.sln]
casadi.lib(mx_constant.obj) : error LNK2001: unresolved external symbol "publi
c: virtual class CasADi::MX __thiscall CasADi::MXNode::jac(int)" (?jac@MXNode@Ca
sADi@@UAE?AVMX@2@H@Z) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.
sln]
casadi.lib(mapping.obj) : error LNK2001: unresolved external symbol "public: v
irtual class CasADi::MX __thiscall CasADi::MXNode::jac(int)" (?jac@MXNode@CasADi
@@UAE?AVMX@2@H@Z) [X:\programs\casadi\trunktester\testbed\.buildwin\opticon.sln]

casadi.lib(multiplication.obj) : error LNK2001: unresolved external symbol "pu
blic: virtual class CasADi::MX __thiscall CasADi::MXNode::jac(int)" (?jac@MXNode
@CasADi@@UAE?AVMX@2@H@Z) [X:\programs\casadi\trunktester\testbed\.buildwin\optic
on.sln]
casadi.lib(multiple_output.obj) : error LNK2001: unresolved external symbol "p
ublic: virtual class CasADi::MX __thiscall CasADi::MXNode::jac(int)" (?jac@MXNod
e@CasADi@@UAE?AVMX@2@H@Z) [X:\programs\casadi\trunktester\testbed\.buildwin\opti
con.sln]
X:\programs\casadi\trunktester\testbed\.buildwin\bin\Debug\det_minor_mx.exe :
fatal error LNK1120: 1 unresolved externals [X:\programs\casadi\trunktester\test
bed\.buildwin\opticon.sln]

25 Warning(s)
10 Error(s)

Time Elapsed 00:02:26.32
=== end STDOUT ===
== Testing ended Mon, 14 Nov 2011 10:41:56 +0000 ==

