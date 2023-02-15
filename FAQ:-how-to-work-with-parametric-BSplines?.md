TLDR: Use the casadi.bspline class if you need to parameterize a bspline LUT based in it's coeffcients

To avoid fitting the spline on every invocation or you want to supply the spline coeffcients as a parameter you can use the parametric bspline class casadi.baspline. In this class the coefficients are parametric (Mx) and the knots are constants. You can thus parameterize your casadi expressions with the bspline coefficients as long as you keep the knots constant or rescale the BSpline basis and coefficients to fit your use-case.

To create a parametric BSpline first create an MX graph and wrap the expression in a casadi function.

Below is a simple matlab example

``` matlab
%Example showing parametric interpolation on a 2D spline

%Notice that you need to ensure sensible end conditions using for instance by not a knot
import casadi.*

%Mx symbol corresponding to the dimension of spline
vSym=MX.sym('v',2);

%Coefficient vector flattened to 1 dimension
coeffSym=Mx.sym('coeff',nCoeff);

%Create MX graph parameterized with the spline coefficients
splineMx=bspline(vSym, coeffSym, {xKnots, yKnots} , [3 3], 1, struct());

%Create casadi function based on the Mx graph
splineFunc=casadi.Function('spline',{vSym,CpCoeffSym},{splineMx},struct());

%Use the created spline casadi function
z=splineFunc([1,1],coeff);
```