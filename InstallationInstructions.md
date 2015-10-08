## Installing CasADi 

### Option 1: Download a binary installation (recommended)


! Warning ! today (October 8, 2015) there was an accident that corrupted the 2.4.1 binaries. We recommend to come back in a day when we have fixed this.

The binaries can be used with Python (mature) and Matlab (try-out phase).

If you are new to (scientific) Python, first install it on [Linux](Binaryinstallationlinux) or [Windows](Binaryinstallationwindows).

If you have installed a release of CasADi older than 2.3.0, it is highly recommended to remove it first: use the "remove installed programs" functionality on Windows, or `sudo dpkg --remove python-casadi` in Linux, and follow the instructions below.

The binaries includes the solvers that are distributed with the tool (Sundials, qpOASES, CSparse) as well as IPOPT (shipped with the MUMPS linear solver; [HSL](Obtaining-HSL) is available through IPOPT's dynamic loader).

Some plugins require extra [prerequisites](linuxplugins) to work on Linux. You can deal with them after you get basic CasADi up and running.

On our [download page](http:/files.casadi.org), locate and download the binary archive of your choice:

|               | Python                              | Matlab                                 |
| ------------- | ----------------------------------- | ----------------------------------     |
| **Linux**         | `casadi-py*-np*-*.tar.gz`    | `casadi-matlab*-*.tar.gz`              |
| **Windows**       | `casadi-py*-np*-*.zip`       | `casadi-matlab*-*.zip`                 |

Note: the Windows binaries are all for 64-bit systems. The default binary is for a 32-bit python installation on the 64-bit system (like the one provided by `python-(x,y)`). There is a variant with "-64" appended to the name for a 64-bit Python installation.
Note: some binaries have "-Debug" appended to their names. These run slower, but have debugging info included.

Simply extract the archive such that a folder with the same name as the archive is created.
We will refer to this folder as `casadiinstalldir`. It may be e.g. "casadi-py27-np1.9.1-v2.4.0" in your case.

You can immediately test out the installation:

In Python:
```python
import sys
sys.path.append("casadiinstalldir")
from casadi import *
x = MX.sym("x")
print jacobian(sin(x),x)
```

In Matlab:
```matlab
addpath('casadiinstalldir')
import casadi.*
x = MX.sym('x')
jacobian(sin(x),x)
```

Please contact us if this mechanism fails for you, or if you wish to see support for other versions.

To make the installation more permanent:

| Python                                          | Matlab                                 |
| ----------------------------------------------- | ---------------------------------------|
| add `casadiinstalldir` to PYTHONPATH env. var in your `.bashrc`   |  `savepath`                             |


### Option 2: Build from sources

CasADi is written in self-contained C++, making heavy use of the C++ standard library, thus requiring nothing but a reasonably recent C++ compiler (preferably, but not necessarily, with support for [C++11](https://en.wikipedia.org/wiki/C%2B%2B11)). To build the code, we use [CMake](http://www.cmake.org), version 2.8. The Python front-end requires [SWIG](http://swig.org) (version 2.0 or newer). It has been written for Python 2.7, but has also been tested successfully on earlier Python 2.5 and 2.6. We show below how to get these dependencies and then to compile CasADi from sources. 

Instructions on how to compile CasADi from sources:
 * [Installation on Linux](InstallationLinux)
 * [Installation on Mac OS X](InstallationMac)
 * [Installation on Windows](InstallationWindows)

For the Matlab front-end there are generic compile instruction at the [Matlab page](matlab).