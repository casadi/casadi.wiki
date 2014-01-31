The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [6ba0aa527e823311fe654b7ef7c4ea65b3f5e505](https://github.com/casadi/casadi/commit/6ba0aa527e823311fe654b7ef7c4ea65b3f5e505), changelist 0c28447, a34ca54, 3f70956, 381973d, ce6d1f3, 9aff7a8, fcdd0b8, 6ba0aa5. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -passoptions="--ignore_memory_light"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. control.py
05. misc.py
06. qpsolver.py
07. typemaps.py
08. sparsity.py
09. symbolic.py
10. sdp.py
11. implicitfunction.py
12. integration.py
13. simulator.py
14. typemaps_futurediv.py
15. matrix.py
16. ocp.py
17. mx.py
18. nlp.py
19. vectortools.py
20. fx.py
21. lpsolver.py
22. ad.py
23. socpsolver.py
24. sx.py
25. mx_jacobian_sparsity.py
Ran 25 tests, 0 fails.
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="--ignore_memory_heavy"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. control.py
05. misc.py
06. qpsolver.py
07. typemaps.py
08. sparsity.py
09. symbolic.py
10. sdp.py
11. implicitfunction.py
12. integration.py
13. simulator.py
14. typemaps_futurediv.py
15. matrix.py
16. ocp.py
17. mx.py
18. nlp.py
19. vectortools.py
20. fx.py
21. lpsolver.py
22. ad.py
23. socpsolver.py
24. sx.py
25. mx_jacobian_sparsity.py
Ran 25 tests, 0 fails.
python internal/test_oct.py octave
Running test in octave
01. concat.m
02. test.m
Ran 2 tests, 0 fails.
python internal/test_py.py '../documentation/examples'
Running test in ../documentation/examples
01. expand.py
02. customfunction.py
03. parallelizer.py
04. ssym.py
05. jacSparsity.py
06. generateCode.py
07. SXFunction_constr_py.py
08. symbolicsubstitution.py
09. countNodes.py
10. tolerance.py
11. simulator.py
12. controlsimulator.py
13. monodromy.py
14. idas.py
In ../documentation/examples/integrators, idas.py failed:
==============================
returncode:  1
[-0.333333,4.77917,0.25,16.3722]
0
Matrix<SX>(rows = 1, cols = 1, nnz = 0)

Traceback (most recent call last):
  File "idas.py", line 91, in <module>
    I.setOption("init_z",Z_)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py", line 5483, in setOption
    return _casadi.OptionsFunctionality_setOption(self, *args)
RuntimeError:  on line 198 of file "/home/casadibot/slaves/linuxbot/full/source/symbolic/options_functionality.cpp"
Unknown option: init_z

Did you mean one of the following?
> "monitor"          [OT_STRINGVECTOR] (not set)
     "Monitors to be activated"
     Allowed values:  'inputs' 'outputs' 'correctInitialConditions' 'res' 'resS' 'resB' 'rhsQB' 'bjacB' 'jtimesB' 'psetupB' 'psolveB' 'psetup'
> "abstol"          [OT_REAL] = 1e-08
     "Absolute tolerence  for the IVP solution"
> "tf"          [OT_REAL] = 1
     "End of the time horizon"
> "t0"          [OT_REAL] = 0
     "Beginning of the time horizon"
> "reltol"          [OT_REAL] = 1e-06
     "Relative tolerence for the IVP solution"
Use printOptions() to get a full list of options.



==============================
15. jacobian.py
16. dulmageMendelsohn.py
17. coloring.py
18. stronglyConnectedComponents.py
19. createParent.py
20. matrix_expand.py
21. veccat.py
22. limitPrinting.py
23. assertion.py
24. printme.py
25. dotdraw.py
26. callback.py
27. KinsolSolver.py
28. NewtonImplicitSolver.py
29. NLPImplicitSolver.py
30. exacthessian.py
31. ipopt.py
32. LinearSolver.py
Ran 32 tests, 1 fails.
make: *** [examples_indoc_py] Error 1

```
