The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [de889fd04d37265be82e6c4f7da61e83c2bbb638](https://github.com/casadi/casadi/commit/de889fd04d37265be82e6c4f7da61e83c2bbb638), changelist 931a1d7, 59d546f, b366280, 5054e2e, 00bd4f4, fb5fdbb, de889fd. 
 Here's the log file for step 'json': 
```
Swig source
Built target casadi_slicot_interface_xml
Traceback (most recent call last):
  File "/home/casadibot/slaves/linuxbot/full/source/swig/json/generate.py", line 68, in <module>
    symname = c.find('attributelist/attribute[@name="sym_name"]').attrib["value"]
AttributeError: 'NoneType' object has no attribute 'attrib'
make[3]: *** [swig/CMakeFiles/casadi_slicot_interface_json] Error 1
make[2]: *** [swig/CMakeFiles/casadi_slicot_interface_json.dir/all] Error 2
make[1]: *** [CMakeFiles/json.dir/rule] Error 2
make: *** [json] Error 2

```
