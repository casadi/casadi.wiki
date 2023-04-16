
If you get something like this, with a hang:

```
MUMPS returned INFO(1) = -9 and requires more memory, reallocating.  Attempt 1
  Increasing icntl[13] from 1000 to 2000.
MUMPS returned INFO(1) = -9 and requires more memory, reallocating.  Attempt 2
  Increasing icntl[13] from 2000 to 4000.
MUMPS returned INFO(1) = -9 and requires more memory, reallocating.  Attempt 3
  Increasing icntl[13] from 4000 to 8000.
MUMPS returned INFO(1) = -9 and requires more memory, reallocating.  Attempt 4
  Increasing icntl[13] from 8000 to 16000.
```

- You can try to update CasADi to the latest build that comes with a fresh Ipopt.
- You can try [HSL](https://www.hsl.rl.ac.uk/ipopt/) solvers for Ipopt. 