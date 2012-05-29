The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was []. 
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
07. simulator.py
08. matrix.py
09. ocp.py
10. mx.py
11. nlp.py
12. vectortools.py
13. fx.py
14. ad.py
15. sx.py
16. mx_jacobian_sparsity.py
Ran 16 tests, 0 fails.
python internal/test_oct.py octave
Running test in octave
01. concat.m
02. test.m
Ran 2 tests, 0 fails.
python internal/test_py.py '../documentation/examples'
Running test in ../documentation/examples
01. expand.py
02. pyfunction.py
03. parallelizer.py
In ../documentation/examples/FX, parallelizer.py failed:
==============================
returncode:  -6
{'task_starttime': (2.0381994545459747e-06, 0.0, 8.6711253970861435e-05, 8.2024373114109039e-05, 8.9549925178289413e-05, 8.5046049207448959e-05, 6.4827036112546921e-05, 0.002200741320848465, 8.7601132690906525e-05, 8.4050931036472321e-05, 8.9547131210565567e-05, 8.7059102952480316e-05), 'num_threads': 16, 'max_threads': 16, 'task_order': (0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0), 'task_allocation': (0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11), 'task_endtime': (1.5249282522127032, 1.2812812491320074, 0.7769813621416688, 1.2734877560287714, 1.5397679610177875, 1.4744941662065685, 1.5240333410911262, 1.4773063380271196, 1.2982878219336271, 0.77838695794343948, 1.5406378251500428, 1.2382805901579559), 'task_cputime': (1.5249262140132487, 1.2812812491320074, 0.77689465088769794, 1.2734057316556573, 1.5396784110926092, 1.474409120157361, 1.5239685140550137, 1.4751055967062712, 1.2982002208009362, 0.77830290701240301, 1.5405482780188322, 1.2381935310550034)}

