This is concerning the use of `opti.callback(my_function)`.

- Check if iterations are in restoration phase: only the iterations with no `r` before the number are having a callback called on. In the restoration phase (`r`) the callbacks don't work in Ipopt. 
