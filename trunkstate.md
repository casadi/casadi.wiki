The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [4882e06906b6198b9697a8782f51c066cb686cb6](https://github.com/casadi/casadi/commit/4882e06906b6198b9697a8782f51c066cb686cb6), changelist 300abb2, 2e16ac5, 58b310c, 74b6b13, 7ef6bc6, 818ebe8, 3d46717, 98709c6, 8bfa168, cedc650, 067ffff, b9ad857, d550fbc, 67890d8, 1c65b6d, 579ee4c, d9ae536, ef22edf, e8943ce, fb9e1f0, 23b59f5, ef28771, 236115f, 34dfdc4, 040e381, 8f030a1, 9ee4607, e232c78, 619503d, a6c9190, c70561d, f792a2a, 83d2976, ca15712, 76c8f78, a571f35, 4882e06. 
 Here's the log file for step 'haskell': 
```
Swig source
Built target casadi_haskell
Generating casadiTree.hs
Traceback (most recent call last):
  File "/home/casadibot/slaves/linuxbot/full/source/swig/haskell/generate.py", line 274, in <module>
    update_types_table(p)
  File "/home/casadibot/slaves/linuxbot/full/source/swig/haskell/generate.py", line 31, in update_types_table
    types_table[p] = (tohaskelltype(p,alias=False),tohaskelltype(p,alias=True))
  File "/home/casadibot/slaves/linuxbot/full/source/swig/haskell/generate.py", line 75, in tohaskelltype
    r = tohaskelltype(s,alias,level=1)
  File "/home/casadibot/slaves/linuxbot/full/source/swig/haskell/generate.py", line 84, in tohaskelltype
    r = tohaskelltype(s[len("std::vector<("):-2],alias,level=2)
  File "/home/casadibot/slaves/linuxbot/full/source/swig/haskell/generate.py", line 99, in tohaskelltype
    r = tohaskelltype(s[len("std::vector<("):-2],alias,level=2)
  File "/home/casadibot/slaves/linuxbot/full/source/swig/haskell/generate.py", line 155, in tohaskelltype
    raise Exception("What is '" + s + "'")
Exception: What is 'p.CasADi::MX'
make[3]: *** [swig/casadiTree.hs] Error 1
make[2]: *** [swig/CMakeFiles/_haskell_modules.dir/all] Error 2
make[1]: *** [CMakeFiles/haskell.dir/rule] Error 2
make: *** [haskell] Error 2

```
