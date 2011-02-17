## Goal 

Solve the ocp problem:

```
minimize      y(T)
y(0),a

s.t. [x,y]' = f(t,[x,y],[a,b]) in [0,T]
        -1 <= y(0) <= 1
        -1 <= a    <= 1
```

The values of `b` and `x(0)` are fixed and known.

## A first approach 

We will attempt a single shooting approach:
```py
t = SX("t") # time

a = SX("a") # parameter
b = SX("b")
p = [a,b]

x = SX("x") # states
y = SX("y")
q = [x,y]

dq = [-a*y, -b*x] # right hand side

f = ODE_NUM_IN * [[]] # Construct the ode dependants
f[ODE_T] = [t]
f[ODE_Y] = q
f[ODE_P] = p

f=SXFunction(f,[dq])
f.init()

integrator = CVodesIntegrator(f)
integrator.init()


t0 = MX(0)
tend= MX(1)
x0 = MX(1)
y0 = MX("y0")
a = MX(2)
b = MX("b")
dq0 = MX("dq0",2,1)

qend=integrator([t0,tend,vertcat([x0,y0]),vertcat([a,b]),dq0])

```

`qend` is now only depending on the symbolic variables `y0` and `b`. You can safely ignore `dq0` here.

A problem arises now. We want to formulate the objective f for IPOPT. IPOPTSolver is expecting an MXFunction who's first and only input is an MX of decision variables.

A first guess may be to do:
```py
f = MXFunction([ vertcat([y0,b]) ],[ qend[1] ])
```

However, this is not allowed. The input must be a truly primitive MX, not a composed one.

## A revised approach 
The solution is to start from a primitive MX grouping all decision variables:

```py
var = MX("var",2,1)

t0 = MX(0)
tend= MX(1)
x0 = MX(1)
y0 = var[0]
a = MX(2)
b = var[1]
dq0 = MX("dq0",2,1)

qend=integrator([t0,tend,vertcat([x0,y0]),vertcat([a,b]),dq0])

f = MXFunction([ var ],[ qend[1] ])

solver = IpoptSolver(f)
solver.init()

solver.input(NLP_LBX).set([-1,-1])
solver.input(NLP_UBX).set([1,1])
solver.solve()

print solver.output()

```


## Results 

The code from this example gives a segfault now. Ticketed as #84.
