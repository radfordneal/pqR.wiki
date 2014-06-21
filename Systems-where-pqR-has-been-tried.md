This page will contain reports on which systems pqR has been tested on, including configuration options used, and whether all checks from "make check-all" were passed.

Failures of checks due to Latex or related software not being installed are ignored. (But pqR does pass these checks on systems with the appropriate software.)

Note that many combinations of configuration options are possible, not all of which have been tested on every system, but any that are known not to work are noted.

These reports are categorized below by operating system and processor type - Linux / Intel, Linux / Rasberry Pi, Mac OS / Intel, Solaris / SPARC, Windows / Intel.

The reports below are for pqR-2014-06-19.

More reports will be coming soon!

### Linux / Intel

Ubuntu 12.04.4, Intel X5680 processor (64-bit, 6 cores, 3.33GHz), gcc 4.6.3, gfortran 4.6.3, openMP 3.0.

> Tested and found to work (passes check-all) with helper threads, and without byte compiling of base and recommended packages.

> Configuration options:

    --disable-byte-compiled-packages \
    CFLAGS="-g -O2 -march=native -mtune=native -DENABLE_ISNAN_TRICK" \
    FFLAGS="-g -O2 -march=native -mtune=native" \
    FCFLAGS="-g -O2 -march=native -mtune=native"

> Tested and found to work (passes check-all) with deferred evaluation disabled (hence no helper threads, and no task merging), and with byte compiling of base and recommended packages.

> Configuration options:

    --disable-deferred-evaluation \
    CFLAGS="-g -O2 -march=native -mtune=native -DENABLE_ISNAN_TRICK" \
    FFLAGS="-g -O2 -march=native -mtune=native" \
    FCFLAGS="-g -O2 -march=native -mtune=native"

> Tested and found to work (passes check-all) as a shared library (as needed for RStudio), with helper threads, and without byte compiling of base and recommended packages.

> Configuration options:

    --disable-byte-compiled-packages \
    --enable-R-shlib \
    CFLAGS="-g -O2 -march=native -mtune=native -DENABLE_ISNAN_TRICK" \
    FFLAGS="-g -O2 -march=native -mtune=native" \
    FCFLAGS="-g -O2 -march=native -mtune=native"

### Linux / Raspberry Pi

### Mac OS X / Intel

### Solaris / SPARC

### Windows / Intel

People have reported success at building pqR for Microsoft Windows systems, but there could still be problems with some configurations.  Detailed reports are not yet included here.
