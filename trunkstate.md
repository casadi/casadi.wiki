The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [7d931f97ba2edefac9167a50a169ccbb5dc4fdbf](https://github.com/casadi/casadi/commit/7d931f97ba2edefac9167a50a169ccbb5dc4fdbf), changelist . 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -passoptions="--ignore_memory_light --run_slow"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. control.py
05. misc.py
06. homotopynlp.py
07. qpsolver.py
08. typemaps.py
09. sparsity.py
10. symbolic.py
11. sdp.py
12. implicitfunction.py
13. integration.py
14. simulator.py
15. typemaps_futurediv.py
16. matrix.py
17. ocp.py
18. mx.py
19. nlp.py
20. vectortools.py
21. function.py
22. lpsolver.py
23. ad.py
24. socpsolver.py
25. sx.py
26. mx_jacobian_sparsity.py
Ran 26 tests, 0 fails.
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="--ignore_memory_heavy --run_slow"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. control.py
05. misc.py
06. homotopynlp.py
07. qpsolver.py
08. typemaps.py
09. sparsity.py
10. symbolic.py
11. sdp.py
12. implicitfunction.py
13. integration.py
14. simulator.py
15. typemaps_futurediv.py
16. matrix.py
17. ocp.py
18. mx.py
19. nlp.py
20. vectortools.py
21. function.py
22. lpsolver.py
23. ad.py
24. socpsolver.py
25. sx.py
26. mx_jacobian_sparsity.py
Ran 26 tests, 0 fails.
python internal/test_py.py '../docs/api/examples'
Running test in ../docs/api/examples
01. ssym.py
02. jacSparsity.py
03. generateCode.py
04. SXFunction_constr_py.py
05. symbolicsubstitution.py
06. countNodes.py
07. tolerance.py
08. simulator.py
09. controlsimulator.py
10. monodromy.py
11. idas.py
12. jacobian.py
13. dulmageMendelsohn.py
14. coloring.py
15. stronglyConnectedComponents.py
16. createParent.py
17. matrix_expand.py
18. veccat.py
19. expand.py
20. customfunction.py
21. parallelizer.py
22. limitPrinting.py
23. assertion.py
24. printme.py
25. dotdraw.py
26. callback.py
27. KinsolSolver.py
28. NewtonImplicitSolver.py
29. NLPImplicitSolver.py
30. exacthessian.py
31. ipopt.py
32. LinearSolver.py
Ran 32 tests, 0 fails.
python internal/test_cpp.py '../docs/api/examples' -memcheck
Compiling
make[1]: Entering directory `/home/casadibot/slaves/linuxbot/full/source/docs/api/examples'
cp SX/SXaddition.cc _temp.cc
ctemplate/compiler.sh _temp
ctemplate/linker.sh _temp
rm _temp.cc _temp.o
mv _temp.run SX/SXaddition.run
cp Function/customfunction_c.cc _temp.cc
ctemplate/compiler.sh _temp
ctemplate/linker.sh _temp
rm _temp.cc _temp.o
mv _temp.run Function/customfunction_c.run
cp misc/all.cc _temp.cc
ctemplate/compiler.sh _temp
make[1]: Leaving directory `/home/casadibot/slaves/linuxbot/full/source/docs/api/examples'

In file included from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/matrix/matrix.hpp:31:0,
                 from /home/casadibot/slaves/linuxbot/full/source/./casadi/core/matrix/matrix_tools.hpp:29,
                 from _temp.cc:1:
_temp.cc: In function ‘int main(int, char**)’:
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/matrix/../casadi_exception.hpp:128:11: error: cannot convert ‘casadi::Matrix<double>’ to ‘bool’ in assignment
     is_ok = x; \
           ^
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/matrix/../casadi_exception.hpp:144:26: note: in expansion of macro ‘casadi_assert_message’
 #define casadi_assert(x) casadi_assert_message(x, "Please notify the CasADi developers.")
                          ^
_temp.cc:11:3: note: in expansion of macro ‘casadi_assert’
   casadi_assert(!all(d));
   ^
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/matrix/../casadi_exception.hpp:128:11: error: cannot convert ‘casadi::Matrix<double>’ to ‘bool’ in assignment
     is_ok = x; \
           ^
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/matrix/../casadi_exception.hpp:144:26: note: in expansion of macro ‘casadi_assert_message’
 #define casadi_assert(x) casadi_assert_message(x, "Please notify the CasADi developers.")
                          ^
_temp.cc:12:3: note: in expansion of macro ‘casadi_assert’
   casadi_assert(!any(d));
   ^
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/matrix/../casadi_exception.hpp:128:11: error: cannot convert ‘casadi::Matrix<double>’ to ‘bool’ in assignment
     is_ok = x; \
           ^
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/matrix/../casadi_exception.hpp:144:26: note: in expansion of macro ‘casadi_assert_message’
 #define casadi_assert(x) casadi_assert_message(x, "Please notify the CasADi developers.")
                          ^
_temp.cc:20:3: note: in expansion of macro ‘casadi_assert’
   casadi_assert(!all(d));
   ^
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/matrix/../casadi_exception.hpp:128:11: error: cannot convert ‘casadi::Matrix<double>’ to ‘bool’ in assignment
     is_ok = x; \
           ^
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/matrix/../casadi_exception.hpp:144:26: note: in expansion of macro ‘casadi_assert_message’
 #define casadi_assert(x) casadi_assert_message(x, "Please notify the CasADi developers.")
                          ^
_temp.cc:21:3: note: in expansion of macro ‘casadi_assert’
   casadi_assert(any(d));
   ^
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/matrix/../casadi_exception.hpp:128:11: error: cannot convert ‘casadi::Matrix<double>’ to ‘bool’ in assignment
     is_ok = x; \
           ^
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/matrix/../casadi_exception.hpp:144:26: note: in expansion of macro ‘casadi_assert_message’
 #define casadi_assert(x) casadi_assert_message(x, "Please notify the CasADi developers.")
                          ^
_temp.cc:28:3: note: in expansion of macro ‘casadi_assert’
   casadi_assert(all(d));
   ^
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/matrix/../casadi_exception.hpp:128:11: error: cannot convert ‘casadi::Matrix<double>’ to ‘bool’ in assignment
     is_ok = x; \
           ^
/home/casadibot/slaves/linuxbot/full/source/./casadi/core/matrix/../casadi_exception.hpp:144:26: note: in expansion of macro ‘casadi_assert_message’
 #define casadi_assert(x) casadi_assert_message(x, "Please notify the CasADi developers.")
                          ^
_temp.cc:29:3: note: in expansion of macro ‘casadi_assert’
   casadi_assert(any(d));
   ^
make[1]: *** [misc/all.run] Error 1

Traceback (most recent call last):
  File "internal/test_cpp.py", line 40, in <module>
    raise Exception("Was unable to compile.")
Exception: Was unable to compile.
make: *** [examples_indoc_cpp] Error 1

```
