## Installation on Mac OS X 
Start out by installing all the dependencies using a package handler. We strongly recommend you to use Homebrew, especially if you have OS X 10.9 or newer. We also provide instructions for Macports.

### Getting the dependencies via Homebrew (recommended option)
[Homebrew](http://brew.sh/) is a package manager for Mac that greatly simplifies the installation of open source software. It is similar to Macports (below), but avoids many of its problems, e.g. by installing in a standard location (typically /usr/local) and by using the system compiler and system Python installation. Instructions:
 * Install Homebrew as described on the [website](http://brew.sh/)
 * "Tap" homebrew science to be able to install packages such as cmake, octave,... :
   - `brew tap homebrew/science`
 * Brew at least the following:
   - `brew install wget swig gfortran cmake`
 * For the Python front-end, brew Python (this includes the Python package managed pip, see below):
   - 'brew install python`
 * For the Octave front-end, brew Octave (this includes development headers):
   - `brew install octave`
 * Other useful development tools:
   - `brew install gcc48 valgrind homebrew/dupes/gdb`
   - If gdb does not work out-of-the-box, you might need to "codesign" gdb as described in in e.g. appendix 1 of the GNAT User’s Guide (http://gcc.gnu.org/onlinedocs/gnat_ugn_unw.pdf).
 * Run `brew doctor` to make sure that your installation was successful and if there are some name conflicts that need to be resolved.
 * Homebrew relies on standard Python packaging management. We recommend you to use pip:
   - `pip install ipython matplotlib numpy scipy`

### Getting the dependencies via Macports
As an alternative you can use Macports to get the dependencies. This can be an option if you already have Macports on your system. Instructions:
 * Install Macports from the [website](http://www.macports.org/)
 * Update macports using `sudo port -v selfupdate` and `sudo port upgrade outdated`
 * Install dependencies (takes a long time!):
   - `sudo port install wget python27 py27-ipython gcc47 py27-numpy py27-scipy py27-matplotlib git swig cmake py27-spyder`
 * Select Python and GCC installation:
   - `sudo port select --set ipython ipython27`
   - `sudo port select --set python python27`
   - `sudo port select --set gcc mp-gcc47`
 * Copy the following lines to ~/.profile in order to get Spyder working
   - `export LANG=en_US.UTF-8`
   - `export LC_CTYPE=en_US.UTF-8`
 * Close the terminal and open up a new one

### Compiling CasADi
Once the dependencies are in place, third party (optional) dependencies such as IPOPT and CasADi can be downloaded and installed exactly as for [Linux](InstallationLinux).