*** glibc detected *** python: free(): corrupted unsorted chunks: 0x0000000002c0ee30 ***
======= Backtrace: =========
/lib/x86_64-linux-gnu/libc.so.6(+0x72606)[0x2b6839b25606]
/lib/x86_64-linux-gnu/libc.so.6(cfree+0x6c)[0x2b6839b2a33c]
/home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so(_ZSt8_DestroyIPN6CasADi10FunctionIOEEvT_S3_+0x81)[0x2b683a7407c1]
/home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so(_ZN6CasADi10FXInternalD1Ev+0x16c)[0x2b683a95580c]
/home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so(_ZN6CasADi18MXFunctionInternalD0Ev+0x9)[0x2b683a981c49]
/home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so(_ZN6CasADi12SharedObject10count_downEv+0x20)[0x2b683a8c1120]
/home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so(+0x15a0e3)[0x2b683a3930e3]
python[0x41ed89]
python(PyObject_CallFunctionObjArgs+0xae)[0x4244ee]
/home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so(+0x1674f5)[0x2b683a3a04f5]
python[0x44d587]
python[0x469890]
python[0x44c1f7]
python(PyDict_SetItem+0x6b)[0x44ebbb]
python(_PyModule_Clear+0x11a)[0x45088a]
python(PyImport_Cleanup+0x174)[0x4b45d4]
python(Py_Finalize+0xff)[0x4c196f]
python(Py_Main+0x44a)[0x41a8aa]
/lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0xfd)[0x2b6839ad1ead]
python[0x41a081]
======= Memory map: ========
00400000-00621000 r-xp 00000000 08:03 5955622                            /home/casadibot/env/bin/python
00821000-00883000 rw-p 00221000 08:03 5955622                            /home/casadibot/env/bin/python
00883000-00892000 rw-p 00000000 00:00 0 
0161c000-0aa68000 rw-p 00000000 00:00 0                                  [heap]
2b68387ba000-2b68387d9000 r-xp 00000000 08:01 4415501                    /lib/x86_64-linux-gnu/ld-2.13.so
2b68387d9000-2b683885d000 rw-p 00000000 00:00 0 
2b683888f000-2b683898b000 rw-p 00000000 00:00 0 
2b68389d9000-2b68389da000 r--p 0001f000 08:01 4415501                    /lib/x86_64-linux-gnu/ld-2.13.so
2b68389da000-2b68389db000 rw-p 00020000 08:01 4415501                    /lib/x86_64-linux-gnu/ld-2.13.so
2b68389db000-2b68389dc000 rw-p 00000000 00:00 0 
2b68389dc000-2b68389f3000 r-xp 00000000 08:01 4415497                    /lib/x86_64-linux-gnu/libpthread-2.13.so
2b68389f3000-2b6838bf2000 ---p 00017000 08:01 4415497                    /lib/x86_64-linux-gnu/libpthread-2.13.so
2b6838bf2000-2b6838bf3000 r--p 00016000 08:01 4415497                    /lib/x86_64-linux-gnu/libpthread-2.13.so
2b6838bf3000-2b6838bf4000 rw-p 00017000 08:01 4415497                    /lib/x86_64-linux-gnu/libpthread-2.13.so
2b6838bf4000-2b6838bf9000 rw-p 00000000 00:00 0 
2b6838bf9000-2b6838bfb000 r-xp 00000000 08:01 4415502                    /lib/x86_64-linux-gnu/libdl-2.13.so
2b6838bfb000-2b6838dfb000 ---p 00002000 08:01 4415502                    /lib/x86_64-linux-gnu/libdl-2.13.so
2b6838dfb000-2b6838dfc000 r--p 00002000 08:01 4415502                    /lib/x86_64-linux-gnu/libdl-2.13.so
2b6838dfc000-2b6838dfd000 rw-p 00003000 08:01 4415502                    /lib/x86_64-linux-gnu/libdl-2.13.so
2b6838dfd000-2b6838dff000 r-xp 00000000 08:01 4415503                    /lib/x86_64-linux-gnu/libutil-2.13.so
2b6838dff000-2b6838ffe000 ---p 00002000 08:01 4415503                    /lib/x86_64-linux-gnu/libutil-2.13.so
2b6838ffe000-2b6838fff000 r--p 00001000 08:01 4415503                    /lib/x86_64-linux-gnu/libutil-2.13.so
2b6838fff000-2b6839000000 rw-p 00002000 08:01 4415503                    /lib/x86_64-linux-gnu/libutil-2.13.so
2b6839000000-2b683904b000 r-xp 00000000 08:01 7694460                    /usr/lib/libssl.so.1.0.0
2b683904b000-2b683924a000 ---p 0004b000 08:01 7694460                    /usr/lib/libssl.so.1.0.0
2b683924a000-2b6839252000 rw-p 0004a000 08:01 7694460                    /usr/lib/libssl.so.1.0.0
2b6839252000-2b6839253000 rw-p 00000000 00:00 0 
2b6839253000-2b68393f0000 r-xp 00000000 08:01 7692959                    /usr/lib/libcrypto.so.1.0.0
2b68393f0000-2b68395ef000 ---p 0019d000 08:01 7692959                    /usr/lib/libcrypto.so.1.0.0
2b68395ef000-2b6839615000 rw-p 0019c000 08:01 7692959                    /usr/lib/libcrypto.so.1.0.0
2b6839615000-2b6839619000 rw-p 00000000 00:00 0 
2b6839619000-2b6839630000 r-xp 00000000 08:01 7694447                    /usr/lib/libz.so.1.2.3.4
2b6839630000-2b683982f000 ---p 00017000 08:01 7694447                    /usr/lib/libz.so.1.2.3.4
2b683982f000-2b6839830000 rw-p 00016000 08:01 7694447                    /usr/lib/libz.so.1.2.3.4
2b6839830000-2b68398b1000 r-xp 00000000 08:01 4415499                    /lib/x86_64-linux-gnu/libm-2.13.so
2b68398b1000-2b6839ab0000 ---p 00081000 08:01 4415499                    /lib/x86_64-linux-gnu/libm-2.13.so
2b6839ab0000-2b6839ab1000 r--p 00080000 08:01 4415499                    /lib/x86_64-linux-gnu/libm-2.13.so
2b6839ab1000-2b6839ab2000 rw-p 00081000 08:01 4415499                    /lib/x86_64-linux-gnu/libm-2.13.so
2b6839ab2000-2b6839ab3000 rw-p 00000000 00:00 0 
2b6839ab3000-2b6839c2d000 r-xp 00000000 08:01 4415492                    /lib/x86_64-linux-gnu/libc-2.13.so
2b6839c2d000-2b6839e2d000 ---p 0017a000 08:01 4415492                    /lib/x86_64-linux-gnu/libc-2.13.so
2b6839e2d000-2b6839e31000 r--p 0017a000 08:01 4415492                    /lib/x86_64-linux-gnu/libc-2.13.so
2b6839e31000-2b6839e32000 rw-p 0017e000 08:01 4415492                    /lib/x86_64-linux-gnu/libc-2.13.so
2b6839e32000-2b6839e39000 rw-p 00000000 00:00 0 
2b6839e39000-2b6839fb0000 r--p 00000000 08:01 7708714                    /usr/lib/locale/locale-archive
2b6839fb1000-2b683a239000 rw-p 00000000 00:00 0 
2b683a239000-2b683ac5d000 r-xp 00000000 08:03 7062875                    /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so
2b683ac5d000-2b683ae5c000 ---p 00a24000 08:03 7062875                    /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so
2b683ae5c000-2b683ae96000 rw-p 00a23000 08:03 7062875                    /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so
2b683ae96000-2b683ae98000 rw-p 00000000 00:00 0 
2b683aebb000-2b683b101000 r-xp 00000000 08:01 7694251                    /usr/lib/libpython2.6.so.1.0
2b683b101000-2b683b301000 ---p 00246000 08:01 7694251                    /usr/lib/libpython2.6.so.1.0
2b683b301000-2b683b365000 rw-p 00246000 08:01 7694251                    /usr/lib/libpython2.6.so.1.0
2b683b365000-2b683b374000 rw-p 00000000 00:00 0 
2b683b374000-2b683b38c000 r-xp 00000000 08:01 8151087                    /usr/lib/openmpi/lib/libmpi_cxx.so.0.0.1
2b683b38c000-2b683b58b000 ---p 00018000 08:01 8151087                    /usr/lib/openmpi/lib/libmpi_cxx.so.0.0.1
2b683b58b000-2b683b58e000 rw-p 00017000 08:01 8151087                    /usr/lib/openmpi/lib/libmpi_cxx.so.0.0.1
2b683b58e000-2b683b625000 r-xp 00000000 08:01 8151086                    /usr/lib/openmpi/lib/libmpi.so.0.0.2
2b683b625000-2b683b825000 ---p 00097000 08:01 8151086                    /usr/lib/openmpi/lib/libmpi.so.0.0.2
2b683b825000-2b683b837000 rw-p 00097000 08:01 8151086                    /usr/lib/openmpi/lib/libmpi.so.0.0.2
2b683b837000-2b683b841000 rw-p 00000000 00:00 0 
2b683b841000-2b683b88c000 r-xp 00000000 08:01 8151094                    /usr/lib/openmpi/lib/libopen-rte.so.0.0.0
2b683b88c000-2b683ba8b000 ---p 0004b000 08:01 8151094                    /usr/lib/openmpi/lib/libopen-rte.so.0.0.0
2b683ba8b000-2b683ba8e000 rw-p 0004a000 08:01 8151094                    /usr/lib/openmpi/lib/libopen-rte.so.0.0.0
2b683ba8e000-2b683ba90000 rw-p 00000000 00:00 0 
2b683ba90000-2b683bae2000 r-xp 00000000 08:01 8151093                    /usr/lib/openmpi/lib/libopen-pal.so.0.0.0
2b683bae2000-2b683bce1000 ---p 00052000 08:01 8151093                    /usr/lib/openmpi/lib/libopen-pal.so.0.0.0
2b683bce1000-2b683bce4000 rw-p 00051000 08:01 8151093                    /usr/lib/openmpi/lib/libopen-pal.so.0.0.0
2b683bce4000-2b683bce7000 rw-p 00000000 00:00 0 
2b683bce7000-2b683bcfc000 r-xp 00000000 08:01 4415510                    /lib/x86_64-linux-gnu/libnsl-2.13.so
2b683bcfc000-2b683befb000 ---p 00015000 08:01 4415510                    /lib/x86_64-linux-gnu/libnsl-2.13.so
2b683befb000-2b683befc000 r--p 00014000 08:01 4415510                    /lib/x86_64-linux-gnu/libnsl-2.13.so
2b683befc000-2b683befd000 rw-p 00015000 08:01 4415510                    /lib/x86_64-linux-gnu/libnsl-2.13.so
2b683befd000-2b683beff000 rw-p 00000000 00:00 0 
2b683beff000-2b683c56f000 r-xp 00000000 08:01 524390                     /usr/local/lib/libipopt.so.1.8.1
2b683c56f000-2b683c76f000 ---p 00670000 08:01 524390                     /usr/local/lib/libipopt.so.1.8.1
2b683c76f000-2b683c83c000 rw-p 00670000 08:01 524390                     /usr/local/lib/libipopt.so.1.8.1
2b683c83c000-2b683ca18000 rw-p 00000000 00:00 0 
2b683ca18000-2b683cb39000 r-xp 00000000 08:01 2697829                    /usr/lib/libdmumps_seq-4.9.2.so
2b683cb39000-2b683cb3b000 rw-p 00120000 08:01 2697829                    /usr/lib/libdmumps_seq-4.9.2.so
2b683cb3b000-2b683cb3d000 rw-p 00000000 00:00 0 
2b683cb3d000-2b683cb7a000 r-xp 00000000 08:01 524380                     /usr/local/lib/libcoinhsl.so.1.3.1
2b683cb7a000-2b683cd79000 ---p 0003d000 08:01 524380                     /usr/local/lib/libcoinhsl.so.1.3.1
2b683cd79000-2b683cd7a000 rw-p 0003c000 08:01 524380                     /usr/local/lib/libcoinhsl.so.1.3.1
2b683cd7a000-2b683cf0d000 r-xp 00000000 08:01 524385                     /usr/local/lib/libcoinmumps.so.1.4.0
2b683cf0d000-2b683d10c000 ---p 00193000 08:01 524385                     /usr/local/lib/libcoinmumps.so.1.4.0
2b683d10c000-2b683d10f000 rw-p 00192000 08:01 524385                     /usr/local/lib/libcoinmumps.so.1.4.0
2b683d10f000-2b683d112000 rw-p 00000000 00:00 0 
2b683d112000-2b683d15b000 r-xp 00000000 08:01 7709399                    /usr/local/lib/libcoinmetis.so.1.2.1
2b683d15b000-2b683d35a000 ---p 00049000 08:01 7709399                    /usr/local/lib/libcoinmetis.so.1.2.1
2b683d35a000-2b683d35b000 rw-p 00048000 08:01 7709399                    /usr/local/lib/libcoinmetis.so.1.2.1
2b683d35b000-2b683dc64000 r-xp 00000000 08:01 7848705                    /usr/lib/atlas-base/atlas/liblapack.so.3gf.0
2b683dc64000-2b683de63000 ---p 00909000 08:01 7848705                    /usr/lib/atlas-base/atlas/liblapack.so.3gf.0
2b683de63000-2b683de68000 rw-p 00908000 08:01 7848705                    /usr/lib/atlas-base/atlas/liblapack.so.3gf.0
2b683de68000-2b683df75000 rw-p 00000000 00:00 0 
2b683df75000-2b683e28d000 r-xp 00000000 08:01 7848712                    /usr/lib/atlas-base/atlas/libblas.so.3gf.0
2b683e28d000-2b683e48d000 ---p 00318000 08:01 7848712                    /usr/lib/atlas-base/atlas/libblas.so.3gf.0
2b683e48d000-2b683e495000 rw-p 00318000 08:01 7848712                    /usr/lib/atlas-base/atlas/libblas.so.3gf.0
2b683e495000-2b683e78c000 r-xp 00000000 08:01 1966940                    /opt/knitro-7.0.0-z/lib/libknitro.so.7.0.0
2b683e78c000-2b683e88c000 ---p 002f7000 08:01 1966940                    /opt/knitro-7.0.0-z/lib/libknitro.so.7.0.0
2b683e88c000-2b683e895000 rw-p 002f7000 08:01 1966940                    /opt/knitro-7.0.0-z/lib/libknitro.so.7.0.0
2b683e895000-2b683ea8d000 r-xp 00000000 08:01 2393547                    /opt/worhp/lib/libworhp.so.1.0.0
2b683ea8d000-2b683ec8c000 ---p 001f8000 08:01 2393547                    /opt/worhp/lib/libworhp.so.1.0.0
2b683ec8c000-2b683eca4000 rw-p 001f7000 08:01 2393547                    /opt/worhp/lib/libworhp.so.1.0.0
2b683eca4000-2b683eca6000 rw-p 00000000 00:00 0 
2b683eca6000-2b683eded000 r-xp 00000000 08:01 7694335                    /usr/lib/libxml2.so.2.7.8
2b683eded000-2b683efec000 ---p 00147000 08:01 7694335                    /usr/lib/libxml2.so.2.7.8
2b683efec000-2b683eff5000 rw-p 00146000 08:01 7694335                    /usr/lib/libxml2.so.2.7.8
2b683eff5000-2b683eff7000 rw-p 00000000 00:00 0 
2b683eff7000-2b683f0e2000 r-xp 00000000 08:01 7972393                    /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.16
2b683f0e2000-2b683f2e2000 ---p 000eb000 08:01 7972393                    /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.16
2b683f2e2000-2b683f2ea000 r--p 000eb000 08:01 7972393                    /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.16
2b683f2ea000-2b683f2ec000 rw-p 000f3000 08:01 7972393                    /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.16
2b683f2ec000-2b683f301000 rw-p 00000000 00:00 0 
2b683f301000-2b683f30e000 r-xp 00000000 08:01 7972380                    /usr/lib/x86_64-linux-gnu/libgomp.so.1.0.0
2b683f30e000-2b683f50d000 ---p 0000d000 08:01 7972380                    /usr/lib/x86_64-linux-gnu/libgomp.so.1.0.0
2b683f50d000-2b683f50e000 rw-p 0000c000 08:01 7972380                    /usr/lib/x86_64-linux-gnu/libgomp.so.1.0.0
2b683f50e000-2b683f523000 r-xp 00000000 08:01 4415517                    /lib/x86_64-linux-gnu/libgcc_s.so.1
2b683f523000-2b683f723000 ---p 00015000 08:01 4415517                    /lib/x86_64-linux-gnu/libgcc_s.so.1
2b683f723000-2b683f724000 rw-p 00015000 08:01 4415517                    /lib/x86_64-linux-gnu/libgcc_s.so.1
2b683f724000-2b683f75f000 r-xp 00000000 08:01 7697996                    /usr/lib/libmumps_common_seq-4.9.2.so
2b683f75f000-2b683f760000 rw-p 0003b000 08:01 7697996                    /usr/lib/libmumps_common_seq-4.9.2.so
2b683f760000-2b683f761000 rw-p 00000000 00:00 0 
2b683f761000-2b683f776000 r-xp 00000000 08:01 3088386                    /usr/lib/libpord_seq-4.9.2.so
2b683f776000-2b683f777000 rw-p 00014000 08:01 3088386                    /usr/lib/libpord_seq-4.9.2.so
2b683f777000-2b683f77f000 r-xp 00000000 08:01 7698296                    /usr/lib/libmpiseq_seq-4.9.2.so
2b683f77f000-2b683f780000 rw-p 00007000 08:01 7698296                    /usr/lib/libmpiseq_seq-4.9.2.so
2b683f780000-2b683f896000 r-xp 00000000 08:01 7972385                    /usr/lib/x86_64-linux-gnu/libgfortran.so.3.0.0
2b683f896000-2b683fa95000 ---p 00116000 08:01 7972385                    /usr/lib/x86_64-linux-gnu/libgfortran.so.3.0.0
2b683fa95000-2b683fa97000 rw-p 00115000 08:01 7972385                    /usr/lib/x86_64-linux-gnu/libgfortran.so.3.0.0
2b683fa97000-2b683fa98000 rw-p 00000000 00:00 0 
2b683fa98000-2b683facd000 r-xp 00000000 08:01 7972389                    /usr/lib/x86_64-linux-gnu/libquadmath.so.0.0.0
2b683facd000-2b683fccd000 ---p 00035000 08:01 7972389                    /usr/lib/x86_64-linux-gnu/libquadmath.so.0.0.0
2b683fccd000-2b683fcce000 rw-p 00035000 08:01 7972389                    /usr/lib/x86_64-linux-gnu/libquadmath.so.0.0.0
2b683fcce000-2b683fccf000 r-xp 00000000 08:01 2712815                    /opt/wsmp/wsmp-Linux64-GNU/lib/libwsmp64.so
2b683fccf000-2b683fece000 ---p 00001000 08:01 2712815                    /opt/wsmp/wsmp-Linux64-GNU/lib/libwsmp64.so
2b683fece000-2b683fecf000 rw-p 00000000 08:01 2712815                    /opt/wsmp/wsmp-Linux64-GNU/lib/libwsmp64.so
2b683fecf000-2b683fed6000 r-xp 00000000 08:01 4415511                    /lib/x86_64-linux-gnu/librt-2.13.so
2b683fed6000-2b68400d5000 ---p 00007000 08:01 4415511                    /lib/x86_64-linux-gnu/librt-2.13.so
2b68400d5000-2b68400d6000 r--p 00006000 08:01 4415511                    /lib/x86_64-linux-gnu/librt-2.13.so
2b68400d6000-2b68400d7000 rw-p 00007000 08:01 4415511                    /lib/x86_64-linux-gnu/librt-2.13.so
2b68400d7000-2b68401cd000 r-xp 00000000 08:03 5964895                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/multiarray.so
2b68401cd000-2b68403cc000 ---p 000f6000 08:03 5964895                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/multiarray.so
2b68403cc000-2b68403db000 rw-p 000f5000 08:03 5964895                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/multiarray.so
2b68403db000-2b68403dc000 rw-p 00000000 00:00 0 
2b68403dc000-2b6840430000 r-xp 00000000 08:03 5964885                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/umath.so
2b6840430000-2b684062f000 ---p 00054000 08:03 5964885                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/umath.so
2b684062f000-2b6840634000 rw-p 00053000 08:03 5964885                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/umath.so
2b6840634000-2b6840636000 rw-p 00000000 00:00 0 
2b6840636000-2b684064e000 r-xp 00000000 08:03 5964899                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/_sort.so
2b684064e000-2b684084d000 ---p 00018000 08:03 5964899                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/_sort.so
2b684084d000-2b684084e000 rw-p 00017000 08:03 5964899                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/_sort.so
2b684084e000-2b6840857000 r-xp 00000000 08:03 5964881                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/_dotblas.so
2b6840857000-2b6840a57000 ---p 00009000 08:03 5964881                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/_dotblas.so
2b6840a57000-2b6840a58000 rw-p 00009000 08:03 5964881                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/_dotblas.so
2b6840a7b000-2b6840d5d000 r-xp 00000000 08:01 7848714                    /usr/lib/atlas-base/libatlas.so.3gf.0
2b6840d5d000-2b6840f5d000 ---p 002e2000 08:01 7848714                    /usr/lib/atlas-base/libatlas.so.3gf.0
2b6840f5d000-2b6840f65000 rw-p 002e2000 08:01 7848714                    /usr/lib/atlas-base/libatlas.so.3gf.0
2b6840f65000-2b6840f8f000 r-xp 00000000 08:03 5964894                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/scalarmath.so
2b6840f8f000-2b684118e000 ---p 0002a000 08:03 5964894                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/scalarmath.so
2b684118e000-2b6841190000 rw-p 00029000 08:03 5964894                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/scalarmath.so
2b6841190000-2b6841196000 r-xp 00000000 08:03 5964936                    /home/casadibot/env/lib/python2.6/site-packages/numpy/lib/_compiled_base.so
2b6841196000-2b6841395000 ---p 00006000 08:03 5964936                    /home/casadibot/env/lib/python2.6/site-packages/numpy/lib/_compiled_base.so
2b6841395000-2b6841396000 rw-p 00005000 08:03 5964936                    /home/casadibot/env/lib/python2.6/site-packages/numpy/lib/_compiled_base.so
2b6841396000-2b68413b7000 r-xp 00000000 08:03 5964990                    /home/casadibot/env/lib/python2.6/site-packages/numpy/linalg/lapack_lite.so
2b68413b7000-2b68415b7000 ---p 00021000 08:03 5964990                    /home/casadibot/env/lib/python2.6/site-packages/numpy/linalg/lapack_lite.so
2b68415b7000-2b68415b8000 rw-p 00021000 08:03 5964990                    /home/casadibot/env/lib/python2.6/site-packages/numpy/linalg/lapack_lite.so
2b68415b8000-2b68415c1000 r-xp 00000000 08:03 5965075                    /home/casadibot/env/lib/python2.6/site-packages/numpy/fft/fftpack_lite.so
2b68415c1000-2b68417c0000 ---p 00009000 08:03 5965075                    /home/casadibot/env/lib/python2.6/site-packages/numpy/fft/fftpack_lite.so
2b68417c0000-2b68417c1000 rw-p 00008000 08:03 5965075                    /home/casadibot/env/lib/python2.6/site-packages/numpy/fft/fftpack_lite.so
2b68417c1000-2b6841803000 r-xp 00000000 08:03 5964831                    /home/casadibot/env/lib/python2.6/site-packages/numpy/random/mtrand.so
2b6841803000-2b6841a03000 ---p 00042000 08:03 5964831                    /home/casadibot/env/lib/python2.6/site-packages/numpy/random/mtrand.so
2b6841a03000-2b6841a38000 rw-p 00042000 08:03 5964831                    /home/casadibot/env/lib/python2.6/site-packages/numpy/random/mtrand.so
2b6841a38000-2b6841a39000 rw-p 00000000 00:00 0 
2b6841a39000-2b6841a55000 r-xp 00000000 08:01 7734707                    /usr/lib/python2.6/lib-dynload/_ctypes.so
2b6841a55000-2b6841c55000 ---p 0001c000 08:01 7734707                    /usr/lib/python2.6/lib-dynload/_ctypes.so
2b6841c55000-2b6841c59000 rw-p 0001c000 08:01 7734707                    /usr/lib/python2.6/lib-dynload/_ctypes.so
2b6841c59000-2b6841c5a000 rwxp 00000000 00:00 0 
2b6841c5a000-2b6841c5b000 ---p 00000000 00:00 0 
2b6841c5b000-2b6841e5b000 rwxp 00000000 00:00 0 
2b6841e5b000-2b6841e5c000 ---p 00000000 00:00 0 
2b6841e5c000-2b684205c000 rwxp 00000000 00:00 0 
2b684205c000-2b684205d000 ---p 00000000 00:00 0 
2b684205d000-2b684225d000 rwxp 00000000 00:00 0 
2b684225d000-2b684225e000 ---p 00000000 00:00 0 
2b684225e000-2b684245e000 rwxp 00000000 00:00 0 
2b684245e000-2b684245f000 ---p 00000000 00:00 0 
2b684245f000-2b684265f000 rwxp 00000000 00:00 0 
2b684265f000-2b6842660000 ---p 00000000 00:00 0 
2b6842660000-2b6842860000 rwxp 00000000 00:00 0 
2b6842860000-2b6842861000 ---p 00000000 00:00 0 
2b6842861000-2b6842a61000 rwxp 00000000 00:00 0 
2b6842a61000-2b6842a62000 ---p 00000000 00:00 0 
2b6842a62000-2b6842c62000 rwxp 00000000 00:00 0 
2b6842c62000-2b6842c63000 ---p 00000000 00:00 0 
2b6842c63000-2b6842e63000 rwxp 00000000 00:00 0 
2b6842e63000-2b6842e64000 ---p 00000000 00:00 0 
2b6842e64000-2b6843064000 rwxp 00000000 00:00 0 
2b6843064000-2b6843065000 ---p 00000000 00:00 0 
2b6843065000-2b6843265000 rwxp 00000000 00:00 0 
2b6843265000-2b6843266000 ---p 00000000 00:00 0 
2b6843266000-2b6843466000 rwxp 00000000 00:00 0 
2b6843466000-2b6843467000 ---p 00000000 00:00 0 
2b6843467000-2b6843667000 rwxp 00000000 00:00 0 
2b6843667000-2b6843668000 ---p 00000000 00:00 0 
2b6843668000-2b6843868000 rwxp 00000000 00:00 0 
2b6843868000-2b6843869000 ---p 00000000 00:00 0 
2b6843869000-2b6843a69000 rwxp 00000000 00:00 0 
2b6843a69000-2b6843a6a000 rw-p 00000000 00:00 0 
2b6844000000-2b6844021000 rw-p 00000000 00:00 0 
2b6844021000-2b6848000000 ---p 00000000 00:00 0 
7fffed6b9000-7fffed6eb000 rwxp 00000000 00:00 0                          [stack]
7fffed6eb000-7fffed6ed000 rw-p 00000000 00:00 0 
7fffed72e000-7fffed72f000 r-xp 00000000 00:00 0                          [vdso]
ffffffffff600000-ffffffffff601000 r-xp 00000000 00:00 0                  [vsyscall]

==============================
04. ssym.py
05. jacSparsity.py
06. generateCode.py
07. SXFunction_constr_py.py
08. symbolicsubstitution.py
09. countNodes.py
10. tolerance.py
11. simulator.py
12. controlsimulator.py
13. monodromy.py
14. idas.py
15. jacobian.py
16. createParent.py
17. mapping.py
18. veccat.py
19. limitPrinting.py
20. printme.py
21. dotdraw.py
22. callback.py
23. KinsolSolver.py
24. exacthessian.py
25. ipopt.py
26. LinearSolver.py
27. minmax.py
28. minmax.py
Ran 28 tests, 1 fails.
make: *** [examples_indoc_py] Error 1

