*  module load PrgEnv-gnu

   module load craype-accel-amd-gfx90a

   module load rocm/5.4.0

   module load cmake

   module load openblas/0.3.17

   module unload cray-libsci

   module swap cray-mpich/8.1.17 cray-mpich/8.1.23

   export MPICH_GPU_SUPPORT_ENABLED=1

   export PE_MPICH_GTL_DIR_amd_gfx90a="-L${CRAY_MPICH_ROOTDIR}/gtl/lib"

   export PE_MPICH_GTL_LIBS_amd_gfx90a="-lmpi_gtl_hsa"

* Install alglib, libxc, spglib and p4est using the typical route (cf. [manual](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2FdftfeDevelopers%2Fdftfe%2Fraw%2Fmanual%2Fmanual-develop.pdf&sa=D&sntz=1&usg=AOvVaw1vmBHuFTgT9rRBoSiytVfJ))

Use the following [p4est-setup.sh](https://github.com/dftfeDevelopers/dftfe/blob/publicGithubDevelop/helpers/NERSCPerlmutter/p4est-setup.sh) for installation of p4est using the instructions provided in the manual.

* Install netlib-lapack
* Install netlib-scalapack 2.2.0 version linking to openblas
* Install RCCL (https://github.com/ROCmSoftwarePlatform/rccl):
    
    Use the following configure line:
    cmake -DCMAKE_CXX_COMPILER=${ROCM_PATH}/bin/hipcc -DCMAKE_CXX_FLAGS="-I${MPICH_DIR}/include -I${ROCM_PATH}/include" -DCMAKE_SHARED_LINKER_FLAGS="-L${ROCM_PATH}/lib -lamdhip64 -L${MPICH_DIR}/lib -lmpi -L${CRAY_MPICH_ROOTDIR}/gtl/lib -lmpi_gtl_hsa" -DCMAKE_BUILD_TYPE=Release  -DCMAKE_PREFIX_PATH="$ROCM_PATH;${MPICH_DIR}" ../
* Install ELPA latest version (elpa-2022.11.001) with AMD GPU support:
   
   Use the following as a template:
   export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/ccs/proj/mat187/dsambit/softwareDFTFEGcc/scalapack/installopenblas/lib

   export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/ccs/proj/mat187/dsambit/softwareDFTFEGcc/netlib-lapack/install/lib64

   export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$ROCM_PATH/lib:$ROCM_PATH/hip/lib:$ROCM_PATH/lib:$ROCM_PATH/rocblas/lib

  ../configure CXX=hipcc CC=hipcc FC=ftn FCFLAGS="-march=znver3 -O2 -fPIC" CFLAGS="-march=znver3 -fPIC -O2 -I${ROCM_PATH}/include -I${ROCM_PATH}/hip/include -I${ROCM_PATH}/hipcub/include -I${ROCM_PATH}/rocblas/include  --amdgpu-target=gfx90a -I${MPICH_DIR}/include" CXXFLAGS="-march=znver3 -std=c++14 -I${ROCM_PATH}/include -fPIC -O2 -I${ROCM_PATH}/hip/include -I${ROCM_PATH}/hipcub/include -I${ROCM_PATH}/rocblas/include --amdgpu-target=gfx90a -I${MPICH_DIR}/include" --enable-amd-gpu --enable-gpu-streams=amd --prefix=/ccs/proj/mat187/dsambit/softwareDFTFEGcc/elpa/installgpuhipcubopenblas LIBS="-L${ROCM_PATH}/lib -lamdhip64 -L${ROCM_PATH}/rocblas/lib -lrocblas -L${MPICH_DIR}/lib -lmpi -L${CRAY_MPICH_ROOTDIR}/gtl/lib -lmpi_gtl_hsa -L/ccs/proj/mat187/dsambit/softwareDFTFEGcc/scalapack/installopenblas/lib -lscalapack -L/sw/crusher/spack-envs/base/opt/cray-sles15-zen3/gcc-11.2.0/openblas-0.3.17-fip547hyhcrii2xgj5rmge3oyxgnfhkp/lib -lopenblas -L/ccs/proj/mat187/dsambit/softwareDFTFEGcc/netlib-lapack/install/lib64 -llapack" --disable-sse --disable-sse-assembly --disable-avx --disable-avx2 --disable-avx512 --enable-c-tests=no --enable-option-checking=fatal --enable-shared --enable-cpp-tests=no --enable-hipcub

* Install dealii from https://github.com/dftfeDevelopers/dealii using the dealiiCustomizedCUDARelease branch.

  Use the following configure line as template:

  cmake -DCMAKE_CXX_STANDARD=14 -DCMAKE_CXX_FLAGS="-march=native -std=c++14" -DCMAKE_C_FLAGS="-march=native -std=c++14" -DDEAL_II_ALLOW_PLATFORM_INTROSPECTION=OFF -DDEAL_II_WITH_TASKFLOW=OFF -DCMAKE_BUILD_TYPE=Release -DDEAL_II_CXX_FLAGS_RELEASE="-O2" -DCMAKE_C_COMPILER=cc -DCMAKE_CXX_COMPILER=CC -DCMAKE_Fortran_COMPILER=ftn -DMPI_C_COMPILER=cc -DMPI_CXX_COMPILER=CC -DDEAL_II_WITH_TBB=OFF -DDEAL_II_COMPONENT_EXAMPLES=OFF -DDEAL_II_WITH_MPI=ON -DDEAL_II_WITH_64BIT_INDICES=ON -DP4EST_DIR="/ccs/proj/mat187/dsambit/softwareDFTFEGcc/p4est/install" -DDEAL_II_WITH_LAPACK=ON -DLAPACK_DIR="/sw/crusher/spack-envs/base/opt/cray-sles15-zen3/gcc-11.2.0/openblas-0.3.17-fip547hyhcrii2xgj5rmge3oyxgnfhkp;/ccs/proj/mat187/dsambit/softwareDFTFEGcc/netlib-lapack/install" -DLAPACK_FOUND=true -DLAPACK_LIBRARIES="/sw/crusher/spack-envs/base/opt/cray-sles15-zen3/gcc-11.2.0/openblas-0.3.17-fip547hyhcrii2xgj5rmge3oyxgnfhkp/lib/libopenblas.so;/ccs/proj/mat187/dsambit/softwareDFTFEGcc/netlib-lapack/install/lib64/liblapack.so" -DSCALAPACK_DIR="/ccs/proj/mat187/dsambit/softwareDFTFEGcc/scalapack/installopenblas" -DSCALAPACK_LIBRARIES="/ccs/proj/mat187/dsambit/softwareDFTFEGcc/scalapack/installopenblas/lib/libscalapack.so" -DCMAKE_INSTALL_PREFIX=/ccs/proj/mat187/dsambit/softwareDFTFEGcc/dealii/installopenblas ../dealii

* Finally for installation of `publicGithubDevelop` branch of DFT-FE use [setupUserCrusher.sh](https://raw.githubusercontent.com/dftfeDevelopers/dftfe/publicGithubDevelop/helpers/Crusher/setupUserCrusher.sh) as the template.
  Then do
  $ mkdir build 
  $ cd build
  $ bash (full path of DFT-FE)/setupUserCrusher.sh

* Example jobscript on Crusher:

 #!/bin/bash
 #SBATCH -A MAT187_crusher

 #SBATCH -J mo6x

 #SBATCH -t 00:10:00

 #SBATCH -p batch

 #SBATCH -N 1

 #SBATCH --gpus-per-node=8

 #SBATCH --ntasks-per-gpu=1

 #SBATCH --gpu-bind=closest

 export OMP_NUM_THREADS=1

 export MPICH_OFI_NIC_POLICY=NUMA

 export MPICH_GPU_SUPPORT_ENABLED=1 

 export PE_MPICH_GTL_DIR_amd_gfx90a="-L${CRAY_MPICH_ROOTDIR}/gtl/lib"

 export PE_MPICH_GTL_LIBS_amd_gfx90a="-lmpi_gtl_hsa"

 srun -n 8 -c 7   ./dftfe parameterFileGPU.prm > output

  