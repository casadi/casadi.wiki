The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [d07f17454b3a7bfb7022166b17854fbd309444d4](https://github.com/casadi/casadi/commit/d07f17454b3a7bfb7022166b17854fbd309444d4), changelist ee03b2c, eda640a, ac9c1a0, 3409b4d, de4c18d, 60946f3, f710a4a, c3353b3, 8152a16, 254c498, afd38b1, 984c212, 6d01941, 95a7d16, e09cb72, eabef31, d07f174. 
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
