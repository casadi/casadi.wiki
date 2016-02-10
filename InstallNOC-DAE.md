The NOC-DAE course will make use of a very recent version of CasADi which is not really officially released yet ([3.0.0-rc2](http://docs.casadi.org/3.0.0-rc2)).
The exercise sheets and solutions will be based on MATLAB. Python enthusiasts are also welcome to try the exercises in Python

## Install instructions for MATLAB users

 * Obtain CasADi for your version of Matlab:

Windows   |   Linux     |    Mac
----------|-------------|--------------
[R2014a](http://files.casadi.org/3.0.0-rc2/windows/casadi-matlabR2014a-v3.0.0-rc2.zip) or later |    [R2014a](http://files.casadi.org/3.0.0-rc2/linux/casadi-matlabR2014a-v3.0.0-rc2.tar.gz) or later      | [R2015a](http://files.casadi.org/3.0.0-rc2/osx/casadi-matlabR2015a-v3.0.0-rc2.tar.gz) or later
[R2013a](http://files.casadi.org/3.0.0-rc2/windows/casadi-matlabR2013a-v3.0.0-rc2.zip) or later | | [R2014a](http://files.casadi.org/3.0.0-rc2/osx/casadi-matlabR2014a-v3.0.0-rc2.tar.gz) or later |

 * Add the unzipped directory (e.g. `C:\Downloads\casadi-matlabR2014a-v3.0.0-rc2`) to the Matlab path:
```matlab
addpath('C:\Downloads\casadi-matlabR2014a-v3.0.0-rc2') % adapt to your situation
```
 * See if the following code runs without errors:
```matlab
import casadi.*
x = MX.sym('x')
jacobian(sin(x),x)
```
 * If there's errors, contact us.

## Install instructions for Python users

Windows   |   Linux     |    Mac
----------|-------------|--------------
[Python 2.7](http://files.casadi.org/3.0.0-rc2/windows/casadi-py27-np1.9.1-v3.0.0-rc2.zip)  |    [Python 2.7](http://files.casadi.org/3.0.0-rc2/linux/casadi-py27-np1.9.1-v3.0.0-rc2.tar.gz) or later      | [Python 2.7](http://files.casadi.org/3.0.0-rc2/osx/casadi-py27-np1.9.1-v3.0.0-rc2.tar.gz) or later
 * Add the unzipped directory (e.g. `C:\Downloads\casadi-py27-np1.9.1-v3.0.0-rc2`) to the Python path:
```python
import sys
sys.path.append(r"C:\Downloads\casadi-py27-np1.9.1-v3.0.0-rc2") # Adapt to your situation
```
 * See if the following code runs without errors:
```python
from casadi import *
x = MX.sym("x")
print jacobian(sin(x),x)
```

 * If there's errors, contact us.