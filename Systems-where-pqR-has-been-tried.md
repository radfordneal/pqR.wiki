This page contains reports on which systems pqR has been tested on, including configuration options used, and whether all checks from "make check-all" were passed.  

All the configurations below use the BLAS and LAPACK routines supplied with pqR. See [here](Using-an-external-BLAS-or-LAPACK-library-with-pqR) for information on configurations using external BLAS or LAPACK libraries.

Failures of checks due to Latex or related software not being installed are ignored. (But pqR does pass these checks on systems with the appropriate software.) Similarly, some systems did not have Tcl/Tk installed, but failure due to this is not noted below.  (Tcl/Tk does work with pqR on system where it is installed.) Note that it is normal to get some test output that indicates differences from the saved output being compared against, as long as it is not marked with "ERROR" or "FAILURE".  For example, tests of 32-bit builds will show differences in object sizes (in lines starting with "RPROFMEM").

See the pqR [installation instructions](http://pqR-project.org/INSTALL.txt) and pqR's [R-admin manual](http://pqR-project.org/R-admin.html) for information on configuration of pqR. Note that many combinations of configuration options are possible, not all of which have been tested on every system, but any combinations that are known not to work are noted.

Tests with "make check-all" can be run with helper threads (if they are enabled) by setting the R_HELPERS environment variable to the number of threads to use.

Note that pqR is not compatible with packages installed with other versions of R (unless perhaps they have only R code, and code called with .C or .Fortran, not with .Call or .External).  Packages used should be re-installed from source for pqR.  It may be best (at least initially) to run pqR from its build directory (just run \<build-dir\>/bin/R), with packages installed within that build directory, in order to avoid conflicts with previous installations.

These reports are categorized below by operating system and processor type:

* [[Linux / Intel or AMD|systems where pqr has been tried#linux--intel-or-amd]]

* [[Linux / ARM|systems where pqr has been tried#linux--arm]]

* [[Mac OS X / Intel|systems where pqr has been tried#mac-os-x--intel]]

* [[Solaris / SPARC|systems where pqr has been tried#solaris--sparc]]

* [[Microsoft Windows / Intel|systems where pqr has been tried#microsoft-windows--intel]]

The version of pqR used is noted for each report.  The reports are updated to refer to the current stable release as soon as possible, but some reports for previous releases may remain if they cannot be updated. 

### Linux / Intel or AMD

On Intel/AMD Linux systems, pqR would usually be compiled with gcc and gfortran, though on some systems clang can be used instead of gcc (though gfortran is still needed).  Recent versions of gcc support OpenMP, and hence can be used with helper threads enabled.  The proprietary Intel C and Fortran compilers (Intel Parallel Studio XE) can also be used, and support OpenMP.

RStudio can be used with pqR provided it is compiled with the --enable-R-shlib option.  If pqR is not installed as the system R, the environment variable RSTUDIO_WHICH_R must be set to the path to the "R" program for pqR when running "rstudio". The environment variable R_HELPERS may be set to the number of helper threads to use.

**Ubuntu 14.04.2, Gateway SX2185 system with AMD E1-2500 processor (1.4 GHz, 64-bit, 2 cores), 4 GBytes RAM.**

Compiled with gcc 4.8.2 (supports OpenMP 3.1) and gfortran 4.8.2.

> Works with helper threads and without byte compiling of base and recommended packages, building as a shared library (as needed for RStudio).  Tested by running "make check-all" with 0 helper threads and with 1 helper thread.  Confirmed as working with RStudio 0.99.464. 

> Configuration options [pqR-2015-07-08]:

    --disable-byte-compiled-packages \
    --enable-R-shlib \
    CFLAGS="-g -O2 -march=native -mtune=native" \
    CXXFLAGS="-g -O2 -march=native -mtune=native" \
    FFLAGS="-g -O3 -march=native -mtune=native" \
    FCFLAGS="-g -O3 -march=native -mtune=native"

> Works with helper threads disabled and with byte compiling of base and recommended packages. Tested by running "make check-all".

> Configuration options [pqR-2015-07-08]:

    --disable-helper-threads \
    CFLAGS="-g -O2 -march=native -mtune=native" \
    CXXFLAGS="-g -O2 -march=native -mtune=native" \
    FFLAGS="-g -O3 -march=native -mtune=native" \
    FCFLAGS="-g -O3 -march=native -mtune=native"

**Fedora 22, Zotac ZBOX C1520 nano, Intel i3 4020Y processor (1.5 GHz, 64-bit, 2 cores, each with 2 threads), 8 GBytes RAM.**

Compiled with gcc 5.1.1 (supports OpenMP 4.0) and gfortran 5.1.1.

> Works with helper threads enabled and no byte compiling of packages, with -O2 for C compilations and -O3 for Fortran compilations, building as a shared library (so it can be used with rstudio). Tested with "make check-all" when using 2 helper threads.  Confirmed as working with RStudio 0.99.447.

> Configuration options [pqR-2015-06-24]:

    --disable-byte-compiled-packages \
    --enable-R-shlib \
    CFLAGS="-g -O2 -march=native -mtune=native" \
    CXXFLAGS='-g -O2 -march=native -mtune=native' \
    FFLAGS="-g -O3 -march=native -mtune=native" \
    FCFLAGS="-g -O3 -march=native -mtune=native"


**Ubuntu 12.04.5, system with four AMD Opteron 6348 processors (64-bit, 12 cores each, 48 cores total), 64 GBytes RAM.**

Compiled with gcc 4.6.3 (supports OpenMP 3.0) and gfortran 4.6.3.  

> Works when compiled in the source directory with default values for all configurations options, hence with helper threads and byte compiling of base and recommended packages enabled.  (Tested by running "make check-all" with 0 helper threads and with 2 helper threads.)

> Configuration options [pqR-2014-11-16]:

    -- none --

Compiling in the source directory is not recommended, but was tested above.  (All other reports in this page used a separate build directory.) Letting all the configuration options default is also not recommended for this system, since somewhat better performance can be obtained by configuring as below.  

> Works with helper threads enabled and no byte compiling of packages, with -O3 for Fortran compilations.  (Tested with "make check-all" when using 0 helper threads, and when using 14 helper threads, which is the maximum that is sensible since pqR allows only 15 outstanding tasks, unless MAX_TASKS is changed in src/extra/helpers/helpers-app.h).

> Configuration options [pqR-2014-11-16]:

    --disable-byte-compiled-packages \
    CFLAGS='-g -O2 -march=native -mtune=native -DENABLE_ISNAN_TRICK' \
    CXXFLAGS='-g -O2 -march=native -mtune=native' \
    FFLAGS='-g -O3 -march=native -mtune=native' \
    FCFLAGS='-g -O3 -march=native -mtune=native'

**Ubuntu 12.04.5, Dell Precision T7500 system with Intel X5680 processor (3.33 GHz, 64-bit, 6 cores), 24 GBytes RAM.**

Compiled with gcc 4.6.4 (supports OpenMP 3.0) and gfortran 4.6.4.

> Works with helper threads and without byte compiling of base and recommended packages.  (Tested by running "make check-all" with 0, 1, and 4 helper threads.)

> Configuration options [pqR-2014-11-16]:

    --disable-byte-compiled-packages \
    CFLAGS="-g -O2 -march=native -mtune=native -DENABLE_ISNAN_TRICK" \
    CXXFLAGS="-g -O2 -march=native -mtune=native" \
    FFLAGS="-g -O2 -march=native -mtune=native" \
    FCFLAGS="-g -O2 -march=native -mtune=native"

**Red Hat Enterprise Linux Server 6.5, Dell PowerEdge R710 system with two Intel X5680 processors (3.33 GHz, 64-bit, 6 cores each, 12 cores total), 48 GBytes RAM.**

Compiled with gcc 4.4.7 (supports OpenMP 3.0) and gfortran 4.4.7.

> Works with helper threads and without byte compiling of base and recommended packages.  (Tested by running "make check-all" with 0 helper threads and with 3 helper threads.)

> Configuration options [pqR-2014-10-23]:

    --disable-byte-compiled-packages \
    CFLAGS="-g -O2 -march=native -mtune=native -DENABLE_ISNAN_TRICK" \
    CXXFLAGS='-g -O2 -march=native -mtune=native' \
    FFLAGS="-g -O2 -march=native -mtune=native" \
    FCFLAGS="-g -O2 -march=native -mtune=native"

> Works without helper threads and with byte compiling of base and recommended packages.  (Tested by running "make check-all".)

> Configuration options [pqR-2014-10-23]:

    --disable-helper-threads \
    CFLAGS="-g -O2 -march=native -mtune=native -DENABLE_ISNAN_TRICK" \
    CXXFLAGS='-g -O2 -march=native -mtune=native' \
    FFLAGS="-g -O2 -march=native -mtune=native" \
    FCFLAGS="-g -O2 -march=native -mtune=native"

**Ubuntu 12.04.5, Dell Precision 350 system with Pentium 4 processor (3.06 GHz, 32-bit, single core), 2 GBytes RAM.**

Compiled with gcc 4.6.3 and gfortran 4.6.3.

Helper threads were disabled, since this system has only a single core, so no benefit would be expected. Since this processor supports the SSE2 instructions, the compiler option to use them for floating point operations was specified, since this probably gives better performance.  (Note that using SSE2 instructions is the default for 64-bit processors, since all 64-bit processors have them.)

> Works with helper threads disabled (but task merging enabled) and without byte compiling of base and recommended packages.  

> Configuration options [pqR-2014-11-16]:

    --disable-helper-threads \
    --disable-byte-compiled-packages \
    CFLAGS='-g -O2 -march=native -mtune=native -mfpmath=sse -DENABLE_ISNAN_TRICK' \
    CXXFLAGS='-g -O2 -march=native -mtune=native -mfpmath=sse' \
    FFLAGS='-g -O3 -march=native -mtune=native -mfpmath=sse' \
    FCFLAGS='-g -O3 -march=native -mtune=native -mfpmath=sse'

> Works with helper threads disabled (but task merging enabled) and with byte compiling of base and recommended packages.

> Configuration options [pqR-2014-11-16]:

    --disable-helper-threads \
    CFLAGS='-g -O2 -march=native -mtune=native -mfpmath=sse -DENABLE_ISNAN_TRICK' \
    CXXFLAGS='-g -O2 -march=native -mtune=native -mfpmath=sse' \
    FFLAGS='-g -O3 -march=native -mtune=native -mfpmath=sse' \
    FCFLAGS='-g -O3 -march=native -mtune=native -mfpmath=sse'

**Ubuntu 12.04.5, Dell Precision 530 system with two Xeon processors (1.7 GHz, 32-bit, 1 core each, 2 cores total), 2 GBytes RAM.**

Compiled with gcc 4.6.3 and gfortran 4.6.3.

> Works with helper threads and without byte compiling of base and recommended packages. Since this processor supports the SSE2 instructions, the compiler option to use them for floating point operations was specified, since this probably gives better performance. (Tested by running "make check-all" with no helper threads and with 1 helper thread.)

> Configuration options [pqR-2014-09-30]:

    --disable-byte-compiled-packages \
    CFLAGS="-g -O2 -march=native -mtune=native -mfpmath=sse -DENABLE_ISNAN_TRICK" \
    FFLAGS="-g -O2 -march=native -mtune=native -mfpmath=sse" \
    FCFLAGS="-g -O2 -march=native -mtune=native -mfpmath=sse"

> Works when built as a shared library (as needed for RStudio), with helper threads, without byte compiling of base and recommended packages, and without use of the SSE2 instructions for floating point (the 387 FPU used instead). Using the 387 FPU is probably slower than using SSE2 instructions, but it does give consistent preference for NA over NaN when both are operands. (Tested by running "make check-all" with no helper threads and with 1 helper thread.)

> Configuration options [pqR-2014-09-30]:

    --disable-byte-compiled-packages \
    --enable-R-shlib \
    CFLAGS="-g -O2 -march=native -mtune=native -DENABLE_ISNAN_TRICK" \
    FFLAGS="-g -O2 -march=native -mtune=native" \
    FCFLAGS="-g -O2 -march=native -mtune=native"

> Works with the deferred evaluation framework disabled (hence no helper threads and no task merging) and without byte compiling of base and recommended packages, using the SSE2 instructions for floating point operations. Note that disabling deferred evaluation is NOT recommended, but this test shows it does work. (Tested by running "make check-all".)

> Configuration options [pqR-2014-09-30]:

    --disable-deferred-evaluation \
    CFLAGS="-g -O2 -march=native -mtune=native -mfpmath=sse -DENABLE_ISNAN_TRICK" \
    FFLAGS="-g -O2 -march=native -mtune=native -mfpmath=sse" \
    FCFLAGS="-g -O2 -march=native -mtune=native -mfpmath=sse"

**Ubuntu 12.04.4, Dell Optiplex GX200 system with Pentium III processor (1 GHz, 32-bit, single core), 1 GByte RAM.**

Compiled with gcc 4.6.3 and gfortran 4.6.3.

Helper threads were disabled, since this system has only a single core, so no benefit would be expected.

> Works (passes "make check-all") with helper threads disabled (but task merging enabled) and without byte compiling of base and recommended packages.  This processor does not support the SSE2 instructions, so the 387 FPU is used for floating point operations.

> Configuration options [pqR-2014-09-30]:

    --disable-helper-threads \
    --disable-byte-compiled-packages \
    CFLAGS='-g -O2 -march=native -mtune=native -DENABLE_ISNAN_TRICK' \
    FFLAGS='-g -O2 -march=native -mtune=native' \
    FCFLAGS='-g -O2 -march=native -mtune=native'

### Linux / ARM

On ARM Linux systems, gcc and gfortran appear to be the only options for compilers.  RStudio is not available (unless perhaps it can be installed from source, as at https://github.com/dashaub/ARM-RStudio).

**Debian/Trusty Linux, CuBox-i4Pro with ARMv7 Cortex-A9 i.MX6 processor (1 GHz, 32-bit, 4 cores), 2 GByte RAM.**

> Compiling with gcc 4.8.4 (supports OpenMP 3.1) and gfortran 4.8.4, works with helper threads enabled and without byte compiling of base and recommended packages.  Tested with "make check-all" with no helper threads and with 3 helper threads.

> Configuration options [pqR-2015-07-08]:

    --disable-byte-compiled-packages \
    CFLAGS="-g -O2" \
    CXXFLAGS="-g -O2" \
    FFLAGS="-g -O2" \
    FCFLAGS="-g -O2"

> Compiling with gcc 4.8.4 and gfortran 4.8.4, works with helper threads disabled and with byte compiling of base and recommended packages (tested with "make check-all").

> Configuration options [pqR-2015-07-08]:

    --disable-helper-threads \
    CFLAGS="-g -O2" \
    CXXFLAGS="-g -O2" \
    FFLAGS="-g -O2" \
    FCFLAGS="-g -O2"

**Rasbian Linux, Raspberry Pi Model B with ARMv6-compatible processor (700 MHz, 32-bit, single core), 512 MBytes RAM.**

Two compiler sets were tried: version 4.6.3 of gcc, g++, and gfortran, and version 4.8.2 of gcc, g++, and gfortran. (Earlier versions of pqR were found to work with version 4.7.2 of these compilers, but that version was not tried with the latest pqR release.)

Additional software was installed in addition to what comes with the Rasbian release, by running "apt-get install" for gfortran, libreadline-dev, xorg-dev, gcc-4.8, g++-4.8, and gfortran-4.8 (the last three are needed only if version 4.8.2 of the compilers is to be used).

Helper threads were disabled, since this system has only a single core, so no benefit would be expected.

There are errors (non-fatal, in the pqR version of the test scripts) when "xz" compression is attempted, due to lack of memory (error code 5).  These tests succeed if the size of the system swap file is increased from 100 to 300 MBytes by editing /etc/dphys-swapfile (and then rebooting).

> Compiling with gcc 4.6.3 and gfortran 4.6.3, works (passes "make check-all", apart from possible failure of "xz" compression) with helper threads disabled (but task merging enabled) and without byte compiling of base and recommended packages.

> Configuration options [pqR-2014-11-16]:

    --disable-helper-threads \
    --disable-byte-compiled-packages \
    CFLAGS="-g -O2" \
    CXXFLAGS="-g -O2" \
    FFLAGS="-g -O2" \
    FCFLAGS="-g -O2"

> Compiling with gcc 4.8.2 and gfortran 4.8.2, works (passes "make check-all") and without helper threads and without byte compiling of base and recommended packages.

> Configuration options [pqR-2014-11-16]:

    --disable-helper-threads \
    --disable-byte-compiled-packages \
    CC="gcc-4.8" CFLAGS="-g -O2" \
    CXX="g++-4.8" CXXFLAGS="-g -O2" \
    F77="gfortran-4.8" FFLAGS="-g -O2" \
    FC="gfortran-4.8" FCFLAGS="-g -O2"

> Compiling with gcc 4.8.2 and gfortran 4.8.2, works (passes "make check-all") without helper threads and with byte compiling of base and recommended packages.

> Configuration options [pqR-2014-11-16]:

    --disable-helper-threads \
    CC="gcc-4.8" CFLAGS="-g -O2" \
    CXX="g++-4.8" CXXFLAGS="-g -O2" \
    F77="gfortran-4.8" FFLAGS="-g -O2" \
    FC="gfortran-4.8" FCFLAGS="-g -O2"

On tests done with an earlier version of pqR (pqR-2014-06-19), both version 4.6.3 and version 4.7.2 of the compilers produced some numerical differences in examples from the "stats" package when -O2 was used (but not when -O was used). The difference could be seen in this code (slightly modified from the test):

    d <- density(faithful$eruptions, bw = "sj")
    fe <- sort(faithful$eruptions)
    dw <- density(unique(fe), weights = table(fe)/length(fe), bw = d$bw)
    summary(dw$y)

This error is not seen when -O2 is used with pqR-2014-11-16, though nothing aimed at addressing the problem was done. Possibly some change to pqR has had the unintended effect of bypassing a bug in gcc. However, if other anomalous results are encountered, re-building with -O rather than -O2 might be advised.

### Mac OS X / Intel

Tests on Macs are for pqR installed from source and run in a terminal window.  The Mac GUI has been reported to work if helper threads are disabled, but will require modifications to work with helper threads.  [RStudio](http://rstudio.com) works, but note that if you haven't installed pqR as your current version of R, you must start RStudio from a terminal window, with a command of the form

     RSTUDIO_WHICH_R=path-to-pqR-build-directory/bin/R /Applications/RStudio.app/Contents/MacOS/RStudio

Recent versions of the Apple C compiler produces a large number of warnings for "expression result unused" when compiling pqR, stemming from use of the expression "(0,(x))" in a macro. This is legal C code, used deliberately to ensure that any inappropriate use of some macros on the left side of an assignment statement will produce an error. These and other spurious warnings can be suppressed with suitable compiler options (see below).

Helper threads cannot be used when building with the Apple C compiler (for any version of Xcode as of July 2015), since these compilers do not support OpenMP, but other C compilers (eg, gcc 4.7) do support OpenMP, and can be used to build pqR with helper threads enabled.

**OS X 10.10.4 (Yosemite), Mac mini 3,1 (early 2009) with Intel Core 2 Duo processor (2.0 GHz, 64-bit, 2 cores), 4 GBytes RAM.**

Apple's Xcode 6.4 was installed. XQuartz 2.7.7 was installed. The gfortran-4.2.3 Fortran compiler was installed from http://cran.r-project.org/bin/macosx/tools/ (also available [here](http://pqR-project.org/gfortran-4.2.3.pkg)).

> Compiling with Apple LLVM version 6.1.0 (based on LLVM 3.6.0, called "gcc"), works (passes "make check-all") with helper threads disabled (but task merging enabled) and with byte compiling of base and recommended packages disabled.

> Configuration options [pqR-2015-07-08]:

    --disable-byte-compiled-packages \
    --disable-helper-threads \
    CFLAGS="-g -O3 -march=native -mtune=native -Wno-unused-value -Wno-logical-op-parentheses" \
    CXXFLAGS="-g -O3 -march=native -mtune=native" \
    OBJCFLAGS="-g -O3 -march=native -mtune=native" \
    FFLAGS="-O3 -m64 -mtune=native" \
    FCFLAGS="-O3 -m64 -mtune=native"

**OS X 10.10.3 (Yosemite), MacBook Pro 3,1 (mid/late 2007) with Intel Core 2 Duo processor (2.4 GHz, 64-bit, 2 cores), 4 GBytes RAM.**

Apple's Xcode 6.3.2 was installed. XQuartz 2.7.7 was installed. The gfortran-4.2.3 Fortran compiler was installed from http://cran.r-project.org/bin/macosx/tools/ (also available [here](http://pqR-project.org/gfortran-4.2.3.pkg)).

> Compiling with Apple LLVM version 6.1.0 (clang 3.6.0, called "gcc"), works (passes "make check-all") with helper threads disabled (but task merging enabled) and with byte compiling of base and recommended packages.

> Configuration options [pqR-2015-07-08]:

    --disable-helper-threads \
    CFLAGS="-g -O3 -march=native -mtune=native -Wno-unused-value -Wno-logical-op-parentheses" \
    CXXFLAGS="-g -O3 -march=native -mtune=native" \
    OBJCFLAGS="-g -O3 -march=native -mtune=native" \
    FFLAGS="-O3 -m64 -mtune=native" \
    FCFLAGS="-O3 -m64 -mtune=native"

**OS X 10.9.5 (Mavericks), Mac Pro 3,1 (early 2008) with two Intel E5462 processors (2.8 GHz, 64-bit, 4 cores each, 8 cores total), 32 GBytes RAM.**

Apple's Xcode 6.2 was installed. XQuartz 2.7.7 was installed.  

Two C compilers were tried - the Apple LLVM compiler supplied with Xcode, which does not allow for helper threads (lack of OpenMP support), and gcc 4.7 obtained from macports.org, which does allow for helper threads. 

> After installing the gfortran-4.2.3 Fortran compiler from http://cran.r-project.org/bin/macosx/tools/ (also available [here](http://pqR-project.org/gfortran-4.2.3.pkg)), compiling with Apple LLVM version 6.0 (clang-600.0.56, called "gcc") and gfortran 4.2.3 works (passes "make check-all") with helper threads disabled (but task merging enabled) and without byte compiling of base and recommended packages. 

> Configuration options [pqR-2014-11-16]:

    --disable-byte-compiled-packages \
    --disable-helper-threads \
    CFLAGS="-g -O2 -m64 -march=native -mtune=native -Wno-unused-value -Wno-logical-op-parentheses -DENABLE_ISNAN_TRICK" \
    CXXFLAGS="-g -O2 -m64 -march=native -mtune=native" \
    OBJCFLAGS="-g -O2 -m64 -march=native -mtune=native" \
    FFLAGS="-O3 -m64 -mtune=native" \
    FCFLAGS="-O3 -m64 -mtune=native"

> After installing gcc 4.7 and gfortran 4.7 from macports.org, compiling with gcc 4.7.3 (supports OpenMP 3.1) and gfortran 4.7.3 works with helper threads and without byte compiling of base and recommended packages. (Tested by running "make check-all" with no helper threads and with 7 helper threads.)

> Configuration options [pqR-2015-06-24]:

    --disable-byte-compiled-packages \
    CC="gcc-mp-4.7" \
    CXX="g++-mp-4.7 -L/opt/local/lib" \
    FC="gfortran-mp-4.7" \
    F77="gfortran-mp-4.7" \
    OBJC="gcc-mp-4.7" \
    CFLAGS="-g -O2 -m64 -march=native -mtune=native" \
    CXXFLAGS="-g -O2 -m64 -march=native -mtune=native -I/opt/local/include/gcc47/c++" \
    FCFLAGS="-g -O3 -m64 -march=native -mtune=native" \
    FFLAGS="-g -O3 -m64 -march=native -mtune=native" \
    OBJCFLAGS="-g -O2 -m64 -march=native -mtune=native" \
    CPPFLAGS="-I/usr/include" \
    LDFLAGS="-L/opt/local/lib" \
    R_XTRA_LIBS="/opt/local/lib/gcc47/gcc/x86_64-apple-darwin13/4.7.3/libgcc.a"

**OS X 10.6.8 (Snow Leopard), MacBookAir 3,1 (late 2010) with Intel Core 2 Duo processor (1.4 GHz, 64-bit, 2 cores), 2 GBytes RAM.**

All the builds below pass "make check-all" except for one error in reg-tests-1b, in which the following expression fails to produce an error (instead returning a match of length zero):

    regexpr("a{2-}", "")

The cause of this hasn't been investigated, but a guess would be that it relates to some 64-bit Snow Leopard system library.

One can build pqR without helper threads using the C compiler (gcc 4.2.1) from Apple's Xcode 3.2.6, and with the version of X11 distributed with Snow Leopard. The gfortran-4.2.3 Fortran compiler can be installed from http://cran.r-project.org/bin/macosx/tools/ (also available [here](http://pqR-project.org/gfortran-4.2.3.pkg)). 

> Compiling with gcc 4.2.1, works (passes "make check-all" except as noted above) with helper threads disabled (but task merging enabled) and with byte compiling of base and recommended packages.

> Configuration options [pqR-2014-11-16]:

    --disable-helper-threads \
    CFLAGS="-g -O2 -m64 -mtune=native -DENABLE_ISNAN_TRICK" \
    CXXFLAGS="-g -O2 -m64 -mtune=native" \
    OBJCFLAGS="-g -O2 -m64 -mtune=native" \
    FFLAGS="-O3 -m64 -mtune=native" \
    FCFLAGS="-O3 -m64 -mtune=native"

> Compiling with gcc 4.2.1, works (passes "make check-all" except as noted above) with helper threads disabled (but task merging enabled) and without byte compiling of base and recommended packages.

> Configuration options [pqR-2014-11-16]:

    --disable-byte-compiled-packages \
    --disable-helper-threads \
    CFLAGS="-g -O2 -m64 -mtune=native -DENABLE_ISNAN_TRICK" \
    CXXFLAGS="-g -O2 -m64 -mtune=native" \
    OBJCFLAGS="-g -O2 -m64 -mtune=native" \
    FFLAGS="-O3 -m64 -mtune=native" \
    FCFLAGS="-O3 -m64 -mtune=native"

One can build pqR with helper threads enabled using gcc 4.7 obtained from macports.org, from where one can also get gfortran 4.7.

> Compiling with gcc 4.7.3 (supports OpenMP 3.1) and gfortran 4.7.3, works with helper threads and without byte compiling of base and recommended packages. (Tested by running "make check-all" with 0 helper threads and with 1 helper thread.)

> Configuration options [pqR-2014-11-16]:

    --disable-byte-compiled-packages \
    CC="gcc-mp-4.7 -std=gnu99" \
    CXX="g++-mp-4.7 -L/opt/local/lib" \
    OBJC="gcc-mp-4.7" \
    F77="gfortran-mp-4.7" \
    FC="gfortran-mp-4.7" \
    CFLAGS="-g -O2 -m64 -march=native -mtune=native -DENABLE_ISNAN_TRICK" \
    CXXFLAGS="-g -O2 -m64 -march=native -mtune=native -I/opt/local/include/gcc47/c++" \
    OBJCFLAGS="-g -O2 -m64 -march=native -mtune=native" \
    CPPFLAGS="-I/usr/include" \
    FFLAGS="-g -O2 -m64 -march=native -mtune=native" \
    FCFLAGS="-g -O2 -m64 -march=native -mtune=native" \
    LDFLAGS="-L/opt/local/lib" \
    R_XTRA_LIBS="/opt/local/lib/gcc47/gcc/x86_64-apple-darwin10/4.7.3/libgcc.a"

**OS X 10.6.8 (Snow Leopard), Mac mini 1,1 (early 2006) with Intel Core Solo processor (1.5 GHz, 32-bit, 1 core), 2 GBytes RAM.**

Apple's Xcode 3.2.6 and XQuartz 2.3.6 were used (the old X11 that comes with Snow Leopard also works). The gcc 4.2.1 compiler supplied with Xcode was used, along with the gfortran-4.2.1 Fortran compiler from http://r.research.att.com/tools (also available [here](http://pqR-project.org/gfortran-42-5664.pkg)).

> Works (passes "make check-all") with helper threads disabled (but task merging enabled), with SSE2 instructions used for floating point operations, and without byte compiling of base and recommended packages.

> Configuration options [pqR-2014-11-16]:

    --disable-byte-compiled-packages \
    --disable-helper-threads \
    CFLAGS="-g -O2 -mtune=native -mfpmath=sse -DENABLE_ISNAN_TRICK" \
    CXXFLAGS="-g -O2 -mtune=native -mfpmath=sse" \
    FFLAGS="-g -O3 -mtune=native -mfpmath=sse" \
    FCFLAGS="-g -O3 -mtune=native -mfpmath=sse"

### Solaris / SPARC

The Oracle Solaris Studio compilers can be used to build pqR, in conjunction with some software (eg, the readline library) from www.opencsw.org.

The Oracle Solaris Studio compilers support OpenMP.  However, helper threads run continually even when they have nothing to do, a problem which I have so far not been able to solve by fiddling with the Solaris OpenMP options. Also, one test with 10 helper threads on a T5140 system resulted in the tests hanging up, with no progress made (though this was not repeatable).  Examination of the core file produced when terminating this test indicated that the problem was likely a resource starvation issue with the Oracle implementation of the OpenMP atomic read and write operations.  This problem is unlikely to arise except when many helper threads are running on an otherwise idle system.

Note that build time can be quite long, especially when helper threads are enabled, since compiling the merged-ops.c file can take several hours (on a T5140 system).

**Oracle Solaris 11.2, SPARC Enterprise T5140 with two UltraSPARC T2 Plus processors (1.2 GHz, 8 cores each, 8 threads per core, 128 threads total), 16 GBytes RAM.**

Installed Oracle Solaris Studio 12.4, which includes C and Fortran compilers (supporting OpenMP 4.0).

> Works in a 32-bit build with helper threads enabled and without byte compiling of base and recommended packages.  Tested using "make check-all" with 6 helper threads.  

> Configuration options [pqR-2015-07-08]:

    --disable-byte-compiled-packages \
    CC='cc -xc99' \
    CFLAGS='-g -O3 -xlibmil -xlibmieee -xtarget=native -I/opt/csw/include' \
    CXX='CC -library=stlport4' \
    CXXFLAGS='-g -O3 -xtarget=native' \
    FC=f95 \
    FCFLAGS='-g -O3 -xlibmil -xtarget=native' \
    F77=f95 \
    FFLAGS='-g -O3 -xtarget=native' \
    FCLIBS="-lfai -lfai2 -lfsu" \
    LDFLAGS="-L/opt/csw/lib -L/opt/solarisstudio12.4/lib"

> Works in a 64-bit build with helper threads enabled and without byte compiling of base and recommended packages.  Tested using "make check-all" with 6 helper threads.  

> Configuration options [pqR-2015-07-08]:

    --disable-byte-compiled-packages \
    CC='cc -xc99 -m64' \
    CFLAGS='-g -O3 -xlibmil -xlibmieee -xtarget=native -I/opt/csw/include' \
    CXX='CC -library=stlport4 -m64' \
    CXXFLAGS='-g -O3 -xtarget=native' \
    FC='f95 -m64' \
    FCFLAGS='-g -O3 -xlibmil -xtarget=native' \
    F77='f95 -m64' \
    FFLAGS='-g -O3 -xtarget=native' \
    FCLIBS="-lfai -lfai2 -lfsu" \
    LDFLAGS="-L/opt/csw/lib/sparcv9 -L/opt/solarisstudio12.4/lib/sparcv9"

> Works in a 32-bit build with helper threads disabled and with byte compiling of base and recommended packages.  Tested with "make check-all.

> Configuration options [pqR-2015-07-08]:

    --disable-helper-threads \
    CC='cc -xc99' \
    CFLAGS='-g -O3 -xlibmil -xlibmieee -xtarget=native -I/opt/csw/include' \
    CXX='CC -library=stlport4' \
    CXXFLAGS='-g -O3 -xtarget=native' \
    FC=f95 \
    FCFLAGS='-g -O3 -xlibmil -xtarget=native' \
    F77=f95 \
    FFLAGS='-g -O3 -xtarget=native' \
    FCLIBS="-lfai -lfai2 -lfsu" \
    LDFLAGS="-L/opt/csw/lib -L/opt/solarisstudio12.4/lib"

**SunOS 5.10, Sun Fire V880 with 8 UltraSPARC-III+ processors (1.2 GHz, 1 core each, 8 cores total), 24 GBytes RAM.**

Two C compilers were tried - gcc 3.4.3, which does not allow for helper threads (lack of OpenMP support), and the Solaris C compiler (cc), version 5.12, which does allow for helper threads (using OpenMP 3.1). The gcc configurations use the g77 Fortran 77 compiler, version 3.4.6; the Solaris C configurations used the Solaris f95 Fortran compiler, version 8.6.

For all configurations, tests from "make check-all" all passed, except for a strange syntax error after one test completes for the "parallel" package. This strange error also occurs with R-2.15.0, so it isn't related to changes for pqR.

> Compiling with gcc 3.4.3, works without helper threads and without byte compiling of base and recommended packages. 

> Configuration options [pqR-2014-06-19]:

    --disable-helper-threads \
    --disable-byte-compiled-packages \
    CC=gcc \
    CFLAGS='-g -O2' \
    FFLAGS='-g -O2' \
    FCFLAGS='-g -O2'

> Compiling with gcc 3.4.3, works without helper threads and with byte compiling of base and recommended packages. 

> Configuration options [pqR-2014-06-19]:

    --disable-helper-threads \
    CC=gcc \
    CFLAGS='-g -O2' \
    FFLAGS='-g -O2' \
    FCFLAGS='-g -O2'

> Compiling with cc, works with helper threads and without byte compiling of base and recommended packages. The -DASSUME_ATOMIC_READ_CHAR option is used to speed up operations with helper threads (the OpenMP implementation seems to unnecessarily perform a lock operation for atomic access to a byte). Tested by running "make check-all" with 0 helper threads and with 3 helper threads.  Note that although it works with helper threads, the threads run continually even when they have nothing to do, a problem which I have so far not been able to solve by fiddling with the Solaris OpenMP options.

> Configuration options [pqR-2014-06-19]:

    --disable-byte-compiled-packages \
    CC=cc \
    CFLAGS='-g -O3 -DASSUME_ATOMIC_READ_CHAR'

### Microsoft Windows / Intel

People have reported success at building pqR for Microsoft Windows systems, but there could still be problems with some configurations [pqR-2014-06-19].  Detailed reports are not yet included here.