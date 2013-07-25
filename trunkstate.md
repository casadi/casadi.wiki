The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [4d438094b5ef069ba9add4d962841bf70ef00edb](https://github.com/casadi/casadi/commit/4d438094b5ef069ba9add4d962841bf70ef00edb), changelist 8cd94fd, cb24e31, 9cf0ee0, 3833d7b, 1a6a6ad, 20cbe96, 4d43809. 
 Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -passoptions="--ignore_memory_light"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. misc.py
05. qpsolver.py
06. typemaps.py
07. sparsity.py
08. symbolic.py
09. sdp.py
10. implicitfunction.py
11. integration.py
12. simulator.py
13. typemaps_futurediv.py
14. matrix.py
15. ocp.py
16. mx.py
17. nlp.py
18. vectortools.py
19. fx.py
20. lpsolver.py
21. ad.py
22. socpsolver.py
23. sx.py
24. mx_jacobian_sparsity.py
Ran 24 tests, 0 fails.
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py" -memcheck -passoptions="--ignore_memory_heavy"
Running test in python
01. tools.py
02. qcqpsolver.py
03. linearsolver.py
04. misc.py
05. qpsolver.py
06. typemaps.py
07. sparsity.py
08. symbolic.py
09. sdp.py
10. implicitfunction.py
11. integration.py
12. simulator.py
13. typemaps_futurediv.py
14. matrix.py
15. ocp.py
16. mx.py
17. nlp.py
18. vectortools.py
19. fx.py
20. lpsolver.py
21. ad.py
In python, ad.py failed:
==============================
returncode:  1
 forward Jacobian on SX. Input dense column, Output dense column
 forward Jacobian on SX. Input dense column, Output dense column
 reverse Jacobian on SX. Input dense column, Output dense column
 reverse Jacobian on SX. Input dense column, Output dense column
 forward Jacobian on SX. Input dense column, Output sparse column
 forward Jacobian on SX. Input dense column, Output sparse column
 reverse Jacobian on SX. Input dense column, Output sparse column
 reverse Jacobian on SX. Input dense column, Output sparse column
 forward Jacobian on SX. Input sparse column, Output dense column
 forward Jacobian on SX. Input sparse column, Output dense column
 reverse Jacobian on SX. Input sparse column, Output dense column
 reverse Jacobian on SX. Input sparse column, Output dense column
 forward Jacobian on SX. Input sparse column, Output sparse column
 forward Jacobian on SX. Input sparse column, Output sparse column
 reverse Jacobian on SX. Input sparse column, Output sparse column
 reverse Jacobian on SX. Input sparse column, Output sparse column
 forward Jacobian on SX. Input dense column, Output dense row
 forward Jacobian on SX. Input dense column, Output dense row
 reverse Jacobian on SX. Input dense column, Output dense row
 reverse Jacobian on SX. Input dense column, Output dense row
 forward Jacobian on SX. Input dense column, Output sparse row
 forward Jacobian on SX. Input dense column, Output sparse row
 reverse Jacobian on SX. Input dense column, Output sparse row
 reverse Jacobian on SX. Input dense column, Output sparse row
 forward Jacobian on SX. Input sparse column, Output dense row
 forward Jacobian on SX. Input sparse column, Output dense row
 reverse Jacobian on SX. Input sparse column, Output dense row
 reverse Jacobian on SX. Input sparse column, Output dense row
 forward Jacobian on SX. Input sparse column, Output sparse row
 forward Jacobian on SX. Input sparse column, Output sparse row
 reverse Jacobian on SX. Input sparse column, Output sparse row
 reverse Jacobian on SX. Input sparse column, Output sparse row
 forward Jacobian on SX. Input dense column, Output dense matrix
 forward Jacobian on SX. Input dense column, Output dense matrix
 reverse Jacobian on SX. Input dense column, Output dense matrix
 reverse Jacobian on SX. Input dense column, Output dense matrix
 forward Jacobian on SX. Input dense column, Output sparse matrix
 forward Jacobian on SX. Input dense column, Output sparse matrix
 reverse Jacobian on SX. Input dense column, Output sparse matrix
 reverse Jacobian on SX. Input dense column, Output sparse matrix
 forward Jacobian on SX. Input sparse column, Output dense matrix
 forward Jacobian on SX. Input sparse column, Output dense matrix
 reverse Jacobian on SX. Input sparse column, Output dense matrix
 reverse Jacobian on SX. Input sparse column, Output dense matrix
 forward Jacobian on SX. Input sparse column, Output sparse matrix
 forward Jacobian on SX. Input sparse column, Output sparse matrix
 reverse Jacobian on SX. Input sparse column, Output sparse matrix
 reverse Jacobian on SX. Input sparse column, Output sparse matrix
 forward Jacobian on SX. Input dense row, Output dense column
 forward Jacobian on SX. Input dense row, Output dense column
 reverse Jacobian on SX. Input dense row, Output dense column
 reverse Jacobian on SX. Input dense row, Output dense column
 forward Jacobian on SX. Input dense row, Output sparse column
 forward Jacobian on SX. Input dense row, Output sparse column
 reverse Jacobian on SX. Input dense row, Output sparse column
 reverse Jacobian on SX. Input dense row, Output sparse column
 forward Jacobian on SX. Input sparse row, Output dense column
 forward Jacobian on SX. Input sparse row, Output dense column
 reverse Jacobian on SX. Input sparse row, Output dense column
 reverse Jacobian on SX. Input sparse row, Output dense column
 forward Jacobian on SX. Input sparse row, Output sparse column
 forward Jacobian on SX. Input sparse row, Output sparse column
 reverse Jacobian on SX. Input sparse row, Output sparse column
 reverse Jacobian on SX. Input sparse row, Output sparse column
 forward Jacobian on SX. Input dense row, Output dense row
 forward Jacobian on SX. Input dense row, Output dense row
 reverse Jacobian on SX. Input dense row, Output dense row
 reverse Jacobian on SX. Input dense row, Output dense row
 forward Jacobian on SX. Input dense row, Output sparse row
 forward Jacobian on SX. Input dense row, Output sparse row
 reverse Jacobian on SX. Input dense row, Output sparse row
 reverse Jacobian on SX. Input dense row, Output sparse row
 forward Jacobian on SX. Input sparse row, Output dense row
 forward Jacobian on SX. Input sparse row, Output dense row
 reverse Jacobian on SX. Input sparse row, Output dense row
 reverse Jacobian on SX. Input sparse row, Output dense row
 forward Jacobian on SX. Input sparse row, Output sparse row
 forward Jacobian on SX. Input sparse row, Output sparse row
 reverse Jacobian on SX. Input sparse row, Output sparse row
 reverse Jacobian on SX. Input sparse row, Output sparse row
 forward Jacobian on SX. Input dense row, Output dense matrix
 forward Jacobian on SX. Input dense row, Output dense matrix
 reverse Jacobian on SX. Input dense row, Output dense matrix
 reverse Jacobian on SX. Input dense row, Output dense matrix
 forward Jacobian on SX. Input dense row, Output sparse matrix
 forward Jacobian on SX. Input dense row, Output sparse matrix
 reverse Jacobian on SX. Input dense row, Output sparse matrix
 reverse Jacobian on SX. Input dense row, Output sparse matrix
 forward Jacobian on SX. Input sparse row, Output dense matrix
 forward Jacobian on SX. Input sparse row, Output dense matrix
 reverse Jacobian on SX. Input sparse row, Output dense matrix
 reverse Jacobian on SX. Input sparse row, Output dense matrix
 forward Jacobian on SX. Input sparse row, Output sparse matrix
 forward Jacobian on SX. Input sparse row, Output sparse matrix
 reverse Jacobian on SX. Input sparse row, Output sparse matrix
 reverse Jacobian on SX. Input sparse row, Output sparse matrix
 forward Jacobian on SX. Input dense matrix, Output dense column
 forward Jacobian on SX. Input dense matrix, Output dense column
 reverse Jacobian on SX. Input dense matrix, Output dense column
 reverse Jacobian on SX. Input dense matrix, Output dense column
 forward Jacobian on SX. Input dense matrix, Output sparse column
 forward Jacobian on SX. Input dense matrix, Output sparse column
 reverse Jacobian on SX. Input dense matrix, Output sparse column
 reverse Jacobian on SX. Input dense matrix, Output sparse column
 forward Jacobian on SX. Input sparse matrix, Output dense column
 forward Jacobian on SX. Input sparse matrix, Output dense column
 reverse Jacobian on SX. Input sparse matrix, Output dense column
 reverse Jacobian on SX. Input sparse matrix, Output dense column
 forward Jacobian on SX. Input sparse matrix, Output sparse column
 forward Jacobian on SX. Input sparse matrix, Output sparse column
 reverse Jacobian on SX. Input sparse matrix, Output sparse column
 reverse Jacobian on SX. Input sparse matrix, Output sparse column
 forward Jacobian on SX. Input dense matrix, Output dense row
 forward Jacobian on SX. Input dense matrix, Output dense row
 reverse Jacobian on SX. Input dense matrix, Output dense row
 reverse Jacobian on SX. Input dense matrix, Output dense row
 forward Jacobian on SX. Input dense matrix, Output sparse row
 forward Jacobian on SX. Input dense matrix, Output sparse row
 reverse Jacobian on SX. Input dense matrix, Output sparse row
 reverse Jacobian on SX. Input dense matrix, Output sparse row
 forward Jacobian on SX. Input sparse matrix, Output dense row
 forward Jacobian on SX. Input sparse matrix, Output dense row
 reverse Jacobian on SX. Input sparse matrix, Output dense row
 reverse Jacobian on SX. Input sparse matrix, Output dense row
 forward Jacobian on SX. Input sparse matrix, Output sparse row
 forward Jacobian on SX. Input sparse matrix, Output sparse row
 reverse Jacobian on SX. Input sparse matrix, Output sparse row
 reverse Jacobian on SX. Input sparse matrix, Output sparse row
 forward Jacobian on SX. Input dense matrix, Output dense matrix
 forward Jacobian on SX. Input dense matrix, Output dense matrix
 reverse Jacobian on SX. Input dense matrix, Output dense matrix
 reverse Jacobian on SX. Input dense matrix, Output dense matrix
 forward Jacobian on SX. Input dense matrix, Output sparse matrix
 forward Jacobian on SX. Input dense matrix, Output sparse matrix
 reverse Jacobian on SX. Input dense matrix, Output sparse matrix
 reverse Jacobian on SX. Input dense matrix, Output sparse matrix
 forward Jacobian on SX. Input sparse matrix, Output dense matrix
 forward Jacobian on SX. Input sparse matrix, Output dense matrix
 reverse Jacobian on SX. Input sparse matrix, Output dense matrix
 reverse Jacobian on SX. Input sparse matrix, Output dense matrix
 forward Jacobian on SX. Input sparse matrix, Output sparse matrix
 forward Jacobian on SX. Input sparse matrix, Output sparse matrix
 reverse Jacobian on SX. Input sparse matrix, Output sparse matrix
 reverse Jacobian on SX. Input sparse matrix, Output sparse matrix
adj AD on MX. Input dense column, Output dense column
adj AD on MX. Input dense column, Output dense column
adj AD on MX. Input dense column, Output dense column
adj AD on MX. Input dense column, Output dense column
adj AD on MX. Input dense column, Output sparse column
adj AD on MX. Input dense column, Output sparse column
adj AD on MX. Input dense column, Output sparse column
adj AD on MX. Input dense column, Output sparse column
adj AD on MX. Input sparse column, Output dense column
adj AD on MX. Input sparse column, Output dense column
adj AD on MX. Input sparse column, Output dense column
adj AD on MX. Input sparse column, Output dense column
adj AD on MX. Input sparse column, Output sparse column
adj AD on MX. Input sparse column, Output sparse column
adj AD on MX. Input sparse column, Output sparse column
adj AD on MX. Input sparse column, Output sparse column
adj AD on MX. Input dense column, Output dense row
adj AD on MX. Input dense column, Output dense row
adj AD on MX. Input dense column, Output dense row
adj AD on MX. Input dense column, Output dense row
adj AD on MX. Input dense column, Output sparse row
adj AD on MX. Input dense column, Output sparse row
adj AD on MX. Input dense column, Output sparse row
adj AD on MX. Input dense column, Output sparse row
adj AD on MX. Input sparse column, Output dense row
adj AD on MX. Input sparse column, Output dense row
adj AD on MX. Input sparse column, Output dense row
adj AD on MX. Input sparse column, Output dense row
adj AD on MX. Input sparse column, Output sparse row
adj AD on MX. Input sparse column, Output sparse row
adj AD on MX. Input sparse column, Output sparse row
adj AD on MX. Input sparse column, Output sparse row
adj AD on MX. Input dense column, Output dense matrix
adj AD on MX. Input dense column, Output dense matrix
adj AD on MX. Input dense column, Output dense matrix
adj AD on MX. Input dense column, Output dense matrix
adj AD on MX. Input dense column, Output sparse matrix
adj AD on MX. Input dense column, Output sparse matrix
adj AD on MX. Input dense column, Output sparse matrix
adj AD on MX. Input dense column, Output sparse matrix
adj AD on MX. Input sparse column, Output dense matrix
adj AD on MX. Input sparse column, Output dense matrix
adj AD on MX. Input sparse column, Output dense matrix
adj AD on MX. Input sparse column, Output dense matrix
adj AD on MX. Input sparse column, Output sparse matrix
adj AD on MX. Input sparse column, Output sparse matrix
adj AD on MX. Input sparse column, Output sparse matrix
adj AD on MX. Input sparse column, Output sparse matrix
adj AD on MX. Input dense row, Output dense column
adj AD on MX. Input dense row, Output dense column
adj AD on MX. Input dense row, Output dense column
adj AD on MX. Input dense row, Output dense column
adj AD on MX. Input dense row, Output sparse column
adj AD on MX. Input dense row, Output sparse column
adj AD on MX. Input dense row, Output sparse column
adj AD on MX. Input dense row, Output sparse column
adj AD on MX. Input sparse row, Output dense column
adj AD on MX. Input sparse row, Output dense column
adj AD on MX. Input sparse row, Output dense column
adj AD on MX. Input sparse row, Output dense column
adj AD on MX. Input sparse row, Output sparse column
adj AD on MX. Input sparse row, Output sparse column
adj AD on MX. Input sparse row, Output sparse column
adj AD on MX. Input sparse row, Output sparse column
adj AD on MX. Input dense row, Output dense row
adj AD on MX. Input dense row, Output dense row
adj AD on MX. Input dense row, Output dense row
adj AD on MX. Input dense row, Output dense row
adj AD on MX. Input dense row, Output sparse row
adj AD on MX. Input dense row, Output sparse row
adj AD on MX. Input dense row, Output sparse row
adj AD on MX. Input dense row, Output sparse row
adj AD on MX. Input sparse row, Output dense row
adj AD on MX. Input sparse row, Output dense row
adj AD on MX. Input sparse row, Output dense row
adj AD on MX. Input sparse row, Output dense row
adj AD on MX. Input sparse row, Output sparse row
adj AD on MX. Input sparse row, Output sparse row
adj AD on MX. Input sparse row, Output sparse row
adj AD on MX. Input sparse row, Output sparse row
adj AD on MX. Input dense row, Output dense matrix
adj AD on MX. Input dense row, Output dense matrix
adj AD on MX. Input dense row, Output dense matrix
adj AD on MX. Input dense row, Output dense matrix
adj AD on MX. Input dense row, Output sparse matrix
adj AD on MX. Input dense row, Output sparse matrix
adj AD on MX. Input dense row, Output sparse matrix
adj AD on MX. Input dense row, Output sparse matrix
adj AD on MX. Input sparse row, Output dense matrix
adj AD on MX. Input sparse row, Output dense matrix
adj AD on MX. Input sparse row, Output dense matrix
adj AD on MX. Input sparse row, Output dense matrix
adj AD on MX. Input sparse row, Output sparse matrix
adj AD on MX. Input sparse row, Output sparse matrix
adj AD on MX. Input sparse row, Output sparse matrix
adj AD on MX. Input sparse row, Output sparse matrix
adj AD on MX. Input dense matrix, Output dense column
adj AD on MX. Input dense matrix, Output dense column
adj AD on MX. Input dense matrix, Output dense column
adj AD on MX. Input dense matrix, Output dense column
adj AD on MX. Input dense matrix, Output sparse column
adj AD on MX. Input dense matrix, Output sparse column
adj AD on MX. Input dense matrix, Output sparse column
adj AD on MX. Input dense matrix, Output sparse column
adj AD on MX. Input sparse matrix, Output dense column
adj AD on MX. Input sparse matrix, Output dense column
adj AD on MX. Input sparse matrix, Output dense column
adj AD on MX. Input sparse matrix, Output dense column
adj AD on MX. Input sparse matrix, Output sparse column
adj AD on MX. Input sparse matrix, Output sparse column
adj AD on MX. Input sparse matrix, Output sparse column
adj AD on MX. Input sparse matrix, Output sparse column
adj AD on MX. Input dense matrix, Output dense row
adj AD on MX. Input dense matrix, Output dense row
adj AD on MX. Input dense matrix, Output dense row
adj AD on MX. Input dense matrix, Output dense row
adj AD on MX. Input dense matrix, Output sparse row
adj AD on MX. Input dense matrix, Output sparse row
adj AD on MX. Input dense matrix, Output sparse row
adj AD on MX. Input dense matrix, Output sparse row
adj AD on MX. Input sparse matrix, Output dense row
adj AD on MX. Input sparse matrix, Output dense row
adj AD on MX. Input sparse matrix, Output dense row
adj AD on MX. Input sparse matrix, Output dense row
adj AD on MX. Input sparse matrix, Output sparse row
adj AD on MX. Input sparse matrix, Output sparse row
adj AD on MX. Input sparse matrix, Output sparse row
adj AD on MX. Input sparse matrix, Output sparse row
adj AD on MX. Input dense matrix, Output dense matrix
adj AD on MX. Input dense matrix, Output dense matrix
adj AD on MX. Input dense matrix, Output dense matrix
adj AD on MX. Input dense matrix, Output dense matrix
adj AD on MX. Input dense matrix, Output sparse matrix
adj AD on MX. Input dense matrix, Output sparse matrix
adj AD on MX. Input dense matrix, Output sparse matrix
adj AD on MX. Input dense matrix, Output sparse matrix
adj AD on MX. Input sparse matrix, Output dense matrix
adj AD on MX. Input sparse matrix, Output dense matrix
adj AD on MX. Input sparse matrix, Output dense matrix
adj AD on MX. Input sparse matrix, Output dense matrix
adj AD on MX. Input sparse matrix, Output sparse matrix
adj AD on MX. Input sparse matrix, Output sparse matrix
adj AD on MX. Input sparse matrix, Output sparse matrix
adj AD on MX. Input sparse matrix, Output sparse matrix
x
x'
sq(x)
sq(x)'
reshape(x)
reshape(sq(x))
(x+y[0])
(2.*x)
(sq(x)+x)
sq(x)
(x*y[0])
x[0]
sq(x)[0]
(x[0]+x[1])
vertcat(x[1],x[0])
vertsplit(x){1}
evalMX on MX. Input dense column, Output dense column
evalMX on MX. Input dense column, Output sparse column
evalMX on MX. Input sparse column, Output dense column
evalMX on MX. Input sparse column, Output sparse column
evalMX on MX. Input dense column, Output dense row
evalMX on MX. Input dense column, Output sparse row
evalMX on MX. Input sparse column, Output dense row
evalMX on MX. Input sparse column, Output sparse row
evalMX on MX. Input dense column, Output dense matrix
evalMX on MX. Input dense column, Output sparse matrix
evalMX on MX. Input sparse column, Output dense matrix
evalMX on MX. Input sparse column, Output sparse matrix
evalMX on MX. Input dense row, Output dense column
evalMX on MX. Input dense row, Output sparse column
evalMX on MX. Input sparse row, Output dense column
evalMX on MX. Input sparse row, Output sparse column
evalMX on MX. Input dense row, Output dense row
evalMX on MX. Input dense row, Output sparse row
evalMX on MX. Input sparse row, Output dense row
evalMX on MX. Input sparse row, Output sparse row
evalMX on MX. Input dense row, Output dense matrix
evalMX on MX. Input dense row, Output sparse matrix
evalMX on MX. Input sparse row, Output dense matrix
evalMX on MX. Input sparse row, Output sparse matrix
evalMX on MX. Input dense matrix, Output dense column
evalMX on MX. Input dense matrix, Output sparse column
evalMX on MX. Input sparse matrix, Output dense column
evalMX on MX. Input sparse matrix, Output sparse column
evalMX on MX. Input dense matrix, Output dense row
evalMX on MX. Input dense matrix, Output sparse row
evalMX on MX. Input sparse matrix, Output dense row
evalMX on MX. Input sparse matrix, Output sparse row
evalMX on MX. Input dense matrix, Output dense matrix
evalMX on MX. Input dense matrix, Output sparse matrix
evalMX on MX. Input sparse matrix, Output dense matrix
evalMX on MX. Input sparse matrix, Output sparse matrix
evalSX on MX. Input dense column, Output dense column
evalSX on MX. Input dense column, Output sparse column
evalSX on MX. Input sparse column, Output dense column
evalSX on MX. Input sparse column, Output sparse column
evalSX on MX. Input dense column, Output dense row
evalSX on MX. Input dense column, Output sparse row
evalSX on MX. Input sparse column, Output dense row
evalSX on MX. Input sparse column, Output sparse row
evalSX on MX. Input dense column, Output dense matrix
evalSX on MX. Input dense column, Output sparse matrix
evalSX on MX. Input sparse column, Output dense matrix
evalSX on MX. Input sparse column, Output sparse matrix
evalSX on MX. Input dense row, Output dense column
evalSX on MX. Input dense row, Output sparse column
evalSX on MX. Input sparse row, Output dense column
evalSX on MX. Input sparse row, Output sparse column
evalSX on MX. Input dense row, Output dense row
evalSX on MX. Input dense row, Output sparse row
evalSX on MX. Input sparse row, Output dense row
evalSX on MX. Input sparse row, Output sparse row
evalSX on MX. Input dense row, Output dense matrix
evalSX on MX. Input dense row, Output sparse matrix
evalSX on MX. Input sparse row, Output dense matrix
evalSX on MX. Input sparse row, Output sparse matrix
evalSX on MX. Input dense matrix, Output dense column
evalSX on MX. Input dense matrix, Output sparse column
evalSX on MX. Input sparse matrix, Output dense column
evalSX on MX. Input sparse matrix, Output sparse column
evalSX on MX. Input dense matrix, Output dense row
evalSX on MX. Input dense matrix, Output sparse row
evalSX on MX. Input sparse matrix, Output dense row
evalSX on MX. Input sparse matrix, Output sparse row
evalSX on MX. Input dense matrix, Output dense matrix
evalSX on MX. Input dense matrix, Output sparse matrix
evalSX on MX. Input sparse matrix, Output dense matrix
evalSX on MX. Input sparse matrix, Output sparse matrix
evalSX on SX. Input dense column, Output dense column
evalSX on SX. Input dense column, Output sparse column
evalSX on SX. Input sparse column, Output dense column
evalSX on SX. Input sparse column, Output sparse column
evalSX on SX. Input dense column, Output dense row
evalSX on SX. Input dense column, Output sparse row
evalSX on SX. Input sparse column, Output dense row
evalSX on SX. Input sparse column, Output sparse row
evalSX on SX. Input dense column, Output dense matrix
evalSX on SX. Input dense column, Output sparse matrix
evalSX on SX. Input sparse column, Output dense matrix
evalSX on SX. Input sparse column, Output sparse matrix
evalSX on SX. Input dense row, Output dense column
evalSX on SX. Input dense row, Output sparse column
evalSX on SX. Input sparse row, Output dense column
evalSX on SX. Input sparse row, Output sparse column
evalSX on SX. Input dense row, Output dense row
evalSX on SX. Input dense row, Output sparse row
evalSX on SX. Input sparse row, Output dense row
evalSX on SX. Input sparse row, Output sparse row
evalSX on SX. Input dense row, Output dense matrix
evalSX on SX. Input dense row, Output sparse matrix
evalSX on SX. Input sparse row, Output dense matrix
evalSX on SX. Input sparse row, Output sparse matrix
evalSX on SX. Input dense matrix, Output dense column
evalSX on SX. Input dense matrix, Output sparse column
evalSX on SX. Input sparse matrix, Output dense column
evalSX on SX. Input sparse matrix, Output sparse column
evalSX on SX. Input dense matrix, Output dense row
evalSX on SX. Input dense matrix, Output sparse row
evalSX on SX. Input sparse matrix, Output dense row
evalSX on SX. Input sparse matrix, Output sparse row
evalSX on SX. Input dense matrix, Output dense matrix
evalSX on SX. Input dense matrix, Output sparse matrix
evalSX on SX. Input sparse matrix, Output dense matrix
evalSX on SX. Input sparse matrix, Output sparse matrix
adj AD on SX. Input sparse column, Output sparse column
adj AD on SX. Input sparse column, Output dense column
adj AD on SX. Input dense column, Output sparse column
adj AD on SX. Input dense column, Output dense column
adj AD on SX. Input sparse column, Output sparse row
adj AD on SX. Input sparse column, Output dense row
adj AD on SX. Input dense column, Output sparse row
adj AD on SX. Input dense column, Output dense row
adj AD on SX. Input sparse column, Output sparse matrix
adj AD on SX. Input sparse column, Output dense matrix
adj AD on SX. Input dense column, Output sparse matrix
adj AD on SX. Input dense column, Output dense matrix
adj AD on SX. Input sparse row, Output sparse column
adj AD on SX. Input sparse row, Output dense column
adj AD on SX. Input dense row, Output sparse column
adj AD on SX. Input dense row, Output dense column
adj AD on SX. Input sparse row, Output sparse row
adj AD on SX. Input sparse row, Output dense row
adj AD on SX. Input dense row, Output sparse row
adj AD on SX. Input dense row, Output dense row
adj AD on SX. Input sparse row, Output sparse matrix
adj AD on SX. Input sparse row, Output dense matrix
adj AD on SX. Input dense row, Output sparse matrix
adj AD on SX. Input dense row, Output dense matrix
adj AD on SX. Input sparse matrix, Output sparse column
adj AD on SX. Input sparse matrix, Output dense column
adj AD on SX. Input dense matrix, Output sparse column
adj AD on SX. Input dense matrix, Output dense column
adj AD on SX. Input sparse matrix, Output sparse row
adj AD on SX. Input sparse matrix, Output dense row
adj AD on SX. Input dense matrix, Output sparse row
adj AD on SX. Input dense matrix, Output dense row
adj AD on SX. Input sparse matrix, Output sparse matrix
adj AD on SX. Input sparse matrix, Output dense matrix
adj AD on SX. Input dense matrix, Output sparse matrix
adj AD on SX. Input dense matrix, Output dense matrix
adj AD on MX. Input dense column, Output dense column
adj AD on MX. Input dense column, Output sparse column
adj AD on MX. Input sparse column, Output dense column
adj AD on MX. Input sparse column, Output sparse column
adj AD on MX. Input dense column, Output dense row
adj AD on MX. Input dense column, Output sparse row
adj AD on MX. Input sparse column, Output dense row
adj AD on MX. Input sparse column, Output sparse row
adj AD on MX. Input dense column, Output dense matrix
adj AD on MX. Input dense column, Output sparse matrix
adj AD on MX. Input sparse column, Output dense matrix
adj AD on MX. Input sparse column, Output sparse matrix
adj AD on MX. Input dense row, Output dense column
adj AD on MX. Input dense row, Output sparse column
adj AD on MX. Input sparse row, Output dense column
adj AD on MX. Input sparse row, Output sparse column
adj AD on MX. Input dense row, Output dense row
adj AD on MX. Input dense row, Output sparse row
adj AD on MX. Input sparse row, Output dense row
adj AD on MX. Input sparse row, Output sparse row
adj AD on MX. Input dense row, Output dense matrix
adj AD on MX. Input dense row, Output sparse matrix
adj AD on MX. Input sparse row, Output dense matrix
adj AD on MX. Input sparse row, Output sparse matrix
adj AD on MX. Input dense matrix, Output dense column
adj AD on MX. Input dense matrix, Output sparse column
adj AD on MX. Input sparse matrix, Output dense column
adj AD on MX. Input sparse matrix, Output sparse column
adj AD on MX. Input dense matrix, Output dense row
adj AD on MX. Input dense matrix, Output sparse row
adj AD on MX. Input sparse matrix, Output dense row
adj AD on MX. Input sparse matrix, Output sparse row
adj AD on MX. Input dense matrix, Output dense matrix
adj AD on MX. Input dense matrix, Output sparse matrix
adj AD on MX. Input sparse matrix, Output dense matrix
adj AD on MX. Input sparse matrix, Output sparse matrix
Code that used to throw a glibc error
(5, 1)
shape bug
fwd AD on SX. Input sparse column, Output sparse column
fwd AD on SX. Input sparse column, Output dense column
fwd AD on SX. Input dense column, Output sparse column
fwd AD on SX. Input dense column, Output dense column
fwd AD on SX. Input sparse column, Output sparse row
fwd AD on SX. Input sparse column, Output dense row
fwd AD on SX. Input dense column, Output sparse row
fwd AD on SX. Input dense column, Output dense row
fwd AD on SX. Input sparse column, Output sparse matrix
fwd AD on SX. Input sparse column, Output dense matrix
fwd AD on SX. Input dense column, Output sparse matrix
fwd AD on SX. Input dense column, Output dense matrix
fwd AD on SX. Input sparse row, Output sparse column
fwd AD on SX. Input sparse row, Output dense column
fwd AD on SX. Input dense row, Output sparse column
fwd AD on SX. Input dense row, Output dense column
fwd AD on SX. Input sparse row, Output sparse row
fwd AD on SX. Input sparse row, Output dense row
fwd AD on SX. Input dense row, Output sparse row
fwd AD on SX. Input dense row, Output dense row
fwd AD on SX. Input sparse row, Output sparse matrix
fwd AD on SX. Input sparse row, Output dense matrix
fwd AD on SX. Input dense row, Output sparse matrix
fwd AD on SX. Input dense row, Output dense matrix
fwd AD on SX. Input sparse matrix, Output sparse column
fwd AD on SX. Input sparse matrix, Output dense column
fwd AD on SX. Input dense matrix, Output sparse column
fwd AD on SX. Input dense matrix, Output dense column
fwd AD on SX. Input sparse matrix, Output sparse row
fwd AD on SX. Input sparse matrix, Output dense row
fwd AD on SX. Input dense matrix, Output sparse row
fwd AD on SX. Input dense matrix, Output dense row
fwd AD on SX. Input sparse matrix, Output sparse matrix
fwd AD on SX. Input sparse matrix, Output dense matrix
fwd AD on SX. Input dense matrix, Output sparse matrix
fwd AD on SX. Input dense matrix, Output dense matrix
fwd AD on MX. Input dense column, Output dense column
fwd AD on MX. Input dense column, Output sparse column
fwd AD on MX. Input sparse column, Output dense column
fwd AD on MX. Input sparse column, Output sparse column
fwd AD on MX. Input dense column, Output dense row
fwd AD on MX. Input dense column, Output sparse row
fwd AD on MX. Input sparse column, Output dense row
fwd AD on MX. Input sparse column, Output sparse row
fwd AD on MX. Input dense column, Output dense matrix
fwd AD on MX. Input dense column, Output sparse matrix
fwd AD on MX. Input sparse column, Output dense matrix
fwd AD on MX. Input sparse column, Output sparse matrix
fwd AD on MX. Input dense row, Output dense column
fwd AD on MX. Input dense row, Output sparse column
fwd AD on MX. Input sparse row, Output dense column
fwd AD on MX. Input sparse row, Output sparse column
fwd AD on MX. Input dense row, Output dense row
fwd AD on MX. Input dense row, Output sparse row
fwd AD on MX. Input sparse row, Output dense row
fwd AD on MX. Input sparse row, Output sparse row
fwd AD on MX. Input dense row, Output dense matrix
fwd AD on MX. Input dense row, Output sparse matrix
fwd AD on MX. Input sparse row, Output dense matrix
fwd AD on MX. Input sparse row, Output sparse matrix
fwd AD on MX. Input dense matrix, Output dense column
fwd AD on MX. Input dense matrix, Output sparse column
fwd AD on MX. Input sparse matrix, Output dense column
fwd AD on MX. Input sparse matrix, Output sparse column
fwd AD on MX. Input dense matrix, Output dense row
fwd AD on MX. Input dense matrix, Output sparse row
fwd AD on MX. Input sparse matrix, Output dense row
fwd AD on MX. Input sparse matrix, Output sparse row
fwd AD on MX. Input dense matrix, Output dense matrix
fwd AD on MX. Input dense matrix, Output sparse matrix
fwd AD on MX. Input sparse matrix, Output dense matrix
fwd AD on MX. Input sparse matrix, Output sparse matrix
Jacobian chaining
jacobian on SX (SCT). Input dense column, Output dense column
jacobian on SX (SCT). Input dense column, Output sparse column
jacobian on SX (SCT). Input sparse column, Output dense column
jacobian on SX (SCT). Input sparse column, Output sparse column
jacobian on SX (SCT). Input dense column, Output dense row
jacobian on SX (SCT). Input dense column, Output sparse row
jacobian on SX (SCT). Input sparse column, Output dense row
jacobian on SX (SCT). Input sparse column, Output sparse row
jacobian on SX (SCT). Input dense column, Output dense matrix
jacobian on SX (SCT). Input dense column, Output sparse matrix
jacobian on SX (SCT). Input sparse column, Output dense matrix
jacobian on SX (SCT). Input sparse column, Output sparse matrix
jacobian on SX (SCT). Input dense row, Output dense column
jacobian on SX (SCT). Input dense row, Output sparse column
jacobian on SX (SCT). Input sparse row, Output dense column
jacobian on SX (SCT). Input sparse row, Output sparse column
jacobian on SX (SCT). Input dense row, Output dense row
jacobian on SX (SCT). Input dense row, Output sparse row
jacobian on SX (SCT). Input sparse row, Output dense row
jacobian on SX (SCT). Input sparse row, Output sparse row
jacobian on SX (SCT). Input dense row, Output dense matrix
jacobian on SX (SCT). Input dense row, Output sparse matrix
jacobian on SX (SCT). Input sparse row, Output dense matrix
jacobian on SX (SCT). Input sparse row, Output sparse matrix
jacobian on SX (SCT). Input dense matrix, Output dense column
jacobian on SX (SCT). Input dense matrix, Output sparse column
jacobian on SX (SCT). Input sparse matrix, Output dense column
jacobian on SX (SCT). Input sparse matrix, Output sparse column
jacobian on SX (SCT). Input dense matrix, Output dense row
jacobian on SX (SCT). Input dense matrix, Output sparse row
jacobian on SX (SCT). Input sparse matrix, Output dense row
jacobian on SX (SCT). Input sparse matrix, Output sparse row
jacobian on SX (SCT). Input dense matrix, Output dense matrix
jacobian on SX (SCT). Input dense matrix, Output sparse matrix
jacobian on SX (SCT). Input sparse matrix, Output dense matrix
jacobian on SX (SCT). Input sparse matrix, Output sparse matrix
jacsparsity on SX. Input dense column, Output dense column
jacsparsity on SX. Input dense column, Output sparse column
jacsparsity on SX. Input sparse column, Output dense column
jacsparsity on SX. Input sparse column, Output sparse column
jacsparsity on SX. Input dense column, Output dense row
jacsparsity on SX. Input dense column, Output sparse row
jacsparsity on SX. Input sparse column, Output dense row
jacsparsity on SX. Input sparse column, Output sparse row
jacsparsity on SX. Input dense column, Output dense matrix
jacsparsity on SX. Input dense column, Output sparse matrix
jacsparsity on SX. Input sparse column, Output dense matrix
jacsparsity on SX. Input sparse column, Output sparse matrix
jacsparsity on SX. Input dense row, Output dense column
jacsparsity on SX. Input dense row, Output sparse column
jacsparsity on SX. Input sparse row, Output dense column
jacsparsity on SX. Input sparse row, Output sparse column
jacsparsity on SX. Input dense row, Output dense row
jacsparsity on SX. Input dense row, Output sparse row
jacsparsity on SX. Input sparse row, Output dense row
jacsparsity on SX. Input sparse row, Output sparse row
jacsparsity on SX. Input dense row, Output dense matrix
jacsparsity on SX. Input dense row, Output sparse matrix
jacsparsity on SX. Input sparse row, Output dense matrix
jacsparsity on SX. Input sparse row, Output sparse matrix
jacsparsity on SX. Input dense matrix, Output dense column
jacsparsity on SX. Input dense matrix, Output sparse column
jacsparsity on SX. Input sparse matrix, Output dense column
jacsparsity on SX. Input sparse matrix, Output sparse column
jacsparsity on SX. Input dense matrix, Output dense row
jacsparsity on SX. Input dense matrix, Output sparse row
jacsparsity on SX. Input sparse matrix, Output dense row
jacsparsity on SX. Input sparse matrix, Output sparse row
jacsparsity on SX. Input dense matrix, Output dense matrix
jacsparsity on SX. Input dense matrix, Output sparse matrix
jacsparsity on SX. Input sparse matrix, Output dense matrix
jacsparsity on SX. Input sparse matrix, Output sparse matrix
 forward jacobian on MX (SCT). Input dense column, Output dense column
 reverse jacobian on MX (SCT). Input dense column, Output dense column
 forward jacobian on MX (SCT). Input dense column, Output sparse column
 reverse jacobian on MX (SCT). Input dense column, Output sparse column
 forward jacobian on MX (SCT). Input sparse column, Output dense column
 reverse jacobian on MX (SCT). Input sparse column, Output dense column
 forward jacobian on MX (SCT). Input sparse column, Output sparse column
 reverse jacobian on MX (SCT). Input sparse column, Output sparse column
 forward jacobian on MX (SCT). Input dense column, Output dense row
 reverse jacobian on MX (SCT). Input dense column, Output dense row
 forward jacobian on MX (SCT). Input dense column, Output sparse row
 reverse jacobian on MX (SCT). Input dense column, Output sparse row
 forward jacobian on MX (SCT). Input sparse column, Output dense row
 reverse jacobian on MX (SCT). Input sparse column, Output dense row
 forward jacobian on MX (SCT). Input sparse column, Output sparse row
 reverse jacobian on MX (SCT). Input sparse column, Output sparse row
 forward jacobian on MX (SCT). Input dense column, Output dense matrix
 reverse jacobian on MX (SCT). Input dense column, Output dense matrix
 forward jacobian on MX (SCT). Input dense column, Output sparse matrix
 reverse jacobian on MX (SCT). Input dense column, Output sparse matrix
 forward jacobian on MX (SCT). Input sparse column, Output dense matrix
 reverse jacobian on MX (SCT). Input sparse column, Output dense matrix
 forward jacobian on MX (SCT). Input sparse column, Output sparse matrix
 reverse jacobian on MX (SCT). Input sparse column, Output sparse matrix
 forward jacobian on MX (SCT). Input dense row, Output dense column
 reverse jacobian on MX (SCT). Input dense row, Output dense column
 forward jacobian on MX (SCT). Input dense row, Output sparse column
 reverse jacobian on MX (SCT). Input dense row, Output sparse column
 forward jacobian on MX (SCT). Input sparse row, Output dense column
 reverse jacobian on MX (SCT). Input sparse row, Output dense column
 forward jacobian on MX (SCT). Input sparse row, Output sparse column
 reverse jacobian on MX (SCT). Input sparse row, Output sparse column
 forward jacobian on MX (SCT). Input dense row, Output dense row
 reverse jacobian on MX (SCT). Input dense row, Output dense row
 forward jacobian on MX (SCT). Input dense row, Output sparse row
 reverse jacobian on MX (SCT). Input dense row, Output sparse row
 forward jacobian on MX (SCT). Input sparse row, Output dense row
 reverse jacobian on MX (SCT). Input sparse row, Output dense row
 forward jacobian on MX (SCT). Input sparse row, Output sparse row
 reverse jacobian on MX (SCT). Input sparse row, Output sparse row
 forward jacobian on MX (SCT). Input dense row, Output dense matrix
 reverse jacobian on MX (SCT). Input dense row, Output dense matrix
 forward jacobian on MX (SCT). Input dense row, Output sparse matrix
 reverse jacobian on MX (SCT). Input dense row, Output sparse matrix
 forward jacobian on MX (SCT). Input sparse row, Output dense matrix
 reverse jacobian on MX (SCT). Input sparse row, Output dense matrix
 forward jacobian on MX (SCT). Input sparse row, Output sparse matrix
 reverse jacobian on MX (SCT). Input sparse row, Output sparse matrix
 forward jacobian on MX (SCT). Input dense matrix, Output dense column
 reverse jacobian on MX (SCT). Input dense matrix, Output dense column
 forward jacobian on MX (SCT). Input dense matrix, Output sparse column
 reverse jacobian on MX (SCT). Input dense matrix, Output sparse column
 forward jacobian on MX (SCT). Input sparse matrix, Output dense column
 reverse jacobian on MX (SCT). Input sparse matrix, Output dense column
 forward jacobian on MX (SCT). Input sparse matrix, Output sparse column
 reverse jacobian on MX (SCT). Input sparse matrix, Output sparse column
 forward jacobian on MX (SCT). Input dense matrix, Output dense row
 reverse jacobian on MX (SCT). Input dense matrix, Output dense row
 forward jacobian on MX (SCT). Input dense matrix, Output sparse row
 reverse jacobian on MX (SCT). Input dense matrix, Output sparse row
 forward jacobian on MX (SCT). Input sparse matrix, Output dense row
 reverse jacobian on MX (SCT). Input sparse matrix, Output dense row
 forward jacobian on MX (SCT). Input sparse matrix, Output sparse row
 reverse jacobian on MX (SCT). Input sparse matrix, Output sparse row
 forward jacobian on MX (SCT). Input dense matrix, Output dense matrix
 reverse jacobian on MX (SCT). Input dense matrix, Output dense matrix
 forward jacobian on MX (SCT). Input dense matrix, Output sparse matrix
 reverse jacobian on MX (SCT). Input dense matrix, Output sparse matrix
 forward jacobian on MX (SCT). Input sparse matrix, Output dense matrix
 reverse jacobian on MX (SCT). Input sparse matrix, Output dense matrix
 forward jacobian on MX (SCT). Input sparse matrix, Output sparse matrix
 reverse jacobian on MX (SCT). Input sparse matrix, Output sparse matrix

test_Jacobian (__main__.ADtests) ... ok
test_JacobianMX (__main__.ADtests) ... ok
test_MX (__main__.ADtests) ... ERROR
test_MXevalMX (__main__.ADtests) ... ok
test_MXevalSX (__main__.ADtests) ... skipped 'known bug (run with --known_bugs to include it)'
test_MXevalSX_reduced (__main__.ADtests) ... ok
test_SXevalSX (__main__.ADtests) ... ok
test_adj (__main__.ADtests) ... ok
test_adjMX (__main__.ADtests) ... ok
test_bugglibc (__main__.ADtests) ... ok
test_bugshape (__main__.ADtests) ... ok
test_fwd (__main__.ADtests) ... ok
test_fwdMX (__main__.ADtests) ... ok
test_hessian (__main__.ADtests) ... ok
test_jacobianSX (__main__.ADtests) ... ok
test_jacsparsity (__main__.ADtests) ... ok
test_jacsparsityMX (__main__.ADtests) ... ok

======================================================================
ERROR: test_MX (__main__.ADtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "ad.py", line 877, in test_MX
    Hf=f.hessian(0,0)
  File "/home/casadibot/slaves/linuxbot/full/source/build/python/casadi/casadi.py", line 20372, in hessian
    return _casadi.FX_hessian(self, *args)
RuntimeError: The assertion "p.size()==ncol_" on line 3053 of file "/home/casadibot/slaves/linuxbot/full/source/symbolic/matrix/crs_sparsity_internal.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


----------------------------------------------------------------------
Ran 17 tests in 6.336s

FAILED (errors=1, skipped=1)

==============================
22. socpsolver.py
23. sx.py
24. mx_jacobian_sparsity.py
Ran 24 tests, 1 fails.
make: *** [unittests_py] Error 1

```
