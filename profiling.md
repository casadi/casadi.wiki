Profiling is the process of finding out what the execution time of each line of code or method is. This allows you to spot bottlenecks.
This may also be referred to as*benchmarking*.

## How to profile a CasADi C++ program? 

Compile CasADi and you C++ program with a `-pg` flag.

## How to profile a CasADi python program? 

```
python -m cProfile -o stats.prof myscript.py
runsnake stats.prof
```

