This a cookbook/list of how-to's. Feel free to add more.

⚠️ Important: add links between pages.

 

# Speedup 

[[FAQ: How to use JIT]]

TODO add already existing FAQ pages

# Miscellaneous

[[FAQ: How to add two numbers]]
[[FAQ: How to transform a Casadi matrix to a Numpy array]]

## How to add two numbers?

You can add two numbers with a simple trick

```python
1+1
```

```Matlab
1+1
```
### Older CasADi: 2.4 or lower

```python
plus(1,1)
```

```Matlab
plus(1,1)
```

# Involved recipes

## How to transform a Casadi matrix to a Numpy array
```python
import casadi as cs
import numpy as np

casadi_array = cs.DM([1,2,3,4,5])
numpy_array_1 = np.array(casadi_array)
print(numpy_array_1)
print()
numpy_array_2 = np.array(casadi_array).squeeze()
print(numpy_array_2)
```
Numpy distinguishes between 0D, 1D, and 2D arrays. np.array on a Casadi matrix always gives a 2D numpy array. Calling squeeze() removes the unit dimension. 
If you want to access the first element without squeeze call:
```python
numpy_array_1[0][0]
```
With squeeze it is:
```python
numpy_array_2[0]
```