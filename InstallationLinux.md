# Installation on LINUX 
**NOTE: this page is for a from-source install (useful if you want to contribute to CasADi).
If you just want to evaluate CasADi quickly, use [a binary install](http://install.casadi.org).**

* To get started quickly, start off by grabbing as many dependencies as possible from repositories.
 - Ubuntu 22.04: ` sudo apt install gcc g++ gfortran git cmake liblapack-dev pkg-config --install-recommends `
 - Fedora: ` sudo yum install gcc gcc-c++ gcc-gfortran git cmake lapack-devel `
* To compile the Python interface, you also need a decent Python installation (omit this if you already have a Python installation):
 - Ubuntu 22.04: ` sudo apt install ipython3 python3-dev python3-numpy python3-scipy python3-matplotlib --install-recommends`
 - Fedora: ` sudo yum install ipython python-devel numpy scipy python-matplotlib`
* To compile the Python interface, you also need SWIG:
 - Ubuntu 22.04: ` sudo apt install swig --install-recommends`
 - Fedora: ` sudo yum install swig`
 Note that using mainline SWIG only works for the Python interface - for the MATLAB/Octave interfaces we need to use our fork of SWIG, cf. the [Matlab page](matlab).
* If you don't already have a good editor/IDE, we recommend you to install Visual Studio Code following its [installation instructions](https://code.visualstudio.com/docs/setup/linux).
* Note that third-party dependencies for CasADi normally do not need to be installed separately
normally do not need to be installed prior to C
Install Third-party software that you wish to use from CasADi. Note the following:
 - The QP-solver qpOASES, the sparse direct linear solver CSparse and the integrator suite Sundials are included in CasADi and do not need to be installed separately.
 - See section on IPOPT below for installing IPOPT, including its sIPOPT extension
 - See section on WORHP below for instructions on installing WORHP.
* Download and install CasADi from GitHub, see below.

## Installing IPOPT (recommended if you plan to solve optimal control problems)
IPOPT can either be obtained from a package manager, downloaded as a binary or compiled from sources. Note that if you use the prebuilt CasADi binaries for Windows or Linux, IPOPT is included and does not need to be installed separately. You will find more information about all of these topics on the [IPOPT website](https://projects.coin-or.org/Ipopt).

### Option 1: Getting IPOPT from a package manager
On Ubuntu (or Debian) Linux and Mac OS X you can obtain IPOPT from a package manager:
 - OS X (Homebrew): `brew install ipopt --with-openblas`
 - Ubuntu (apt-get): `sudo apt-get install coinor-libipopt-dev`

### Option 2: Compiling IPOPT from sources
On Linux and Mac OS X, IPOPT can be compiled from sources. You will find instructions on how to do this on their [website](https://www.coin-or.org/Ipopt). Our experience is that installing IPOPT is relatively easy if you follow the installation instructions on website carefully, but very hard if you try to improvise. Here is a condensed version of the installation instructions:
- Download the latest version from SVN:
 * `svn co https://projects.coin-or.org/svn/Ipopt/stable/3.11 CoinIpopt`
- Get third-party dependencies via the provided script:
 * `cd CoinIpopt/ThirdParty`
 * `cd Blas && ./get.Blas && cd ..`
 * `cd Lapack && ./get.Lapack && cd ..`
 * `cd Metis && ./get.Metis && cd ..` (Graph Coloring tool used by e.g. Mumps)
 * `cd Mumps && ./get.Mumps && cd ..` (Sparse direct linear solver with permissive license)
 * `cd ..; mkdir build; cd build`
- Compile and install IPOPT. Compiling `-fPIC` often helps:
 * `../configure --prefix=/usr/local ADD_FFLAGS=-fPIC ADD_CFLAGS=-fPIC ADD_CXXFLAGS=-fPIC`
 * `make; sudo make install`
 * If you wish to compile IPOPT with support for parametric sensitivities (sIPOPT), follow the instructions below.
- Test if `pkg-config` is able to find your Ipopt installation:
 * `pkg-config --libs ipopt`

If this last test does not return your installed Ipopt libraries, you must set the variable `PKG_CONFIG_PATH`, e.g. by adding `export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:<your_ipopt_pkgconfig_path>` to your `.bashrc` or `.profile` file. `<your_ipopt_pkgconfig_path>` is the path where `ipopt.pc` of your Ipopt installation lives (typically `<ipopt_install_dir>/lib/pkgconfig`).

### Option 3: Download a binary with IPOPT
On the [download section](http://www.coin-or.org/download/binary/Ipopt/) of the [IPOPT website](https://projects.coin-or.org/Ipopt) you will find IPOPT compiled for a number of platforms.

### Adding additional linear solvers (recommended)
To really benefit from from IPOPT, you should also try to get additional linear solvers, which can be done post-installation, regardless of how IPOPT was installed. We strongly recommend you to get at least the [HSL solver](http://www.hsl.rl.ac.uk/archive/index.html) MA27 (which is free). You will find instructions on that [here](Obtaining-HSL). When filling out the forms for obtaining HSL, please mention that you plan to use the routines with Ipopt/CasADi. Unfortunately, we cannot guarantee the stability of using the newer linear solvers (MA57, MA77, MA86 and MA97 that are only free for academics) since HSL has not granted us any maintenance license.

### Compiling IPOPT with support for parametric sensitivities (sIPOPT)
To compile support for parametric sensitivities in Ipopt you need to compile sIPOPT:
```
cd <ipopt_build_dir>/Ipopt/contrib/sIPOPT
make
sudo make install
```
The compilation of sIPOPT is known to fail if the AMPL interface was not compiled. So make sure to include the AMPL Solver Library (ASL) when compiling IPOPT. 

If the sIPOPT header files are not automatically installed, you can copy them manually to your IPOPT installation:
```
cp <ipopt_source_dir>/Ipopt/contrib/sIPOPT/src/*.hpp <ipopt_installation_dir>/include/coin/
cp <ipopt_source_dir>/Ipopt/src/Algorithm/*.hpp <ipopt_installation_dir>/include/coin/
```

The reduced Hessian calculator in sIPOPT only prints out the calculated reduced Hessian to screen. If you want to be able to retrieve it, you need to download and apply the [following patch](https://github.com/casadi/casadi/blob/master/misc/get_reduced_hessian.patch) to sIPOPT:
```
cd <ipopt_source_dir>
patch -p0 < path-to-get_reduced_hessian.patch
```

## Installing WORHP (optional)
[WORHP](http://worhp.de) is a large-scale SQP method which is free for academic use. To use it point an environment variable towards your WORHP installation (e.g. by adding `export WORHP=<PATH_TO_WORHP>` to your `.bashrc`. 

## Installing CPLEX (optional)
[IBM CPLEX](https://www.ibm.com/software/commerce/optimization/cplex-optimizer/) is a LP/QP solver with support for discrete decision variables, free for academic use. To use it, point an environment variable towards your CPLEX installation, e.g. by adding something like the following to your `.bashrc`:
```
export PATH=/opt/ibm/ILOG/CPLEX_Studio1263/concert/include:/opt/ibm/ILOG/CPLEX_Studio1263/cplex/include:/opt/ibm/ILOG/CPLEX_Studio1263/cplex/lib/x86-64_linux/static_pic:/opt/ibm/ILOG/CPLEX_Studio1263/concert/lib/x86-64_linux/static_pic:$PATH
```

## Building CasADi from sources

Check out CasADi from GitHub. We recommend you to check out the latest release, which is to be found in the `main` branch:
```
git clone https://github.com/casadi/casadi.git -b main casadi
```
For developers, or to get the latest bug fixes, there is also the `develop` branch, which is where the actual development takes place. Finally, there is the `tested` branch which contains the latest development version that has undergone and passed nightly testing.

If you need to install a particular version of CasADi, you can do so by checking out a "release tag":
```
git clone https://github.com/casadi/casadi.git casadi && cd casadi && git checkout 2.0.x
```

After the initial clone, you can update with:
```
git pull
```
If you are on the `master` branch, this will give you the latest release. If you have checked out a release tag, any updates will be backwards compatible.
***


Create a build directory for an out-of-source build:
```
cd casadi
mkdir build
cd build
```

Generate a makefile and build
```
cmake -DWITH_PYTHON=ON -DWITH_PYTHON3=ON ..
```
If you installed IPOPT, you should also include the flag `-DWITH_IPOPT=ON`

Look at the output and make sure that CMake was able to find the software that you wanted to use together with CasADi. If a certain software was not found correctly, edit the CMakeCache.txt file which should have been generated in your build directory. Note that CasADi will only compile interfaces to software it is able to locate. To install the CasADi Python interface in a local directory, change both the `PYTHON_PREFIX` and `CMAKE_INSTALL_PREFIX` to that directory.

**Important**: A common problem, especially on OSX, is that the paths corresponding to your Python installation are inconsistent, especially if you have multiple Python installations on your system. Check if the fields involving PYTHON or NUMPY are consistent: linking against the libpython2.7.so or libpython2.7.dylib from one Python distribution and the Python executable from another is bound to cause problems.

Now build CasADi from source:
```
make
sudo make install
```
The html API documentation is built as a separate target:
```
make doc
```
### Running casadi from python
If you installed CasADi's Python front-end into a non-standard location (by setting the flag `PYTHON_PREFIX`, see above), make sure that the module is in your Python path, e.g. by inserting 
` export PYTHONPATH=:${PYTHONPATH}:<python_prefix>` into your .bashrc file:

### Run unittest
You may run the unit tests to see if the installation was successful:
```
cd .. # Go back to the main casadi source directory
cd test/python
python alltests.py
```

### User installation and Python virtualenv

If you want to compile and install casadi to local path, without interfering with eventual system installation,
without using `sudo`, i.e. for developing purposes, you can run for example the following command: 
```
cd build
cmake -DWITH_PYTHON=ON -DPYTHON_PREFIX=../lib -DCMAKE_INSTALL_PREFIX=../lib  ..

make -j$(nproc) install
```
This will place the compiled library and the Python module in the local `./lib`.

If you are using a python virtualenv you can create a file called `easy-install.pth` in the following path:
```
<virtualenv-folder>/lib/<python-version>/site-packages/
```
inside the file you should add a line with the path of the casadi python module generated by `cmake`,
using the command about the path would be `<casadi-repo>/lib`
once activated the virtualenv a portable oneliner would be:
```
cd .. # go back to casadi repo main directory
echo "$(pwd)/lib" >> $(python -c 'import site, os; print(os.path.join(site.getsitepackages()[0],"easy-install.pth"))')
```

This will create a link between the compiled python module and the virtualenv
in this way every time cmake invoked a new version of casadi would be available through the virtualenv.

## Common problems 

`ImportError: /usr/lib/libipopt.so.0: undefined symbol: MPI_Init`

Install libmumps-seq-4.9.2 .

`/usr/include/coin/IpSmartPtr.hpp:18:4: error: #error "don't have header file for stddef"`

You have a [broken version](https://projects.coin-or.org/Ipopt/changeset/2005/trunk/Ipopt/src/Common/IpSmartPtr.hpp) of IPOPT ( 3.10.1 ), try updating. If you have installed IPOPT with a package manager, remove it and build it from sources.

In SWIG compilation: `Error: Missing #endif for conditional starting on ...`

You most likely have an old version of SWIG (1.3.29 or earlier). You can check the version with running `swig -version` in command-line. Try updating to a newer version. If you have installed SWIG with a package manager, remove it and build it from sources.

On using Ipopt: `Program received signal SIGSEGV, Segmentation fault in dgemm_()`
Your system's version of Blas is not compatible with Ipopt. Compile coinblas, the version that Ipopt
's buildsystem provides: recompile Ipopt version after running `./get.Blas` in `ipopt/ThirdParty/Blas` with the "--with-blas=BUILD" option.

On compiling Ipopt with "--with-blas=BUILD" option: `unknown symbol sgemm, stpsv`.
You have obtained HSL libraries with single precision support. Ipopt is not configured to make single precision routines available in coinblas. Two options to resolve this: 1) obtain a double precision copy of ma* . ( A version where `grep -i "sgemm" *.f` returns nothing) 2) manually edit the `Makefile.in` in `ipopt/ThirdParty/Blas`: at the locations were you find `dgemm.f` or `dgemm.lo`, add the corresponding single precision symbols: `sgemm.f` or `sgemm.lo`. Repeat if other symbols are missing.

<!-- Valid for old version of CasADi

Generating Python SWIG interface fails because `Python 3` is selected where casadi needs `Python 2.7` (happens for e.g., Arch Linux users). Provide the four following variables in the cmake command and let them point to the appropriate Python 2.7 paths: `PYTHON_EXECUTABLE, PYTHON_INCLUDE_DIR, PYTHON_LIBRARY, NUMPY_PATH`. Example of custom cmake-command: `cmake -DPYTHON_EXECUTABLE=/usr/bin/python2 -DPYTHON_INCLUDE_DIR=/usr/include/python2.7 -DPYTHON_LIBRARY=/usr/lib64/libpython2.7.so -DNUMPY_PATH=/usr/include/python2.7/numpy TEst-DWITH_PYTHON=ON ..`. Make sure that python 2.7 and the respective packages of `numpy, scipy, matplotlib` are installed on your system.
-->