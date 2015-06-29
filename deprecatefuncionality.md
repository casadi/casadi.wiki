This document is intended for developers.

Put your class/function/method in the following Doxygen conditional:

```
/// \cond DEPRECATED

....


/// \endcond
```

"[DEPRECATED]" will be automatically added to the docstring in swig.
Warnings will be raise in user code; errors will be raised in unittests.