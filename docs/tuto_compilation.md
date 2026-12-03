# Compilation

**MOLGW** needs the following compilers:

- Fortran 2008
- C++

**MOLGW** is routinely tested with `gfortran`/`g++` and `flang`/`clang++` (version 19). Intel `ifx`/`icpx` is also supported.

To be fully operational, **MOLGW** needs the following libraries:

- LIBCINT for the Gaussian integrals $(\alpha\beta| \frac{1}{|\mathbf{r}-\mathbf{r'}|} | P )$ for instance
- LIBXC  for the DFT approximate functionals: $E_{xc}(\rho(\mathbf{r}))$
- BLAS/LAPACK for the linear algebra (matrix multiplication/inversion/diagonalization)

To run in parallel on several nodes:

- MPI and SCALAPACK for distributed calculations

Optional libraries:

- ELPA for faster diagonalizations on CPU and GPU
- sparse-ir for the finite-temperature self-consistent GW and GF2 (`postscf='SCGW'` or `postscf='SCGF2'`)
- FFTW3 for the fast Fourier transforms used in the (experimental) periodic boundary conditions
- HDF5 for the HDF5 output of some matrices


## Standard route

### Get the compilers

A HPC machine already has the needed compilers.

On a Linux distribution, install them with the package manager.

For Ubuntu, issue
```sh
sudo apt-get install -y gcc gfortran g++ python3-pytest
```
or for Fedora, CentOs, RedHat, issue
```sh
sudo dnf install gcc gcc-gfortran gcc-c++ python3-pytest
```

### Compiling LIBXC

Obtain the latest LIBXC version, compile and install
```sh
wget https://gitlab.com/libxc/libxc/-/archive/7.1.2/libxc-7.1.2.tar.bz2
tar xf libxc-7.1.2.tar.bz2 && cd libxc-7.1.2

cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_COMPILER=gcc -DCMAKE_Fortran_COMPILER=gfortran

cmake --build build -j
cmake --install build --prefix ${HOME}/opt/libxc-7.1.2
```

On up-to-date Linux distributions, you may obtain the package from the package manager.

For Ubuntu, issue
```sh
sudo apt-get install libxc-dev
```
or for Fedora, CentOs, RedHat, issue
```sh
sudo dnf install libxc-devel
```

### Compiling LIBCINT

LIBCINT is the library that evaluates the Gaussian integrals in **MOLGW**.

Here is a compilation example:
```sh
wget https://github.com/sunqm/libcint/archive/refs/tags/v6.2.1.tar.gz
tar xf v6.2.1.tar.gz && cd libcint-6.2.1

cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_COMPILER=gcc \
  -DWITH_RANGE_COULOMB=1

cmake --build build -j
cmake --install build --prefix ${HOME}/opt/libcint-6.2.1
```

We advise to compile your own version of LIBCINT, because the ones obtained from package managers (`apt-get`, `dnf`, etc.) may not
have the necessary options.

`-DWITH_RANGE_COULOMB=1` is necessary for $\mathrm{erf}(r)/r$ integrals in range-separated hybrids.
Option `-DPYPZPX=1` used to be necessary, but today **MOLGW** supports both p-orbital orderings.

`LIBCINT_ROOT` assumes the library is installed in `lib64/`. If it lands in `lib/` instead (e.g. on Ubuntu), set the linking explicitly:
```sh
LIBCINT=-L${HOME}/opt/libcint-6.2.1/lib -lcint -Wl,-rpath,${HOME}/opt/libcint-6.2.1/lib
```

[QCINT](https://github.com/sunqm/qcint) is an optimized version of LIBCINT for modern x86-64 processors (AVX instructions).
It has the same interface as LIBCINT: it is compiled in the very same way and **MOLGW** can be linked against it without any change.


### Getting BLAS, LAPACK, and SCALAPACK

For a quick test, it is possible to obtain these libraries from the Linux package manager.
For Ubuntu,
```sh
sudo apt-get install -y libblas-dev liblapack-dev
```

But we strongly advise to use better libraries, such as Intel MKL, which provides BLAS, LAPACK, and SCALAPACK:
For Ubuntu,
```sh
sudo apt-get install -y intel-mkl
```


### Compiling ELPA (optional)

[ELPA](https://elpa.mpcdf.mpg.de/) provides fast parallel diagonalizations on CPU and on NVIDIA GPU.
It is used in place of SCALAPACK diagonalizations, hence it requires a parallel MPI/SCALAPACK build of **MOLGW**.
ELPA 2017 or later is required.

Here is an example with gfortran, OpenMPI, and MKL:
```sh
wget https://elpa.mpcdf.mpg.de/software/tarball-archive/Releases/2026.02.002/elpa-2026.02.002.tar.gz
tar xf elpa-2026.02.002.tar.gz && cd elpa-2026.02.002
mkdir build && cd build
../configure --prefix=${HOME}/opt/elpa-2026.02.002 --enable-openmp --enable-avx512-kernels \
  FC=mpifort CC=mpicc CXX=mpicxx FCFLAGS="-O3 -march=native" CFLAGS="-O3 -march=native" CXXFLAGS="-O3 -march=native" \
  SCALAPACK_LDFLAGS="-L${MKLROOT}/lib/intel64 -lmkl_scalapack_lp64 -lmkl_gf_lp64 -lmkl_gnu_thread -lmkl_core -lmkl_blacs_openmpi_lp64 -lpthread -lm -ldl" \
  SCALAPACK_FCFLAGS="-I${MKLROOT}/include/intel64/lp64"
make -j && make install
```
If the processor does not support AVX-512, replace `--enable-avx512-kernels` with `--disable-avx512-kernels`.
For NVIDIA GPU, add `--enable-nvidia-gpu-kernels --with-NVIDIA-GPU-compute-capability=sm_80` (adapt the compute capability to your GPU).

In `my_machine.arch`, add the `-DHAVE_ELPA` flag to `CPPFLAGS` and set the linking (`ELPA`) and the Fortran module path (`ELPA_INCS`):
```sh
ELPA_ROOT=${HOME}/opt/elpa-2026.02.002
ELPA_INCS=-I${ELPA_ROOT}/include/elpa_openmp-2026.02.002/modules
ELPA= -L${ELPA_ROOT}/lib -lelpa_openmp -Wl,-rpath,${ELPA_ROOT}/lib
```

ELPA is then selected at run time with the input variables `scf_diago_flavor` and `postscf_diago_flavor`:
`'L'` for the ELPA 2-stage CPU routine and `'G'` for the ELPA 1-stage GPU routine.


### Compiling sparse-ir (optional)

[sparse-ir](https://github.com/SpM-lab/sparse-ir-rs) provides the intermediate-representation basis
used by the finite-temperature self-consistent GW and GF2 (`postscf='SCGW'` or `postscf='SCGF2'`).
Without it, **MOLGW** compiles normally, but these two methods are not available.

sparse-ir is written in Rust and requires Rust 1.96 or later.
Install the Rust toolchain (`cargo`) with the package manager (`sudo dnf install cargo` or `sudo apt-get install cargo`)
if it is recent enough, or else with
```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Then compile the C API of sparse-ir (latest version 0.16.1):
```sh
git clone --branch v0.16.1 https://github.com/SpM-lab/sparse-ir-rs.git ${HOME}/opt/sparse-ir-rs-0.16.1
cd ${HOME}/opt/sparse-ir-rs-0.16.1/sparse-ir-capi && cargo build --release
```
This produces `libsparse_ir_capi.so` in `${HOME}/opt/sparse-ir-rs-0.16.1/target/release/`.

In `my_machine.arch`, add the `-DHAVE_SPARSE_IR` flag to `CPPFLAGS` and point to the sparse-ir folder:
```sh
SPARSEIR_ROOT=${HOME}/opt/sparse-ir-rs-0.16.1
```


### FFTW3 (optional)

FFTW3 is only needed for the *experimental* periodic boundary conditions.
Add `-DHAVE_FFTW3` to `CPPFLAGS` and set `FFTW3_ROOT` (or explicitly `FFTW3` and `FFTW3_INCS`).
With MKL, the FFTW3 interface is already included in the MKL libraries and one only needs
```sh
FFTW3_INCS=-I${MKLROOT}/include/fftw
```


### HDF5 (optional)

HDF5 must be compiled with the Fortran interface (`--enable-fortran` option of `configure`).
Add `-DHAVE_HDF5` to `CPPFLAGS` and set `HDF5_ROOT` (or explicitly `HDF5` and `HDF5_INCS`).
More details in `~molgw/HDF5_INSTALL.md`.


### Configuring and compiling MOLGW

Libraries and compilers are all set up in a file named `my_machine.arch` that should be created or copied in the `~molgw/` folder.

Examples of typical `my_machine.arch` are provided in the `~molgw/config/` folder.
```sh
cd /path/to/molgw/
cp config/my_machine_gfortran_mpi_mkl.arch my_machine.arch
make -j
```

The executable will be created as `~molgw/molgw`.

The installation can then be checked with the test suite:
```sh
make test
```

Most often, the `my_machine.arch` file needs editing.
Here is an example for gfortran with MKL, MPI, and OPENMP.
```sh
OPENMP= -fopenmp

CPPFLAGS=-DHAVE_MPI -DHAVE_SCALAPACK -DHAVE_MKL

FC=mpifort
FCFLAGS= -O2 -cpp

CXX=g++
CXXFLAGS= -O2

LAPACK=  -L${MKLROOT}/lib/intel64 -Wl,--no-as-needed -lmkl_gf_lp64 -lmkl_gnu_thread -lmkl_core -lpthread -lm -ldl
SCALAPACK= -L${MKLROOT}/lib/intel64 -lmkl_scalapack_lp64 -lmkl_gf_lp64 -lmkl_gnu_thread -lmkl_core -lmkl_blacs_openmpi_lp64 -lpthread -lm

LIBXC_ROOT=${HOME}/opt/libxc-7.1.2/

LIBCINT_ROOT=${HOME}/opt/libcint-6.2.1/
```

The most tricky lines are the [MKL linking](https://www.intel.com/content/www/us/en/developer/tools/oneapi/onemkl-link-line-advisor.html).
Another way to obtain them:
```sh
${MKLROOT}/bin/intel64/mkl_link_tool -libs  --compiler=gnu_f --linking=dynamic --openmp=gomp --cluster_library=scalapack --mpi=openmpi
```

## Spack

[Spack](https://spack.io/) is a handy scientific package manager.
It is an easy way to obtain all the libraries needed by **MOLGW**.

### Install spack

If you do not have Spack yet, then install it with
```sh
git clone https://github.com/spack/spack.git spack
. spack/share/spack/setup-env.sh  # or better add this line in the ~/.bashrc
spack compilers
```

### Install libraries

Then compiling the libraries should be a piece of cake:
```sh
spack install openmpi                  # MPI
spack install intel-oneapi-mkl         # BLAS/LAPACK/SCALAPACK
spack install libxc                    # LIBXC
spack install libcint +coulomb_erf     # LIBCINT with range-separated integrals
spack install elpa +openmp             # ELPA (optional)
spack install hdf5 +fortran            # HDF5 (optional)
```
Then, load the libraries:
```sh
spack load openmpi intel-oneapi-mkl libxc libcint elpa
```

At this stage, the environment should be ready. Test it for instance with
```sh
echo $MKLROOT
spack location -i libcint
```

With this, edit the file `molgw/my_machine.arch`:
```sh
OPENMP= -fopenmp

CPPFLAGS=-DHAVE_MPI -DHAVE_SCALAPACK -DHAVE_MKL

FC=mpifort
FCFLAGS= -O2 -cpp

CXX=g++
CXXFLAGS= -O2

LAPACK=  -L${MKLROOT}/lib/intel64 -Wl,--no-as-needed -lmkl_gf_lp64 -lmkl_gnu_thread -lmkl_core -lpthread -lm -ldl
SCALAPACK= -L${MKLROOT}/lib/intel64 -lmkl_scalapack_lp64 -lmkl_gf_lp64 -lmkl_gnu_thread -lmkl_core -lmkl_blacs_openmpi_lp64 -lpthread -lm

LIBXC_ROOT=$(shell spack location -i libxc)
LIBCINT_ROOT=$(shell spack location -i libcint)
```

This simple example creates a fully operational version of **MOLGW** with OPENMP and MPI/SCALAPACK enabled.

Again, the most difficult lines are the linking to MKL.
