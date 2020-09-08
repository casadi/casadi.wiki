Starting from CasADi 3.5.5, the release notes contain information in tabular form.

For example:
| software        | version  | library | license env | build env  |
| ------------- |:-------------:| -----:|---:| -----:|
| IPOPT      | 3.12.3 | shipped | / | / |
| SNOPT    | 7.7 | libsnopt7.so/snopt7.dll |  SNOPT_LICENSE | SNOPT |
| WORHP    | 1.13 | libworhp.so/worhp.dll  | WORHP_LICENSE_FILE | WORHP |
| KNITRO    | 10.3 | libknitro1030.so/knitro1032.dll | / | KNITRO |
| CPLEX     | windows/mac: 12.8.0, linux:12.6.3 |  libcplex1263.so /  libcplex1280.dll | ILOG_LICENSE_FILE |  CPLEX |
| GUROBI |  6.5.0 |   libgurobi65.so/gurobi65.dll | GRB_LICENSE_FILE | GUROBI_HOME |

 * CasADi should be run from an environment where the corresponding _library_ is found.

   In practice, amend/set environmental variable LD_LIBRARY_PATH (linux), PATH (windows) or DYLD_LIBRARY_PATH (mac) with the folder on your computer that contains the `.so`/`.dll`/`.dylib`.
   It may not be enough to update this environmental variable in an already-running Python/Matlab session. You probably need to start a fresh session from an environment that already declares these.
   If you have a slightly differently versioned library at your disposal, you *might* get lucky renaming it to the expected _library_
   The table is manually updated and might have mistakes in it. You can verify exactly which library your copy of CasADi requires by inspecting e.g. `libcasadi_nlpsol_worhp.so` with `ldd` (linux), or `libcasadi_nlpsol_worhp.dll` with `depends.exe`, or `libcasadi_nlpsol_worhp.dylib` with `otool -L`.
   The library itself my have further dependencies that need to be in the search path. To be sure, check with the above-mentioned inspection tools.
 * For some software, a license file should be declared by means of an environmental variable named _license var_.
 * For source builds, you need to run cmake from an environment that declares the corresponding _build env_