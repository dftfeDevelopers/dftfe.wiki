*  
```   
   module load PrgEnv-gnu
   module load cudatoolkit
   module unload cray-libsci/21.08.1.2
   module load cmake
   module load nccl
```


* Install alglib, libxc, spglib and p4est using the typical route (cf. [manual-develop](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2FdftfeDevelopers%2Fdftfe%2Fraw%2Fmanual%2Fmanual-develop.pdf&sa=D&sntz=1&usg=AOvVaw1vmBHuFTgT9rRBoSiytVfJ))
* Install netlib-lapack
* Install netlib-scalapack 2.2.0 version linking to openblas

* Install ELPA latest version (elpa-2022.11.001) with NVIDIA GPU support:
   
   Use the following as a template:
   append to LD_LIBRARY_PATH the library directorires of Scalapack, openblas and netlib-lapack's installations
```
../configure --enable-option-checking=fatal FC=ftn CC=cc FCFLAGS="-ffree-line-length-none -O2 -fPIC -march=znver3" CFLAGS="-O2 -fPIC -march=znver3" --enable-nvidia-gpu --enable-gpu-streams=nvidia --with-NVIDIA-GPU-compute-capability="sm_80" --prefix="/global/common/software/m3916/softwareDFTFE/elpa/install_elpa-2022.11.001" --with-cuda-path="$CUDA_HOME" --with-cuda-sdk-path="$CUDA_HOME" LDFLAGS="-L$scalapack_libpath -lscalapack -L$openblas_libpath -lopenblas -L$netlib_lapack_libpath -llapack"  --disable-avx512 --enable-c-tests=no --enable-cpp-tests=no --with-NVIDIA-gpu-support-only --without-threading-support-check-during-build
```
* Install dealii from https://github.com/dftfeDevelopers/dealii using the dealiiCustomizedCUDARelease branch.

  Use the following configure line as template:

  cmake -DCMAKE_CXX_STANDARD=14 -DCMAKE_CXX_FLAGS="-march=native -std=c++14" -DCMAKE_C_FLAGS="-march=native -std=c++14" -DDEAL_II_ALLOW_PLATFORM_INTROSPECTION=OFF -DDEAL_II_WITH_TASKFLOW=OFF -DCMAKE_BUILD_TYPE=Release -DDEAL_II_CXX_FLAGS_RELEASE="-O2" -DCMAKE_C_COMPILER=cc -DCMAKE_CXX_COMPILER=CC -DCMAKE_Fortran_COMPILER=ftn -DMPI_C_COMPILER=cc -DMPI_CXX_COMPILER=CC -DDEAL_II_WITH_TBB=OFF -DDEAL_II_COMPONENT_EXAMPLES=OFF -DDEAL_II_WITH_MPI=ON -DDEAL_II_WITH_64BIT_INDICES=ON -DP4EST_DIR="/ccs/proj/mat187/dsambit/softwareDFTFEGcc/p4est/install" -DDEAL_II_WITH_LAPACK=ON -DLAPACK_DIR="/sw/crusher/spack-envs/base/opt/cray-sles15-zen3/gcc-11.2.0/openblas-0.3.17-fip547hyhcrii2xgj5rmge3oyxgnfhkp;/ccs/proj/mat187/dsambit/softwareDFTFEGcc/netlib-lapack/install" -DLAPACK_FOUND=true -DLAPACK_LIBRARIES="/sw/crusher/spack-envs/base/opt/cray-sles15-zen3/gcc-11.2.0/openblas-0.3.17-fip547hyhcrii2xgj5rmge3oyxgnfhkp/lib/libopenblas.so;/ccs/proj/mat187/dsambit/softwareDFTFEGcc/netlib-lapack/install/lib64/liblapack.so" -DSCALAPACK_DIR="/ccs/proj/mat187/dsambit/softwareDFTFEGcc/scalapack/installopenblas" -DSCALAPACK_LIBRARIES="/ccs/proj/mat187/dsambit/softwareDFTFEGcc/scalapack/installopenblas/lib/libscalapack.so" -DCMAKE_INSTALL_PREFIX=/ccs/proj/mat187/dsambit/softwareDFTFEGcc/dealii/installopenblas ../dealii

* Finally for installation of `publicGithubDevelop` branch of DFT-FE use [setupUserCrusher.sh](https://raw.githubusercontent.com/dftfeDevelopers/dftfe/publicGithubDevelop/helpers/setupUser.sh) as the template. Then do
```
  $ mkdir build 
  $ cd build
  $ bash (full path of DFT-FE)/setupUser.sh
```
  