First of all, CasADi is not meant to be a fully featured computer algebra system, it's targets the field of optimization. If you need to do complex symbolic manipulations, it is suggested that you use Wolfram Mathematica or the Symbolic Math Toolbox in MATLAB.

Some simple operations are supported in CasADi though.

## conversion to Symbolic Math Toolbox (a.k.a. MuPAD):

- (mupad2casadi.m)[https://gist.github.com/jgillis/58176f12c21680bc7e4fad4af9f33b2a]
- FAQTODO the reverse conversion script (should also be in one of the gists of jgillis)

## simplify

![image](https://user-images.githubusercontent.com/5903408/194488075-a81670c5-b667-42bf-a318-13e87432f7ed.png)

## expand

This is notable because it can speed up expression evaliation. See: [[FAQ: How and when to use expand()?]]

## evalf

You use this when you want to evaluate an expression to numbers. 

FAQTODO example

## subst

FAQTODO


