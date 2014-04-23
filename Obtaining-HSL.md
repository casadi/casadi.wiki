The IPOPT solver comes with a feature to detect the presence of 'libhsl.so' at runtime.
Here is a report on how to obtain this 'libhsl.so'. Once you have it you should just append the directory where it resides to the LD_LIBRARY_PATH environment variable.

 # Obtain the proprietary source coinhsl package from http://www.hsl.rl.ac.uk/ipopt/
 # Download a recent IPOPT. We'll need it to obtain coinmetis.so
 # unpack and navigate to ThirdParty/Metis
 # configure, make and install coinmetis.so
 # unpack the coinhsl package and navigate into the coinhsl
 # `$> export LIBS=-lcoinmetis;export LDFLAGS=-L(path where coinmetis can be found)`
 # `$> make`
 # `$> cp .libs/libcoinhsl.so (hsl_install_directory)/libhsl.so`
 # use LD_LIBRARY_PATH=(hsl_install_directory) when run your casadi programs

