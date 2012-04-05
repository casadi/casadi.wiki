## Frequently Asked Questions 

### Meta 
**Q: I am not familiar with Python, can I use CasADi from Matlab instead? **

A: No, but you can use CasADi from Octave, which uses syntax almost identical to Matlab. The Octave front-end is now complete and ready to use, but not as well tested or documented as the Python front-end. CasADi was indeed interfaced with Matlab at some point, but the work was discontinued since it was impossible to maintain. We are also [interested](https://sourceforge.net/apps/trac/casadi/ticket/176) in adding a Matlab module to SWIG (we have some ideas on how to do it) and at the same time add a front-end to CasADi, but we currently do not have the manpower for this task. If you are willing to take on this task, please let us know. We would be happy to provide guidance.

**Q: What makes CasADi different from other CAS systems?**

CasADi makes no attept of being a complete CAS in terms of the types of operations supported. There is only a limited support for operations such as symbolic simplifications, integrals, limits etc. On the other hand, CasADi contains state-of-the-art implementations of several flavors of [automatic differentiation](http://en.wikipedia.org/wiki/Automatic_differentiation) and uses a memory efficient way of representing symbolic expressions, inspired from this field. This makes it possible to represent very large expressions that conventional computer algebra systems fail to handle. This includes expressions defined by recursions that cannot be simplified, for example:

```py
from casadi import *
from numpy import *
x=SX("x")
y=x
for i in range(100):
y = sin(y)*y
```

In CasADi, this code executes in the blink of a second, whereas conventional computer algebra systems fail to construct the expression altogether. For comparison, test for example:
 * In Matlab using the Symbolic Math Toolbox: 
   {{{
x=sym('x');
y=x;
for i=1:100
y = sin(y)*y;
end
   
```
 * In Maple (version 15):
```
y := x;
for k from 1 to 100 do
y := sin(y)*y;
end do;
```
 * In Sympy (version ??):
```py
from sympy import *
x=symbols("x")
y=x
for i in range(100):
y = sin(y)*y
```
* In Maxima:
```
x: 'x; y: x; for i from 1 thru 100 do ((y: sin(y)*y)); end;
```

Other important features are the support for symbolic sparse matrices and highly efficient virtual machines for numerically evaluating functions defined by expression graphs made up by scalar valued operations (as above) or sparse matrix valued operations.

### Installing 
**Q: The build system is not able locate DlsMat or experiences linking problems with some IDA-libraries **

A: Make sure that you are using Sundials 2.4, the latest version at the time of writing. 


**Q: How do I point the build system to another flavour of Python?**

A: introduce a "SET(CMAKE_USE_PYTHON_VERSION myversionnumber)" into the main CMakeLists.txt file.

Background: the SWIG build system relies on !PythonLibs (PYTHONLIBS_FOUND, PYTHON_LIBRARIES, PYTHON_INCLUDE_PATH) and !PythonInterp (PYTHONINTERP_FOUND, PYTHON_EXECUTABLE).

**Q: On Windows, using CMake, I get an error:**
```
Error running link command: The parameter is incorrect
NMAKE : fatal error U1077: '"C:\Program Files (x86)\CMake 2.8\bin\cmake.exe"' :return code '0x2'
```
A: The NMake approach is not recommended. Try the first approach.

**Q: Whenever I attempt to use the Python interface, I get an error:**
```
ImportError: /usr/lib/libcoinhsl.so.0: undefined symbol: metis_nodend_
```

 * `ImportError: libmpichcxx.so.2: cannot open shared object file: No such file or directory`
 ** `sudo apt-get install libmpich2-dev`

### Using 

**Q: Help! I got segmentation fault. What do do?**

A: First find out where the segmentation fault took place, for example using [[gdb]] (here it helps if you've built CasADi in debug mode!). [[gdb]] works from the command line and you can also use it for Python scripts:
```
gdb python
run example_name.py
bt
```

Another excellent debugging tool in Linux is Valgrind. Valgrind, as [[gdb]], can be used through Python (though in this case you might need to suppress some errors).
```
valgrind python example_name.py
```

If you have compiled CasADi using either Visual C++ or Eclipse, use the debugging facilities available in these tools.

If the segmentation fault took place inside CasADi, please notify the developers.

**Q:  My segmentation fault was caused in CVAdataStore... **

A: There is something wrong with the checkpointing in Sundials. Increasing the number of steps per checkpoint (so that no checkpoints are created at all) is a workaround fix:
```py
integrator.setOption("steps_per_checkpoint",1000)
```

A better option to patch `CVodes` using the [following instructions](checkpointingbug). The same error also appears in IDAS.

 
**Q: My attempts to use KINSol solver always result in "The linear solver's setup function failed in an unrecoverable manner." **

A: This could indicate that you should provide (better) initial conditions. Use `output(0)` to set them.

**Q: I want to evaluate a function/integrate/solve for different numerical arguments and collect output as I go, but I end up with all the output being identical**

A: Note that copies in Python are shallow by default and fx.output() gives a reference/pointer to an internal data structure. So if you want save fx.output(), you need to make a deep copy using for example DMatrix(fx.output()) before doing the next evaluation.

**Q: Using the IPOPT solver on a simple system with an obvious solution, I get reports of "infeasibility" unless I specifify bounds**

A: Beware that the inputs NLP_UBX and NLP_LBX to the ipoptsolver are both identically zero by default, such that the only feasibly point is all-zero. In fact any inputs in Casadi are always default zero. Just pick some reasonable bounds for your problem.

**Q: I keep getting this weird error when I try simple MX multiplication in python**
```
Possible C/C++ prototypes are:
prod(CasADi::MX *,CasADi::MX const &)
prod(CasADi::MX *,double)
```
A: You have probably done a `from numpy import *` after the casadi import. This overwrote casadi.prod.
Solution: `import casadi as C` and use `C.prod` instead of `prod`.

**Q: ExternalFunction doesn't find my library, though it is in the working directory**

A: On linux, try prefixing the library name with "./"

**Q: In python, I cannot even do basic operations like sqrt: I get a NameError: name 'sqrt' is not defined**

A: You should do a `from numpy import *` before you can use this functionality.

**Q: In using the IdasIntegrator, I get error `Module "IDASolve" returned flag -3 ("IDA_ERR_FAIL"). Consult Idas documentation.`**

A: Consult Idas documentation. (Tip: Have you made sure that the DAE Jacobian is non-singular, i.e. index-1?)

**Q: In using the IdasIntegrator, I get an error `Module "IDACalcIC" returned flag -14 ("IDA_NO_RECOVERY"). Consult Idas documentation.`**

A: Consult Idas documentation. (Tip: Have you made sure that the DAE Jacobian is non-singular, i.e. index-1?)

**Q: In using IpoptSolver with MA57 linear_solver, I get the following error**:
```
Tried to obtain MA57 from shared library "libhsl.so", but the following error occured:
/usr/lib/libhsl.so: undefined symbol: dgemm_
```

A: Verify that the symbol is indeed missing:
`strings /usr/lib/libhsl.so | grep dgemm_ `.

**Q: I compiled swig using WITH_SWIG_SPLIT, and I'm seeing strange behaviour.**

A: The SWIG manual warns about the use of static libraries. Set ENABLE_SHARED to ON if you haven't already.

```
terminate called after throwing an instance of 'swig::stop_iteration'
```
A: We don't know how to resolve this error. Fall back to WITH_SWIG_SPLIT=OFF. 

**Q: The derivatives I get out of CasADi are wrong. `ipoptsolver.setOption('derivative_check','first-order')` reveals this.**

A: There are some non-CasADi related reasons for sensitivities going wrong:

 * #320 - The sundials interface might require setting `fsens_abstol`, `fsens_reltol` and `fsens_err_con` to non-default values in some special cases.

While we give priority to fixing bugs dealing with sensitivity and we build in regression tests, it is not impossible to find a genuine bug. Please report this. 

**Q: I get an error that reads 'Please notify the CasADi developers.' **

A: Right, that's a genuine bug. Please do [notify us](reportbug) to make CasADi better.

**Q: I am a CasADi developer. How do I fix the above error?**

A: The most important thing is to get a stacktrace, so you can see where things went wrong. For C++ code, just use [[gdb]]. For python code, first put `CasadiOptions.setCatchErrorsPython(False)` somewhere high in the python code. The error will now crash the python interface, and you will be able to use [[gdb]] to get a stacktrace.

### How do I ... 

**... get debugging information?**

A: Use option `verbose` and option `monitor`.
```py
f.setOption("verbose",True)
```

```py
f.setOption("monitor",["eval_f"])
```

In the Ipopt interface, for example, `addMonitor` allows you to monitor:
 * `eval_f`
 * `eval_grad_f`
 * `eval_jac_g`

The API docs provides a table with available monitors for each function. Monitors are added to the source code ad-hoc when the need arises.

A: Use `[printme` to inspect the numerical value of symbolic variables when they are evaluated. 

A: Use [[graphdrawing]] to see a graphical representation of an SX or MX graph.

**... get a scalar from DMatrix?**

A: You can always use toScalar() member function
In python, the float() global function works as well. In normal circumstances, you don't need this in python. The 1x1 DMatrix will be interpreted as float when required. Notify the [[developers]] if you have a non-working use case.
In octave, you may need to resort to toScalar() for now.

**... plot intermediate results of an nlp on the screen interactively**

A: You need to use the Python interface. First follow [these instructions](enableIpoptCallback).

Some python snippets you may need:
```py
import matplotlib
matplotlib.interactive(True)

ion()
```

```
axis.relim()
axis.autoscale_view()
```

```
lines.set_ydata
```

Strangely, animated plotting does not seem to work in Spyder.

**... capture the output (stdout) generated from casadi in python**

