- allocate an interactive node:

`bsub -Is -W 1:30 -nnodes 1 -P <projectID> $SHELL`

# Module load
```
module load gcc cmake netlib-lapack boost tmux git 
```

- Result of module load:
```
Currently Loaded Modules:
  1) lsf-tools/2.0   3) darshan-runtime/3.3.0-lite   5) DefApps     7) gcc/9.1.0    9) cmake/3.21.3                    11) netlib-lapack/3.9.1
  2) hsi/5.0.2.p5    4) xalt/1.2.1                   6) tmux/3.2a   8) git/2.31.1  10) spectrum-mpi/10.4.0.3-20210112  12) boost/1.77.0
```

# Install GA-Shared with following steps

1. `mkdir GridPack`
2. `export PREFIX=$HOME/GridPack`
3. `cd GridPack`
4. `mkdir GA_shared`
5. `wget https://github.com/GlobalArrays/ga/releases/download/v5.8/ga-5.8.tar.gz`
6. `./configure --with-mpi-ts --disable-f77 --without-blas --enable-cxx --enable-i4 --prefix="$PREFIX/GA_shared" --enable-shared` 
7.  `make` 
8. `make install`


# PETSC Installation instruction

1. `cd $PREFIX`
2. `mkdir Petsc_shared`
3. Git clone petsc here: `git clone https://gitlab.com/petsc/petsc.git`
- Use petsc git repo with  maint-3.8 branch
4. `git checkout maint-3.8`

- build shared with:
5. `python2 ./configure --with-shared-libraries --with-blaslapack-dir=$OLCF_NETLIB_LAPACK_ROOT/lib64 --with-debugging=0 --with-scalar-type=complex --download-superlu=1 --with-fortran-kernels=1 --download-superlu_dist --download-metis=1  --download-parmetis=1  --download-suitesparse=1 COPTFLAGS='-g -fast' CXXOPTFLAGS='-g -fast' FOPTFLAGS='-g -fast'`

6. `make all`

# GridPack Installation  

1. `cd $PREFIX`

2. `mkdir src && cd src`

3. Clone the GridPACK and make sure it is master branch
    `git clone https://github.com/GridOPTICS/GridPACK.git`

5. `cd src && mkdir build`

6. Create a script and save it as `Install_gridpack.sh` with following inputs

```
#!/bin/bash

export PREFIX=$HOME/GridPack
export OMPI_COMM_WORLD_RANK=1

cmake -Wdev --debug-trycompile \
-D CMAKE_INSTALL_PREFIX:PATH=$PREFIX/GridPack \
-D BUILD_SHARED_LIBS:BOOL=TRUE \
-D USE_PROGRESS_RANKS:BOOL=OFF \
-D PETSC_DIR:STRING="$PREFIX/Petsc_shared/petsc" \
-D PETSC_ARCH=arch-linux2-c-opt \
-D PETSC_EXECUTABLE_RUNS:BOOL=TRUE \
-D MPI_CXX_COMPILER:STRING="$OMPI_DIR/bin/mpicxx" \
-D MPI_C_COMPILER:STRING="$OMPI_DIR/bin/mpicc" \
-D MPIEXEC_MAX_NUMPROCS:STRING="2" \
-D GRIDPACK_TEST_TIMEOUT:STRING=400 \
-D GA_TEST_RUNS:BOOL=TRUE \
-D PARMETIS_TEST_RUNS:BOOL=TRUE \
-D MPIEXEC:STRING="/sw/summit/xalt/1.2.1/bin/jsrun" \
-D MPIEXEC_NUMPROC_FLAG:STRING="-n 1" \
-D MPIEXEC_PREFLAGS:STRING="-a 1 -j 1 -g 1" \
-D GA_DIR=$PREFIX/GA_shared \
-D BOOST_ROOT:STRING="$BOOST_ROOT" \
-D Boost_NO_BOOST_CMAKE=TRUE \
-D Boost_NO_SYSTEM_PATHS=TRUE \
-D Boost_LIBRARY_DIRS:FILEPATH="$BOOST_ROOT"/lib \
..
```


