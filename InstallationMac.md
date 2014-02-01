## Installation on Mac OS X 

**NOTE: An attractive alternative to the below is to use Homebrew. The instructions have yet to be updated, but you can find some pointers on [https://github.com/casadi/casadi/issues/875](https://github.com/casadi/casadi/issues/875).**

We recommend you to install CasADi using the Macports package handler. Here are the instructions:

    * Install Macports from the website website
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
    * Download and install IPOPT and other third party (optional) dependencies exactly as for [InstallationLinux Linux].
    * Download and install CasADi from GitHub:
      - `git clone https://github.com/casadi/casadi.git -b tested casadi`
      - `cd casadi; mkdir build; cd build;`
      - `cmake ..; make all python; sudo make install_python` (installs into your Python paths)
      - or `cmake -DPYTHON_PREFIX=<where-to-put-casadi-module>  ..; make all python; make install_python` (custom location)