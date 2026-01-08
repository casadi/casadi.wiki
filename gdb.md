## How to obtain a stacktrace with gdb ? 

For a python file named `foo.py`:

```
gdb python
run foo.py
bt
```

For a compiled c++ program named `foo`:

```
gdb foo
run
bt

##  On windows

 * Go to your anaconda context shell.
 * Get absolute path to your python.exe via `where python`, e.g. `C:\Users\Gebruiker\miniconda3\envs\py310\python.exe`.
 * Run `gdb --args C:\Users\Gebruiker\miniconda3\envs\py310\python.exe function.py Functiontests.test_codegen_thread_safe --run_slow`
 * Enter `set environment PYTHONHOME=`
 * Enter `set substitute-path /work C:\Users\Gebruiker\casadi`
 * Enter `run`


