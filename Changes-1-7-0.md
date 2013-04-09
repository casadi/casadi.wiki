## Changes from version 1.6.0beta to trunk

* The input/output signature of NLPSolver and derived classes has changed, see #566, you can use the conversion script located at `misc/update_nlp_solver_signature.sh` to update your existing code. To run it, issue `sh <path_to_casadi>/misc/update_nlp_solver_signature.sh` in the root of the directory that needs to be updated.