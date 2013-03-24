The [develop branch](/casadi/casadi/tree/develop) was found BROKEN by [[trunktesterbot]]. The last checked revision was 659ae9b79bde505348d3a8b0b2cdf11e42ec8598, changelist . 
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
In python, sdp.py failed:
==============================
returncode:  1
Example1
[[10,  4 ]
 [4,  00 ]
 [00,  00 ]
 [00,  -8 ]
 [00,  -8 ]
 [-8,  -2 ]]
Iter   PP Objective      DD Objective    PInfeas   DInfeas     Nu     StepLength   Pnrm
---------------------------------------------------------------------------------------
0     1.00000000e+10   -2.23628558e+10   5.4e+01   2.2e+02   2.2e+10  0.00  0.00   0.00 
1     1.34177135e+11   -1.85452032e+03   1.3e-02   0.0e+00   3.5e+09  1.00  0.19   5.61 
2     2.08719988e+10   -1.45721200e+03   4.9e-03   0.0e+00   9.5e+02  1.00  1.00   0.53 
3     5.73560724e+03   -2.02884994e+02   2.5e-09   0.0e+00   4.8e+00  1.00  1.00  98.77 
4     7.09365656e+01    3.59562712e+01   1.9e-10   0.0e+00   2.7e+00  1.00  1.00  23.86 
5     5.78012580e+01    4.18065677e+01   1.7e-13   0.0e+00   6.9e-02  1.00  1.00  21.01 
6     4.23137267e+01    4.18981185e+01   3.8e-15   0.0e+00   7.6e-04  1.00  1.00  24.87 
7     4.19045589e+01    4.18999833e+01   4.2e-17   0.0e+00   1.1e-05  1.00  1.00  62.20 
8     4.19000653e+01    4.18999967e+01   6.0e-19   0.0e+00   1.6e-07  1.00  1.00  30.19 
9     4.19000010e+01    4.18999997e+01   8.9e-21   0.0e+00   1.1e-07  1.00  0.03  28.80 
10    4.19000006e+01    4.18999999e+01   5.8e-21   0.0e+00   2.3e-08  1.00  0.16   7.05 
11    4.19000001e+01    4.19000000e+01   1.2e-21   0.0e+00   4.7e-09  1.00  0.11   8.50 
Termination reason: DSDP_CONVERGED
Solution type: DSDP_PDFEASIBLE
Example2
Iter   PP Objective      DD Objective    PInfeas   DInfeas     Nu     StepLength   Pnrm
---------------------------------------------------------------------------------------
0     1.00000000e+10   -8.98198532e+11   2.4e+01   9.0e+03   9.0e+11  0.00  0.00   0.00 
1     1.00000000e+10   -2.32989168e+21   2.4e+01   2.3e+13   2.3e+21  0.88  1.00  12.46 
2     2.32989168e+22   -2.32879709e+21   2.4e+08   2.3e+13   2.3e+19  1.00  1.00  32.92 
3     2.30447534e+20   -5.76222382e+19   2.4e+08   5.8e+11   6.2e+18  1.00  1.00  49.80 
4     6.24246782e+19   -1.42575965e+18   2.4e+08   1.4e+10   1.5e+17  1.00  1.00  49.80 
5     1.54459865e+18   -3.49810570e+16   2.4e+08   3.5e+08   3.8e+15  1.00  1.00  49.30 
6     3.83363485e+16   -1.12984195e+15   2.2e+08   1.1e+07   1.7e+14  1.00  1.00  21.20 
7     3.83363485e+16   -5.82615875e+14   2.2e+08   5.8e+06   1.9e+14  0.74  1.00   0.73 
8     2.64859002e+15   -1.76447691e+08   8.1e+07   0.0e+00   3.6e+13  1.00  0.17   8.68 
9     6.10010750e+14   -1.76290060e+08   2.6e+07   0.0e+00   1.6e+10  1.00  1.00   0.00 
10    2.65262440e+11   -1.75907706e+08   1.1e+04   0.0e+00   2.5e+08  1.00  1.00   0.09 
11    4.09697992e+09   -1.33899660e+08   1.6e+02   0.0e+00   2.1e+07  1.00  1.00   0.40 
12    2.36579893e+08   -1.98611053e+07   3.5e+00   0.0e+00   3.3e+06  1.00  1.00   2.82 
13    3.33144454e+07   -4.35091389e+05   7.6e-02   0.0e+00   7.0e+04  1.00  1.00  29.94 
14    6.98602968e+05   -1.00166869e+04   3.4e-05   0.0e+00   1.4e+03  1.00  1.00  23.19 
15    1.38863605e+04   -3.02844176e+02   1.3e-08   0.0e+00   4.1e+01  1.00  1.00  17.93 
16    4.07779809e+02   -4.39508454e+01   1.2e-11   0.0e+00   1.6e+00  1.00  1.00  33.60 
17   -1.17788441e+01   -3.27131843e+01   5.2e-14   0.0e+00   7.8e-02  1.00  1.00  26.32 
18   -1.17788441e+01   -3.25404841e+01   5.2e-14   0.0e+00   1.2e-01  0.38  1.00   0.80 
19   -3.03179643e+01   -3.20740363e+01   3.9e-15   0.0e+00   2.5e-03  1.00  1.00  78.61 
20   -3.20278135e+01   -3.20652116e+01   7.8e-17   0.0e+00   1.8e-04  1.00  1.00  12.10 
21   -3.20601292e+01   -3.20631239e+01   5.7e-18   0.0e+00   2.5e-05  1.00  1.00  36.01 
22   -3.20623418e+01   -3.20627737e+01   7.8e-19   0.0e+00   3.5e-06  1.00  1.00  37.17 
23   -3.20626433e+01   -3.20627105e+01   1.1e-19   0.0e+00   1.5e-06  1.00  0.02  40.54 
24   -3.20626714e+01   -3.20626972e+01   4.8e-20   0.0e+00   4.6e-07  1.00  0.03  28.67 
25   -3.20626865e+01   -3.20626942e+01   1.4e-20   0.0e+00   1.3e-07  1.00  0.05  20.74 
26   -3.20626912e+01   -3.20626932e+01   3.9e-21   0.0e+00   3.6e-08  1.00  0.05  22.18 
27   -3.20626924e+01   -3.20626930e+01   1.1e-21   0.0e+00   9.3e-09  1.00  0.07  17.95 
28   -3.20626928e+01   -3.20626929e+01   2.9e-22   0.0e+00   2.3e-09  1.00  0.07  16.91 
Termination reason: DSDP_CONVERGED
Solution type: DSDP_PDFEASIBLE
Example2_permuted
Iter   PP Objective      DD Objective    PInfeas   DInfeas     Nu     StepLength   Pnrm
---------------------------------------------------------------------------------------
0     1.00000000e+10   -8.98198532e+11   2.4e+01   9.0e+03   9.0e+11  0.00  0.00   0.00 
1     1.00000000e+10   -2.32989168e+21   2.4e+01   2.3e+13   2.3e+21  0.88  1.00  12.46 
2     2.32989168e+22   -2.32879709e+21   2.4e+08   2.3e+13   2.3e+19  1.00  1.00  32.92 
3     2.30447534e+20   -5.76222382e+19   2.4e+08   5.8e+11   6.2e+18  1.00  1.00  49.80 
4     6.24246782e+19   -1.42575965e+18   2.4e+08   1.4e+10   1.5e+17  1.00  1.00  49.80 
5     1.54459865e+18   -3.49810570e+16   2.4e+08   3.5e+08   3.8e+15  1.00  1.00  49.30 
6     3.83363485e+16   -1.12984195e+15   2.2e+08   1.1e+07   1.7e+14  1.00  1.00  21.20 
7     3.83363485e+16   -5.82615876e+14   2.2e+08   5.8e+06   1.9e+14  0.74  1.00   0.73 
8     2.64859002e+15   -1.76447691e+08   8.1e+07   0.0e+00   3.6e+13  1.00  0.17   8.68 
9     6.10010751e+14   -1.76290060e+08   2.6e+07   0.0e+00   1.6e+10  1.00  1.00   0.00 
10    2.65262439e+11   -1.75907706e+08   1.1e+04   0.0e+00   2.5e+08  1.00  1.00   0.09 
11    4.09697989e+09   -1.33899659e+08   1.6e+02   0.0e+00   2.1e+07  1.00  1.00   0.40 
12    2.36579891e+08   -1.98611049e+07   3.5e+00   0.0e+00   3.3e+06  1.00  1.00   2.82 
13    3.33144448e+07   -4.35091380e+05   7.6e-02   0.0e+00   7.0e+04  1.00  1.00  29.94 
14    6.98602948e+05   -1.00166867e+04   3.4e-05   0.0e+00   1.4e+03  1.00  1.00  23.19 
15    1.38863602e+04   -3.02844177e+02   1.3e-08   0.0e+00   4.1e+01  1.00  1.00  17.93 
16    4.07779810e+02   -4.39508454e+01   1.2e-11   0.0e+00   1.6e+00  1.00  1.00  33.60 
17   -1.17788441e+01   -3.27131844e+01   5.2e-14   0.0e+00   7.8e-02  1.00  1.00  26.32 
18   -1.17788441e+01   -3.25404842e+01   5.2e-14   0.0e+00   1.2e-01  0.38  1.00   0.80 
19   -3.03179651e+01   -3.20740363e+01   3.9e-15   0.0e+00   2.5e-03  1.00  1.00  78.61 
20   -3.20278135e+01   -3.20652115e+01   7.8e-17   0.0e+00   1.8e-04  1.00  1.00  12.10 
21   -3.20601292e+01   -3.20631240e+01   5.7e-18   0.0e+00   2.5e-05  1.00  1.00  36.01 
22   -3.20623418e+01   -3.20627737e+01   7.8e-19   0.0e+00   3.5e-06  1.00  1.00  37.17 
23   -3.20626433e+01   -3.20627105e+01   1.1e-19   0.0e+00   1.5e-06  1.00  0.02  40.54 
24   -3.20626714e+01   -3.20626972e+01   4.8e-20   0.0e+00   4.6e-07  1.00  0.03  28.67 
25   -3.20626865e+01   -3.20626942e+01   1.4e-20   0.0e+00   1.3e-07  1.00  0.05  20.74 
26   -3.20626912e+01   -3.20626932e+01   3.9e-21   0.0e+00   3.6e-08  1.00  0.05  22.18 
27   -3.20626924e+01   -3.20626930e+01   1.1e-21   0.0e+00   9.3e-09  1.00  0.07  17.95 
28   -3.20626928e+01   -3.20626929e+01   2.9e-22   0.0e+00   2.3e-09  1.00  0.07  16.92 
Termination reason: DSDP_CONVERGED
Solution type: DSDP_PDFEASIBLE
linear equality
Iter   PP Objective      DD Objective    PInfeas   DInfeas     Nu     StepLength   Pnrm
---------------------------------------------------------------------------------------
0     1.00000000e+10   -2.95933282e+09   3.1e+00   3.0e+01   3.0e+09  0.00  0.00   0.00 
1     5.91866563e+09   -7.26650747e+07   1.5e-05   7.3e-01   1.9e+07  1.00  1.00  33.50 
2     3.78871985e+07   -9.50827831e+05   2.7e-07   9.5e-03   2.3e+05  1.00  1.00  60.30 
3     4.62355348e+05   -3.85438381e+03   3.5e-09   3.9e-05   9.1e+02  1.00  1.00  310.40 
4     1.81527002e+03   -3.82621672e+01   1.4e-11   3.7e-07   9.6e+00  1.00  1.00  71.98 
5     1.75623155e+01   -1.98861539e+00   1.5e-13   3.8e-09   1.2e-01  1.00  1.00  80.06 
6    -1.37174822e+00   -1.61040085e+00   1.8e-15   4.5e-11   1.1e-03  1.00  1.00  63.74 
7    -1.60360966e+00   -1.60593082e+00   1.5e-09   4.8e-13   1.2e-05  1.00  1.00  93.79 
8    -1.60585762e+00   -1.60588291e+00   1.6e-11   5.5e-15   1.4e-07  1.00  1.00  64.71 
9    -1.60588207e+00   -1.60588247e+00   1.8e-13   1.2e-15   3.4e-08  1.00  0.17   8.01 
10   -1.60588229e+00   -1.60588237e+00   4.4e-14   1.9e-16   7.3e-09  1.00  0.14   9.08 
11   -1.60588234e+00   -1.60588235e+00   6.1e-15   9.3e-18   1.3e-09  1.00  0.26   6.33 
Termination reason: DSDP_CONVERGED
Solution type: DSDP_PDFEASIBLE
linear interpolation
Iter   PP Objective      DD Objective    PInfeas   DInfeas     Nu     StepLength   Pnrm
---------------------------------------------------------------------------------------
0     1.00000000e+10   -1.48193506e+10   5.5e+00   1.5e+02   1.5e+10  0.00  0.00   0.00 
1     5.92949350e+10   -4.43667471e+08   1.8e-03   4.4e+00   7.1e+07  1.00  1.00  81.16 
2     3.00403521e+08   -3.07823894e+07   1.5e-06   3.1e-01   2.2e+06  1.00  1.00  26.00 
3     1.54869881e+07   -3.62141119e+06   5.0e-08   3.6e-02   3.3e+05  1.00  1.00  16.54 
4     2.11956780e+06   -3.99812050e+05   2.9e-09   4.0e-03   3.9e+04  1.00  1.00  17.57 
5     2.35153286e+05   -4.77250168e+04   4.0e-10   4.8e-04   4.4e+03  1.00  1.00  16.66 
6     2.62898968e+04   -5.21893790e+03   4.4e-11   5.2e-05   5.2e+02  1.00  1.00  17.81 
7     3.13341091e+03   -5.85306085e+02   5.2e-12   5.8e-06   5.7e+01  1.00  1.00  16.54 
8     3.62918671e+02   -2.17958951e+01   5.7e-13   1.9e-07   5.3e+00  1.00  1.00  20.11 
9     3.61348836e+01   -2.96567707e+00   5.8e-14   0.0e+00   1.3e+00  1.00  0.08  12.72 
10    6.56700088e+00   -2.10102935e+00   1.8e-14   0.0e+00   7.8e-02  1.00  1.00   3.70 
11   -1.48319454e+00   -2.00101292e+00   1.5e-15   0.0e+00   1.5e-03  1.00  1.00  27.01 
12   -1.98994367e+00   -2.00001078e+00   3.0e-17   0.0e+00   1.5e-05  1.00  1.00  27.16 
13   -1.99989798e+00   -2.00000081e+00   3.0e-19   0.0e+00   1.5e-07  1.00  1.00  26.57 
14   -1.99989798e+00   -2.00000070e+00   3.0e-19   0.0e+00   6.5e-07  0.54  1.00   0.34 
15   -1.99999594e+00   -2.00000000e+00   1.3e-20   0.0e+00   1.6e-09  1.00  1.00  205.41 
16   -1.99999999e+00   -2.00000000e+00   3.3e-23   0.0e+00   3.7e-10  1.00  0.08  11.21 
Termination reason: DSDP_CONVERGED
Solution type: DSDP_PDFEASIBLE
linear interpolation1
Iter   PP Objective      DD Objective    PInfeas   DInfeas     Nu     StepLength   Pnrm
---------------------------------------------------------------------------------------
0     1.00000000e+10   -1.26194295e+10   4.6e+00   1.3e+02   1.3e+10  0.00  0.00   0.00 
1     1.00000000e+10   -1.80277564e+20   4.6e+00   1.8e+12   1.8e+20  0.78  1.00   4.62 
2     7.21110255e+20   -2.07381775e+19   5.0e+07   2.1e+11   6.2e+18  1.00  1.00   5.50 
3     2.48678403e+19   -2.08347272e+17   5.0e+07   2.1e+09   7.7e+16  1.00  1.00  54.50 
4     3.08915161e+17   -2.08575684e+15   5.0e+07   2.1e+07   7.8e+14  1.00  1.00  54.48 
5     3.11528946e+15   -2.51308724e+07   4.5e+07   0.0e+00   1.8e+14  1.00  0.39   4.73 
6     1.14672348e+15   -3.26841327e+07   3.6e+07   0.0e+00   2.4e+13  1.00  1.00   0.03 
7     1.66436728e+14   -3.27323746e+07   5.4e+06   0.0e+00   3.5e+11  1.00  1.00   0.00 
8     2.41565743e+12   -3.27229080e+07   7.9e+04   0.0e+00   5.0e+09  1.00  1.00   0.00 
9     3.50290014e+10   -3.18359037e+07   1.1e+03   0.0e+00   2.8e+07  1.00  1.00   0.31 
10    1.63371243e+08   -3.68863075e+06   5.0e+00   0.0e+00   8.3e+05  1.00  1.00   4.49 
11    3.28135857e+06   -5.66431296e+05   5.8e-03   0.0e+00   3.0e+04  1.00  1.00  27.77 
12    1.20087770e+05   -2.62960656e+04   8.3e-04   0.0e+00   4.7e+03  1.00  1.00  23.26 
13    1.87444961e+04   -3.55673025e+03   3.5e-07   0.0e+00   1.2e+02  1.00  1.00  54.87 
14    4.85663402e+02   -1.27189744e+02   3.6e-08   0.0e+00   2.7e+01  1.00  1.00  25.19 
15    1.08022883e+02   -3.20362273e+00   6.6e-12   0.0e+00   1.8e-01  1.00  1.00  155.06 
16    1.08022883e+02   -2.70175068e+00   6.6e-12   0.0e+00   2.9e-01  0.53  1.00   0.82 
17   -5.48675446e-01   -2.01380752e+00   6.0e-15   0.0e+00   5.8e-03  1.00  1.00  34.74 
18   -1.97098704e+00   -2.00013511e+00   1.2e-16   0.0e+00   7.7e-05  1.00  1.00  64.45 
19   -1.99961568e+00   -2.00001494e+00   1.5e-18   0.0e+00   2.1e-07  1.00  1.00  232.40 
20   -1.99999897e+00   -2.00000023e+00   4.1e-21   0.0e+00   1.7e-07  1.00  1.00  27.18 
21   -1.99999913e+00   -2.00000002e+00   3.5e-21   0.0e+00   3.1e-08  1.00  0.16   5.96 
22   -1.99999984e+00   -2.00000002e+00   6.3e-22   0.0e+00   5.2e-09  1.00  0.20   1.79 
23   -1.99999997e+00   -2.00000000e+00   1.0e-22   0.0e+00   1.2e-09  1.00  0.15   8.51 
Termination reason: DSDP_CONVERGED
Solution type: DSDP_PDFEASIBLE
linear interpolation2
Iter   PP Objective      DD Objective    PInfeas   DInfeas     Nu     StepLength   Pnrm
---------------------------------------------------------------------------------------
0     1.00000000e+10   -1.26194295e+10   4.6e+00   1.3e+02   1.3e+10  0.00  0.00   0.00 
1     5.05027507e+10   -1.29026093e+09   4.2e-05   1.3e+01   4.4e+08  1.00  1.00   4.96 
2     1.79364548e+09   -1.73378519e+00   3.3e-06   0.0e+00   1.1e+07  1.00  1.00  15.70 
3     8.01111183e+07   -1.66693382e+00   7.7e-08   0.0e+00   1.7e+05  1.00  1.00   0.00 
4     1.16274411e+06   -1.66645160e+00   1.1e-09   0.0e+00   2.4e+03  1.00  1.00   0.00 
5     1.68746144e+04   -1.66427390e+00   1.6e-11   0.0e+00   3.5e+01  1.00  1.00   0.02 
6     2.43282813e+02   -1.65860962e+00   2.3e-13   0.0e+00   1.9e-01  1.00  1.00   3.70 
7     2.43282813e+02   -1.47317385e+00   2.3e-13   0.0e+00   6.4e-01  0.34  1.00   0.95 
8     3.17170312e+00   -6.90976736e-02   2.9e-15   0.0e+00   2.0e-02  1.00  1.00  19.13 
9     1.00827596e-01   -1.23027934e-02   4.7e-18   0.0e+00   5.8e-04  1.00  1.00  36.11 
10    2.83702832e-03   -4.67523201e-04   8.6e-19   0.0e+00   1.2e-04  1.00  1.00  35.00 
11    5.99877534e-04   -8.26767295e-05   3.2e-22   0.0e+00   3.9e-06  1.00  1.00  36.04 
12    1.95483230e-05   -3.17605922e-06   3.9e-23   0.0e+00   8.1e-07  1.00  1.00  34.25 
13    4.05048626e-06   -5.61650572e-07   1.5e-26   0.0e+00   2.7e-08  1.00  1.00  36.00 
14    1.32982099e-07   -4.27997244e-08   1.8e-27   0.0e+00   2.0e-08  1.00  0.04  26.53 
15    9.92332390e-08   -9.62264686e-09   3.9e-30   0.0e+00   4.1e-09  1.00  0.17   6.39 
16    2.02904234e-08   -1.68899297e-09   1.5e-31   0.0e+00   8.5e-10  1.00  0.11   8.68 
17    4.27329575e-09   -3.90645295e-10   0.0e+00   0.0e+00   1.7e-10  1.00  0.15   6.65 
Termination reason: DSDP_CONVERGED
Solution type: DSDP_PDFEASIBLE
memleak1
[[10,  4 ]
 [4,  00 ]
 [00,  00 ]
 [00,  -8 ]
 [00,  -8 ]
 [-8,  -2 ]]
