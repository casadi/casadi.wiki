This is more like a general MATLAB thing, but good to know.  
The same functions are also implemented for CasADi objects.

- `size` returns all the dimensions of the object in a vector
- `length` returns the length of the longest dimension
- `numel` returns the full number of elements

![image](https://user-images.githubusercontent.com/5903408/194486947-8cd6c233-603a-41e3-abaa-1839d124fa93.png)

```MATLAB
>> a=casadi.MX.sym('a',5,4)

a = 

a
>> size(a)

ans =

     5     4

>> length(a)

ans =

     5

>> numel(a)

ans =

    20
```