This page reports on R packages that do and do not work with pqR, and describes a repository of packages known to work.

### A repository of packages that work with pqR

A collection of packages that are known to work (at least on a Linux system) with the current stable release of pqR is available from the ftp://price.utstat.utoronto.ca repository.  The base and recommended packages distributed with pqR are also known to work (they are not included in the repository).  Repositories for some specific versions of pqR can be obtained by appending the release date, as /YYYY-MM-DD, to the URL.

These packages pass all checks (including running vignettes) on an Ubuntu 12.04 system with a 64-bit Intel processor, except that a small number of packages can't complete some checks because they need other packages that are not in this repository, and a small number of checks fail for reasons known to be innocuous.  Also, some packages fail unless run in a UTF-8 or Latin-1 locale (not C/POSIX), some packages require software that is not installed by default with Ubuntu 12.04, and some packages may fail if an external URL cannot be found.

This collection was created starting with the complete set of CRAN packages as of 2012-06-25.  Packages were then eliminated if they were not suitable for Linux, or if their licence was unacceptable, or if they failed their checks with R-2.15.0 as well as with pqR (though sometimes a more recent version of the package that works was found), or if they required installation of Linux software not readily available with apt-get.  Also, some packages were added, or upgraded to more recent versions, in order to produce a collection of packages that all pass their checks if the entire set of packages is first installed from this repository.  Finally, a few packages from bioconductor.org were added, along with all the recently-released (as of Nov. 2014) CRAN packages that installed without error and passed their checks, plus some more recent packages from CRAN (Oct. 2015) that didn't have dependencies.

The list of packages in this repository is [[here|pqR-package-repository-contents]].  To use the repository when installing packages, simply include the argument repos="ftp://price.utstat.utoronto.ca" in the call of install.packages.  For example:

    install.packages ("ggplot2", repos="ftp://price.utstat.utoronto.ca")

### Packages that do not work with pqR

A few packages are known to fail with pqR-2015-09-14 because of incompatibilties of pqR with R-2.15.0. A few more packages do dubious things that don't work in pqR, but that happen to work in R-2.15.0, though it is clear that such things are not intended to work even in R-2.15.0. 

Of course, a number of packages state that they depend on a version of R later than 2.15.0, on which pqR is based. These have not been tested with pqR (though some might work, if their declared dependence is actually unnecessary).

Below, are some packages that do not work with pqR, or have problems on some platforms.  Of course, packages that depend on these packages will also not work with pqR.

likeLTD

> This package uses OpenMP, in some way that doesn't interact well with pqR's helper threads, so it
doesn't work when helper threads are used.

data.table - current version 1.9.2 and earlier versions.

> Version 1.8.10 and earlier versions of this package contained code that modified an object without first checking that it was unshared (ie, had NAMED of 0).  This happened to work in R-2.15.0, but not in pqR, and probably not in R-3.1.0.  Version 1.9.2 has eliminated some such object modifications, but apparently not all, since it also doesn't pass its tests with pqR-2014-06-19.

memisc

> The CRAN version of this package fails in pqR because it relies on the -> operator being automatically converted by the parser to the <- operator with operands swapped, which the new pqR parser doesn't do (-> is treated the same as other operators). The pqR repository has a modified version of memisc 0.96-9 that corrects this problem (with version number changed to 0.96-9.1).

pipeR

> Fails in pqR unless options(keep.parens=TRUE) is used because it relies on parentheses being preserved in expressions such as x %>>% (a ~ b), but by default pqR now deletes such parentheses (when they are needed to override precedence).

ltm - current version 1.0.0 and earlier versions.

> This package contains the code `diag(rep("-", x$nitems))`, which is intended to create a matrix of strings, and does in R-2.15.0, but which creates a numeric matrix with NA on the diagonal in R-3.1.0, and now also in pqR, as of pqR-2014-06-19.

Rcpp - version 0.9.10.

> This package works on Linux with gcc 4.6.3, with the Xcode 3.2.6 C compiler (gcc 4.2.1) on Mac OS X 10.6.8, and with gcc 4.7.3 (from macports.org) on Mac OS X 10.6.8 and OS X 10.9.4.  However, it does not work with the Xcode 5.1.1 C compiler (clang) on Mac OS X 10.9.4, apparently because Rcpp 0.9.10 contains C++ code that is not strictly legal, and is not accepted by that compiler.  This seems to have been fixed in a later version of Rcpp, but Rcpp 0.9.10 is the last version compatible with R-2.15.0, on which pqR is based, so a solution to this problem will have to wait for pqR to move to compatibility with a later R Core version.