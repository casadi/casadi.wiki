The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was. 
Here's the log file: 
```
== Testing started Thu, 25 Aug 2011 21:02:38 +0000 ==
make unittests_py in /test 
Error occured during 'make unittests_py' in /test.
=== begin STDERR ===
make: *** [unittests_py] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck
Running test in python
01. matrix.py
02. nlp.py
03. misc.py
04. integration.py
05. mx.py
06. ocp.py
07. qpsolver.py
08. ad.py
09. typemaps.py
Memory leak: lost 16 bytes
==============================
==31001== 16 bytes in 1 blocks are definitely lost in loss record 100 of 2,184
==31001==    at 0x4C28658: operator new[](unsigned long) (vg_replace_malloc.c:305)
==31001==    by 0x79BEFF1: meta<std::vector<int, std::allocator<int> > >::as(_object*, std::vector<int, std::allocator<int> >&) (in /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so)
==31001==    by 0x7A8FC57: _wrap_new_DMatrix (in /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so)
==31001==    by 0x49A54D: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==31001==    by 0x49D324: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==31001==    by 0x4C4525: ??? (in /usr/bin/python2.7)
==31001==    by 0x45D863: PyObject_Call (in /usr/bin/python2.7)
==31001==    by 0x45F43E: ??? (in /usr/bin/python2.7)
==31001==    by 0x45D863: PyObject_Call (in /usr/bin/python2.7)
==31001==    by 0x48AE3E: ??? (in /usr/bin/python2.7)
--
==31001==    definitely lost: 16 bytes in 1 blocks
==31001==    indirectly lost: 0 bytes in 0 blocks
==31001==      possibly lost: 5,338,993 bytes in 58,422 blocks
==31001==    still reachable: 16,516,537 bytes in 170,184 blocks
==31001==         suppressed: 32 bytes in 1 blocks
==31001== Reachable blocks (those to which a pointer was found) are not shown.
==31001== To see them, rerun with: --leak-check=full --show-reachable=yes
==31001== 
==31001== For counts of detected and suppressed errors, rerun with: -v
==31001== ERROR SUMMARY: 233 errors from 233 contexts (suppressed: 6157 from 331)

==============================
10. sx.py
11. sparsity.py
12. mx_jacobian_sparsity.py
Ran 12 tests, 1 fails.
=== end STDOUT ===
make unittests_oct in /test 
make examples_indoc_py in /test 
make examples_indoc_oct in /test 
make examples_indoc_cpp in /test 
make tutorials in /test 
make examples_code_py in /test 
make examples_code_cpp in /test 
== Testing ended Thu, 25 Aug 2011 21:29:17 +0000 ==


