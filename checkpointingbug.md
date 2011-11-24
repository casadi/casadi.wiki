From the sundials changelog:

```
Changes in v2.5.0
... in CVodeB, while searching for the current check point, the solver was sometimes reaching outside the integration interval resulting in a segmentation fault. 
```

Alan Hindmarsh suggested, in a mail to the Sundials mailing list (2011-11-23), the following solution:
```
Hello CVODES users-

Errors in the CVODES solver, when used for Adjoint Sensitivity Analysis,
have been identified.  Specifically, in the function CVodeB, the logic
for picking the first relevant checkpoint, and the logic for deciding when
to call CVode within the second checkpoint loop, both have flaws.  In
addition, the use of roundoff quantities in the various tests contributes
to these errors, and can be eliminated.  These errors have caused seg faults
to occur in some cases, which have been reported (thanks, V. Stathopoulos).

The essential fixes to these errors are contained in the following two sets
of patches.  A few others have been made for robustness, but are not
essential.  If you use CVODES for ASA, please make these fixes. An
analogous set of fixes will be made in IDAS and announced later.

-Alan H


Patches to CVODES
--------------------------

A. Patch to file cvodes.c

After line 3039 (in function CVode), which reads
nstloc++
add the following lines:
  /* If tstop is set and was reached, reset tn = tstop */
if ( tstopset ) {
troundoff = FUZZ_FACTOR*uround*(ABS(tn) + ABS(h));
if ( ABS(tn - tstop) <= troundoff) tn = tstop;
  }


B. Patches to file cvodea.c

1. In line 1363, change troundoff to ZERO, so as to read:
if ( sign*(tBn-t0_) > ZERO ) {

2. After line 1366 (first test to reset gotCheckpoint), add the lines:
if ( (itaskB==CV_NORMAL) && (tBn == t0_) && (sign*(tBout-t0_) >= ZERO) ) {
gotCheckpoint = TRUE;
break;
  }

3. Replace lines 1405-1406, which read:
if ( sign * (tBn - t0_)   < troundoff ) isActive = FALSE;
if ( sign * (tBn - tBout) < troundoff ) isActive = FALSE;
with the lines:
if ( (tBn == t0_) && (sign*(tBout-t0_) < ZERO ) ) isActive = FALSE;
if ( (tBn == t0_) && (itaskB==CV_ONE_STEP) ) isActive = FALSE;
if ( sign * (tBn - t0_) < ZERO ) isActive = FALSE;
```
