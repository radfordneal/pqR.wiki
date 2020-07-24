This page has information on how to use external BLAS or LAPACK libraries with pqR, including configuration options for doing this on various systems. Note that for matrix multiplication, pqR uses routines that are usually much faster than those R Core uses, and are often comparable in speed to optimized BLAS routines. When helper threads are enabled, the pqR matrix multiplication routines may use multiple cores. However, for some other operations (eg, finding eigenvectors) an optimized BLAS/LAPACK will be significantly faster than the built-in one.  

The configurations shown here are similar to some of those in the page on [systems where pqR has been tried](Systems-where-pqR-has-been-tried) (for which the BLAS and LAPACK routines distributed with pqR were used).  First, though, is some information that applies to all systems.

## General issues regarding BLAS and LAPACK

Optimized BLAS libraries provide speed improvements by using good algorithms, vector operations, and multiple cores. However, there can be issues with using multiple cores in BLAS operations while also using multiple cores for helper threads. Although a different LAPACK can also be used, this is not really recommended - compatibility problems are possible, and there is likely little or no speed advantage.

The BLAS routines used by pqR are by default dynamically linked, with the default location of the BLAS library being lib/libRblas.so (in the R home directory), and the default location of the LAPACK library being lib/libRlapack.so. It is possible (at least on Linux) to use a different BLAS or LAPACK by simply changing what these are, but it is more convenient to instead build pqR with a different library location.  This can be done using the `--with-blas` and `--with-lapack` options to the "configure" script.

If you use a different BLAS, and have enabled use of helper threads, you need to decide whether the BLAS routines can be called from a helper thread (or only from the master thread).  It is safe to use the BLAS routines distributed with pqR in helper threads, but this may not be true for some other BLAS packages, so by default, if pqR is configured to use a different BLAS, the BLAS routines are not called from helper threads.  If you are sure that the BLAS you will use is thread-safe, you can enable its use in helper threads by including the `BLAS_in_helpers=TRUE` option for "configure".  If this option is set to TRUE when pqR is configured, it can later be set to FALSE (and back) using the "options" function (but if configured as FALSE, it cannot later be changed).

Another issue is whether the BLAS routines correctly propagate NA, NaN, and Inf values.  For example, some BLAS routines may assume that multiplying anything by zero produces zero, which is not the desired behaviour when multiplying NA, NaN, or Inf by zero.  The BLAS distributed with pqR properly handles NA, NaN, and Inf, so can be used without problems, and this is also true of the C routines that pqR may also use for matrix multiplication. The option `mat_mult_with_BLAS` controls whether the BLAS matrix multiplication routines are used for the %\*% operator, or whether instead pqR's own C routines for matrix multiplication are used. See `help("%*%")` for details regarding this option, which allows for selective control of matrix-matrix, matrix-vector, and vector-vector multiplies. When the pqR BLAS is used, the default is to not use the BLAS routines for %*%, since the C routines faster, and allow pipelined operation (when helper threads are used).

When an advanced BLAS is used, it would typically be somewhat faster (at least for large matrices) to use the BLAS routines rather than pqR's C routines for %\*%. However, they might not correctly handle NA, NaN, and Inf.  The default when the `--with-blas` configuration option is used is to use the BLAS routines for %\*% only for large matrix-matrix multiplies (neither operand being a vector), and only if a preliminary check shows that the matrices do not contain NA or NaN values.  To change this to always use the BLAS, the `mat_mult_with_BLAS=TRUE` option can be used with "configure".  See `help("%*%")` for more details on this option.

## Ubuntu 14.04, 16.04, or 18.04 Linux, 64-bit Intel/AMD

On an Ubuntu Linux 64-bit Intel/AMD system, one can easily install three BLAS libraries:

  * A reference implementation, similar to that distributed with R Core versions of R. This version is slower than the BLAS distributed with pqR, so there is no reason to use it.

  * OpenBLAS, a currently-supported derivative of the Goto BLAS.  The version in the standard Ubuntu repository is multi-threaded, using pthreads. The number of threads used can be controlled by setting the OPENBLAS_NUM_THREADS environment variable.

  * Atlas, a BLAS implementation that is meant to be built for the particular processor used, but which is also available for Ubuntu as a pre-built generic version, which appears to use only one thread (though a custom build of Atlas can use multiple threads).  This generic, single-threaded Atlas BLAS is roughly twice as fast as pqR's BLAS, but is only about half as fast as OpenBLAS with OPENBLAS_NUM_THREADS=1.  So it seems that OpenBLAS should be preferred over Atlas (though this might not be so for a custom build of Atlas).

These libraries can be installed with the following commands:

    sudo apt install libblas3           # reference BLAS
    sudo apt install libopenblas-base   # openBLAS
    sudo apt install libatlas3-base     # ATLAS

To select which one will be used, issue the following command and then make a selection:

    sudo update-alternatives --config libblas.so.3

or possibly the following may be needed instead:

    sudo update-alternatives --config libblas.so-x86_64-linux-gnu

Below are the configuration options for using pqR with OpenBLAS or Atlas (or whatever other alternative BLAS has been selected) on an example of a 64-bit Ubuntu 16.04 system using gcc (clang can be used similarly).  See also the corresponding section in [systems where pqR has been tried](Systems-where-pqR-has-been-tried).

**Ubuntu 16.04.1 LTS, Dell Precision T1600 system with Intel E3-1225 processor (3.1 GHz, 64-bit, 4 cores, 4 threads total), 12 GBytes RAM.**

> Configuration options [pqR-2016-10-24]:

    --disable-byte-compiled-packages \
    --enable-R-shlib \
    --with-blas=/usr/lib/libblas.so.3 mat_mult_with_BLAS=TRUE \
    CFLAGS="-g -O3 -march=native -mtune=native -ffp-contract=off" \
    CXXFLAGS="-g -O3 -march=native -mtune=native -ffp-contract=off" \
    FFLAGS="-g -O3 -march=native -mtune=native -ffp-contract=off" \
    FCFLAGS="-g -O3 -march=native -mtune=native -ffp-contract=off"

It is not clear that OpenBLAS is thread safe (even when using only one thread itself), so the BLAS_in_helpers configuration option has been left to default to FALSE.  From testing, it seems that both OpenBLAS and Atlas handle NA, NaN, and Inf properly (though I can not find a documented guarantee of this), so mat_mult_with_BLAS has been set to TRUE.

The OpenBLAS documentation says that multithreaded OpenBLAS should not be combined with other multithreading, and that if OpenMP is used (it is used to implement helper threads), the version of OpenBLAS using OpenMP should be used, not the pthreads version provided by Ubuntu 16.04.  Nevertheless, testing would seem to indicate that it is safe to use OpenBLAS with more than one thread along with helper threads, and that performance is as good as would be expected if the number of OpenBLAS threads plus the number of helper threads is no more than the total number of cores available, overlap between parallel execution in helper threads and parallel operation of BLAS routines being sometimes observed.  But if the total number of threads exceeds the number of cores, performance may degrade.

## Fedora 24 Linux, 64-bit Intel/AMD

## Mac OS X / macOS, 64-bit Intel