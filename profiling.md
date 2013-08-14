Profiling is the process of finding out what the execution time of each line of code or method is. This allows you to spot bottlenecks.
This may also be referred to as _benchmarking_

## How to profile a CasADi C++ program? 

Compile CasADi and your C++ program with a `-pg` flag.

## How to profile a CasADi python program? 

```
python -m cProfile -o stats.prof myscript.py
runsnake stats.prof
```

Note that python profiling stops at the SWIG boundary. To really get profiling of C++ as well, try 'perf', a statistical profiler:

```
perf record -g -- python myscript.py
perf report -n -g graph,0.5,caller --comm=python
```
Things to try: pressing E/C. Right arrow twice to see timings on source code


Note that perf can possibly disrupt your system permanently.

## How to profile CasADi virtual machines

In your CasADi script, do:
`CasadiOptions.startProfiling('prof.log')`

On the terminal, run

`python -mcasadi.tools.profilereport -o prof.html prof.log`

This will generate a local web page with statistics.