memleak1
[[10,  4 ]
 [4,  00 ]
 [00,  00 ]
 [00,  -8 ]
 [00,  -8 ]
 [-8,  -2 ]]
scalar
Iter   PP Objective      DD Objective    PInfeas   DInfeas     Nu     StepLength   Pnrm
---------------------------------------------------------------------------------------
0     1.00000000e+10   -2.81818182e+09   4.1e+00   2.8e+01   2.8e+09  0.00  0.00   0.00 
1     5.63636363e+09   -2.18303276e+01   3.1e-04   0.0e+00   4.2e+08  1.00  0.18   5.75 
2     8.45454544e+08   -8.68601112e+00   1.1e-04   0.0e+00   6.6e+00  1.00  1.00   1.85 
3     1.16088443e+01   -1.60642490e+00   3.4e-13   0.0e+00   5.8e-02  1.00  1.00  60.55 
4    -1.40121146e+00   -1.51813622e+00   5.8e-16   0.0e+00   7.2e-04  1.00  1.00  60.55 
5    -1.51557703e+00   -1.51703518e+00   7.1e-18   0.0e+00   9.0e-06  1.00  1.00  60.55 
6    -1.51700327e+00   -1.51702145e+00   8.8e-20   0.0e+00   1.1e-07  1.00  1.00  60.55 
7    -1.51702105e+00   -1.51702129e+00   1.1e-21   0.0e+00   2.7e-08  1.00  0.17   5.53 
8    -1.51702122e+00   -1.51702128e+00   2.6e-22   0.0e+00   4.1e-09  1.00  0.26   1.11 
9    -1.51702127e+00   -1.51702128e+00   4.0e-23   0.0e+00   9.6e-10  1.00  0.17   5.44 
Termination reason: DSDP_CONVERGED
Solution type: DSDP_PDFEASIBLE

