The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was []. 
Here's the log file for step 'trunktesterbot': 
```
python internal/test_py.py python -skipfiles="alltests.py helpers.py complexity.py speed.py symbolic.py" -memcheck
Running test in python
01. tools.py
02. misc.py
03. qpsolver.py
04. typemaps.py
05. sparsity.py
06. integration.py
07. simulator.py
08. typemaps_futurediv.py
09. matrix.py
10. ocp.py
11. mx.py
12. nlp.py
13. vectortools.py
14. fx.py
15. ad.py
In python, ad.py failed:
==============================
returncode:  1
forward Jacobian on SX. Input dense column, Output dense column
reverse Jacobian on SX. Input dense column, Output dense column
forward Jacobian on SX. Input dense column, Output sparse column
reverse Jacobian on SX. Input dense column, Output sparse column
forward Jacobian on SX. Input sparse column, Output dense column
reverse Jacobian on SX. Input sparse column, Output dense column
forward Jacobian on SX. Input sparse column, Output sparse column
reverse Jacobian on SX. Input sparse column, Output sparse column
forward Jacobian on SX. Input dense column, Output dense row
reverse Jacobian on SX. Input dense column, Output dense row
forward Jacobian on SX. Input dense column, Output sparse row
reverse Jacobian on SX. Input dense column, Output sparse row
forward Jacobian on SX. Input sparse column, Output dense row
reverse Jacobian on SX. Input sparse column, Output dense row
forward Jacobian on SX. Input sparse column, Output sparse row
reverse Jacobian on SX. Input sparse column, Output sparse row
forward Jacobian on SX. Input dense column, Output dense matrix
reverse Jacobian on SX. Input dense column, Output dense matrix
forward Jacobian on SX. Input dense column, Output sparse matrix
reverse Jacobian on SX. Input dense column, Output sparse matrix
forward Jacobian on SX. Input sparse column, Output dense matrix
reverse Jacobian on SX. Input sparse column, Output dense matrix
forward Jacobian on SX. Input sparse column, Output sparse matrix
reverse Jacobian on SX. Input sparse column, Output sparse matrix
forward Jacobian on SX. Input dense row, Output dense column
reverse Jacobian on SX. Input dense row, Output dense column
forward Jacobian on SX. Input dense row, Output sparse column
reverse Jacobian on SX. Input dense row, Output sparse column
forward Jacobian on SX. Input sparse row, Output dense column
reverse Jacobian on SX. Input sparse row, Output dense column
forward Jacobian on SX. Input sparse row, Output sparse column
reverse Jacobian on SX. Input sparse row, Output sparse column
forward Jacobian on SX. Input dense row, Output dense row
reverse Jacobian on SX. Input dense row, Output dense row
forward Jacobian on SX. Input dense row, Output sparse row
reverse Jacobian on SX. Input dense row, Output sparse row
forward Jacobian on SX. Input sparse row, Output dense row
reverse Jacobian on SX. Input sparse row, Output dense row
forward Jacobian on SX. Input sparse row, Output sparse row
reverse Jacobian on SX. Input sparse row, Output sparse row
forward Jacobian on SX. Input dense row, Output dense matrix
reverse Jacobian on SX. Input dense row, Output dense matrix
forward Jacobian on SX. Input dense row, Output sparse matrix
reverse Jacobian on SX. Input dense row, Output sparse matrix
forward Jacobian on SX. Input sparse row, Output dense matrix
reverse Jacobian on SX. Input sparse row, Output dense matrix
forward Jacobian on SX. Input sparse row, Output sparse matrix
reverse Jacobian on SX. Input sparse row, Output sparse matrix
forward Jacobian on SX. Input dense matrix, Output dense column
reverse Jacobian on SX. Input dense matrix, Output dense column
forward Jacobian on SX. Input dense matrix, Output sparse column
reverse Jacobian on SX. Input dense matrix, Output sparse column
forward Jacobian on SX. Input sparse matrix, Output dense column
reverse Jacobian on SX. Input sparse matrix, Output dense column
forward Jacobian on SX. Input sparse matrix, Output sparse column
reverse Jacobian on SX. Input sparse matrix, Output sparse column
forward Jacobian on SX. Input dense matrix, Output dense row
reverse Jacobian on SX. Input dense matrix, Output dense row
forward Jacobian on SX. Input dense matrix, Output sparse row
reverse Jacobian on SX. Input dense matrix, Output sparse row
forward Jacobian on SX. Input sparse matrix, Output dense row
reverse Jacobian on SX. Input sparse matrix, Output dense row
forward Jacobian on SX. Input sparse matrix, Output sparse row
reverse Jacobian on SX. Input sparse matrix, Output sparse row
forward Jacobian on SX. Input dense matrix, Output dense matrix
reverse Jacobian on SX. Input dense matrix, Output dense matrix
forward Jacobian on SX. Input dense matrix, Output sparse matrix
reverse Jacobian on SX. Input dense matrix, Output sparse matrix
forward Jacobian on SX. Input sparse matrix, Output dense matrix
reverse Jacobian on SX. Input sparse matrix, Output dense matrix
forward Jacobian on SX. Input sparse matrix, Output sparse matrix
reverse Jacobian on SX. Input sparse matrix, Output sparse matrix
adj AD on MX. Input dense column, Output dense column
adj AD on MX. Input dense column, Output dense column
adj AD on MX. Input dense column, Output sparse column
adj AD on MX. Input dense column, Output sparse column
adj AD on MX. Input sparse column, Output dense column
adj AD on MX. Input sparse column, Output dense column
adj AD on MX. Input sparse column, Output sparse column
adj AD on MX. Input sparse column, Output sparse column
adj AD on MX. Input dense column, Output dense row
adj AD on MX. Input dense column, Output dense row
adj AD on MX. Input dense column, Output sparse row
adj AD on MX. Input dense column, Output sparse row
adj AD on MX. Input sparse column, Output dense row
adj AD on MX. Input sparse column, Output dense row
adj AD on MX. Input sparse column, Output sparse row
adj AD on MX. Input sparse column, Output sparse row
adj AD on MX. Input dense column, Output dense matrix
adj AD on MX. Input dense column, Output dense matrix
adj AD on MX. Input dense column, Output sparse matrix
adj AD on MX. Input dense column, Output sparse matrix
adj AD on MX. Input sparse column, Output dense matrix
adj AD on MX. Input sparse column, Output dense matrix
adj AD on MX. Input sparse column, Output sparse matrix
adj AD on MX. Input sparse column, Output sparse matrix
adj AD on MX. Input dense row, Output dense column
adj AD on MX. Input dense row, Output dense column
adj AD on MX. Input dense row, Output sparse column
adj AD on MX. Input dense row, Output sparse column
adj AD on MX. Input sparse row, Output dense column
adj AD on MX. Input sparse row, Output dense column
adj AD on MX. Input sparse row, Output sparse column
adj AD on MX. Input sparse row, Output sparse column
adj AD on MX. Input dense row, Output dense row
adj AD on MX. Input dense row, Output dense row
adj AD on MX. Input dense row, Output sparse row
adj AD on MX. Input dense row, Output sparse row
adj AD on MX. Input sparse row, Output dense row
adj AD on MX. Input sparse row, Output dense row
adj AD on MX. Input sparse row, Output sparse row
adj AD on MX. Input sparse row, Output sparse row
adj AD on MX. Input dense row, Output dense matrix
adj AD on MX. Input dense row, Output dense matrix
adj AD on MX. Input dense row, Output sparse matrix
adj AD on MX. Input dense row, Output sparse matrix
adj AD on MX. Input sparse row, Output dense matrix
adj AD on MX. Input sparse row, Output dense matrix
adj AD on MX. Input sparse row, Output sparse matrix
adj AD on MX. Input sparse row, Output sparse matrix
adj AD on MX. Input dense matrix, Output dense column
adj AD on MX. Input dense matrix, Output dense column
adj AD on MX. Input dense matrix, Output sparse column
adj AD on MX. Input dense matrix, Output sparse column
adj AD on MX. Input sparse matrix, Output dense column
adj AD on MX. Input sparse matrix, Output dense column
adj AD on MX. Input sparse matrix, Output sparse column
adj AD on MX. Input sparse matrix, Output sparse column
adj AD on MX. Input dense matrix, Output dense row
adj AD on MX. Input dense matrix, Output dense row
adj AD on MX. Input dense matrix, Output sparse row
adj AD on MX. Input dense matrix, Output sparse row
adj AD on MX. Input sparse matrix, Output dense row
adj AD on MX. Input sparse matrix, Output dense row
adj AD on MX. Input sparse matrix, Output sparse row
adj AD on MX. Input sparse matrix, Output sparse row
adj AD on MX. Input dense matrix, Output dense matrix
adj AD on MX. Input dense matrix, Output dense matrix
adj AD on MX. Input dense matrix, Output sparse matrix
adj AD on MX. Input dense matrix, Output sparse matrix
adj AD on MX. Input sparse matrix, Output dense matrix
adj AD on MX. Input sparse matrix, Output dense matrix
adj AD on MX. Input sparse matrix, Output sparse matrix
adj AD on MX. Input sparse matrix, Output sparse matrix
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
forward jacobian on SX (SCT). Input dense column, Output dense column
reverse jacobian on SX (SCT). Input dense column, Output dense column
forward jacobian on SX (SCT). Input dense column, Output sparse column
reverse jacobian on SX (SCT). Input dense column, Output sparse column
forward jacobian on SX (SCT). Input sparse column, Output dense column
reverse jacobian on SX (SCT). Input sparse column, Output dense column
forward jacobian on SX (SCT). Input sparse column, Output sparse column
reverse jacobian on SX (SCT). Input sparse column, Output sparse column
forward jacobian on SX (SCT). Input dense column, Output dense row
reverse jacobian on SX (SCT). Input dense column, Output dense row
forward jacobian on SX (SCT). Input dense column, Output sparse row
reverse jacobian on SX (SCT). Input dense column, Output sparse row
forward jacobian on SX (SCT). Input sparse column, Output dense row
reverse jacobian on SX (SCT). Input sparse column, Output dense row
forward jacobian on SX (SCT). Input sparse column, Output sparse row
reverse jacobian on SX (SCT). Input sparse column, Output sparse row
forward jacobian on SX (SCT). Input dense column, Output dense matrix
reverse jacobian on SX (SCT). Input dense column, Output dense matrix
forward jacobian on SX (SCT). Input dense column, Output sparse matrix
reverse jacobian on SX (SCT). Input dense column, Output sparse matrix
forward jacobian on SX (SCT). Input sparse column, Output dense matrix
reverse jacobian on SX (SCT). Input sparse column, Output dense matrix
forward jacobian on SX (SCT). Input sparse column, Output sparse matrix
reverse jacobian on SX (SCT). Input sparse column, Output sparse matrix
forward jacobian on SX (SCT). Input dense row, Output dense column
reverse jacobian on SX (SCT). Input dense row, Output dense column
forward jacobian on SX (SCT). Input dense row, Output sparse column
reverse jacobian on SX (SCT). Input dense row, Output sparse column
forward jacobian on SX (SCT). Input sparse row, Output dense column
reverse jacobian on SX (SCT). Input sparse row, Output dense column
forward jacobian on SX (SCT). Input sparse row, Output sparse column
reverse jacobian on SX (SCT). Input sparse row, Output sparse column
forward jacobian on SX (SCT). Input dense row, Output dense row
reverse jacobian on SX (SCT). Input dense row, Output dense row
forward jacobian on SX (SCT). Input dense row, Output sparse row
reverse jacobian on SX (SCT). Input dense row, Output sparse row
forward jacobian on SX (SCT). Input sparse row, Output dense row
reverse jacobian on SX (SCT). Input sparse row, Output dense row
forward jacobian on SX (SCT). Input sparse row, Output sparse row
reverse jacobian on SX (SCT). Input sparse row, Output sparse row
forward jacobian on SX (SCT). Input dense row, Output dense matrix
reverse jacobian on SX (SCT). Input dense row, Output dense matrix
forward jacobian on SX (SCT). Input dense row, Output sparse matrix
reverse jacobian on SX (SCT). Input dense row, Output sparse matrix
forward jacobian on SX (SCT). Input sparse row, Output dense matrix
reverse jacobian on SX (SCT). Input sparse row, Output dense matrix
forward jacobian on SX (SCT). Input sparse row, Output sparse matrix
reverse jacobian on SX (SCT). Input sparse row, Output sparse matrix
forward jacobian on SX (SCT). Input dense matrix, Output dense column
reverse jacobian on SX (SCT). Input dense matrix, Output dense column
forward jacobian on SX (SCT). Input dense matrix, Output sparse column
reverse jacobian on SX (SCT). Input dense matrix, Output sparse column
forward jacobian on SX (SCT). Input sparse matrix, Output dense column
reverse jacobian on SX (SCT). Input sparse matrix, Output dense column
forward jacobian on SX (SCT). Input sparse matrix, Output sparse column
reverse jacobian on SX (SCT). Input sparse matrix, Output sparse column
forward jacobian on SX (SCT). Input dense matrix, Output dense row
reverse jacobian on SX (SCT). Input dense matrix, Output dense row
forward jacobian on SX (SCT). Input dense matrix, Output sparse row
reverse jacobian on SX (SCT). Input dense matrix, Output sparse row
forward jacobian on SX (SCT). Input sparse matrix, Output dense row
reverse jacobian on SX (SCT). Input sparse matrix, Output dense row
forward jacobian on SX (SCT). Input sparse matrix, Output sparse row
reverse jacobian on SX (SCT). Input sparse matrix, Output sparse row
forward jacobian on SX (SCT). Input dense matrix, Output dense matrix
reverse jacobian on SX (SCT). Input dense matrix, Output dense matrix
forward jacobian on SX (SCT). Input dense matrix, Output sparse matrix
reverse jacobian on SX (SCT). Input dense matrix, Output sparse matrix
forward jacobian on SX (SCT). Input sparse matrix, Output dense matrix
reverse jacobian on SX (SCT). Input sparse matrix, Output dense matrix
forward jacobian on SX (SCT). Input sparse matrix, Output sparse matrix
reverse jacobian on SX (SCT). Input sparse matrix, Output sparse matrix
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

........E.......
======================================================================
ERROR: test_hessian (__main__.ADtests)
----------------------------------------------------------------------
Traceback (most recent call last):
File "ad.py", line 400, in test_hessian
JT,_ = J.call([m])
ValueError: need more than 1 value to unpack

----------------------------------------------------------------------
Ran 16 tests in 3.582s

FAILED (errors=1)

==============================
16. sx.py
17. mx_jacobian_sparsity.py
Ran 17 tests, 1 fails.
make: *** [unittests_py] Error 1

