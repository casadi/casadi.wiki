The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [187354cc601faf6ee015e0823ef754de0f878efd](https://github.com/casadi/casadi/commit/187354cc601faf6ee015e0823ef754de0f878efd), changelist 187354c. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -passoptions="--ignore_memory_light"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. misc.py
05. qpsolver.py
06. typemaps.py
07. sparsity.py
08. symbolic.py
09. sdp.py
10. implicitfunction.py
11. integration.py
12. simulator.py
13. typemaps_futurediv.py
14. matrix.py
15. ocp.py
16. mx.py
17. nlp.py
18. vectortools.py
19. fx.py
20. lpsolver.py
21. ad.py
22. socpsolver.py
23. sx.py
24. mx_jacobian_sparsity.py
Ran 24 tests, 0 fails.
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="--ignore_memory_heavy"
Running test in python
01. tools.py
Memory leak: lost 40 bytes
==============================

==25450==    by 0x4DB795: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==25450==    by 0x5A49E9: ??? (in /usr/bin/python2.7)
==25450==  Address 0xf54a020 is 5,312 bytes inside a block of size 5,970 free'd
==25450==    at 0x4C2AF5C: free (vg_replace_malloc.c:446)
==25450==    by 0x5AAA00: ??? (in /usr/bin/python2.7)
==25450==    by 0x532B6C: PyFile_WriteObject (in /usr/bin/python2.7)
==25450==    by 0x52E3EF: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25450==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25450==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==25450==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25450==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==25450==    by 0x51E203: ??? (in /usr/bin/python2.7)
==25450==    by 0x4E6910: ??? (in /usr/bin/python2.7)
==25450==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25450==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==25450== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   obj:/usr/bin/python2.7
}
ok
test_structure_prefix (__main__.Toolstests) ... ok
test_structure_repeated_dmatrix (__main__.Toolstests) ... ok
test_structure_squared_dmatrix (__main__.Toolstests) ... ok
test_structure_squared_repeated_dmatrix (__main__.Toolstests) ... ok
test_symm (__main__.Toolstests) ... ok
test_typemaps (__main__.Toolstests) ... ok
test_variables (__main__.Toolstests) ... ok

----------------------------------------------------------------------
Ran 15 tests in 22.841s

OK
==25450== 
==25450== HEAP SUMMARY:
==25450==     in use at exit: 16,684,091 bytes in 5,363 blocks
==25450==   total heap usage: 414,010 allocs, 408,647 frees, 89,832,887 bytes allocated
==25450== 
==25450== 40 bytes in 1 blocks are definitely lost in loss record 172 of 1,449
==25450==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==25450==    by 0xE5578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==25450==    by 0xE55D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==25450==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==25450==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==25450==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==25450==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==25450==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==25450==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==25450==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25450==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==25450==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==25450== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==25450== LEAK SUMMARY:
==25450==    definitely lost: 40 bytes in 1 blocks
==25450==    indirectly lost: 0 bytes in 0 blocks
==25450==      possibly lost: 1,385,721 bytes in 1,083 blocks
==25450==    still reachable: 15,298,298 bytes in 4,278 blocks
==25450==         suppressed: 32 bytes in 1 blocks
==25450== Reachable blocks (those to which a pointer was found) are not shown.
==25450== To see them, rerun with: --leak-check=full --show-reachable=yes
==25450== 
==25450== For counts of detected and suppressed errors, rerun with: -v
==25450== Use --track-origins=yes to see where uninitialised values come from
==25450== ERROR SUMMARY: 948 errors from 443 contexts (suppressed: 9885 from 352)

==============================
02. qcqpsolver.py
Memory leak: lost 40 bytes
==============================

==25808==    by 0x4FE03C: PyObject_GetAttr (in /usr/bin/python2.7)
==25808==    by 0x552BAF: ??? (in /usr/bin/python2.7)
==25808==    by 0x529E44: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25808==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==25808==    by 0x51E203: ??? (in /usr/bin/python2.7)
==25808==    by 0x50C95F: PyInstance_New (in /usr/bin/python2.7)
==25808==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25808==  Address 0xfafb020 is 7,792 bytes inside a block of size 8,224 free'd
==25808==    at 0x4C2AF5C: free (vg_replace_malloc.c:446)
==25808==    by 0x546036: PyArena_Free (in /usr/bin/python2.7)
==25808==    by 0x5AA4D8: PyRun_StringFlags (in /usr/bin/python2.7)
==25808==    by 0x52F0AA: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25808==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==25808==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25808==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==25808==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==25808==    by 0x5B6B59: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==25808==    by 0x5B508E: ??? (in /usr/bin/python2.7)
==25808==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==25808==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==25808== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   obj:/usr/bin/python2.7
   fun:PyString_FromFormatV
   fun:PyString_FromFormat
   obj:/usr/lib/pyshared/python2.7/numpy/core/umath.so
   obj:/usr/bin/python2.7
   fun:PyObject_GetAttr
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyInstance_New
   fun:PyEval_EvalFrameEx
}
test_bounds (__main__.QCQPSolverTests) ... ok
test_qp (__main__.QCQPSolverTests) ... ok
testboundsviol (__main__.QCQPSolverTests) ... ok

----------------------------------------------------------------------
Ran 3 tests in 3.421s

OK
==25808== 
==25808== HEAP SUMMARY:
==25808==     in use at exit: 14,899,491 bytes in 4,313 blocks
==25808==   total heap usage: 62,156 allocs, 57,843 frees, 58,765,995 bytes allocated
==25808== 
==25808== 40 bytes in 1 blocks are definitely lost in loss record 61 of 1,094
==25808==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==25808==    by 0xE1578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==25808==    by 0xE15D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==25808==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==25808==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==25808==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==25808==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==25808==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==25808==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==25808==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25808==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==25808==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==25808== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==25808== LEAK SUMMARY:
==25808==    definitely lost: 40 bytes in 1 blocks
==25808==    indirectly lost: 0 bytes in 0 blocks
==25808==      possibly lost: 1,171,200 bytes in 708 blocks
==25808==    still reachable: 13,728,219 bytes in 3,603 blocks
==25808==         suppressed: 32 bytes in 1 blocks
==25808== Reachable blocks (those to which a pointer was found) are not shown.
==25808== To see them, rerun with: --leak-check=full --show-reachable=yes
==25808== 
==25808== For counts of detected and suppressed errors, rerun with: -v
==25808== Use --track-origins=yes to see where uninitialised values come from
==25808== ERROR SUMMARY: 493 errors from 241 contexts (suppressed: 5968 from 247)

==============================
03. linearsolver.py
Memory leak: lost 40 bytes
==============================

   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
}
==25969== Use of uninitialised value of size 8
==25969==    at 0x520DBD: _PyString_Resize (in /usr/bin/python2.7)
==25969==    by 0x4715C7: PyString_Format (in /usr/bin/python2.7)
==25969==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25969==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==25969==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25969==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==25969==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25969==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25969==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==25969==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25969==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==25969==    by 0x51E203: ??? (in /usr/bin/python2.7)
==25969== 
{
   <insert_a_suppression_name_here>
   Memcheck:Value8
   fun:_PyString_Resize
   fun:PyString_Format
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
}
ok
test_simple_solve_node_sparseA (__main__.LinearSolverTests) ... ok
test_simple_solve_node_sparseB (__main__.LinearSolverTests) ... ok
test_simple_trans (__main__.LinearSolverTests) ... ok

----------------------------------------------------------------------
Ran 9 tests in 80.169s

OK
==25969== 
==25969== HEAP SUMMARY:
==25969==     in use at exit: 18,101,212 bytes in 4,561 blocks
==25969==   total heap usage: 1,705,777 allocs, 1,701,216 frees, 153,751,678 bytes allocated
==25969== 
==25969== 40 bytes in 1 blocks are definitely lost in loss record 168 of 1,236
==25969==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==25969==    by 0xE1578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==25969==    by 0xE15D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==25969==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==25969==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==25969==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==25969==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==25969==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==25969==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==25969==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25969==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==25969==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==25969== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==25969== LEAK SUMMARY:
==25969==    definitely lost: 40 bytes in 1 blocks
==25969==    indirectly lost: 0 bytes in 0 blocks
==25969==      possibly lost: 1,207,112 bytes in 783 blocks
==25969==    still reachable: 16,894,028 bytes in 3,776 blocks
==25969==         suppressed: 32 bytes in 1 blocks
==25969== Reachable blocks (those to which a pointer was found) are not shown.
==25969== To see them, rerun with: --leak-check=full --show-reachable=yes
==25969== 
==25969== For counts of detected and suppressed errors, rerun with: -v
==25969== Use --track-origins=yes to see where uninitialised values come from
==25969== ERROR SUMMARY: 688 errors from 281 contexts (suppressed: 45625 from 300)

==============================
04. misc.py
Memory leak: lost 40 bytes
==============================

   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
}
==26930== Use of uninitialised value of size 8
==26930==    at 0x56017E: ??? (in /usr/bin/python2.7)
==26930==    by 0x4708C5: PyString_Format (in /usr/bin/python2.7)
==26930==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==26930==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==26930==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==26930==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==26930==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==26930==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==26930==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==26930==    by 0x51E203: ??? (in /usr/bin/python2.7)
==26930==    by 0x4E6910: ??? (in /usr/bin/python2.7)
==26930==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==26930== 
{
   <insert_a_suppression_name_here>
   Memcheck:Value8
   obj:/usr/bin/python2.7
   fun:PyString_Format
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
}
ok
test_regression418 (__main__.Misctests) ... ok
test_regression448 (__main__.Misctests) ... ok
test_sanity (__main__.Misctests) ... ok
test_setoptionerrors (__main__.Misctests) ... ok

----------------------------------------------------------------------
Ran 21 tests in 3.308s

