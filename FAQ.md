## Frequently Asked Questions 

**Q: The build system is not able locate DlsMat or experiences linking problems with some IDA-libraries **

A: Make sure that you are using Sundials 2.4, the latest version at the time of writing. 

**Q: I am not familiar with Python, can I use CasADi from Matlab instead? **

A: No, but you can, in principle, use CasADi from Octave, which uses syntax almost identical to Matlab. Both the Octave and the Python interfaces are auto-generated using SWIG. CasADi was interfaced with Matlab at some point, but the work was discontinued since it was impossible to maintain. If someone writes a SWIG to Matlab-interface in the near future, please let us know.

**Q: How do I get debugging information?**

A: Use option verbose or addMonitor on functions.
```py
f.setOption("verbose",True)
```

```py
f.addMonitor("eval_h")
```

`addMonitor` works for example on CVodeIntegrator, where you can use any combination of:
 * eval_f
 * eval_grad_f
 * eval_g
 * eval_jac_g
 * eval_h
