A great location to search/browse through options is the Python API at https://web.casadi.org/python-api/ .

There, you'll find multiple tables annotated with "List of available options".

There are still some contexts where options are currently undocumented, and also subject to change between releases.

For codegenerator, you may look at the source code: https://github.com/casadi/casadi/blob/3.6.4/casadi/core/code_generator.cpp#L60C6-L104
For gradient/jacobian/hessian/forward/reverse operations on expressions, the options are passed on to a helper `Function` created from those expressions. Potential `helper_options` are passed along to AD operations on that Function which in turn accept options like https://github.com/casadi/casadi/blob/3.6.4/casadi/core/x_function.hpp#L424-L433 and/or generic Function options.

See also: [[FAQ: how to pass options to solvers]]