The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was 0cf1cb48aa461294c75bcc664c2e9ea42f32840d, changelist caaf97b, 0cf1cb4. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" # No memory checks
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. symbolic.py
07. sdp.py
08. implicitfunction.py
09. integration.py
10. simulator.py
11. typemaps_futurediv.py
12. matrix.py
13. ocp.py
14. mx.py
15. nlp.py
16. vectortools.py
17. fx.py
18. ad.py
19. sx.py
20. mx_jacobian_sparsity.py
Ran 20 tests, 0 fails.
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="memcheck-memcheck"
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. symbolic.py
07. sdp.py
08. implicitfunction.py
09. integration.py
10. simulator.py
11. typemaps_futurediv.py
12. matrix.py
13. ocp.py
14. mx.py
15. nlp.py
16. vectortools.py
17. fx.py
18. ad.py
19. sx.py
20. mx_jacobian_sparsity.py
Ran 20 tests, 0 fails.
python internal/test_oct.py octave
Running test in octave
01. concat.m
02. test.m
Ran 2 tests, 0 fails.
python internal/test_py.py '../documentation/examples'
Running test in ../documentation/examples
01. expand.py
02. pyfunction.py
03. parallelizer.py
04. ssym.py
05. jacSparsity.py
06. generateCode.py
07. SXFunction_constr_py.py
08. symbolicsubstitution.py
09. countNodes.py
10. tolerance.py
11. simulator.py
12. controlsimulator.py
13. monodromy.py
14. idas.py
15. jacobian.py
16. dulmageMendelsohn.py
17. coloring.py
18. stronglyConnectedComponents.py
19. createParent.py
20. veccat.py
21. limitPrinting.py
22. printme.py
23. dotdraw.py
24. callback.py
25. KinsolSolver.py
26. exacthessian.py
27. ipopt.py
28. LinearSolver.py
29. minmax.py
30. minmax.py
Ran 30 tests, 0 fails.
python internal/test_oct.py '../documentation/examples'
Running test in ../documentation/examples
01. SXFunction_constr_oct.m
Ran 1 tests, 0 fails.
python internal/test_cpp.py '../documentation/examples' -memcheck
Compiling
make[1]: Entering directory `/home/casadibot/slaves/linuxbot/full/source/documentation/examples'
cp SX/SXaddition.cc _temp.cc
ctemplate/compiler.sh _temp
ctemplate/linker.sh _temp
rm _temp.cc _temp.o
mv _temp.run SX/SXaddition.run
cp misc/all.cc _temp.cc
ctemplate/compiler.sh _temp
ctemplate/linker.sh _temp
rm _temp.cc _temp.o
mv _temp.run misc/all.run
cp misc/limitPrinting_c.cc _temp.cc
ctemplate/compiler.sh _temp
ctemplate/linker.sh _temp
make[1]: Leaving directory `/home/casadibot/slaves/linuxbot/full/source/documentation/examples'

/home/casadibot/slaves/linuxbot/full/source/build/lib/libcasadi.a(external_function_internal.o): In function `CasADi::ExternalFunctionInternal::~ExternalFunctionInternal()':
external_function_internal.cpp:(.text+0x44): undefined reference to `dlclose'
/home/casadibot/slaves/linuxbot/full/source/build/lib/libcasadi.a(external_function_internal.o): In function `CasADi::ExternalFunctionInternal::ExternalFunctionInternal(std::string const&)':
external_function_internal.cpp:(.text+0x4a7): undefined reference to `dlopen'
external_function_internal.cpp:(.text+0x4c1): undefined reference to `dlerror'
external_function_internal.cpp:(.text+0x4d9): undefined reference to `dlsym'
external_function_internal.cpp:(.text+0x4e1): undefined reference to `dlerror'
external_function_internal.cpp:(.text+0x5b7): undefined reference to `dlsym'
external_function_internal.cpp:(.text+0x5c1): undefined reference to `dlerror'
external_function_internal.cpp:(.text+0x9f5): undefined reference to `dlsym'
external_function_internal.cpp:(.text+0xa06): undefined reference to `dlerror'
external_function_internal.cpp:(.text+0x11b4): undefined reference to `dlerror'
collect2: error: ld returned 1 exit status
make[1]: *** [misc/limitPrinting_c.run] Error 1

Traceback (most recent call last):
  File "internal/test_cpp.py", line 38, in <module>
    raise Exception("Was unable to compile.")
Exception: Was unable to compile.
make: *** [examples_indoc_cpp] Error 1

```
