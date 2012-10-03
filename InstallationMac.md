## Installation on Mac OS X 

We recommend you to install CasADi using the Macports package handler. Here are the instructions:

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
      - `mkdir build; cd build; ../configure --prefix=/usr/local --disable-shared`
    * Download and install CasADi from SVN
      - `svn co https://casadi.svn.sourceforge.net/svnroot/casadi/trunk casadi`
      - `mkdir build; cd build; cmake ..; make all python; sudo make install_python`
         **Warning: `sudo make install_python` will install CasADi into your system Python paths (e.g. /usr/local), #475**

