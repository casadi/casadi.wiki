The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [0ae9992c0cc296e0b726992462cc9b4c138f0351](https://github.com/casadi/casadi/commit/0ae9992c0cc296e0b726992462cc9b4c138f0351), changelist 431afbb, 8f7b2c5, 9388239, 8b76eaf, 4d159df, ab3a4d7, 59edeb4, 7f00d47, cf1a9f6, 571e221, bfe3a90, cfb7e9a, a9beccb, 7edb609, 5acf947, 90cdfe9, 8641021, ec8e6a0, 6dd0ba2, 10dd5d9, 52312e2, 0617711, 0ae9992. 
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
Memory leak: lost 24 bytes
==============================

testGenericType2 (__main__.typemaptests) ... ok
testGenericType2bis (__main__.typemaptests) ... ok
testGenericType3 (__main__.typemaptests) ... ok
testGenericTypeBoolean (__main__.typemaptests) ... ok
test_0 (__main__.typemaptests) ... ok
test_0a (__main__.typemaptests) ... ok
test_1 (__main__.typemaptests) ... ok
test_2 (__main__.typemaptests) ... ok
test_DMatrixMX (__main__.typemaptests) ... ok
test_DMatrixMXcast (__main__.typemaptests) ... ok
test_DMatrixSX (__main__.typemaptests) ... ok
test_DMatrixSXcast (__main__.typemaptests) ... ok
test_OUTPUT (__main__.typemaptests) ... ok
test_array_cat (__main__.typemaptests) ... ok
test_autoconversion (__main__.typemaptests) ... ok
test_autoconversionMX (__main__.typemaptests) ... ok
test_casting_DMatrix (__main__.typemaptests) ... ok
test_casting_IMatrix (__main__.typemaptests) ... ok
test_casting_MX (__main__.typemaptests) ... ok
test_casting_SX (__main__.typemaptests) ... ok
test_conversion (__main__.typemaptests) ... ok
test_conversion_operators (__main__.typemaptests) ... ok
test_cvar (__main__.typemaptests) ... ok
test_imatrix (__main__.typemaptests) ... ok
test_issue (__main__.typemaptests) ... ok
test_issue1158 (__main__.typemaptests) ... ok
test_issue190 (__main__.typemaptests) ... ok
test_issue314 (__main__.typemaptests) ... ok
test_issue570 (__main__.typemaptests) ... ok
test_matrices (__main__.typemaptests) ... ok
test_set (__main__.typemaptests) ... ok
test_setAll_365 (__main__.typemaptests) ... ok
test_setget (__main__.typemaptests) ... ok
test_setgetslice (__main__.typemaptests) ... ok
test_setgetslicetransp (__main__.typemaptests) ... ok
test_sharedarray (__main__.typemaptests) ... ok
test_sxmatrix (__main__.typemaptests) ... ok
test_ufuncsum (__main__.typemaptests) ... ok
test_vector_generic_return (__main__.typemaptests) ... ok
test_vertcatprecedence (__main__.typemaptests) ... ok

----------------------------------------------------------------------
Ran 41 tests in 29.371s

OK
==28420== 
==28420== HEAP SUMMARY:
==28420==     in use at exit: 6,125,419 bytes in 3,039 blocks
==28420==   total heap usage: 732,252 allocs, 729,213 frees, 293,899,813 bytes allocated
==28420== 
==28420== 24 bytes in 1 blocks are definitely lost in loss record 66 of 781
==28420==    at 0x4C28A00: operator new(unsigned long) (vg_replace_malloc.c:319)
==28420==    by 0xB981524: swig::traits_asptr_stdseq<std::vector<casadi::SXElement, std::allocator<casadi::SXElement> >, casadi::SXElement>::asptr(_object*, std::vector<casadi::SXElement, std::allocator<casadi::SXElement> >**) (casadiPYTHON_wrap.cxx:4851)
==28420==    by 0xB75FD97: _wrap_new_SX (casadiPYTHON_wrap.cxx:4931)
==28420==    by 0x50A282: PyEval_EvalFrameEx (ceval.c:4330)
==28420==    by 0x577E99: function_call.15334 (ceval.c:3252)
==28420==    by 0x4BE143: instancemethod_call.8799 (abstract.c:2529)
==28420==    by 0x50BA39: PyEval_EvalFrameEx (abstract.c:2529)
==28420==    by 0x577E99: function_call.15334 (ceval.c:3252)
==28420==    by 0x4BE143: instancemethod_call.8799 (abstract.c:2529)
==28420==    by 0x542916: slot_tp_init.25828 (abstract.c:2529)
==28420==    by 0x51D2BA: type_call.25492 (typeobject.c:745)
==28420==    by 0x508DEB: PyEval_EvalFrameEx (abstract.c:2529)
==28420== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   match-leak-kinds: definite
   fun:_Znwm
   fun:_ZN4swig19traits_asptr_stdseqISt6vectorIN6casadi9SXElementESaIS3_EES3_E5asptrEP7_objectPPS5_
   fun:_wrap_new_SX
   fun:PyEval_EvalFrameEx
   fun:function_call.15334
   fun:instancemethod_call.8799
   fun:PyEval_EvalFrameEx
   fun:function_call.15334
   fun:instancemethod_call.8799
   fun:slot_tp_init.25828
   fun:type_call.25492
   fun:PyEval_EvalFrameEx
}
==28420== LEAK SUMMARY:
==28420==    definitely lost: 24 bytes in 1 blocks
==28420==    indirectly lost: 0 bytes in 0 blocks
==28420==      possibly lost: 271,530 bytes in 274 blocks
==28420==    still reachable: 5,847,881 bytes in 2,639 blocks
==28420==         suppressed: 5,984 bytes in 125 blocks
==28420== Reachable blocks (those to which a pointer was found) are not shown.
==28420== To see them, rerun with: --leak-check=full --show-leak-kinds=all
==28420== 
==28420== For counts of detected and suppressed errors, rerun with: -v
==28420== Use --track-origins=yes to see where uninitialised values come from
==28420== ERROR SUMMARY: 74 errors from 63 contexts (suppressed: 3336 from 190)

==============================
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
Ran 26 tests, 1 fails.
make: *** [unittests_py] Error 1

```
