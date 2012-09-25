The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 4004178a46964baf2bbdbf00171e4cae6bbb8a44, 3050, 3051, 3052, 3053, 3054, 3055, 3056, 3057, 3058, 3059, 3060, 3061, 3062, 3063]. 
Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. integration.py
Memory leak: lost 2,272 bytes
==============================

==9596== 240 (16 direct, 224 indirect) bytes in 1 blocks are definitely lost in loss record 284 of 974
==9596==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9596==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9596==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9596==    by 0x73DBC4C: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9596==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9596==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9596==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9596==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9596==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
==9596==    by 0x53072A: ??? (in /home/casadibot/env/bin/python)
--
==9596== 240 (16 direct, 224 indirect) bytes in 1 blocks are definitely lost in loss record 285 of 974
==9596==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9596==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9596==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9596==    by 0x73DBC9E: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9596==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9596==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9596==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9596==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9596==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
==9596==    by 0x53072A: ??? (in /home/casadibot/env/bin/python)
--
==9596== 240 (16 direct, 224 indirect) bytes in 1 blocks are definitely lost in loss record 286 of 974
==9596==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9596==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9596==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9596==    by 0x73DC129: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9596==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9596==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9596==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9596==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9596==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
==9596==    by 0x53072A: ??? (in /home/casadibot/env/bin/python)
--
==9596== 240 (16 direct, 224 indirect) bytes in 1 blocks are definitely lost in loss record 287 of 974
==9596==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9596==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9596==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9596==    by 0x73DC1A2: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9596==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9596==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9596==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9596==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9596==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
==9596==    by 0x53072A: ??? (in /home/casadibot/env/bin/python)
--
==9596== 7,860 (2,208 direct, 5,652 indirect) bytes in 1 blocks are definitely lost in loss record 903 of 974
==9596==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9596==    by 0x74214E3: CVodeCreate (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9596==    by 0x73DBC10: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9596==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9596==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9596==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9596==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9596==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
==9596==    by 0x53072A: ??? (in /home/casadibot/env/bin/python)
==9596==    by 0x423B46: PyObject_Call (in /home/casadibot/env/bin/python)
--
==9596==    definitely lost: 2,272 bytes in 5 blocks
==9596==    indirectly lost: 6,548 bytes in 114 blocks
==9596==      possibly lost: 257,366 bytes in 366 blocks
==9596==    still reachable: 12,217,468 bytes in 3,531 blocks
==9596==         suppressed: 32 bytes in 1 blocks
==9596== Reachable blocks (those to which a pointer was found) are not shown.
==9596== To see them, rerun with: --leak-check=full --show-reachable=yes
==9596== 
==9596== For counts of detected and suppressed errors, rerun with: -v
==9596== ERROR SUMMARY: 71 errors from 71 contexts (suppressed: 6476 from 304)

==============================
07. simulator.py
Memory leak: lost 116,008 bytes
==============================

==9602== 480 (32 direct, 448 indirect) bytes in 2 blocks are definitely lost in loss record 1,092 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC4C: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7675B44: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49C749: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 480 (32 direct, 448 indirect) bytes in 2 blocks are definitely lost in loss record 1,093 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC9E: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7675B44: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49C749: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 480 (32 direct, 448 indirect) bytes in 2 blocks are definitely lost in loss record 1,094 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC129: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7675B44: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49C749: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 480 (32 direct, 448 indirect) bytes in 2 blocks are definitely lost in loss record 1,095 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC1A2: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7675B44: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49C749: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 480 (32 direct, 448 indirect) bytes in 2 blocks are definitely lost in loss record 1,096 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC4C: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766CDA0: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7677AA1: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
--
==9602== 480 (32 direct, 448 indirect) bytes in 2 blocks are definitely lost in loss record 1,097 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC9E: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766CDA0: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7677AA1: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
--
==9602== 480 (32 direct, 448 indirect) bytes in 2 blocks are definitely lost in loss record 1,098 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC129: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766CDA0: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7677AA1: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
--
==9602== 480 (32 direct, 448 indirect) bytes in 2 blocks are definitely lost in loss record 1,099 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC1A2: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766CDA0: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7677AA1: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
--
==9602== 480 (32 direct, 448 indirect) bytes in 2 blocks are definitely lost in loss record 1,100 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC4C: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7668216: CasADi::SimulatorInternal::updateNumSens(bool) (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766D3C1: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7677AA1: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 480 (32 direct, 448 indirect) bytes in 2 blocks are definitely lost in loss record 1,101 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC9E: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7668216: CasADi::SimulatorInternal::updateNumSens(bool) (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766D3C1: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7677AA1: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 480 (32 direct, 448 indirect) bytes in 2 blocks are definitely lost in loss record 1,102 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC129: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7668216: CasADi::SimulatorInternal::updateNumSens(bool) (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766D3C1: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7677AA1: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 480 (32 direct, 448 indirect) bytes in 2 blocks are definitely lost in loss record 1,103 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC1A2: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7668216: CasADi::SimulatorInternal::updateNumSens(bool) (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766D3C1: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7677AA1: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 480 (32 direct, 448 indirect) bytes in 2 blocks are definitely lost in loss record 1,104 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC4C: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766FED7: CasADi::ControlSimulatorInternal::updateNumSens(bool) (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x767927E: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
--
==9602== 480 (32 direct, 448 indirect) bytes in 2 blocks are definitely lost in loss record 1,105 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC9E: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766FED7: CasADi::ControlSimulatorInternal::updateNumSens(bool) (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x767927E: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
--
==9602== 480 (32 direct, 448 indirect) bytes in 2 blocks are definitely lost in loss record 1,106 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC129: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766FED7: CasADi::ControlSimulatorInternal::updateNumSens(bool) (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x767927E: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
--
==9602== 480 (32 direct, 448 indirect) bytes in 2 blocks are definitely lost in loss record 1,107 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC1A2: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766FED7: CasADi::ControlSimulatorInternal::updateNumSens(bool) (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x767927E: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
--
==9602== 720 (48 direct, 672 indirect) bytes in 3 blocks are definitely lost in loss record 1,161 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC4C: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7668216: CasADi::SimulatorInternal::updateNumSens(bool) (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766D3C1: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 720 (48 direct, 672 indirect) bytes in 3 blocks are definitely lost in loss record 1,162 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC129: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7668216: CasADi::SimulatorInternal::updateNumSens(bool) (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766D3C1: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 720 (48 direct, 672 indirect) bytes in 3 blocks are definitely lost in loss record 1,163 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC1A2: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7668216: CasADi::SimulatorInternal::updateNumSens(bool) (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766D3C1: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 1,440 (96 direct, 1,344 indirect) bytes in 6 blocks are definitely lost in loss record 1,400 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC4C: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7675B44: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
--
==9602== 1,440 (96 direct, 1,344 indirect) bytes in 6 blocks are definitely lost in loss record 1,401 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC9E: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7675B44: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
--
==9602== 1,440 (96 direct, 1,344 indirect) bytes in 6 blocks are definitely lost in loss record 1,402 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC129: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7675B44: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
--
==9602== 1,440 (96 direct, 1,344 indirect) bytes in 6 blocks are definitely lost in loss record 1,403 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC1A2: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7675B44: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
--
==9602== 1,440 (96 direct, 1,344 indirect) bytes in 6 blocks are definitely lost in loss record 1,404 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC9E: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
==9602==    by 0x53072A: ??? (in /home/casadibot/env/bin/python)
--
==9602== 1,440 (96 direct, 1,344 indirect) bytes in 6 blocks are definitely lost in loss record 1,405 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC4C: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766CDA0: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7677AA1: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 1,440 (96 direct, 1,344 indirect) bytes in 6 blocks are definitely lost in loss record 1,406 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC9E: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766CDA0: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7677AA1: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 1,440 (96 direct, 1,344 indirect) bytes in 6 blocks are definitely lost in loss record 1,407 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC129: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766CDA0: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7677AA1: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 1,440 (96 direct, 1,344 indirect) bytes in 6 blocks are definitely lost in loss record 1,408 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC1A2: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766CDA0: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7677AA1: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 1,440 (96 direct, 1,344 indirect) bytes in 6 blocks are definitely lost in loss record 1,409 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC4C: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7668216: CasADi::SimulatorInternal::updateNumSens(bool) (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766D3C1: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7677AA1: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 1,440 (96 direct, 1,344 indirect) bytes in 6 blocks are definitely lost in loss record 1,410 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC9E: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7668216: CasADi::SimulatorInternal::updateNumSens(bool) (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766D3C1: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7677AA1: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 1,440 (96 direct, 1,344 indirect) bytes in 6 blocks are definitely lost in loss record 1,411 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC129: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7668216: CasADi::SimulatorInternal::updateNumSens(bool) (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766D3C1: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7677AA1: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 1,440 (96 direct, 1,344 indirect) bytes in 6 blocks are definitely lost in loss record 1,412 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC1A2: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7668216: CasADi::SimulatorInternal::updateNumSens(bool) (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766D3C1: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7677AA1: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 1,440 (96 direct, 1,344 indirect) bytes in 6 blocks are definitely lost in loss record 1,413 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC4C: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766FED7: CasADi::ControlSimulatorInternal::updateNumSens(bool) (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x767927E: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 1,440 (96 direct, 1,344 indirect) bytes in 6 blocks are definitely lost in loss record 1,414 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC9E: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766FED7: CasADi::ControlSimulatorInternal::updateNumSens(bool) (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x767927E: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 1,440 (96 direct, 1,344 indirect) bytes in 6 blocks are definitely lost in loss record 1,415 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC129: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766FED7: CasADi::ControlSimulatorInternal::updateNumSens(bool) (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x767927E: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 1,440 (96 direct, 1,344 indirect) bytes in 6 blocks are definitely lost in loss record 1,416 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC1A2: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766FED7: CasADi::ControlSimulatorInternal::updateNumSens(bool) (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x767927E: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 1,680 (112 direct, 1,568 indirect) bytes in 7 blocks are definitely lost in loss record 1,440 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC4C: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
==9602==    by 0x53072A: ??? (in /home/casadibot/env/bin/python)
--
==9602== 1,680 (112 direct, 1,568 indirect) bytes in 7 blocks are definitely lost in loss record 1,441 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC129: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
==9602==    by 0x53072A: ??? (in /home/casadibot/env/bin/python)
--
==9602== 1,680 (112 direct, 1,568 indirect) bytes in 7 blocks are definitely lost in loss record 1,442 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC1A2: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
==9602==    by 0x53072A: ??? (in /home/casadibot/env/bin/python)
--
==9602== 2,400 (160 direct, 2,240 indirect) bytes in 10 blocks are definitely lost in loss record 1,480 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC4C: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766CDA0: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
--
==9602== 2,400 (160 direct, 2,240 indirect) bytes in 10 blocks are definitely lost in loss record 1,481 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC9E: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766CDA0: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
--
==9602== 2,400 (160 direct, 2,240 indirect) bytes in 10 blocks are definitely lost in loss record 1,482 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC129: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766CDA0: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
--
==9602== 2,400 (160 direct, 2,240 indirect) bytes in 10 blocks are definitely lost in loss record 1,483 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7408AD0: N_VNewEmpty_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7408CF8: N_VMake_Serial (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DC1A2: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766CDA0: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
--
==9602== 8,100 (136 direct, 7,964 indirect) bytes in 1 blocks are definitely lost in loss record 1,572 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x7421C23: CVDense (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73D117B: CasADi::Sundials::CVodesInternal::initDenseLinearSolver() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DCA38: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7668216: CasADi::SimulatorInternal::updateNumSens(bool) (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x766D3C1: CasADi::SimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
--
==9602== 15,720 (4,416 direct, 11,304 indirect) bytes in 2 blocks are definitely lost in loss record 1,595 of 1,655
==9602==    at 0x4C2779D: malloc (in /usr/lib/valgrind/vgpreload_memcheck-amd64-linux.so)
==9602==    by 0x74214E3: CVodeCreate (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x73DBC10: CasADi::Sundials::CVodesInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x7675B44: CasADi::ControlSimulatorInternal::init() (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x6FE67CC: _wrap_SharedObject_init (in /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so)
==9602==    by 0x49C32C: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49D389: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49C749: PyEval_EvalFrameEx (in /home/casadibot/env/bin/python)
==9602==    by 0x49DFDE: PyEval_EvalCodeEx (in /home/casadibot/env/bin/python)
--
==9602== 15,720 (4,416 direct, 11,304 indirect) bytes in 2 blocks are de