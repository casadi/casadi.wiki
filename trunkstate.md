The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 5c4be18fbfe4aa40c93d531bd09a200a519d3b8f -\> 48b464c88e9ea500dc4aa29746afe136c9925fc9. 

Well, not really broken, this is more like an internal error: we switched acado distributions and this requires a forced recompilation.


Here's the log file: 
```
== Testing started Mon, 29 Aug 2011 02:07:13 +0000 ==
make unittests_py in /test 
Error occured during 'make unittests_py' in /test.
=== begin STDERR ===
make: *** [unittests_py] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck
Running test in python
01. matrix.py
In python, matrix.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "matrix.py", line 1, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
02. nlp.py
In python, nlp.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "nlp.py", line 1, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
03. misc.py
In python, misc.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "misc.py", line 1, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
04. integration.py
In python, integration.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "integration.py", line 1, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
05. mx.py
In python, mx.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "mx.py", line 1, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
06. ocp.py
In python, ocp.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "ocp.py", line 1, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
07. qpsolver.py
In python, qpsolver.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "qpsolver.py", line 1, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
08. ad.py
In python, ad.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "ad.py", line 1, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
09. typemaps.py
In python, typemaps.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "typemaps.py", line 1, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
10. sx.py
In python, sx.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "sx.py", line 1, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
11. sparsity.py
In python, sparsity.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "sparsity.py", line 1, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
12. mx_jacobian_sparsity.py
In python/unsorted, mx_jacobian_sparsity.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "mx_jacobian_sparsity.py", line 1, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
Ran 12 tests, 12 fails.
=== end STDOUT ===
make unittests_oct in /test 
Error occured during 'make unittests_oct' in /test.
=== begin STDERR ===
make: *** [unittests_oct] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_oct.py octave
Running test in octave
01. test.m
In octave, test.m failed:
==============================
returncode:  1
GNU Octave, version 3.2.4
Copyright (C) 2009 John W. Eaton and others.
This is free software; see the source code for copying conditions.
There is ABSOLUTELY NO WARRANTY; not even for MERCHANTABILITY or
FITNESS FOR A PARTICULAR PURPOSE.  For details, type `warranty'.

Octave was configured for "x86_64-pc-linux-gnu".

Additional information about Octave is available at http://www.octave.org.

Please contribute if you find this software useful.
For more information, visit http://www.octave.org/help-wanted.html