- Create a shell Create a I PETSC environment variable. I have installed petsc inside GridPack folder. 

```
export PREFIX=$HOME/GridPack
export PETSC_DIR=$PREFIX/Petsc_shared/petsc
export PETSC_ARCH=arch-linux2-c-opt
export GA_DIR=$PREFIX/GA_shared
export OMPI_COMM_WORLD_RANK=1
```

- Now execute the cmake following
```
cmake -Wdev --debug-trycompile \
       -D GA_DIR:STRING="$PREFIX" \
       -D USE_PROGRESS_RANKS:BOOL=OFF \
       -D BOOST_ROOT:STRING="$BOOST_ROOT" \
       -D PETSC_DIR:STRING="$PREFIX/petsc" \
       -D MPI_CXX_COMPILER:STRING="$OMPI_DIR/bin/mpicxx" \
       -D MPI_C_COMPILER:STRING="$OMPI_DIR/bin/mpicc" \
       -D MPIEXEC:STRING="$OMPI_DIR/bin/mpiexec" \
       -D MPIEXEC_MAX_NUMPROCS:STRING="2" \
       -D GRIDPACK_TEST_TIMEOUT:STRING=400 \
       -D CMAKE_INSTALL_PREFIX:PATH="$PREFIX" \
       -D BUILD_SHARED_LIBS:BOOL=NO \
       ..
```


```
cmake -Wdev --debug-trycompile \ -D USE_PROGRESS_RANKS:BOOL=OFF \ -D BOOST_ROOT:STRING="$BOOST_ROOT" \ -D PETSC_DIR:STRING="$PREFIX/petsc" \ -D MPI_CXX_COMPILER:STRING="$OMPI_DIR/bin/mpicxx" \ -D MPI_C_COMPILER:STRING="$OMPI_DIR/bin/mpicc" \ -D MPIEXEC_MAX_NUMPROCS:STRING="2" \ -D GRIDPACK_TEST_TIMEOUT:STRING=400 \ -D CMAKE_INSTALL_PREFIX:PATH="$PREFIX" \ -D BUILD_SHARED_LIBS:BOOL=NO \ -D PETSC_EXECUTABLE_RUNS:BOOL=TRUE \ -D GA_TEST_RUNS:BOOL=TRUE \ -D PARMETIS_TEST_RUNS:BOOL=TRUE \ -D MPIEXEC:STRING="jsrun" \  -D MPIEXEC_NUMPROC_FLAG:STRING="-n 1" \  -D MPIEXEC_PREFLAGS:STRING="-a 1 -j 1 -g 1" ..
```

- Shared

```
cmake -Wdev --debug-trycompile \ -D CMAKE_INSTALL_PREFIX:PATH=$PREFIX/src/GridPACK/src/build \ -D BUILD_SHARED_LIBS:BOOL=TRUE \ -D USE_PROGRESS_RANKS:BOOL=OFF \ -D BOOST_ROOT:STRING="$BOOST_ROOT" \ -D PETSC_DIR:STRING="$PREFIX/Petsc_shared/petsc" \ -D MPI_CXX_COMPILER:STRING="$OMPI_DIR/bin/mpicxx" \ -D MPI_C_COMPILER:STRING="$OMPI_DIR/bin/mpicc" \ -D MPIEXEC_MAX_NUMPROCS:STRING="2" \ -D GRIDPACK_TEST_TIMEOUT:STRING=400 \  -D PETSC_EXECUTABLE_RUNS:BOOL=TRUE \ -D GA_TEST_RUNS:BOOL=TRUE \ -D PARMETIS_TEST_RUNS:BOOL=TRUE \ -D MPIEXEC:STRING="jsrun" \  -D MPIEXEC_NUMPROC_FLAG:STRING="-n 1" \  -D MPIEXEC_PREFLAGS:STRING="-a 1 -j 1 -g 1" ..
```










4. Load the python module: `module load python/3.7-anaconda3`

