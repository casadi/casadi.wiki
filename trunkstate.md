The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was [b8ae93217a178b001e71b3cf3b55748640eef75f](https://github.com/casadi/casadi/commit/b8ae93217a178b001e71b3cf3b55748640eef75f), changelist 380727a, 5a7d364, 22f5d76, 0a3e61a, 76576d6, 5c69148, 2d145a9, 3c28154, afbcb9e, 6a6ca9e, 9d9d363, 7c14be1, 192b22f, 8a3db9a, 6529e55, 685d0a3, def82b8, 7ced130, 9673365, 979d460, b8ae932. 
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
In python, matrix.py failed:
==============================
returncode:  1
IMatrix IMatrix index
IMatrix IMatrix index assignment
IMatrix combined with slice
IMatrix combined with slice assignment
IMatrix
IMatrix operations
blkdiag
List of list constructor
cross products
Determinant
diag sparse
horcat
index setting
Indexing out of bounds
Matrix inverse
sparsity pattern of inverse
Issue #298
iterator
non-monotonous indexing
numpy check
remove
Slice step negative
1-by-1 (dense) 1-by-1 (dense)
1-by-1 (dense) 1-by-1 (dense)
1-by-1 (dense) 1-by-1 (dense)
1-by-1 (dense) 1-by-1 (dense)
2-by-2 (2/4 nz) 2-by-1 (dense)
2-by-2 (2/4 nz) 2-by-1 (1/2 nz)
2-by-2 (2/4 nz) 2-by-2 (3/4 nz)
2-by-2 (2/4 nz) 2-by-2 (3/4 nz)
2-by-2 (dense) 2-by-1 (dense)
2-by-2 (dense) 2-by-1 (1/2 nz)
2-by-2 (dense) 2-by-2 (3/4 nz)
2-by-2 (dense) 2-by-2 (3/4 nz)
2-by-2 (3/4 nz) 2-by-1 (dense)
2-by-2 (3/4 nz) 2-by-1 (1/2 nz)
2-by-2 (3/4 nz) 2-by-2 (3/4 nz)
2-by-2 (3/4 nz) 2-by-2 (3/4 nz)
2-by-2 (3/4 nz) 2-by-1 (dense)
2-by-2 (3/4 nz) 2-by-1 (1/2 nz)
2-by-2 (3/4 nz) 2-by-2 (3/4 nz)
2-by-2 (3/4 nz) 2-by-2 (3/4 nz)
2-by-2 (dense) 2-by-1 (dense)
2-by-2 (dense) 2-by-1 (1/2 nz)
2-by-2 (dense) 2-by-2 (3/4 nz)
2-by-2 (dense) 2-by-2 (3/4 nz)
4-by-4 (6/16 nz) 4-by-1 (dense)
4-by-4 (6/16 nz) 4-by-1 (1/4 nz)
4-by-4 (6/16 nz) 4-by-4 (10/16 nz)
4-by-4 (6/16 nz) 4-by-4 (10/16 nz)
4-by-4 (5/16 nz) 4-by-1 (dense)
4-by-4 (5/16 nz) 4-by-1 (1/4 nz)
4-by-4 (5/16 nz) 4-by-4 (10/16 nz)
4-by-4 (5/16 nz) 4-by-4 (10/16 nz)
4-by-4 (5/16 nz) 4-by-1 (dense)
4-by-4 (5/16 nz) 4-by-1 (1/4 nz)
4-by-4 (5/16 nz) 4-by-4 (10/16 nz)
4-by-4 (5/16 nz) 4-by-4 (10/16 nz)
4-by-4 (6/16 nz) 4-by-1 (dense)
4-by-4 (6/16 nz) 4-by-1 (1/4 nz)
4-by-4 (6/16 nz) 4-by-4 (10/16 nz)
4-by-4 (6/16 nz) 4-by-4 (10/16 nz)
2-by-2 (3/4 nz) 2-by-1 (dense)
2-by-2 (3/4 nz) 2-by-1 (1/2 nz)
2-by-2 (3/4 nz) 2-by-2 (3/4 nz)
2-by-2 (3/4 nz) 2-by-2 (3/4 nz)
2-by-2 (dense) 2-by-1 (dense)
2-by-2 (dense) 2-by-1 (1/2 nz)
2-by-2 (dense) 2-by-2 (3/4 nz)
2-by-2 (dense) 2-by-2 (3/4 nz)
2-by-2 (3/4 nz) 2-by-1 (dense)
2-by-2 (3/4 nz) 2-by-1 (1/2 nz)
2-by-2 (3/4 nz) 2-by-2 (3/4 nz)
2-by-2 (3/4 nz) 2-by-2 (3/4 nz)
2-by-2 (dense) 2-by-1 (dense)
2-by-2 (dense) 2-by-1 (1/2 nz)
2-by-2 (dense) 2-by-2 (3/4 nz)
2-by-2 (dense) 2-by-2 (3/4 nz)
3-by-3 (3/9 nz) 3-by-1 (dense)
3-by-3 (3/9 nz) 3-by-1 (1/3 nz)
3-by-3 (3/9 nz) 3-by-3 (6/9 nz)
3-by-3 (3/9 nz) 3-by-3 (6/9 nz)
3-by-3 (dense) 3-by-1 (dense)
3-by-3 (dense) 3-by-1 (1/3 nz)
3-by-3 (dense) 3-by-3 (6/9 nz)
3-by-3 (dense) 3-by-3 (6/9 nz)
3-by-3 (6/9 nz) 3-by-1 (dense)
3-by-3 (6/9 nz) 3-by-1 (1/3 nz)
3-by-3 (6/9 nz) 3-by-3 (6/9 nz)
3-by-3 (6/9 nz) 3-by-3 (6/9 nz)
3-by-3 (6/9 nz) 3-by-1 (dense)
3-by-3 (6/9 nz) 3-by-1 (1/3 nz)
3-by-3 (6/9 nz) 3-by-3 (6/9 nz)
3-by-3 (6/9 nz) 3-by-3 (6/9 nz)
3-by-3 (7/9 nz) 3-by-1 (dense)
3-by-3 (7/9 nz) 3-by-1 (1/3 nz)
3-by-3 (7/9 nz) 3-by-3 (6/9 nz)
3-by-3 (7/9 nz) 3-by-3 (6/9 nz)
6-by-6 (12/36 nz) 6-by-1 (dense)
6-by-6 (12/36 nz) 6-by-1 (1/6 nz)
6-by-6 (12/36 nz) 6-by-6 (21/36 nz)
6-by-6 (12/36 nz) 6-by-6 (21/36 nz)
6-by-6 (9/36 nz) 6-by-1 (dense)
6-by-6 (9/36 nz) 6-by-1 (1/6 nz)
6-by-6 (9/36 nz) 6-by-6 (21/36 nz)
6-by-6 (9/36 nz) 6-by-6 (21/36 nz)
6-by-6 (9/36 nz) 6-by-1 (dense)
6-by-6 (9/36 nz) 6-by-1 (1/6 nz)
6-by-6 (9/36 nz) 6-by-6 (21/36 nz)
6-by-6 (9/36 nz) 6-by-6 (21/36 nz)
6-by-6 (12/36 nz) 6-by-1 (dense)
6-by-6 (12/36 nz) 6-by-1 (1/6 nz)
6-by-6 (12/36 nz) 6-by-6 (21/36 nz)
6-by-6 (12/36 nz) 6-by-6 (21/36 nz)
3-by-3 (4/9 nz) 3-by-1 (dense)
3-by-3 (4/9 nz) 3-by-1 (1/3 nz)
3-by-3 (4/9 nz) 3-by-3 (6/9 nz)
3-by-3 (4/9 nz) 3-by-3 (6/9 nz)
3-by-3 (5/9 nz) 3-by-1 (dense)
3-by-3 (5/9 nz) 3-by-1 (1/3 nz)
3-by-3 (5/9 nz) 3-by-3 (6/9 nz)
3-by-3 (5/9 nz) 3-by-3 (6/9 nz)
3-by-3 (4/9 nz) 3-by-1 (dense)
3-by-3 (4/9 nz) 3-by-1 (1/3 nz)
3-by-3 (4/9 nz) 3-by-3 (6/9 nz)
3-by-3 (4/9 nz) 3-by-3 (6/9 nz)
3-by-3 (5/9 nz) 3-by-1 (dense)
3-by-3 (5/9 nz) 3-by-1 (1/3 nz)
3-by-3 (5/9 nz) 3-by-3 (6/9 nz)
3-by-3 (5/9 nz) 3-by-3 (6/9 nz)
4-by-4 (4/16 nz) 4-by-1 (dense)
4-by-4 (4/16 nz) 4-by-1 (1/4 nz)
4-by-4 (4/16 nz) 4-by-4 (10/16 nz)
4-by-4 (4/16 nz) 4-by-4 (10/16 nz)
4-by-4 (dense) 4-by-1 (dense)
4-by-4 (dense) 4-by-1 (1/4 nz)
4-by-4 (dense) 4-by-4 (10/16 nz)
4-by-4 (dense) 4-by-4 (10/16 nz)
4-by-4 (10/16 nz) 4-by-1 (dense)
4-by-4 (10/16 nz) 4-by-1 (1/4 nz)
4-by-4 (10/16 nz) 4-by-4 (10/16 nz)
4-by-4 (10/16 nz) 4-by-4 (10/16 nz)
4-by-4 (10/16 nz) 4-by-1 (dense)
4-by-4 (10/16 nz) 4-by-1 (1/4 nz)
4-by-4 (10/16 nz) 4-by-4 (10/16 nz)
4-by-4 (10/16 nz) 4-by-4 (10/16 nz)
4-by-4 (10/16 nz) 4-by-1 (dense)
4-by-4 (10/16 nz) 4-by-1 (1/4 nz)
4-by-4 (10/16 nz) 4-by-4 (10/16 nz)
4-by-4 (10/16 nz) 4-by-4 (10/16 nz)
8-by-8 (20/64 nz) 8-by-1 (dense)
8-by-8 (20/64 nz) 8-by-1 (1/8 nz)
8-by-8 (20/64 nz) 8-by-8 (36/64 nz)
8-by-8 (20/64 nz) 8-by-8 (36/64 nz)
8-by-8 (14/64 nz) 8-by-1 (dense)
8-by-8 (14/64 nz) 8-by-1 (1/8 nz)
8-by-8 (14/64 nz) 8-by-8 (36/64 nz)
8-by-8 (14/64 nz) 8-by-8 (36/64 nz)
8-by-8 (14/64 nz) 8-by-1 (dense)
8-by-8 (14/64 nz) 8-by-1 (1/8 nz)
8-by-8 (14/64 nz) 8-by-8 (36/64 nz)
8-by-8 (14/64 nz) 8-by-8 (36/64 nz)
8-by-8 (20/64 nz) 8-by-1 (dense)
8-by-8 (20/64 nz) 8-by-1 (1/8 nz)
8-by-8 (20/64 nz) 8-by-8 (36/64 nz)
8-by-8 (20/64 nz) 8-by-8 (36/64 nz)
4-by-4 (5/16 nz) 4-by-1 (dense)
4-by-4 (5/16 nz) 4-by-1 (1/4 nz)
4-by-4 (5/16 nz) 4-by-4 (10/16 nz)
4-by-4 (5/16 nz) 4-by-4 (10/16 nz)
4-by-4 (6/16 nz) 4-by-1 (dense)
4-by-4 (6/16 nz) 4-by-1 (1/4 nz)
4-by-4 (6/16 nz) 4-by-4 (10/16 nz)
4-by-4 (6/16 nz) 4-by-4 (10/16 nz)
4-by-4 (5/16 nz) 4-by-1 (dense)
4-by-4 (5/16 nz) 4-by-1 (1/4 nz)
4-by-4 (5/16 nz) 4-by-4 (10/16 nz)
4-by-4 (5/16 nz) 4-by-4 (10/16 nz)
4-by-4 (6/16 nz) 4-by-1 (dense)
4-by-4 (6/16 nz) 4-by-1 (1/4 nz)
4-by-4 (6/16 nz) 4-by-4 (10/16 nz)
4-by-4 (6/16 nz) 4-by-4 (10/16 nz)
sparsesym
sparsity
sprank
sum
trans
10
tuple unpacking
vecNZcat
vecccat
vertcat

test_IMatrix_IMatrix_index (__main__.Matrixtests) ... ok
test_IMatrix_IMatrix_index_assignment (__main__.Matrixtests) ... ok
test_IMatrix_index_slice (__main__.Matrixtests) ... ok
test_IMatrix_index_slice_assignment (__main__.Matrixtests) ... ok
test_IMatrix_indexing (__main__.Matrixtests) ... ok
test_Imatrix_operations (__main__.Matrixtests) ... ok
test_all_any (__main__.Matrixtests) ... ok
test_append_empty (__main__.Matrixtests) ... ok
test_blkdiag (__main__.Matrixtests) ... ok
test_blocksplit (__main__.Matrixtests) ... ok
test_comparisons (__main__.Matrixtests) ... ok
test_constructorlol (__main__.Matrixtests) ... ok
test_cross (__main__.Matrixtests) ... ok
test_det (__main__.Matrixtests) ... ok
test_diag_sparse (__main__.Matrixtests) ... ok
test_horzcat (__main__.Matrixtests) ... ok
test_horzsplit (__main__.Matrixtests) ... ok
test_index_setting (__main__.Matrixtests) ... ok
test_indexingOutOfBounds (__main__.Matrixtests) ... ok
test_inv (__main__.Matrixtests) ... ok
test_inv_sparsity (__main__.Matrixtests) ... ok
test_isRegular (__main__.Matrixtests) ... ok
test_issue298 (__main__.Matrixtests) ... ok
test_iter (__main__.Matrixtests) ... ok
test_kron (__main__.Matrixtests) ... ok
test_listslice (__main__.Matrixtests) ... ok
test_mul (__main__.Matrixtests) ... ok
test_nonmonotonous_indexing (__main__.Matrixtests) ... ok
test_not_null (__main__.Matrixtests) ... ERROR
test_numpy (__main__.Matrixtests) ... ok
test_nz (__main__.Matrixtests) ... ok
test_remove (__main__.Matrixtests) ... ok
test_repmat (__main__.Matrixtests) ... ok
test_sizes (__main__.Matrixtests) ... ok
test_slicestepnegative (__main__.Matrixtests) ... ok
test_solve (__main__.Matrixtests) ... ok
test_sparsesym (__main__.Matrixtests) ... ok
test_sparsity_indexing (__main__.Matrixtests) ... ok
test_sprank (__main__.Matrixtests) ... ok
test_sum (__main__.Matrixtests) ... ok
test_trans (__main__.Matrixtests) ... ok
test_tril (__main__.Matrixtests) ... ok
test_tril2symm (__main__.Matrixtests) ... ok
test_triu (__main__.Matrixtests) ... ok
test_truth (__main__.Matrixtests) ... ok
test_tuple_unpacking (__main__.Matrixtests) ... ok
test_vecNZcat (__main__.Matrixtests) ... ok
test_vec_kron (__main__.Matrixtests) ... ok
test_veccat (__main__.Matrixtests) ... ok
test_vertcat (__main__.Matrixtests) ... ok
test_vertcat_empty (__main__.Matrixtests) ... ok
test_vertsplit (__main__.Matrixtests) ... ok

======================================================================
ERROR: test_not_null (__main__.Matrixtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "matrix.py", line 854, in test_not_null
    MX(sp,x)
  File "/home/casadibot/slaves/linuxbot/full/source/python_install/casadi/casadi.py", line 13597, in __init__
    this = _casadi.new_MX(*args)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/linuxbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


----------------------------------------------------------------------
Ran 52 tests in 1.262s

FAILED (errors=1)

==============================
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
Ran 25 tests, 1 fails.
make: *** [unittests_py] Error 1

```
