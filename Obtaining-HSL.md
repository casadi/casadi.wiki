The IPOPT solver comes with a feature to detect the presence of 'libhsl.so'/'libhsl.dll' at runtime.
Here is a report on how to obtain this 'libhsl.so'/'libhsl.dll'. 

Once you have it you should just append the directory where it resides to the LD_LIBRARY_PATH environment variable (or DYLD_LIBRARY_PATH on OSX), or alternatively on Windows, copy the dll and its depedencies into the casadi install directory (e.g. C:\Python27\Lib\site-packages\casadi)

## Binaries
Obtain pre-compiled libraries as a tar/zip file from http://www.hsl.rl.ac.uk/ipopt/
Note that the Win32 bit version works fine on a 64 bit machine, too.

## Compile from source

The following instructions work on Linux/Mac and Msys environment on Windows.

 1. Obtain the proprietary source coinhsl package from [http://www.hsl.rl.ac.uk/ipopt/](http://www.hsl.rl.ac.uk/ipopt/). When filling out the forms, please mention that you plan to use the routines with Ipopt/CasADi. Note that, unfortunately, we cannot guarantee the stability of using the newer linear solvers (MA57, MA77, MA86 and MA97 that are only free for academics) since HSL has not granted us any maintenance license.
 2. `wget http://glaros.dtc.umn.edu/gkhome/fetch/sw/metis/OLD/metis-4.0.3.tar.gz`
 3. `tar -xvf metis-4.0.3.tar.gz`
 4. unpack the coinhsl package and navigate into the coinhsl
 5. `mv ../metis-4.0.3 .`
 6. `$> ./configure --prefix=(where_you_want_to_install) LIBS="-llapack" --with-blas="-L/usr/lib -lblas" CXXFLAGS="-g -O2 -fopenmp" FCFLAGS="-g -O2 -fopenmp" CFLAGS="-g -O2 -fopenmp"` (for Windows, make sure to use forward slashes in paths. Also for Windows, you probably need to compile and include -lcoinblas and -lcoinlapack as well)
 7. `$> make`
 8. `$> make install`
 9. rename libcoinhsl.so to libhsl.so (libcoinhsl.dylib -> libhsl.dylib on OSX):

    `$> ln -s (hsl_install_directory)/libcoinhsl.so (hsl_install_directory)/libhsl.so`
 10. Use LD_LIBRARY_PATH=(hsl_install_directory) when run your casadi programs (DYLD_LIBRARY_PATH for OSX users). The most common way is to add something like this to your `.bashrc` or `.bash_profile`

    `export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:(hsl_install_directory/lib)`

If you get errors about `dtrmm_` not being found, try adding LIBS=`-llapack` to your configure command.
The configure command I use is:
`./configure --prefix=/home/ghorn/coinhsl/install_here_pls LIBS="-llapack" --with-blas="-L/usr/lib -lblas" CXXFLAGS="-g -O2 -fopenmp" FCFLAGS="-g -O2 -fopenmp"`

### threaded
Since you went to the trouble of compiling with `-fopenmp`, you should `export OMP_NUM_THREADS=7` or something so that HSL knows to go faster.