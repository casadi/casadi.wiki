## Installing CasADi 

### Quick install (binary)
Do you want to give CasADi a try in python?
Are you happy without interface to commercial solvers?
Then browse the [download section](http://files.casadi.org) and follow instructions for [Linux](BinaryInstallationLinux) or [Windows](BinaryInstallationWindows).

### Build from sources

CasADi is written in self-contained C++, thus requiring nothing but a C++-compiler with an implementation of the Standard Template Library, STL (meaning any reasonably recent compiler should work). To build the code, we use [CMake](http://www.cmake.org), version 2.6 or later. The Python front-end requires [SWIG](http://swig.org) (version 2.0 recommended). It has been written for Python 2.7, but has also been tested successfully on earlier Python 2.5 and 2.6. The still somewhat rudimentary Octave front-end also requires SWIG. We show below how to get these dependencies and then to compile CasADi from sources. 

Instructions on how to compile CasADi from sources:
 * [Installation on Linux](InstallationLinux)
 * [Installation on Mac OS X](InstallationMac)
 * [Installation on Windows](InstallationWindows) (NOTE: Not recommended! Recommended option on Windows is to use the binary installer!)