Result of module load;
```
Currently Loaded Modules:
  1) lsf-tools/2.0   3) darshan-runtime/3.3.0-lite   5) DefApps                7) gcc/9.1.0      9) netlib-lapack/3.9.1             11) boost/1.77.0
  2) hsi/5.0.2.p5    4) xalt/1.2.1                   6) python/3.7-anaconda3   8) cmake/3.21.3  10) spectrum-mpi/10.4.0.3-20210112  12) tmux/3.2a
```

```
export PREFIX=$HOME/GridPack && export GRIDPACK_DIR=$PREFIX/GridPack && export OMPI_COMM_WORLD_RANK=1

pip install xmltodict 
conda install numpy

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$OMPI_DIR/lib 
export LD_LIBRARY_PATH=$OLCF_NETLIB_LAPACK_ROOT/lib64:$PATH

jsrun -n1 -a 1 -c 1 -g1 hadrec.py input_tamu500_step005.xml > log.hadrec_test 2>&1
```

- Now submit the make command

```
make
```

- Then the test command as 

```
make test
```
note that the test will fail 

# Encountering GridPack build issue;
```
Performing C SOURCE FILE Test MULTIPASS_TEST_1_petsc_works_minimal failed with the following compile output:
Change Dir: /ccs/home/hsharma/GridPack/src/GridPACK-3.4/src/build/CMakeFiles/CMakeTmp

Run Build Command(s):/usr/bin/gmake -f Makefile cmTC_2a60f/fast && /usr/bin/gmake  -f CMakeFiles/cmTC_2a60f.dir/build.make CMakeFiles/cmTC_2a60f.dir/build
gmake[1]: Entering directory '/autofs/nccs-svm1_home1/hsharma/GridPack/src/GridPACK-3.4/src/build/CMakeFiles/CMakeTmp'
Building C object CMakeFiles/cmTC_2a60f.dir/src.c.o
/usr/bin/cc -DMULTIPASS_TEST_1_petsc_works_minimal -I/ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/include -I/ccs/home/hsharma/GridPack/petsc/include -I/sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/spectrum-mpi-10.4.0.3-20210112-6jbupg3thjwhsabgevk6xmwhd2bbyxdc/include  -o CMakeFiles/cmTC_2a60f.dir/src.c.o -c /ccs/home/hsharma/GridPack/src/GridPACK-3.4/src/build/CMakeFiles/CMakeTmp/src.c
Linking C executable cmTC_2a60f
/autofs/nccs-svm1_sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/cmake-3.21.3-i6p4cvyr67r5c2tdenendysh56ampef7/bin/cmake -E cmake_link_script CMakeFiles/cmTC_2a60f.dir/link.txt --verbose=1
/usr/bin/cc -rdynamic CMakeFiles/cmTC_2a60f.dir/src.c.o -o cmTC_2a60f  -Wl,-rpath,/ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libpetsc.so /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/spectrum-mpi-10.4.0.3-20210112-6jbupg3thjwhsabgevk6xmwhd2bbyxdc/lib/libmpiprofilesupport.so 
/usr/bin/ld: CMakeFiles/cmTC_2a60f.dir/src.c.o: undefined reference to symbol 'ompi_mpi_comm_self'
/sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/spectrum-mpi-10.4.0.3-20210112-6jbupg3thjwhsabgevk6xmwhd2bbyxdc/lib/libmpi_ibm.so.3: error adding symbols: DSO missing from command line
collect2: error: ld returned 1 exit status
gmake[1]: *** [CMakeFiles/cmTC_2a60f.dir/build.make:101: cmTC_2a60f] Error 1
gmake[1]: Leaving directory '/autofs/nccs-svm1_home1/hsharma/GridPack/src/GridPACK-3.4/src/build/CMakeFiles/CMakeTmp'
gmake: *** [Makefile:127: cmTC_2a60f/fast] Error 2


...and run output:

Return value: 1
Source file was:

static const char help[] = "PETSc test program.";
#include <petscts.h>
int main(int argc,char *argv[]) {
  PetscErrorCode ierr;
  TS ts;

  ierr = PetscInitialize(&argc,&argv,0,help);CHKERRQ(ierr);
  ierr = TSCreate(PETSC_COMM_WORLD,&ts);CHKERRQ(ierr);
  ierr = TSSetFromOptions(ts);CHKERRQ(ierr);
  ierr = TSDestroy(&ts);CHKERRQ(ierr);
  ierr = PetscFinalize();CHKERRQ(ierr);
  return 0;
}

Performing C SOURCE FILE Test MULTIPASS_TEST_2_petsc_works_allincludes failed with the following compile output:
Change Dir: /ccs/home/hsharma/GridPack/src/GridPACK-3.4/src/build/CMakeFiles/CMakeTmp

Run Build Command(s):/usr/bin/gmake -f Makefile cmTC_681f2/fast && /usr/bin/gmake  -f CMakeFiles/cmTC_681f2.dir/build.make CMakeFiles/cmTC_681f2.dir/build
gmake[1]: Entering directory '/autofs/nccs-svm1_home1/hsharma/GridPack/src/GridPACK-3.4/src/build/CMakeFiles/CMakeTmp'
Building C object CMakeFiles/cmTC_681f2.dir/src.c.o
/usr/bin/cc -DMULTIPASS_TEST_2_petsc_works_allincludes -I/autofs/nccs-svm1_home1/hsharma/GridPack/petsc/include -I/autofs/nccs-svm1_home1/hsharma/GridPack/petsc/arch-linux2-c-opt/include -I/sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/spectrum-mpi-10.4.0.3-20210112-6jbupg3thjwhsabgevk6xmwhd2bbyxdc/include  -o CMakeFiles/cmTC_681f2.dir/src.c.o -c /ccs/home/hsharma/GridPack/src/GridPACK-3.4/src/build/CMakeFiles/CMakeTmp/src.c
Linking C executable cmTC_681f2
/autofs/nccs-svm1_sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/cmake-3.21.3-i6p4cvyr67r5c2tdenendysh56ampef7/bin/cmake -E cmake_link_script CMakeFiles/cmTC_681f2.dir/link.txt --verbose=1
/usr/bin/cc -rdynamic CMakeFiles/cmTC_681f2.dir/src.c.o -o cmTC_681f2  -Wl,-rpath,/ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libpetsc.so /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/spectrum-mpi-10.4.0.3-20210112-6jbupg3thjwhsabgevk6xmwhd2bbyxdc/lib/libmpiprofilesupport.so 
/usr/bin/ld: CMakeFiles/cmTC_681f2.dir/src.c.o: undefined reference to symbol 'ompi_mpi_comm_self'
/sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/spectrum-mpi-10.4.0.3-20210112-6jbupg3thjwhsabgevk6xmwhd2bbyxdc/lib/libmpi_ibm.so.3: error adding symbols: DSO missing from command line
collect2: error: ld returned 1 exit status
gmake[1]: *** [CMakeFiles/cmTC_681f2.dir/build.make:101: cmTC_681f2] Error 1
gmake[1]: Leaving directory '/autofs/nccs-svm1_home1/hsharma/GridPack/src/GridPACK-3.4/src/build/CMakeFiles/CMakeTmp'
gmake: *** [Makefile:127: cmTC_681f2/fast] Error 2


...and run output:

Return value: 1
Source file was:

static const char help[] = "PETSc test program.";
#include <petscts.h>
int main(int argc,char *argv[]) {
  PetscErrorCode ierr;
  TS ts;

  ierr = PetscInitialize(&argc,&argv,0,help);CHKERRQ(ierr);
  ierr = TSCreate(PETSC_COMM_WORLD,&ts);CHKERRQ(ierr);
  ierr = TSSetFromOptions(ts);CHKERRQ(ierr);
  ierr = TSDestroy(&ts);CHKERRQ(ierr);
  ierr = PetscFinalize();CHKERRQ(ierr);
  return 0;
}

Performing C SOURCE FILE Test MULTIPASS_TEST_3_petsc_works_alllibraries failed with the following compile output:
Change Dir: /ccs/home/hsharma/GridPack/src/GridPACK-3.4/src/build/CMakeFiles/CMakeTmp

Run Build Command(s):/usr/bin/gmake -f Makefile cmTC_be0c7/fast && /usr/bin/gmake  -f CMakeFiles/cmTC_be0c7.dir/build.make CMakeFiles/cmTC_be0c7.dir/build
gmake[1]: Entering directory '/autofs/nccs-svm1_home1/hsharma/GridPack/src/GridPACK-3.4/src/build/CMakeFiles/CMakeTmp'
Building C object CMakeFiles/cmTC_be0c7.dir/src.c.o
/usr/bin/cc -DMULTIPASS_TEST_3_petsc_works_alllibraries -I/ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/include -I/ccs/home/hsharma/GridPack/petsc/include -I/sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/spectrum-mpi-10.4.0.3-20210112-6jbupg3thjwhsabgevk6xmwhd2bbyxdc/include  -o CMakeFiles/cmTC_be0c7.dir/src.c.o -c /ccs/home/hsharma/GridPack/src/GridPACK-3.4/src/build/CMakeFiles/CMakeTmp/src.c
Linking C executable cmTC_be0c7
/autofs/nccs-svm1_sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/cmake-3.21.3-i6p4cvyr67r5c2tdenendysh56ampef7/bin/cmake -E cmake_link_script CMakeFiles/cmTC_be0c7.dir/link.txt --verbose=1
/usr/bin/cc -rdynamic CMakeFiles/cmTC_be0c7.dir/src.c.o -o cmTC_be0c7   -L/autofs/nccs-svm1_sw/summit/gcc/9.1.0-alpha+20190716/lib64  -Wl,-rpath,/ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib:/autofs/nccs-svm1_sw/summit/gcc/9.1.0-alpha+20190716/lib64 /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libpetsc.so /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/spectrum-mpi-10.4.0.3-20210112-6jbupg3thjwhsabgevk6xmwhd2bbyxdc/lib/libmpiprofilesupport.so /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libumfpack.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libklu.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libcholmod.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libbtf.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libccolamd.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libcolamd.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libcamd.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libamd.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libsuitesparseconfig.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libsuperlu.so /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libsuperlu_dist.so /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/netlib-lapack-3.9.1-t2a6tcso5tkezcjmfrqvqi2cpary7kgx/lib64/liblapack.so /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/netlib-lapack-3.9.1-t2a6tcso5tkezcjmfrqvqi2cpary7kgx/lib64/libblas.so /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libparmetis.so /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libmetis.so /usr/lib64/libX11.so -lmpi_ibm_usempif08 -lmpi_ibm_usempi_ignore_tkr /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/spectrum-mpi-10.4.0.3-20210112-6jbupg3thjwhsabgevk6xmwhd2bbyxdc/lib/libmpi_ibm_mpifh.so /autofs/nccs-svm1_sw/summit/gcc/9.1.0-alpha+20190716/lib64/libgfortran.so /autofs/nccs-svm1_sw/summit/gcc/9.1.0-alpha+20190716/lib64/libquadmath.so /autofs/nccs-svm1_sw/summit/gcc/9.1.0-alpha+20190716/lib64/libstdc++.so /usr/lib64/libm.so /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/spectrum-mpi-10.4.0.3-20210112-6jbupg3thjwhsabgevk6xmwhd2bbyxdc/lib/libmpiprofilesupport.so /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/spectrum-mpi-10.4.0.3-20210112-6jbupg3thjwhsabgevk6xmwhd2bbyxdc/lib/libmpi_ibm.so -lgcc_s /usr/lib64/libpthread.so /usr/lib64/libdl.so /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libumfpack.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libklu.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libcholmod.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libbtf.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libccolamd.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libcolamd.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libcamd.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libamd.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libsuitesparseconfig.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libsuperlu.so /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libsuperlu_dist.so /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/netlib-lapack-3.9.1-t2a6tcso5tkezcjmfrqvqi2cpary7kgx/lib64/liblapack.so /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/netlib-lapack-3.9.1-t2a6tcso5tkezcjmfrqvqi2cpary7kgx/lib64/libblas.so /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libparmetis.so /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libmetis.so /usr/lib64/libX11.so -lmpi_ibm_usempif08 -lmpi_ibm_usempi_ignore_tkr /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/spectrum-mpi-10.4.0.3-20210112-6jbupg3thjwhsabgevk6xmwhd2bbyxdc/lib/libmpi_ibm_mpifh.so /autofs/nccs-svm1_sw/summit/gcc/9.1.0-alpha+20190716/lib64/libgfortran.so /autofs/nccs-svm1_sw/summit/gcc/9.1.0-alpha+20190716/lib64/libquadmath.so /autofs/nccs-svm1_sw/summit/gcc/9.1.0-alpha+20190716/lib64/libstdc++.so /usr/lib64/libm.so /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/spectrum-mpi-10.4.0.3-20210112-6jbupg3thjwhsabgevk6xmwhd2bbyxdc/lib/libmpi_ibm.so -lgcc_s /usr/lib64/libpthread.so /usr/lib64/libdl.so 
gmake[1]: Leaving directory '/autofs/nccs-svm1_home1/hsharma/GridPack/src/GridPACK-3.4/src/build/CMakeFiles/CMakeTmp'


...and run output:
Error: OMPI_COMM_WORLD_RANK is not set in environment like it should be.
Error checking ibm license.

Return value: 255
Source file was:
:q

static const char help[] = "PETSc test program.";
#include <petscts.h>
int main(int argc,char *argv[]) {
  PetscErrorCode ierr;
  TS ts;

  ierr = PetscInitialize(&argc,&argv,0,help);CHKERRQ(ierr);
  ierr = TSCreate(PETSC_COMM_WORLD,&ts);CHKERRQ(ierr);
  ierr = TSSetFromOptions(ts);CHKERRQ(ierr);
  ierr = TSDestroy(&ts);CHKERRQ(ierr);
  ierr = PetscFinalize();CHKERRQ(ierr);
  return 0;
}

Performing C SOURCE FILE Test MULTIPASS_TEST_4_petsc_works_all failed with the following compile output:
Change Dir: /ccs/home/hsharma/GridPack/src/GridPACK-3.4/src/build/CMakeFiles/CMakeTmp

Run Build Command(s):/usr/bin/gmake -f Makefile cmTC_0b15a/fast && /usr/bin/gmake  -f CMakeFiles/cmTC_0b15a.dir/build.make CMakeFiles/cmTC_0b15a.dir/build
gmake[1]: Entering directory '/autofs/nccs-svm1_home1/hsharma/GridPack/src/GridPACK-3.4/src/build/CMakeFiles/CMakeTmp'
Building C object CMakeFiles/cmTC_0b15a.dir/src.c.o
/usr/bin/cc -DMULTIPASS_TEST_4_petsc_works_all -I/autofs/nccs-svm1_home1/hsharma/GridPack/petsc/include -I/autofs/nccs-svm1_home1/hsharma/GridPack/petsc/arch-linux2-c-opt/include -I/sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/spectrum-mpi-10.4.0.3-20210112-6jbupg3thjwhsabgevk6xmwhd2bbyxdc/include  -o CMakeFiles/cmTC_0b15a.dir/src.c.o -c /ccs/home/hsharma/GridPack/src/GridPACK-3.4/src/build/CMakeFiles/CMakeTmp/src.c
Linking C executable cmTC_0b15a
/autofs/nccs-svm1_sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/cmake-3.21.3-i6p4cvyr67r5c2tdenendysh56ampef7/bin/cmake -E cmake_link_script CMakeFiles/cmTC_0b15a.dir/link.txt --verbose=1
/usr/bin/cc -rdynamic CMakeFiles/cmTC_0b15a.dir/src.c.o -o cmTC_0b15a   -L/autofs/nccs-svm1_sw/summit/gcc/9.1.0-alpha+20190716/lib64  -Wl,-rpath,/ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib:/autofs/nccs-svm1_sw/summit/gcc/9.1.0-alpha+20190716/lib64 /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libpetsc.so /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/spectrum-mpi-10.4.0.3-20210112-6jbupg3thjwhsabgevk6xmwhd2bbyxdc/lib/libmpiprofilesupport.so /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libumfpack.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libklu.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libcholmod.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libbtf.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libccolamd.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libcolamd.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libcamd.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libamd.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libsuitesparseconfig.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libsuperlu.so /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libsuperlu_dist.so /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/netlib-lapack-3.9.1-t2a6tcso5tkezcjmfrqvqi2cpary7kgx/lib64/liblapack.so /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/netlib-lapack-3.9.1-t2a6tcso5tkezcjmfrqvqi2cpary7kgx/lib64/libblas.so /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libparmetis.so /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libmetis.so /usr/lib64/libX11.so -lmpi_ibm_usempif08 -lmpi_ibm_usempi_ignore_tkr /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/spectrum-mpi-10.4.0.3-20210112-6jbupg3thjwhsabgevk6xmwhd2bbyxdc/lib/libmpi_ibm_mpifh.so /autofs/nccs-svm1_sw/summit/gcc/9.1.0-alpha+20190716/lib64/libgfortran.so /autofs/nccs-svm1_sw/summit/gcc/9.1.0-alpha+20190716/lib64/libquadmath.so /autofs/nccs-svm1_sw/summit/gcc/9.1.0-alpha+20190716/lib64/libstdc++.so /usr/lib64/libm.so /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/spectrum-mpi-10.4.0.3-20210112-6jbupg3thjwhsabgevk6xmwhd2bbyxdc/lib/libmpiprofilesupport.so /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/spectrum-mpi-10.4.0.3-20210112-6jbupg3thjwhsabgevk6xmwhd2bbyxdc/lib/libmpi_ibm.so -lgcc_s /usr/lib64/libpthread.so /usr/lib64/libdl.so /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libumfpack.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libklu.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libcholmod.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libbtf.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libccolamd.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libcolamd.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libcamd.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libamd.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libsuitesparseconfig.a /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libsuperlu.so /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libsuperlu_dist.so /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/netlib-lapack-3.9.1-t2a6tcso5tkezcjmfrqvqi2cpary7kgx/lib64/liblapack.so /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/netlib-lapack-3.9.1-t2a6tcso5tkezcjmfrqvqi2cpary7kgx/lib64/libblas.so /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libparmetis.so /ccs/home/hsharma/GridPack/petsc/arch-linux2-c-opt/lib/libmetis.so /usr/lib64/libX11.so -lmpi_ibm_usempif08 -lmpi_ibm_usempi_ignore_tkr /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/spectrum-mpi-10.4.0.3-20210112-6jbupg3thjwhsabgevk6xmwhd2bbyxdc/lib/libmpi_ibm_mpifh.so /autofs/nccs-svm1_sw/summit/gcc/9.1.0-alpha+20190716/lib64/libgfortran.so /autofs/nccs-svm1_sw/summit/gcc/9.1.0-alpha+20190716/lib64/libquadmath.so /autofs/nccs-svm1_sw/summit/gcc/9.1.0-alpha+20190716/lib64/libstdc++.so /usr/lib64/libm.so /sw/summit/spack-envs/base/opt/linux-rhel8-ppc64le/gcc-9.1.0/spectrum-mpi-10.4.0.3-20210112-6jbupg3thjwhsabgevk6xmwhd2bbyxdc/lib/libmpi_ibm.so -lgcc_s /usr/lib64/libpthread.so /usr/lib64/libdl.so 
gmake[1]: Leaving directory '/autofs/nccs-svm1_home1/hsharma/GridPack/src/GridPACK-3.4/src/build/CMakeFiles/CMakeTmp'


...and run output:
Error: OMPI_COMM_WORLD_RANK is not set in environment like it should be.
Error checking ibm license.

Return value: 255
Source file was:

static const char help[] = "PETSc test program.";
#include <petscts.h>
int main(int argc,char *argv[]) {
  PetscErrorCode ierr;
  TS ts;

  ierr = PetscInitialize(&argc,&argv,0,help);CHKERRQ(ierr);
  ierr = TSCreate(PETSC_COMM_WORLD,&ts);CHKERRQ(ierr);
  ierr = TSSetFromOptions(ts);CHKERRQ(ierr);
  ierr = TSDestroy(&ts);CHKERRQ(ierr);
  ierr = PetscFinalize();CHKERRQ(ierr);
  return 0;
}


```