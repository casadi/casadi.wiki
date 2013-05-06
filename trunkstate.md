The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [da903272018310d10477c2ce6b156fc7d9444439](https://github.com/casadi/casadi/commit/da903272018310d10477c2ce6b156fc7d9444439), changelist . 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -passoptions="--ignore_memory_light"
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
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="--ignore_memory_heavy"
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
cd ctemplate && python ctemplate.py && chmod +x compiler.sh linker.sh && cd ..
/usr/bin/c++ -std=gnu++11 -fPIC -O3 -DNDEBUG -I/home/casadibot/slaves/linuxbot/full/source/.   -D_USE_MATH_DEFINES -D_SCL_SECURE_NO_WARNINGS -DWITH_DL -DUSE_CXX11 -o "$1.o" -c "$1.cc"
/usr/bin/c++   -std=gnu++11 -fPIC -O3 -DNDEBUG    CMakeFiles/ctemplate.dir/ctemplate.cpp.o  -o "$1.run" -rdynamic /home/casadibot/slaves/linuxbot/full/source/build/lib/libcasadi_sundials_interface.a /home/casadibot/slaves/linuxbot/full/source/build/lib/libcasadi_lapack_interface.a /home/casadibot/slaves/linuxbot/full/source/build/lib/libcasadi_csparse_interface.a /home/casadibot/slaves/linuxbot/full/source/build/lib/libcasadi.a /home/casadibot/slaves/linuxbot/full/source/build/lib/libcasadi_sundials.a -llapack -lf77blas -latlas /home/casadibot/slaves/linuxbot/full/source/build/lib/libcasadi_csparse.a -lf77blas -latlas -ldl 

Done
cp SX/SXaddition.cc _temp.cc
ctemplate/compiler.sh _temp
ctemplate/linker.sh _temp
make[1]: Leaving directory `/home/casadibot/slaves/linuxbot/full/source/documentation/examples'

c++: error: CMakeFiles/ctemplate.dir/ctemplate.cpp.o: No such file or directory
make[1]: *** [SX/SXaddition.run] Error 1

Traceback (most recent call last):
  File "internal/test_cpp.py", line 38, in <module>
    raise Exception("Was unable to compile.")
Exception: Was unable to compile.
make: *** [examples_indoc_cpp] Error 1

```
