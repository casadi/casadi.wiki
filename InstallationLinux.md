## Installation on LINUX 

* To get started quickly, start off by grabbing as many dependencies as possible from repositories.
 - Ubuntu: ` sudo apt-get install gcc gfortran git cmake liblapack-dev --install-recommends `
 - Fedora: ` sudo yum install gcc gcc-c++ gcc-gfortran git cmake lapack-devel `
* To compile the Python interface, you also need SWIG and a decent Python installation:
 - Ubuntu: ` sudo apt-get install swig ipython python-dev python-numpy python-scipy python-matplotlib --install-recommends`
 - Fedora: ` sudo yum install swig ipython python-devel numpy scipy python-matplotlib`
* If you want an easy-to-use Python IDE with a Matlab-like usage, we recommend you to install Spyder:
 - Ubuntu: ` sudo apt-get install spyder `
 - Fedora: ` sudo yum install spyder `
<!---
* If you wish to compile the Octave interface you need Octave with development headers:
 - Ubuntu: `sudo apt-get install swig octave3.2-headers `
 - Fedora: `sudo yum install swig octave-devel ` (note this [bug](https://sourceforge.net/apps/trac/casadi/ticket/405) however)
-->
* Install Third-party software that you wish to use from CasADi. Note the following:
 - The QP-solver qpOASES, the sparse direct linear solver CSparse and the integrator suite Sundials are included in CasADi and do not need to be installed separately.
 - See section on IPOPT below for installing IPOPT, including its sIPOPT extension
 - See section on WORHP below for instructions on installing WORHP.
* Download and install CasADi from GitHub, see below.

### Installing Ipopt (optional)

Ipopt can be downloaded and installed from repositories. We do recommend you, however, to download and compile Ipopt from sources. You will find instructions on how to do this on their [website](https://www.coin-or.org/Ipopt). Our experience is that installing Ipopt is very easy if you follow the installation instructions on website carefully, but very hard if you try to improvise. Here is a condensed version of the installation instructions:
- Download the latest version from SVN:
 * `svn co https://projects.coin-or.org/svn/Ipopt/stable/3.10 CoinIpopt`
- Get third-party dependencies via the provided script:
 * `cd CoinIpopt/ThirdParty`
 * `cd Blas && ./get.Blas && cd ..`
 * `cd Lapack && ./get.Lapack && cd ..`
 * `cd Metis && ./get.Metis && cd ..` (Graph Coloring tool used by e.g. Mumps)
 * `cd Mumps && ./get.Mumps && cd ..` (Sparse direct linear solver with permissive license)
- For the MA27 and MA57 linear solvers (strongly recommended), get the `ma27ad.f`, `ma57ad.f` and `mc19ad.f` source files from the [HSL archive](http://www.hsl.rl.ac.uk/archive/index.html) and copy into the `CoinIpopt/ThirdParty/HSL` directory. You might need to rename the files.
- Compile and install IPOPT. Compiling `-fPIC` often helps and so does avoiding compiling shared libraries:
 * `cd ..; mkdir build; cd build`
 * `../configure --prefix=/usr/local --disable-shared ADD_FFLAGS=-fPIC ADD_CFLAGS=-fPIC ADD_CXXFLAGS=-fPIC`
 * `make; sudo make install`
- Test if `pkg-config` is able to find your Ipopt installation:
 * `pkg-config --libs ipopt`
      
If this last test does not return your installed Ipopt libraries, you must set the variable `PKG_CONFIG_PATH`, e.g. by adding `export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:<your_ipopt_pkgconfig_path>` to your `.bashrc` or `.profile` file. `<your_ipopt_pkgconfig_path>` is the path where `ipopt.pc` of your Ipopt installation lives (typically `<ipopt_install_dir>/lib/pkgconfig`).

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

### Installing WORHP (optional)
[WORHP](http://worhp.de) is a large-scale SQP method which is free for academic use. To use it point an environment variable towards your WORHP installation (e.g. by adding `export WORHP=<PATH_TO_WORHP>` to your `.bashrc`. 

### Building CasADi from sources

Check out CasADi from GitHub. Since CasADi is still rapidly evolving, you must make a choice about what version to use. 

***
Option 1: Use the `tested` branch for the latest bug fixes (this is a snapshot of the latest develop version that has undergone and passed nightly testing):
```
git clone https://github.com/casadi/casadi.git -b tested casadi
```
Option 2: Check out an official release:
```
git clone https://github.com/casadi/casadi.git casadi && cd casadi && git checkout 1.7.x
```
Option 3: Check out the untested develop branch, mainly if you are a developer or plan to submit pull requests:
```
git clone https://github.com/casadi/casadi.git -b develop casadi
```

After the initial clone, you can in both cases update with:
```
git pull
```

When using the official release tag (option 2), any updates will be backwards compatible.
***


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

Look at the output and make sure that CMake was able to find the software that you wanted to use together with CasADi. If a certain software was not found correctly, edit the CMakeCache.txt file which should have been generated in your build directory. Note that CasADi will only compile interfaces to software it is able to locate. In particular, you might want to change `PYTHON_PREFIX` if you do not wish CasADi to be installed into your Python distribution.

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

If you installed CasADi's Python front-end into a non-standard location (by setting the flag `PYTHON_PREFIX`, see above), make sure that the module is in your Python path, e.g. by inserting 
` export PYTHONPATH=:${PYTHONPATH}:<python_prefix>` into your .bashrc file:

<!---
To generate the experimental Octave front-end, type:
```
make octave
```

To use the Octave front-end, make sure that the generated Octave module (casadi.oct) is in your Octave path, for example by adding the following lines to ~/.octaverc (create it if it doesn't already exist):
```
addpath('~/dev/casadi/trunk/build/lib');
```
-->

The html API documentation is built as a separate target:
```
make doc
```

You may run the unittests to see if the installation was successful:
```
cd .. # Go back to the main casadi source directory
cd test/python
python alltests.py
```

### Common problems 

`ImportError: /usr/lib/libipopt.so.0: undefined symbol: MPI_Init`

Install libmumps-seq-4.9.2 .

<!---
`fatal error: octave/oct.h: No such file or directory`

Install octave3.2-headers (Ubuntu) or octave-devel (Fedora). See also the following [bug](https://sourceforge.net/apps/trac/casadi/ticket/405) in CasADi's build system.
-->

`/usr/include/coin/IpSmartPtr.hpp:18:4: error: #error "don't have header file for stddef"`

You have a [broken version](https://projects.coin-or.org/Ipopt/changeset/2005/trunk/Ipopt/src/Common/IpSmartPtr.hpp) of IPOPT ( 3.10.1 ), try updating. If you have installed IPOPT with a package manager, remove it and build it from sources.

In SWIG compilation: `Error: Missing #endif for conditional starting on ...`

You most likely have an old version of SWIG (1.3.29 or earlier). You can check the version with running `swig -version` in command-line. Try updating to a newer version. If you have installed SWIG with a package manager, remove it and build it from sources.

On using Ipopt: `Program received signal SIGSEGV, Segmentation fault in dgemm_()`
Your system's version of Blas is not compatible with Ipopt. Compile coinblas, the version that Ipopt
's buildsystem provides: recompile Ipopt version after running `./get.Blas` in `ipopt/ThirdParty/Blas` with the "--with-blas=BUILD" option.

On compiling Ipopt with "--with-blas=BUILD" option: `unknown symbol sgemm, stpsv`.
You have obtained HSL libraries with single precision support. Ipopt is not configured to make single precision routines available in coinblas. Two options to resolve this: 1) obtain a double precision copy of ma* . ( A version where `grep -i "sgemm" *.f` returns nothing) 2) manually edit the `Makefile.in` in `ipopt/ThirdParty/Blas`: at the locations were you find `dgemm.f` or `dgemm.lo`, add the corresponding single precision symbols: `sgemm.f` or `sgemm.lo`. Repeat if other symbols are missing.


 