OK
==26930== 
==26930== HEAP SUMMARY:
==26930==     in use at exit: 16,029,417 bytes in 5,213 blocks
==26930==   total heap usage: 100,813 allocs, 95,600 frees, 66,816,734 bytes allocated
==26930== 
==26930== 40 bytes in 1 blocks are definitely lost in loss record 173 of 1,369
==26930==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==26930==    by 0xE1578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==26930==    by 0xE15D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==26930==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==26930==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==26930==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==26930==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==26930==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==26930==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==26930==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==26930==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==26930==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==26930== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==26930== LEAK SUMMARY:
==26930==    definitely lost: 40 bytes in 1 blocks
==26930==    indirectly lost: 0 bytes in 0 blocks
==26930==      possibly lost: 1,346,959 bytes in 1,240 blocks
==26930==    still reachable: 14,682,386 bytes in 3,971 blocks
==26930==         suppressed: 32 bytes in 1 blocks
==26930== Reachable blocks (those to which a pointer was found) are not shown.
==26930== To see them, rerun with: --leak-check=full --show-reachable=yes
==26930== 
==26930== For counts of detected and suppressed errors, rerun with: -v
==26930== Use --track-origins=yes to see where uninitialised values come from
==26930== ERROR SUMMARY: 701 errors from 348 contexts (suppressed: 6789 from 279)

==============================
05. qpsolver.py
Memory leak: lost 40 bytes
==============================

qpOASES is distributed under the terms of the 
GNU Lesser General Public License 2.1 in the hope that it will be 
useful, but WITHOUT ANY WARRANTY; without even the implied warranty 
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
See the GNU Lesser General Public License for more details.



####################   qpOASES  --  QP NO.   1   #####################

    Iter   |    StepLength    |       Info       |   nFX   |   nAC    
 ----------+------------------+------------------+---------+--------- 
       0   |   5.882353e-02   |   REM BND    1   |     1   |     0   
       1   |   6.798246e-02   |   REM BND    0   |     0   |     0   
       2   |   1.348214e-01   |   ADD CON    0   |     0   |     1   
       3   |   1.000000e+00   |    QP SOLVED     |     0   |     1   
ok
testboundsviol (__main__.QPSolverTests) ... 
qpOASES -- An Implementation of the Online Active Set Strategy.
Copyright (C) 2007-2012 by Hans Joachim Ferreau, Andreas Potschka,
Christian Kirches et al. All rights reserved.

qpOASES is distributed under the terms of the 
GNU Lesser General Public License 2.1 in the hope that it will be 
useful, but WITHOUT ANY WARRANTY; without even the implied warranty 
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
See the GNU Lesser General Public License for more details.


qpOASES -- An Implementation of the Online Active Set Strategy.
Copyright (C) 2007-2012 by Hans Joachim Ferreau, Andreas Potschka,
Christian Kirches et al. All rights reserved.

qpOASES is distributed under the terms of the 
GNU Lesser General Public License 2.1 in the hope that it will be 
useful, but WITHOUT ANY WARRANTY; without even the implied warranty 
of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. 
See the GNU Lesser General Public License for more details.

ok

----------------------------------------------------------------------
Ran 13 tests in 33.172s

OK
==27245== 
==27245== HEAP SUMMARY:
==27245==     in use at exit: 14,924,823 bytes in 4,362 blocks
==27245==   total heap usage: 811,369 allocs, 807,007 frees, 133,425,244 bytes allocated
==27245== 
==27245== 40 bytes in 1 blocks are definitely lost in loss record 63 of 1,097
==27245==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==27245==    by 0xE1578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==27245==    by 0xE15D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==27245==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==27245==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==27245==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==27245==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==27245==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==27245==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==27245==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==27245==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==27245==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==27245== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==27245== LEAK SUMMARY:
==27245==    definitely lost: 40 bytes in 1 blocks
==27245==    indirectly lost: 0 bytes in 0 blocks
==27245==      possibly lost: 1,187,888 bytes in 748 blocks
==27245==    still reachable: 13,736,863 bytes in 3,612 blocks
==27245==         suppressed: 32 bytes in 1 blocks
==27245== Reachable blocks (those to which a pointer was found) are not shown.
==27245== To see them, rerun with: --leak-check=full --show-reachable=yes
==27245== 
==27245== For counts of detected and suppressed errors, rerun with: -v
==27245== Use --track-origins=yes to see where uninitialised values come from
==27245== ERROR SUMMARY: 667 errors from 270 contexts (suppressed: 7932 from 297)

==============================
06. typemaps.py
Memory leak: lost 40 bytes
==============================

   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
}
testGenericType (__main__.typemaptests) ... ok
testGenericType2 (__main__.typemaptests) ... ok
testGenericType3 (__main__.typemaptests) ... ok
testGenericTypeBoolean (__main__.typemaptests) ... ok
test_0 (__main__.typemaptests) ... ok
test_1 (__main__.typemaptests) ... ok
test_2 (__main__.typemaptests) ... ok
test_DMatrixMX (__main__.typemaptests) ... ok
test_DMatrixMXcast (__main__.typemaptests) ... ok
test_DMatrixSXMatrix (__main__.typemaptests) ... ok
test_DMatrixSXMatrixcast (__main__.typemaptests) ... ok
test_OUTPUT (__main__.typemaptests) ... ok
test_array_cat (__main__.typemaptests) ... ok
test_autoconversion (__main__.typemaptests) ... ok
test_autoconversionMX (__main__.typemaptests) ... ok
test_casting_DMatrix (__main__.typemaptests) ... ok
test_casting_IMatrix (__main__.typemaptests) ... ok
test_casting_MX (__main__.typemaptests) ... ok
test_casting_SXMatrix (__main__.typemaptests) ... ok
test_conversion (__main__.typemaptests) ... ok
test_conversion_operators (__main__.typemaptests) ... ok
test_cvar (__main__.typemaptests) ... ok
test_imatrix (__main__.typemaptests) ... ok
test_issue (__main__.typemaptests) ... ok
test_issue190 (__main__.typemaptests) ... ok
test_issue314 (__main__.typemaptests) ... ok
test_issue570 (__main__.typemaptests) ... ok
test_issue_ (__main__.typemaptests) ... ok
test_operators (__main__.typemaptests) ... ok
test_set (__main__.typemaptests) ... ok
test_setAll_365 (__main__.typemaptests) ... ok
test_setget (__main__.typemaptests) ... ok
test_setgetslice (__main__.typemaptests) ... ok
test_setgetslicetransp (__main__.typemaptests) ... ok
test_sharedarray (__main__.typemaptests) ... ok
test_ufuncsum (__main__.typemaptests) ... ok
test_vertcatprecedence (__main__.typemaptests) ... ok

----------------------------------------------------------------------
Ran 37 tests in 39.415s

OK
==27859== 
==27859== HEAP SUMMARY:
==27859==     in use at exit: 16,135,242 bytes in 5,035 blocks
==27859==   total heap usage: 977,597 allocs, 972,562 frees, 146,409,077 bytes allocated
==27859== 
==27859== 40 bytes in 1 blocks are definitely lost in loss record 61 of 1,232
==27859==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==27859==    by 0xE5578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==27859==    by 0xE55D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==27859==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==27859==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==27859==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==27859==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==27859==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==27859==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==27859==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==27859==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==27859==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==27859== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==27859== LEAK SUMMARY:
==27859==    definitely lost: 40 bytes in 1 blocks
==27859==    indirectly lost: 0 bytes in 0 blocks
==27859==      possibly lost: 1,375,403 bytes in 1,168 blocks
==27859==    still reachable: 14,759,767 bytes in 3,865 blocks
==27859==         suppressed: 32 bytes in 1 blocks
==27859== Reachable blocks (those to which a pointer was found) are not shown.
==27859== To see them, rerun with: --leak-check=full --show-reachable=yes
==27859== 
==27859== For counts of detected and suppressed errors, rerun with: -v
==27859== Use --track-origins=yes to see where uninitialised values come from
==27859== ERROR SUMMARY: 816 errors from 377 contexts (suppressed: 9548 from 319)

==============================
07. sparsity.py
Memory leak: lost 40 bytes
==============================

==28395==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==28395==  Address 0xfb38020 is not stack'd, malloc'd or (recently) free'd
==28395== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   obj:/usr/bin/python2.7
   fun:PyString_FromFormatV
   fun:PyString_FromFormat
   obj:/usr/lib/pyshared/python2.7/numpy/core/umath.so
   obj:/usr/bin/python2.7
   fun:PyObject_GetAttr
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyInstance_New
   fun:PyEval_EvalFrameEx
}
test_NZ (__main__.Sparsitytests) ... ok
test_diag (__main__.Sparsitytests) ... ok
test_dm (__main__.Sparsitytests) ... ok
test_dm_blkdiag_dense (__main__.Sparsitytests) ... ok
test_enlarge (__main__.Sparsitytests) ... ok
test_getNZDense (__main__.Sparsitytests) ... ok
test_getSparsityCCS (__main__.Sparsitytests) ... ok
test_intersection (__main__.Sparsitytests) ... ok
test_inverse (__main__.Sparsitytests) ... ok
test_jacsparsityHierarchical (__main__.Sparsitytests) ... ok
test_refcount (__main__.Sparsitytests) ... ok
test_reshape (__main__.Sparsitytests) ... ok
test_rowcol (__main__.Sparsitytests) ... ok
test_scc_blkdiag_sparse (__main__.Sparsitytests) ... ok
test_sp_rowcol (__main__.Sparsitytests) ... ok
test_sparsityindex (__main__.Sparsitytests) ... ok
test_splower (__main__.Sparsitytests) ... ok
test_union (__main__.Sparsitytests) ... ok
test_vec (__main__.Sparsitytests) ... ok
test_vecMX (__main__.Sparsitytests) ... ok
test_vecSX (__main__.Sparsitytests) ... ok

----------------------------------------------------------------------
Ran 21 tests in 12.570s

