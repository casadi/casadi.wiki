## Installation on Windows - precompiled binaries for CasADi's Python front-end 

We are currently testing the distribution [installers](http://files.casadi.org) for Windows. The binary includes the solvers that are distributed with the tool (Sundials, CSparse) as well as IPOPT (including the MUMPS linear solver, other linear solvers can be used via IPOPT's linear solver loader). Note that the binaries should work on *both* 32-bit and 64-bit systems.

To use it you need a Python distribution with the common scientific packages (`NumPy`, `SciPy`,  `matplotlib`, ...). Installing [Python(x,y)](https://code.google.com/p/pythonxy) should give you such a distribution with all required dependencies.

It is also possible to install the necessary packages independently, but we do not recommend this option. You will need (at least): `Python 2.7`, `NumPy`, `SciPy`, `setuptools`, `Pyreadline`, `ipython`, `PyQt4` and `Spyder`.

Once you have a Python installation in place, simply run the installer.
