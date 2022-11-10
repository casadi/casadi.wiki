In MATLAB, `str(object,true)` will print the object with more details (i.e. the expression graph in detail).
`str(object,false)` will print it with less detail.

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



