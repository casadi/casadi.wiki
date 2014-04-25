The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [6f4cc652dc50d9c0e63a1259cc4a3a969addb8c6](https://github.com/casadi/casadi/commit/6f4cc652dc50d9c0e63a1259cc4a3a969addb8c6), changelist f304354, 7ceaa73, 832c490, bc804aa, a31e7f3, f0022ca, ea9ec53, 249b3a6, 1d5f8f7, 358595e, c000c39, 2d0fa75, e53b968, c942cb8, 621977e, 6371277, 5d8ef8f, 4912f46, b098667, ec70c3e, 9582157, 1e90231, 79cc103, 30dd3f1, 6086b62, b7f31bc, faaa547, f124145, b4c4b83, 0fa9940, c644927, 0741561, 6f4cc65. 
 Here's the log file for step 'install_python': 
```
[  0%] Built target casadi_runtime_embedded
[ 23%] Built target casadi_core
[ 24%] Built target casadi_control
[ 24%] Built target _casadi_control
[ 25%] Built target _casadi_core
[ 25%] Built target casadi_lapack_interface
[ 25%] Built target _casadi_lapack_interface
[ 37%] Built target casadi_sundials
[ 38%] Built target casadi_sundials_interface
[ 38%] Built target _casadi_sundials_interface
[ 38%] Built target casadi_knitro_interface
[ 38%] Built target _casadi_knitro_interface
[ 40%] Built target casadi_ipopt_interface
[ 41%] Built target _casadi_ipopt_interface
[ 42%] Built target casadi_ooqp_interface
[ 42%] Built target _casadi_ooqp_interface
[ 45%] Built target casadi_qpoases
[ 46%] Built target casadi_qpoases_interface
[ 46%] Built target _casadi_qpoases_interface
[ 48%] Built target casadi_cplex_interface
[ 48%] Built target _casadi_cplex_interface
[ 61%] Built target casadi_csparse
[ 61%] Built target casadi_csparse_interface
[ 61%] Built target _casadi_csparse_interface
[ 75%] Built target casadi_dsdp
[ 76%] Built target casadi_dsdp_interface
[ 77%] Built target _casadi_dsdp_interface
[ 77%] Built target sqic_fortran_c_bridge
[ 80%] Built target casadi_sqic_interface
[ 80%] Built target _casadi_sqic_interface
[ 80%] Built target casadi_worhp_interface
[ 81%] Built target _casadi_worhp_interface
[ 81%] Built target snopt_fortran_c_bridge
[ 81%] Built target casadi_snopt_interface
[ 83%] Built target _casadi_snopt_interface
[ 84%] Built target casadi_slicot_interface
[ 84%] Built target _casadi_slicot_interface
[ 88%] Built target casadi_nonlinear_programming
[ 89%] Built target _casadi_nonlinear_programming
[ 92%] Built target casadi_integration
[ 93%] Built target casadi_tinyxml
[ 96%] Built target casadi_optimal_control
[ 97%] Built target _casadi_optimal_control
[ 97%] Built target _casadi_integration
[100%] Built target casadi_convex_programming
[100%] Built target _casadi_convex_programming
-- Install configuration: "Release"
-- Install component: "install_python"
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_optimal_control.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_qpoases_interface.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_lapack_interface.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_control.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_ooqp_interface.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_knitro_interface.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_slicot_interface.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_cplex_interface.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_nonlinear_programming.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_dsdp_interface.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_sundials_interface.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_sqic_interface.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_integration.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_worhp_interface.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_snopt_interface.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_csparse_interface.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_convex_programming.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_core.so
-- Installing: /home/casadibot/slaves/linuxbot/full/source/python_install/casadi/_casadi_ipopt_interface.so
CMake Error at cmake_install.cmake:56 (FILE):
  file INSTALL cannot find
  "/home/casadibot/slaves/linuxbot/full/source/build/swig/CMakeFiles/CMakeRelink.dir/_casadi_core.so".


make[3]: *** [swig/CMakeFiles/install_python] Error 1
make[2]: *** [swig/CMakeFiles/install_python.dir/all] Error 2
make[1]: *** [swig/CMakeFiles/install_python.dir/rule] Error 2
make: *** [install_python] Error 2

```
