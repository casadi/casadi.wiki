# Release notes

## More efficient matrix multiplication

CasADi was historically targeted to small/medium heterogeneous dynamic systems, with the appearance of dense-dense multiply being typically rare and not a computational bottleneck (though large sparse-sparse multiply do play important roles).
 * CasADi runtime now has a specialization for dense-dense multiply (only codegen had it so far)
 * CasADi runtime and codegen now have a specialization for dense-sparse multiplication.
 * CasADi runtime and codegen `mtimes` now take an extra 'blas argument':

The following 
```python
  mtimes(A, B)                    # default: built-in reference kernel (triple loop)                                                                                                       
  mtimes(A, B, "reference")       # same -- explicit                                                                                                                                    
  mtimes(A, B, "classic")         # Uses whatever was built into casadi via WITH_LAPACK (typically openblas)                                                                                                     
  mtimes(A, B, "blasfeo")         # uses blasfeo     
```
The `blas` argument is ignored when dealing with sparse matrices

## Thread-safety in codegen: checkout/release

There was a longstanding issue (#2463) that finally got tackled.
It is now safe to evaluate code-generated non-trivial Functions (ie. with  memory objects, such as nlp/qp solvers) in a multi-threaded context.

The ingredients are:
 * Make sure the consumer of the generated code calls incref/decref from the main thread.
 * Pass 'thread_safe' true option in the code-generation step. This will inject generic mutex facilities into the generate code
 * When compiling, choose pass one of these compiler definitions: `-DCASADI_THREAD_TYPE=CASADI_THREAD_TYPE_POSIX`, `-DCASADI_THREAD_TYPE=CASADI_THREAD_TYPE_C11`, `-DCASADI_THREAD_TYPE=CASADI_THREAD_TYPE_OMP` or `-DCASADI_THREAD_TYPE=CASADI_THREAD_TYPE_WINDOWS`
 * When compiling, specify the maximum number of threads with e.g.: `-DCASADI_MAX_NUM_THREADS=2`

## DaeBuilder / FMI interoperability
 * The `DaeBuilder.export_fmu` function now returns a dictionary with the relative path for each generated file instead of just a list of generated files.
 * FMUs exported from CasADi now contains the serialized CasADi expressions defined by a so-called FMI Layered Standard. If the same FMU is imported into CasADi, a symbolic DaeBuilder instance instead of a standard (black-box C API) instance is created.

## Solvers
 * FICO Xpress, Mosek, madNLP (major upgrade by @apozharski ; Anton Edvinovich Pozharskiy ), UNO (contribution by @david0oo; David Kiessling) 