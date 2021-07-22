This means that the shared library who's name starts with `casadiMEX.mex*` was not loadable by Matlab

Typical failure cases:
 * Using a binary archive of CasADi (downloaded from http://install.casadi.org) which does not match the running operating system (e.g. attempting to run a Linux archive on Windows)
 * Running a 32bit OS and having downloaded a CasADi archive that is meant for 64bit ( note: http://files.casadi.org/ sometimes provides extra variants not displayed in the table of http://install.casadi.org )
 * Your version of Matlab is older than the version mentioned in the archive name
 * Unzipping of the archive was interrupted and the "casadiMEX.mex*" is not present or corrupted, or one of its dependencies is not present or corrupted
 * Dependencies of libraries shipped in CasADi are not resolvable. Check using `ldd` on Linux or "dependency walker" on Windows