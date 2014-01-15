The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [2df42f396b86d63550ba91ce11f480dd6c01a1f7](https://github.com/casadi/casadi/commit/2df42f396b86d63550ba91ce11f480dd6c01a1f7), changelist 1e3545c, d5ca1c7, 8e64286, 1c9cac9, 2df42f3. 
 Here's the log file for step 'haskell': 
```
[  0%] Swig source
[  0%] Built target casadi_haskell
[  0%] Generating casadiTree.hs
Traceback (most recent call last):
  File "/home/casadibot/slaves/linuxbot/full/source/swig/haskell/generate.py", line 277, in <module>
    update_types_table(rettype)
  File "/home/casadibot/slaves/linuxbot/full/source/swig/haskell/generate.py", line 31, in update_types_table
    types_table[p] = (tohaskelltype(p,alias=False),tohaskelltype(p,alias=True))
  File "/home/casadibot/slaves/linuxbot/full/source/swig/haskell/generate.py", line 75, in tohaskelltype
    r = tohaskelltype(s,alias,level=1)
  File "/home/casadibot/slaves/linuxbot/full/source/swig/haskell/generate.py", line 84, in tohaskelltype
    r = tohaskelltype(s[len("std::vector<("):-2],alias,level=2)
  File "/home/casadibot/slaves/linuxbot/full/source/swig/haskell/generate.py", line 155, in tohaskelltype
    raise Exception("What is '" + s + "'")
Exception: What is 'long double'
make[3]: *** [swig/casadiTree.hs] Error 1
make[2]: *** [swig/CMakeFiles/_haskell_modules.dir/all] Error 2
make[1]: *** [CMakeFiles/haskell.dir/rule] Error 2
make: *** [haskell] Error 2

```
