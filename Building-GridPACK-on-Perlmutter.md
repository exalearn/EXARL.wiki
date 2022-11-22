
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
TODO

### 2. PETSc
TODO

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
TODO

### GridPACK (seems to be working)
TODO

### GridPACK Python Wrapper (seems to be working)
TODO

### powerGridEnv

TODO

## References
