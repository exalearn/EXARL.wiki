## Load modules
> module unload PrgEnv-intel/6.0.5 \
 module load PrgEnv-gnu/6.0.9 \
 module load boost \
 module load mpich \
 module load ga

## Build PETSc from source
> git clone -b release https://gitlab.com/petsc/petsc.git petsc \
 cd petsc \
 git checkout v3.8 \
 ./configure --with-cc=gcc --with-cxx=0 --with-fc=0 --download-f2cblaslapack --download-mpich \ 
 make all check

## Clone and Build GridPack
> git clone https://github.com/GridOPTICS/GridPACK.git \
 cd GridPACK \
 mkdir build && cd build \
 cmake -Wdev -D MPI_CXX_COMPILER:STRING='CC' -D MPI_C_COMPILER:STRING='cc' -D PETSC_DIR:STRING='/global/homes/s/smittal/petsc' -D PETSC_ARCH:STRING='arch-linux-c-debug' -D CMAKE_PREFIX_PATH=/global/homes/s/smittal/petsc -D BUILD_GA:BOOL=ON ../src/

The paths to PETSC_DIR and CMAKE_PREFIX_PATH should be specific to your environment. The values for PETSC_DIR and PETSC_ARCH can be found during a successful PETSc build. 

## Error in GridaPACK build
> -- The C compiler identification is GNU 8.3.0
-- The CXX compiler identification is GNU 8.3.0
-- Cray Programming Environment 2.6.2 C
-- Check for working C compiler: /opt/cray/pe/craype/2.6.2/bin/cc
-- Check for working C compiler: /opt/cray/pe/craype/2.6.2/bin/cc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Detecting C compile features
-- Detecting C compile features - done
-- Cray Programming Environment 2.6.2 CXX
-- Check for working CXX compiler: /opt/cray/pe/craype/2.6.2/bin/CC
-- Check for working CXX compiler: /opt/cray/pe/craype/2.6.2/bin/CC -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Checking MPI ...
-- Found MPI_C: /opt/cray/pe/craype/2.6.2/bin/cc (found version "3.1") 
-- Found MPI_CXX: /opt/cray/pe/craype/2.6.2/bin/CC (found version "3.1") 
-- Found MPI: TRUE (found version "3.1")  
-- MPI_CXX_LIBRARIES: 
-- Checking Boost ...
-- Found Boost 1.70.0 at /usr/common/software/boost/1.70.0/gnu/haswell/lib/cmake/Boost-1.70.0
--   Requested configuration: QUIET REQUIRED COMPONENTS mpi;serialization;random;filesystem;system
-- Found boost_headers 1.70.0 at /usr/common/software/boost/1.70.0/gnu/haswell/lib/cmake/boost_headers-1.70.0
-- Found boost_mpi 1.70.0 at /usr/common/software/boost/1.70.0/gnu/haswell/lib/cmake/boost_mpi-1.70.0
--   libboost_mpi.a
-- Adding boost_mpi dependencies: serialization;headers
-- Found boost_serialization 1.70.0 at /usr/common/software/boost/1.70.0/gnu/haswell/lib/cmake/boost_serialization-1.70.0
--   libboost_serialization.a
-- Adding boost_serialization dependencies: headers
-- Found boost_random 1.70.0 at /usr/common/software/boost/1.70.0/gnu/haswell/lib/cmake/boost_random-1.70.0
--   libboost_random.a
-- Adding boost_random dependencies: system;headers
-- Found boost_system 1.70.0 at /usr/common/software/boost/1.70.0/gnu/haswell/lib/cmake/boost_system-1.70.0
--   libboost_system.a
-- Adding boost_system dependencies: headers
-- Found boost_filesystem 1.70.0 at /usr/common/software/boost/1.70.0/gnu/haswell/lib/cmake/boost_filesystem-1.70.0
--   libboost_filesystem.a
-- Adding boost_filesystem dependencies: headers
-- Boost 1.53 found.
-- Found Boost components:
   mpi;serialization;random;filesystem;system
-- Boost_INCLUDE_DIRS=
-- Boost_LIBRARIES=
-- Checking PETSc ...
-- petsc_lib_dir /global/homes/s/smittal/petsc/arch-linux-c-debug/lib
-- Recognized PETSc install with single library for all packages
-- Performing Test MULTIPASS_TEST_1_petsc_works_minimal
-- Performing Test MULTIPASS_TEST_1_petsc_works_minimal - Failed
-- Performing Test MULTIPASS_TEST_2_petsc_works_allincludes
-- Performing Test MULTIPASS_TEST_2_petsc_works_allincludes - Failed
-- Unable to find library X11
-- Unable to find library quadmath
-- Unable to find library stdc++
-- Performing Test MULTIPASS_TEST_3_petsc_works_alllibraries
CMake Error: The following variables are used in this project, but they are set to NOTFOUND.
Please set them or make sure they are set and tested correctly in the CMake files:
MPI_LIBRARY
    linked by target "cmTC_7c981" in directory /global/homes/s/smittal/GridPACK/build/CMakeFiles/CMakeTmp
PETSC_LIBRARY_SINGLE
    linked by target "cmTC_7c981" in directory /global/homes/s/smittal/GridPACK/build/CMakeFiles/CMakeTmp
CMake Error at /usr/share/cmake/Modules/CheckCSourceRuns.cmake:85 (try_run):
  Failed to configure test project build system.
Call Stack (most recent call first):
  /global/homes/s/smittal/GridPACK/cmake-jedbrown/FindPackageMultipass.cmake:97 (check_c_source_runs)
  /global/homes/s/smittal/GridPACK/cmake-jedbrown/FindPETSc.cmake:293 (multipass_source_runs)
  /global/homes/s/smittal/GridPACK/cmake-jedbrown/FindPETSc.cmake:332 (petsc_test_runs)
  CMakeLists.txt:280 (find_package)
-- Configuring incomplete, errors occurred!

See [CMakeError.log](https://drive.google.com/file/d/1J9eKPRGJyr0r96XwWnU1J7bsz7uXV35w/view?usp=sharing) for details. 

## References
1. Official GridPACK docs: https://www.gridpack.org/wiki/index.php/How_to_Build_GridPACK
2. Software Dependencies: https://www.gridpack.org/wiki/index.php/Software_Required_to_Build_GridPACK