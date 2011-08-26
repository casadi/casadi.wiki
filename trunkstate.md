The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 4e19eb259e91bff8823b9f8c6b1bd75abc10d367 -\> 905d3be117b136ee8f9eea4daa543709f115d37d. 
Here's the log file: 
```
== Testing started Fri, 26 Aug 2011 12:30:07 +0000 ==
=== begin STDERR ===
In file included from /usr/include/math.h:71:0,
from /usr/include/c++/4.5/cmath:46,
from /home/jg/programs/casadi/trunktester/testbed/casadi/generic_type.cpp:26:
/home/jg/programs/casadi/trunktester/testbed/casadi/pre_c99_support.hpp:41:5: error: previous declaration of ‘int isinf(double)’ with ‘C++’ linkage
/usr/include/bits/mathcalls.h:202:74: error: conflicts with new declaration with ‘C’ linkage
/home/jg/programs/casadi/trunktester/testbed/casadi/pre_c99_support.hpp:40:5: error: previous declaration of ‘int isnan(double)’ with ‘C++’ linkage
/usr/include/bits/mathcalls.h:235:74: error: conflicts with new declaration with ‘C’ linkage
/home/jg/programs/casadi/trunktester/testbed/casadi/pre_c99_support.hpp:42:8: error: previous declaration of ‘double erf(double)’ with ‘C++’ linkage
/usr/include/bits/mathcalls.h:250:1: error: conflicts with new declaration with ‘C’ linkage
/home/jg/programs/casadi/trunktester/testbed/casadi/pre_c99_support.hpp:44:8: error: previous declaration of ‘double fmax(double, double)’ with ‘C++’ linkage
/usr/include/bits/mathcalls.h:339:1: error: conflicts with new declaration with ‘C’ linkage
/home/jg/programs/casadi/trunktester/testbed/casadi/pre_c99_support.hpp:43:8: error: previous declaration of ‘double fmin(double, double)’ with ‘C++’ linkage
/usr/include/bits/mathcalls.h:342:1: error: conflicts with new declaration with ‘C’ linkage
make[2]: *** [casadi/CMakeFiles/casadi.dir/generic_type.o] Error 1
make[1]: *** [casadi/CMakeFiles/casadi.dir/all] Error 2
make: *** [all] Error 2
=== end STDERR ===
=== begin STDOUT ===
Scanning dependencies of target casadi
[  1%] Building CXX object casadi/CMakeFiles/casadi.dir/generic_type.o
=== end STDOUT ===
== Testing ended Fri, 26 Aug 2011 12:30:10 +0000 ==

