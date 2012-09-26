## Installing CasADi 

CasADi is written in self-contained C++, thus requiring nothing but a C++-compiler with an implementation of the Standard Template Library, STL (meaning any reasonably recent compiler should work). To build the code, we use [CMake](http://www.cmake.org), version 2.6 or later. The Python front-end requires [SWIG](http://swig.org) (version 1.3 and 2.0 tested). It has been written for Python 2.6/2.7, but has also been tested successfully on Python 2.5. The still somewhat rudimentary Octave front-end also requires SWIG. We show below how to get these dependencies and then to compile CasADi from sources. 

## Installation on LINUX 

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

On Fedora there seems to be a [bug](https://sourceforge.net/apps/trac/casadi/ticket/405). Normally, `sudo yum install swig octave-devel ` should work.

**Installing Sundials (optional) **

*NOTE: In the current trunk version and in all releases v1.5.0beta or later, the Sundials source code is included with CasADi and does not need to be installed separately. Follow the instructions below only if you are using an older version (before 30d352b9d4d35fda095707359513df784981a7f1).*

While Sundials can also be grabbed from repositories as above, we recommend you to download and install it from sources. (In particular, the sundials in Debian 6.0 is known to be incompatible.  Cmake will warn "-- Could not find sundials libs", and if you try adding the missing symlink to libsundials_idas.so.0, the build will likely fail with "casadi/interfaces/sundials/cvodes_internal.hpp:112: error: ‘DlsMat’ has not been declared")

Download Sundials (currently versions 2.4 and 2.5 are supported) from [website](https://computation.llnl.gov/casc/sundials/main.html), and unpack it to some directory:
```
mkdir build
cd build
../configure CFLAGS="-g -O2 -fPIC" --prefix=/usr/local ..
make
sudo make install
```
For more details, see the Sundials documentation. If you choose to install Sundials in a nonstandard location, you can add the line `export SUNDIALS=<path_to_sundials_installation>` to your .bashrc file. If you install in a standard location (e.g. /usr/local) this is not needed.

**Installing Ipopt (optional) **

Ipopt can be downloaded and installed from repositories. We do recommend you, however, to download and compile Ipopt from sources. You will find instructions on how to do this on their [website](https://www.coin-or.org/Ipopt). Our experience is that installing Ipopt is very easy if you follow the installation instructions on website carefully, but very hard if you try to improvise... If you install Ipopt in a non-standard location you should ensure that pkg-config can still find it. If "`pkg-config --libs ipopt`" does not return any output then you must "`export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:pkgconfig_path`" where `pkgconfig_path` is the path where `ipopt.pc` of your local installation lives.

To compile support for parametric sensitivities in Ipopt you need to compile sIPOPT:
```
cd <ipopt_build_dir>/Ipopt/contrib/sIPOPT
make
sudo make install
```

**Building CasADi from sources **

Check out CasADi from SVN. We recommend you to use the trunk version for the latest bug fixes:
```
svn co https://casadi.svn.sourceforge.net/svnroot/casadi/trunk casadi
```
(you can check the state of the trunk [here](trunkstate))

Alternatively, you can also check out a release:
```
svn co https://casadi.svn.sourceforge.net/svnroot/casadi/tags/v1.4.0beta casadi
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
` export PYTHONPATH=:${PYTHONPATH}:path-to-casadi-build/python:path-to-casadi-build/lib ` into your .bashrc file:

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

## Installation on Mac OS X via Macports 

    * Install Macports from the website website
    * Update macports using `sudo port -v selfupdate` and `sudo port upgrade outdated`
    * Install dependencies (takes a long time!):
      - `sudo port install python27 py27-ipython gcc45 py27-numpy py27-scipy py27-matplotlib subversion swig cmake py27-spyder`
    * Select Python and GCC installation:
      - `sudo port select --set ipython ipython27`
      - `sudo port select --set python python27`
      - `sudo port select --set gcc mp-gcc45`
    * Copy the following lines to ~/.profile in order to get Spyder working
      - `export LANG=en_US.UTF-8`
      - `export LC_CTYPE=en_US.UTF-8`
    * Download and install IPOPT from SVN:
      - `svn co https://projects.coin-or.org/svn/Ipopt/stable/3.10 CoinIpopt`
      - `../configure --prefix=/usr/local --disable-shared`
    * Download and install Sundials
    * Download and install CasADi from SVN
      - `svn co https://casadi.svn.sourceforge.net/svnroot/casadi/trunk casadi`
      - `mkdir build; cd build; cmake ..; make all python; sudo make install_python`

## Installation on Mac OS X without Macports 
The following way has proven to work on Mac OS X Lion (10.7):

     * Install gfortran from http://hpc.sourceforge.net/
     * Update Xcode to latest version (we have tested 4.3) using App Store
     * Open the Preferences inside Xcode and install "Command Line Tools" from the Downloads tab
     * Install CMake from website
     * Compile Ipopt from sources exactly as described for Linux above.
     * Compile Sundials from sources exactly as described for Linux above.
     * Install SWIG from sources (the macports version turned out to be corrupted). When calling "configure", pass the argument --without-pcre
     * Check to make sure that Apple's default Python installation works (in our case it was Python 2.7)
     * Install PySide from the website (needed for Spyder) which in turn needed the installation of QT4
     * Install easy_install
     * Install numpy, scipy, ipython, readline, sphinx (needed for spyder) and spyder from easy_install
     * Installing matplotlib failed using easy_install for us. A safer bet is to follow the installation instructions on matplotlib's website.
     * Build and install CasADi just as for Linux above. Note the following:
         - A bug in the build system currently requires you to manually remove `${CMAKE_Fortran_IMPLICIT_LINK_LIBRARIES`} in the file `<CASADI_ROOT>/cmake_modules/FindIPOPT.cmake`.
         - Use the default generator for cmake and compile from the command line. We never managed to get the XCode project generator to work.
         - After uploading Xcode, clang should have been chosen as the C/C++ compiler by CMake. If this is not automatic, issuing `export CC=/usr/bin/clang, export CXX=/usr/bin/clang++` before calling CMake should work as well. 
         - Compiling CasADi with Clang is fast but gives quite a few warnings that you should be able to safely ignore.

See also https://sourceforge.net/apps/trac/casadi/ticket/201.

## Installation on Windows - precompiled binaries for CasADi's Python front-end 

We are currently testing the distribution of precompiled binaries for Windows. In the [files directory](https://sourceforge.net/projects/casadi/files/) you will find a precompiled version of CasADi for Win32 and Python 2.7. The binary includes both Sundials and Ipopt (albeit only with the Mumps linear solver due to license restrictions).

To use it you need a Python distribution with the common scientific packages (`NumPy`, `SciPy`,  `matplotlib`, ...). Installing [Python(x,y)](http://www.pythonxy.com) should give you such a distribution with all required dependencies.

Alternatively, you can install the necessary packages independently. You will need (at least): `Python 2.7`, `NumPy`, `SciPy`, `setuptools`, `Pyreadline`, `ipython`, `PyQt4` and `Spyder`.

Once you have a Python installation in place, simply unpack the zip file to somewhere in your Python path (e.g. C:\\Python2.7\\Lib\\site-packages).

Also note that releases of [JModelica.org](http://www.jmodelica.org/) are shipped with rather complete Python installations of CasADi, so an alternative is simply to install JModelica.org.

## Installation on Windows - compiling from sources 

There are a number of different ways to build CasADi on a Windows machine. The way we recommend is to compile the tool with the MinGW compiler using MSYS. The easiest way to do this is using [JModelica.org's](http://www.jmodelica.org/) software development kit (SDK), which will automatically download the latest trunk version of CasADi. Follow the instructions on their website. The JModelica.org SDK will require you to install Python. If you choose to install [Python(x,y)](http://www.pythonxy.com), then you will get a complete Python installation with all the packages that you will need to get started, including the recommended Python IDE Spyder.

## Common problems 

`ImportError: /usr/lib/libipopt.so.0: undefined symbol: MPI_Init`

Install libmumps-seq-4.9.2 .

`fatal error: octave/oct.h: No such file or directory`

Install octave3.2-headers (Ubuntu) or octave-devel (Fedora). See also the following [bug](https://sourceforge.net/apps/trac/casadi/ticket/405) in CasADi's build system.

`/usr/include/coin/IpSmartPtr.hpp:18:4: error: #error "don't have header file for stddef"`

have a [broken version](https://projects.coin-or.org/Ipopt/changeset/2005/trunk/Ipopt/src/Common/IpSmartPtr.hpp) of IPOPT ( 3.10.1 ), try updating. If you have installed IPOPT with a package manager, remove it and build it from sources.