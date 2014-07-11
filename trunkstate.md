The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [2e70096982129774780dcf02691b453ea1e69403](https://github.com/casadi/casadi/commit/2e70096982129774780dcf02691b453ea1e69403), changelist . 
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
Memory leak: lost 88 bytes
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
Ran 14 tests in 56.039s

OK
==32034== 
==32034== HEAP SUMMARY:
==32034==     in use at exit: 9,135,488 bytes in 6,237 blocks
==32034==   total heap usage: 801,523 allocs, 795,286 frees, 4,676,294,885 bytes allocated
==32034== 
==32034== 88 bytes in 1 blocks are definitely lost in loss record 1,273 of 1,750
==32034==    at 0x4C274A0: malloc (vg_replace_malloc.c:291)
==32034==    by 0x400C991: _dl_map_object_deps (dl-deps.c:599)
==32034==    by 0x40129CB: dl_open_worker (dl-open.c:272)
==32034==    by 0x400E7B3: _dl_catch_error (dl-error.c:177)
==32034==    by 0x401238A: _dl_open (dl-open.c:661)
==32034==    by 0x505002A: dlopen_doit (dlopen.c:66)
==32034==    by 0x400E7B3: _dl_catch_error (dl-error.c:177)
==32034==    by 0x50505DC: _dlerror_run (dlerror.c:163)
==32034==    by 0x50500C0: dlopen@@GLIBC_2.2.5 (dlopen.c:87)
==32034==    by 0xC9998E0: casadi::PluginInterface<casadi::QPSolverInternal>::loadPlugin(std::string const&) (plugin_interface.hpp:101)
==32034==    by 0xC99A0FF: casadi::PluginInterface<casadi::QPSolverInternal>::getPlugin(std::string const&) (plugin_interface.hpp:145)
==32034==    by 0xC998016: casadi::QPSolver::QPSolver(std::string const&, casadi::QPStructIOSchemeVector<casadi::Sparsity> const&) (qp_solver.cpp:60)
==32034== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   match-leak-kinds: definite
   fun:malloc
   fun:_dl_map_object_deps
   fun:dl_open_worker
   fun:_dl_catch_error
   fun:_dl_open
   fun:dlopen_doit
   fun:_dl_catch_error
   fun:_dlerror_run
   fun:dlopen@@GLIBC_2.2.5
   fun:_ZN6casadi15PluginInterfaceINS_16QPSolverInternalEE10loadPluginERKSs
   fun:_ZN6casadi15PluginInterfaceINS_16QPSolverInternalEE9getPluginERKSs
   fun:_ZN6casadi8QPSolverC1ERKSsRKNS_22QPStructIOSchemeVectorINS_8SparsityEEE
}
==32034== LEAK SUMMARY:
==32034==    definitely lost: 88 bytes in 1 blocks
==32034==    indirectly lost: 0 bytes in 0 blocks
==32034==      possibly lost: 176,394 bytes in 125 blocks
==32034==    still reachable: 8,903,534 bytes in 4,955 blocks
==32034==         suppressed: 55,472 bytes in 1,156 blocks
==32034== Reachable blocks (those to which a pointer was found) are not shown.
==32034== To see them, rerun with: --leak-check=full --show-leak-kinds=all
==32034== 
==32034== For counts of detected and suppressed errors, rerun with: -v
==32034== Use --track-origins=yes to see where uninitialised values come from
==32034== ERROR SUMMARY: 29 errors from 29 contexts (suppressed: 4789 from 1156)

==============================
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
Memory leak: lost 88 bytes
==============================

