In MATALAB, the index of the first element is 1, and so is in CasADi, if you use it from MATLAB.

```
>> A=casadi.DM([10,20,30])

A = 

[[10, 20, 30]]
>> A(1)

ans = 

10
```

In python, the index of the first element is 0, and so is in CasADi, if you use it from Python:

```
>>> import casadi
>>> A=casadi.DM([10,20,30])
>>> A[0]
DM(10)
```

This difference is important to keep in mind when you:
- convert code from MATLAB to Python, or the other way round,
- pass data or functions like `Function.save()` and `load()` between languages.

Internally, CasADi will use an indexing that starts with 0 (as usual in C++). When you print some objects in MATLAB, this can lead to confusion for the MATLAB user, so keep it in mind:

```
>> x=casadi.MX.sym('x',3,1)

x = 

x
>> x(1) %this is printed by CasADi, and follows the internal representation: 

ans = 

x[0]
```

Related bugs:

- https://github.com/casadi/casadi/issues/2975