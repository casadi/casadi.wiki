The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was b47de7903b30a44532b6359c82827ae1803f2a17, 2925, 2926]. 
Here's the log file for step 'all': 
```
Scanning dependencies of target casadi
[  0%] Building CXX object casadi/CMakeFiles/casadi.dir/generic_type.o
In file included from /home/casadibot/slaves/trunktesterbot/full/source/casadi/fx/../sx/../matrix/matrix.hpp:642:0,
from /home/casadibot/slaves/trunktesterbot/full/source/casadi/fx/../sx/sx.hpp:29,
from /home/casadibot/slaves/trunktesterbot/full/source/casadi/fx/fx.hpp:26,
from /home/casadibot/slaves/trunktesterbot/full/source/casadi/generic_type.cpp:28:
/home/casadibot/slaves/trunktesterbot/full/source/casadi/fx/../sx/../matrix/matrix_impl.hpp:1586:1: error: ‘NonZeroIterator’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/casadi/fx/../sx/../matrix/matrix_impl.hpp:1594:21: error: expected initializer before ‘<’ token
/home/casadibot/slaves/trunktesterbot/full/source/casadi/fx/../sx/../matrix/matrix_impl.hpp:1597:1: error: ‘NonZero’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/casadi/fx/../sx/../matrix/matrix_impl.hpp:1603:1: error: ‘NonZeroIterator’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/casadi/fx/../sx/../matrix/matrix_impl.hpp:1615:1: error: ‘NonZeroIterator’ does not name a type
/home/casadibot/slaves/trunktesterbot/full/source/casadi/fx/../sx/../matrix/matrix_impl.hpp:1621:1: error: ‘NonZeroIterator’ does not name a type
make[2]: *** [casadi/CMakeFiles/casadi.dir/generic_type.o] Error 1
make[1]: *** [casadi/CMakeFiles/casadi.dir/all] Error 2
make: *** [all] Error 2

