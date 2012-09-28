## Installation on Windows - precompiled binaries for CasADi's Python front-end 

We are currently testing the distribution of precompiled binaries for Windows. In the [files directory](https://sourceforge.net/projects/casadi/files/) you will find a precompiled version of CasADi for Win32 and Python 2.7. The binary includes both Sundials and Ipopt (albeit only with the Mumps linear solver due to license restrictions).

To use it you need a Python distribution with the common scientific packages (`NumPy`, `SciPy`,  `matplotlib`, ...). Installing [Python(x,y)](http://www.pythonxy.com) should give you such a distribution with all required dependencies.

Alternatively, you can install the necessary packages independently. You will need (at least): `Python 2.7`, `NumPy`, `SciPy`, `setuptools`, `Pyreadline`, `ipython`, `PyQt4` and `Spyder`.

Once you have a Python installation in place, simply unpack the zip file to somewhere in your Python path (e.g. C:\\Python2.7\\Lib\\site-packages).

