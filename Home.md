This wiki will contain information about pqR that may change rapidly, such as on what systems pqR is known to build correctly or incorrectly, and which packages have known problems with pqR.

See the [main pqR page](radfordneal.github.io/pqR) for general information, including the compressed tar file to download to install pqR.  See <github.com/radfordneal/pqR/issues> for current bug reports and status.

## Systems where pqR has been tested.#

Ubuntu 12.04 Linux, Intel processors, gcc 4.6.3, gfortran 4.6.3, openMP 3.0.
> Tested and found to work with and without helper threads,
> in 64-bit mode, and 32-bit mode on a 64-bit system.

Ubuntu 13.04 Linux, Intel processor, gcc 4.7.3, gfortran 4.7.3, openMP 3.1.
> Tested and found to work with and without helper threads,
> on a 32-bit system.

Solaris 10, ultraSPARC III processors, gcc 3.4.6, gfortran 3.4.3.
> Tested and found to work without helper threads (no openMP support),
> in 32-bit mode.

Solaris 10, ultraSPARC III processors, cc, f95, openMP 3.1.
> Tested and found to work with and without helper threads, 
> in 32-bit mode.

## Packages with known problems.#

data.table (both latest version, 1.8.8, and an earlier version, 1.7.10)
> Installs and does it's examples OK, but fails one of its tests, in a
> way that indicates some substantial corruption of objects.  This package
> makes extensive use of C code that manipulates details of the internal 
> structures of objects.  The problem could be a bug in pqR, a bug in 
> data.table that manages to be innocuous in R-2.15.0, or a use by data.table
> of some non-API property of R-2.15.0 that is different in pqR.
