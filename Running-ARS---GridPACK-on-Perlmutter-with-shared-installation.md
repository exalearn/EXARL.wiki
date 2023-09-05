Allocate a compute node and set up environment variables:

```
module load gpu
module load cmake
module load python
module load tensorflow
conda activate exarlpm
export BASEDIR=/global/common/software/m3363/gpbuildshare/
export GRIDPACK_DIR=$BASEDIR/GridPACK-feature-init-comm/src/gridpack-install
export PYTHONPATH="${GRIDPACK_DIR}/lib/python:${PYTHONPATH}"
export PYTHONPATH="${GRIDPACK_DIR}/lib/python/gridpack_hadrec-0.0.1-py3.9-linux-x86_64.egg:${PYTHONPATH}"
export PATH=$BASEDIR/GridPACK-feature-init-comm/src/gridpack-install/bin:$PATH
export BOOST_DIR=$BASEDIR
export LD_LIBRARY_PATH=$BOOST_DIR/lib:$LD_LIBRARY_PATH
export PETSC_DIR=$BASEDIR/petsc-3.18.1/
export PETSC_ARCH=pm
export LD_LIBRARY_PATH=$BASEDIR/ga/build_ts_so/lib:$LD_LIBRARY_PATH
```

### Test Boost MPI modules
```
cd /global/common/software/m3363/gpbuildshare/boost_mpi_test
LD_LIBRARY_PATH=/global/common/software/m3363/gpbuildshare/lib:$LD_LIBRARY_PATH srun -n 4 ./test
```
### Test PETSC
```
cd $PETSC_DIR/src/snes/tutorials
```