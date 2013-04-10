## Installation on Linux - precompiled binaries for CasADi's Python front-end 

We are currently testing the distribution installers for Linux, precompiled for Python 2.7. The binary includes the solvers that are distributed with the tool (Sundials, qpOASES, CSparse) as well as Ipopt (albeit only with the Mumps linear solver due to license restrictions).

Prerequisites: `sudo apt-get install libgfortran3 python-numpy`

Download the file with `.deb` extension [from here](https://sourceforge.net/projects/casadi/files/CasADi) and run the following command in the directory where you downloaded it:
`sudo dpkg -i <casadi*.deb>`
