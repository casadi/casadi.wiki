The IPOPT solver comes with a feature to detect the presence of 'libhsl.so' at runtime.
Here is a report on how to obtain this 'libhsl.so'. Once you have it you should just append the directory where it resides to the LD_LIBRARY_PATH environment variable.

 1. Obtain the proprietary source coinhsl package from http://www.hsl.rl.ac.uk/ipopt/
 2. Download a recent IPOPT. We'll need it to obtain coinmetis.so
 3. unpack and navigate to ThirdParty/Metis
 4. configure, make and install coinmetis.so
 5. unpack the coinhsl package and navigate into the coinhsl
 6. `$> ./configure LIBS=-lcoinmetis LDFLAGS=-L(path where coinmetis can be found)`
 7. `$> make`
 8. `$> cp .libs/libcoinhsl.so (hsl_install_directory)/libhsl.so`  (libhsl.dylib for OSX users)
 9. use LD_LIBRARY_PATH=(hsl_install_directory) when run your casadi programs (DYLD_LIBRARY_PATH for OSX users)

If you get errors about `dtrmm_` not being found, try adding `-llapack` to your configure command.
