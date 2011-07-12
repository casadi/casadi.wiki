Ordered from very important to minor, here are some design decisions on which CasADi is based:

## MX should mirror SXMatrix as close as possible 
This is why indexing into SXMatrix returns a 1x1 matrix, rather than SX. The same holds for DMatrix
## CasADi core classes should have a limited and stable set of methods 
[source:trunk/casadi CasADi core] classes should quickly become stable. Casadi should stay feature minimal, small, easy to maintain. Extra features should go in the *_tools.{c,h}pp files. These "tools collections" can grow larger and larger, and eventually can be split into multiple files.
Growth on [source:trunk/interfaces CasADi interfaces] has no restrictions.

## The mapping from CasADi C++ to a hosted language should be close to 1-to-1 

## Before a new release, including minor releases, make sure to check all the points in the [ReleaseChecklist release checklist] 

## No external dependencies are allowed in the core 
It is important that the core of CasADi remains completely stand-alone.

