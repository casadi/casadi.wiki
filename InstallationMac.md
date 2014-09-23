# Installation on Mac OS X 
Start out by installing all the dependencies using a package handler. We strongly recommend you to use Homebrew, as described below. There are also [legacy instructions](HomebrewInstallation) available on how to get the dependencies you need via Macports, but we don't recommend this option.

## Getting the dependencies via Homebrew (recommended option)
[Homebrew](http://brew.sh/) is a package manager for Mac that greatly simplifies the installation of open source software. It is similar to Macports (below), but avoids many of its problems, e.g. by installing in a standard location (typically /usr/local) and by using the system compiler and system Python installation. Instructions:
 * Install Homebrew as described on the [website](http://brew.sh/). At the end of installation, run `brew doctor` and resolve any issues appearing.
 * "Tap" homebrew science to be able to install packages such as cmake:
   - `brew tap homebrew/science`
 * Brew at least the following:
   - `brew install wget swig gcc cmake pkg-config`
 * Other useful development tools:
   - `brew install valgrind homebrew/dupes/gdb`
   - If gdb does not work out-of-the-box, you might need to "codesign" gdb as described in in e.g. appendix 1 of the GNAT User’s Guide (http://gcc.gnu.org/onlinedocs/gnat_ugn_unw.pdf).
 * Run `brew doctor` to make sure that your installation was successful and if there are some name conflicts that need to be resolved.
 * If you plan to use CasADi from Python (recommended), you need a Python environment with some standard numerical packages. For this you can either use the Python that is distributed with OS X or obtain a Python using homebrew. The Homebrew Python comes with the pip package manager, otherwise you have to install it separately. Use of other Python distributions (e.g. downloaded from the Python website) is **strongly discouraged**.
   - Option 1 (use system Python): `easy_install pip`
   - Option 2 (use Homebrew Python, comes with pip): `brew install python`
 * (Python) Obtain ipython (interactive Python shell) as well as the Python packages matplotlib, numpy and scipy from pip:
   - `pip install ipython matplotlib numpy scipy`

## Interactive development environment
One of the main benefits of using Python is the ability to work interactively. To do this efficiently, we recommend you to obtain an interactive Python environment such as the Ipython Notebook or Spyder. You will find the installation instructions below.

### Option 1: Ipython Notebook
The Ipython Notebook gives a convenient way to interact with Python by writing notebooks, similar to what you may be used from e.g. Maple or Mathematica. You obtain it from pip:
  * `pip install pyzmq jinja2 tornado ipython[notebook]`

### Option 2: Spyder
Spyder gives you a MATLAB-like development environment for Python. We recommend you to obtain it from pip **and not download it from the Spyder website**:
  * `pip install sphinx spyder`

If you try to launch Spyder (e.g. by issuing ´spyder´ from the command line), you will probably get an error message telling you to install PyQt4. This can be done as follows:
  * `brew install pyqt`
  * `brew linkapps`

Pay attention to the warning messages. You might need to modify your Python paths to get everything working.

## Installing IPOPT (recommended if you plan to solve optimal control problems)
IPOPT can either be obtained from a package manager, downloaded as a binary or compiled from sources. On OS X, we recommend you to obtain IPOPT from Homebrew:
 * `brew install ipopt --with-openblas` (go for a long coffee break)

If you wish to build IPOPT from sources, just follow the instructions for [Linux](InstallationLinux).

## Compiling CasADi
Once the dependencies are in place, third party (optional) dependencies such as IPOPT and CasADi can be downloaded and installed exactly as for [Linux](InstallationLinux).