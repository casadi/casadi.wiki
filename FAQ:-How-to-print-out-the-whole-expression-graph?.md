Code taken from [dotdraw.py](https://github.com/casadi/casadi/blob/250458500485344271839a5f3e6cbbfc18cf8524/docs/api/examples/misc/dotdraw.py#L4)
```python
from casadi import *
from casadi.tools import *

import os
os.environ["PATH"] += os.pathsep + r'C:\Program Files\Graphviz\bin'

# An SX graph

a = SX.sym("a")
b = SX.sym("b")

c = sin(a**5 + b)

c = c - b/ sqrt(fabs(c))
print(c)

dotdraw(c)

# An SX

dotdraw(SX.sym("x",Sparsity.lower(3)))

dotdraw(SX.sym("x",Sparsity.lower(3))**2)

# An MX graph

x = MX.sym("x",Sparsity.lower(2))
y = MX.sym("y",Sparsity.lower(2))

z = MX.sym("z",4,2)

zz = x+y+6

dotdraw(zz)

f = Function("magic", [z,y],[z+x[0,0],x-y],{"allow_free":True})

z,z2 = f(vertcat(x,y),zz.T)

z = z[:2,:] +x + cos(x) - sin(x) / tan(z2)

dotdraw(z)

```

### Windows requirements

Install [Graphviz](https://graphviz.org/download/) on local machine using the file available from website.

Install the following packages to python environment
* pip install pydot
* pip install grapviz

The absolute path of the installation directory must be added to environment path within the python file to avoid errors.