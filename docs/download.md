# Download

## Sources

- Latest release [MOLGW 3.5](https://github.com/molgw/molgw/archive/v3.5.tar.gz)

- Browse the latest sources directly on github [![github](img/icon_github.png)](https://github.com/molgw/molgw)

- Clone **MOLGW** with `git`
```sh
git clone https://github.com/molgw/molgw.git molgw
```

## Compilation

### Compilers

Fortran2008 and C++ compilers are mandatory.

**MOLGW** is routinely tested with

- the GNU compiler suite: `gfortran` and `g++`
- the LLVM compiler suite: `flang` and `clang++` (Version ≥ 19)
- the Intel oneAPI compiler suite: `ifx` and `icpx`


### Libraries

**MOLGW** requires three external libraries:

- **BLAS/LAPACK** (mandatory) for linear algebra from [netlib.org](http://www.netlib.org) or better from the vendor of your specific machine.
For instance, for Intel processors, the highly efficient MKL library can be obtained for free

- **LIBCINT** (mandatory) for the Gaussian integrals evaluation: [Download page](https://github.com/sunqm/libcint/releases)
    - Recommended version: [6.2.1](https://github.com/sunqm/libcint/releases/tag/v6.2.1)
    - [QCINT](https://github.com/sunqm/qcint), the optimized version of LIBCINT, can be used instead

- **LIBXC** (mandatory) for the exchange-correlation approximation of DFT: [Download page](https://gitlab.com/libxc/libxc/-/releases)
    - Recommended version: [7.1.2](https://gitlab.com/libxc/libxc/-/releases/7.1.2)

two optional libraries to run in parallel:

- **MPI** (optional) for distributed calculations from [open MPI](http://www.open-mpi.org) for instance
- **SCALAPACK** (optional) for distributed linear algebra from [netlib.org](http://www.netlib.org) or better from the vendor of your specific machine.

and a few more optional libraries:

- **ELPA** (optional) for faster diagonalizations on CPU and GPU: [Download page](https://elpa.mpcdf.mpg.de/software/tarball-archive/ELPA_TARBALL_ARCHIVE.html)
- **sparse-ir** (optional) for the finite-temperature self-consistent GW and GF2: [Download page](https://github.com/SpM-lab/sparse-ir-rs/releases)
- **FFTW3** (optional) for the experimental periodic boundary conditions: [fftw.org](https://www.fftw.org)
- **HDF5** (optional) for the HDF5 output of some matrices: [hdfgroup.org](https://www.hdfgroup.org)


### Configuration

Libraries and compilers are all set up in a file named `my_machine.arch` that should be created or copied in the `molgw/` folder.

Examples of typical `my_machine.arch` are provided in the `config/` folder.


### Help needed for the compilation?

Please visit the [tutorial section](tuto_compilation.md).
