The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [ce88940941a563227c762c2c2870cb464bdf3559](https://github.com/casadi/casadi/commit/ce88940941a563227c762c2c2870cb464bdf3559), changelist ffc239b, d1ba1c2, 3aeb551, b1a0788, e29c711, ce88940. 

Note: numpy/scipy was upgraded on moinette -- checking if i can resolve these..
Seems to be known bug: https://github.com/juliantaylor/numpy/commit/d2a4cc79105defc8a5e32aa90da0adca89d21290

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

   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
}
==14031== Use of uninitialised value of size 8
==14031==    at 0x56017E: ??? (in /usr/bin/python2.7)
==14031==    by 0x4708C5: PyString_Format (in /usr/bin/python2.7)
==14031==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14031==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==14031==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14031==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14031==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==14031==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14031==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==14031==    by 0x51E203: ??? (in /usr/bin/python2.7)
==14031==    by 0x4E6910: ??? (in /usr/bin/python2.7)
==14031==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14031== 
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
test_symm (__main__.Toolstests) ... ok
test_typemaps (__main__.Toolstests) ... ok
test_variables (__main__.Toolstests) ... ok

----------------------------------------------------------------------
Ran 15 tests in 23.077s

OK
==14031== 
==14031== HEAP SUMMARY:
==14031==     in use at exit: 16,682,107 bytes in 5,361 blocks
==14031==   total heap usage: 413,996 allocs, 408,635 frees, 87,730,268 bytes allocated
==14031== 
==14031== 40 bytes in 1 blocks are definitely lost in loss record 172 of 1,450
==14031==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==14031==    by 0xE5568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==14031==    by 0xE55C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==14031==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==14031==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==14031==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==14031==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==14031==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==14031==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==14031==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14031==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==14031==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==14031== 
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
==14031== LEAK SUMMARY:
==14031==    definitely lost: 40 bytes in 1 blocks
==14031==    indirectly lost: 0 bytes in 0 blocks
==14031==      possibly lost: 1,386,265 bytes in 1,085 blocks
==14031==    still reachable: 15,295,770 bytes in 4,274 blocks
==14031==         suppressed: 32 bytes in 1 blocks
==14031== Reachable blocks (those to which a pointer was found) are not shown.
==14031== To see them, rerun with: --leak-check=full --show-reachable=yes
==14031== 
==14031== For counts of detected and suppressed errors, rerun with: -v
==14031== Use --track-origins=yes to see where uninitialised values come from
==14031== ERROR SUMMARY: 948 errors from 451 contexts (suppressed: 9833 from 357)

==============================
02. qcqpsolver.py
Memory leak: lost 40 bytes
==============================

   fun:PyInstance_New
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
   fun:PyImport_ExecCodeModuleEx
   obj:/usr/bin/python2.7
}
==14324== Use of uninitialised value of size 8
==14324==    at 0x56017E: ??? (in /usr/bin/python2.7)
==14324==    by 0x4708C5: PyString_Format (in /usr/bin/python2.7)
==14324==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14324==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14324==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==14324==    by 0x51E203: ??? (in /usr/bin/python2.7)
==14324==    by 0x50C95F: PyInstance_New (in /usr/bin/python2.7)
==14324==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14324==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==14324==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==14324==    by 0x5B6B59: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==14324==    by 0x5B508E: ??? (in /usr/bin/python2.7)
==14324== 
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
test_bounds (__main__.QCQPSolverTests) ... ok
test_qp (__main__.QCQPSolverTests) ... ok
testboundsviol (__main__.QCQPSolverTests) ... ok

----------------------------------------------------------------------
Ran 3 tests in 3.320s

OK
==14324== 
==14324== HEAP SUMMARY:
==14324==     in use at exit: 14,898,499 bytes in 4,312 blocks
==14324==   total heap usage: 62,145 allocs, 57,833 frees, 57,450,032 bytes allocated
==14324== 
==14324== 40 bytes in 1 blocks are definitely lost in loss record 61 of 1,092
==14324==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==14324==    by 0xE1568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==14324==    by 0xE15C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==14324==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==14324==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==14324==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==14324==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==14324==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==14324==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==14324==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14324==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==14324==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==14324== 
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
==14324== LEAK SUMMARY:
==14324==    definitely lost: 40 bytes in 1 blocks
==14324==    indirectly lost: 0 bytes in 0 blocks
==14324==      possibly lost: 1,171,200 bytes in 708 blocks
==14324==    still reachable: 13,727,227 bytes in 3,602 blocks
==14324==         suppressed: 32 bytes in 1 blocks
==14324== Reachable blocks (those to which a pointer was found) are not shown.
==14324== To see them, rerun with: --leak-check=full --show-reachable=yes
==14324== 
==14324== For counts of detected and suppressed errors, rerun with: -v
==14324== Use --track-origins=yes to see where uninitialised values come from
==14324== ERROR SUMMARY: 556 errors from 245 contexts (suppressed: 5957 from 251)

==============================
03. linearsolver.py
Memory leak: lost 40 bytes
==============================

   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
}
ok
test_simple_fx_direct (__main__.LinearSolverTests) ... ok
test_simple_fx_indirect (__main__.LinearSolverTests) ... ok
test_simple_solve_node (__main__.LinearSolverTests) ... ==14445== Use of uninitialised value of size 8
==14445==    at 0x520DBD: _PyString_Resize (in /usr/bin/python2.7)
==14445==    by 0x4715C7: PyString_Format (in /usr/bin/python2.7)
==14445==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14445==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==14445==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14445==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==14445==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14445==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14445==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==14445==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14445==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==14445==    by 0x51E203: ??? (in /usr/bin/python2.7)
==14445== 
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
Ran 9 tests in 81.669s

OK
==14445== 
==14445== HEAP SUMMARY:
==14445==     in use at exit: 18,102,204 bytes in 4,562 blocks
==14445==   total heap usage: 1,705,526 allocs, 1,700,964 frees, 161,078,599 bytes allocated
==14445== 
==14445== 40 bytes in 1 blocks are definitely lost in loss record 168 of 1,233
==14445==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==14445==    by 0xE1568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==14445==    by 0xE15C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==14445==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==14445==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==14445==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==14445==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==14445==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==14445==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==14445==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==14445==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==14445==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==14445== 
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
==14445== LEAK SUMMARY:
==14445==    definitely lost: 40 bytes in 1 blocks
==14445==    indirectly lost: 0 bytes in 0 blocks
==14445==      possibly lost: 1,206,400 bytes in 782 blocks
==14445==    still reachable: 16,895,732 bytes in 3,778 blocks
==14445==         suppressed: 32 bytes in 1 blocks
==14445== Reachable blocks (those to which a pointer was found) are not shown.
==14445== To see them, rerun with: --leak-check=full --show-reachable=yes
==14445== 
==14445== For counts of detected and suppressed errors, rerun with: -v
==14445== Use --track-origins=yes to see where uninitialised values come from
==14445== ERROR SUMMARY: 683 errors from 284 contexts (suppressed: 45092 from 294)

==============================
04. misc.py
Memory leak: lost 40 bytes
==============================

   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
}
==15239== Use of uninitialised value of size 8
==15239==    at 0x56017E: ??? (in /usr/bin/python2.7)
==15239==    by 0x55BEF7: ??? (in /usr/bin/python2.7)
==15239==    by 0x52C95F: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==15239==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==15239==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==15239==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==15239==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==15239==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==15239==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==15239==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==15239==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==15239==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==15239== 
{
   <insert_a_suppression_name_here>
   Memcheck:Value8
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
}
ok
test_regression418 (__main__.Misctests) ... ok
test_regression448 (__main__.Misctests) ... ok
test_sanity (__main__.Misctests) ... ok
test_setoptionerrors (__main__.Misctests) ... ok

----------------------------------------------------------------------
Ran 21 tests in 3.213s

OK
==15239== 
==15239== HEAP SUMMARY:
==15239==     in use at exit: 16,030,409 bytes in 5,214 blocks
==15239==   total heap usage: 100,805 allocs, 95,591 frees, 66,287,203 bytes allocated
==15239== 
==15239== 40 bytes in 1 blocks are definitely lost in loss record 173 of 1,372
==15239==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==15239==    by 0xE1568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==15239==    by 0xE15C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==15239==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==15239==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==15239==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==15239==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==15239==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==15239==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==15239==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==15239==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==15239==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==15239== 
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
==15239== LEAK SUMMARY:
==15239==    definitely lost: 40 bytes in 1 blocks
==15239==    indirectly lost: 0 bytes in 0 blocks
==15239==      possibly lost: 1,348,007 bytes in 1,242 blocks
==15239==    still reachable: 14,682,330 bytes in 3,970 blocks
==15239==         suppressed: 32 bytes in 1 blocks
==15239== Reachable blocks (those to which a pointer was found) are not shown.
==15239== To see them, rerun with: --leak-check=full --show-reachable=yes
==15239== 
==15239== For counts of detected and suppressed errors, rerun with: -v
==15239== Use --track-origins=yes to see where uninitialised values come from
==15239== ERROR SUMMARY: 676 errors from 353 contexts (suppressed: 6647 from 305)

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
Ran 13 tests in 35.573s

