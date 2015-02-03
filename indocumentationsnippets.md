Snippets of python code + output in the API intend to make CasADi project more accessible. An example can be seen [in the API docs](http://casadi.sourceforge.net/api/html/df/d79/classcasadi_1_1SXFunction.html#ac5661b76939451fa1c88d324dbcf4667).

It is very easy for users to add such snippets: once you [locate the correct Doxygen lines](contribute#Documentation), use the following syntax to add code:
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

Note: no '*' symbols in the lines with the doctests.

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
