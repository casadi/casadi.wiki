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
