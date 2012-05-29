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
{'task_starttime': (2.0246952772140503e-06, 5.2060931921005249e-07, 1.5790574252605438e-06, 9.3970447778701782e-07, 9.9821947515010834e-05, 1.3387762010097504e-06, 0.0, 0.002252527978271246, 8.9395791292190552e-05, 5.1874667406082153e-07, 8.6319632828235626e-05, 9.42964106798172e-07), 'num_threads': 16, 'max_threads': 16, 'task_order': (0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0), 'task_allocation': (0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11), 'task_endtime': (1.544474849011749, 1.5316954478621483, 0.78256159601733088, 1.5350961587391794, 1.5445327367633581, 0.77239239262416959, 1.5411745249293745, 1.0716251758858562, 1.2615203866735101, 1.5320198270492256, 1.5453096898272634, 1.5350501700304449), 'task_cputime': (1.5444728243164718, 1.5316949272528291, 0.78256001695990562, 1.5350952190347016, 1.5444329148158431, 0.77239105384796858, 1.5411745249293745, 1.0693726479075849, 1.2614309908822179, 1.5320193083025515, 1.5452233701944351, 1.5350492270663381)}

*** glibc detected *** python: free(): corrupted unsorted chunks: 0x00000000036bcd10 ***
======= Backtrace: =========
/lib/x86_64-linux-gnu/libc.so.6(+0x72606)[0x2b11dee3e606]
/lib/x86_64-linux-gnu/libc.so.6(cfree+0x6c)[0x2b11dee4333c]
/home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so(_ZSt8_DestroyIPN6CasADi10FunctionIOEEvT_S3_+0x141)[0x2b11dfa59881]
/home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so(_ZN6CasADi10FXInternalD1Ev+0x16c)[0x2b11dfc6fa8c]
/home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so(_ZN6CasADi18MXFunctionInternalD0Ev+0x9)[0x2b11dfc9bec9]
/home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so(_ZN6CasADi12SharedObject10count_downEv+0x20)[0x2b11dfbdb780]
/home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so(+0x15a0e3)[0x2b11df6ac0e3]
python[0x41ed89]
python(PyObject_CallFunctionObjArgs+0xae)[0x4244ee]
/home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so(+0x1674f5)[0x2b11df6b94f5]
python[0x44d587]
python[0x469890]
python[0x44c1f7]
python(PyDict_SetItem+0x6b)[0x44ebbb]
python(_PyModule_Clear+0x11a)[0x45088a]
python(PyImport_Cleanup+0x174)[0x4b45d4]
python(Py_Finalize+0xff)[0x4c196f]
python(Py_Main+0x44a)[0x41a8aa]
/lib/x86_64-linux-gnu/libc.so.6(__libc_start_main+0xfd)[0x2b11dedeaead]
python[0x41a081]
======= Memory map: ========
00400000-00621000 r-xp 00000000 08:03 5955622                            /home/casadibot/env/bin/python
00821000-00883000 rw-p 00221000 08:03 5955622                            /home/casadibot/env/bin/python
00883000-00892000 rw-p 00000000 00:00 0 
020f1000-0b53d000 rw-p 00000000 00:00 0                                  [heap]
2b11ddad3000-2b11ddaf2000 r-xp 00000000 08:01 4415501                    /lib/x86_64-linux-gnu/ld-2.13.so
2b11ddaf2000-2b11ddb76000 rw-p 00000000 00:00 0 
2b11ddba8000-2b11ddca4000 rw-p 00000000 00:00 0 
2b11ddcf2000-2b11ddcf3000 r--p 0001f000 08:01 4415501                    /lib/x86_64-linux-gnu/ld-2.13.so
2b11ddcf3000-2b11ddcf4000 rw-p 00020000 08:01 4415501                    /lib/x86_64-linux-gnu/ld-2.13.so
2b11ddcf4000-2b11ddcf5000 rw-p 00000000 00:00 0 
2b11ddcf5000-2b11ddd0c000 r-xp 00000000 08:01 4415497                    /lib/x86_64-linux-gnu/libpthread-2.13.so
2b11ddd0c000-2b11ddf0b000 ---p 00017000 08:01 4415497                    /lib/x86_64-linux-gnu/libpthread-2.13.so
2b11ddf0b000-2b11ddf0c000 r--p 00016000 08:01 4415497                    /lib/x86_64-linux-gnu/libpthread-2.13.so
2b11ddf0c000-2b11ddf0d000 rw-p 00017000 08:01 4415497                    /lib/x86_64-linux-gnu/libpthread-2.13.so
2b11ddf0d000-2b11ddf12000 rw-p 00000000 00:00 0 
2b11ddf12000-2b11ddf14000 r-xp 00000000 08:01 4415502                    /lib/x86_64-linux-gnu/libdl-2.13.so
2b11ddf14000-2b11de114000 ---p 00002000 08:01 4415502                    /lib/x86_64-linux-gnu/libdl-2.13.so
2b11de114000-2b11de115000 r--p 00002000 08:01 4415502                    /lib/x86_64-linux-gnu/libdl-2.13.so
2b11de115000-2b11de116000 rw-p 00003000 08:01 4415502                    /lib/x86_64-linux-gnu/libdl-2.13.so
2b11de116000-2b11de118000 r-xp 00000000 08:01 4415503                    /lib/x86_64-linux-gnu/libutil-2.13.so
2b11de118000-2b11de317000 ---p 00002000 08:01 4415503                    /lib/x86_64-linux-gnu/libutil-2.13.so
2b11de317000-2b11de318000 r--p 00001000 08:01 4415503                    /lib/x86_64-linux-gnu/libutil-2.13.so
2b11de318000-2b11de319000 rw-p 00002000 08:01 4415503                    /lib/x86_64-linux-gnu/libutil-2.13.so
2b11de319000-2b11de364000 r-xp 00000000 08:01 7694460                    /usr/lib/libssl.so.1.0.0
2b11de364000-2b11de563000 ---p 0004b000 08:01 7694460                    /usr/lib/libssl.so.1.0.0
2b11de563000-2b11de56b000 rw-p 0004a000 08:01 7694460                    /usr/lib/libssl.so.1.0.0
2b11de56b000-2b11de56c000 rw-p 00000000 00:00 0 
2b11de56c000-2b11de709000 r-xp 00000000 08:01 7692959                    /usr/lib/libcrypto.so.1.0.0
2b11de709000-2b11de908000 ---p 0019d000 08:01 7692959                    /usr/lib/libcrypto.so.1.0.0
2b11de908000-2b11de92e000 rw-p 0019c000 08:01 7692959                    /usr/lib/libcrypto.so.1.0.0
2b11de92e000-2b11de932000 rw-p 00000000 00:00 0 
2b11de932000-2b11de949000 r-xp 00000000 08:01 7694447                    /usr/lib/libz.so.1.2.3.4
2b11de949000-2b11deb48000 ---p 00017000 08:01 7694447                    /usr/lib/libz.so.1.2.3.4
2b11deb48000-2b11deb49000 rw-p 00016000 08:01 7694447                    /usr/lib/libz.so.1.2.3.4
2b11deb49000-2b11debca000 r-xp 00000000 08:01 4415499                    /lib/x86_64-linux-gnu/libm-2.13.so
2b11debca000-2b11dedc9000 ---p 00081000 08:01 4415499                    /lib/x86_64-linux-gnu/libm-2.13.so
2b11dedc9000-2b11dedca000 r--p 00080000 08:01 4415499                    /lib/x86_64-linux-gnu/libm-2.13.so
2b11dedca000-2b11dedcb000 rw-p 00081000 08:01 4415499                    /lib/x86_64-linux-gnu/libm-2.13.so
2b11dedcb000-2b11dedcc000 rw-p 00000000 00:00 0 
2b11dedcc000-2b11def46000 r-xp 00000000 08:01 4415492                    /lib/x86_64-linux-gnu/libc-2.13.so
2b11def46000-2b11df146000 ---p 0017a000 08:01 4415492                    /lib/x86_64-linux-gnu/libc-2.13.so
2b11df146000-2b11df14a000 r--p 0017a000 08:01 4415492                    /lib/x86_64-linux-gnu/libc-2.13.so
2b11df14a000-2b11df14b000 rw-p 0017e000 08:01 4415492                    /lib/x86_64-linux-gnu/libc-2.13.so
2b11df14b000-2b11df152000 rw-p 00000000 00:00 0 
2b11df152000-2b11df2c9000 r--p 00000000 08:01 7708714                    /usr/lib/locale/locale-archive
2b11df2ca000-2b11df552000 rw-p 00000000 00:00 0 
2b11df552000-2b11dff78000 r-xp 00000000 08:03 7062875                    /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so
2b11dff78000-2b11e0177000 ---p 00a26000 08:03 7062875                    /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so
2b11e0177000-2b11e01b1000 rw-p 00a25000 08:03 7062875                    /home/casadibot/slaves/trunktesterbot/full/source/build/swig/python/casadi/_casadi.so
2b11e01b1000-2b11e01b3000 rw-p 00000000 00:00 0 
2b11e01d6000-2b11e041c000 r-xp 00000000 08:01 7694251                    /usr/lib/libpython2.6.so.1.0
2b11e041c000-2b11e061c000 ---p 00246000 08:01 7694251                    /usr/lib/libpython2.6.so.1.0
2b11e061c000-2b11e0680000 rw-p 00246000 08:01 7694251                    /usr/lib/libpython2.6.so.1.0
2b11e0680000-2b11e068f000 rw-p 00000000 00:00 0 
2b11e068f000-2b11e06a7000 r-xp 00000000 08:01 8151087                    /usr/lib/openmpi/lib/libmpi_cxx.so.0.0.1
2b11e06a7000-2b11e08a6000 ---p 00018000 08:01 8151087                    /usr/lib/openmpi/lib/libmpi_cxx.so.0.0.1
2b11e08a6000-2b11e08a9000 rw-p 00017000 08:01 8151087                    /usr/lib/openmpi/lib/libmpi_cxx.so.0.0.1
2b11e08a9000-2b11e0940000 r-xp 00000000 08:01 8151086                    /usr/lib/openmpi/lib/libmpi.so.0.0.2
2b11e0940000-2b11e0b40000 ---p 00097000 08:01 8151086                    /usr/lib/openmpi/lib/libmpi.so.0.0.2
2b11e0b40000-2b11e0b52000 rw-p 00097000 08:01 8151086                    /usr/lib/openmpi/lib/libmpi.so.0.0.2
2b11e0b52000-2b11e0b5c000 rw-p 00000000 00:00 0 
2b11e0b5c000-2b11e0ba7000 r-xp 00000000 08:01 8151094                    /usr/lib/openmpi/lib/libopen-rte.so.0.0.0
2b11e0ba7000-2b11e0da6000 ---p 0004b000 08:01 8151094                    /usr/lib/openmpi/lib/libopen-rte.so.0.0.0
2b11e0da6000-2b11e0da9000 rw-p 0004a000 08:01 8151094                    /usr/lib/openmpi/lib/libopen-rte.so.0.0.0
2b11e0da9000-2b11e0dab000 rw-p 00000000 00:00 0 
2b11e0dab000-2b11e0dfd000 r-xp 00000000 08:01 8151093                    /usr/lib/openmpi/lib/libopen-pal.so.0.0.0
2b11e0dfd000-2b11e0ffc000 ---p 00052000 08:01 8151093                    /usr/lib/openmpi/lib/libopen-pal.so.0.0.0
2b11e0ffc000-2b11e0fff000 rw-p 00051000 08:01 8151093                    /usr/lib/openmpi/lib/libopen-pal.so.0.0.0
2b11e0fff000-2b11e1002000 rw-p 00000000 00:00 0 
2b11e1002000-2b11e1017000 r-xp 00000000 08:01 4415510                    /lib/x86_64-linux-gnu/libnsl-2.13.so
2b11e1017000-2b11e1216000 ---p 00015000 08:01 4415510                    /lib/x86_64-linux-gnu/libnsl-2.13.so
2b11e1216000-2b11e1217000 r--p 00014000 08:01 4415510                    /lib/x86_64-linux-gnu/libnsl-2.13.so
2b11e1217000-2b11e1218000 rw-p 00015000 08:01 4415510                    /lib/x86_64-linux-gnu/libnsl-2.13.so
2b11e1218000-2b11e121a000 rw-p 00000000 00:00 0 
2b11e121a000-2b11e188a000 r-xp 00000000 08:01 524390                     /usr/local/lib/libipopt.so.1.8.1
2b11e188a000-2b11e1a8a000 ---p 00670000 08:01 524390                     /usr/local/lib/libipopt.so.1.8.1
2b11e1a8a000-2b11e1b57000 rw-p 00670000 08:01 524390                     /usr/local/lib/libipopt.so.1.8.1
2b11e1b57000-2b11e1d33000 rw-p 00000000 00:00 0 
2b11e1d33000-2b11e1e54000 r-xp 00000000 08:01 2697829                    /usr/lib/libdmumps_seq-4.9.2.so
2b11e1e54000-2b11e1e56000 rw-p 00120000 08:01 2697829                    /usr/lib/libdmumps_seq-4.9.2.so
2b11e1e56000-2b11e1e58000 rw-p 00000000 00:00 0 
2b11e1e58000-2b11e1e95000 r-xp 00000000 08:01 524380                     /usr/local/lib/libcoinhsl.so.1.3.1
2b11e1e95000-2b11e2094000 ---p 0003d000 08:01 524380                     /usr/local/lib/libcoinhsl.so.1.3.1
2b11e2094000-2b11e2095000 rw-p 0003c000 08:01 524380                     /usr/local/lib/libcoinhsl.so.1.3.1
2b11e2095000-2b11e2228000 r-xp 00000000 08:01 524385                     /usr/local/lib/libcoinmumps.so.1.4.0
2b11e2228000-2b11e2427000 ---p 00193000 08:01 524385                     /usr/local/lib/libcoinmumps.so.1.4.0
2b11e2427000-2b11e242a000 rw-p 00192000 08:01 524385                     /usr/local/lib/libcoinmumps.so.1.4.0
2b11e242a000-2b11e242d000 rw-p 00000000 00:00 0 
2b11e242d000-2b11e2476000 r-xp 00000000 08:01 7709399                    /usr/local/lib/libcoinmetis.so.1.2.1
2b11e2476000-2b11e2675000 ---p 00049000 08:01 7709399                    /usr/local/lib/libcoinmetis.so.1.2.1
2b11e2675000-2b11e2676000 rw-p 00048000 08:01 7709399                    /usr/local/lib/libcoinmetis.so.1.2.1
2b11e2676000-2b11e2f7f000 r-xp 00000000 08:01 7848705                    /usr/lib/atlas-base/atlas/liblapack.so.3gf.0
2b11e2f7f000-2b11e317e000 ---p 00909000 08:01 7848705                    /usr/lib/atlas-base/atlas/liblapack.so.3gf.0
2b11e317e000-2b11e3183000 rw-p 00908000 08:01 7848705                    /usr/lib/atlas-base/atlas/liblapack.so.3gf.0
2b11e3183000-2b11e3290000 rw-p 00000000 00:00 0 
2b11e3290000-2b11e35a8000 r-xp 00000000 08:01 7848712                    /usr/lib/atlas-base/atlas/libblas.so.3gf.0
2b11e35a8000-2b11e37a8000 ---p 00318000 08:01 7848712                    /usr/lib/atlas-base/atlas/libblas.so.3gf.0
2b11e37a8000-2b11e37b0000 rw-p 00318000 08:01 7848712                    /usr/lib/atlas-base/atlas/libblas.so.3gf.0
2b11e37b0000-2b11e3aa7000 r-xp 00000000 08:01 1966940                    /opt/knitro-7.0.0-z/lib/libknitro.so.7.0.0
2b11e3aa7000-2b11e3ba7000 ---p 002f7000 08:01 1966940                    /opt/knitro-7.0.0-z/lib/libknitro.so.7.0.0
2b11e3ba7000-2b11e3bb0000 rw-p 002f7000 08:01 1966940                    /opt/knitro-7.0.0-z/lib/libknitro.so.7.0.0
2b11e3bb0000-2b11e3da8000 r-xp 00000000 08:01 2393547                    /opt/worhp/lib/libworhp.so.1.0.0
2b11e3da8000-2b11e3fa7000 ---p 001f8000 08:01 2393547                    /opt/worhp/lib/libworhp.so.1.0.0
2b11e3fa7000-2b11e3fbf000 rw-p 001f7000 08:01 2393547                    /opt/worhp/lib/libworhp.so.1.0.0
2b11e3fbf000-2b11e3fc1000 rw-p 00000000 00:00 0 
2b11e3fc1000-2b11e4108000 r-xp 00000000 08:01 7694335                    /usr/lib/libxml2.so.2.7.8
2b11e4108000-2b11e4307000 ---p 00147000 08:01 7694335                    /usr/lib/libxml2.so.2.7.8
2b11e4307000-2b11e4310000 rw-p 00146000 08:01 7694335                    /usr/lib/libxml2.so.2.7.8
2b11e4310000-2b11e4312000 rw-p 00000000 00:00 0 
2b11e4312000-2b11e43fd000 r-xp 00000000 08:01 7972393                    /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.16
2b11e43fd000-2b11e45fd000 ---p 000eb000 08:01 7972393                    /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.16
2b11e45fd000-2b11e4605000 r--p 000eb000 08:01 7972393                    /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.16
2b11e4605000-2b11e4607000 rw-p 000f3000 08:01 7972393                    /usr/lib/x86_64-linux-gnu/libstdc++.so.6.0.16
2b11e4607000-2b11e461c000 rw-p 00000000 00:00 0 
2b11e461c000-2b11e4629000 r-xp 00000000 08:01 7972380                    /usr/lib/x86_64-linux-gnu/libgomp.so.1.0.0
2b11e4629000-2b11e4828000 ---p 0000d000 08:01 7972380                    /usr/lib/x86_64-linux-gnu/libgomp.so.1.0.0
2b11e4828000-2b11e4829000 rw-p 0000c000 08:01 7972380                    /usr/lib/x86_64-linux-gnu/libgomp.so.1.0.0
2b11e4829000-2b11e483e000 r-xp 00000000 08:01 4415517                    /lib/x86_64-linux-gnu/libgcc_s.so.1
2b11e483e000-2b11e4a3e000 ---p 00015000 08:01 4415517                    /lib/x86_64-linux-gnu/libgcc_s.so.1
2b11e4a3e000-2b11e4a3f000 rw-p 00015000 08:01 4415517                    /lib/x86_64-linux-gnu/libgcc_s.so.1
2b11e4a3f000-2b11e4a7a000 r-xp 00000000 08:01 7697996                    /usr/lib/libmumps_common_seq-4.9.2.so
2b11e4a7a000-2b11e4a7b000 rw-p 0003b000 08:01 7697996                    /usr/lib/libmumps_common_seq-4.9.2.so
2b11e4a7b000-2b11e4a7c000 rw-p 00000000 00:00 0 
2b11e4a7c000-2b11e4a91000 r-xp 00000000 08:01 3088386                    /usr/lib/libpord_seq-4.9.2.so
2b11e4a91000-2b11e4a92000 rw-p 00014000 08:01 3088386                    /usr/lib/libpord_seq-4.9.2.so
2b11e4a92000-2b11e4a9a000 r-xp 00000000 08:01 7698296                    /usr/lib/libmpiseq_seq-4.9.2.so
2b11e4a9a000-2b11e4a9b000 rw-p 00007000 08:01 7698296                    /usr/lib/libmpiseq_seq-4.9.2.so
2b11e4a9b000-2b11e4bb1000 r-xp 00000000 08:01 7972385                    /usr/lib/x86_64-linux-gnu/libgfortran.so.3.0.0
2b11e4bb1000-2b11e4db0000 ---p 00116000 08:01 7972385                    /usr/lib/x86_64-linux-gnu/libgfortran.so.3.0.0
2b11e4db0000-2b11e4db2000 rw-p 00115000 08:01 7972385                    /usr/lib/x86_64-linux-gnu/libgfortran.so.3.0.0
2b11e4db2000-2b11e4db3000 rw-p 00000000 00:00 0 
2b11e4db3000-2b11e4de8000 r-xp 00000000 08:01 7972389                    /usr/lib/x86_64-linux-gnu/libquadmath.so.0.0.0
2b11e4de8000-2b11e4fe8000 ---p 00035000 08:01 7972389                    /usr/lib/x86_64-linux-gnu/libquadmath.so.0.0.0
2b11e4fe8000-2b11e4fe9000 rw-p 00035000 08:01 7972389                    /usr/lib/x86_64-linux-gnu/libquadmath.so.0.0.0
2b11e4fe9000-2b11e4fea000 r-xp 00000000 08:01 2712815                    /opt/wsmp/wsmp-Linux64-GNU/lib/libwsmp64.so
2b11e4fea000-2b11e51e9000 ---p 00001000 08:01 2712815                    /opt/wsmp/wsmp-Linux64-GNU/lib/libwsmp64.so
2b11e51e9000-2b11e51ea000 rw-p 00000000 08:01 2712815                    /opt/wsmp/wsmp-Linux64-GNU/lib/libwsmp64.so
2b11e51ea000-2b11e51f1000 r-xp 00000000 08:01 4415511                    /lib/x86_64-linux-gnu/librt-2.13.so
2b11e51f1000-2b11e53f0000 ---p 00007000 08:01 4415511                    /lib/x86_64-linux-gnu/librt-2.13.so
2b11e53f0000-2b11e53f1000 r--p 00006000 08:01 4415511                    /lib/x86_64-linux-gnu/librt-2.13.so
2b11e53f1000-2b11e53f2000 rw-p 00007000 08:01 4415511                    /lib/x86_64-linux-gnu/librt-2.13.so
2b11e53f2000-2b11e54e8000 r-xp 00000000 08:03 5964895                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/multiarray.so
2b11e54e8000-2b11e56e7000 ---p 000f6000 08:03 5964895                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/multiarray.so
2b11e56e7000-2b11e56f6000 rw-p 000f5000 08:03 5964895                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/multiarray.so
2b11e56f6000-2b11e56f7000 rw-p 00000000 00:00 0 
2b11e56f7000-2b11e574b000 r-xp 00000000 08:03 5964885                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/umath.so
2b11e574b000-2b11e594a000 ---p 00054000 08:03 5964885                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/umath.so
2b11e594a000-2b11e594f000 rw-p 00053000 08:03 5964885                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/umath.so
2b11e594f000-2b11e5951000 rw-p 00000000 00:00 0 
2b11e5951000-2b11e5969000 r-xp 00000000 08:03 5964899                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/_sort.so
2b11e5969000-2b11e5b68000 ---p 00018000 08:03 5964899                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/_sort.so
2b11e5b68000-2b11e5b69000 rw-p 00017000 08:03 5964899                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/_sort.so
2b11e5b69000-2b11e5b72000 r-xp 00000000 08:03 5964881                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/_dotblas.so
2b11e5b72000-2b11e5d72000 ---p 00009000 08:03 5964881                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/_dotblas.so
2b11e5d72000-2b11e5d73000 rw-p 00009000 08:03 5964881                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/_dotblas.so
2b11e5d96000-2b11e6078000 r-xp 00000000 08:01 7848714                    /usr/lib/atlas-base/libatlas.so.3gf.0
2b11e6078000-2b11e6278000 ---p 002e2000 08:01 7848714                    /usr/lib/atlas-base/libatlas.so.3gf.0
2b11e6278000-2b11e6280000 rw-p 002e2000 08:01 7848714                    /usr/lib/atlas-base/libatlas.so.3gf.0
2b11e6280000-2b11e62aa000 r-xp 00000000 08:03 5964894                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/scalarmath.so
2b11e62aa000-2b11e64a9000 ---p 0002a000 08:03 5964894                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/scalarmath.so
2b11e64a9000-2b11e64ab000 rw-p 00029000 08:03 5964894                    /home/casadibot/env/lib/python2.6/site-packages/numpy/core/scalarmath.so
2b11e64ab000-2b11e64b1000 r-xp 00000000 08:03 5964936                    /home/casadibot/env/lib/python2.6/site-packages/numpy/lib/_compiled_base.so
2b11e64b1000-2b11e66b0000 ---p 00006000 08:03 5964936                    /home/casadibot/env/lib/python2.6/site-packages/numpy/lib/_compiled_base.so
2b11e66b0000-2b11e66b1000 rw-p 00005000 08:03 5964936                    /home/casadibot/env/lib/python2.6/site-packages/numpy/lib/_compiled_base.so
2b11e66b1000-2b11e66d2000 r-xp 00000000 08:03 5964990                    /home/casadibot/env/lib/python2.6/site-packages/numpy/linalg/lapack_lite.so
2b11e66d2000-2b11e68d2000 ---p 00021000 08:03 5964990                    /home/casadibot/env/lib/python2.6/site-packages/numpy/linalg/lapack_lite.so
2b11e68d2000-2b11e68d3000 rw-p 00021000 08:03 5964990                    /home/casadibot/env/lib/python2.6/site-packages/numpy/linalg/lapack_lite.so
2b11e68d3000-2b11e68dc000 r-xp 00000000 08:03 5965075                    /home/casadibot/env/lib/python2.6/site-packages/numpy/fft/fftpack_lite.so
2b11e68dc000-2b11e6adb000 ---p 00009000 08:03 5965075                    /home/casadibot/env/lib/python2.6/site-packages/numpy/fft/fftpack_lite.so
2b11e6adb000-2b11e6adc000 rw-p 00008000 08:03 5965075                    /home/casadibot/env/lib/python2.6/site-packages/numpy/fft/fftpack_lite.so
2b11e6adc000-2b11e6b1e000 r-xp 00000000 08:03 5964831                    /home/casadibot/env/lib/python2.6/site-packages/numpy/random/mtrand.so
2b11e6b1e000-2b11e6d1e000 ---p 00042000 08:03 5964831                    /home/casadibot/env/lib/python2.6/site-packages/numpy/random/mtrand.so
2b11e6d1e000-2b11e6d53000 rw-p 00042000 08:03 5964831                    /home/casadibot/env/lib/python2.6/site-packages/numpy/random/mtrand.so
2b11e6d53000-2b11e6d54000 rw-p 00000000 00:00 0 
2b11e6d54000-2b11e6d70000 r-xp 00000000 08:01 7734707                    /usr/lib/python2.6/lib-dynload/_ctypes.so
2b11e6d70000-2b11e6f70000 ---p 0001c000 08:01 7734707                    /usr/lib/python2.6/lib-dynload/_ctypes.so
2b11e6f70000-2b11e6f74000 rw-p 0001c000 08:01 7734707                    /usr/lib/python2.6/lib-dynload/_ctypes.so
2b11e6f74000-2b11e6f75000 rwxp 00000000 00:00 0 
2b11e6f75000-2b11e6f76000 ---p 00000000 00:00 0 
2b11e6f76000-2b11e7176000 rwxp 00000000 00:00 0 
2b11e7176000-2b11e7177000 ---p 00000000 00:00 0 
2b11e7177000-2b11e7377000 rwxp 00000000 00:00 0 
2b11e7377000-2b11e7378000 ---p 00000000 00:00 0 
2b11e7378000-2b11e7578000 rwxp 00000000 00:00 0 
2b11e7578000-2b11e7579000 ---p 00000000 00:00 0 
2b11e7579000-2b11e7779000 rwxp 00000000 00:00 0 
2b11e7779000-2b11e777a000 ---p 00000000 00:00 0 
2b11e777a000-2b11e797a000 rwxp 00000000 00:00 0 
2b11e797a000-2b11e797b000 ---p 00000000 00:00 0 
2b11e797b000-2b11e7b7b000 rwxp 00000000 00:00 0 
2b11e7b7b000-2b11e7b7c000 ---p 00000000 00:00 0 
2b11e7b7c000-2b11e7d7c000 rwxp 00000000 00:00 0 
2b11e7d7c000-2b11e7d7d000 ---p 00000000 00:00 0 
2b11e7d7d000-2b11e7f7d000 rwxp 00000000 00:00 0 
2b11e7f7d000-2b11e7f7e000 ---p 00000000 00:00 0 
2b11e7f7e000-2b11e817e000 rwxp 00000000 00:00 0 
2b11e817e000-2b11e817f000 ---p 00000000 00:00 0 
2b11e817f000-2b11e837f000 rwxp 00000000 00:00 0 
2b11e837f000-2b11e8380000 ---p 00000000 00:00 0 
2b11e8380000-2b11e8580000 rwxp 00000000 00:00 0 
2b11e8580000-2b11e8581000 ---p 00000000 00:00 0 
2b11e8581000-2b11e8781000 rwxp 00000000 00:00 0 
2b11e8781000-2b11e8782000 ---p 00000000 00:00 0 
2b11e8782000-2b11e8982000 rwxp 00000000 00:00 0 
2b11e8982000-2b11e8983000 ---p 00000000 00:00 0 
2b11e8983000-2b11e8b83000 rwxp 00000000 00:00 0 
2b11e8b83000-2b11e8b84000 ---p 00000000 00:00 0 
2b11e8b84000-2b11e8d84000 rwxp 00000000 00:00 0 
2b11e8d84000-2b11e8d85000 rw-p 00000000 00:00 0 
2b11ec000000-2b11ec021000 rw-p 00000000 00:00 0 
2b11ec021000-2b11f0000000 ---p 00000000 00:00 0 
7fff914a5000-7fff914d7000 rwxp 00000000 00:00 0                          [stack]
7fff914d7000-7fff914d9000 rw-p 00000000 00:00 0 
7fff915ff000-7fff91600000 r-xp 00000000 00:00 0                          [vdso]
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

```