## Installation on Windows - compiling from sources 

**NOTE: this page is for a from-source install (useful if you want to contribute to CasADi).
If you just want to evaluate CasADi quickly, use [a binary install](http://install.casadi.org).**

Building CasADi from sources of Windows is difficult and we do not recommend this option for non-expert users. If you need a CasADi source build on a Windows computer, your best bet to install a [Ubuntu 14.04](http://releases.ubuntu.com/14.04/) [Virtualbox](https://www.virtualbox.org/) and then follow the installation instructions for Linux, either using the [binary installers](http://install.casadi.org) or [building from sources](InstallationLinux).

That being said, if you are sure that you want to build CasADi on a Windows machine, there are a number of different ways to proceed. The way we recommend is to compile the tool with the MinGW compiler using MSYS. The easiest way to do this is using [JModelica.org](http://www.jmodelica.org/)'s software development kit (SDK). Follow the instructions on their website. The JModelica.org SDK will require you to install Python. If you choose to install [Python(x,y)](http://www.pythonxy.com), then you will get a complete Python installation with all the packages that you will need to get started, including the recommended Python IDE Spyder.