OK
==15535== 
==15535== HEAP SUMMARY:
==15535==     in use at exit: 14,925,815 bytes in 4,363 blocks
==15535==   total heap usage: 811,351 allocs, 806,988 frees, 131,322,041 bytes allocated
==15535== 
==15535== 40 bytes in 1 blocks are definitely lost in loss record 63 of 1,098
==15535==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==15535==    by 0xE1568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==15535==    by 0xE15C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==15535==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==15535==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==15535==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==15535==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==15535==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==15535==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==15535==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==15535==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==15535==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==15535== 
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
==15535== LEAK SUMMARY:
==15535==    definitely lost: 40 bytes in 1 blocks
==15535==    indirectly lost: 0 bytes in 0 blocks
==15535==      possibly lost: 1,187,888 bytes in 748 blocks
==15535==    still reachable: 13,737,855 bytes in 3,613 blocks
==15535==         suppressed: 32 bytes in 1 blocks
==15535== Reachable blocks (those to which a pointer was found) are not shown.
==15535== To see them, rerun with: --leak-check=full --show-reachable=yes
==15535== 
==15535== For counts of detected and suppressed errors, rerun with: -v
==15535== Use --track-origins=yes to see where uninitialised values come from
==15535== ERROR SUMMARY: 647 errors from 266 contexts (suppressed: 8010 from 286)

==============================
06. typemaps.py
Memory leak: lost 40 bytes
==============================

test_issue_ (__main__.typemaptests) ... ok
test_operators (__main__.typemaptests) ... ok
test_set (__main__.typemaptests) ... ok
test_setAll_365 (__main__.typemaptests) ... ok
test_setget (__main__.typemaptests) ... ok
test_setgetslice (__main__.typemaptests) ... ==16099== Use of uninitialised value of size 8
==16099==    at 0x520DBD: _PyString_Resize (in /usr/bin/python2.7)
==16099==    by 0x4715C7: PyString_Format (in /usr/bin/python2.7)
==16099==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16099==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==16099==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16099==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16099==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==16099==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16099==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==16099==    by 0x51E203: ??? (in /usr/bin/python2.7)
==16099==    by 0x4E6910: ??? (in /usr/bin/python2.7)
==16099==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16099== 
{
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
test_setgetslicetransp (__main__.typemaptests) ... ok
test_sharedarray (__main__.typemaptests) ... ok
test_ufuncsum (__main__.typemaptests) ... ok
test_vertcatprecedence (__main__.typemaptests) ... ok

----------------------------------------------------------------------
Ran 37 tests in 38.757s

OK
==16099== 
==16099== HEAP SUMMARY:
==16099==     in use at exit: 16,135,242 bytes in 5,035 blocks
==16099==   total heap usage: 977,589 allocs, 972,554 frees, 145,879,546 bytes allocated
==16099== 
==16099== 40 bytes in 1 blocks are definitely lost in loss record 61 of 1,228
==16099==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==16099==    by 0xE5568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==16099==    by 0xE55C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==16099==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==16099==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==16099==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==16099==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==16099==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==16099==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==16099==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16099==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==16099==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==16099== 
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
==16099== LEAK SUMMARY:
==16099==    definitely lost: 40 bytes in 1 blocks
==16099==    indirectly lost: 0 bytes in 0 blocks
==16099==      possibly lost: 1,375,403 bytes in 1,168 blocks
==16099==    still reachable: 14,759,767 bytes in 3,865 blocks
==16099==         suppressed: 32 bytes in 1 blocks
==16099== Reachable blocks (those to which a pointer was found) are not shown.
==16099== To see them, rerun with: --leak-check=full --show-reachable=yes
==16099== 
==16099== For counts of detected and suppressed errors, rerun with: -v
==16099== Use --track-origins=yes to see where uninitialised values come from
==16099== ERROR SUMMARY: 791 errors from 381 contexts (suppressed: 9482 from 325)

==============================
07. sparsity.py
Memory leak: lost 40 bytes
==============================

==16506==    by 0x5B6B59: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==16506==    by 0x5B508E: ??? (in /usr/bin/python2.7)
==16506== 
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
Ran 21 tests in 12.412s

OK
==16506== 
==16506== HEAP SUMMARY:
==16506==     in use at exit: 14,991,851 bytes in 4,606 blocks
==16506==   total heap usage: 386,718 allocs, 382,112 frees, 77,172,885 bytes allocated
==16506== 
==16506== 40 bytes in 1 blocks are definitely lost in loss record 167 of 1,237
==16506==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==16506==    by 0xE1568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==16506==    by 0xE15C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==16506==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==16506==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==16506==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==16506==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==16506==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==16506==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==16506==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16506==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==16506==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==16506== 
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
==16506== LEAK SUMMARY:
==16506==    definitely lost: 40 bytes in 1 blocks
==16506==    indirectly lost: 0 bytes in 0 blocks
==16506==      possibly lost: 1,224,568 bytes in 825 blocks
==16506==    still reachable: 13,767,211 bytes in 3,779 blocks
==16506==         suppressed: 32 bytes in 1 blocks
==16506== Reachable blocks (those to which a pointer was found) are not shown.
==16506== To see them, rerun with: --leak-check=full --show-reachable=yes
==16506== 
==16506== For counts of detected and suppressed errors, rerun with: -v
==16506== Use --track-origins=yes to see where uninitialised values come from
==16506== ERROR SUMMARY: 666 errors from 288 contexts (suppressed: 6261 from 277)

==============================
08. symbolic.py
Memory leak: lost 40 bytes
==============================

   obj:/usr/bin/python2.7
   fun:PyObject_GetAttr
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyInstance_New
   fun:PyEval_EvalFrameEx
}
==16705== Use of uninitialised value of size 8
==16705==    at 0x56017E: ??? (in /usr/bin/python2.7)
==16705==    by 0x520226: PyString_FromFormatV (in /usr/bin/python2.7)
==16705==    by 0x523478: PyString_FromFormat (in /usr/bin/python2.7)
==16705==    by 0xE604F01: ??? (in /usr/lib/pyshared/python2.7/numpy/core/umath.so)
==16705==    by 0x50E4EB: ??? (in /usr/bin/python2.7)
==16705==    by 0x4FE03C: PyObject_GetAttr (in /usr/bin/python2.7)
==16705==    by 0x552BAF: ??? (in /usr/bin/python2.7)
==16705==    by 0x529E44: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16705==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==16705==    by 0x51E203: ??? (in /usr/bin/python2.7)
==16705==    by 0x50C95F: PyInstance_New (in /usr/bin/python2.7)
==16705==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16705== 
{
   <insert_a_suppression_name_here>
   Memcheck:Value8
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
Ran 1 test in 0.020s

OK (skipped=1)
==16705== 
==16705== HEAP SUMMARY:
==16705==     in use at exit: 14,861,222 bytes in 4,235 blocks
==16705==   total heap usage: 35,695 allocs, 31,460 frees, 57,651,978 bytes allocated
==16705== 
==16705== 40 bytes in 1 blocks are definitely lost in loss record 60 of 1,054
==16705==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==16705==    by 0xE1568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==16705==    by 0xE15C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==16705==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==16705==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==16705==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==16705==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==16705==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==16705==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==16705==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16705==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==16705==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==16705== 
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
==16705== LEAK SUMMARY:
==16705==    definitely lost: 40 bytes in 1 blocks
==16705==    indirectly lost: 0 bytes in 0 blocks
==16705==      possibly lost: 1,141,191 bytes in 644 blocks
==16705==    still reachable: 13,719,959 bytes in 3,589 blocks
==16705==         suppressed: 32 bytes in 1 blocks
==16705== Reachable blocks (those to which a pointer was found) are not shown.
==16705== To see them, rerun with: --leak-check=full --show-reachable=yes
==16705== 
==16705== For counts of detected and suppressed errors, rerun with: -v
==16705== Use --track-origins=yes to see where uninitialised values come from
==16705== ERROR SUMMARY: 476 errors from 216 contexts (suppressed: 5699 from 257)

==============================
09. sdp.py
Memory leak: lost 40 bytes
==============================

==16782==    by 0x529E44: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16782==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16782==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16782==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16782==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16782== 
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
Ran 18 tests in 10.988s

OK
==16782== 
==16782== HEAP SUMMARY:
==16782==     in use at exit: 16,586,054 bytes in 5,211 blocks
==16782==   total heap usage: 174,499 allocs, 169,288 frees, 74,084,681 bytes allocated
==16782== 
==16782== 40 bytes in 1 blocks are definitely lost in loss record 172 of 1,363
==16782==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==16782==    by 0xE1568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==16782==    by 0xE15C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==16782==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==16782==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==16782==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==16782==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==16782==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==16782==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==16782==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16782==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==16782==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==16782== 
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
==16782== LEAK SUMMARY:
==16782==    definitely lost: 40 bytes in 1 blocks
==16782==    indirectly lost: 0 bytes in 0 blocks
==16782==      possibly lost: 1,298,113 bytes in 928 blocks
==16782==    still reachable: 15,287,869 bytes in 4,281 blocks
==16782==         suppressed: 32 bytes in 1 blocks
==16782== Reachable blocks (those to which a pointer was found) are not shown.
==16782== To see them, rerun with: --leak-check=full --show-reachable=yes
==16782== 
==16782== For counts of detected and suppressed errors, rerun with: -v
==16782== Use --track-origins=yes to see where uninitialised values come from
==16782== ERROR SUMMARY: 851 errors from 337 contexts (suppressed: 7872 from 313)

==============================
10. implicitfunction.py
Memory leak: lost 40 bytes
==============================

   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
}
==16965== Use of uninitialised value of size 8
==16965==    at 0x520DBD: _PyString_Resize (in /usr/bin/python2.7)
==16965==    by 0x471FB1: PyString_Format (in /usr/bin/python2.7)
==16965==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16965==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==16965==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16965==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==16965==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16965==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==16965==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16965==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16965==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==16965==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16965== 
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
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
}
==16965== Invalid read of size 4
==16965==    at 0x560160: ??? (in /usr/bin/python2.7)
==16965==    by 0x55BEF7: ??? (in /usr/bin/python2.7)
==16965==    by 0x52C95F: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16965==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==16965==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16965==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16965==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==16965==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16965==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==16965==    by 0x51E203: ??? (in /usr/bin/python2.7)
==16965==    by 0x4E6910: ??? (in /usr/bin/python2.7)
==16965==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16965==  Address 0x6c44020 is 21 bytes after a block of size 43 free'd
==16965==    at 0x4C2AA8C: operator delete(void*) (vg_replace_malloc.c:480)
==16965==    by 0x7446CC2: CasADi::IpoptInternal::eval_jac_g(int, double const*, bool, int, int, int*, int*, double*) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==16965==    by 0x92E3987: Ipopt::TNLPAdapter::internal_eval_jac_g(bool) (in /usr/local/lib/libipopt.so.1.8.1)
==16965==    by 0x92E61FF: Ipopt::TNLPAdapter::Eval_jac_c(Ipopt::Vector const&, Ipopt::Matrix&) (in /usr/local/lib/libipopt.so.1.8.1)
==16965==    by 0x93800E0: Ipopt::OrigIpoptNLP::jac_c(Ipopt::Vector const&) (in /usr/local/lib/libipopt.so.1.8.1)
==16965==    by 0x93DBB2B: Ipopt::IpoptCalculatedQuantities::curr_jac_c() (in /usr/local/lib/libipopt.so.1.8.1)
==16965==    by 0x93DBE29: Ipopt::IpoptCalculatedQuantities::curr_jac_cT_times_vec(Ipopt::Vector const&) (in /usr/local/lib/libipopt.so.1.8.1)
==16965==    by 0x93DC061: Ipopt::IpoptCalculatedQuantities::curr_jac_cT_times_curr_y_c() (in /usr/local/lib/libipopt.so.1.8.1)
==16965==    by 0x93DE88F: Ipopt::IpoptCalculatedQuantities::curr_grad_lag_x() (in /usr/local/lib/libipopt.so.1.8.1)
==16965==    by 0x93DFC4F: Ipopt::IpoptCalculatedQuantities::curr_dual_infeasibility(Ipopt::ENormType) (in /usr/local/lib/libipopt.so.1.8.1)
==16965==    by 0x9312B42: Ipopt::OptimalityErrorConvergenceCheck::CheckConvergence(bool) (in /usr/local/lib/libipopt.so.1.8.1)
==16965==    by 0x939BC37: Ipopt::IpoptAlgorithm::Optimize(bool) (in /usr/local/lib/libipopt.so.1.8.1)
==16965== 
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
Ran 8 tests in 36.231s

