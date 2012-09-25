The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was []. 
Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck
Running test in python
01. tools.py
In python, tools.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "tools.py", line 22, in <module>
from casadi import *
ImportError: No module named casadi

==============================
02. misc.py
In python, misc.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "misc.py", line 22, in <module>
from casadi import *
ImportError: No module named casadi

==============================
03. qpsolver.py
In python, qpsolver.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "qpsolver.py", line 22, in <module>
from casadi import *
ImportError: No module named casadi

==============================
04. typemaps.py
In python, typemaps.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "typemaps.py", line 22, in <module>
from casadi import *
ImportError: No module named casadi

==============================
05. sparsity.py
In python, sparsity.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "sparsity.py", line 22, in <module>
from casadi import *
ImportError: No module named casadi

==============================
06. integration.py
In python, integration.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "integration.py", line 22, in <module>
from casadi import *
ImportError: No module named casadi

==============================
07. simulator.py
In python, simulator.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "simulator.py", line 22, in <module>
from casadi import *
ImportError: No module named casadi

==============================
08. typemaps_futurediv.py
In python, typemaps_futurediv.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "typemaps_futurediv.py", line 24, in <module>
from casadi import *
ImportError: No module named casadi

==============================
09. matrix.py
In python, matrix.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "matrix.py", line 22, in <module>
from casadi import *
ImportError: No module named casadi

==============================
10. ocp.py
In python, ocp.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "ocp.py", line 22, in <module>
from casadi import *
ImportError: No module named casadi

==============================
11. mx.py
In python, mx.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "mx.py", line 22, in <module>
from casadi import *
ImportError: No module named casadi

==============================
12. nlp.py
In python, nlp.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "nlp.py", line 22, in <module>
from casadi import *
ImportError: No module named casadi

==============================
13. vectortools.py
In python, vectortools.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "vectortools.py", line 22, in <module>
from casadi import *
ImportError: No module named casadi

==============================
14. fx.py
In python, fx.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "fx.py", line 22, in <module>
from casadi import *
ImportError: No module named casadi

==============================
15. ad.py
In python, ad.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "ad.py", line 22, in <module>
from casadi import *
ImportError: No module named casadi

==============================
16. sx.py
In python, sx.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "sx.py", line 22, in <module>
from casadi import *
ImportError: No module named casadi

==============================
17. mx_jacobian_sparsity.py
In python/unsorted, mx_jacobian_sparsity.py failed:
==============================
returncode:  1

Traceback (most recent call last):
File "mx_jacobian_sparsity.py", line 22, in <module>
from casadi import *
ImportError: No module named casadi

==============================
Ran 17 tests, 17 fails.
make: *** [unittests_py] Error 1

