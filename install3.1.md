CasADi 3.1

Grab a binary from the table:

|          | Windows  |   Linux     |    Mac
----------|----------|-------------|--------------
| **Matlab**    | [R2014b](https://sourceforge.net/projects/casadi/files/CasADi/3.1.1/windows/casadi-matlabR2014b-v3.1.1.zip) or later |    [R2014b](https://sourceforge.net/projects/casadi/files/CasADi/3.1.1/linux/casadi-matlabR2014b-v3.1.1.tar.gz) or later      | [R2015a](https://sourceforge.net/projects/casadi/files/CasADi/3.1.1/osx/casadi-matlabR2015a-v3.1.1.tar.gz) or later
|             | [R2014a](https://sourceforge.net/projects/casadi/files/CasADi/3.1.1/windows/casadi-matlabR2014a-v3.1.1.zip) or later | [R2014a](https://sourceforge.net/projects/casadi/files/CasADi/3.1.1/linux/casadi-matlabR2014a-v3.1.1.tar.gz) or later | [R2014b](https://sourceforge.net/projects/casadi/files/CasADi/3.1.1/osx/casadi-matlabR2014b-v3.1.1.tar.gz) or later
|             | [R2013a](https://sourceforge.net/projects/casadi/files/CasADi/3.1.1/windows/casadi-matlabR2013a-v3.1.1.zip) or later |  | [R2014a](https://sourceforge.net/projects/casadi/files/CasADi/3.1.1/osx/casadi-matlabR2014a-v3.1.1.tar.gz) or later
|**Octave**   | [4.0.2+](https://sourceforge.net/projects/casadi/files/CasADi/3.1.1/windows/casadi-octave-v3.1.1.zip) | [4.0.2+](https://sourceforge.net/projects/casadi/files/CasADi/3.1.1/linux/casadi-octave-v3.1.1.tar.gz) | [4.0.2+](https://sourceforge.net/projects/casadi/files/CasADi/3.1.1/osx/casadi-octave-v3.1.1.tar.gz)
|**Python**    | Py27 ([32bit](https://sourceforge.net/projects/casadi/files/CasADi/3.1.1/windows/casadi-py27-np1.9.1-v3.1.1.zip "Use this when you have Python(x,y). In general: check your Python console. Bitness should be printed at startup.") or [64bit](https://sourceforge.net/projects/casadi/files/CasADi/3.1.1/windows/casadi-py27-np1.9.1-v3.1.1-64bit.zip "Check your Python console if you need 64bit. Bitness should be printed at startup.") ) | [Py27](https://sourceforge.net/projects/casadi/files/CasADi/3.1.1/linux/casadi-py27-np1.9.1-v3.1.1.tar.gz ) | [Py27](https://sourceforge.net/projects/casadi/files/CasADi/3.1.1/osx/casadi-py27-np1.9.1-v3.1.1.tar.gz)
|              | Py35 ([32bit](https://sourceforge.net/projects/casadi/files/CasADi/3.1.1/windows/casadi-py35-np1.9.1-v3.1.1.zip "Check your Python console if you need 32bit. Bitness should be printed at startup.") or [64bit](https://sourceforge.net/projects/casadi/files/CasADi/3.1.1/windows/casadi-py35-np1.9.1-v3.1.1-64bit.zip "Check your Python console if you need 64bit. Bitness should be printed at startup.")  )  | [Py35](https://sourceforge.net/projects/casadi/files/CasADi/3.1.1/linux/casadi-py35-np1.9.1-v3.1.1.tar.gz) | [Py35](https://sourceforge.net/projects/casadi/files/CasADi/3.1.1/osx/casadi-py35-np1.9.1-v3.1.1.tar.gz)

_or see [download page](https://sourceforge.net/projects/casadi/files/CasADi/) for more options/versions ..._

Unzip in your home directory and adapt the path:
<table>
<tr><th>Matlab/Octave</th><th>Python</th><tr>
<tr><td>
<pre>
addpath('.../casadi-matlabR2014a-v3.1.1')
import casadi.*
x = MX.sym('x')
disp(jacobian(sin(x),x))
</pre>
</td><td>

<pre>
from sys import path
path.append(r".../casadi-py27-np1.9.1-v3.1.1")
from casadi import *
x = MX.sym("x")
print(jacobian(sin(x),x))
</pre>
</td></tr>
</table>

Get started with the [example pack](https://sourceforge.net/projects/casadi/files/CasADi/3.1.1/casadi-example_pack-v3.1.1.zip).