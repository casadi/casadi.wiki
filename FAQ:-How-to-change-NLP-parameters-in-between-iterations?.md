## Use Case

Let's say you have a dedicated algorithm (termed Toolbox) that computes a certain parameter but there is no derivative information on that algorithm or you only want to use the numerical value of that parameter inside every iteration of IPOPT (solving an NLP). This example does not converge to a useful solution but does allow to change the value of a parameter between IPOPT iterations.

## Full Example (Python)
```python
import casadi as cs

class MyCallback(cs.Callback):
  def __init__(self, name, opts={}):
    cs.Callback.__init__(self)
    self.construct(name, opts)
    self.f = 0

  # Number of inputs and outputs
  def get_n_in(self): return 1
  def get_n_out(self): return 1

  # Initialize the object
  def init(self):
     print('initializing object')

  # Evaluate numerically
  def eval(self,*args):
    return [cs.DM(self.f)]
  
  def set(self, value):
    self.f = Call_Toolbox(value)

  def has_jacobian(self): return True


  def get_jacobian(self, name, inames, onames, opts):
    x = cs.SX.sym("x")
    dummy = cs.SX.sym('dummy', cs.Sparsity(1,1))
    J = cs.Function(name, [x, dummy], [0], inames, onames, opts)
    return J
  
def nlp_callback(param, iter_x):
    param.set(iter_x)
    return 0

param = MyCallback("test")

opti = cs.Opti()

x1 = opti.variable()

dummy = opti.parameter()
opti.set_value(dummy, 1)

print(param)
param_eval = param(dummy)

opti.minimize(x1**2)
opti.subject_to((param_eval).monitor("testje")*x1 >= 1)

opti.set_initial(x1, 4)

opti.solver('ipopt')

opti.callback(lambda k: nlp_callback(param, k))

sol = opti.solve()
```

## Step-by-step explanation
### Creating CasADi Callback class + NLP-Callback function
Creates a CasADi Callback class in which you can call Toolbox in 'set' function. The NLP-Callback function 'nlp_callback' will be used by Opti between every IPOPT iteration.

```python
class MyCallback(cs.Callback):
  def __init__(self, name, opts={}):
    cs.Callback.__init__(self)
    self.construct(name, opts)
    self.f = 0

  # Number of inputs and outputs
  def get_n_in(self): return 1
  def get_n_out(self): return 1

  # Initialize the object
  def init(self):
     print('initializing object')

  # Evaluate numerically
  def eval(self,*args):
    return [cs.DM(self.f)]
  
  def set(self, value):
    self.f = Call_Toolbox(value)

  def has_jacobian(self): return True


  def get_jacobian(self, name, inames, onames, opts):
    x = cs.SX.sym("x")
    dummy = cs.SX.sym('dummy', cs.Sparsity(1,1))
    J = cs.Function(name, [x, dummy], [0], inames, onames, opts)
    return J

def nlp_callback(param, iter_x):
    param.set(iter_x)
    return 0
```
### Creating Opti instance + optimisation variable
```python
param = MyCallback("test")

opti = cs.Opti()

x1 = opti.variable()
```

### Calling Callback class in NLP
To change the value of Callback, you need to first create a dummy NLP-parameter. This dummy parameter is used to initialise param_value, that acts as a casadi.MX object inside the NLP (we do this so we can change the value of the MX object later on).

```python
dummy = opti.parameter()
opti.set_value(dummy, 1)

param_eval = param(dummy)
```

### Creating parameter-dependent constraint and NLP-Callback
The constraint contains the value (self.f) of the Callback class and multiplies it with the current value of x1. After each iteration, the 'nlp_callback' function calls the 'set' function of the Callback class, which in turn changes the value of self.f and thus the value used within IPOPT for the next iteration.

```python
opti.minimize(x1**2)
opti.subject_to((param_eval).monitor("testje")*x1 >= 1)

opti.set_initial(x1, 4)

opti.solver('ipopt')

opti.callback(lambda k: nlp_callback(param, k))
```
