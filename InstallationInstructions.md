## Instructions to install CasADi 

*Prerequisites*

CasADi is written in self-contained C++, thus requiring nothing but a C++-compiler with an implementation of the Standard Template Library, STL (meaning any reasonably recent compiler should work). To build the code, we use [CMake](http://www.cmake.org), version 2.6 or later. The Python front-end requires [SWIG](http://swig.org) (version 1.3 and 2.0 tested). It has been written for Python 2.6, but has also been tested successfully on Python 2.5. The still somewhat rudimentary Octave front-end also requires SWIG.

The interfaces to Sundials, Ipopt, etc. require the respective programs to be installed, preferably as shared libraries. The only exception is CSparse, which source code comes bundled with CasADi.

*Installation on LINUX*

Point environment variables to the installations of external software to be interfaced (this is in fact only necessary if they have been installed to nonstandard locations):
```
export SUNDIALS=/usr/local
export IPOPT=/usr/local
export KNITRO=/usr/local
```
If you wish to compile the ACADO interface, make sure to build it with the included CMake script and install it. Note that we try to keep the interface in synch with ACADO toolkit's trunk.

Check out CasADi from SVN. We recommend you to use the trunk version for the latest bug fixes:
```
svn co https://casadi.svn.sourceforge.net/svnroot/casadi/trunk casadi
```
(you can check the state of the trunk [here](trunkstate))

Alternatively, you can also check out a release:
```
svn co https://casadi.svn.sourceforge.net/svnroot/casadi/tags/v1.3.0beta casadi
```

Create a build directory for an out-of-source build:
```
cd casadi
mkdir build
cd build
```

Generate a makefile and build
```
cmake ..
```

Look at the output and make sure that CMake was able to find the software that you wanted to use together with CasADi. If a certain software was not found correctly, edit the CMakeCache.txt file which should have been generated in your build directory. Note that CasADi will only compile interfaces to software it is able to locate.

Now build CasADi from source:
```
make
```

The Python interface is built as a separate target:
```
make python
```

To be able to use the Python interface you can install it using the command (as root or using sudo)
```
make install_python
```
or you need to make sure that the swig interface is in your Python path, e.g. by inserting the following line into your .bashrc file:
```
export PYTHONPATH=:${PYTHONPATH}:path-to-casadi-build/swig/python
```

To generate the experimental Octave front-end, type:
```
make octave
```

To use the Octave front-end, make sure that the generated Octave module (casadi.oct) is in your Octave path, for example by adding the following lines to ~/.octaverc (create it if it doesn't already exist):
```
addpath('~/dev/casadi/trunk/build/lib');
```

Change the path to whatever is appropriate on your system. To use the CasADi-Octave front-end, simply start Octave and type:
```
casadi
```

The html API documentation is built as a separate target:
```
make doc
```

You may run the unittests to see if the installation was successful:
```
cd test/python
python alltests.py
```

*Installation on Mac*
The installation on Mac follows the description for Linux above. You can use macports to get the required prerequisites. Dynamic linking with Ipopt appears to cause problems when compiling the Python interface, so make sure that the CasADi Python front-end is linked to a static Ipopt installation. See also https://sourceforge.net/apps/trac/casadi/ticket/201.

*Installation on Windows - precompiled binaries*

We are currently testing the distribution of precompiled binaries for Windows. In the [files directory](https://sourceforge.net/projects/casadi/files/) you will find a precompiled version of CasADi for Win32 and Python 2.7. The binary includes both Sundials and Ipopt (albeit only with the Mumps linear solver due to license restrictions).

To use it you need a Python distribution with the common scientific packages (`NumPy`, `SciPy`,  `matplotlib`, ...). Installing [Python(x,y)](http://www.pythonxy.com) should give you such a distribution with all required dependencies.

Alternatively, you can install the necessary packages independently. You will need (at least): `Python 2.7`, `NumPy`, `SciPy`, `setuptools`, `Pyreadline`, `ipython`, `PyQt4` and `Spyder`.

Once you have a Python installation in place, simply unpack the zip file to somewhere in your Python path (e.g. C:\\Python2.7\\Lib\\site-packages).

*Installation on Windows - compiling from source*

There are a number of different ways to build CasADi on a Windows machine. The first way is to build it inside [Cygwin](http://www.cygwin.com). You will need an installation of Cygwin with the following packages installed:

 * gcc<br>
 * cmake<br>
 * subversion<br>
 * (more?)<br>

After installing Cygwin, you should be able to follow the installation instructions for Linux above. But do note the following caveats:

 * For path names in evironmental variables, use a forward slash instead of backslash. And replace 'C:' with '/cygdrive/c'. <br>
For example, `export ACADO=/cygdrive/c/ACADOToolkit` if your ACADO installation resides in `C:\\ACADOToolkit`.
 * After the `make install_python` step, you may experience a "Permission Denied Error". If so, manually set execute permission to `_casadi.dll` by issueing this command: `chmod +x pathto/_casadi.dll`

This method has been succesfully tested with Ipopt, Sundials installed natively in Windows and python+numpy installed via the Cygwin Installer.

A second way to install CasADi is to use CMake directly from Windows. CMake is platform independent and is be able to generate project files to build with Microsoft Visual C++ (or and in a similar fashion with other compilers).

There are two different ways build CasADi using Visual C++. What we recommend is to generate Visual Studio solution files the following way:

1. Install CMake, Visual C++ and TortoiseSVN<br>
2. Checkout CasADi from SVN using TortoiseSVN<br>
3. Start a commando prompt (e.g. by selecting "Run" in the "Start" menu and typing cmd)<br>
4. Go to the source directory and generate a build directory for an out of source build<br>
5. Generate a solution file with the command: "cmake -G"Visual Studio 10" .."
6. Start Visual Studio, import the generated solution file<br>(File -\> Open -\> Project , browse to .sln file in the build directory)

Problems that may arise:
```
The C compiler "c:/Program Files (x86)/Microsoft Visual Studio
9.0/VC/bin/cl.exe" is not able to compile a simple test program.

error MSB4066: The attribute "Label" in element <ItemGroup> is
unrecognized.
```
Try using another generator. "Visual Studio 10" was just an example. Try out the following generators:
"Visual Studio 10", "Visual Studio 10 Win64", "Visual Studio 6", "Visual Studio 7", "Visual Studio 7 .NET 2003", "Visual Studio 8 2005", "Visual Studio 8 2005 Win64", "Visual Studio 9 2008", "Visual Studio 9 2008 Win64".

```
The Fortran compiler "ifort" is not able to compile a simple test program.

'C:\work\casadi\build\CMakeFiles\CMakeTmp\cmTryCompileExec.vfproj' cannot
be opened because its project type (.vfproj) is not supported by this
version of the application.
```
Set the WITH_FORTRAN flag to OFF.

A second way to compile CasADi with Visual C++ is to use nmake:<br>

1. Install CMake, Visual C++ and TortoiseSVN<br>
2. Checkout CasADi from SVN using TortoiseSVN<br>
3. Start Visual C++, open the command prompt from inside the program<br> (or launch "Visual Studio 20xx Command Prompt" from the Start Menu)<br>
5. Start the CMake gui from the command prompt by typing "cmake-gui"<br> (if the command is not recognised, look for cmake-gui in the Start Menu, right click it, select properties and copy the target field. Paste this into the command prompt instead.)<br>
6. Follow the instructions on the screen to generate an "nmake" makefile<br> (Make sure to select "NMake generator". "Use default native compilers" is okay)<br>
7. Compile the program by typing "nmake" in the build directory from the VC command prompt<br>

To install external software (Sundials, Ipopt etc.), on your Windows please consult the installation instructions of the program in question.

## Common problem resolution 


`ImportError: /usr/lib/libipopt.so.0: undefined symbol: MPI_Init`

Install libmumps-seq-4.9.2 .


`fatal error: octave/oct.h: No such file or directory`

Install octave3.2-headers

## Installing dependencies in Ubuntu 
To get started quickly, with a maximum of dependencies grabbed from Ubuntu repositories, try:

CasADi:
```
sudo apt-get install subversion cmake liblapack-dev coinor-libipopt-dev libsundials-* mpich-bin libblas-dev libmumps-seq-4.9.2  gfortran python-dev python-numpy swig1.3 python-scipy --install-recommends
```

Python interface:
```
sudo apt-get install python-dev python-numpy python-scipy --install-recommends
```

Octave interface:
```
sudo apt-get install octave3.2-headers
```

Tested on freshly installed Ubuntus:
 * Natty: works fine.
 * Maverick: coinor-libipopt is (mistakenly?) configured to use ma27 by default. You need to install that manually. Also libsundials-idas is missing. Works fine otherwise.
 * Lucid: coinor-libipopt is (mistakenly?) configured to use ma27 by default. You need to install that manually.  Also libsundials-idas is missing. Works fine otherwise.
 * Karmic:  coinor-libipopt-dev and libmumps-seq-4.9.2 not available from repositories. Do a manual install of ipopt. Also libsundials-idas is missing. Works fine otherwise.
 **Note*: In order to obtain full Sundials package (https://computation.llnl.gov/casc/sundials/), one will need to compile and install the whole package.

## Spyder 
We recommend using CasADi-Python together with the editor [packages.python.org/spyder Spyder]. If you're working on a Linux system, our advice is installing the latest version of Spyder from sources (at the time of writing, since the Spyder version in the package manager is quite old). You will find installation instructions [here](http://code.google.com/p/spyderlib/wiki/Installation). If you've installed CasADi-Python on a Windows machine with [Python(x,y)](http://www.pythonxy.com), Spyder should already be installed.
