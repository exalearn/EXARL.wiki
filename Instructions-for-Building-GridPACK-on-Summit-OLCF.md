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

4. `cd src && mkdir build`

5. Create a script and save it as `Install_gridpack.sh` with following inputs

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

6. `cd build`
7. `../Install_gridpack.sh`

Result:
```

```

Note; Make sure the below commands are executed in the compute node only.
In case you experience timeout of the interactive job resubmit the interactive
job request and continue.

8. Now run `make -j`

9. Next, `make install` 

10. Test the build execute following.

`export PREFIX=$HOME/GridPack && export OMPI_COMM_WORLD_RANK=1 && export PETSC_DIR="$PREFIX/Petsc_shared/petsc" && export PETSC_ARCH=arch-linux2-c-opt && export GA_DIR=$PREFIX/GA_shared && make test`

Result: You will notice that the parallel test will fail, but the serial test should pass.

11. To verify the parallel code execute the following 

```
cd ../src/applications/powerflow

jsrun -n 4 -a 1 -c 1 -g 1 ./pf.x input_14.xml > log.Test_Powerflow 2>&1

```

# HADREC python 

1. Load the python module: `module load python/3.7-anaconda3`

Result of module load;
```
Currently Loaded Modules:
  1) lsf-tools/2.0   3) darshan-runtime/3.3.0-lite   5) DefApps                7) gcc/9.1.0      9) netlib-lapack/3.9.1             11) boost/1.77.0
  2) hsi/5.0.2.p5    4) xalt/1.2.1                   6) python/3.7-anaconda3   8) cmake/3.21.3  10) spectrum-mpi/10.4.0.3-20210112  12) tmux/3.2a
```

2. `cd $PREFIX`

3. `cd src/GridPACK/python`

4. `export PREFIX=$HOME/GridPack && export GRIDPACK_DIR=$PREFIX/GridPack && export OMPI_COMM_WORLD_RANK=1 && export RHEL_OPENMPI_HACK=yes`

5. Create a conda environment, based on the already loaded python/3.7-anaconda3
```
conda -p /ccs/proj/ast153/<YourUserName>/conda_envs/summit/py37-GridPack python=3.7

conda activate /ccs/proj/ast153/<YourUserName>/conda_envs/summit/py37-GridPack

pip install xmltodict

conda install numpy
```

6. check python version `python -V` , this should be 3.7

7. Clean build : `python setup.py clean`

8. Build : `python setup.py build`

9. Install : `python setup.py install`

10. Test the install, by following steps 
```
cd src/tests

jsrun -n 1 -a 1 -c 1 -g 1 hadrec.py input_tamu500_step005.xml
```

Result of the hadrec output.
```
0: NoPrint status: False
0: NoPrint status: False
[9, 16, 82, 127, 438, 497]
['1 ', '1 ', '1 ', '1 ', '1 ', '1 ']
[]
[]
[7, 262, 265, 232, 9, 82, 127, 389, 438, 497]
----------gridpack test finished-----------------
GridPACK math module configured on 1 processors
```