==15055==    by 0x5B94E9: PyImport_ExecCodeModuleEx (import.c:709)
==15055==    by 0x5B4A4E: load_source_module.39191 (import.c:1099)
==15055==    by 0x55DF0E: import_submodule.39245 (import.c:2700)
==15055==    by 0x4C0EE4: ensure_fromlist.39250 (import.c:2606)
==15055==    by 0x55ED4F: PyImport_ImportModuleLevel (import.c:2269)
==15055==    by 0x568236: builtin___import__.32994 (bltinmodule.c:49)
==15055==    by 0x4E9A8A: PyEval_CallObjectWithKeywords (abstract.c:2529)
==15055==  Address 0x82df020 is 0 bytes inside a block of size 96 free'd
==15055==    at 0x4C2870C: free (vg_replace_malloc.c:468)
==15055==    by 0x53A2B4: list_dealloc.16843 (listobject.c:311)
==15055==    by 0x508952: PyEval_EvalFrameEx (ceval.c:1137)
==15055==    by 0x576210: PyEval_EvalCodeEx (ceval.c:3252)
==15055==    by 0x508C52: PyEval_EvalFrameEx (ceval.c:4116)
==15055==    by 0x576F9B: PyEval_EvalCode (ceval.c:3252)
==15055==    by 0x5B94E9: PyImport_ExecCodeModuleEx (import.c:709)
==15055==    by 0x5B4A4E: load_source_module.39191 (import.c:1099)
==15055==    by 0x55DF0E: import_submodule.39245 (import.c:2700)
==15055==    by 0x4C0EE4: ensure_fromlist.39250 (import.c:2606)
==15055==    by 0x55ED4F: PyImport_ImportModuleLevel (import.c:2269)
==15055==    by 0x568236: builtin___import__.32994 (bltinmodule.c:49)
==15055== 
{
   <insert_a_suppression_name_here>
   Memcheck:Addr4
   fun:do_string_format.23051
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCodeEx
   fun:PyEval_EvalFrameEx
   fun:PyEval_EvalCode
   fun:PyImport_ExecCodeModuleEx
   fun:load_source_module.39191
   fun:import_submodule.39245
   fun:ensure_fromlist.39250
   fun:PyImport_ImportModuleLevel
   fun:builtin___import__.32994
   fun:PyEval_CallObjectWithKeywords
}
test_all (__main__.LPSolverTests) ... ok
test_bounds (__main__.LPSolverTests) ... ok
testboundsviol (__main__.LPSolverTests) ... ok

----------------------------------------------------------------------
Ran 3 tests in 4.329s

OK
==15055== 
==15055== HEAP SUMMARY:
==15055==     in use at exit: 9,115,530 bytes in 6,209 blocks
==15055==   total heap usage: 67,345 allocs, 61,136 frees, 56,121,848 bytes allocated
==15055== 
==15055== 88 bytes in 1 blocks are definitely lost in loss record 1,272 of 1,746
==15055==    at 0x4C274A0: malloc (vg_replace_malloc.c:291)
==15055==    by 0x400C991: _dl_map_object_deps (dl-deps.c:599)
==15055==    by 0x40129CB: dl_open_worker (dl-open.c:272)
==15055==    by 0x400E7B3: _dl_catch_error (dl-error.c:177)
==15055==    by 0x401238A: _dl_open (dl-open.c:661)
==15055==    by 0x505002A: dlopen_doit (dlopen.c:66)
==15055==    by 0x400E7B3: _dl_catch_error (dl-error.c:177)
==15055==    by 0x50505DC: _dlerror_run (dlerror.c:163)
==15055==    by 0x50500C0: dlopen@@GLIBC_2.2.5 (dlopen.c:87)
==15055==    by 0xC9998E0: casadi::PluginInterface<casadi::QPSolverInternal>::loadPlugin(std::string const&) (plugin_interface.hpp:101)
==15055==    by 0xC99A0FF: casadi::PluginInterface<casadi::QPSolverInternal>::getPlugin(std::string const&) (plugin_interface.hpp:145)
==15055==    by 0xC998016: casadi::QPSolver::QPSolver(std::string const&, casadi::QPStructIOSchemeVector<casadi::Sparsity> const&) (qp_solver.cpp:60)
==15055== 
{
   <insert_a_suppression_name_here>
   Memcheck:Leak
   match-leak-kinds: definite
   fun:malloc
   fun:_dl_map_object_deps
   fun:dl_open_worker
   fun:_dl_catch_error
   fun:_dl_open
   fun:dlopen_doit
   fun:_dl_catch_error
   fun:_dlerror_run
   fun:dlopen@@GLIBC_2.2.5
   fun:_ZN6casadi15PluginInterfaceINS_16QPSolverInternalEE10loadPluginERKSs
   fun:_ZN6casadi15PluginInterfaceINS_16QPSolverInternalEE9getPluginERKSs
   fun:_ZN6casadi8QPSolverC1ERKSsRKNS_22QPStructIOSchemeVectorINS_8SparsityEEE
}
==15055== LEAK SUMMARY:
==15055==    definitely lost: 88 bytes in 1 blocks
==15055==    indirectly lost: 0 bytes in 0 blocks
==15055==      possibly lost: 169,866 bytes in 114 blocks
==15055==    still reachable: 8,890,104 bytes in 4,938 blocks
==15055==         suppressed: 55,472 bytes in 1,156 blocks
==15055== Reachable blocks (those to which a pointer was found) are not shown.
==15055== To see them, rerun with: --leak-check=full --show-leak-kinds=all
==15055== 
==15055== For counts of detected and suppressed errors, rerun with: -v
==15055== ERROR SUMMARY: 31 errors from 28 contexts (suppressed: 3016 from 1136)

==============================
23. ad.py
24. socpsolver.py
25. sx.py
26. mx_jacobian_sparsity.py
Ran 26 tests, 2 fails.
make: *** [unittests_py] Error 1

```