Report bugs to <bug@octave.org> (but first, please read
http://www.octave.org/bugs.html to learn how to write a helpful report).

For information about changes from previous versions, type `news'.


error: /home/jg/programs/casadi/trunktester/testbed/test/../build/lib/casadi_interface.oct: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_
error: called from:
error:   /home/jg/programs/casadi/trunktester/testbed/test/../build/lib/casadi.m at line 1, column 0
error:   test.m at line 1, column 0

==============================
02. concat.m
In octave, concat.m failed:
==============================
returncode:  1
GNU Octave, version 3.2.4
Copyright (C) 2009 John W. Eaton and others.
This is free software; see the source code for copying conditions.
There is ABSOLUTELY NO WARRANTY; not even for MERCHANTABILITY or
FITNESS FOR A PARTICULAR PURPOSE.  For details, type `warranty'.

Octave was configured for "x86_64-pc-linux-gnu".

Additional information about Octave is available at http://www.octave.org.

Please contribute if you find this software useful.
For more information, visit http://www.octave.org/help-wanted.html

Report bugs to <bug@octave.org> (but first, please read
http://www.octave.org/bugs.html to learn how to write a helpful report).

For information about changes from previous versions, type `news'.


error: /home/jg/programs/casadi/trunktester/testbed/test/../build/lib/casadi_interface.oct: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_
error: called from:
error:   /home/jg/programs/casadi/trunktester/testbed/test/../build/lib/casadi.m at line 1, column 0
error:   concat.m at line 1, column 0

==============================
Ran 2 tests, 2 fails.
=== end STDOUT ===
make examples_indoc_py in /test 
Error occured during 'make examples_indoc_py' in /test.
=== begin STDERR ===
make: *** [examples_indoc_py] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py '../documentation/examples'
Running test in ../documentation/examples
01. expand.py
In ../documentation/examples/FX, expand.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "expand.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
02. pyfunction.py
In ../documentation/examples/FX, pyfunction.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "pyfunction.py", line 1, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
03. printme.py
In ../documentation/examples/misc, printme.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "printme.py", line 1, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
04. tolerance.py
In ../documentation/examples/integrators, tolerance.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "tolerance.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
05. simulator.py
In ../documentation/examples/integrators, simulator.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "simulator.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
06. idas.py
In ../documentation/examples/integrators, idas.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "idas.py", line 7, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
07. createParent.py
In ../documentation/examples/MX, createParent.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "createParent.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
08. veccat.py
In ../documentation/examples/MX, veccat.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "veccat.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
09. mapping.py
In ../documentation/examples/MX, mapping.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "mapping.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
10. symbolicsubstitution.py
In ../documentation/examples/SX, symbolicsubstitution.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "symbolicsubstitution.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
11. jacSparsity.py
In ../documentation/examples/SX, jacSparsity.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "jacSparsity.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
12. SXFunction_constr_py.py
In ../documentation/examples/SX, SXFunction_constr_py.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "SXFunction_constr_py.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
13. generateCode.py
In ../documentation/examples/SX, generateCode.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "generateCode.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
14. countNodes.py
In ../documentation/examples/SX, countNodes.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "countNodes.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
15. ipopt.py
In ../documentation/examples/solvers, ipopt.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "ipopt.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
16. exacthessian.py
In ../documentation/examples/solvers, exacthessian.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "exacthessian.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
17. KinsolSolver.py
In ../documentation/examples/solvers, KinsolSolver.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "KinsolSolver.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
18. LinearSolver.py
In ../documentation/examples/algebra, LinearSolver.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "LinearSolver.py", line 6, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
19. minmax.py
In ../documentation/examples/operators/MX, minmax.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "minmax.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
20. minmax.py
In ../documentation/examples/operators/SX, minmax.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "minmax.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
Ran 20 tests, 20 fails.
=== end STDOUT ===
make examples_indoc_oct in /test 
Error occured during 'make examples_indoc_oct' in /test.
=== begin STDERR ===
make: *** [examples_indoc_oct] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_oct.py '../documentation/examples'
Running test in ../documentation/examples
01. SXFunction_constr_oct.m
In ../documentation/examples/SX, SXFunction_constr_oct.m failed:
==============================
returncode:  1
GNU Octave, version 3.2.4
Copyright (C) 2009 John W. Eaton and others.
This is free software; see the source code for copying conditions.
There is ABSOLUTELY NO WARRANTY; not even for MERCHANTABILITY or
FITNESS FOR A PARTICULAR PURPOSE.  For details, type `warranty'.

Octave was configured for "x86_64-pc-linux-gnu".

Additional information about Octave is available at http://www.octave.org.

Please contribute if you find this software useful.
For more information, visit http://www.octave.org/help-wanted.html

Report bugs to <bug@octave.org> (but first, please read
http://www.octave.org/bugs.html to learn how to write a helpful report).

For information about changes from previous versions, type `news'.


error: /home/jg/programs/casadi/trunktester/testbed/test/../build/lib/casadi_interface.oct: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_
error: called from:
error:   /home/jg/programs/casadi/trunktester/testbed/test/../build/lib/casadi.m at line 1, column 0
error:   SXFunction_constr_oct.m at line 2, column -1

==============================
Ran 1 tests, 1 fails.
=== end STDOUT ===
make examples_indoc_cpp in /test 
make tutorials in /test 
Error occured during 'make tutorials' in /test.
=== begin STDERR ===
make: *** [tutorials] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py '../documentation/tutorials/python/src' -memcheck
Running test in ../documentation/tutorials/python/src
01. ipopt.py
In ../documentation/tutorials/python/src/nlp, ipopt.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "ipopt.py", line 13, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
02. sundials.py
In ../documentation/tutorials/python/src/integration, sundials.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "sundials.py", line 5, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
03. matrix.py
In ../documentation/tutorials/python/src/symbolics, matrix.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "matrix.py", line 6, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
04. sx_advanced.py
In ../documentation/tutorials/python/src/symbolics, sx_advanced.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "sx_advanced.py", line 4, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
05. mx.py
In ../documentation/tutorials/python/src/symbolics, mx.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "mx.py", line 5, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
06. sxfunction.py
In ../documentation/tutorials/python/src/symbolics, sxfunction.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "sxfunction.py", line 9, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
07. sx.py
In ../documentation/tutorials/python/src/symbolics, sx.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "sx.py", line 5, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
08. withnumpy.py
In ../documentation/tutorials/python/src/symbolics, withnumpy.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "withnumpy.py", line 5, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
Ran 8 tests, 8 fails.
=== end STDOUT ===
make examples_code_py in /test 
Error occured during 'make examples_code_py' in /test.
=== begin STDERR ===
make: *** [examples_code_py] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_py.py '../examples/python' -skipfiles="c_code_generation.py"
Running test in ../examples/python
01. simple_dae.py
In ../examples/python, simple_dae.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "simple_dae.py", line 7, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
02. sundials_testing.py
In ../examples/python, sundials_testing.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "sundials_testing.py", line 22, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
03. biegler_10_1.py
In ../examples/python, biegler_10_1.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "biegler_10_1.py", line 2, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
04. vdp_single_shooting.py
In ../examples/python, vdp_single_shooting.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "vdp_single_shooting.py", line 1, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
05. vdp_multiple_shooting.py
In ../examples/python, vdp_multiple_shooting.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "vdp_multiple_shooting.py", line 1, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
06. vdp_collocation.py
In ../examples/python, vdp_collocation.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "vdp_collocation.py", line 2, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
07. thermodynamics_example.py
In ../examples/python/modelica/fritzson_application_examples, thermodynamics_example.py failed:
==============================
returncode:  1
JVM started.

Traceback (most recent call last):
File "thermodynamics_example.py", line 16, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/__init__.py", line 3, in <module>
from casadi import *
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 25, in <module>
_casadi = swig_import_helper()
File "/home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/casadi.py", line 21, in swig_import_helper
_mod = imp.load_module('_casadi', fp, pathname, description)
ImportError: /home/jg/programs/casadi/trunktester/testbed/build/swig/python/casadi/_casadi.so: undefined symbol: _ZN5ACADO11ExportIndexC1EPKcS2_PKiS4_S4_

==============================
Ran 7 tests, 7 fails.
=== end STDOUT ===
make examples_code_cpp in /test 
== Testing ended Mon, 29 Aug 2011 02:15:35 +0000 ==

