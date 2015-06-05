## Binaries for CasADi's Matlab front-end

This is in experimental phase.
On our [download page](http://files.casadi.org), you may find files  with the name format `casadi-matlabR2014b*.zip`. Download and unzip this file on your computer. You will end up with a directory like `C:\mystuff\casadi-matlabR2014b` that contains dll's, among other things.
There are two steps required at the moment to properly set  up the matlab interface: 
 * Add this directory (without `+casadi`) to your PATH environmental variable
 * Start Matlab (if it is running, restart) and add this directory (without `+casadi`) to your matlab path (use `addpath` or `pathtool`)

We very much appreciate bug reports concerning this binary.
Feel invited to test this out on other Matlab versions, too.

## Binaries for CasADi's Python front-end 

Installers (self-extracting `*.exe`) for Windows are supplied on the [download page](http://files.casadi.org). The binary includes the solvers that are distributed with the tool (Sundials, CSparse) as well as IPOPT (including the MUMPS linear solver, other linear solvers can be used via IPOPT's linear solver loader). Note that the binaries should work on *both* 32-bit and 64-bit systems.

To use it you need a Python distribution with the common scientific packages (`NumPy`, `SciPy`,  `matplotlib`, ...). Installing [Python(x,y)](https://code.google.com/p/pythonxy) should give you such a distribution with all required dependencies.

It is also possible to install the necessary packages independently, but we do not recommend this option. You will need (at least): `Python 2.7`, `NumPy`, `SciPy`, `setuptools`, `Pyreadline`, `ipython`, `PyQt4` and `Spyder`.

Once you have a Python installation in place, simply run the installer. There should be no other setup steps required.