OK
==28395== 
==28395== HEAP SUMMARY:
==28395==     in use at exit: 15,253,003 bytes in 4,606 blocks
==28395==   total heap usage: 386,724 allocs, 382,118 frees, 77,178,128 bytes allocated
==28395== 
==28395== 40 bytes in 1 blocks are definitely lost in loss record 167 of 1,241
==28395==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==28395==    by 0xE1578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==28395==    by 0xE15D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==28395==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==28395==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==28395==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==28395==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==28395==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==28395==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==28395==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==28395==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==28395==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==28395== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==28395== LEAK SUMMARY:
==28395==    definitely lost: 40 bytes in 1 blocks
==28395==    indirectly lost: 0 bytes in 0 blocks
==28395==      possibly lost: 1,220,680 bytes in 818 blocks
==28395==    still reachable: 14,032,251 bytes in 3,786 blocks
==28395==         suppressed: 32 bytes in 1 blocks
==28395== Reachable blocks (those to which a pointer was found) are not shown.
==28395== To see them, rerun with: --leak-check=full --show-reachable=yes
==28395== 
==28395== For counts of detected and suppressed errors, rerun with: -v
==28395== Use --track-origins=yes to see where uninitialised values come from
==28395== ERROR SUMMARY: 627 errors from 283 contexts (suppressed: 6274 from 274)

==============================
08. symbolic.py
Memory leak: lost 40 bytes
==============================

==28627==    by 0xE605F01: ??? (in /usr/lib/pyshared/python2.7/numpy/core/umath.so)
==28627==    by 0x50E4EB: ??? (in /usr/bin/python2.7)
==28627==    by 0x4FE03C: PyObject_GetAttr (in /usr/bin/python2.7)
==28627==    by 0x552BAF: ??? (in /usr/bin/python2.7)
==28627==    by 0x529E44: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==28627==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==28627==    by 0x51E203: ??? (in /usr/bin/python2.7)
==28627==    by 0x50C95F: PyInstance_New (in /usr/bin/python2.7)
==28627==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==28627==  Address 0xfc42020 is 8 bytes after a block of size 488 alloc'd
==28627==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==28627==    by 0x541E37: _PyObject_GC_Malloc (in /usr/bin/python2.7)
==28627==    by 0x4C137E: PyFrame_New (in /usr/bin/python2.7)
==28627==    by 0x4C7008: ??? (in /usr/bin/python2.7)
==28627==    by 0x51E203: ??? (in /usr/bin/python2.7)
==28627==    by 0x50C95F: PyInstance_New (in /usr/bin/python2.7)
==28627==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==28627==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==28627==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==28627==    by 0x5B6B59: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==28627==    by 0x5B508E: ??? (in /usr/bin/python2.7)
==28627==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==28627== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   obj:/usr/bin/python2.7
   fun:PyString_FromFormatV
   fun:PyString_FromFormat
   obj:/usr/lib/pyshared/python2.7/numpy/core/umath.so
   obj:/usr/bin/python2.7
   fun:PyObject_GetAttr
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyInstance_New
   fun:PyEval_EvalFrameEx
}
test_in_place_simplification (__main__.Symbolictests) ... skipped 'Ignoring memory_heavy tests (--ignore_memory_heavy)'

----------------------------------------------------------------------
Ran 1 test in 0.019s

OK (skipped=1)
==28627== 
==28627== HEAP SUMMARY:
==28627==     in use at exit: 14,861,222 bytes in 4,235 blocks
==28627==   total heap usage: 35,700 allocs, 31,465 frees, 56,871,285 bytes allocated
==28627== 
==28627== 40 bytes in 1 blocks are definitely lost in loss record 60 of 1,052
==28627==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==28627==    by 0xE1578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==28627==    by 0xE15D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==28627==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==28627==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==28627==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==28627==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==28627==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==28627==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==28627==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==28627==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==28627==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==28627== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==28627== LEAK SUMMARY:
==28627==    definitely lost: 40 bytes in 1 blocks
==28627==    indirectly lost: 0 bytes in 0 blocks
==28627==      possibly lost: 1,141,536 bytes in 645 blocks
==28627==    still reachable: 13,719,614 bytes in 3,588 blocks
==28627==         suppressed: 32 bytes in 1 blocks
==28627== Reachable blocks (those to which a pointer was found) are not shown.
==28627== To see them, rerun with: --leak-check=full --show-reachable=yes
==28627== 
==28627== For counts of detected and suppressed errors, rerun with: -v
==28627== Use --track-origins=yes to see where uninitialised values come from
==28627== ERROR SUMMARY: 506 errors from 214 contexts (suppressed: 5827 from 254)

==============================
09. sdp.py
Memory leak: lost 40 bytes
==============================

==28723==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==28723==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==28723==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==28723==    by 0x51E203: ??? (in /usr/bin/python2.7)
==28723==    by 0x515D16: ??? (in /usr/bin/python2.7)
==28723== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
}
test_example1 (__main__.SDPtests) ... ok
test_example2 (__main__.SDPtests) ... ok
test_example2_perm (__main__.SDPtests) ... ok
test_linear_equality (__main__.SDPtests) ... ok
test_linear_interpolation (__main__.SDPtests) ... ok
test_linear_interpolation1 (__main__.SDPtests) ... ok
test_linear_interpolation1_A (__main__.SDPtests) ... ok
test_linear_interpolation1_A_boundsviol (__main__.SDPtests) ... ok
test_linear_interpolation1_bounds (__main__.SDPtests) ... ok
test_linear_interpolation2 (__main__.SDPtests) ... ok
test_memleak1 (__main__.SDPtests) ... ok
test_memleak2 (__main__.SDPtests) ... ok
test_nodsdp (__main__.SDPtests) ... ok
test_scalar (__main__.SDPtests) ... ok
test_simple_sdp (__main__.SDPtests) ... ok
test_simple_sdp_A (__main__.SDPtests) ... ok
test_simple_sdqp (__main__.SDPtests) ... ok
test_simple_sdqp_inactive (__main__.SDPtests) ... ok

----------------------------------------------------------------------
Ran 18 tests in 11.311s

OK
==28723== 
==28723== HEAP SUMMARY:
==28723==     in use at exit: 16,585,062 bytes in 5,210 blocks
==28723==   total heap usage: 174,507 allocs, 169,297 frees, 74,614,500 bytes allocated
==28723== 
==28723== 40 bytes in 1 blocks are definitely lost in loss record 172 of 1,362
==28723==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==28723==    by 0xE1578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==28723==    by 0xE15D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==28723==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==28723==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==28723==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==28723==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==28723==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==28723==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==28723==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==28723==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==28723==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==28723== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==28723== LEAK SUMMARY:
==28723==    definitely lost: 40 bytes in 1 blocks
==28723==    indirectly lost: 0 bytes in 0 blocks
==28723==      possibly lost: 1,297,625 bytes in 927 blocks
==28723==    still reachable: 15,287,365 bytes in 4,281 blocks
==28723==         suppressed: 32 bytes in 1 blocks
==28723== Reachable blocks (those to which a pointer was found) are not shown.
==28723== To see them, rerun with: --leak-check=full --show-reachable=yes
==28723== 
==28723== For counts of detected and suppressed errors, rerun with: -v
==28723== Use --track-origins=yes to see where uninitialised values come from
==28723== ERROR SUMMARY: 808 errors from 331 contexts (suppressed: 7816 from 314)

==============================
10. implicitfunction.py
Memory leak: lost 40 bytes
==============================

   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
}
==28957== Invalid read of size 4
==28957==    at 0x560160: ??? (in /usr/bin/python2.7)
==28957==    by 0x55BEF7: ??? (in /usr/bin/python2.7)
==28957==    by 0x52C95F: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==28957==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==28957==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==28957==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==28957==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==28957==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==28957==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==28957==    by 0x51E203: ??? (in /usr/bin/python2.7)
==28957==    by 0x4E6910: ??? (in /usr/bin/python2.7)
==28957==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==28957==  Address 0x118c6020 is not stack'd, malloc'd or (recently) free'd
==28957== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
}
ok
test_scalar1 (__main__.NLPtests) ... ok
test_scalar2 (__main__.NLPtests) ... ok
test_scalar2_indirect (__main__.NLPtests) ... ok
test_vector2 (__main__.NLPtests) ... ok

----------------------------------------------------------------------
Ran 8 tests in 36.923s

OK
==28957== 
==28957== HEAP SUMMARY:
==28957==     in use at exit: 14,934,130 bytes in 4,383 blocks
==28957==   total heap usage: 1,038,651 allocs, 1,034,268 frees, 135,517,925 bytes allocated
==28957== 
==28957== 40 bytes in 1 blocks are definitely lost in loss record 60 of 1,112
==28957==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==28957==    by 0xE1578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==28957==    by 0xE15D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==28957==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==28957==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==28957==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==28957==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==28957==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==28957==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==28957==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==28957==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==28957==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==28957== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==28957== LEAK SUMMARY:
==28957==    definitely lost: 40 bytes in 1 blocks
==28957==    indirectly lost: 0 bytes in 0 blocks
==28957==      possibly lost: 1,205,192 bytes in 779 blocks
==28957==    still reachable: 13,728,866 bytes in 3,602 blocks
==28957==         suppressed: 32 bytes in 1 blocks
==28957== Reachable blocks (those to which a pointer was found) are not shown.
==28957== To see them, rerun with: --leak-check=full --show-reachable=yes
==28957== 
==28957== For counts of detected and suppressed errors, rerun with: -v
==28957== Use --track-origins=yes to see where uninitialised values come from
==28957== ERROR SUMMARY: 622 errors from 274 contexts (suppressed: 8562 from 278)

==============================
11. integration.py
Memory leak: lost 40 bytes
==============================

