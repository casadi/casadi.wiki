It is very common for one to have a piece of numerical code lying around in Python/Matlab/C++ that needs to end up inside a CasADi optimization problem.

There is a whole chapter in the Users Guide devoted to this topic: https://web.casadi.org/docs/#document-custom

The easiest way to start is with Callbacks:

Example in Python:
https://github.com/casadi/casadi/blob/main/docs/examples/python/callback.py

Example in Matlab:
https://github.com/casadi/casadi/blob/main/docs/examples/matlab/callback.m
https://github.com/casadi/casadi/blob/main/docs/examples/matlab/MyCallback.m

The purpose of `Callback` is to make custom Functions accessible to Python/Matlab users.
If you are using CasADi in C++ or if you are a library developer, the solution using `external` is superior (maintainability, efficiency).
