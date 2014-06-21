This wiki contains information about pqR that may change rapidly. See <http://pqR-project.org> for general information, including the compressed tar file you can download to install pqR.  See <http://github.com/radfordneal/pqR/issues> for bug reports and their current status.

  * [[Systems on which pqR does or does not work|Systems-where-pqR-has-been-tried]].

    Includes configuration options required for various systems.

  * [[Packages that do or do not work with pqR|Packages-tested-with-pqR]].

    Includes information on a repository of packages known to work with pqR.

The latest release is now pqR-2014-06-19.  However, except as noted, the reports below are for the previous version of 2013-07-22.  There will be updates for the new version soon.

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
