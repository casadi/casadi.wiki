The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was efb295271a814748f61e3d6814acdce2ba1f3f30, changelist e918f94, cf54d04, f8634a1, 047930c, aad04d2, 5b33a44, 72b31db, ab513f8, 4d62de3, f8989d3, 9647803, 4d9140a, f44e77a, ad06bef, cced52a, 9c7db18, b78faae, c2a2662, ee70e88, 4f8cb63, e054180, ec87594, c7fb624, 8f19923, 7aa6724, e231d20, 5c06b6f, 17cfa81, c6f0b24, 698be0a, ac21d48, eb33d7a, 043eb4e, 90e363e, 03fe376, 5b47276, 8d9361b, 825c308, f33d992, 22f2c69, d401ddb, ec7b607, a478cc1, d20d01e, ff2af40, 99373a8, 6fe1f0a, bfd6852, 5d0d458, 49de896, 455fbdd, 156d225, 42ffe5f, 9160400, 5cc40f3, 6790838, 3ac50fb, 471c639, c5a6d12, 856e1da, 71b9d64, 475f160, 7bcfcf5, 02f83b4, 20f8929, e34d21f, a68a958, 3f36049, efb2952. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" # No memory checks
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. symbolic.py
07. sdp.py
08. implicitfunction.py
09. integration.py
10. simulator.py
11. typemaps_futurediv.py
12. matrix.py
13. ocp.py
14. mx.py
15. nlp.py
16. vectortools.py
17. fx.py
18. ad.py
19. sx.py
20. mx_jacobian_sparsity.py
Ran 20 tests, 0 fails.
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="memcheck-memcheck"
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. symbolic.py
07. sdp.py
08. implicitfunction.py
09. integration.py
10. simulator.py
11. typemaps_futurediv.py
12. matrix.py
13. ocp.py
14. mx.py
15. nlp.py
16. vectortools.py
17. fx.py
18. ad.py
19. sx.py
20. mx_jacobian_sparsity.py
Ran 20 tests, 0 fails.
python internal/test_oct.py octave
Running test in octave
01. concat.m
02. test.m
Ran 2 tests, 0 fails.
python internal/test_py.py '../documentation/examples'
Running test in ../documentation/examples
01. expand.py
02. pyfunction.py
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
15. jacobian.py
16. dulmageMendelsohn.py
17. coloring.py
18. stronglyConnectedComponents.py
19. createParent.py
20. mapping.py
In ../documentation/examples/MX, mapping.py failed:
==============================
returncode:  1
A =  mapping(dense 2-by-1 matrix, dependencies: [V], nonzeros: [0,1,])
A.mapping() =  [0,1]
B =  V[2]
B.mapping() =  2
C =  reshape(mapping(dense 10-by-1 matrix, dependencies: [V], nonzeros: [3,4,5,6,7,8,9,10,11,12,]))
C.mapping() = 

Traceback (most recent call last):
  File "mapping.py", line 39, in <module>
    print "C.mapping() = ", C.mapping()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 12923, in mapping
    return _casadi.MX_mapping(self, iind)
RuntimeError: The assertion "m!=0" on line 990 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/mx/mx.cpp" failed. 
mapping: argument MX should point to a Mapping node


==============================
21. veccat.py
22. limitPrinting.py
23. printme.py
24. dotdraw.py
25. callback.py
26. KinsolSolver.py
27. exacthessian.py
28. ipopt.py
29. LinearSolver.py
30. minmax.py
31. minmax.py
Ran 31 tests, 1 fails.
make: *** [examples_indoc_py] Error 1

```
