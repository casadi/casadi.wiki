## Binaries for CasADi's Matlab front-end

This is in experimental phase.
On our [download page](http://files.casadi.org), you may find files  with the name format `casadi-matlabR2014b*.tar.gz`. Download and unzip this file on your computer. You will end up with a directory like `/home/user/casadi-matlabR2014b`. Simply add this directory (without `+casadi`) to your matlab path (use `addpath`+`savepath` or `pathtool`)

We very much appreciate bug reports concerning this binary.
Feel invited to test this out on other Matlab versions, too.

## Binaries for CasADi's Python front-end

We provide distribution installers for Linux (Ubuntu/Debian), precompiled for Python 2.7. The binary includes the solvers that are distributed with the tool (Sundials, qpOASES, CSparse) as well as IPOPT (shipped with the MUMPS linear solver, other solvers are available via IPOPT's dynamic loader).

Start out by obtaining the recommended prerequisites via:

`sudo apt-get install libatlas3-base libgfortran3 liblapack3 libslicot0 python-numpy python-scipy python-matplotlib --install-recommends` (for Ubuntu 14.04)

`sudo apt-get install libgfortran3 liblapack3gf python-numpy python-scipy python-matplotlib --install-recommends` (for older Ubuntu)

If you want an easy-to-use Python IDE with a Matlab-like usage, we also recommend you to install Spyder:

`sudo apt-get install spyder`

Download the file with `.deb` extension [from here](http://files.casadi.org) (navigate to the `debian-jessie-sid` subdirectory for 64-bit Ubuntu 14.04, or `Ubuntu-12.04` subdirectory for 32-bit/64-bit Ubuntu 12.04 (LTS) or newer) and run the following command in the directory where you downloaded it:
`sudo dpkg -i <casadi*.deb>`