Install CasADi 3.3.0-rc1

Grab a binary from the table (for MATLAB, use the newest compatible version below):

|           | Windows 64 bit | Linux (14.04+) |    Mac
------------|----------|----------------|--------------
|**Matlab** | [R2014b](http://files.casadi.org/3.3.0-rc1/windows/casadi-matlabR2014b-v3.3.0-rc1.zip) or later |    [R2014b](http://files.casadi.org/3.3.0-rc1/linux/casadi-matlabR2014b-v3.3.0-rc1.tar.gz) or later      | [R2015a](http://files.casadi.org/3.3.0-rc1/osx/casadi-matlabR2015a-v3.3.0-rc1.tar.gz) or later
|             | [R2014a](http://files.casadi.org/3.3.0-rc1/windows/casadi-matlabR2014a-v3.3.0-rc1.zip) | [R2014a](http://files.casadi.org/3.3.0-rc1/linux/casadi-matlabR2014a-v3.3.0-rc1.tar.gz) | [R2014b](http://files.casadi.org/3.3.0-rc1/osx/casadi-matlabR2014b-v3.3.0-rc1.tar.gz)
|             | [R2013a](http://files.casadi.org/3.3.0-rc1/windows/casadi-matlabR2013a-v3.3.0-rc1.zip) or R2013b|  | [R2014a](http://files.casadi.org/3.3.0-rc1/osx/casadi-matlabR2014a-v3.3.0-rc1.tar.gz)
| **Octave**   | 4.2.1 [32bit](http://files.casadi.org/3.3.0-rc1/windows/casadi-octave-4.2.1-w32-v3.3.0-rc1.zip)  or [64bit](http://files.casadi.org/3.3.0-rc1/windows/casadi-octave-4.2.1-w64-v3.3.0-rc1.zip) | [4.2.1](http://files.casadi.org/3.3.0-rc1/linux/casadi-octave-v3.3.0-rc1.tar.gz) | [4.2.1](http://files.casadi.org/3.3.0-rc1/osx/casadi-octave-v3.3.0-rc1.tar.gz)
| **Python**    | Py27 (py [32bit](http://files.casadi.org/3.3.0-rc1/windows/casadi-py27-v3.3.0-rc1.zip "Use this when you have Python(x,y). In general: check your Python console. Bitness should be printed at startup.") or py [64bit](http://files.casadi.org/3.3.0-rc1/windows/casadi-py27-v3.3.0-rc1-64bit.zip "Check your Python console if you need 64bit. Bitness should be printed at startup.") ) | [Py27](http://files.casadi.org/3.3.0-rc1/linux/casadi-py27-v3.3.0-rc1-64bit.tar.gz ) | [Py27](http://files.casadi.org/3.3.0-rc1/osx/casadi-py27-v3.3.0-rc1.tar.gz)
|              | Py35 (py [32bit](http://files.casadi.org/3.3.0-rc1/windows/casadi-py35-v3.3.0-rc1.zip "Check your Python console if you need 32bit. Bitness should be printed at startup.") or py [64bit](http://files.casadi.org/3.3.0-rc1/windows/casadi-py35-v3.3.0-rc1-64bit.zip "Check your Python console if you need 64bit. Bitness should be printed at startup.")  )  | [Py35](http://files.casadi.org/3.3.0-rc1/linux/casadi-py35-v3.3.0-rc1-64bit.tar.gz) | [Py35](http://files.casadi.org/3.3.0-rc1/osx/casadi-py35-v3.3.0-rc1.tar.gz)
|              | Py36 (py [32bit](http://files.casadi.org/3.3.0-rc1/windows/casadi-py36-v3.3.0-rc1.zip "Check your Python console if you need 32bit. Bitness should be printed at startup.") or py [64bit](http://files.casadi.org/3.3.0-rc1/windows/casadi-py36-v3.3.0-rc1-64bit.zip "Check your Python console if you need 64bit. Bitness should be printed at startup.")  )  | [Py36](http://files.casadi.org/3.3.0-rc1/linux/casadi-py36-v3.3.0-rc1-64bit.tar.gz) | [Py36](http://files.casadi.org/3.3.0-rc1/osx/casadi-py36-v3.3.0-rc1.tar.gz)

_or see [download page](http://files.casadi.org/) for more options/versions ..._


Unzip in your home directory and adapt the path:
<table>
<tr><th>Matlab/Octave</th><th>Python</th><tr>
<tr><td>
<pre>
addpath('.../casadi-matlabR2014a-v3.3.0-rc1')
import casadi.*
x = MX.sym('x')
disp(jacobian(sin(x),x))
</pre>
</td><td>

<pre>
from sys import path
path.append(r".../casadi-py27-v3.3.0-rc1")
from casadi import *
x = MX.sym("x")
print(jacobian(sin(x),x))
</pre>
</td></tr>
</table>

_New_: install with `pip install casadi`

Get started with the [example pack](http://files.casadi.org/3.3.0-rc1/casadi-example_pack-v3.3.0-rc1.zip).


Getting error "CasADi is not running from its package context." in Python? Check that you have `casadi-py27-v3.3.0-rc1/casadi/casadi.py`. If you have `casadi-py27-v3.3.0-rc1/casadi.py` instead, that's not good; add an extra `casadi` folder.