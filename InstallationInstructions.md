## Instructions to install CasADi 

*Prerequisites*

CasADi is written in self-contained C++, thus requiring nothing but a C++-compiler with an implementation of the Standard Template Library, STL (meaning any reasonably recent compiler should work). To build the code, we use [CMake](http://www.cmake.org), version 2.6 or later. The Python front-end requires [SWIG](http://swig.org) (version 1.3 and 2.0 tested). It has been written for Python 2.6/2.7, but has also been tested successfully on Python 2.5. The still somewhat rudimentary Octave front-end also requires SWIG. We show below how to get these dependencies and then to compile CasADi from sources. 

*Installation on LINUX*

To get started quickly, start off by grabbing as many dependencies as possible from repositories.

Ubuntu: ` sudo apt-get install gcc gfortran subversion cmake liblapack-dev --install-recommends `
Fedora: ` sudo yum install gcc gfortran subversion cmake lapack-dev `

To compile the Python interface, you need SWIG and a decent Python installation:
Ubuntu: ` sudo apt-get install swig ipython python-dev python-numpy python-scipy python-matplotlib --install-recommends`
Fedora: ` sudo yum install swig ipython python-devel numpy scipy python-matplotlib`

We then also recommend you to get a good Python IDE such as Spyder which gives you a Matlab-like environment:
Ubuntu: ` sudo apt-get install spyder `
Fedora: ` sudo yum install spyder `

If you are new to Python, our recommendation is for you to use Spyder for editing and running Python scripts. 

For the Octave interface:
Ubuntu: `sudo apt-get install swig octave3.2-headers `
Fedora: `sudo yum install swig octave-devel `

## Installing Sundials (optional) 

While Sundials can also be grabbed from repositories as above, we recommend you to download and install it from sources. Download Sundials (currently versions 2.4 and 2.5 are supported) from [website](https://computation.llnl.gov/casc/sundials/main.html), and unpack it to some directory:
```
mkdir build
cd build
../configure CFLAGS=-fPIC --prefix=/usr/local ..
make
sudo make install
```
For more details, see the Sundials documentation. If you choose to install Sundials in a nonstandard location, you can add the line `export SUNDIALS=<path_to_sundials_installation>` to your .bashrc file. If you install in a standard location (e.g. /usr/local) this is not needed.

## Installing Ipopt (optional) 
As with Sundials above, Ipopt can be downloaded and installed from repositories. We do recommend you, however, to download and compile Ipopt from sources. You will find instructions on how to do this on their [website](https://www.coin-or.org/Ipopt). Our experience is that installing Ipopt is very easy if you follow the installation instructions on website carefully, but very hard if you try to improvise... As for Sundials, if you install Ipopt in a non-standard location, you can add an environmental variable that helps CasADi to locate IPOPT later. Normally, this is not needed.

## Installing CasADi 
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

To be able to use the Python interface you can install it in a place where your Python distribution can find it:
```
sudo make install_python
```

If you do not wish CasADi to be installed into your Python distribution, you can as an alternative just make sure that CasADi's Python front-end is in your Python path, e.g. by inserting 
` export PYTHONPATH=:${PYTHONPATH}:path-to-casadi-build/swig/python ` into your .bashrc file:

To generate the experimental Octave front-end, type:
```
make octave
```

To use the Octave front-end, make sure that the generated Octave module (casadi.oct) is in your Octave path, for example by adding the following lines to ~/.octaverc (create it if it doesn't already exist):
```
addpath('~/dev/casadi/trunk/build/lib');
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

## Spyder 
                                                We recommend using CasADi-Python together with the editor [packages.python.org/spyder Spyder]. If you're working on a Linux system, our advice is installing the latest version of Spyder from sources (at the time of writing, since the Spyder version in the package manager is quite old). You will find installation instructions [here](http://code.google.com/p/spyderlib/wiki/Installation). If you've installed CasADi-Python on a Windows machine with [Python(x,y)](http://www.pythonxy.com), Spyder should already be installed.