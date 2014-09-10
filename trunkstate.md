The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [74f8cc4876ab333c51188a0a5da624ad189ca66e](https://github.com/casadi/casadi/commit/74f8cc4876ab333c51188a0a5da624ad189ca66e), changelist . 
 Here's the log file for step 'test modules': 
```
Traceback (most recent call last):
  File "<string>", line 1, in <module>
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/__init__.py", line 58, in <module>
    raise Exception("Error while loading casadi: %s" % str(failed_modules["casadi_core"]))
Exception: Error while loading casadi: 'module' object has no attribute 'delete_SparistyVector'

```
