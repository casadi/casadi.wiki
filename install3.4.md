
Install CasADi 3.4.1

For Python users: `pip install casadi` (you must have `pip --version` >= 8.1!)

Grab a binary from the table (for MATLAB, use the newest compatible version below):

|           | Windows | Linux |    Mac     |
|------------|----------|----------------|--------------|
|**Matlab** | [R2014b](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-windows-matlabR2014b-v3.4.1.zip) or later,<br /> [R2014a](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-windows-matlabR2014a-v3.4.1.zip),<br /> [R2013a](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-windows-matlabR2013a-v3.4.1.zip) or R2013b | [R2014b](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-linux-matlabR2014b-v3.4.1.tar.gz) or later,<br />[R2014a](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-linux-matlabR2014a-v3.4.1.tar.gz) | [R2015a](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-osx-matlabR2015a-v3.4.1.tar.gz) or later,<br />[R2014b](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-osx-matlabR2014b-v3.4.1.tar.gz),<br />[R2014a](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-osx-matlabR2014a-v3.4.1.tar.gz)
| **Octave**   | 4.2.1 ([32bit](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-windows-octave-4.2.1-w32-v3.4.1.zip)  / [64bit](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-windows-octave-4.2.1-w64-v3.4.1.zip)) | [4.2.1](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-linux-octave-v3.4.1.tar.gz) | [4.2.1](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-osx-octave-v3.4.1.tar.gz)
| **Python**   | Py27 ([32bit](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-windows-py27-v3.4.1.zip)<sup>1,2</sup> / [64bit](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-windows-py27-v3.4.1-64bit.zip)<sup>2</sup>),<br /> Py35 ([32bit](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-windows-py35-v3.4.1.zip)<sup>2</sup> / [64bit](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-windows-py35-v3.4.1-64bit.zip)<sup>2</sup>),<br /> Py36 ([32bit](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-windows-py36-v3.4.1.zip)<sup>2</sup> / [64bit](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-windows-py36-v3.4.1-64bit.zip)<sup>2</sup>) | [Py27](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-linux-py27-v3.4.1-64bit.tar.gz),<br />[Py35](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-linux-py35-v3.4.1-64bit.tar.gz),<br />[Py36](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-linux-py36-v3.4.1-64bit.tar.gz) | [Py27](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-osx-py27-v3.4.1.tar.gz),<br />[Py35](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-osx-py35-v3.4.1.tar.gz),<br />[Py36](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-osx-py36-v3.4.1.tar.gz)


<sup>1</sup> Use this when you have Python(x,y).<br/>
<sup>2</sup> Check your Python console if you need 32bit or 64bit - bitness should be printed at startup.

_or see [download page](http://files.casadi.org/) for more options/versions ..._


Unzip in your home directory and adapt the path:
<table>
<tr><th>Matlab/Octave</th><th>Python</th><tr>
<tr><td>
<pre>
addpath('.../casadi-matlabR2014a-v3.4.1')
import casadi.*
x = MX.sym('x')
disp(jacobian(sin(x),x))
</pre>
</td><td>

<pre>
from sys import path
path.append(r".../casadi-py27-v3.4.1")
from casadi import *
x = MX.sym("x")
print(jacobian(sin(x),x))
</pre>
</td></tr>
</table>


Get started with the [example pack](https://github.com/casadi/casadi/releases/download/3.4.1/casadi-example_pack-v3.4.1.zip).


Getting error "CasADi is not running from its package context." in Python? Check that you have `casadi-py27-v3.4.1/casadi/casadi.py`. If you have `casadi-py27-v3.4.1/casadi.py` instead, that's not good; add an extra `casadi` folder.