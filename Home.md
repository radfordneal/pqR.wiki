This wiki will contain information about pqR that may change rapidly, such as on what systems pqR is known to build correctly or incorrectly, and which packages have known problems with pqR.

See <http://radfordneal.github.io/pqR> for general information, including the compressed tar file you can download to install pqR.  See <http://github.com/radfordneal/pqR/issues> for bug reports and their current status.

The latest release is now pqR-2013-12-29.  However, except as noted, the reports below are for the previous version of 2013-07-22.  There will gradually be updates for the new version. 

### Systems where pqR has been tested and works (with options used).#

Ubuntu 12.04 Linux, Intel X5680 processor (6 cores), gcc 4.6.3, gfortran 4.6.3, openMP 3.0.
> Tested and found to work (passes check-all) with and without helper threads,
> in 64-bit mode, and in 32-bit mode on a 64-bit system.

> Configured with: CFLAGS='-g -O2 -march=native -mtune=native -DENABLE_ISNAN_TRICK'

Ubuntu 13.04 Linux, Intel E31225 processor (4 cores), gcc 4.7.3, gfortran 4.7.3, openMP 3.1.
> Tested and found to work (passes check-all) with and without helper threads,
> on a 32-bit system.

> Configured with: CFLAGS='-g -O2 -march=native -mtune=native -mfpmath=sse -DENABLE_ISNAN_TRICK'

Red Hat Linux, 2 Intel X5680 processors (6 cores each), gcc 4.4.7, gfortran 4.4.7, openMP 3.0.
> Tested and found to work (passes check-all) with and without helper threads,
> in 64-bit mode.

> Configured with: CFLAGS='-g -O2 -march=native -mtune=native -DENABLE_ISNAN_TRICK'

Solaris 10, 8 ultraSPARC III processors, gcc 3.4.6, gfortran 3.4.3, no openMP.
> Tested and found to work (passes check-all) without helper threads,
> in 32-bit mode.  The "digest" package doesn't work without the ENDIAN defs
> below.

> Configured with: CFLAGS='-g -O2 -DLITTLE_ENDIAN=1234 -DBIG_ENDIAN=4321 -DBYTE_ORDER=BIG_ENDIAN'

Solaris 10, 8 ultraSPARC III processors, cc, f95, openMP 3.1.
> Tested and found to work (passes check-all) with and without helper threads, 
> in 32-bit mode.  However, the helper threads constantly consume processor time
> (spin waiting?), which doesn't seem correctable by setting OpenMP options.  The 
> "digest" package doesn't work without the ENDIAN defs below.

> Configured with: CFLAGS='-g -O -DASSUME_ATOMIC_READ_CHAR -DLITTLE_ENDIAN=1234 -DBIG_ENDIAN=4321  
> -DBYTE_ORDER=BIG_ENDIAN'

Ubuntu 12.04 Linux, Intel Core Solo processor (in an old Mac Mini), gcc 4.6.3, gfortran 4.6.3.
> Tested and found to work (passes check-all) without helper threads (single-core system),

> Configured with default options, except for R_PAPERSIZE and --disable-helper-threads.

Ubuntu Linux 2.6.15, Intel Pentium 4 processor, gcc 4.0.3, gfortran 4.0.3, no openMP.
> Tested and found to work (passes check-all) without helper threads (single-core 
> system).

> Configured with: CFLAGS='-g -O2 -DENABLE_ISNAN_TRICK'

### Systems where pqR has been tested and sort of works.#

Rasbian Linux, ARM v6 processor, gcc 4.6.3, gfortran 4.6.3.  (The Raspberry Pi model B)
> Tested and found to mostly work without helper threads (single core system).  However, 
> some numerical results are wrong, sometimes non-deterministically (eg, sometimes with fft).

> Configured with: CFLAGS="-g -O2"

> Configuring with -O1 improves the results, but there are still some differences found
> with "make check-all".  The gcc documentation mentions a bug corrected in gcc 4.7.2 that may
> explain some or all of this. 

### Packages with known problems.#

Rcpp and RcppArmadillo 
> The latest versions will not install because they depend on R-2.15.1 or later.
> Rcpp 0.9.10 and RcppArmadillo 0.3.2.0 install without error.

data.table (both latest version, 1.8.8, and an earlier version, 1.7.10)
> Installs and does its examples OK, but fails one of its tests, in a
> way that indicates some substantial corruption of objects.  This package
> makes extensive use of C code that manipulates details of the internal 
> structures of objects.  The problem could be a bug in pqR, a bug in 
> data.table that manages to be innocuous in R-2.15.0, or a use by data.table
> of some non-API property of R-2.15.0 that is different in pqR.

coin (version 1.0-22) - NOW FIXED in pqR-2013-12-29.
> Installs OK, but fails the regtest_2sample test. Also produces some differences
> compared to the saved output in the package.  Many of these differences are also
> produced when this package is run in R-2.15.0, but the tests don't fail.  Further
> investigation is required to see what might be going on.

msm
> I'VE BEEN UNABLE TO REPRODUCE THIS RECENTLY.  Perhaps it was due to a buggy version of some package 
> it uses, which has now been fixed.  Past report below...
>
> This package installs OK but fails when checked. Version 1.2 of msm leads to a segmentation
> fault.  Version 1.1.1 leads to numerical results that differ from what is expected.  This
> package has parts written in C, so it's possible that the problem is a bug in msm leading to 
> an out-of-bounds store to memory.  The bad behaviour is the same in R-2.15.0, when it's compiled 
> in the same way as pqR, so it seems that this isn't a problem introduced in pqR.