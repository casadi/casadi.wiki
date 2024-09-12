## In MATLAB

In MATLAB, `str(my_casadi_object,true)` will print the object with more details (i.e. the expression graph in detail).
`str(my_casadi_object,false)` will print it with less detail.

`my_casadi_object` can be a `casadi.Function`, a solver object, etc. This way you can print out its contents:

Example:

```matlab
import casadi.*
 
% Create NLP: Solve the Rosenbrock problem:
%     minimize    x^2 + 100*z^2
%     subject to  z + (1-x)^2 - y == 0
x = SX.sym('x');
y = SX.sym('y');
z = SX.sym('z');
v = [x;y;z];
f = x^2 + 100*z^2;
g = z + (1-x)^2 - y;
nlp = struct('x', v, 'f', f', 'g', g);

% Create IPOPT solver object
solver = nlpsol('solver', 'ipopt', nlp);
```

Then let's execute:
```
>> str(solver,true)

ans =

    'solver:(x0[3],p[],lbx[3],ubx[3],lbg,ubg,lam_x0[3],lam_g0)->(x[3],f,g,lam_x[3],lam_g,lam_p[]) IpoptInterface
     minimize f(x;p) subject to lbx<=x<=ubx, lbg<=g(x;p)<=ubg defined by:
     nlp:(x[3],p[])->(f,g) SXFunction
     Algorithm:
     @0 = input[0][0];
     @1 = sq(@0);
     @2 = 100;
     @3 = input[0][2];
     @4 = sq(@3);
     @2 = (@2*@4);
     @1 = (@1+@2);
     output[0][0] = @1;
     @1 = 1;
     @1 = (@1-@0);
     @1 = sq(@1);
     @3 = (@3+@1);
     @1 = input[0][1];
     @3 = (@3-@1);
     output[1][0] = @3;'

>> str(solver,false)

ans =

    'solver:(x0[3],p[],lbx[3],ubx[3],lbg,ubg,lam_x0[3],lam_g0)->(x[3],f,g,lam_x[3],lam_g,lam_p[]) IpoptInterface'
```

## In Python

In Python, you can use `my_casadi_object.str(True)` to get more info about the contents of your object.

See the example below:

```python
from casadi import *
y  = MX.sym('y')
dy = MX.sym('dy')
u  = MX.sym('u')

states = vertcat(y,dy);
controls = u;

M = MX.sym("x")
c = MX.sym("c")
k = MX.sym("k")
k_NL = MX.sym("k_NL")

params = vertcat(M,c,k,k_NL)

rhs = vertcat(dy , (u-k_NL*y**3-k*y-c*dy)/M)

# Form an ode function
ode = Function('ode',[states,controls,params],[rhs])

print('ode :\n', ode)
print('ode.str() :\n', ode.str())
print('ode.str(True) :\n', ode.str(True))
```

You will get: 
```
ode :
 ode:(i0[2],i1,i2[4])->(o0[2]) MXFunction
ode.str() :
 ode:(i0[2],i1,i2[4])->(o0[2]) MXFunction
ode.str(True) :
 ode:(i0[2],i1,i2[4])->(o0[2]) MXFunction
Algorithm:
@0 = input[0][1]
output[0][0] = @0
@1 = input[1][0]
@2 = input[2][3]
@3 = input[0][0]
@4 = 3
@4 = pow(@3,@4)
@2 = (@2*@4)
@1 = (@1-@2)
@2 = input[2][2]
@2 = (@2*@3)
@1 = (@1-@2)
@2 = input[2][1]
@2 = (@2*@0)
@1 = (@1-@2)
@2 = input[2][0]
@1 = (@1/@2)
output[0][1] = @1
```

## Interpreting a function header
```
(i0[2],i1,i2[4])->(o0[2]) MXFunction
```

This means that this is an `MXFunction` that has three inputs named `i0`, `i1` and `i2`, and one output named `o0`. 
`i0` and `o2` are vectors of size 2. `i1` is a scalar. `i4` is a vector of size 4.

If an object is a 2D matrix, you can also see it, i.e. `o0[2x2]` like this:

```
Function(ode:(i0[2],i1,i2[4])->(o0[2x2]) MXFunction)
```

## Interpreting an expression graph printout

This can be interpreted step by step like a program code (see also CasADi's code generation capabilities). 

`@0`, `@1`, etc. are temporary variables.

If you draw it step by step, you get the following expression graph (I hope it's correct):

![image](https://user-images.githubusercontent.com/5903408/201154409-240afbf2-48e6-4891-b04b-7938e83a5baa.png)

The items with the apostrophe in my drawing mean that the variable was overwritten in the code. 

If we remove those intermediate variables from the drawing, then we are just with the plain expression graph that shows the dataflow:

![image](https://user-images.githubusercontent.com/5903408/201155191-0b6cfd59-a017-4884-b0c4-0f384cdd5fc3.png)

## Visualizing the expression graph using DOT (Python)
Using the python example above, we can generate a dotgraph representation of the expression graph. The dotgraph can be visualized using varoius editors including online editors as shown in the example below.

```python
import pydot
import casadi.tools
import urllib.parse

# Make dotgraph of expression graph
dotgraph = ca.tools.dotgraph(rhs)

# Make URL to display dotgraph in edotor.net
print("https://edotor.net/?engine=dot#{}".format(urllib.parse.quote(str(dotgraph))))
```

The resulting figure of the expression graph will look like this
![graph](https://github.com/casadi/casadi/assets/9075239/379b65ab-5271-4533-8da1-18b616651b1b)


