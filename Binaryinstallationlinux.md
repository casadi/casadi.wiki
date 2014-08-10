## Installation on Linux (Ubuntu/Debian) - precompiled binaries for CasADi's Python front-end 

We are currently testing the distribution installers for Linux (Ubuntu/Debian), precompiled for Python 2.7. The binary includes the solvers that are distributed with the tool (Sundials, qpOASES, CSparse) as well as IPOPT (shipped with the MUMPS linear solver, other solvers are available via IPOPT's dynamic loader).

Start out by obtaining the recommended prerequisites via:

`sudo apt-get install libatlas3-base libgfortran3 liblapack3 libslicot0 python-numpy python-scipy python-matplotlib --install-recommends`

If you want an easy-to-use Python IDE with a Matlab-like usage, we also recommend you to install Spyder:

`sudo apt-get install spyder`

Download the file with `.deb` extension [from here](http://files.casadi.org) (navigate to the `debian-jessie-sid` subdirectory for 64-bit Ubuntu 14.04) and run the following command in the directory where you downloaded it:
`sudo dpkg -i <casadi*.deb>`

Note that `debian-jessie-sid` is for Ubuntu 14.04 (LTS) and might not work on other Debian/Ubuntu versions. The other subdirectory `Ubuntu-12.04` is for 32-bit Ubuntu 12.04 (LTS).