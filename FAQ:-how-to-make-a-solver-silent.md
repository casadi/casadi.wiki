See also [[FAQ: how to pass options to solvers]]

There is a universal options that influences printing: `print_time` (set it to false).

For ipopt, there is `print_level` (set it to `0`)

Typical Python:
```python
options = {"print_time": False, "ipopt": {"print_level": 0}}
```

Typical Matlab:
```matlab
options = struct;
options.print_time = false;
options.ipopt.print_level = 0;
```

Other solvers: 
- [qpOASES (in BlockSQP)](https://github.com/casadi/casadi/discussions/3521#discussioncomment-8067418)
- [OSQP](https://github.com/casadi/casadi/discussions/3174)

Other descriptions: suppress solver output, no printing, restrict printing, reduced verbosity