==29703==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29703== 
{
   <insert_a_suppression_name_here>
   Memcheck:Value8
   obj:/usr/bin/python2.7
   fun:PyString_Format
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
}
ok
test_glibcbug (__main__.Integrationtests) ... ok
test_hess (__main__.Integrationtests) ... ok
test_hess3 (__main__.Integrationtests) ... ok
test_hess4 (__main__.Integrationtests) ... ok
test_hess5 (__main__.Integrationtests) ... ok
test_hess6 (__main__.Integrationtests) ... ok
test_hessian2D (__main__.Integrationtests) ... ok
test_issue535 (__main__.Integrationtests) ... ok
test_issue87 (__main__.Integrationtests) ... ok
test_issue92 (__main__.Integrationtests) ... ok
test_issue92b (__main__.Integrationtests) ... ok
test_issue92c (__main__.Integrationtests) ... ok
test_jac (__main__.Integrationtests) ... skipped 'Ignoring memory_heavy tests (--ignore_memory_heavy)'
test_jac1 (__main__.Integrationtests) ... ok
test_jac2 (__main__.Integrationtests) ... ok
test_linear_system (__main__.Integrationtests) ... ==29703== Invalid read of size 4
==29703==    at 0x560160: ??? (in /usr/bin/python2.7)
==29703==    by 0x55BEF7: ??? (in /usr/bin/python2.7)
==29703==    by 0x52C95F: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29703==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==29703==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29703==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==29703==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==29703==    by 0x5B6B59: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==29703==    by 0x5B508E: ??? (in /usr/bin/python2.7)
==29703==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==29703==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==29703==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==29703==  Address 0x605e020 is 304 bytes inside a block of size 537 free'd
==29703==    at 0x4C2AA8C: operator delete(void*) (vg_replace_malloc.c:480)
==29703==    by 0xDBE17DC: std::basic_stringstream<char, std::char_traits<char>, std::allocator<char> >::~basic_stringstream() (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.17)
==29703==    by 0x7BEFAC4: CasADi::GenericMatrix<CasADi::Matrix<CasADi::SX> >::sym(std::string const&, CasADi::CRSSparsity const&, int) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==29703==    by 0x8858F3D: std::pair<CasADi::FX, CasADi::FX> CasADi::IntegratorInternal::getAugmentedGen<CasADi::Matrix<CasADi::SX>, CasADi::SXFunction>(int, int) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==29703==    by 0x885465A: CasADi::IntegratorInternal::getAugmented(int, int) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==29703==    by 0x8851232: CasADi::IntegratorInternal::getDerivative(int, int) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==29703==    by 0x87DC809: CasADi::FXInternal::derivative(int, int) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==29703==    by 0x884DED6: CasADi::IntegratorInternal::evaluate(int, int) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==29703==    by 0x87C27E2: CasADi::FX::evaluate(int, int) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==29703==    by 0x784D756: _wrap_FX_evaluate (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==29703==    by 0x529E44: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29703==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==29703== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
   fun:PyImport_ExecCodeModuleEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
}
==29703== Invalid read of size 4
==29703==    at 0x560160: ??? (in /usr/bin/python2.7)
==29703==    by 0x560F2C: PyParser_AddToken (in /usr/bin/python2.7)
==29703==    by 0x528FCC: ??? (in /usr/bin/python2.7)
==29703==    by 0x52995B: PyParser_ASTFromString (in /usr/bin/python2.7)
==29703==    by 0x5AA4AF: PyRun_StringFlags (in /usr/bin/python2.7)
==29703==    by 0x52F0AA: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29703==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==29703==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29703==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==29703==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==29703==    by 0x5B6B59: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==29703==    by 0x5B508E: ??? (in /usr/bin/python2.7)
==29703==  Address 0x6a94020 is not stack'd, malloc'd or (recently) free'd
==29703== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   obj:/usr/bin/python2.7
   fun:PyParser_AddToken
   obj:/usr/bin/python2.7
   fun:PyParser_ASTFromString
   fun:PyRun_StringFlags
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
   fun:PyImport_ExecCodeModuleEx
   obj:/usr/bin/python2.7
}
--
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
}
==29703== Invalid read of size 4
==29703==    at 0x560160: ??? (in /usr/bin/python2.7)
==29703==    by 0x514484: ??? (in /usr/bin/python2.7)
==29703==    by 0x4A5685: ??? (in /usr/bin/python2.7)
==29703==    by 0x4A6789: ??? (in /usr/bin/python2.7)
==29703==    by 0x52DD0C: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29703==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==29703==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29703==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==29703==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==29703==    by 0x5B6B59: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==29703==    by 0x5B508E: ??? (in /usr/bin/python2.7)
==29703==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==29703==  Address 0x1227e020 is not stack'd, malloc'd or (recently) free'd
==29703== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
   fun:PyImport_ExecCodeModuleEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
}
==29703== Invalid read of size 4
==29703==    at 0x560160: ??? (in /usr/bin/python2.7)
==29703==    by 0x53D2D0: ??? (in /usr/bin/python2.7)
==29703==    by 0x4AB352: ??? (in /usr/bin/python2.7)
==29703==    by 0x503323: ??? (in /usr/bin/python2.7)
==29703==    by 0x504D43: ??? (in /usr/bin/python2.7)
==29703==    by 0x59EBB2: ??? (in /usr/bin/python2.7)
==29703==    by 0x504DA3: ??? (in /usr/bin/python2.7)
==29703==    by 0x506E94: PyAST_Compile (in /usr/bin/python2.7)
==29703==    by 0x4C643E: ??? (in /usr/bin/python2.7)
==29703==    by 0x5AA4CD: PyRun_StringFlags (in /usr/bin/python2.7)
==29703==    by 0x52F0AA: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29703==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==29703==  Address 0x12345020 is 16 bytes before a block of size 28 free'd
==29703==    at 0x4C2AA8C: operator delete(void*) (vg_replace_malloc.c:480)
==29703==    by 0x7C7150E: CasADi::CVodesInternal::rhs(double, double const*, double*) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==29703==    by 0x7C71583: CasADi::CVodesInternal::rhs_wrapper(double, _generic_N_Vector*, _generic_N_Vector*, void*) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==29703==    by 0x7CA83A1: cvNlsNewton (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==29703==    by 0x7CA9FC6: cvStep (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==29703==    by 0x7CAEEB0: CVode (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==29703==    by 0x7C68EC2: CasADi::CVodesInternal::integrate(double) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==29703==    by 0x884F69C: CasADi::IntegratorInternal::evaluate(int, int) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==29703==    by 0x87CFF58: CasADi::FXInternal::evaluateD(CasADi::MXNode*, std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > const&, std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > > const&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > >&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > > const&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > >&, std::vector<int, std::allocator<int> >&, std::vector<double, std::allocator<double> >&) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==29703==    by 0x88BCD4A: CasADi::CallFX::evaluateD(std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > const&, std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > > const&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > >&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > > const&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > >&, std::vector<int, std::allocator<int> >&, std::vector<double, std::allocator<double> >&) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==29703==    by 0x8829D39: CasADi::MXFunctionInternal::evaluate(int, int) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==29703==    by 0x87CFF58: CasADi::FXInternal::evaluateD(CasADi::MXNode*, std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > const&, std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > > const&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > >&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > > const&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > >&, std::vector<int, std::allocator<int> >&, std::vector<double, std::allocator<double> >&) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==29703== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyAST_Compile
   obj:/usr/bin/python2.7
   fun:PyRun_StringFlags
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
}
==29703== Invalid read of size 4
==29703==    at 0x560160: ??? (in /usr/bin/python2.7)
==29703==    by 0x53D2D0: ??? (in /usr/bin/python2.7)
==29703==    by 0x480CBC: ??? (in /usr/bin/python2.7)
==29703==    by 0x47F5FD: ??? (in /usr/bin/python2.7)
==29703==    by 0x504C60: ??? (in /usr/bin/python2.7)
==29703==    by 0x59EBB2: ??? (in /usr/bin/python2.7)
==29703==    by 0x504DA3: ??? (in /usr/bin/python2.7)
==29703==    by 0x506E94: PyAST_Compile (in /usr/bin/python2.7)
==29703==    by 0x4C643E: ??? (in /usr/bin/python2.7)
==29703==    by 0x5AA4CD: PyRun_StringFlags (in /usr/bin/python2.7)
==29703==    by 0x52F0AA: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29703==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==29703==  Address 0x151d8020 is not stack'd, malloc'd or (recently) free'd
==29703== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyAST_Compile
   obj:/usr/bin/python2.7
   fun:PyRun_StringFlags
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
}
ok
test_lsolvers (__main__.Integrationtests) ... skipped 'Ignoring memory_heavy tests (--ignore_memory_heavy)'
test_mathieu_system (__main__.Integrationtests) ... ok
test_nl_system (__main__.Integrationtests) ... ok
test_parameterize_time (__main__.Integrationtests) ... ok
test_tools (__main__.Integrationtests) ... ok
test_tools_trivial (__main__.Integrationtests) ... ok

----------------------------------------------------------------------
Ran 29 tests in 922.780s

OK (skipped=3)
==29703== 
==29703== HEAP SUMMARY:
==29703==     in use at exit: 20,813,892 bytes in 6,048 blocks
==29703==   total heap usage: 52,171,790 allocs, 52,165,742 frees, 3,970,879,804 bytes allocated
==29703== 
==29703== 40 bytes in 1 blocks are definitely lost in loss record 179 of 1,651
==29703==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==29703==    by 0xE5578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==29703==    by 0xE55D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==29703==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==29703==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==29703==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==29703==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==29703==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==29703==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==29703==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29703==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==29703==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==29703== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==29703== LEAK SUMMARY:
==29703==    definitely lost: 40 bytes in 1 blocks
==29703==    indirectly lost: 0 bytes in 0 blocks
==29703==      possibly lost: 1,430,648 bytes in 1,512 blocks
==29703==    still reachable: 19,383,172 bytes in 4,534 blocks
==29703==         suppressed: 32 bytes in 1 blocks
==29703== Reachable blocks (those to which a pointer was found) are not shown.
==29703== To see them, rerun with: --leak-check=full --show-reachable=yes
==29703== 
==29703== For counts of detected and suppressed errors, rerun with: -v
==29703== Use --track-origins=yes to see where uninitialised values come from
==29703== ERROR SUMMARY: 1182 errors from 450 contexts (suppressed: 13702 from 412)

==============================
12. simulator.py
Memory leak: lost 40 bytes
==============================

   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   obj:/usr/lib/pyshared/python2.7/numpy/core/multiarray.so
   obj:/usr/bin/python2.7
}
==7373== Use of uninitialised value of size 8
==7373==    at 0x56017E: ??? (in /usr/bin/python2.7)
==7373==    by 0x55BEF7: ??? (in /usr/bin/python2.7)
==7373==    by 0x52CD78: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==7373==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==7373==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==7373==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==7373==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==7373==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==7373==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==7373==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==7373==    by 0xE518063: ??? (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==7373==    by 0x476715: ??? (in /usr/bin/python2.7)
==7373== 
{
   <insert_a_suppression_name_here>
   Memcheck:Value8
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   obj:/usr/lib/pyshared/python2.7/numpy/core/multiarray.so
   obj:/usr/bin/python2.7
}
ok
test_simulator_sensitivities (__main__.Simulatortests) ... ok
test_simulator_sensitivities_adj (__main__.Simulatortests) ... ok
test_simulator_time_offset (__main__.Simulatortests) ... ok

----------------------------------------------------------------------
Ran 10 tests in 107.952s

OK
==7373== 
==7373== HEAP SUMMARY:
==7373==     in use at exit: 16,029,226 bytes in 5,196 blocks
==7373==   total heap usage: 2,060,991 allocs, 2,055,795 frees, 157,936,178 bytes allocated
==7373== 
==7373== 40 bytes in 1 blocks are definitely lost in loss record 173 of 1,364
==7373==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==7373==    by 0xE5578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==7373==    by 0xE55D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==7373==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==7373==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==7373==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==7373==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==7373==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==7373==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==7373==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==7373==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==7373==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==7373== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==7373== LEAK SUMMARY:
==7373==    definitely lost: 40 bytes in 1 blocks
==7373==    indirectly lost: 0 bytes in 0 blocks
==7373==      possibly lost: 1,338,039 bytes in 1,217 blocks
==7373==    still reachable: 14,691,115 bytes in 3,977 blocks
==7373==         suppressed: 32 bytes in 1 blocks
==7373== Reachable blocks (those to which a pointer was found) are not shown.
==7373== To see them, rerun with: --leak-check=full --show-reachable=yes
==7373== 
==7373== For counts of detected and suppressed errors, rerun with: -v
==7373== Use --track-origins=yes to see where uninitialised values come from
==7373== ERROR SUMMARY: 1721 errors from 346 contexts (suppressed: 11347 from 298)

==============================
13. typemaps_futurediv.py
Memory leak: lost 40 bytes
==============================

   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
}
==8630== Use of uninitialised value of size 8
==8630==    at 0x56017E: ??? (in /usr/bin/python2.7)
==8630==    by 0x4708C5: PyString_Format (in /usr/bin/python2.7)
==8630==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==8630==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==8630==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==8630==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==8630==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==8630==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==8630==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==8630==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==8630==    by 0x51E203: ??? (in /usr/bin/python2.7)
==8630==    by 0x4E6910: ??? (in /usr/bin/python2.7)
==8630== 
{
   <insert_a_suppression_name_here>
   Memcheck:Value8
   obj:/usr/bin/python2.7
   fun:PyString_Format
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
}
ok
test_autoconversionMX (__main__.typemaptests) ... ok
test_floordiv (__main__.typemaptests) ... ok

