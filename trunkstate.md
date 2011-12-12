This is an internal issue in the trunkbot system, which i just resolved. The trunk is not really broken.

The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was b39b4eea70f9a75bcd2a6ae10ad04038be5f9d57 -\> e36b3472892bc26fe30720d8ca8f19a744032039. 
Here's the log file: 
```
== Testing started Mon, 12 Dec 2011 03:07:14 +0000 ==
make unittests_py in /test 
make unittests_oct in /test 
make examples_indoc_py in /test 
make examples_indoc_oct in /test 
make examples_indoc_cpp in /test 
Error occured during 'make examples_indoc_cpp' in /test.
=== begin STDERR ===
Traceback (most recent call last):
File "internal/test_cpp.py", line 17, in <module>
raise Exception("Was unable to compile.")
Exception: Was unable to compile.
=== end STDERR ===
=== begin STDOUT ===
python internal/test_cpp.py '../documentation/examples' -memcheck
Compiling
make[1]: Entering directory `/home/jg/programs/casadi/trunktester/testbed/documentation/examples'
cp misc/limitPrinting_c.cc _temp.cc
ctemplate/compiler.sh _temp
ctemplate/linker.sh _temp
make[1]: Leaving directory `/home/jg/programs/casadi/trunktester/testbed/documentation/examples'

/home/jg/programs/casadi/trunktester/testbed/build/lib/libcasadi.a(parallelizer_internal.o): In function `_ZN6CasADi20ParallelizerInternal8evaluateEii.omp_fn.0':
parallelizer_internal.cpp:(.text+0x363f): undefined reference to `omp_get_num_threads'
parallelizer_internal.cpp:(.text+0x364c): undefined reference to `omp_get_thread_num'
parallelizer_internal.cpp:(.text+0x36ca): undefined reference to `omp_get_max_threads'
parallelizer_internal.cpp:(.text+0x3a69): undefined reference to `omp_get_wtime'
parallelizer_internal.cpp:(.text+0x3a95): undefined reference to `omp_get_wtime'
/home/jg/programs/casadi/trunktester/testbed/build/lib/libcasadi.a(parallelizer_internal.o): In function `CasADi::ParallelizerInternal::evaluate(int, int)':
parallelizer_internal.cpp:(.text+0x4480): undefined reference to `GOMP_parallel_start'
parallelizer_internal.cpp:(.text+0x448f): undefined reference to `GOMP_parallel_end'
collect2: ld returned 1 exit status
make[1]: *** [misc/limitPrinting_c.run] Error 1

=== end STDOUT ===
make tutorials in /test 
make examples_code_py in /test 
make examples_code_cpp in /test 
== Testing ended Mon, 12 Dec 2011 03:54:26 +0000 ==

