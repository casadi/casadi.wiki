## Instructions to install CasADi 

*Prerequisites*

CasADi is written in self-contained C++, thus requiring nothing but a C++-compiler with an implementation of the Standard Template Library, STL. To build the code, we use
[CMake](http://www.cmake.org), version 2.8. The Python-interface requires [SWIG](http://swig.org) and the interfaces to Sundials, Ipopt and ACADO Toolkit require the respective programs to be installed, preferably as shared libraries.

*Installation on LINUX*

Point environment variables to the installations of external software to be interfaced:
```
export ACADO=/usr/local/ACADOToolkit
export SUNDIALS=/usr/local
export IPOPT=/usr/local
```

Check out CasADi from SVN. Create a build directory for an out-of-source build:
```
cd OPTICON-SOFTWARE
mkdir build
cd build
```

Generate a makefile and build
```
cmake ..
make
```

The Python interface is currently built separately:
```
cd OPTICON-SOFTWARE/swig_interface
mkdir build
cd build
cmake ..
make
```