E.........
======================================================================
ERROR: test_example1 (__main__.SDPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "sdp.py", line 282, in test_example1
    sol.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


----------------------------------------------------------------------
Ran 10 tests in 0.081s

FAILED (errors=1)

==============================
08. implicitfunction.py
09. integration.py
10. simulator.py
11. typemaps_futurediv.py
12. matrix.py
13. ocp.py
In python, ocp.py failed:
==============================
returncode:  1
CasADi multiple shooting class: simple example
CasADi multiple shooting class
JModelica XML parsing
Warning: Skipped TiXmlNode::DECLARATION
['__class__', '__copy__', '__deepcopy__', '__delattr__', '__dict__', '__doc__', '__format__', '__getattr__', '__getattribute__', '__hash__', '__init__', '__module__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__str__', '__subclasshook__', '__swig_destroy__', '__swig_getmethods__', '__swig_setmethods__', '__weakref__', '_s', 'addVariable', 'alg', 'cd', 'ci', 'dep', 'eliminateAlgebraic', 'eliminateDependent', 'eliminateInterdependencies', 'eliminateLagrangeTerms', 'eliminateQuadratureStates', 'generateMuscodDatFile', 'getDescription', 'getRepresentation', 'initial', 'lterm', 'makeAlgebraic', 'makeExplicit', 'mterm', 'ode', 'parseFMI', 'path', 'path_max', 'path_min', 'pd', 'pf', 'pi', 'point', 'point_max', 'point_min', 'q', 'quad', 'qualifiedName', 'readExpr', 'readVariable', 'scaleEquations', 'scaleVariables', 'sortALG', 'sortDependentParameters', 'sortODE', 'substituteDependents', 't', 't0', 't0_free', 't0_guess', 'tf', 'tf_free', 'tf_guess', 'this', 'tp', 'u', 'variable', 'variableByType', 'varmap_', 'x', 'y', 'z']
[cost,(cstr.c-1000),(cstr.T-350)]
cstr.c cstr.T cost
Single shooting
Single shooting 2
Linear-quadratic problem, discrete, using IPOPT

E.E.EEE
======================================================================
ERROR: testMSclassSimple (__main__.OCPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "ocp.py", line 380, in testMSclassSimple
    ms.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testMSclass_prim (__main__.OCPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "ocp.py", line 279, in testMSclass_prim
    ms.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: test_singleshooting (__main__.OCPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "ocp.py", line 120, in test_singleshooting
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: test_singleshooting2 (__main__.OCPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "ocp.py", line 181, in test_singleshooting2
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testdiscrete (__main__.OCPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "ocp.py", line 61, in testdiscrete
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


----------------------------------------------------------------------
Ran 7 tests in 0.186s

FAILED (errors=5)

==============================
14. mx.py
15. nlp.py
In python, nlp.py failed:
==============================
returncode:  1
Will test IpoptSolver
Will test SQPMethod
trivial <class 'casadi.casadi.IpoptSolver'>
trivial <class 'casadi.casadi.IpoptSolver'>

******************************************************************************
This program contains Ipopt, a library for large-scale nonlinear optimization.
 Ipopt is released as open source code under the Eclipse Public License (EPL).
         For more information visit http://projects.coin-or.org/Ipopt
******************************************************************************

time spent in eval_f: 0 s.
time spent in eval_grad_f: 0 s.
time spent in eval_g: 0 s.
time spent in eval_jac_g: 0 s.
time spent in eval_h: 0 s.
time spent in main loop: 0 s.
time spent in callback function: 0 s.
time spent in callback preparation: 0 s.
trivial <class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using limited memory BFGS Hessian approximation

Number of variables:                               1
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         1
Number of nonzeros in Lagrangian Hessian:          1

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 2.00e+00 0.00e+00      -  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        1
Number of nonzeros in Lagrangian Hessian.............:        1

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 1.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.8367347e+00 0.00e+00 3.60e-02  -1.0 1.43e+00    -  8.74e-01 1.00e+00f  1
   2 -1.9992385e+00 0.00e+00 2.78e-17  -1.0 5.32e-01    -  1.00e+00 1.00e+00f  1
   3 -1.9999981e+00 0.00e+00 4.68e-17  -1.7 3.71e-02    -  1.00e+00 1.00e+00f  1
   4 -2.0000000e+00 0.00e+00 3.74e-17  -3.8 1.93e-03    -  1.00e+00 1.00e+00f  1
   5 -2.0000000e+00 0.00e+00 3.20e-17  -5.7 1.42e-05    -  1.00e+00 1.00e+00f  1
   6 -2.0000000e+00 0.00e+00 1.18e-17  -8.6 1.54e-07    -  1.00e+00 1.00e+00f  1
   7 -2.0000000e+00 0.00e+00 1.75e-17 -12.9 2.09e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -2.0000000000000000e+00   -2.0000000000000000e+00
Dual infeasibility......:   1.7512659663641619e-17    1.7512659663641619e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544309367384073e-13    1.2544309367384073e-13
Overall NLP error.......:   1.2544309367384073e-13    1.2544309367384073e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   1  3.600000e-01 0.00e+00 1.20e+00 2.00e+00      -  2 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        1
Number of nonzeros in Lagrangian Hessian.............:        1

Total number of variables............................:        1
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        1
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 6.00e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -3.5010870e-01 0.00e+00 5.48e-03  -1.0 5.01e-01    -  9.45e-01 1.00e+00f  1
   2 -3.5999863e-01 0.00e+00 4.34e-17  -1.0 1.01e-01    -  1.00e+00 1.00e+00f  1
   3 -3.6000000e-01 0.00e+00 1.01e-16  -2.5 1.11e-03    -  1.00e+00 1.00e+00f  1
   4 -3.6000000e-01 0.00e+00 1.02e-17  -3.8 5.64e-05    -  1.00e+00 1.00e+00f  1
   5 -3.6000000e-01 0.00e+00 5.72e-17  -5.7 3.00e-06    -  1.00e+00 1.00e+00f  1
   6 -3.6000000e-01 0.00e+00 4.01e-18  -8.6 3.72e-08    -  1.00e+00 1.00e+00f  1
   7 -3.6000000e-01 0.00e+00 3.86e-17 -12.9 5.06e-11    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -3.5999999999998994e-01   -3.5999999999998994e-01
Dual infeasibility......:   3.8615521723972523e-17    3.8615521723972523e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544304235769161e-13    1.2544304235769161e-13
Overall NLP error.......:   1.2544304235769161e-13    1.2544304235769161e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2  6.520428e-30 0.00e+00 3.86e-17 6.00e-01      -  1 

CasADi::SQPMethod: Convergence achieved after 2 iterations.
trivial, overconstrained
<class 'casadi.casadi.IpoptSolver'>
trivial2, overconstrained
<class 'casadi.casadi.IpoptSolver'>
trivial , overconstrained, using MX
<class 'casadi.casadi.IpoptSolver'>
degenerate optimization IPOPT
<class 'casadi.casadi.IpoptSolver'>
degenerate optimization IPOPT, overconstrained
<class 'casadi.casadi.IpoptSolver'>
trivial IPOPT, infinity bounds
<class 'casadi.casadi.IpoptSolver'>
trivial IPOPT, using MX
<class 'casadi.casadi.IpoptSolver'>
trivial IPOPT, no constraints
<class 'casadi.casadi.IpoptSolver'>
IPOPT min ||x||^2_2
<class 'casadi.casadi.IpoptSolver'>
rosenbrock, limited-memory hessian approx
<class 'casadi.casadi.IpoptSolver'>
rosenbrock, limited-memory hessian approx
<class 'casadi.casadi.IpoptSolver'>
rosenbrock fixed, limited-memory hessian approx
<class 'casadi.casadi.IpoptSolver'>
rosenbrock, exact hessian
<class 'casadi.casadi.IpoptSolver'>
CasADi log message: Objective function initialized
CasADi log message: Hessian function initialized
rosenbrock, exact hessian, constrained
Matrix<double>(rows = 2, cols = 2):
[[22,  -200 ]
 [-200,  120 ]]

<class 'casadi.casadi.IpoptSolver'>
rosenbrock, exact hessian generated, constrained
<class 'casadi.casadi.IpoptSolver'>
rosenbrock, exact hessian generated, constrained, parametric
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using exact Hessian

Number of variables:                               2
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         2
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  6.500000e+00 0.00e+00 1.01e+02 0.00e+00      -  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        2
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 5.07e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -7.2776450e+00 0.00e+00 1.38e+01  -1.0 1.38e-01   2.0 9.86e-01 1.00e+00f  1
   2 -1.2900850e+01 0.00e+00 1.24e+01  -1.0 3.73e-01   1.5 1.00e+00 1.00e+00f  1
   3 -1.4507287e+01 0.00e+00 1.25e+01  -1.0 1.61e-01   1.9 1.00e+00 4.88e-01f  1
   4 -1.4308391e+01 0.00e+00 6.13e+00  -1.0 3.78e-02    -  1.00e+00 2.50e-01f  3
   5 -1.4436345e+01 0.00e+00 2.94e-15  -1.0 6.49e-03    -  1.00e+00 1.00e+00f  1
   6 -1.4527895e+01 0.00e+00 2.72e-15  -2.5 4.27e-03    -  1.00e+00 1.00e+00f  1
   7 -1.4530477e+01 0.00e+00 9.10e-15  -3.8 1.20e-04    -  1.00e+00 1.00e+00f  1
   8 -1.4530625e+01 0.00e+00 3.33e-16  -5.7 6.90e-06    -  1.00e+00 1.00e+00f  1
   9 -1.4530627e+01 0.00e+00 1.08e-14  -8.6 8.56e-08    -  1.00e+00 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -1.4530627e+01 0.00e+00 2.34e-14 -12.9 1.16e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 10

                                   (scaled)                 (unscaled)
Objective...............:  -1.4530626995726376e+01   -1.4530626995726376e+01
Dual infeasibility......:   2.3431177602127145e-14    2.3431177602127145e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2656858947870483e-13    1.2656858947870483e-13
Overall NLP error.......:   1.2656858947870483e-13    1.2656858947870483e-13


Number of objective function evaluations             = 14
Number of objective gradient evaluations             = 11
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 14
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   1  2.387091e+00 2.09e-02 9.21e+01 5.00e-01      -  2 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        2
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 2.09e-02 4.23e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -2.0442620e+00 0.00e+00 1.39e-02  -1.0 7.91e-02    -  9.93e-01 1.00e+00f  1
   2 -2.1129371e+00 0.00e+00 4.21e-15  -1.7 4.37e-02    -  1.00e+00 1.00e+00f  1
   3 -2.1409370e+00 0.00e+00 5.99e-15  -2.5 2.74e-02    -  1.00e+00 1.00e+00f  1
   4 -2.1503395e+00 0.00e+00 6.79e-15  -3.8 1.32e-02    -  1.00e+00 1.00e+00f  1
   5 -2.1526563e+00 0.00e+00 2.82e-15  -3.8 4.02e-03    -  1.00e+00 1.00e+00f  1
   6 -2.1530411e+00 0.00e+00 2.76e-15  -5.7 7.12e-04    -  1.00e+00 1.00e+00f  1
   7 -2.1530508e+00 0.00e+00 6.40e-15  -8.6 1.82e-05    -  1.00e+00 1.00e+00f  1
   8 -2.1530508e+00 0.00e+00 1.77e-15 -12.9 1.43e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -2.1530508281078093e+00   -2.1530508281078093e+00
Dual infeasibility......:   1.7721812311769443e-15    1.7721812311769443e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2863232997364536e-13    1.2863232997364536e-13
Overall NLP error.......:   1.2863232997364536e-13    1.2863232997364536e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 9
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2  6.603926e-02 5.72e-03 7.66e+00 1.07e-01      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        2
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 5.72e-03 3.85e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -9.3449253e-04 0.00e+00 9.56e-04  -1.0 9.56e-02    -  9.96e-01 1.00e+00f  1
   2 -9.3434723e-03 0.00e+00 1.25e-03  -2.5 3.93e-02    -  9.70e-01 1.00e+00f  1
   3 -1.7818549e-02 0.00e+00 1.04e-15  -3.8 4.93e-02    -  1.00e+00 1.00e+00f  1
   4 -1.9867554e-02 0.00e+00 8.92e-16  -3.8 1.45e-02    -  1.00e+00 1.00e+00f  1
   5 -2.0203967e-02 0.00e+00 3.99e-16  -5.7 2.52e-03    -  1.00e+00 1.00e+00f  1
   6 -2.0212177e-02 0.00e+00 4.68e-16  -8.6 6.20e-05    -  1.00e+00 1.00e+00f  1
   7 -2.0212183e-02 0.00e+00 5.43e-16 -12.9 4.71e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -2.0212183338382435e-02   -2.0212183338382435e-02
Dual infeasibility......:   5.4282878142944319e-16    5.4282878142944319e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2765612671534933e-13    1.2765612671534933e-13
Overall NLP error.......:   1.2765612671534933e-13    1.2765612671534933e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   3  4.566925e-02 5.91e-05 6.92e-02 1.05e-02      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        2
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 5.91e-05 9.09e-02  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.4439725e-02 0.00e+00 6.87e-04  -1.0 9.65e-02    -  9.96e-01 1.00e+00f  1
   2  9.6575038e-03 0.00e+00 3.07e-04  -2.5 3.29e-02    -  9.77e-01 1.00e+00f  1
   3  1.2496185e-03 0.00e+00 8.66e-16  -3.8 6.34e-02    -  1.00e+00 1.00e+00f  1
   4  3.4436582e-05 0.00e+00 1.68e-16  -5.7 9.89e-03    -  1.00e+00 1.00e+00f  1
   5  7.4194660e-06 0.00e+00 2.49e-17  -5.7 2.22e-04    -  1.00e+00 1.00e+00f  1
   6  5.5644117e-06 0.00e+00 2.39e-17  -8.6 1.53e-05    -  1.00e+00 1.00e+00f  1
   7  5.5618164e-06 0.00e+00 4.27e-17 -12.9 2.14e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:   5.5618164357331861e-06    5.5618164357331861e-06
Dual infeasibility......:   4.2703432620627341e-17    4.2703432620627341e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2561604004612466e-13    1.2561604004612466e-13
Overall NLP error.......:   1.2561604004612466e-13    1.2561604004612466e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   4  4.567481e-02 1.47e-08 7.07e-06 9.18e-05      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        2
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 4.70e-09 9.72e-02  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.4377699e-02 0.00e+00 6.83e-04  -1.0 9.65e-02    -  9.96e-01 1.00e+00f  1
   2  9.6406638e-03 0.00e+00 2.97e-04  -2.5 3.28e-02    -  9.77e-01 1.00e+00f  1
   3  1.2149378e-03 0.00e+00 3.62e-16  -3.8 6.38e-02    -  1.00e+00 1.00e+00f  1
   4  2.6788021e-05 0.00e+00 2.30e-16  -5.7 9.68e-03    -  1.00e+00 1.00e+00f  1
   5  1.8558800e-06 0.00e+00 2.24e-17  -5.7 2.05e-04    -  1.00e+00 1.00e+00f  1
   6  3.1633804e-09 0.00e+00 2.81e-17  -8.6 1.52e-05    -  1.00e+00 1.00e+00f  1
   7  5.7068812e-10 0.00e+00 1.28e-17 -12.9 2.13e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:   5.7068812484820310e-10    5.7068812484820310e-10
Dual infeasibility......:   1.2808016654144947e-17    1.2808016654144947e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2561109579939056e-13    1.2561109579939056e-13
Overall NLP error.......:   1.2561109579939056e-13    1.2561109579939056e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.01 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   5  4.567481e-02 1.00e-08 9.05e-14 9.68e-09      -  1 

CasADi::SQPMethod: Convergence achieved after 5 iterations.
rosenbrock, exact hessian, constrained, 
<class 'casadi.casadi.IpoptSolver'>
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.01 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using exact Hessian

Number of variables:                               2
Number of constraints:                             1
Number of nonzeros in constraint Jacobian:         2
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  6.500000e+00 0.00e+00 1.01e+02 0.00e+00      -  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        2
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 5.07e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -7.2776450e+00 0.00e+00 1.38e+01  -1.0 1.38e-01   2.0 9.86e-01 1.00e+00f  1
   2 -1.2900850e+01 0.00e+00 1.24e+01  -1.0 3.73e-01   1.5 1.00e+00 1.00e+00f  1
   3 -1.4507287e+01 0.00e+00 1.25e+01  -1.0 1.61e-01   1.9 1.00e+00 4.88e-01f  1
   4 -1.4308391e+01 0.00e+00 6.13e+00  -1.0 3.78e-02    -  1.00e+00 2.50e-01f  3
   5 -1.4436345e+01 0.00e+00 2.94e-15  -1.0 6.49e-03    -  1.00e+00 1.00e+00f  1
   6 -1.4527895e+01 0.00e+00 2.72e-15  -2.5 4.27e-03    -  1.00e+00 1.00e+00f  1
   7 -1.4530477e+01 0.00e+00 9.10e-15  -3.8 1.20e-04    -  1.00e+00 1.00e+00f  1
   8 -1.4530625e+01 0.00e+00 3.33e-16  -5.7 6.90e-06    -  1.00e+00 1.00e+00f  1
   9 -1.4530627e+01 0.00e+00 1.08e-14  -8.6 8.56e-08    -  1.00e+00 1.00e+00f  1
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -1.4530627e+01 0.00e+00 2.34e-14 -12.9 1.16e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 10

                                   (scaled)                 (unscaled)
Objective...............:  -1.4530626995726376e+01   -1.4530626995726376e+01
Dual infeasibility......:   2.3431177602127145e-14    2.3431177602127145e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2656858947870483e-13    1.2656858947870483e-13
Overall NLP error.......:   1.2656858947870483e-13    1.2656858947870483e-13


Number of objective function evaluations             = 14
Number of objective gradient evaluations             = 11
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 14
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   1  2.387091e+00 2.09e-02 9.21e+01 5.00e-01      -  2 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        2
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 2.09e-02 4.23e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -2.0442620e+00 0.00e+00 1.39e-02  -1.0 7.91e-02    -  9.93e-01 1.00e+00f  1
   2 -2.1129371e+00 0.00e+00 3.81e-15  -1.7 4.37e-02    -  1.00e+00 1.00e+00f  1
   3 -2.1409370e+00 0.00e+00 2.21e-15  -2.5 2.74e-02    -  1.00e+00 1.00e+00f  1
   4 -2.1503395e+00 0.00e+00 5.99e-15  -3.8 1.32e-02    -  1.00e+00 1.00e+00f  1
   5 -2.1526563e+00 0.00e+00 2.87e-15  -3.8 4.02e-03    -  1.00e+00 1.00e+00f  1
   6 -2.1530411e+00 0.00e+00 4.26e-15  -5.7 7.12e-04    -  1.00e+00 1.00e+00f  1
   7 -2.1530508e+00 0.00e+00 1.58e-15  -8.6 1.82e-05    -  1.00e+00 1.00e+00f  1
   8 -2.1530508e+00 0.00e+00 3.21e-15 -12.9 1.43e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 8

                                   (scaled)                 (unscaled)
Objective...............:  -2.1530508281078093e+00   -2.1530508281078093e+00
Dual infeasibility......:   3.2113550377826843e-15    3.2113550377826843e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2863232997364576e-13    1.2863232997364576e-13
Overall NLP error.......:   1.2863232997364576e-13    1.2863232997364576e-13


Number of objective function evaluations             = 9
Number of objective gradient evaluations             = 9
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 9
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   2  6.603926e-02 5.72e-03 7.66e+00 1.07e-01      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        2
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 5.72e-03 3.85e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -9.3449253e-04 0.00e+00 9.56e-04  -1.0 9.56e-02    -  9.96e-01 1.00e+00f  1
   2 -9.3434723e-03 0.00e+00 1.25e-03  -2.5 3.93e-02    -  9.70e-01 1.00e+00f  1
   3 -1.7818549e-02 0.00e+00 1.04e-15  -3.8 4.93e-02    -  1.00e+00 1.00e+00f  1
   4 -1.9867554e-02 0.00e+00 8.92e-16  -3.8 1.45e-02    -  1.00e+00 1.00e+00f  1
   5 -2.0203967e-02 0.00e+00 3.99e-16  -5.7 2.52e-03    -  1.00e+00 1.00e+00f  1
   6 -2.0212177e-02 0.00e+00 4.68e-16  -8.6 6.20e-05    -  1.00e+00 1.00e+00f  1
   7 -2.0212183e-02 0.00e+00 5.43e-16 -12.9 4.71e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -2.0212183338382435e-02   -2.0212183338382435e-02
Dual infeasibility......:   5.4282878142944319e-16    5.4282878142944319e-16
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2765612671534933e-13    1.2765612671534933e-13
Overall NLP error.......:   1.2765612671534933e-13    1.2765612671534933e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   3  4.566925e-02 5.91e-05 6.92e-02 1.05e-02      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        2
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 5.91e-05 9.09e-02  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.4439725e-02 0.00e+00 6.87e-04  -1.0 9.65e-02    -  9.96e-01 1.00e+00f  1
   2  9.6575038e-03 0.00e+00 3.07e-04  -2.5 3.29e-02    -  9.77e-01 1.00e+00f  1
   3  1.2496185e-03 0.00e+00 8.66e-16  -3.8 6.34e-02    -  1.00e+00 1.00e+00f  1
   4  3.4436582e-05 0.00e+00 1.68e-16  -5.7 9.89e-03    -  1.00e+00 1.00e+00f  1
   5  7.4194660e-06 0.00e+00 2.49e-17  -5.7 2.22e-04    -  1.00e+00 1.00e+00f  1
   6  5.5644117e-06 0.00e+00 2.39e-17  -8.6 1.53e-05    -  1.00e+00 1.00e+00f  1
   7  5.5618164e-06 0.00e+00 4.27e-17 -12.9 2.14e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:   5.5618164357331861e-06    5.5618164357331861e-06
Dual infeasibility......:   4.2703432620627341e-17    4.2703432620627341e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2561604004612466e-13    1.2561604004612466e-13
Overall NLP error.......:   1.2561604004612466e-13    1.2561604004612466e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.01 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   4  4.567481e-02 1.47e-08 7.07e-06 9.18e-05      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        2
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        1
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        1
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 4.70e-09 9.72e-02  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  1.4377699e-02 0.00e+00 6.83e-04  -1.0 9.65e-02    -  9.96e-01 1.00e+00f  1
   2  9.6406638e-03 0.00e+00 2.97e-04  -2.5 3.28e-02    -  9.77e-01 1.00e+00f  1
   3  1.2149378e-03 0.00e+00 3.62e-16  -3.8 6.38e-02    -  1.00e+00 1.00e+00f  1
   4  2.6788021e-05 0.00e+00 2.30e-16  -5.7 9.68e-03    -  1.00e+00 1.00e+00f  1
   5  1.8558800e-06 0.00e+00 2.24e-17  -5.7 2.05e-04    -  1.00e+00 1.00e+00f  1
   6  3.1633804e-09 0.00e+00 2.81e-17  -8.6 1.52e-05    -  1.00e+00 1.00e+00f  1
   7  5.7068812e-10 0.00e+00 1.28e-17 -12.9 2.13e-08    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:   5.7068812484820310e-10    5.7068812484820310e-10
Dual infeasibility......:   1.2808016654144947e-17    1.2808016654144947e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2561109579939056e-13    1.2561109579939056e-13
Overall NLP error.......:   1.2561109579939056e-13    1.2561109579939056e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 8
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 1
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.004

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
   5  4.567481e-02 1.00e-08 9.05e-14 9.68e-09      -  1 

CasADi::SQPMethod: Convergence achieved after 5 iterations.
rosenbrock, exact hessian generated
<class 'casadi.casadi.IpoptSolver'>
CasADi log message: Objective function initialized
CasADi log message: generating hessian
CasADi log message: Unconstrained Hessian function generated
CasADi log message: Hessian function initialized
rosenbrock, exact hessian generated, parametric
<class 'casadi.casadi.IpoptSolver'>
CasADi log message: Objective function initialized
CasADi log message: generating hessian
CasADi log message: Unconstrained Hessian function generated
CasADi log message: Hessian function initialized
There are 2 variables and 0 constraints.
Using exact Hessian
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_jac_g started
CasADi log message: eval_jac_g quick return (m==0)
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
CasADi log message: generating hessian
CasADi log message: Unconstrained Hessian function generated
CasADi log message: Hessian function initialized
-------------------------------------------
This is CasADi::SQPMethod.
Using exact Hessian

Number of variables:                               2
Number of constraints:                             0
Number of nonzeros in constraint Jacobian:         0
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 2.00e+00 0.00e+00      -  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 2.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -9.9173554e-01 0.00e+00 1.53e-02  -1.0 9.09e-01    -  9.16e-01 1.00e+00f  1
   2 -9.9999668e-01 0.00e+00 2.08e-17  -1.0 8.91e-02    -  1.00e+00 1.00e+00f  1
   3 -1.0000000e+00 0.00e+00 7.11e-17  -2.5 1.79e-03    -  1.00e+00 1.00e+00f  1
   4 -1.0000000e+00 0.00e+00 2.40e-17  -3.8 2.90e-05    -  1.00e+00 1.00e+00f  1
   5 -1.0000000e+00 0.00e+00 5.92e-17  -5.7 1.50e-06    -  1.00e+00 1.00e+00f  1
   6 -1.0000000e+00 0.00e+00 3.96e-17  -8.6 1.86e-08    -  1.00e+00 1.00e+00f  1
   7 -1.0000000e+00 0.00e+00 9.17e-17 -12.9 2.53e-11    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -1.0000000000000000e+00   -1.0000000000000000e+00
Dual infeasibility......:   9.1713193037636990e-17    9.1713193037636990e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544303531055925e-13    1.2544303531055925e-13
Overall NLP error.......:   1.2544303531055925e-13    1.2544303531055925e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
CasADi log message: QP solved
CasADi log message: Starting line-search
CasADi log message: Line-search completed, maximum number of iterations
CasADi log message: Evaluating jac_g
CasADi log message: Evaluating grad_f
CasADi log message: Evaluating hessian
   1  1.690682e+01 0.00e+00 1.86e+02 1.00e+00      -  3F
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 1.00e+02  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.6778722e+01 0.00e+00 3.32e-03  -1.0 4.14e-01    -  9.60e-01 1.00e+00f  1
   2 -1.6778779e+01 0.00e+00 6.31e-15  -1.7 1.29e-03    -  1.00e+00 1.00e+00f  1
   3 -1.6778779e+01 0.00e+00 5.72e-15  -3.8 4.87e-06    -  1.00e+00 1.00e+00f  1
   4 -1.6778779e+01 0.00e+00 8.50e-15  -5.7 3.46e-08    -  1.00e+00 1.00e+00f  1
   5 -1.6778779e+01 0.00e+00 5.02e-15  -8.6 4.29e-10    -  1.00e+00 1.00e+00f  1
   6 -1.6778779e+01 0.00e+00 1.20e-14 -12.9 5.83e-13    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:  -1.6112123721156532e+01   -1.6778778952243055e+01
Dual infeasibility......:   1.2022925739345945e-14    1.2520386314737084e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544302841580783e-13    1.3063335915953989e-13
Overall NLP error.......:   1.2544302841580783e-13    1.3063335915953989e-13


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
CasADi log message: QP solved
CasADi log message: Starting line-search
CasADi log message: Line-search completed, candidate accepted
CasADi log message: Evaluating jac_g
CasADi log message: Evaluating grad_f
CasADi log message: Evaluating hessian
   2  1.264930e-01 0.00e+00 7.10e-01 4.19e-01      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 7.06e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.2031433e-01 0.00e+00 2.48e-03  -1.0 3.59e-01    -  9.66e-01 1.00e+00f  1
   2 -1.2601613e-01 0.00e+00 7.54e-15  -1.7 9.57e-02    -  1.00e+00 1.00e+00f  1
   3 -1.2601792e-01 0.00e+00 9.41e-15  -3.8 1.72e-03    -  1.00e+00 1.00e+00f  1
   4 -1.2601792e-01 0.00e+00 1.50e-14  -5.7 5.19e-06    -  1.00e+00 1.00e+00f  1
   5 -1.2601792e-01 0.00e+00 5.82e-15  -8.6 5.08e-08    -  1.00e+00 1.00e+00f  1
   6 -1.2601792e-01 0.00e+00 3.79e-11 -12.9 6.91e-11    -  1.00e+00 2.50e-01f  3
   7 -1.2601792e-01 0.00e+00 3.32e-11 -12.9 5.18e-11    -  1.00e+00 1.25e-01f  4
   8 -1.2601792e-01 0.00e+00 2.90e-11 -12.9 4.53e-11    -  1.00e+00 1.25e-01f  4
   9 -1.2601792e-01 0.00e+00 2.90e-11 -12.9 3.97e-11    -  1.00e+00 4.77e-07f 22
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -1.2601792e-01 0.00e+00 2.90e-11 -12.9 3.97e-11    -  1.00e+00 4.77e-07f 22
  11 -1.2601792e-01 0.00e+00 2.90e-11 -12.9 3.97e-11    -  1.00e+00 4.77e-07f 22
  12 -1.2601792e-01 0.00e+00 2.90e-11 -12.9 3.97e-11    -  1.00e+00 4.77e-07f 22
  13 -1.2601792e-01 0.00e+00 2.90e-11 -12.9 3.97e-11    -  1.00e+00 4.77e-07f 22
  14 -1.2601792e-01 0.00e+00 2.90e-11 -12.9 3.97e-11    -  1.00e+00 4.77e-07f 22
  15 -1.2601792e-01 0.00e+00 2.90e-11 -12.9 3.97e-11    -  1.00e+00 4.77e-07f 22
  16 -1.2601792e-01 0.00e+00 8.42e-15 -12.9 3.97e-11    -  1.00e+00 1.00e+00w  1

Number of Iterations....: 16

                                   (scaled)                 (unscaled)
Objective...............:  -1.2601791981733926e-01   -1.2601791981733926e-01
Dual infeasibility......:   8.4211879230314626e-15    8.4211879230314626e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544302826334689e-13    1.2544302826334689e-13
Overall NLP error.......:   1.2544302826334689e-13    1.2544302826334689e-13


Number of objective function evaluations             = 212
Number of objective gradient evaluations             = 17
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.012
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.02 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
CasADi log message: QP solved
CasADi log message: Starting line-search
CasADi log message: Line-search completed, candidate accepted
CasADi log message: Evaluating jac_g
CasADi log message: Evaluating grad_f
CasADi log message: Evaluating hessian
   3  1.576147e+00 0.00e+00 7.53e+01 8.11e-01      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 5.01e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.5761142e+00 0.00e+00 3.23e-04  -1.0 1.23e-01    -  9.88e-01 1.00e+00f  1
   2 -1.5761449e+00 0.00e+00 1.40e-15  -1.7 2.19e-03    -  1.00e+00 1.00e+00f  1
   3 -1.5761449e+00 0.00e+00 4.52e-15  -3.8 4.88e-05    -  1.00e+00 1.00e+00f  1
   4 -1.5761449e+00 0.00e+00 9.48e-15  -5.7 3.60e-07    -  1.00e+00 1.00e+00f  1
   5 -1.5761449e+00 0.00e+00 2.94e-15  -8.6 4.44e-09    -  1.00e+00 1.00e+00f  1
   6 -1.5761449e+00 0.00e+00 4.57e-15 -12.9 6.04e-12    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:  -1.5761449355313764e+00   -1.5761449355313764e+00
Dual infeasibility......:   4.5745456146301403e-15    4.5745456146301403e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544302994532542e-13    1.2544302994532542e-13
Overall NLP error.......:   1.2544302994532542e-13    1.2544302994532542e-13


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
CasADi log message: QP solved
CasADi log message: Starting line-search
CasADi log message: Line-search completed, candidate accepted
CasADi log message: Evaluating jac_g
CasADi log message: Evaluating grad_f
CasADi log message: Evaluating hessian
   4  1.650096e-06 0.00e+00 2.57e-03 1.26e-01      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 2.57e-03  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  4.3004416e-06 0.00e+00 1.45e-06  -1.0 2.31e-03    -  9.99e-01 1.00e+00f  1
   2 -1.6404356e-06 0.00e+00 7.37e-17  -2.5 4.68e-03    -  1.00e+00 1.00e+00f  1
   3 -1.6500740e-06 0.00e+00 5.03e-17  -3.8 1.87e-04    -  1.00e+00 1.00e+00f  1
   4 -1.6500949e-06 0.00e+00 8.22e-17  -5.7 9.03e-06    -  1.00e+00 1.00e+00f  1
   5 -1.6500949e-06 0.00e+00 2.09e-16  -8.6 1.12e-07    -  1.00e+00 1.00e+00f  1
   6 -1.6500949e-06 0.00e+00 3.71e-17 -12.9 1.52e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:  -1.6500948645259608e-06   -1.6500948645259608e-06
Dual infeasibility......:   3.7072038812552190e-17    3.7072038812552190e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544307052848406e-13    1.2544307052848406e-13
Overall NLP error.......:   1.2544307052848406e-13    1.2544307052848406e-13


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
CasADi log message: QP solved
CasADi log message: Starting line-search
CasADi log message: Line-search completed, candidate accepted
CasADi log message: Evaluating jac_g
CasADi log message: Evaluating grad_f
CasADi log message: Evaluating hessian
   5  2.722810e-10 0.00e+00 9.90e-04 3.85e-03      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 6.60e-04  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  4.0544211e-06 0.00e+00 1.18e-06  -1.0 4.03e-03    -  9.99e-01 1.00e+00f  1
   2  8.9386711e-09 0.00e+00 2.21e-17  -2.5 3.84e-03    -  1.00e+00 1.00e+00f  1
   3 -2.5137123e-10 0.00e+00 5.26e-18  -3.8 1.83e-04    -  1.00e+00 1.00e+00f  1
   4 -2.7227789e-10 0.00e+00 3.25e-19  -5.7 9.04e-06    -  1.00e+00 1.00e+00f  1
   5 -2.7228102e-10 0.00e+00 3.03e-20  -8.6 1.12e-07    -  1.00e+00 1.00e+00f  1
   6 -2.7228102e-10 0.00e+00 7.67e-21 -12.9 1.52e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:  -2.7228102133367117e-10   -2.7228102133367117e-10
Dual infeasibility......:   7.6716865911230552e-21    7.6716865911230552e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544307060527597e-13    1.2544307060527597e-13
Overall NLP error.......:   1.2544307060527597e-13    1.2544307060527597e-13


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
CasADi log message: QP solved
CasADi log message: Starting line-search
CasADi log message: Line-search completed, candidate accepted
CasADi log message: Evaluating jac_g
CasADi log message: Evaluating grad_f
CasADi log message: Evaluating hessian
   6  5.089538e-26 0.00e+00 4.24e-13 1.65e-06      -  1 

CasADi::SQPMethod: Convergence achieved after 6 iterations.
rosenbrock, exact hessian generated, non-free x
<class 'casadi.casadi.IpoptSolver'>
CasADi log message: Objective function initialized
CasADi log message: generating hessian
CasADi log message: Unconstrained Hessian function generated
CasADi log message: Hessian function initialized
rosenbrock, exact hessian, parametric
<class 'casadi.casadi.IpoptSolver'>
CasADi log message: Objective function initialized
CasADi log message: Hessian function initialized
There are 2 variables and 0 constraints.
Using exact Hessian
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_jac_g started
CasADi log message: eval_jac_g quick return (m==0)
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
CasADi log message: eval_h started
CasADi log message: eval_h ok
CasADi log message: eval_f started
CasADi log message: eval_f ok
CasADi log message: eval_grad_f started
CasADi log message: eval_grad_f ok
CasADi log message: intermediate_callback started
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
<class 'casadi.casadi.SQPMethod'>
-------------------------------------------
This is CasADi::SQPMethod.
Using exact Hessian

Number of variables:                               2
Number of constraints:                             0
Number of nonzeros in constraint Jacobian:         0
Number of nonzeros in Lagrangian Hessian:          4

iter     objective   inf_pr   inf_du    ||d|| lg(rg) ls 
   0  1.000000e+00 0.00e+00 2.00e+00 0.00e+00      -  0 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 2.00e+00  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -9.9173554e-01 0.00e+00 1.53e-02  -1.0 9.09e-01    -  9.16e-01 1.00e+00f  1
   2 -9.9999668e-01 0.00e+00 2.08e-17  -1.0 8.91e-02    -  1.00e+00 1.00e+00f  1
   3 -1.0000000e+00 0.00e+00 7.11e-17  -2.5 1.79e-03    -  1.00e+00 1.00e+00f  1
   4 -1.0000000e+00 0.00e+00 2.40e-17  -3.8 2.90e-05    -  1.00e+00 1.00e+00f  1
   5 -1.0000000e+00 0.00e+00 5.92e-17  -5.7 1.50e-06    -  1.00e+00 1.00e+00f  1
   6 -1.0000000e+00 0.00e+00 3.96e-17  -8.6 1.86e-08    -  1.00e+00 1.00e+00f  1
   7 -1.0000000e+00 0.00e+00 9.17e-17 -12.9 2.53e-11    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 7

                                   (scaled)                 (unscaled)
Objective...............:  -1.0000000000000000e+00   -1.0000000000000000e+00
Dual infeasibility......:   9.1713193037636990e-17    9.1713193037636990e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544303531055925e-13    1.2544303531055925e-13
Overall NLP error.......:   1.2544303531055925e-13    1.2544303531055925e-13


Number of objective function evaluations             = 8
Number of objective gradient evaluations             = 8
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
CasADi log message: QP solved
CasADi log message: Starting line-search
CasADi log message: Line-search completed, maximum number of iterations
CasADi log message: Evaluating jac_g
CasADi log message: Evaluating grad_f
CasADi log message: Evaluating hessian
   1  1.690682e+01 0.00e+00 1.86e+02 1.00e+00      -  3F
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 1.00e+02  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.6778722e+01 0.00e+00 3.32e-03  -1.0 4.14e-01    -  9.60e-01 1.00e+00f  1
   2 -1.6778779e+01 0.00e+00 6.31e-15  -1.7 1.29e-03    -  1.00e+00 1.00e+00f  1
   3 -1.6778779e+01 0.00e+00 5.72e-15  -3.8 4.87e-06    -  1.00e+00 1.00e+00f  1
   4 -1.6778779e+01 0.00e+00 8.50e-15  -5.7 3.46e-08    -  1.00e+00 1.00e+00f  1
   5 -1.6778779e+01 0.00e+00 5.02e-15  -8.6 4.29e-10    -  1.00e+00 1.00e+00f  1
   6 -1.6778779e+01 0.00e+00 1.20e-14 -12.9 5.83e-13    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:  -1.6112123721156532e+01   -1.6778778952243055e+01
Dual infeasibility......:   1.2022925739345945e-14    1.2520386314737084e-14
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544302841580783e-13    1.3063335915953989e-13
Overall NLP error.......:   1.2544302841580783e-13    1.3063335915953989e-13


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
CasADi log message: QP solved
CasADi log message: Starting line-search
CasADi log message: Line-search completed, candidate accepted
CasADi log message: Evaluating jac_g
CasADi log message: Evaluating grad_f
CasADi log message: Evaluating hessian
   2  1.264930e-01 0.00e+00 7.10e-01 4.19e-01      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 7.06e-01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.2031433e-01 0.00e+00 2.48e-03  -1.0 3.59e-01    -  9.66e-01 1.00e+00f  1
   2 -1.2601613e-01 0.00e+00 7.54e-15  -1.7 9.57e-02    -  1.00e+00 1.00e+00f  1
   3 -1.2601792e-01 0.00e+00 9.41e-15  -3.8 1.72e-03    -  1.00e+00 1.00e+00f  1
   4 -1.2601792e-01 0.00e+00 1.50e-14  -5.7 5.19e-06    -  1.00e+00 1.00e+00f  1
   5 -1.2601792e-01 0.00e+00 5.82e-15  -8.6 5.08e-08    -  1.00e+00 1.00e+00f  1
   6 -1.2601792e-01 0.00e+00 3.79e-11 -12.9 6.91e-11    -  1.00e+00 2.50e-01f  3
   7 -1.2601792e-01 0.00e+00 3.32e-11 -12.9 5.18e-11    -  1.00e+00 1.25e-01f  4
   8 -1.2601792e-01 0.00e+00 2.90e-11 -12.9 4.53e-11    -  1.00e+00 1.25e-01f  4
   9 -1.2601792e-01 0.00e+00 2.90e-11 -12.9 3.97e-11    -  1.00e+00 4.77e-07f 22
iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
  10 -1.2601792e-01 0.00e+00 2.90e-11 -12.9 3.97e-11    -  1.00e+00 4.77e-07f 22
  11 -1.2601792e-01 0.00e+00 2.90e-11 -12.9 3.97e-11    -  1.00e+00 4.77e-07f 22
  12 -1.2601792e-01 0.00e+00 2.90e-11 -12.9 3.97e-11    -  1.00e+00 4.77e-07f 22
  13 -1.2601792e-01 0.00e+00 2.90e-11 -12.9 3.97e-11    -  1.00e+00 4.77e-07f 22
  14 -1.2601792e-01 0.00e+00 2.90e-11 -12.9 3.97e-11    -  1.00e+00 4.77e-07f 22
  15 -1.2601792e-01 0.00e+00 2.90e-11 -12.9 3.97e-11    -  1.00e+00 4.77e-07f 22
  16 -1.2601792e-01 0.00e+00 8.42e-15 -12.9 3.97e-11    -  1.00e+00 1.00e+00w  1

Number of Iterations....: 16

                                   (scaled)                 (unscaled)
Objective...............:  -1.2601791981733926e-01   -1.2601791981733926e-01
Dual infeasibility......:   8.4211879230314626e-15    8.4211879230314626e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544302826334689e-13    1.2544302826334689e-13
Overall NLP error.......:   1.2544302826334689e-13    1.2544302826334689e-13


Number of objective function evaluations             = 212
Number of objective gradient evaluations             = 17
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.008
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.01 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
CasADi log message: QP solved
CasADi log message: Starting line-search
CasADi log message: Line-search completed, candidate accepted
CasADi log message: Evaluating jac_g
CasADi log message: Evaluating grad_f
CasADi log message: Evaluating hessian
   3  1.576147e+00 0.00e+00 7.53e+01 8.11e-01      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 5.01e+01  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1 -1.5761142e+00 0.00e+00 3.23e-04  -1.0 1.23e-01    -  9.88e-01 1.00e+00f  1
   2 -1.5761449e+00 0.00e+00 1.40e-15  -1.7 2.19e-03    -  1.00e+00 1.00e+00f  1
   3 -1.5761449e+00 0.00e+00 4.52e-15  -3.8 4.88e-05    -  1.00e+00 1.00e+00f  1
   4 -1.5761449e+00 0.00e+00 9.48e-15  -5.7 3.60e-07    -  1.00e+00 1.00e+00f  1
   5 -1.5761449e+00 0.00e+00 2.94e-15  -8.6 4.44e-09    -  1.00e+00 1.00e+00f  1
   6 -1.5761449e+00 0.00e+00 4.57e-15 -12.9 6.04e-12    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:  -1.5761449355313764e+00   -1.5761449355313764e+00
Dual infeasibility......:   4.5745456146301403e-15    4.5745456146301403e-15
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544302994532542e-13    1.2544302994532542e-13
Overall NLP error.......:   1.2544302994532542e-13    1.2544302994532542e-13


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
CasADi log message: QP solved
CasADi log message: Starting line-search
CasADi log message: Line-search completed, candidate accepted
CasADi log message: Evaluating jac_g
CasADi log message: Evaluating grad_f
CasADi log message: Evaluating hessian
   4  1.650096e-06 0.00e+00 2.57e-03 1.26e-01      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 2.57e-03  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  4.3004416e-06 0.00e+00 1.45e-06  -1.0 2.31e-03    -  9.99e-01 1.00e+00f  1
   2 -1.6404356e-06 0.00e+00 7.37e-17  -2.5 4.68e-03    -  1.00e+00 1.00e+00f  1
   3 -1.6500740e-06 0.00e+00 5.03e-17  -3.8 1.87e-04    -  1.00e+00 1.00e+00f  1
   4 -1.6500949e-06 0.00e+00 8.22e-17  -5.7 9.03e-06    -  1.00e+00 1.00e+00f  1
   5 -1.6500949e-06 0.00e+00 2.09e-16  -8.6 1.12e-07    -  1.00e+00 1.00e+00f  1
   6 -1.6500949e-06 0.00e+00 3.71e-17 -12.9 1.52e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:  -1.6500948645259608e-06   -1.6500948645259608e-06
Dual infeasibility......:   3.7072038812552190e-17    3.7072038812552190e-17
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544307052848406e-13    1.2544307052848406e-13
Overall NLP error.......:   1.2544307052848406e-13    1.2544307052848406e-13


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.000
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
CasADi log message: QP solved
CasADi log message: Starting line-search
CasADi log message: Line-search completed, candidate accepted
CasADi log message: Evaluating jac_g
CasADi log message: Evaluating grad_f
CasADi log message: Evaluating hessian
   5  2.722810e-10 0.00e+00 9.90e-04 3.85e-03      -  1 
This is Ipopt version 3.10.1, running with linear solver ma27.

Number of nonzeros in equality constraint Jacobian...:        0
Number of nonzeros in inequality constraint Jacobian.:        0
Number of nonzeros in Lagrangian Hessian.............:        3

Total number of variables............................:        2
                     variables with only lower bounds:        0
                variables with lower and upper bounds:        2
                     variables with only upper bounds:        0
Total number of equality constraints.................:        0
Total number of inequality constraints...............:        0
        inequality constraints with only lower bounds:        0
   inequality constraints with lower and upper bounds:        0
        inequality constraints with only upper bounds:        0

iter    objective    inf_pr   inf_du lg(mu)  ||d||  lg(rg) alpha_du alpha_pr  ls
   0  0.0000000e+00 0.00e+00 6.60e-04  -1.0 0.00e+00    -  0.00e+00 0.00e+00   0
   1  4.0544211e-06 0.00e+00 1.18e-06  -1.0 4.03e-03    -  9.99e-01 1.00e+00f  1
   2  8.9386711e-09 0.00e+00 2.21e-17  -2.5 3.84e-03    -  1.00e+00 1.00e+00f  1
   3 -2.5137123e-10 0.00e+00 5.26e-18  -3.8 1.83e-04    -  1.00e+00 1.00e+00f  1
   4 -2.7227789e-10 0.00e+00 3.25e-19  -5.7 9.04e-06    -  1.00e+00 1.00e+00f  1
   5 -2.7228102e-10 0.00e+00 3.03e-20  -8.6 1.12e-07    -  1.00e+00 1.00e+00f  1
   6 -2.7228102e-10 0.00e+00 7.67e-21 -12.9 1.52e-10    -  1.00e+00 1.00e+00f  1

Number of Iterations....: 6

                                   (scaled)                 (unscaled)
Objective...............:  -2.7228102133367117e-10   -2.7228102133367117e-10
Dual infeasibility......:   7.6716865911230552e-21    7.6716865911230552e-21
Constraint violation....:   0.0000000000000000e+00    0.0000000000000000e+00
Complementarity.........:   1.2544307060527597e-13    1.2544307060527597e-13
Overall NLP error.......:   1.2544307060527597e-13    1.2544307060527597e-13


Number of objective function evaluations             = 7
Number of objective gradient evaluations             = 7
Number of equality constraint evaluations            = 0
Number of inequality constraint evaluations          = 0
Number of equality constraint Jacobian evaluations   = 0
Number of inequality constraint Jacobian evaluations = 0
Number of Lagrangian Hessian evaluations             = 1
Total CPU secs in IPOPT (w/o function evaluations)   =      0.004
Total CPU secs in NLP function evaluations           =      0.000

EXIT: Optimal Solution Found.
time spent in eval_f: 0.00 s.
time spent in eval_grad_f: 0.00 s.
time spent in eval_g: 0.00 s.
time spent in eval_jac_g: 0.00 s.
time spent in eval_h: 0.00 s.
time spent in main loop: 0.00 s.
time spent in callback function: 0.00 s.
time spent in callback preparation: 0.00 s.
CasADi log message: QP solved
CasADi log message: Starting line-search
CasADi log message: Line-search completed, candidate accepted
CasADi log message: Evaluating jac_g
CasADi log message: Evaluating grad_f
CasADi log message: Evaluating hessian
   6  5.089538e-26 0.00e+00 4.24e-13 1.65e-06      -  1 

CasADi::SQPMethod: Convergence achieved after 6 iterations.
Change in X settings
<class 'casadi.casadi.IpoptSolver'>
QP
<class 'casadi.casadi.IpoptSolver'>
<class 'casadi.casadi.IpoptSolver'>
<class 'casadi.casadi.IpoptSolver'>
active LBG
<class 'casadi.casadi.IpoptSolver'>
active LBX
<class 'casadi.casadi.IpoptSolver'>
active UBG
<class 'casadi.casadi.IpoptSolver'>
active UBX
<class 'casadi.casadi.IpoptSolver'>

ECasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.EEEEEEEEEEEEEEECasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.CasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.ECasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.ECasADi warning: "The SQP method is under development" issued  on line 40 of file "/home/casadibot/slaves/trunktesterbot/full/source/nonlinear_programming/sqp_internal.cpp". 
.EEEE.EEEE
======================================================================
ERROR: testIPOPT (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 69, in testIPOPT
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testIPOPTc (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 627, in testIPOPTc
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testIPOPTc2 (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 648, in testIPOPTc2
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testIPOPTcmx (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 669, in testIPOPTcmx
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testIPOPTdeg (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 691, in testIPOPTdeg
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testIPOPTdegc (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 713, in testIPOPTdegc
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testIPOPTinf (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 118, in testIPOPTinf
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testIPOPTmx (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 606, in testIPOPTmx
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testIPOPTnoc (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 587, in testIPOPTnoc
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testIPOPTnorm (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 562, in testIPOPTnorm
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testIPOPTrb (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 142, in testIPOPTrb
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testIPOPTrb2 (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 165, in testIPOPTrb2
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testIPOPTrbf (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 194, in testIPOPTrbf
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testIPOPTrhb (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 420, in testIPOPTrhb
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testIPOPTrhb2 (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 236, in testIPOPTrhb2
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testIPOPTrhb2_gen (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 300, in testIPOPTrhb2_gen
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testIPOPTrhb_gen (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 448, in testIPOPTrhb_gen
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testIPOPTrhb_gen_xnonfree (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 476, in testIPOPTrhb_gen_xnonfree
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testXfreeChange (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 735, in testXfreeChange
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: test_QP (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 877, in test_QP
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: test_QP2 (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 950, in test_QP2
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: test_QP2_unconvex (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 1013, in test_QP2_unconvex
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testactiveLBG (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 792, in testactiveLBG
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testactiveLBX (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 765, in testactiveLBX
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testactiveUBG (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 819, in testactiveUBG
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


======================================================================
ERROR: testactiveUBX (__main__.NLPtests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "nlp.py", line 846, in testactiveUBX
    solver.init()
  File "/home/casadibot/slaves/trunktesterbot/full/source/build/python/casadi/casadi.py", line 4519, in init
    return _casadi.SharedObject_init(self)
RuntimeError: The assertion "!isNull()" on line 105 of file "/home/casadibot/slaves/trunktesterbot/full/source/symbolic/shared_object.cpp" failed. 
(Hint for developers: CasadiOptions.setCatchErrorsPython(False) to obtain gdb stacktrace in python.)
Please notify the CasADi developers.


----------------------------------------------------------------------
Ran 32 tests in 0.285s

FAILED (errors=26)

==============================
16. vectortools.py
17. fx.py
18. ad.py
19. sx.py
20. mx_jacobian_sparsity.py
Ran 20 tests, 3 fails.
make: *** [unittests_py] Error 1

```
