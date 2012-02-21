The [source:trunk] was found BROKEN by [[trunktesterbot]]. The last checked revision was 2f04a91448eb4696812dcccbd2131d0cb76f3b31 -\> 727089320b1d8a0b2717975baa8812eebbfab08c. 
Here's the log file: 
```
== Testing started Tue, 21 Feb 2012 03:07:13 +0000 ==
make unittests_py in /test 
make unittests_oct in /test 
Error occured during 'make unittests_oct' in /test.
=== begin STDERR ===
make: *** [unittests_oct] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_oct.py octave
Running test in octave
01. test.m
stderr_trigger 'error' was raised.
In octave, test.m failed:
==============================
returncode:  1
GNU Octave, version 3.2.4
Copyright (C) 2009 John W. Eaton and others.
This is free software; see the source code for copying conditions.
There is ABSOLUTELY NO WARRANTY; not even for MERCHANTABILITY or
FITNESS FOR A PARTICULAR PURPOSE.  For details, type `warranty'.

Octave was configured for "x86_64-pc-linux-gnu".

Additional information about Octave is available at http://www.octave.org.

Please contribute if you find this software useful.
For more information, visit http://www.octave.org/help-wanted.html

Report bugs to <bug@octave.org> (but first, please read
http://www.octave.org/bugs.html to learn how to write a helpful report).

For information about changes from previous versions, type `news'.


error: /home/jg/programs/casadi/trunktester/testbed/test/../build/lib/casadi_interface.oct: undefined symbol: _ZN4metaISt6vectorIS0_IN6CasADi6MatrixINS1_2SXEEESaIS4_EESaIS6_EEE16expected_messageE
error: called from:
error:   /home/jg/programs/casadi/trunktester/testbed/test/../build/lib/casadi.m at line 1, column 0
error:   test.m at line 1, column 0

==============================
02. concat.m
stderr_trigger 'error' was raised.
In octave, concat.m failed:
==============================
returncode:  1
GNU Octave, version 3.2.4
Copyright (C) 2009 John W. Eaton and others.
This is free software; see the source code for copying conditions.
There is ABSOLUTELY NO WARRANTY; not even for MERCHANTABILITY or
FITNESS FOR A PARTICULAR PURPOSE.  For details, type `warranty'.

Octave was configured for "x86_64-pc-linux-gnu".

Additional information about Octave is available at http://www.octave.org.

Please contribute if you find this software useful.
For more information, visit http://www.octave.org/help-wanted.html

Report bugs to <bug@octave.org> (but first, please read
http://www.octave.org/bugs.html to learn how to write a helpful report).

For information about changes from previous versions, type `news'.


error: /home/jg/programs/casadi/trunktester/testbed/test/../build/lib/casadi_interface.oct: undefined symbol: _ZN4metaISt6vectorIS0_IN6CasADi6MatrixINS1_2SXEEESaIS4_EESaIS6_EEE16expected_messageE
error: called from:
error:   /home/jg/programs/casadi/trunktester/testbed/test/../build/lib/casadi.m at line 1, column 0
error:   concat.m at line 1, column 0

==============================
Ran 2 tests, 2 fails.
=== end STDOUT ===
make examples_indoc_py in /test 
make examples_indoc_oct in /test 
Error occured during 'make examples_indoc_oct' in /test.
=== begin STDERR ===
make: *** [examples_indoc_oct] Error 1
=== end STDERR ===
=== begin STDOUT ===
python internal/test_oct.py '../documentation/examples'
Running test in ../documentation/examples
01. SXFunction_constr_oct.m
stderr_trigger 'error' was raised.
In ../documentation/examples/SX, SXFunction_constr_oct.m failed:
==============================
returncode:  1
GNU Octave, version 3.2.4
Copyright (C) 2009 John W. Eaton and others.
This is free software; see the source code for copying conditions.
There is ABSOLUTELY NO WARRANTY; not even for MERCHANTABILITY or
FITNESS FOR A PARTICULAR PURPOSE.  For details, type `warranty'.

Octave was configured for "x86_64-pc-linux-gnu".

Additional information about Octave is available at http://www.octave.org.

Please contribute if you find this software useful.
For more information, visit http://www.octave.org/help-wanted.html

Report bugs to <bug@octave.org> (but first, please read
http://www.octave.org/bugs.html to learn how to write a helpful report).

For information about changes from previous versions, type `news'.


error: /home/jg/programs/casadi/trunktester/testbed/test/../build/lib/casadi_interface.oct: undefined symbol: _ZN4metaISt6vectorIS0_IN6CasADi6MatrixINS1_2SXEEESaIS4_EESaIS6_EEE16expected_messageE
error: called from:
error:   /home/jg/programs/casadi/trunktester/testbed/test/../build/lib/casadi.m at line 1, column 0
error:   SXFunction_constr_oct.m at line 2, column -1

==============================
Ran 1 tests, 1 fails.
=== end STDOUT ===
make examples_indoc_cpp in /test 
make tutorials in /test 
make examples_code_py in /test 
make examples_code_cpp in /test 
== Testing ended Tue, 21 Feb 2012 04:27:33 +0000 ==

