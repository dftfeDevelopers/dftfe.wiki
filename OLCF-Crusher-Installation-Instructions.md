*  module load PrgEnv-gnu
   module load craype-accel-amd-gfx90a
   module load rocm
   module load cmake
   module load openblas/0.3.17
   module unload cray-libsci
   export MPICH_GPU_SUPPORT_ENABLED=1
   export PE_MPICH_GTL_DIR_amd_gfx90a="-L${CRAY_MPICH_ROOTDIR}/gtl/lib"
   export PE_MPICH_GTL_LIBS_amd_gfx90a="-lmpi_gtl_hsa"
* Install alglib, libxc, spglib and p4est using the typical route (cf. [manual](https://www.google.com/url?q=https%3A%2F%2Fgithub.com%2FdftfeDevelopers%2Fdftfe%2Fraw%2Fmanual%2Fmanual-develop.pdf&sa=D&sntz=1&usg=AOvVaw1vmBHuFTgT9rRBoSiytVfJ))
* Install netlib-lapack
* Install netlib-scalapack 2.2.0 version linking to openblas
* Install RCCL (https://github.com/ROCmSoftwarePlatform/rccl):
    
    Use the following configure line:
    cmake -DCMAKE_CXX_COMPILER=${ROCM_PATH}/bin/hipcc -DCMAKE_CXX_FLAGS="-I${MPICH_DIR}/include -I${ROCM_PATH}/include" -DCMAKE_SHARED_LINKER_FLAGS="-L${ROCM_PATH}/lib -lamdhip64 -L${MPICH_DIR}/lib -lmpi -L${CRAY_MPICH_ROOTDIR}/gtl/lib -lmpi_gtl_hsa" -DCMAKE_BUILD_TYPE=Release  -DCMAKE_PREFIX_PATH="$ROCM_PATH;${MPICH_DIR}" ../
* Install ELPA latest version (elpa-2022.11.001) with AMD GPU support:
   
   export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/ccs/proj/mat187/dsambit/softwareDFTFEGcc/scalapack/installopenblas/lib

   export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/ccs/proj/mat187/dsambit/softwareDFTFEGcc/netlib-lapack/install/lib64

   export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$ROCM_PATH/lib:$ROCM_PATH/hip/lib:$ROCM_PATH/lib:$ROCM_PATH/rocblas/lib

  ../configure CXX=hipcc CC=hipcc FC=ftn FCFLAGS="-march=znver3 -O2 -fPIC" CFLAGS="-march=znver3 -fPIC -O2 -I${ROCM_PATH}/include -I${ROCM_PATH}/hip/include -I${ROCM_PATH}/hipcub/include -I${ROCM_PATH}/rocblas/include  --amdgpu-target=gfx90a -I${MPICH_DIR}/include" CXXFLAGS="-march=znver3 -std=c++14 -I${ROCM_PATH}/include -fPIC -O2 -I${ROCM_PATH}/hip/include -I${ROCM_PATH}/hipcub/include -I${ROCM_PATH}/rocblas/include --amdgpu-target=gfx90a -I${MPICH_DIR}/include" --enable-amd-gpu --enable-gpu-streams=amd --prefix=/ccs/proj/mat187/dsambit/softwareDFTFEGcc/elpa/installgpuhipcubopenblas LIBS="-L${ROCM_PATH}/lib -lamdhip64 -L${ROCM_PATH}/rocblas/lib -lrocblas -L${MPICH_DIR}/lib -lmpi -L${CRAY_MPICH_ROOTDIR}/gtl/lib -lmpi_gtl_hsa -L/ccs/proj/mat187/dsambit/softwareDFTFEGcc/scalapack/installopenblas/lib -lscalapack -L/sw/crusher/spack-envs/base/opt/cray-sles15-zen3/gcc-11.2.0/openblas-0.3.17-fip547hyhcrii2xgj5rmge3oyxgnfhkp/lib -lopenblas -L/ccs/proj/mat187/dsambit/softwareDFTFEGcc/netlib-lapack/install/lib64 -llapack" --disable-sse --disable-sse-assembly --disable-avx --disable-avx2 --disable-avx512 --enable-c-tests=no --enable-option-checking=fatal --enable-shared --enable-cpp-tests=no --enable-hipcub