----------------------------------------------------------------------
Ran 3 tests in 27.215s

OK
==8630== 
==8630== HEAP SUMMARY:
==8630==     in use at exit: 15,727,089 bytes in 4,725 blocks
==8630==   total heap usage: 765,350 allocs, 760,625 frees, 135,067,828 bytes allocated
==8630== 
==8630== 40 bytes in 1 blocks are definitely lost in loss record 60 of 1,171
==8630==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==8630==    by 0xE1578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==8630==    by 0xE15D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==8630==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==8630==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==8630==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==8630==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==8630==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==8630==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==8630==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==8630==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==8630==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==8630== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==8630== LEAK SUMMARY:
==8630==    definitely lost: 40 bytes in 1 blocks
==8630==    indirectly lost: 0 bytes in 0 blocks
==8630==      possibly lost: 1,244,283 bytes in 881 blocks
==8630==    still reachable: 14,482,734 bytes in 3,842 blocks
==8630==         suppressed: 32 bytes in 1 blocks
==8630== Reachable blocks (those to which a pointer was found) are not shown.
==8630== To see them, rerun with: --leak-check=full --show-reachable=yes
==8630== 
==8630== For counts of detected and suppressed errors, rerun with: -v
==8630== Use --track-origins=yes to see where uninitialised values come from
==8630== ERROR SUMMARY: 576 errors from 292 contexts (suppressed: 8896 from 299)

==============================
14. matrix.py
Memory leak: lost 40 bytes
==============================

   <insert_a_suppression_name_here>
   Memcheck:Value8
   fun:_PyString_Resize
   fun:PyString_Format
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
}
ok
test_isRegular (__main__.Matrixtests) ... ok
test_issue298 (__main__.Matrixtests) ... ok
test_iter (__main__.Matrixtests) ... ok
test_listslice (__main__.Matrixtests) ... ok
test_mul (__main__.Matrixtests) ... ok
test_nonmonotonous_indexing (__main__.Matrixtests) ... ok
test_numpy (__main__.Matrixtests) ... ok
test_remove (__main__.Matrixtests) ... ok
test_sizes (__main__.Matrixtests) ... ok
test_slicestepnegative (__main__.Matrixtests) ... ok
test_solve (__main__.Matrixtests) ... ok
test_sparsesym (__main__.Matrixtests) ... ok
test_sparsity_indexing (__main__.Matrixtests) ... ok
test_sprank (__main__.Matrixtests) ... ok
test_sum (__main__.Matrixtests) ... ok
test_trans (__main__.Matrixtests) ... ok
test_tril2symm (__main__.Matrixtests) ... ok
test_truth (__main__.Matrixtests) ... ok
test_tuple_unpacking (__main__.Matrixtests) ... ok
test_vecNZcat (__main__.Matrixtests) ... ok
test_veccat (__main__.Matrixtests) ... ok
test_vertcat (__main__.Matrixtests) ... ok
test_vertcat_empty (__main__.Matrixtests) ... ok
test_vertsplit (__main__.Matrixtests) ... ok

----------------------------------------------------------------------
Ran 45 tests in 56.083s

OK
==9035== 
==9035== HEAP SUMMARY:
==9035==     in use at exit: 18,456,879 bytes in 4,751 blocks
==9035==   total heap usage: 1,896,371 allocs, 1,891,620 frees, 121,862,168 bytes allocated
==9035== 
==9035== 40 bytes in 1 blocks are definitely lost in loss record 168 of 1,287
==9035==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==9035==    by 0xE5578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==9035==    by 0xE55D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==9035==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==9035==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==9035==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==9035==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==9035==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==9035==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==9035==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==9035==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==9035==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==9035== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==9035== LEAK SUMMARY:
==9035==    definitely lost: 40 bytes in 1 blocks
==9035==    indirectly lost: 0 bytes in 0 blocks
==9035==      possibly lost: 1,272,805 bytes in 937 blocks
==9035==    still reachable: 17,184,002 bytes in 3,812 blocks
==9035==         suppressed: 32 bytes in 1 blocks
==9035== Reachable blocks (those to which a pointer was found) are not shown.
==9035== To see them, rerun with: --leak-check=full --show-reachable=yes
==9035== 
==9035== For counts of detected and suppressed errors, rerun with: -v
==9035== Use --track-origins=yes to see where uninitialised values come from
==9035== ERROR SUMMARY: 869 errors from 351 contexts (suppressed: 18599 from 319)

==============================
15. ocp.py
Memory leak: lost 40 bytes
==============================

   fun:PyImport_ExecCodeModuleEx
   obj:/usr/bin/python2.7
}
==9742== Use of uninitialised value of size 8
==9742==    at 0x56017E: ??? (in /usr/bin/python2.7)
==9742==    by 0x4708C5: PyString_Format (in /usr/bin/python2.7)
==9742==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==9742==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==9742==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==9742==    by 0x51E203: ??? (in /usr/bin/python2.7)
==9742==    by 0x50C95F: PyInstance_New (in /usr/bin/python2.7)
==9742==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==9742==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==9742==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==9742==    by 0x5B6B59: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==9742==    by 0x5B508E: ??? (in /usr/bin/python2.7)
==9742== 
{
   <insert_a_suppression_name_here>
   Memcheck:Value8
   obj:/usr/bin/python2.7
   fun:PyString_Format
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyInstance_New
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
   fun:PyImport_ExecCodeModuleEx
   obj:/usr/bin/python2.7
}
testMSclassSimple (__main__.OCPtests) ... ok
testMSclassSimple2 (__main__.OCPtests) ... ok
testMSclass_prim (__main__.OCPtests) ... ok
test_XML (__main__.OCPtests) ... ok
test_singleshooting (__main__.OCPtests) ... ok
test_singleshooting2 (__main__.OCPtests) ... ok
testdiscrete (__main__.OCPtests) ... ok

----------------------------------------------------------------------
Ran 7 tests in 98.774s

OK
==9742== 
==9742== HEAP SUMMARY:
==9742==     in use at exit: 18,069,606 bytes in 4,391 blocks
==9742==   total heap usage: 2,416,434 allocs, 2,412,043 frees, 200,520,332 bytes allocated
==9742== 
==9742== 40 bytes in 1 blocks are definitely lost in loss record 61 of 1,116
==9742==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==9742==    by 0xE1578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==9742==    by 0xE15D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==9742==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==9742==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==9742==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==9742==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==9742==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==9742==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==9742==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==9742==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==9742==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==9742== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==9742== LEAK SUMMARY:
==9742==    definitely lost: 40 bytes in 1 blocks
==9742==    indirectly lost: 0 bytes in 0 blocks
==9742==      possibly lost: 1,204,168 bytes in 780 blocks
==9742==    still reachable: 16,865,366 bytes in 3,609 blocks
==9742==         suppressed: 32 bytes in 1 blocks
==9742== Reachable blocks (those to which a pointer was found) are not shown.
==9742== To see them, rerun with: --leak-check=full --show-reachable=yes
==9742== 
==9742== For counts of detected and suppressed errors, rerun with: -v
==9742== Use --track-origins=yes to see where uninitialised values come from
==9742== ERROR SUMMARY: 616 errors from 275 contexts (suppressed: 5802 from 254)

