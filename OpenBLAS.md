### Build OpenBLAS from source on Linux

Building OpenBLAS from source should be quite easy on Linux. This has been tested on Ubuntu and Raspbian.

```
sudo apt-get install liblapack-dev
sudo apt-get install gfortran
[....]
git clone https://github.com/xianyi/OpenBLAS
cd OpenBLAS
mkdir install
make
make PREFIX=<path_to_OpenBLAS>/install install
```

OpenBLAS should automatically detect on which platform it is running, and set the correct compiler flags. It should not be needed to manually set the target.

To detect OpenBLAS from ViSP, set the following environment variable:
```
export OpenBLAS_HOME=<path_to_OpenBLAS>/install
```

See also:
- [OpenBLAS/wiki/Faq](https://github.com/OpenMathLib/OpenBLAS/wiki/Faq)

### update-alternatives
- [Handle different versions of BLAS and LAPACK](https://wiki.debian.org/DebianScience/LinearAlgebraLibraries)

### Other references
- [Intel MKL](https://www.intel.com/content/www/us/en/developer/tools/oneapi/onemkl-documentation.html)
- [Improving R Perfomance by installing optimized BLAS/LAPACK libraries](https://csantill.github.io/RPerformanceWBLAS/)