The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [8bedfe4a7e3ad702ccaace647f70627a6997a9cb](https://github.com/casadi/casadi/commit/8bedfe4a7e3ad702ccaace647f70627a6997a9cb), changelist 8bedfe4. 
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
==============================

   fun:PyImport_ExecCodeModuleEx
   obj:/usr/bin/python2.7
}
test_IMatrix_IMatrix_index (__main__.Matrixtests) ... ==1488== Use of uninitialised value of size 8
==1488==    at 0x56017E: ??? (in /usr/bin/python2.7)
==1488==    by 0x4708C5: PyString_Format (in /usr/bin/python2.7)
==1488==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==1488==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==1488==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==1488==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==1488==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==1488==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==1488==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==1488==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==1488==    by 0x51E203: ??? (in /usr/bin/python2.7)
==1488==    by 0x4E6910: ??? (in /usr/bin/python2.7)
==1488== 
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
test_IMatrix_IMatrix_index_assignment (__main__.Matrixtests) ... ok
test_IMatrix_index_slice (__main__.Matrixtests) ... ==1488== Invalid read of size 4
==1488==    at 0x520D9B: _PyString_Resize (in /usr/bin/python2.7)
==1488==    by 0x4715C7: PyString_Format (in /usr/bin/python2.7)
==1488==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==1488==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==1488==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==1488==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==1488==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==1488==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==1488==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==1488==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==1488==    by 0x51E203: ??? (in /usr/bin/python2.7)
==1488==    by 0x4E6910: ??? (in /usr/bin/python2.7)
==1488==  Address 0x10117020 is 96 bytes inside a block of size 146 free'd
==1488==    at 0x4C2AA8C: operator delete(void*) (vg_replace_malloc.c:480)
==1488==    by 0x77E3F95: _wrap_PrintableObject___str__ (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==1488==    by 0x529E44: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==1488==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==1488==    by 0x51E203: ??? (in /usr/bin/python2.7)
==1488==    by 0x4DB795: PyEval_CallObjectWithKeywords (in /usr/bin/python2.7)
==1488==    by 0x5A49E9: ??? (in /usr/bin/python2.7)
==1488==    by 0x476715: ??? (in /usr/bin/python2.7)
==1488==    by 0x50E284: ??? (in /usr/bin/python2.7)
==1488==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==1488==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==1488==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==1488== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   fun:_PyString_Resize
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
test_IMatrix_index_slice_assignment (__main__.Matrixtests) ... ok
test_IMatrix_indexing (__main__.Matrixtests) ... ok
test_Imatrix_operations (__main__.Matrixtests) ... ok
test_all_any (__main__.Matrixtests) ... ok
test_append_empty (__main__.Matrixtests) ... ok
test_blkdiag (__main__.Matrixtests) ... ok
test_blocksplit (__main__.Matrixtests) ... ok
test_comparisons (__main__.Matrixtests) ... ==1488== Conditional jump or move depends on uninitialised value(s)
==1488==    at 0x56F7B5: PyObject_GC_Del (in /usr/bin/python2.7)
==1488==    by 0x54157C: ??? (in /usr/bin/python2.7)
==1488==    by 0x541F71: _PyObject_GC_Malloc (in /usr/bin/python2.7)
==1488==    by 0x51E91A: PyType_GenericAlloc (in /usr/bin/python2.7)
==1488==    by 0x51DE4B: ??? (in /usr/bin/python2.7)
==1488==    by 0x510675: PyObject_Call (in /usr/bin/python2.7)
==1488==    by 0x77C46FC: SWIG_Python_NewShadowInstance.isra.12 (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==1488==    by 0x77ED897: SWIG_Python_NewPointerObj.constprop.5763 (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==1488==    by 0x7A35277: _wrap_IMatrix___eq__ (in /home/casadibot/slaves/linuxbot/full/source/build/python/casadi/_casadi.so)
==1488==    by 0x52D068: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==1488==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==1488==    by 0x51E203: ??? (in /usr/bin/python2.7)
==1488== 
{
   <insert_a_suppression_name_here>
   Memcheck:Cond
   fun:PyObject_GC_Del
   obj:/usr/bin/python2.7
   fun:_PyObject_GC_Malloc
   fun:PyType_GenericAlloc
   obj:/usr/bin/python2.7
   fun:PyObject_Call
   fun:SWIG_Python_NewShadowInstance.isra.12
   fun:SWIG_Python_NewPointerObj.constprop.5763
   fun:_wrap_IMatrix___eq__
   fun:PyEval_EvalFrameEx
   obj:/usr/bin/python2.7
   obj:/usr/bin/python2.7
}
ok
test_constructorlol (__main__.Matrixtests) ... ok
test_cross (__main__.Matrixtests) ... ok
test_det (__main__.Matrixtests) ... ok
test_diag_sparse (__main__.Matrixtests) ... ok
test_horzcat (__main__.Matrixtests) ... ok
test_horzsplit (__main__.Matrixtests) ... ok
test_index_setting (__main__.Matrixtests) ... ok
test_indexingOutOfBounds (__main__.Matrixtests) ... ok
test_inv (__main__.Matrixtests) ... ok
test_inv_sparsity (__main__.Matrixtests) ... ==1488== Conditional jump or move depends on uninitialised value(s)
==1488==    at 0x520DA5: _PyString_Resize (in /usr/bin/python2.7)
==1488==    by 0x4715C7: PyString_Format (in /usr/bin/python2.7)
==1488==    by 0x52B7C2: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==1488==    by 0x567C23: PyEval_EvalCodeEx (in /usr/bin/python2.7)
==1488==    by 0x52A1FC: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==1488==    by 0x52A6A6: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==1488==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==1488==    by 0x52C186: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==1488==    by 0x4C7269: ??? (in /usr/bin/python2.7)
==1488==    by 0x51E203: ??? (in /usr/bin/python2.7)
==1488==    by 0x4E6910: ??? (in /usr/bin/python2.7)
==1488==    by 0x52A389: PyEval_EvalFrameEx (in /usr/bin/python2.7)
==1488== 
{
   <insert_a_suppression_name_here>
   Memcheck:Cond
   fun:_PyString_Resize
   fun:PyString_Format
   fun:PyEval_EvalFrameEx
--
==1488==    by 0x4213A1: Py_Finalize (in /usr/bin/python2.7)
==1488==    by 0x42143A: Py_Exit (in /usr/bin/python2.7)
==1488==    by 0x421577: ??? (in /usr/bin/python2.7)
==1488==    by 0x4204EE: PyErr_PrintEx (in /usr/bin/python2.7)
==1488==    by 0x434790: PyRun_SimpleFileExFlags (in /usr/bin/python2.7)
==1488==    by 0x4353E2: Py_Main (in /usr/bin/python2.7)
==1488==    by 0x598CA54: (below main) (libc-start.c:260)
==1488== 
{
   <insert_a_suppression_name_here>
   Memcheck:Value8
   fun:PyObject_GC_Del
   fun:PyDict_Fini
   fun:Py_Finalize
   fun:Py_Exit
   obj:/usr/bin/python2.7
   fun:PyErr_PrintEx
   fun:PyRun_SimpleFileExFlags
   fun:Py_Main
   fun:(below main)
}
==1488== Invalid read of size 4
==1488==    at 0x565D72: PyGrammar_RemoveAccelerators (in /usr/bin/python2.7)
==1488==    by 0x4213B0: Py_Finalize (in /usr/bin/python2.7)
==1488==    by 0x42143A: Py_Exit (in /usr/bin/python2.7)
==1488==    by 0x421577: ??? (in /usr/bin/python2.7)
==1488==    by 0x4204EE: PyErr_PrintEx (in /usr/bin/python2.7)
==1488==    by 0x434790: PyRun_SimpleFileExFlags (in /usr/bin/python2.7)
==1488==    by 0x4353E2: Py_Main (in /usr/bin/python2.7)
==1488==    by 0x598CA54: (below main) (libc-start.c:260)
==1488==  Address 0x60a5020 is not stack'd, malloc'd or (recently) free'd
==1488== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   fun:PyGrammar_RemoveAccelerators
   fun:Py_Finalize
   fun:Py_Exit
   obj:/usr/bin/python2.7
   fun:PyErr_PrintEx
   fun:PyRun_SimpleFileExFlags
   fun:Py_Main
   fun:(below main)
}
==1488== 
==1488== HEAP SUMMARY:
==1488==     in use at exit: 14,755,106 bytes in 4,358 blocks
==1488==   total heap usage: 2,406,850 allocs, 2,402,492 frees, 121,240,404 bytes allocated
==1488== 
==1488== LEAK SUMMARY:
==1488==    definitely lost: 0 bytes in 0 blocks
==1488==    indirectly lost: 0 bytes in 0 blocks
==1488==      possibly lost: 1,233,809 bytes in 880 blocks
==1488==    still reachable: 13,521,265 bytes in 3,477 blocks
==1488==         suppressed: 32 bytes in 1 blocks
==1488== Reachable blocks (those to which a pointer was found) are not shown.
==1488== To see them, rerun with: --leak-check=full --show-reachable=yes
==1488== 
==1488== For counts of detected and suppressed errors, rerun with: -v
==1488== Use --track-origins=yes to see where uninitialised values come from
==1488== ERROR SUMMARY: 6565 errors from 362 contexts (suppressed: 8461 from 180)

==============================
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
Ran 24 tests, 1 fails.
make: *** [unittests_py] Error 1

```
