*  DFT-FE and its dependencies requires GNU and NVCC compilers as well as as MPI library
```   
   module load PrgEnv-gnu
   module load cudatoolkit
   module unload cray-libsci/21.08.1.2 (we find openblas to be more faster)
   module load cmake
   module load nccl (optional)
```


* Install alglib, libxc, spglib and p4est using the typical route (cf. [manual-develop](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2FdftfeDevelopers%2Fdftfe%2Fraw%2Fmanual%2Fmanual-develop.pdf&sa=D&sntz=1&usg=AOvVaw1vmBHuFTgT9rRBoSiytVfJ))
Note the configuration line for libxc below:
```
./configure --prefix=/global/common/software/m3979/softwaresDFTFE/libxc/install CC=cc CXX=CC FC=ftn CFLAGS="-O2 -fPIC" FCFLAGS="-O2 -fPIC" CXXFLAGS="-O2 -fPIC" --host=x86_64
```
and use the following [p4est-setup.sh](https://github.com/dftfeDevelopers/dftfe/blob/publicGithubDevelop/helpers/NERSCPerlmutter/p4est-setup.sh) for installation of p4est using the instructions provided in the manual.

* Install openblas latest release version (or load module if available)
* Install netlib-lapack latest release version (or load module if available)
* Install netlib-scalapack 2.2.0 version linking to openblas. Please remember to use -fallow-argument-mismatch for CMAKE_Fortran_FLAGS to avoid compilation issues.

* Install ELPA latest version (elpa-2022.11.001) with NVIDIA GPU support:
   
   Use the following as a template:
```
append to LD_LIBRARY_PATH the library directorires of ScaLAPACK, openblas and netlib-lapack's installations

../configure --enable-option-checking=fatal FC=ftn CC=cc FCFLAGS="-ffree-line-length-none -O2 -fPIC -march=znver3" CFLAGS="-O2 -fPIC -march=znver3" --enable-nvidia-gpu --enable-gpu-streams=nvidia --with-NVIDIA-GPU-compute-capability="sm_80" --prefix="/global/common/software/m3916/softwareDFTFE/elpa/install_elpa-2022.11.001" --with-cuda-path="$CUDA_HOME" --with-cuda-sdk-path="$CUDA_HOME" LDFLAGS="-L$scalapack_libpath -lscalapack -L$openblas_libpath -lopenblas -L$netlib_lapack_libpath -llapack"  --disable-avx512 --enable-c-tests=no --enable-cpp-tests=no --with-NVIDIA-gpu-support-only --without-threading-support-check-during-build
```

* Install dealii from https://github.com/dftfeDevelopers/dealii using the dealiiCustomizedCUDAReleaseA100 branch.

  Use the following configure line as template:

```
  cmake -DCMAKE_CXX_STANDARD=14 -DCMAKE_CXX_FLAGS="-march=native -std=c++14" -DCMAKE_C_FLAGS="-march=native -std=c++14" -DDEAL_II_ALLOW_PLATFORM_INTROSPECTION=OFF -DDEAL_II_WITH_TASKFLOW=OFF -DCMAKE_BUILD_TYPE=Release -DDEAL_II_CXX_FLAGS_RELEASE="-O2" -DCMAKE_C_COMPILER=cc -DCMAKE_CXX_COMPILER=CC -DCMAKE_Fortran_COMPILER=ftn -DMPI_C_COMPILER=cc -DMPI_CXX_COMPILER=CC -DDEAL_II_WITH_TBB=OFF -DDEAL_II_COMPONENT_EXAMPLES=OFF -DDEAL_II_WITH_MPI=ON -DDEAL_II_WITH_64BIT_INDICES=ON -DP4EST_DIR="p4est_installation_dir_path" -DDEAL_II_WITH_LAPACK=ON -DLAPACK_DIR="$openblas_installation_dir_path;$netlib_lapack_installation_dir_path" -DLAPACK_FOUND=true -DLAPACK_LIBRARIES="openblas_libpath/libopenblas.so;netlib_lapack_libpath/liblapack.so" -DSCALAPACK_DIR="scalapack_installation_dir_path" -DSCALAPACK_LIBRARIES="scalapack_libpath/libscalapack.so" -DCMAKE_INSTALL_PREFIX=dealii_install_path ../dealii
```

* Finally for installation of `publicGithubDevelop` branch of DFT-FE use the following [setup.sh](https://github.com/dftfeDevelopers/dftfe/blob/publicGithubDevelop/helpers/NERSCPerlmutter/setupUserPerlmutterNoPetsc.sh) as a template  to create a setup.sh file in the DFT-FE source directory (which has the CMakeLists.txt). Make sure to set withHigherQuadPSP=ON and 
minimal_compile=OFF. Then do
```
  $ mkdir build (this can be created anywhere)
  $ cd build
  $ bash (full path of DFT-FE source directory)/setup.sh
```
  