OK
==16965== 
==16965== HEAP SUMMARY:
==16965==     in use at exit: 14,932,146 bytes in 4,381 blocks
==16965==   total heap usage: 1,038,631 allocs, 1,034,250 frees, 131,842,666 bytes allocated
==16965== 
==16965== 40 bytes in 1 blocks are definitely lost in loss record 60 of 1,108
==16965==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==16965==    by 0xE1568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==16965==    by 0xE15C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==16965==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==16965==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==16965==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==16965==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==16965==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==16965==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==16965==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==16965==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==16965==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==16965== 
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
==16965== LEAK SUMMARY:
==16965==    definitely lost: 40 bytes in 1 blocks
==16965==    indirectly lost: 0 bytes in 0 blocks
==16965==      possibly lost: 1,205,696 bytes in 780 blocks
==16965==    still reachable: 13,726,378 bytes in 3,599 blocks
==16965==         suppressed: 32 bytes in 1 blocks
==16965== Reachable blocks (those to which a pointer was found) are not shown.
==16965== To see them, rerun with: --leak-check=full --show-reachable=yes
==16965== 
==16965== For counts of detected and suppressed errors, rerun with: -v
==16965== Use --track-origins=yes to see where uninitialised values come from
==16965== ERROR SUMMARY: 603 errors from 278 contexts (suppressed: 8676 from 290)

==============================
11. integration.py
Memory leak: lost 40 bytes
==============================