==============================
16. mx.py
Memory leak: lost 40 bytes
==============================

test_identitySX (__main__.MXtests) ... ok
test_if_else (__main__.MXtests) ... ok
test_if_else_zero (__main__.MXtests) ... ok
test_imatrix_index (__main__.MXtests) ... ok
test_indexingOutOfBounds (__main__.MXtests) ... ok
test_indexinglimits (__main__.MXtests) ... ok
test_indirection (__main__.MXtests) ... ok
test_isRegular (__main__.MXtests) ... ok
test_issue104 (__main__.MXtests) ... ok
test_issue107 (__main__.MXtests) ... ok
test_issue134 (__main__.MXtests) ... ok
test_issue184 (__main__.MXtests) ... ok
test_issue83 (__main__.MXtests) ... ok
test_iter (__main__.MXtests) ... ok
test_jacobian_empty (__main__.MXtests) ... ok
test_jacobian_tools (__main__.MXtests) ... ok
test_matrix_expand (__main__.MXtests) ... ok
test_mul (__main__.MXtests) ... ok
test_mul_sparsity (__main__.MXtests) ... ok
test_mul_zero_wrong (__main__.MXtests) ... ok
test_mxnull (__main__.MXtests) ... ok
test_mxnullop (__main__.MXtests) ... ok
test_mxnulloutput (__main__.MXtests) ... ok
test_null (__main__.MXtests) ... ok
test_printLimiting (__main__.MXtests) ... ok
test_regression491 (__main__.MXtests) ... ok
test_reshape (__main__.MXtests) ... ok
test_scalarMX (__main__.MXtests) ... ok
test_sparsity_indexing (__main__.MXtests) ... ok
test_subsass (__main__.MXtests) ... ok
test_symbolcheck (__main__.MXtests) ... ok
test_ticket (__main__.MXtests) ... ok
test_trans (__main__.MXtests) ... ok
test_tril2symm (__main__.MXtests) ... ok
test_truth (__main__.MXtests) ... ok
test_unite (__main__.MXtests) ... ok
test_veccats (__main__.MXtests) ... ok
test_vertcat (__main__.MXtests) ... ok
test_vertcat_empty (__main__.MXtests) ... skipped 'known bug (run with --known_bugs to include it)'
test_vertsplit (__main__.MXtests) ... ok

----------------------------------------------------------------------
Ran 87 tests in 86.221s

OK (skipped=3)
==10872== 
==10872== HEAP SUMMARY:
==10872==     in use at exit: 16,261,046 bytes in 5,243 blocks
==10872==   total heap usage: 1,769,023 allocs, 1,763,780 frees, 367,111,600 bytes allocated
==10872== 
==10872== 40 bytes in 1 blocks are definitely lost in loss record 61 of 1,223
==10872==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==10872==    by 0xED578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==10872==    by 0xED5D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==10872==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==10872==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==10872==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==10872==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==10872==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==10872==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==10872==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==10872==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==10872==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==10872== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==10872== LEAK SUMMARY:
==10872==    definitely lost: 40 bytes in 1 blocks
==10872==    indirectly lost: 0 bytes in 0 blocks
==10872==      possibly lost: 1,471,091 bytes in 1,339 blocks
==10872==    still reachable: 14,789,883 bytes in 3,902 blocks
==10872==         suppressed: 32 bytes in 1 blocks
==10872== Reachable blocks (those to which a pointer was found) are not shown.
==10872== To see them, rerun with: --leak-check=full --show-reachable=yes
==10872== 
==10872== For counts of detected and suppressed errors, rerun with: -v
==10872== Use --track-origins=yes to see where uninitialised values come from
==10872== ERROR SUMMARY: 2872 errors from 397 contexts (suppressed: 14174 from 273)

==============================
17. nlp.py
Memory leak: lost 40 bytes
==============================

