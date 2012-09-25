The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was []. 
Here's the log file for step 'python': 
```
[  1%] Built target worhp_interface
[  4%] Built target nonlinear_programming
[  7%] Built target optimal_control
[ 35%] Built target casadi
[ 37%] Built target integration
[ 39%] Built target tinyxml
[ 61%] Built target csparse
[ 81%] Built target sundials-2.5mod
[ 87%] Built target qpoases
[ 88%] Built target lapack_interface
[ 92%] Built target sundials_interface
[ 94%] Built target ipopt_interface
[ 95%] Built target qpoases_interface
[ 96%] Built target knitro_interface
[ 97%] Built target cplex_interface
[ 98%] Built target csparse_interface
[100%] Built target ooqp_interface
[100%] Swig source
Scanning dependencies of target _casadi
[100%] Building CXX object swig/CMakeFiles/_casadi.dir/casadiPYTHON_wrap.o
Linking CXX shared module ../lib/_casadi.so
Error copying file "/home/casadibot/slaves/trunktesterbot/full/source/build/casadi.py" to "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py".
make[3]: *** [lib/_casadi.so] Error 1
make[2]: *** [swig/CMakeFiles/_casadi.dir/all] Error 2
make[1]: *** [CMakeFiles/python.dir/rule] Error 2
make: *** [python] Error 2

```