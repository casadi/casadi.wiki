* `Compiler` -> `Importer`
* `qpsol` got a sibling `conic`
* jitting NLPs is now much easier, just set the 'jit' option on `nlpsol`

Changes to the binaries
 - `with_openmp` flag enabled for all builds
 - bumped the minimal OS version of debian builds to 14.04 LTS (was 12.04 LTS)

New interfaces:
 - bonmin mixed integer NLP Solver (included in binaries)
 - blocksqp NLP Solver (included in source/binaries)
 - ma27 linear solver

New target language:
 - octave

Version table for binaries
 * snopt:  version 7.5-1.2 (June 2015). Build flags: with-c, with-64 (see [build script](https://github.com/casadi/testbot/blob/d48b5570050255fedb6e9f8684536f3a09015e24/recipes/snopt75.sh))