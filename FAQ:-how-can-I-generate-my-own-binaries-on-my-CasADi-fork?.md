The .github/workflow/binaries.yml github action should be enough to automatically get binaries. You may need to enable Github Actions for your fork first.

1. fork the casadi repository and enable github actions from the actions tab
2. select the branch release 3.6.4 or which ever version you want to use
3. go to .github/workflows and edit the binaries.yml file in the ```env:``` key section (this contains instruction to build the package from source for different OS, interface and architectures) 
4. Push the changes to trigger the workflow. 
5. From the homepage of the fork, go to releases page and required files/binaries will be available.
6. I used the tarball file to install casadi using pip.

```
Eg. Enable openmp support for 3.6.4 for windows builds

Edit the following in env: key.

build_flags_windows: "-DWITH_OPENMP=ON -DWITH_COMMON=OFF -DWITH_BUILD_REQUIRED=ON -DWITH_BUILD_BONMIN=OFF -DWITH_BONMIN=OFF -DWITH_IPOPT=ON -DWITH_BUILD_IPOPT=ON -DWITH_BUILD_LAPACK=ON -DWITH_LAPACK=ON -DWITH_MUMPS=ON -DWITH_CLP=ON -DWITH_BUILD_CLP=ON -DWITH_CBC=OFF -DWITH_BUILD_CBC=OFF -DWITH_THREAD=ON -DWITH_QPOASES=ON -DWITH_HPIPM=ON -DWITH_BLASFEO=ON -DWITH_BUILD_HPIPM=ON -DWITH_BUILD_BLASFEO=ON -DWITH_HIGHS=ON -DWITH_BUILD_HIGHS=ON -DWITH_BUILD_SPRAL=ON -DWITH_SPRAL=ON -DWITH_PROXQP=ON -DWITH_OSQP=ON -DWITH_SUPERSCS=ON -DWITH_KNITRO=OFF -DWITH_MOCKUP_KNITRO=OFF -DWITH_CPLEX=OFF -DWITH_MOCKUP_CPLEX=OFF -DWITH_GUROBI=OFF -DWITH_MOCKUP_GUROBI=OFF -DWITH_HSL=OFF -DWITH_MOCKUP_HSL=OFF -DWITH_WORHP=OFF -DWITH_MOCKUP_WORHP=OFF -DWITH_SUNDIALS=ON -DWITH_BUILD_SUNDIALS=ON -DWITH_BUILD_CSPARSE=ON -DWITH_BUILD_METIS=ON -DWITH_BUILD_BLASFEO=ON -DWITH_BUILD_SUPERSCS=ON -DWITH_BUILD_OSQP=ON -DWITH_BUILD_EIGEN3=ON -DWITH_BUILD_SIMDE=ON -DWITH_BUILD_PROXQP=ON -DWITH_SNOPT=OFF -DWITH_MOCKUP_SNOPT=OFF -DWITH_AMPL=ON -DWITH_BLOCKSQP=ON -DWITH_SLEQP=ON -DWITH_SLEQP_BUILD=ON -DWITH_ALPAQA=ON -DWITH_BUILD_ALPAQA=ON"```

```

Easiest and reliable method to build the package from source as build instructions are written by developers and tested for each release.