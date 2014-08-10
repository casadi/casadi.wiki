## Installing CasADi 

### Option 1: Download an installer (recommended for Windows users)
The easiest way to install CasADi is to download a binary installer for [Windows](BinaryInstallationWindows) or [Ubuntu/Debian Linux](BinaryInstallationLinux). This is especially recommended for Windows users, for whom compiling from sources is usually difficult.

### Option 2: Build from sources

CasADi is written in self-contained C++, thus requiring nothing but a C++-compiler with an implementation of the Standard Template Library, STL (meaning any reasonably recent compiler should work). To build the code, we use [CMake](http://www.cmake.org), version 2.8. The Python front-end requires [SWIG](http://swig.org) (version 2.0 or newer). It has been written for Python 2.7, but has also been tested successfully on earlier Python 2.5 and 2.6. We show below how to get these dependencies and then to compile CasADi from sources. 

Instructions on how to compile CasADi from sources:
 * [Installation on Linux](InstallationLinux)
 * [Installation on Mac OS X](InstallationMac)
 * [Installation on Windows](InstallationWindows)