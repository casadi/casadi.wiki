The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was []. 
Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py symbolic.py" -memcheck
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. integration.py
07. simulator.py
08. typemaps_futurediv.py
09. matrix.py
10. ocp.py
11. mx.py
12. nlp.py
13. vectortools.py
14. pylab.py
15. fx.py
16. ad.py
17. sx.py
18. mx_jacobian_sparsity.py
Ran 18 tests, 0 fails.
python internal/test_py.py python -skipfiles="ad.py alltests.py complexity.py fx.py helpers.py integration.py matrix.py misc.py mx.py nlp.py ocp.py pylab.py qpsolver.py simulator.py sparsity.py sx.py tools.py typemaps_futurediv.py typemaps.py vectortools.py complexity.py speed.py mx_jacobian_sparsity.py"
Running test in python
01. symbolic.py
Ran 1 tests, 0 fails.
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
16. createParent.py
17. mapping.py
18. veccat.py
19. limitPrinting.py
20. printme.py
21. dotdraw.py
22. callback.py
23. KinsolSolver.py
24. exacthessian.py
25. ipopt.py
26. LinearSolver.py
27. minmax.py
28. minmax.py
Ran 28 tests, 0 fails.
python internal/test_oct.py '../documentation/examples'
Running test in ../documentation/examples
01. SXFunction_constr_oct.m
Ran 1 tests, 0 fails.
python internal/test_cpp.py '../documentation/examples' -memcheck
Compiling
make[1]: Entering directory `/home/casadibot/slaves/trunktesterbot/full/source/documentation/examples'
cd ctemplate && python ctemplate.py && chmod +x compiler.sh linker.sh && cd ..
/usr/bin/c++ -std=c++0x -fPIC -O3 -DNDEBUG -I/home/casadibot/slaves/trunktesterbot/full/source/.   -D_USE_MATH_DEFINES -D_SCL_SECURE_NO_WARNINGS -D_CRT_SECURE_NO_WARNINGS -DUSE_CXX11 -o "$1.o" -c "$1.cc"
/usr/bin/c++   -std=c++0x -fPIC -O3 -DNDEBUG    "$1.o"  -o "$1.run" -rdynamic /home/casadibot/slaves/trunktesterbot/full/source/build/lib/libcasadi_sundials_interface.a /home/casadibot/slaves/trunktesterbot/full/source/build/lib/libcasadi_lapack_interface.a /home/casadibot/slaves/trunktesterbot/full/source/build/lib/libcasadi_csparse_interface.a /home/casadibot/slaves/trunktesterbot/full/source/build/lib/libcasadi.a /home/casadibot/slaves/trunktesterbot/full/source/build/lib/libcasadi_sundials.a -llapack -lblas /home/casadibot/slaves/trunktesterbot/full/source/build/lib/libcasadi_csparse.a -lblas 

Done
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
make[1]: Leaving directory `/home/casadibot/slaves/trunktesterbot/full/source/documentation/examples'

_temp.cc:1:34: fatal error: casadi/sx/sx_tools.hpp: No such file or directory
compilation terminated.
make[1]: *** [misc/limitPrinting_c.run] Error 1

Traceback (most recent call last):
File "internal/test_cpp.py", line 38, in <module>
raise Exception("Was unable to compile.")
Exception: Was unable to compile.
make: *** [examples_indoc_cpp] Error 1

