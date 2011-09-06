The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 15c0d00638fdc6aa15353d6e775ad751152c34d3 -\> cbce5c6b7271a21cbf39986d31c0dd1751218010. 
Here's the log file: 
```
== Testing started Tue, 06 Sep 2011 10:27:35 +0000 ==
make unittests_py in /test 
make unittests_oct in /test 
make examples_indoc_py in /test 
make examples_indoc_oct in /test 
make examples_indoc_cpp in /test 
make tutorials in /test 
make examples_code_py in /test 
make examples_code_cpp in /test 
Error occured during 'visualstudio'.
=== begin STDERR ===
=== end STDERR ===
=== begin STDOUT ===
fail
builddir is there.
Error occured during cmake generation phase. Return code 1.
==== BEGIN STDOUT ====
CMake Error at C:/Program Files (x86)/CMake 2.8/share/cmake-2.8/Modules/FindBLAS.cmake:471 (message):
A required library with BLAS API not found.  Please specify library
location.
Call Stack (most recent call first):
cmake_modules/FindOOQP.cmake:7 (find_package)
experimental/joel/CMakeLists.txt:7 (find_package)



==== END STDOUT ====
==== BEGIN STDOUT ====
-- A library with BLAS API not found. Please specify library location.
-- LAPACK requires BLAS
-- A library with LAPACK API not found. Please specify library location.
-- Could not find IPOPT include dir
-- 
-- Could not find Ipopt libs
-- Could not find KNITRO include dir
-- Could not find KNITRO library
-- A library with BLAS API not found. Please specify library location.
-- LAPACK requires BLAS
-- A library with LAPACK API not found. Please specify library location.
-- Could not find SUNDIALS include dir
-- Could not find sundials libs
-- A library with BLAS API not found. Please specify library location.
-- LAPACK requires BLAS
-- Could not find LIFTOPT include dir
-- Could not find sundials libs
-- A library with BLAS API not found. Please specify library location.
-- A library with BLAS API not found. Please specify library location.
-- LAPACK requires BLAS
-- A library with LAPACK API not found. Please specify library location.
-- A library with BLAS API not found. Please specify library location.
-- LAPACK requires BLAS
-- A library with LAPACK API not found. Please specify library location.
-- Could not find SUNDIALS include dir
-- Could not find sundials libs
-- A library with BLAS API not found. Please specify library location.
-- LAPACK requires BLAS
-- A library with LAPACK API not found. Please specify library location.
-- Could not find IPOPT include dir
-- 
-- Could not find Ipopt libs
-- Could not find ACADOtoolkit include dir
-- Could not find libacado_toolkit
-- Could not find libqpOASES2.0
-- Could not find libqpOASESextras2.0
-- Could not find libcsparse
-- Could not find KNITRO include dir
-- Could not find KNITRO library
-- Could not find LIFTOPT include dir
-- Could not find sundials libs
-- Could not find CPLEX include dir
-- Could not find CPLEX libraries
-- A library with BLAS API not found. Please specify library location.
-- Could not find SNOPT include dir
-- Could not find Snopt libs
-- Could not find MATLAB include dir
-- ********************** MATLAB_LIBS_DIR-NOTFOUND /bin
-- Could not find Matlab libs
-- A library with BLAS API not found. Please specify library location.
-- LAPACK requires BLAS
-- A library with LAPACK API not found. Please specify library location.
-- Could not find IPOPT include dir
-- 
-- Could not find Ipopt libs
-- Could not find SNOPT include dir
-- Could not find Snopt libs
-- Could not find MATLAB include dir
-- ********************** MATLAB_LIBS_DIR-NOTFOUND /bin
-- Could not find Matlab libs
-- A library with BLAS API not found. Please specify library location.
-- LAPACK requires BLAS
-- A library with LAPACK API not found. Please specify library location.
-- Could not find IPOPT include dir
-- 
-- Could not find Ipopt libs
-- Could not find KNITRO include dir
-- Could not find KNITRO library
-- A library with BLAS API not found. Please specify library location.
-- LAPACK requires BLAS
-- A library with LAPACK API not found. Please specify library location.
-- Could not find SUNDIALS include dir
-- Could not find sundials libs
-- A library with BLAS API not found. Please specify library location.
-- LAPACK requires BLAS
-- Could not find LIFTOPT include dir
-- Could not find sundials libs
-- Configuring incomplete, errors occurred!

==== END STDOUT ====

=== end STDOUT ===
== Testing ended Tue, 06 Sep 2011 11:05:32 +0000 ==

