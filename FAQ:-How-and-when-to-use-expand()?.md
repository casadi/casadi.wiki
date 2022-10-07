## What does expand() do accurately? 

`expand()` ‘expands’ the matrix expressions (MX) graph to get the SX graph. 

## Why does it speed up code? 

Evaluating an MX node involves internal for-loops, that adds additional overhead.
MX nodes require more memory than the SX nodes, which can affect the efficiency of cache usage.

## When do we use it?

As a rule-of-thumb, it is suggested to always try `expand()` and check if it is faster than using the MX expression.
One of the cases, where SX can perform worse than the MX is when there are if-else conditions in the code. For SX expressions, both the branches of the condition are evaluated which can get very expensive when there are many nested if-else conditions.

## A slide from Joris' talk

![image](https://user-images.githubusercontent.com/5903408/194503733-e5d5aff5-d474-41fd-a90a-e2aa7a0ca450.png)


## Examples of usage

- https://github.com/casadi/casadi/blob/master/docs/examples/matlab/sysid.m#L67
- https://github.com/meco-group/nlgreyfast/blob/master/nlsim.m#L16


