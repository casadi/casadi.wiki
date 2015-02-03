Snippets of python code + output in the API intend to make CasADi project more accessible. An example can be seen here.

It is very easy for users to add such snippets: just browse [our repo](https://github.com/casadi/casadi/tree/master/casadi/core) for `*.hpp` files that contain the function you'd like to document and add/extend the doxygen documentation as follows:
```
/** \brief foo

    \doctest
    print 123
    print SX.sym("x")
    \doctestout
    123
    x
    \enddoctest
*/
void foo();
```


Note: no '*' symbols in the lines with the doctests

The code will be formatted nicely in the api docs, and, more crucially
will end up (*) in the Python docstrings as:
```
"""
>>> print 123
>>> print SX.sym("x")
123
x
""""
```
This is unittested as `python -m doctests -v casadi.py` by casadibot every night

(*) casadibot does this with `make doxexport` in docs/api