==11956==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==11956==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==11956==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==11956== 
{
   <insert_a_suppression_name_here>
   Memcheck:Cond
   obj:/usr/bin/python2.7
   fun:PyString_Format
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
   fun:PyImport_ExecCodeModuleEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
}
==11956== Use of uninitialised value of size 8
==11956==    at 0x56017E: ??? (in /usr/bin/python2.7)
==11956==    by 0x4708C5: PyString_Format (in /usr/bin/python2.7)
==11956==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==11956==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==11956==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==11956==    by 0x5B6B59: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==11956==    by 0x5B508E: ??? (in /usr/bin/python2.7)
==11956==    by 0x435B62: ??? (in /usr/bin/python2.7)
==11956==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==11956==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==11956==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==11956==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==11956== 
{
   <insert_a_suppression_name_here>
   Memcheck:Value8
   obj:/usr/bin/python2.7
   fun:PyString_Format
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
   fun:PyImport_ExecCodeModuleEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
}
testIPOPT (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testIPOPT_par (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testIPOPTc (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testIPOPTc2 (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testIPOPTcmx (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testIPOPTdeg (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testIPOPTdegc (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testIPOPTinf (__main__.NLPtests) ... ok
testIPOPTmx (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testIPOPTnoc (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testIPOPTnorm (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testIPOPTrb (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testIPOPTrb2 (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testIPOPTrbf (__main__.NLPtests) ... ok
testIPOPTrhb (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testIPOPTrhb2 (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testIPOPTrhb2_gen (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testIPOPTrhb2_gen_par (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testIPOPTrhb2_par (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testIPOPTrhb_gen (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testIPOPTrhb_gen_par (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testIPOPTrhb_gen_xnonfree (__main__.NLPtests) ... ok
testIPOPTrhb_par (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testXfreeChange (__main__.NLPtests) ... ok
test_QP (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
test_QP2 (__main__.NLPtests) ... ok
test_QP2_unconvex (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "Indefinite Hessian detected..." issued  on line 370 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
test_jacG_empty (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "Indefinite Hessian detected..." issued  on line 370 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
test_tol_pr (__main__.NLPtests) ... ok
test_warmstart (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testactiveLBG (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "Indefinite Hessian detected..." issued  on line 370 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testactiveLBX (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "Indefinite Hessian detected..." issued  on line 370 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testactiveUBG (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "Indefinite Hessian detected..." issued  on line 370 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testactiveUBX (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "Indefinite Hessian detected..." issued  on line 370 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok
testboundsviol (__main__.NLPtests) ... CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/stabilized_sqp_internal.cpp". 
ok

----------------------------------------------------------------------
Ran 35 tests in 140.881s

OK
==11956== 
==11956== HEAP SUMMARY:
==11956==     in use at exit: 18,385,555 bytes in 4,497 blocks
==11956==   total heap usage: 9,107,822 allocs, 9,103,325 frees, 760,534,996 bytes allocated
==11956== 
==11956== 40 bytes in 1 blocks are definitely lost in loss record 62 of 1,104
==11956==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==11956==    by 0xE5578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==11956==    by 0xE55D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==11956==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==11956==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==11956==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==11956==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==11956==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==11956==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==11956==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==11956==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==11956==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==11956== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==11956== LEAK SUMMARY:
==11956==    definitely lost: 40 bytes in 1 blocks
==11956==    indirectly lost: 0 bytes in 0 blocks
==11956==      possibly lost: 1,229,613 bytes in 847 blocks
==11956==    still reachable: 17,155,870 bytes in 3,648 blocks
==11956==         suppressed: 32 bytes in 1 blocks
==11956== Reachable blocks (those to which a pointer was found) are not shown.
==11956== To see them, rerun with: --leak-check=full --show-reachable=yes
==11956== 
==11956== For counts of detected and suppressed errors, rerun with: -v
==11956== Use --track-origins=yes to see where uninitialised values come from
==11956== ERROR SUMMARY: 971 errors from 278 contexts (suppressed: 8612 from 299)

==============================
18. vectortools.py
Memory leak: lost 40 bytes
==============================

   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
   fun:PyImport_ExecCodeModuleEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
}
==13525== Use of uninitialised value of size 8
==13525==    at 0x519085: ??? (in /usr/bin/python2.7)
==13525==    by 0x554B7C: PyUnicodeUCS4_Join (in /usr/bin/python2.7)
==13525==    by 0x555489: ??? (in /usr/bin/python2.7)
==13525==    by 0x52A42B: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==13525==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==13525==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==13525==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==13525==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==13525==    by 0x5B6B59: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==13525==    by 0x5B508E: ??? (in /usr/bin/python2.7)
==13525==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==13525==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==13525== 
{
   <insert_a_suppression_name_here>
   Memcheck:Value8
   obj:/usr/bin/python2.7
   fun:PyUnicodeUCS4_Join
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
   fun:PyImport_ExecCodeModuleEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
}
test_complement (__main__.Vectortoolsstests) ... ok

----------------------------------------------------------------------
Ran 1 test in 0.275s

OK
==13525== 
==13525== HEAP SUMMARY:
==13525==     in use at exit: 16,492,423 bytes in 5,027 blocks
==13525==   total heap usage: 40,902 allocs, 35,875 frees, 61,526,606 bytes allocated
==13525== 
==13525== 40 bytes in 1 blocks are definitely lost in loss record 172 of 1,307
==13525==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==13525==    by 0xE1578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==13525==    by 0xE15D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==13525==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==13525==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==13525==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==13525==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==13525==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==13525==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==13525==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==13525==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==13525==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==13525== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==13525== LEAK SUMMARY:
==13525==    definitely lost: 40 bytes in 1 blocks
==13525==    indirectly lost: 0 bytes in 0 blocks
==13525==      possibly lost: 1,230,153 bytes in 782 blocks
==13525==    still reachable: 15,262,198 bytes in 4,243 blocks
==13525==         suppressed: 32 bytes in 1 blocks
==13525== Reachable blocks (those to which a pointer was found) are not shown.
==13525== To see them, rerun with: --leak-check=full --show-reachable=yes
==13525== 
==13525== For counts of detected and suppressed errors, rerun with: -v
==13525== Use --track-origins=yes to see where uninitialised values come from
==13525== ERROR SUMMARY: 521 errors from 267 contexts (suppressed: 6095 from 264)

==============================
19. fx.py
Memory leak: lost 40 bytes
==============================

   obj:/usr/bin/python2.7
   fun:PyInstance_New
   fun:PyEval_EvalFrameEx
}
==13651== Invalid read of size 4
==13651==    at 0x560160: ??? (in /usr/bin/python2.7)
==13651==    by 0x520226: PyString_FromFormatV (in /usr/bin/python2.7)
==13651==    by 0x523478: PyString_FromFormat (in /usr/bin/python2.7)
==13651==    by 0xEA05F01: ??? (in /usr/lib/pyshared/python2.7/numpy/core/umath.so)
==13651==    by 0x50E4EB: ??? (in /usr/bin/python2.7)
==13651==    by 0x4FE03C: PyObject_GetAttr (in /usr/bin/python2.7)
==13651==    by 0x552BAF: ??? (in /usr/bin/python2.7)
==13651==    by 0x529E44: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==13651==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==13651==    by 0x51E203: ??? (in /usr/bin/python2.7)
==13651==    by 0x50C95F: PyInstance_New (in /usr/bin/python2.7)
==13651==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==13651==  Address 0xfde4020 is 1,104 bytes inside a block of size 1,242 free'd
==13651==    at 0x4C2C47E: realloc (vg_replace_malloc.c:662)
==13651==    by 0x520226: PyString_FromFormatV (in /usr/bin/python2.7)
==13651==    by 0x523478: PyString_FromFormat (in /usr/bin/python2.7)
==13651==    by 0xEA05F01: ??? (in /usr/lib/pyshared/python2.7/numpy/core/umath.so)
==13651==    by 0x50E4EB: ??? (in /usr/bin/python2.7)
==13651==    by 0x4FE03C: PyObject_GetAttr (in /usr/bin/python2.7)
==13651==    by 0x552BAF: ??? (in /usr/bin/python2.7)
==13651==    by 0x529E44: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==13651==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==13651==    by 0x51E203: ??? (in /usr/bin/python2.7)
==13651==    by 0x50C95F: PyInstance_New (in /usr/bin/python2.7)
==13651==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==13651== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   obj:/usr/bin/python2.7
   fun:PyString_FromFormatV
   fun:PyString_FromFormat
   obj:/usr/lib/pyshared/python2.7/numpy/core/umath.so
   obj:/usr/bin/python2.7
   fun:PyObject_GetAttr
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyInstance_New
   fun:PyEval_EvalFrameEx
}
test_CustomFunction (__main__.FXtests) ... ok
test_CustomFunctionDefault (__main__.FXtests) ... ok
test_MXFunctionSeed (__main__.FXtests) ... ok
test_Parallelizer (__main__.FXtests) ... CasADi warning: "OpenMP parallelization is not available, switching to serial mode. Recompile CasADi setting the option WITH_OPENMP to ON." issued  on line 56 of file "/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/parallelizer_internal.cpp". 
ok
test_Parallelizer2 (__main__.FXtests) ... CasADi warning: "OpenMP parallelization is not available, switching to serial mode. Recompile CasADi setting the option WITH_OPENMP to ON." issued  on line 56 of file "/home/casadibot/slaves/linuxbot/full/source/symbolic/fx/parallelizer_internal.cpp". 
ok
test_ParallelizerMXCall (__main__.FXtests) ... ok
test_assert_derivatives (__main__.FXtests) ... ok
test_call_empty (__main__.FXtests) ... ok
test_customIO (__main__.FXtests) ... ok
test_derivative_simplifications (__main__.FXtests) ... ok
test_getOutput (__main__.FXtests) ... ok
test_hessians (__main__.FXtests) ... skipped 'Ignoring memory_heavy tests (--ignore_memory_heavy)'
test_issue304 (__main__.FXtests) ... ok
test_jacobian (__main__.FXtests) ... ok
test_jacobiangenerator (__main__.FXtests) ... ok
test_jacobians (__main__.FXtests) ... skipped 'Ignoring memory_heavy tests (--ignore_memory_heavy)'
test_set_wrong (__main__.FXtests) ... ok
test_sparsitygenerator (__main__.FXtests) ... ok
test_unknown_options (__main__.FXtests) ... ok
test_xfunction (__main__.FXtests) ... ok

----------------------------------------------------------------------
Ran 20 tests in 36.141s

OK (skipped=2)
==13651== 
==13651== HEAP SUMMARY:
==13651==     in use at exit: 14,988,768 bytes in 4,482 blocks
==13651==   total heap usage: 735,569 allocs, 731,087 frees, 223,216,003 bytes allocated
==13651== 
==13651== 40 bytes in 1 blocks are definitely lost in loss record 61 of 1,143
==13651==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==13651==    by 0xE5578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==13651==    by 0xE55D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==13651==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==13651==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==13651==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==13651==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==13651==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==13651==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==13651==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==13651==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==13651==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==13651== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==13651== LEAK SUMMARY:
==13651==    definitely lost: 40 bytes in 1 blocks
==13651==    indirectly lost: 0 bytes in 0 blocks
==13651==      possibly lost: 1,243,344 bytes in 852 blocks
==13651==    still reachable: 13,745,352 bytes in 3,628 blocks
==13651==         suppressed: 32 bytes in 1 blocks
==13651== Reachable blocks (those to which a pointer was found) are not shown.
==13651== To see them, rerun with: --leak-check=full --show-reachable=yes
==13651== 
==13651== For counts of detected and suppressed errors, rerun with: -v
==13651== Use --track-origins=yes to see where uninitialised values come from
==13651== ERROR SUMMARY: 774 errors from 314 contexts (suppressed: 6476 from 332)

==============================
20. lpsolver.py
Memory leak: lost 40 bytes
==============================

   fun:PyInstance_New
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
   fun:PyImport_ExecCodeModuleEx
   obj:/usr/bin/python2.7
}
==14128== Use of uninitialised value of size 8
==14128==    at 0x56017E: ??? (in /usr/bin/python2.7)
==14128==    by 0x4708C5: PyString_Format (in /usr/bin/python2.7)
==14128==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14128==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14128==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==14128==    by 0x51E203: ??? (in /usr/bin/python2.7)
==14128==    by 0x50C95F: PyInstance_New (in /usr/bin/python2.7)
==14128==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14128==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==14128==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==14128==    by 0x5B6B59: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==14128==    by 0x5B508E: ??? (in /usr/bin/python2.7)
==14128== 
{
   <insert_a_suppression_name_here>
   Memcheck:Value8
   obj:/usr/bin/python2.7
   fun:PyString_Format
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyInstance_New
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
   fun:PyImport_ExecCodeModuleEx
   obj:/usr/bin/python2.7
}
test_all (__main__.LPSolverTests) ... ok
test_bounds (__main__.LPSolverTests) ... ok
testboundsviol (__main__.LPSolverTests) ... ok

----------------------------------------------------------------------
Ran 3 tests in 3.981s

OK
==14128== 
==14128== HEAP SUMMARY:
==14128==     in use at exit: 14,895,691 bytes in 4,305 blocks
==14128==   total heap usage: 63,695 allocs, 59,390 frees, 57,557,478 bytes allocated
==14128== 
==14128== 40 bytes in 1 blocks are definitely lost in loss record 62 of 1,088
==14128==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==14128==    by 0xE1578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==14128==    by 0xE15D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==14128==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==14128==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==14128==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==14128==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==14128==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==14128==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==14128==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14128==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==14128==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==14128== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==14128== LEAK SUMMARY:
==14128==    definitely lost: 40 bytes in 1 blocks
==14128==    indirectly lost: 0 bytes in 0 blocks
==14128==      possibly lost: 1,169,616 bytes in 706 blocks
==14128==    still reachable: 13,726,003 bytes in 3,597 blocks
==14128==         suppressed: 32 bytes in 1 blocks
==14128== Reachable blocks (those to which a pointer was found) are not shown.
==14128== To see them, rerun with: --leak-check=full --show-reachable=yes
==14128== 
==14128== For counts of detected and suppressed errors, rerun with: -v
==14128== Use --track-origins=yes to see where uninitialised values come from
==14128== ERROR SUMMARY: 559 errors from 247 contexts (suppressed: 5719 from 249)

==============================
21. ad.py
Memory leak: lost 40 bytes
==============================

==14452==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==14452==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14452==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==14452==    by 0x51E203: ??? (in /usr/bin/python2.7)
==14452==    by 0x4E6910: ??? (in /usr/bin/python2.7)
==14452==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14452==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==14452==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14452== 
{
   <insert_a_suppression_name_here>
   Memcheck:Value8
   obj:/usr/bin/python2.7
   fun:PyString_Format
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
}
ok
test_MXevalMX (__main__.ADtests) ... ok
test_MXevalSX (__main__.ADtests) ... skipped 'known bug (run with --known_bugs to include it)'
test_MXevalSX_reduced (__main__.ADtests) ... ok
test_SXevalSX (__main__.ADtests) ... ok
test_adj (__main__.ADtests) ... ok
test_adjMX (__main__.ADtests) ... ok
test_bugglibc (__main__.ADtests) ... ok
test_bugshape (__main__.ADtests) ... ok
test_fwd (__main__.ADtests) ... ok
test_fwdMX (__main__.ADtests) ... ok
test_hessian (__main__.ADtests) ... ok
test_jacobianSX (__main__.ADtests) ... ok
test_jacsparsity (__main__.ADtests) ... ok
test_jacsparsityMX (__main__.ADtests) ... ok

----------------------------------------------------------------------
Ran 17 tests in 680.152s

OK (skipped=1)
==14452== 
==14452== HEAP SUMMARY:
==14452==     in use at exit: 14,985,292 bytes in 4,465 blocks
==14452==   total heap usage: 13,487,646 allocs, 13,483,181 frees, 1,468,070,086 bytes allocated
==14452== 
==14452== 40 bytes in 1 blocks are definitely lost in loss record 60 of 1,117
==14452==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==14452==    by 0xE5578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==14452==    by 0xE55D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==14452==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==14452==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==14452==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==14452==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==14452==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==14452==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==14452==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14452==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==14452==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==14452== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==14452== LEAK SUMMARY:
==14452==    definitely lost: 40 bytes in 1 blocks
==14452==    indirectly lost: 0 bytes in 0 blocks
==14452==      possibly lost: 1,237,688 bytes in 841 blocks
==14452==    still reachable: 13,747,532 bytes in 3,622 blocks
==14452==         suppressed: 32 bytes in 1 blocks
==14452== Reachable blocks (those to which a pointer was found) are not shown.
==14452== To see them, rerun with: --leak-check=full --show-reachable=yes
==14452== 
==14452== For counts of detected and suppressed errors, rerun with: -v
==14452== Use --track-origins=yes to see where uninitialised values come from
==14452== ERROR SUMMARY: 11296 errors from 311 contexts (suppressed: 147322 from 363)

==============================
22. socpsolver.py
Memory leak: lost 40 bytes
==============================

   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
   fun:PyImport_ExecCodeModuleEx
   obj:/usr/bin/python2.7
}
==21660== Use of uninitialised value of size 8
==21660==    at 0x56017E: ??? (in /usr/bin/python2.7)
==21660==    by 0x4708C5: PyString_Format (in /usr/bin/python2.7)
==21660==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==21660==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==21660==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==21660==    by 0x51E203: ??? (in /usr/bin/python2.7)
==21660==    by 0x50C95F: PyInstance_New (in /usr/bin/python2.7)
==21660==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==21660==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==21660==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==21660==    by 0x5B6B59: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==21660==    by 0x5B508E: ??? (in /usr/bin/python2.7)
==21660== 
{
   <insert_a_suppression_name_here>
   Memcheck:Value8
   obj:/usr/bin/python2.7
   fun:PyString_Format
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyInstance_New
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
   fun:PyImport_ExecCodeModuleEx
   obj:/usr/bin/python2.7
}
test_all (__main__.SOCPSolverTests) ... ok
test_multi (__main__.SOCPSolverTests) ... ok
test_simple (__main__.SOCPSolverTests) ... ok
test_simple2 (__main__.SOCPSolverTests) ... ok
testboundsviol (__main__.SOCPSolverTests) ... ok

----------------------------------------------------------------------
Ran 5 tests in 3.238s

OK
==21660== 
==21660== HEAP SUMMARY:
==21660==     in use at exit: 14,894,973 bytes in 4,306 blocks
==21660==   total heap usage: 65,300 allocs, 60,994 frees, 61,977,563 bytes allocated
==21660== 
==21660== 40 bytes in 1 blocks are definitely lost in loss record 61 of 1,085
==21660==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==21660==    by 0xE1578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==21660==    by 0xE15D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==21660==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==21660==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==21660==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==21660==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==21660==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==21660==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==21660==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==21660==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==21660==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==21660== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==21660== LEAK SUMMARY:
==21660==    definitely lost: 40 bytes in 1 blocks
==21660==    indirectly lost: 0 bytes in 0 blocks
==21660==      possibly lost: 1,169,872 bytes in 707 blocks
==21660==    still reachable: 13,725,029 bytes in 3,597 blocks
==21660==         suppressed: 32 bytes in 1 blocks
==21660== Reachable blocks (those to which a pointer was found) are not shown.
==21660== To see them, rerun with: --leak-check=full --show-reachable=yes
==21660== 
==21660== For counts of detected and suppressed errors, rerun with: -v
==21660== Use --track-origins=yes to see where uninitialised values come from
==21660== ERROR SUMMARY: 570 errors from 259 contexts (suppressed: 6200 from 266)

==============================
23. sx.py
Memory leak: lost 40 bytes
==============================

   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   obj:/usr/lib/pyshared/python2.7/numpy/core/multiarray.so
   obj:/usr/bin/python2.7
}
==21812== Use of uninitialised value of size 8
==21812==    at 0x56017E: ??? (in /usr/bin/python2.7)
==21812==    by 0x55BEF7: ??? (in /usr/bin/python2.7)
==21812==    by 0x52CD78: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==21812==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==21812==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==21812==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==21812==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==21812==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==21812==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==21812==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==21812==    by 0xE518063: ??? (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==21812==    by 0x476715: ??? (in /usr/bin/python2.7)
==21812== 
{
   <insert_a_suppression_name_here>
   Memcheck:Value8
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   obj:/usr/lib/pyshared/python2.7/numpy/core/multiarray.so
   obj:/usr/bin/python2.7
}
ok
test_substitute (__main__.SXtests) ... ok
test_symbolcheck (__main__.SXtests) ... ok
test_taylor (__main__.SXtests) ... ok
test_truth (__main__.SXtests) ... ok

----------------------------------------------------------------------
Ran 56 tests in 31.461s

OK (skipped=1)
==21812== 
==21812== HEAP SUMMARY:
==21812==     in use at exit: 19,329,049 bytes in 5,123 blocks
==21812==   total heap usage: 773,417 allocs, 768,294 frees, 178,990,777 bytes allocated
==21812== 
==21812== 40 bytes in 1 blocks are definitely lost in loss record 62 of 1,225
==21812==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==21812==    by 0xE5578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==21812==    by 0xE55D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==21812==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==21812==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==21812==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==21812==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==21812==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==21812==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==21812==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==21812==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==21812==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==21812== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==21812== LEAK SUMMARY:
==21812==    definitely lost: 40 bytes in 1 blocks
==21812==    indirectly lost: 0 bytes in 0 blocks
==21812==      possibly lost: 1,424,392 bytes in 1,235 blocks
==21812==    still reachable: 17,904,585 bytes in 3,886 blocks
==21812==         suppressed: 32 bytes in 1 blocks
==21812== Reachable blocks (those to which a pointer was found) are not shown.
==21812== To see them, rerun with: --leak-check=full --show-reachable=yes
==21812== 
==21812== For counts of detected and suppressed errors, rerun with: -v
==21812== Use --track-origins=yes to see where uninitialised values come from
==21812== ERROR SUMMARY: 1124 errors from 387 contexts (suppressed: 8679 from 343)

==============================
24. mx_jacobian_sparsity.py
Memory leak: lost 40 bytes
==============================

   fun:PyEval_EvalFrameEx
}
==22241== Invalid read of size 4
==22241==    at 0x560160: ??? (in /usr/bin/python2.7)
==22241==    by 0x520226: PyString_FromFormatV (in /usr/bin/python2.7)
==22241==    by 0x523478: PyString_FromFormat (in /usr/bin/python2.7)
==22241==    by 0xE605F01: ??? (in /usr/lib/pyshared/python2.7/numpy/core/umath.so)
==22241==    by 0x50E4EB: ??? (in /usr/bin/python2.7)
==22241==    by 0x4FE03C: PyObject_GetAttr (in /usr/bin/python2.7)
==22241==    by 0x552BAF: ??? (in /usr/bin/python2.7)
==22241==    by 0x529E44: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==22241==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==22241==    by 0x51E203: ??? (in /usr/bin/python2.7)
==22241==    by 0x50C95F: PyInstance_New (in /usr/bin/python2.7)
==22241==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==22241==  Address 0xfd9c020 is 1,008 bytes inside a block of size 1,429 free'd
==22241==    at 0x4C2C47E: realloc (vg_replace_malloc.c:662)
==22241==    by 0x520226: PyString_FromFormatV (in /usr/bin/python2.7)
==22241==    by 0x523478: PyString_FromFormat (in /usr/bin/python2.7)
==22241==    by 0xE605F01: ??? (in /usr/lib/pyshared/python2.7/numpy/core/umath.so)
==22241==    by 0x50E4EB: ??? (in /usr/bin/python2.7)
==22241==    by 0x4FE03C: PyObject_GetAttr (in /usr/bin/python2.7)
==22241==    by 0x552BAF: ??? (in /usr/bin/python2.7)
==22241==    by 0x529E44: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==22241==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==22241==    by 0x51E203: ??? (in /usr/bin/python2.7)
==22241==    by 0x50C95F: PyInstance_New (in /usr/bin/python2.7)
==22241==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==22241== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   obj:/usr/bin/python2.7
   fun:PyString_FromFormatV
   fun:PyString_FromFormat
   obj:/usr/lib/pyshared/python2.7/numpy/core/umath.so
   obj:/usr/bin/python2.7
   fun:PyObject_GetAttr
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyInstance_New
   fun:PyEval_EvalFrameEx
}
==22241== 
==22241== HEAP SUMMARY:
==22241==     in use at exit: 14,067,867 bytes in 3,990 blocks
==22241==   total heap usage: 35,361 allocs, 31,371 frees, 56,110,146 bytes allocated
==22241== 
==22241== 40 bytes in 1 blocks are definitely lost in loss record 56 of 974
==22241==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==22241==    by 0xE1578EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==22241==    by 0xE15D743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==22241==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==22241==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==22241==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==22241==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==22241==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==22241==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==22241==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==22241==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==22241==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==22241== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   fun:malloc
   fun:initialize_builtin_datetime_metadata
   fun:initmultiarray
   fun:_PyImport_LoadDynamicModule
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyImport_ImportModuleLevel
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
}
==22241== LEAK SUMMARY:
==22241==    definitely lost: 40 bytes in 1 blocks
==22241==    indirectly lost: 0 bytes in 0 blocks
==22241==      possibly lost: 1,104,136 bytes in 570 blocks
==22241==    still reachable: 12,963,659 bytes in 3,418 blocks
==22241==         suppressed: 32 bytes in 1 blocks
==22241== Reachable blocks (those to which a pointer was found) are not shown.
==22241== To see them, rerun with: --leak-check=full --show-reachable=yes
==22241== 
==22241== For counts of detected and suppressed errors, rerun with: -v
==22241== Use --track-origins=yes to see where uninitialised values come from
==22241== ERROR SUMMARY: 472 errors from 171 contexts (suppressed: 5485 from 239)

==============================
Ran 24 tests, 24 fails.
make: *** [unittests_py] Error 1

```
