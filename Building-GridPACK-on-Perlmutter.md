
First, copy the gpbuild folder into the home directory:  
```rsync -rl --info=progress2 /global/common/software/m3363/gpbuildpm ~```  

## Build process

### 0. Boost with MPI
```
cd ~/gpbuildpm
module load gpu
module load cmake
module load python
tar xvzf boost*.tar.gz
cp mpi.jam boost_1_80_0/tools/build/src/tools/mpi.jam
cd boost_1_80_0
./bootstrap.sh  --with-libraries=mpi --prefix=$HOME/gpbuildpm
cp ../project-config.jam project-config.jam
./b2 --debug-configuration --debug-building -d+2 2>&1 | tee  output.txt
cd libs/mpi/build
../../../b2 --debug-building -d+2 --debug-configuration 2>&1 | tee output.txt
cd ../../../
cd libs/random/build
../../../b2 --debug-building -d+2 --debug-configuration 2>&1 | tee output.txt
cd ../../../
cd libs/filesystem/build
../../../b2 --debug-building -d+2 --debug-configuration 2>&1 | tee output.txt
cd ../../../
cd libs/system/build
../../../b2 --debug-building -d+2 --debug-configuration 2>&1 | tee output.txt
cd ../../../
./b2 install | tee output.txt
```
### 1. GlobalArrays
```
cd ~/gpbuildpm
tar xvzf ga-5.8.tar.gz
cd ga-5.8
mkdir build_ts_so
cp ../build_csh_ga build_ts_so/build_csh
cd build_ts_so
# Edit build_csh to reflect your home directory
source build_csh 2>&1 | tee output.txt
make 2>&1 | tee output-make.txt
make install 2>&1 | tee output-make.txt
```
### 2. PETSc
```
cd ~/gpbuildpm
module load gpu
module load cmake
module load python
tar xvzf petsc-3.18.1.tar.gz
cp build_csh_petsc petsc-3.18.1/build_csh
cd petsc*/
chmod +x build_csh
./build_csh 
make PETSC_DIR=/global/u2/t/tflynn/gpbuildpm/petsc-3.18.1 PETSC_ARCH=pm all
```
### 3. GridPACK
TODO

### 3. GridPACK Python Wrapper
TODO

## Tests

### Boost MPI
```
cd ~/gpbuildpm/boost_mpi_test
salloc -C gpu --qos debug -N 1 -t 10 -c 4  -A m3363
module load gpu
module load cmake
module load python
CC -I../include -L../lib -lboost_mpi -lboost_serialization test.cpp -o test
LD_LIBRARY_PATH=$HOME/gpbuildpm/lib:$LD_LIBRARY_PATH srun -n 4 ./test
I am process 1 of 4.
I am process 2 of 4.
I am process 0 of 4.
I am process 3 of 4.
```
### PETSc (seems to be working)
```
salloc -C gpu --qos debug -N 1 -t 10 -c 4  -A m3363
module load gpu
module load cmake
module load python
export PETSC_DIR=$HOME/gpbuildpm/petsc-3.18.1/
export PETSC_ARCH=pm
cd ~/gpbuildpm/petsc-3.18.1/src/snes/tutorials

make ex3

srun -n 3 ./ex3 -nox -pc_type asm -mat_type mpiaij -snes_monitor_cancel -snes_monitor_short -ksp_gmres_cgs_refinement_type refine_always

Output:

atol=1e-50, rtol=1e-08, stol=1e-08, maxit=50, maxf=10000
  0 SNES Function norm 5.41468
  1 SNES Function norm 0.295258
  2 SNES Function norm 0.000450229
  3 SNES Function norm 1.38967e-09
Number of SNmpi serialization random filesystem systemES iterations = 3
Norm of error 1.49751e-10 Iterations 3
```
### GlobalArrays
```
make checkprogs
salloc -C cpu --qos debug -N 1 -t 30 -c 4  -A m3363
make check MPIEXEC="srun -n 2"
(most tests pass, some fail)
```
### GridPACK (seems to be working)
TODO

### GridPACK Python Wrapper (seems to be working)
TODO

### powerGridEnv

TODO

## References
