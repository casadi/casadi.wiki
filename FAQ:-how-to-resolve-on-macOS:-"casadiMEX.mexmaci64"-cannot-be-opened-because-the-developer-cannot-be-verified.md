On macOS Ventura, you might get this message after adding CasADi to the MATLAB path:

![image](https://user-images.githubusercontent.com/5903408/201143334-1def99da-4fb7-4d34-aa78-7716954817e9.png)

You need to open "Security & Privacy", the "General" tab, click the lock to allow changes, and then select "App Store and identified developers", and the problematic library will show up and you need to press "Allow Anyway":

![image](https://user-images.githubusercontent.com/5903408/201143956-c8134cb7-6120-47fc-838e-f37e9cd67960.png)

This is unfortunately an iterative procedure. New error messages will show up with each of the library files one by one. You need to go back to this dialog and allow them. It's best to keep trying to run your code until you have added all the needed files. 

Hint: typing `casadi.MX` will allow you to check if the main CasADi MEX could be loaded.