==17593==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==17593==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17593== 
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
test_linear_system (__main__.Integrationtests) ... ==17593== Invalid read of size 4
==17593==    at 0x560160: ??? (in /usr/bin/python2.7)
==17593==    by 0x55BEF7: ??? (in /usr/bin/python2.7)
==17593==    by 0x52C95F: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17593==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==17593==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17593==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==17593==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==17593==    by 0x5B6B59: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==17593==    by 0x5B508E: ??? (in /usr/bin/python2.7)
==17593==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==17593==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==17593==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==17593==  Address 0x7456020 is 16 bytes after a block of size 48 alloc'd
==17593==    at 0x4C2BC97: operator new(unsigned long) (vg_replace_malloc.c:298)
==17593==    by 0x7C543DA: std::_Rb_tree_node<std::pair<std::string const, CasADi::opt_type> >* std::_Rb_tree<std::string, std::pair<std::string const, CasADi::opt_type>, std::_Select1st<std::pair<std::string const, CasADi::opt_type> >, std::less<std::string>, std::allocator<std::pair<std::string const, CasADi::opt_type> > >::_M_create_node<std::pair<std::string const, CasADi::opt_type> >(std::pair<std::string const, CasADi::opt_type>&&) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x7C5448C: std::_Rb_tree_iterator<std::pair<std::string const, CasADi::opt_type> > std::_Rb_tree<std::string, std::pair<std::string const, CasADi::opt_type>, std::_Select1st<std::pair<std::string const, CasADi::opt_type> >, std::less<std::string>, std::allocator<std::pair<std::string const, CasADi::opt_type> > >::_M_insert_<std::pair<std::string const, CasADi::opt_type> >(std::_Rb_tree_node_base const*, std::_Rb_tree_node_base const*, std::pair<std::string const, CasADi::opt_type>&&) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x7C54689: std::_Rb_tree_iterator<std::pair<std::string const, CasADi::opt_type> > std::_Rb_tree<std::string, std::pair<std::string const, CasADi::opt_type>, std::_Select1st<std::pair<std::string const, CasADi::opt_type> >, std::less<std::string>, std::allocator<std::pair<std::string const, CasADi::opt_type> > >::_M_insert_unique_<std::pair<std::string const, CasADi::opt_type> >(std::_Rb_tree_const_iterator<std::pair<std::string const, CasADi::opt_type> >, std::pair<std::string const, CasADi::opt_type>&&) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x8713D89: std::map<std::string, CasADi::opt_type, std::less<std::string>, std::allocator<std::pair<std::string const, CasADi::opt_type> > >::operator[](std::string const&) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x871085F: CasADi::OptionsFunctionalityNode::addOption(std::string const&, CasADi::opt_type const&, CasADi::GenericType const&, std::string const&, std::vector<CasADi::GenericType, std::allocator<CasADi::GenericType> > const&, bool, std::vector<int, std::allocator<int> >, std::vector<std::string, std::allocator<std::string> >) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x8711962: CasADi::OptionsFunctionalityNode::addOption(std::string const&, CasADi::opt_type const&, CasADi::GenericType const&, std::string const&, std::string const&, bool) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x7C675C2: CasADi::CVodesInternal::CVodesInternal(CasADi::FX const&, CasADi::FX const&) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x7C5998E: CasADi::CVodesIntegrator::CVodesIntegrator(CasADi::FX const&, CasADi::FX const&) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x7833B2A: _wrap_new_CVodesIntegrator (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x52D068: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17593==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==17593== 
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
==17593== Invalid read of size 4
==17593==    at 0x560160: ??? (in /usr/bin/python2.7)
==17593==    by 0x514484: ??? (in /usr/bin/python2.7)
==17593==    by 0x4A5685: ??? (in /usr/bin/python2.7)
==17593==    by 0x4A6789: ??? (in /usr/bin/python2.7)
==17593==    by 0x52DD0C: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17593==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==17593==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17593==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==17593==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==17593==    by 0x5B6B59: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==17593==    by 0x5B508E: ??? (in /usr/bin/python2.7)
==17593==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==17593==  Address 0x12295020 is not stack'd, malloc'd or (recently) free'd
==17593== 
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
==17593== Invalid read of size 4
==17593==    at 0x560160: ??? (in /usr/bin/python2.7)
==17593==    by 0x560F2C: PyParser_AddToken (in /usr/bin/python2.7)
==17593==    by 0x528FCC: ??? (in /usr/bin/python2.7)
==17593==    by 0x52995B: PyParser_ASTFromString (in /usr/bin/python2.7)
==17593==    by 0x5AA4AF: PyRun_StringFlags (in /usr/bin/python2.7)
==17593==    by 0x52F0AA: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17593==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==17593==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17593==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==17593==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==17593==    by 0x5B6B59: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==17593==    by 0x5B508E: ??? (in /usr/bin/python2.7)
==17593==  Address 0x6987020 is 16 bytes before a block of size 28 free'd
==17593==    at 0x4C2AA8C: operator delete(void*) (vg_replace_malloc.c:480)
==17593==    by 0x7C8718A: CasADi::IdasInternal::rhsQB(double, double const*, double const*, double const*, double const*, double*) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x7C871FE: CasADi::IdasInternal::rhsQB_wrapper(double, _generic_N_Vector*, _generic_N_Vector*, _generic_N_Vector*, _generic_N_Vector*, _generic_N_Vector*, void*) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x7CC6BA6: IDAStep (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x7CCBAA2: IDASolve (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x7CC17AF: IDASolveB (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x7C89CB0: CasADi::IdasInternal::integrateB(double) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x884F8FA: CasADi::IntegratorInternal::evaluate(int, int) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x87C2A12: CasADi::FX::evaluate(int, int) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x784D816: _wrap_FX_evaluate (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x529E44: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17593==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==17593== 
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
==17593== Invalid read of size 4
==17593==    at 0x560160: ??? (in /usr/bin/python2.7)
==17593==    by 0x47FD32: ??? (in /usr/bin/python2.7)
==17593==    by 0x504C60: ??? (in /usr/bin/python2.7)
==17593==    by 0x59EBB2: ??? (in /usr/bin/python2.7)
==17593==    by 0x504DA3: ??? (in /usr/bin/python2.7)
==17593==    by 0x506E94: PyAST_Compile (in /usr/bin/python2.7)
==17593==    by 0x4C643E: ??? (in /usr/bin/python2.7)
==17593==    by 0x5AA4CD: PyRun_StringFlags (in /usr/bin/python2.7)
==17593==    by 0x52F0AA: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17593==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==17593==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17593==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==17593==  Address 0x14f85020 is 0 bytes inside a block of size 28 free'd
==17593==    at 0x4C2AA8C: operator delete(void*) (vg_replace_malloc.c:480)
==17593==    by 0x7C7173E: CasADi::CVodesInternal::rhs(double, double const*, double*) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x7C717B3: CasADi::CVodesInternal::rhs_wrapper(double, _generic_N_Vector*, _generic_N_Vector*, void*) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x7CA812F: cvNlsNewton (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x7CAA1F6: cvStep (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x7CAF0E0: CVode (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x7C690F2: CasADi::CVodesInternal::integrate(double) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x884F8CC: CasADi::IntegratorInternal::evaluate(int, int) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x87D0188: CasADi::FXInternal::evaluateD(CasADi::MXNode*, std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > const&, std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > > const&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > >&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > > const&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > >&, std::vector<int, std::allocator<int> >&, std::vector<double, std::allocator<double> >&) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x88BC2EA: CasADi::CallFX::evaluateD(std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > const&, std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > > const&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > >&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > > const&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > >&, std::vector<int, std::allocator<int> >&, std::vector<double, std::allocator<double> >&) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x8829F69: CasADi::MXFunctionInternal::evaluate(int, int) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x87D0188: CasADi::FXInternal::evaluateD(CasADi::MXNode*, std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > const&, std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > > const&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > >&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > > const&, std::vector<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> >, std::allocator<std::vector<CasADi::Matrix<double>*, std::allocator<CasADi::Matrix<double>*> > > >&, std::vector<int, std::allocator<int> >&, std::vector<double, std::allocator<double> >&) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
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
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
}
==17593== Invalid read of size 4
==17593==    at 0x560160: ??? (in /usr/bin/python2.7)
==17593==    by 0x53D2D0: ??? (in /usr/bin/python2.7)
==17593==    by 0x4AB352: ??? (in /usr/bin/python2.7)
==17593==    by 0x503323: ??? (in /usr/bin/python2.7)
==17593==    by 0x504D43: ??? (in /usr/bin/python2.7)
==17593==    by 0x59EBB2: ??? (in /usr/bin/python2.7)
==17593==    by 0x504DA3: ??? (in /usr/bin/python2.7)
==17593==    by 0x506E94: PyAST_Compile (in /usr/bin/python2.7)
==17593==    by 0x4C643E: ??? (in /usr/bin/python2.7)
==17593==    by 0x5AA4CD: PyRun_StringFlags (in /usr/bin/python2.7)
==17593==    by 0x52F0AA: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17593==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==17593==  Address 0x6b95020 is 16 bytes inside a block of size 537 free'd
==17593==    at 0x4C2AA8C: operator delete(void*) (vg_replace_malloc.c:480)
==17593==    by 0xDBE07DC: std::basic_stringstream<char, std::char_traits<char>, std::allocator<char> >::~basic_stringstream() (in /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.17)
==17593==    by 0x8710C4C: CasADi::OptionsFunctionalityNode::addOption(std::string const&, CasADi::opt_type const&, CasADi::GenericType const&, std::string const&, std::vector<CasADi::GenericType, std::allocator<CasADi::GenericType> > const&, bool, std::vector<int, std::allocator<int> >, std::vector<std::string, std::allocator<std::string> >) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x87D47CA: CasADi::FXInternal::FXInternal() (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x8815DAE: CasADi::XFunctionInternal<CasADi::SXFunction, CasADi::SXFunctionInternal, CasADi::Matrix<CasADi::SX>, CasADi::SXNode>::XFunctionInternal(std::vector<CasADi::Matrix<CasADi::SX>, std::allocator<CasADi::Matrix<CasADi::SX> > > const&, std::vector<CasADi::Matrix<CasADi::SX>, std::allocator<CasADi::Matrix<CasADi::SX> > > const&) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x87F49EA: CasADi::SXFunctionInternal::SXFunctionInternal(std::vector<CasADi::Matrix<CasADi::SX>, std::allocator<CasADi::Matrix<CasADi::SX> > > const&, std::vector<CasADi::Matrix<CasADi::SX>, std::allocator<CasADi::Matrix<CasADi::SX> > > const&) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x87E7DDE: CasADi::SXFunction::SXFunction(std::vector<CasADi::Matrix<CasADi::SX>, std::allocator<CasADi::Matrix<CasADi::SX> > > const&, std::vector<CasADi::Matrix<CasADi::SX>, std::allocator<CasADi::Matrix<CasADi::SX> > > const&) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x88590DA: std::pair<CasADi::FX, CasADi::FX> CasADi::IntegratorInternal::getAugmentedGen<CasADi::Matrix<CasADi::SX>, CasADi::SXFunction>(int, int) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x885488A: CasADi::IntegratorInternal::getAugmented(int, int) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x8851462: CasADi::IntegratorInternal::getDerivative(int, int) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x87DCA39: CasADi::FXInternal::derivative(int, int) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593==    by 0x884E106: CasADi::IntegratorInternal::evaluate(int, int) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==17593== 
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
==17593== Invalid read of size 4
==17593==    at 0x560160: ??? (in /usr/bin/python2.7)
==17593==    by 0x53D2D0: ??? (in /usr/bin/python2.7)
==17593==    by 0x480CBC: ??? (in /usr/bin/python2.7)
==17593==    by 0x47F5FD: ??? (in /usr/bin/python2.7)
==17593==    by 0x504C60: ??? (in /usr/bin/python2.7)
==17593==    by 0x59EBB2: ??? (in /usr/bin/python2.7)
==17593==    by 0x504DA3: ??? (in /usr/bin/python2.7)
==17593==    by 0x506E94: PyAST_Compile (in /usr/bin/python2.7)
==17593==    by 0x4C643E: ??? (in /usr/bin/python2.7)
==17593==    by 0x5AA4CD: PyRun_StringFlags (in /usr/bin/python2.7)
==17593==    by 0x52F0AA: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17593==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==17593==  Address 0x6c25020 is not stack'd, malloc'd or (recently) free'd
==17593== 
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
Ran 29 tests in 924.906s

OK (skipped=3)
==17593== 
==17593== HEAP SUMMARY:
==17593==     in use at exit: 20,812,900 bytes in 6,047 blocks
==17593==   total heap usage: 52,171,793 allocs, 52,165,746 frees, 3,973,233,857 bytes allocated
==17593== 
==17593== 40 bytes in 1 blocks are definitely lost in loss record 179 of 1,651
==17593==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==17593==    by 0xE5568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==17593==    by 0xE55C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==17593==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==17593==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==17593==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==17593==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==17593==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==17593==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==17593==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==17593==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==17593==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==17593== 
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
==17593== LEAK SUMMARY:
==17593==    definitely lost: 40 bytes in 1 blocks
==17593==    indirectly lost: 0 bytes in 0 blocks
==17593==      possibly lost: 1,431,360 bytes in 1,514 blocks
==17593==    still reachable: 19,381,468 bytes in 4,531 blocks
==17593==         suppressed: 32 bytes in 1 blocks
==17593== Reachable blocks (those to which a pointer was found) are not shown.
==17593== To see them, rerun with: --leak-check=full --show-reachable=yes
==17593== 
==17593== For counts of detected and suppressed errors, rerun with: -v
==17593== Use --track-origins=yes to see where uninitialised values come from
==17593== ERROR SUMMARY: 1215 errors from 448 contexts (suppressed: 13879 from 394)

==============================
12. simulator.py
Memory leak: lost 40 bytes
==============================

   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
}
==25662== Use of uninitialised value of size 8
==25662==    at 0x56017E: ??? (in /usr/bin/python2.7)
==25662==    by 0x4708C5: PyString_Format (in /usr/bin/python2.7)
==25662==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25662==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==25662==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25662==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25662==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==25662==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25662==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==25662==    by 0x51E203: ??? (in /usr/bin/python2.7)
==25662==    by 0x4E6910: ??? (in /usr/bin/python2.7)
==25662==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25662== 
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
==25662== Invalid read of size 4
==25662==    at 0x560160: ??? (in /usr/bin/python2.7)
==25662==    by 0x55BEF7: ??? (in /usr/bin/python2.7)
==25662==    by 0x52C95F: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25662==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25662==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==25662==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25662==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==25662==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25662==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==25662==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==25662==    by 0xE117063: ??? (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==25662==    by 0x476715: ??? (in /usr/bin/python2.7)
==25662==  Address 0x63ad020 is 16 bytes inside a block of size 30 free'd
==25662==    at 0x4C2AA8C: operator delete(void*) (vg_replace_malloc.c:480)
==25662==    by 0x78716D5: CasADi::CVodesInternal::rhs(double, double const*, double*) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==25662==    by 0x78717B3: CasADi::CVodesInternal::rhs_wrapper(double, _generic_N_Vector*, _generic_N_Vector*, void*) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==25662==    by 0x78A812F: cvNlsNewton (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==25662==    by 0x78AA1F6: cvStep (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==25662==    by 0x78AF0E0: CVode (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==25662==    by 0x78690F2: CasADi::CVodesInternal::integrate(double) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==25662==    by 0x8469A7E: CasADi::SimulatorInternal::evaluate(int, int) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==25662==    by 0x83C2A12: CasADi::FX::evaluate(int, int) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==25662==    by 0x744D816: _wrap_FX_evaluate (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==25662==    by 0x529E44: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25662==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==25662== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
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
==25662== Invalid read of size 4
==25662==    at 0x560160: ??? (in /usr/bin/python2.7)
==25662==    by 0x55BEF7: ??? (in /usr/bin/python2.7)
==25662==    by 0x52CD78: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25662==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25662==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==25662==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25662==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==25662==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25662==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==25662==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==25662==    by 0xE117063: ??? (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==25662==    by 0x476715: ??? (in /usr/bin/python2.7)
==25662==  Address 0x63af020 is not stack'd, malloc'd or (recently) free'd
==25662== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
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
--
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   fun:PyEval_CallObjectWithKeywords
   obj:/usr/lib/pyshared/python2.7/numpy/core/multiarray.so
   obj:/usr/bin/python2.7
}
==25662== Use of uninitialised value of size 8
==25662==    at 0x56017E: ??? (in /usr/bin/python2.7)
==25662==    by 0x55BEF7: ??? (in /usr/bin/python2.7)
==25662==    by 0x52CD78: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25662==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25662==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==25662==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25662==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==25662==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25662==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==25662==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==25662==    by 0xE117063: ??? (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==25662==    by 0x476715: ??? (in /usr/bin/python2.7)
==25662== 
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
Ran 10 tests in 108.723s

OK
==25662== 
==25662== HEAP SUMMARY:
==25662==     in use at exit: 16,029,226 bytes in 5,196 blocks
==25662==   total heap usage: 2,060,979 allocs, 2,055,783 frees, 155,834,343 bytes allocated
==25662== 
==25662== 40 bytes in 1 blocks are definitely lost in loss record 173 of 1,362
==25662==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==25662==    by 0xE1568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==25662==    by 0xE15C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==25662==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==25662==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==25662==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==25662==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==25662==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==25662==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==25662==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==25662==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==25662==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==25662== 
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
==25662== LEAK SUMMARY:
==25662==    definitely lost: 40 bytes in 1 blocks
==25662==    indirectly lost: 0 bytes in 0 blocks
==25662==      possibly lost: 1,338,039 bytes in 1,217 blocks
==25662==    still reachable: 14,691,115 bytes in 3,977 blocks
==25662==         suppressed: 32 bytes in 1 blocks
==25662== Reachable blocks (those to which a pointer was found) are not shown.
==25662== To see them, rerun with: --leak-check=full --show-reachable=yes
==25662== 
==25662== For counts of detected and suppressed errors, rerun with: -v
==25662== Use --track-origins=yes to see where uninitialised values come from
==25662== ERROR SUMMARY: 1758 errors from 345 contexts (suppressed: 11127 from 290)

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
==26674== Use of uninitialised value of size 8
==26674==    at 0x56017E: ??? (in /usr/bin/python2.7)
==26674==    by 0x4708C5: PyString_Format (in /usr/bin/python2.7)
==26674==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==26674==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==26674==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==26674==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==26674==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==26674==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==26674==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==26674==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==26674==    by 0x51E203: ??? (in /usr/bin/python2.7)
==26674==    by 0x4E6910: ??? (in /usr/bin/python2.7)
==26674== 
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
Ran 3 tests in 27.527s

OK
==26674== 
==26674== HEAP SUMMARY:
==26674==     in use at exit: 15,726,097 bytes in 4,724 blocks
==26674==   total heap usage: 765,291 allocs, 760,567 frees, 121,168,953 bytes allocated
==26674== 
==26674== 40 bytes in 1 blocks are definitely lost in loss record 60 of 1,173
==26674==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==26674==    by 0xE1568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==26674==    by 0xE15C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==26674==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==26674==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==26674==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==26674==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==26674==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==26674==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==26674==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==26674==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==26674==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==26674== 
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
==26674== LEAK SUMMARY:
==26674==    definitely lost: 40 bytes in 1 blocks
==26674==    indirectly lost: 0 bytes in 0 blocks
==26674==      possibly lost: 1,243,547 bytes in 879 blocks
==26674==    still reachable: 14,482,478 bytes in 3,843 blocks
==26674==         suppressed: 32 bytes in 1 blocks
==26674== Reachable blocks (those to which a pointer was found) are not shown.
==26674== To see them, rerun with: --leak-check=full --show-reachable=yes
==26674== 
==26674== For counts of detected and suppressed errors, rerun with: -v
==26674== Use --track-origins=yes to see where uninitialised values come from
==26674== ERROR SUMMARY: 640 errors from 299 contexts (suppressed: 8674 from 293)

==============================
14. matrix.py
Memory leak: lost 40 bytes
==============================

==26984==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==26984==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==26984==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==26984==    by 0x51E203: ??? (in /usr/bin/python2.7)
==26984==    by 0x4E6910: ??? (in /usr/bin/python2.7)
==26984==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==26984== 
{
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
Ran 45 tests in 54.267s

OK
==26984== 
==26984== HEAP SUMMARY:
==26984==     in use at exit: 18,453,903 bytes in 4,748 blocks
==26984==   total heap usage: 1,896,383 allocs, 1,891,635 frees, 126,575,517 bytes allocated
==26984== 
==26984== 40 bytes in 1 blocks are definitely lost in loss record 168 of 1,288
==26984==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==26984==    by 0xE5568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==26984==    by 0xE55C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==26984==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==26984==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==26984==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==26984==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==26984==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==26984==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==26984==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==26984==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==26984==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==26984== 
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
==26984== LEAK SUMMARY:
==26984==    definitely lost: 40 bytes in 1 blocks
==26984==    indirectly lost: 0 bytes in 0 blocks
==26984==      possibly lost: 1,273,520 bytes in 938 blocks
==26984==    still reachable: 17,180,311 bytes in 3,808 blocks
==26984==         suppressed: 32 bytes in 1 blocks
==26984== Reachable blocks (those to which a pointer was found) are not shown.
==26984== To see them, rerun with: --leak-check=full --show-reachable=yes
==26984== 
==26984== For counts of detected and suppressed errors, rerun with: -v
==26984== Use --track-origins=yes to see where uninitialised values come from
==26984== ERROR SUMMARY: 885 errors from 354 contexts (suppressed: 18624 from 327)

==============================
15. ocp.py
Memory leak: lost 40 bytes
==============================

   fun:PyImport_ExecCodeModuleEx
   obj:/usr/bin/python2.7
}
==27529== Use of uninitialised value of size 8
==27529==    at 0x56017E: ??? (in /usr/bin/python2.7)
==27529==    by 0x4708C5: PyString_Format (in /usr/bin/python2.7)
==27529==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==27529==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==27529==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==27529==    by 0x51E203: ??? (in /usr/bin/python2.7)
==27529==    by 0x50C95F: PyInstance_New (in /usr/bin/python2.7)
==27529==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==27529==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==27529==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==27529==    by 0x5B6B59: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==27529==    by 0x5B508E: ??? (in /usr/bin/python2.7)
==27529== 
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
Ran 7 tests in 99.734s

OK
==27529== 
==27529== HEAP SUMMARY:
==27529==     in use at exit: 18,068,614 bytes in 4,390 blocks
==27529==   total heap usage: 2,416,424 allocs, 2,412,034 frees, 201,037,697 bytes allocated
==27529== 
==27529== 40 bytes in 1 blocks are definitely lost in loss record 61 of 1,120
==27529==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==27529==    by 0xE1568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==27529==    by 0xE15C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==27529==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==27529==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==27529==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==27529==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==27529==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==27529==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==27529==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==27529==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==27529==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==27529== 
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
==27529== LEAK SUMMARY:
==27529==    definitely lost: 40 bytes in 1 blocks
==27529==    indirectly lost: 0 bytes in 0 blocks
==27529==      possibly lost: 1,204,168 bytes in 780 blocks
==27529==    still reachable: 16,864,374 bytes in 3,608 blocks
==27529==         suppressed: 32 bytes in 1 blocks
==27529== Reachable blocks (those to which a pointer was found) are not shown.
==27529== To see them, rerun with: --leak-check=full --show-reachable=yes
==27529== 
==27529== For counts of detected and suppressed errors, rerun with: -v
==27529== Use --track-origins=yes to see where uninitialised values come from
==27529== ERROR SUMMARY: 626 errors from 272 contexts (suppressed: 5813 from 257)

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
Ran 87 tests in 85.619s

OK (skipped=3)
==28433== 
==28433== HEAP SUMMARY:
==28433==     in use at exit: 16,263,030 bytes in 5,245 blocks
==28433==   total heap usage: 1,769,014 allocs, 1,763,769 frees, 366,319,925 bytes allocated
==28433== 
==28433== 40 bytes in 1 blocks are definitely lost in loss record 61 of 1,220
==28433==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==28433==    by 0xED568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==28433==    by 0xED5C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==28433==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==28433==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==28433==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==28433==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==28433==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==28433==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==28433==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==28433==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==28433==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==28433== 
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
==28433== LEAK SUMMARY:
==28433==    definitely lost: 40 bytes in 1 blocks
==28433==    indirectly lost: 0 bytes in 0 blocks
==28433==      possibly lost: 1,472,139 bytes in 1,341 blocks
==28433==    still reachable: 14,790,819 bytes in 3,902 blocks
==28433==         suppressed: 32 bytes in 1 blocks
==28433== Reachable blocks (those to which a pointer was found) are not shown.
==28433== To see them, rerun with: --leak-check=full --show-reachable=yes
==28433== 
==28433== For counts of detected and suppressed errors, rerun with: -v
==28433== Use --track-origins=yes to see where uninitialised values come from
==28433== ERROR SUMMARY: 2912 errors from 404 contexts (suppressed: 14291 from 274)

==============================
17. nlp.py
Memory leak: lost 40 bytes
==============================

==29261==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==29261==    by 0x5B6B59: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==29261==    by 0x5B508E: ??? (in /usr/bin/python2.7)
==29261== 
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
==29261== Conditional jump or move depends on uninitialised value(s)
==29261==    at 0x560169: ??? (in /usr/bin/python2.7)
==29261==    by 0x4708C5: PyString_Format (in /usr/bin/python2.7)
==29261==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29261==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29261==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==29261==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==29261==    by 0x5B6B59: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==29261==    by 0x5B508E: ??? (in /usr/bin/python2.7)
==29261==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==29261==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==29261==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==29261==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==29261== 
{
   <insert_a_suppression_name_here>
   Memcheck:Cond
   obj:/usr/bin/python2.7
   fun:PyString_Format
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalCode
   fun:PyImport_ExecCodeModuleEx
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
test_QP (__main__.NLPtests) ... ==29261== Conditional jump or move depends on uninitialised value(s)
==29261==    at 0x560169: ??? (in /usr/bin/python2.7)
==29261==    by 0x4708C5: PyString_Format (in /usr/bin/python2.7)
==29261==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29261==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==29261==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29261==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29261==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==29261==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29261==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==29261==    by 0x51E203: ??? (in /usr/bin/python2.7)
==29261==    by 0x4E6910: ??? (in /usr/bin/python2.7)
==29261==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29261== 
{
   <insert_a_suppression_name_here>
   Memcheck:Cond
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
==29261== Use of uninitialised value of size 8
==29261==    at 0x56017E: ??? (in /usr/bin/python2.7)
==29261==    by 0x4708C5: PyString_Format (in /usr/bin/python2.7)
==29261==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29261==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==29261==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29261==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29261==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==29261==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29261==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==29261==    by 0x51E203: ??? (in /usr/bin/python2.7)
==29261==    by 0x4E6910: ??? (in /usr/bin/python2.7)
==29261==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29261== 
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
==29261== Use of uninitialised value of size 8
==29261==    at 0x520DBD: _PyString_Resize (in /usr/bin/python2.7)
==29261==    by 0x4715C7: PyString_Format (in /usr/bin/python2.7)
==29261==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29261==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==29261==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29261==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29261==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==29261==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29261==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==29261==    by 0x51E203: ??? (in /usr/bin/python2.7)
==29261==    by 0x4E6910: ??? (in /usr/bin/python2.7)
==29261==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29261== 
{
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
CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/linuxbot/full/source/nonlinear_programming/sqp_internal.cpp". 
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
Ran 35 tests in 139.653s

OK
==29261== 
==29261== HEAP SUMMARY:
==29261==     in use at exit: 18,122,419 bytes in 4,495 blocks
==29261==   total heap usage: 9,107,824 allocs, 9,103,329 frees, 762,626,905 bytes allocated
==29261== 
==29261== 40 bytes in 1 blocks are definitely lost in loss record 62 of 1,103
==29261==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==29261==    by 0xE5568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==29261==    by 0xE55C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==29261==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==29261==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==29261==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==29261==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==29261==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==29261==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==29261==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==29261==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==29261==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==29261== 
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
==29261== LEAK SUMMARY:
==29261==    definitely lost: 40 bytes in 1 blocks
==29261==    indirectly lost: 0 bytes in 0 blocks
==29261==      possibly lost: 1,231,521 bytes in 851 blocks
==29261==    still reachable: 16,890,826 bytes in 3,642 blocks
==29261==         suppressed: 32 bytes in 1 blocks
==29261== Reachable blocks (those to which a pointer was found) are not shown.
==29261== To see them, rerun with: --leak-check=full --show-reachable=yes
==29261== 
==29261== For counts of detected and suppressed errors, rerun with: -v
==29261== Use --track-origins=yes to see where uninitialised values come from
==29261== ERROR SUMMARY: 952 errors from 289 contexts (suppressed: 8626 from 298)

==============================
18. vectortools.py
Memory leak: lost 40 bytes
==============================

==30615==    by 0x52A42B: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==30615==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==30615==    by 0x51E203: ??? (in /usr/bin/python2.7)
==30615==    by 0x4DB795: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==30615==    by 0x5A49E9: ??? (in /usr/bin/python2.7)
==30615==    by 0x476715: ??? (in /usr/bin/python2.7)
==30615==    by 0x50E284: ??? (in /usr/bin/python2.7)
==30615==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==30615==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==30615==  Address 0xfb6b020 is 2,032 bytes inside a block of size 2,048 free'd
==30615==    at 0x4C2AF5C: free (vg_replace_malloc.c:446)
==30615==    by 0x562864: ??? (in /usr/bin/python2.7)
==30615==    by 0x56311A: ??? (in /usr/bin/python2.7)
==30615==    by 0x52A6C4: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==30615==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==30615==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==30615==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==30615==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==30615==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==30615==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==30615==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==30615==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==30615== 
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
test_complement (__main__.Vectortoolsstests) ... ok

----------------------------------------------------------------------
Ran 1 test in 0.273s

OK
==30615== 
==30615== HEAP SUMMARY:
==30615==     in use at exit: 16,492,423 bytes in 5,027 blocks
==30615==   total heap usage: 40,896 allocs, 35,869 frees, 61,521,139 bytes allocated
==30615== 
==30615== 40 bytes in 1 blocks are definitely lost in loss record 172 of 1,305
==30615==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==30615==    by 0xE1568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==30615==    by 0xE15C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==30615==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==30615==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==30615==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==30615==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==30615==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==30615==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==30615==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==30615==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==30615==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==30615== 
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
==30615== LEAK SUMMARY:
==30615==    definitely lost: 40 bytes in 1 blocks
==30615==    indirectly lost: 0 bytes in 0 blocks
==30615==      possibly lost: 1,228,961 bytes in 780 blocks
==30615==    still reachable: 15,263,390 bytes in 4,245 blocks
==30615==         suppressed: 32 bytes in 1 blocks
==30615== Reachable blocks (those to which a pointer was found) are not shown.
==30615== To see them, rerun with: --leak-check=full --show-reachable=yes
==30615== 
==30615== For counts of detected and suppressed errors, rerun with: -v
==30615== Use --track-origins=yes to see where uninitialised values come from
==30615== ERROR SUMMARY: 535 errors from 264 contexts (suppressed: 6202 from 267)

==============================
19. fx.py
Memory leak: lost 40 bytes
==============================

   obj:/usr/bin/python2.7
   fun:PyInstance_New
   fun:PyEval_EvalFrameEx
}
==30716== Invalid read of size 4
==30716==    at 0x560160: ??? (in /usr/bin/python2.7)
==30716==    by 0x520226: PyString_FromFormatV (in /usr/bin/python2.7)
==30716==    by 0x523478: PyString_FromFormat (in /usr/bin/python2.7)
==30716==    by 0xEA04F01: ??? (in /usr/lib/pyshared/python2.7/numpy/core/umath.so)
==30716==    by 0x50E4EB: ??? (in /usr/bin/python2.7)
==30716==    by 0x4FE03C: PyObject_GetAttr (in /usr/bin/python2.7)
==30716==    by 0x552BAF: ??? (in /usr/bin/python2.7)
==30716==    by 0x529E44: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==30716==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==30716==    by 0x51E203: ??? (in /usr/bin/python2.7)
==30716==    by 0x50C95F: PyInstance_New (in /usr/bin/python2.7)
==30716==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==30716==  Address 0xfe5f020 is 1,040 bytes inside a block of size 1,845 free'd
==30716==    at 0x4C2C47E: realloc (vg_replace_malloc.c:662)
==30716==    by 0x520226: PyString_FromFormatV (in /usr/bin/python2.7)
==30716==    by 0x523478: PyString_FromFormat (in /usr/bin/python2.7)
==30716==    by 0xEA04F01: ??? (in /usr/lib/pyshared/python2.7/numpy/core/umath.so)
==30716==    by 0x50E4EB: ??? (in /usr/bin/python2.7)
==30716==    by 0x4FE03C: PyObject_GetAttr (in /usr/bin/python2.7)
==30716==    by 0x552BAF: ??? (in /usr/bin/python2.7)
==30716==    by 0x529E44: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==30716==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==30716==    by 0x51E203: ??? (in /usr/bin/python2.7)
==30716==    by 0x50C95F: PyInstance_New (in /usr/bin/python2.7)
==30716==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==30716== 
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
Ran 20 tests in 35.910s

OK (skipped=2)
==30716== 
==30716== HEAP SUMMARY:
==30716==     in use at exit: 14,989,760 bytes in 4,483 blocks
==30716==   total heap usage: 735,135 allocs, 730,652 frees, 111,013,128 bytes allocated
==30716== 
==30716== 40 bytes in 1 blocks are definitely lost in loss record 61 of 1,140
==30716==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==30716==    by 0xE5568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==30716==    by 0xE55C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==30716==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==30716==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==30716==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==30716==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==30716==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==30716==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==30716==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==30716==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==30716==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==30716== 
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
==30716== LEAK SUMMARY:
==30716==    definitely lost: 40 bytes in 1 blocks
==30716==    indirectly lost: 0 bytes in 0 blocks
==30716==      possibly lost: 1,243,064 bytes in 851 blocks
==30716==    still reachable: 13,746,624 bytes in 3,630 blocks
==30716==         suppressed: 32 bytes in 1 blocks
==30716== Reachable blocks (those to which a pointer was found) are not shown.
==30716== To see them, rerun with: --leak-check=full --show-reachable=yes
==30716== 
==30716== For counts of detected and suppressed errors, rerun with: -v
==30716== Use --track-origins=yes to see where uninitialised values come from
==30716== ERROR SUMMARY: 780 errors from 310 contexts (suppressed: 6618 from 333)

==============================
20. lpsolver.py
Memory leak: lost 40 bytes
==============================

   obj:/usr/bin/python2.7
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
   fun:PyInstance_New
   fun:PyEval_EvalFrameEx
}
==31080== Use of uninitialised value of size 8
==31080==    at 0x56017E: ??? (in /usr/bin/python2.7)
==31080==    by 0x520226: PyString_FromFormatV (in /usr/bin/python2.7)
==31080==    by 0x523478: PyString_FromFormat (in /usr/bin/python2.7)
==31080==    by 0xE604F01: ??? (in /usr/lib/pyshared/python2.7/numpy/core/umath.so)
==31080==    by 0x50E4EB: ??? (in /usr/bin/python2.7)
==31080==    by 0x4FE03C: PyObject_GetAttr (in /usr/bin/python2.7)
==31080==    by 0x552BAF: ??? (in /usr/bin/python2.7)
==31080==    by 0x529E44: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==31080==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==31080==    by 0x51E203: ??? (in /usr/bin/python2.7)
==31080==    by 0x50C95F: PyInstance_New (in /usr/bin/python2.7)
==31080==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==31080== 
{
   <insert_a_suppression_name_here>
   Memcheck:Value8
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
test_all (__main__.LPSolverTests) ... ok
test_bounds (__main__.LPSolverTests) ... ok
testboundsviol (__main__.LPSolverTests) ... ok

----------------------------------------------------------------------
Ran 3 tests in 3.920s

OK
==31080== 
==31080== HEAP SUMMARY:
==31080==     in use at exit: 14,897,675 bytes in 4,307 blocks
==31080==   total heap usage: 63,692 allocs, 59,385 frees, 58,338,667 bytes allocated
==31080== 
==31080== 40 bytes in 1 blocks are definitely lost in loss record 62 of 1,093
==31080==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==31080==    by 0xE1568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==31080==    by 0xE15C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==31080==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==31080==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==31080==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==31080==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==31080==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==31080==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==31080==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==31080==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==31080==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==31080== 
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
==31080== LEAK SUMMARY:
==31080==    definitely lost: 40 bytes in 1 blocks
==31080==    indirectly lost: 0 bytes in 0 blocks
==31080==      possibly lost: 1,169,616 bytes in 706 blocks
==31080==    still reachable: 13,727,987 bytes in 3,599 blocks
==31080==         suppressed: 32 bytes in 1 blocks
==31080== Reachable blocks (those to which a pointer was found) are not shown.
==31080== To see them, rerun with: --leak-check=full --show-reachable=yes
==31080== 
==31080== For counts of detected and suppressed errors, rerun with: -v
==31080== Use --track-origins=yes to see where uninitialised values come from
==31080== ERROR SUMMARY: 565 errors from 249 contexts (suppressed: 5877 from 255)

==============================
21. ad.py
Memory leak: lost 40 bytes
==============================

==31332==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==31332==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==31332==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==31332==    by 0x51E203: ??? (in /usr/bin/python2.7)
==31332==    by 0x4E6910: ??? (in /usr/bin/python2.7)
==31332==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==31332== 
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
test_JacobianMX (__main__.ADtests) ... ok
test_MX (__main__.ADtests) ... ok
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
Ran 17 tests in 680.531s

OK (skipped=1)
==31332== 
==31332== HEAP SUMMARY:
==31332==     in use at exit: 14,984,300 bytes in 4,464 blocks
==31332==   total heap usage: 13,487,614 allocs, 13,483,150 frees, 1,461,249,079 bytes allocated
==31332== 
==31332== 40 bytes in 1 blocks are definitely lost in loss record 60 of 1,117
==31332==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==31332==    by 0xE5568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==31332==    by 0xE55C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==31332==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==31332==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==31332==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==31332==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==31332==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==31332==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==31332==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==31332==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==31332==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==31332== 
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
==31332== LEAK SUMMARY:
==31332==    definitely lost: 40 bytes in 1 blocks
==31332==    indirectly lost: 0 bytes in 0 blocks
==31332==      possibly lost: 1,236,640 bytes in 839 blocks
==31332==    still reachable: 13,747,588 bytes in 3,623 blocks
==31332==         suppressed: 32 bytes in 1 blocks
==31332== Reachable blocks (those to which a pointer was found) are not shown.
==31332== To see them, rerun with: --leak-check=full --show-reachable=yes
==31332== 
==31332== For counts of detected and suppressed errors, rerun with: -v
==31332== Use --track-origins=yes to see where uninitialised values come from
==31332== ERROR SUMMARY: 11220 errors from 314 contexts (suppressed: 146621 from 379)

==============================
22. socpsolver.py
Memory leak: lost 40 bytes
==============================

==4738==    by 0x529E44: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4738==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==4738==    by 0x51E203: ??? (in /usr/bin/python2.7)
==4738==    by 0x50C95F: PyInstance_New (in /usr/bin/python2.7)
==4738==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4738==  Address 0xf920020 is 3,520 bytes inside a block of size 4,097 free'd
==4738==    at 0x4C2AF5C: free (vg_replace_malloc.c:446)
==4738==    by 0x4A3A27: ??? (in /usr/bin/python2.7)
==4738==    by 0x568A19: ??? (in /usr/bin/python2.7)
==4738==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==4738==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==4738==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==4738==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==4738==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4738==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==4738==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==4738==    by 0x5B6B59: PyImport_ExecCodeModuleEx (in /usr/bin/python2.7)
==4738==    by 0x5B508E: ??? (in /usr/bin/python2.7)
==4738== 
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
test_all (__main__.SOCPSolverTests) ... ok
test_multi (__main__.SOCPSolverTests) ... ok
test_simple (__main__.SOCPSolverTests) ... ok
test_simple2 (__main__.SOCPSolverTests) ... ok
testboundsviol (__main__.SOCPSolverTests) ... ok

----------------------------------------------------------------------
Ran 5 tests in 3.214s

OK
==4738== 
==4738== HEAP SUMMARY:
==4738==     in use at exit: 14,893,981 bytes in 4,305 blocks
==4738==   total heap usage: 65,278 allocs, 60,973 frees, 57,778,016 bytes allocated
==4738== 
==4738== 40 bytes in 1 blocks are definitely lost in loss record 61 of 1,082
==4738==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==4738==    by 0xE1568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==4738==    by 0xE15C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==4738==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==4738==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==4738==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==4738==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==4738==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==4738==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==4738==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4738==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==4738==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==4738== 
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
==4738== LEAK SUMMARY:
==4738==    definitely lost: 40 bytes in 1 blocks
==4738==    indirectly lost: 0 bytes in 0 blocks
==4738==      possibly lost: 1,169,872 bytes in 707 blocks
==4738==    still reachable: 13,724,037 bytes in 3,596 blocks
==4738==         suppressed: 32 bytes in 1 blocks
==4738== Reachable blocks (those to which a pointer was found) are not shown.
==4738== To see them, rerun with: --leak-check=full --show-reachable=yes
==4738== 
==4738== For counts of detected and suppressed errors, rerun with: -v
==4738== Use --track-origins=yes to see where uninitialised values come from
==4738== ERROR SUMMARY: 568 errors from 248 contexts (suppressed: 6162 from 254)

==============================
23. sx.py
Memory leak: lost 40 bytes
==============================

==4867==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4867==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==4867==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==4867==    by 0xE517063: ??? (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==4867==    by 0x476715: ??? (in /usr/bin/python2.7)
==4867==  Address 0x5e62020 is 4,080 bytes inside a block of size 4,097 free'd
==4867==    at 0x4C2AF5C: free (vg_replace_malloc.c:446)
==4867==    by 0x5695CE: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==4867==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==4867==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==4867==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4867==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==4867==    by 0x51E203: ??? (in /usr/bin/python2.7)
==4867==    by 0x4E6910: ??? (in /usr/bin/python2.7)
==4867==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4867==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4867==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4867==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==4867== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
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
==4867== Invalid read of size 4
==4867==    at 0x560160: ??? (in /usr/bin/python2.7)
==4867==    by 0x55BEF7: ??? (in /usr/bin/python2.7)
==4867==    by 0x52CD78: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4867==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4867==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==4867==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4867==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==4867==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4867==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==4867==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==4867==    by 0xE517063: ??? (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==4867==    by 0x476715: ??? (in /usr/bin/python2.7)
==4867==  Address 0xfe12020 is 16 bytes after a block of size 64 free'd
==4867==    at 0x4C2AA8C: operator delete(void*) (vg_replace_malloc.c:480)
==4867==    by 0x7C51FED: std::_Rb_tree<std::string, std::pair<std::string const, std::vector<int, std::allocator<int> > >, std::_Select1st<std::pair<std::string const, std::vector<int, std::allocator<int> > > >, std::less<std::string>, std::allocator<std::pair<std::string const, std::vector<int, std::allocator<int> > > > >::_M_erase(std::_Rb_tree_node<std::pair<std::string const, std::vector<int, std::allocator<int> > > >*) (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==4867==    by 0x870E147: CasADi::OptionsFunctionalityNode::~OptionsFunctionalityNode() (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==4867==    by 0x87F1938: CasADi::SXFunctionInternal::~SXFunctionInternal() (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==4867==    by 0x8704858: CasADi::SharedObject::count_down() (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==4867==    by 0x77BFE1B: _wrap_delete_SXFunction (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==4867==    by 0x4DAE90: PyObject_CallFunctionObjArgs (in /usr/bin/python2.7)
==4867==    by 0x77941AC: SwigPyObject_dealloc (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==4867==    by 0x56241E: ??? (in /usr/bin/python2.7)
==4867==    by 0x5340DA: ??? (in /usr/bin/python2.7)
==4867==    by 0x563172: ??? (in /usr/bin/python2.7)
==4867==    by 0x567C48: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==4867== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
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
==4867== Conditional jump or move depends on uninitialised value(s)
==4867==    at 0x560169: ??? (in /usr/bin/python2.7)
==4867==    by 0x55BEF7: ??? (in /usr/bin/python2.7)
==4867==    by 0x52CD78: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4867==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4867==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==4867==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4867==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==4867==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4867==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==4867==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==4867==    by 0xE517063: ??? (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==4867==    by 0x476715: ??? (in /usr/bin/python2.7)
==4867== 
{
   <insert_a_suppression_name_here>
   Memcheck:Cond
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
==4867== Use of uninitialised value of size 8
==4867==    at 0x56017E: ??? (in /usr/bin/python2.7)
==4867==    by 0x55BEF7: ??? (in /usr/bin/python2.7)
==4867==    by 0x52CD78: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4867==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4867==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==4867==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4867==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==4867==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4867==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==4867==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==4867==    by 0xE517063: ??? (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==4867==    by 0x476715: ??? (in /usr/bin/python2.7)
==4867== 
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
Ran 56 tests in 31.870s

OK (skipped=1)
==4867== 
==4867== HEAP SUMMARY:
==4867==     in use at exit: 19,329,049 bytes in 5,123 blocks
==4867==   total heap usage: 773,390 allocs, 768,267 frees, 173,479,357 bytes allocated
==4867== 
==4867== 40 bytes in 1 blocks are definitely lost in loss record 62 of 1,228
==4867==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==4867==    by 0xE5568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==4867==    by 0xE55C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==4867==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==4867==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==4867==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==4867==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==4867==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==4867==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==4867==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==4867==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==4867==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==4867== 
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
==4867== LEAK SUMMARY:
==4867==    definitely lost: 40 bytes in 1 blocks
==4867==    indirectly lost: 0 bytes in 0 blocks
==4867==      possibly lost: 1,424,704 bytes in 1,236 blocks
==4867==    still reachable: 17,904,273 bytes in 3,885 blocks
==4867==         suppressed: 32 bytes in 1 blocks
==4867== Reachable blocks (those to which a pointer was found) are not shown.
==4867== To see them, rerun with: --leak-check=full --show-reachable=yes
==4867== 
==4867== For counts of detected and suppressed errors, rerun with: -v
==4867== Use --track-origins=yes to see where uninitialised values come from
==4867== ERROR SUMMARY: 1121 errors from 387 contexts (suppressed: 8666 from 332)

==============================
24. mx_jacobian_sparsity.py
Memory leak: lost 40 bytes
==============================

   Memcheck:Value8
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
==5309== Invalid read of size 4
==5309==    at 0x560160: ??? (in /usr/bin/python2.7)
==5309==    by 0x520226: PyString_FromFormatV (in /usr/bin/python2.7)
==5309==    by 0x523478: PyString_FromFormat (in /usr/bin/python2.7)
==5309==    by 0xE604F01: ??? (in /usr/lib/pyshared/python2.7/numpy/core/umath.so)
==5309==    by 0x50E4EB: ??? (in /usr/bin/python2.7)
==5309==    by 0x4FE03C: PyObject_GetAttr (in /usr/bin/python2.7)
==5309==    by 0x552BAF: ??? (in /usr/bin/python2.7)
==5309==    by 0x529E44: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==5309==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==5309==    by 0x51E203: ??? (in /usr/bin/python2.7)
==5309==    by 0x50C95F: PyInstance_New (in /usr/bin/python2.7)
==5309==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==5309==  Address 0xfde5020 is not stack'd, malloc'd or (recently) free'd
==5309== 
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
==5309== 
==5309== HEAP SUMMARY:
==5309==     in use at exit: 14,067,867 bytes in 3,990 blocks
==5309==   total heap usage: 35,356 allocs, 31,366 frees, 56,367,239 bytes allocated
==5309== 
==5309== 40 bytes in 1 blocks are definitely lost in loss record 56 of 972
==5309==    at 0x4C2C26B: malloc (vg_replace_malloc.c:270)
==5309==    by 0xE1568EC: initialize_builtin_datetime_metadata (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==5309==    by 0xE15C743: initmultiarray (in /usr/lib/pyshared/python2.7/numpy/core/multiarray.so)
==5309==    by 0x41D4AA: _PyImport_LoadDynamicModule (in /usr/bin/python2.7)
==5309==    by 0x568A3F: ??? (in /usr/bin/python2.7)
==5309==    by 0x568E2B: ??? (in /usr/bin/python2.7)
==5309==    by 0x569462: PyImport_ImportModuleLevel (in /usr/bin/python2.7)
==5309==    by 0x5003D6: ??? (in /usr/bin/python2.7)
==5309==    by 0x4DB6EA: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==5309==    by 0x52C501: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==5309==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==5309==    by 0x5B6AA1: PyEval_EvalCode (in /usr/bin/python2.7)
==5309== 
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
==5309== LEAK SUMMARY:
==5309==    definitely lost: 40 bytes in 1 blocks
==5309==    indirectly lost: 0 bytes in 0 blocks
==5309==      possibly lost: 1,104,136 bytes in 570 blocks
==5309==    still reachable: 12,963,659 bytes in 3,418 blocks
==5309==         suppressed: 32 bytes in 1 blocks
==5309== Reachable blocks (those to which a pointer was found) are not shown.
==5309== To see them, rerun with: --leak-check=full --show-reachable=yes
==5309== 
==5309== For counts of detected and suppressed errors, rerun with: -v
==5309== Use --track-origins=yes to see where uninitialised values come from
==5309== ERROR SUMMARY: 409 errors from 170 contexts (suppressed: 5527 from 220)

==============================
Ran 24 tests, 24 fails.
make: *** [unittests_py] Error 1

```
