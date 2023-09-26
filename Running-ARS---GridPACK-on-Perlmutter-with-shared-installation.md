### Environment set up
Allocate a compute node and set up environment variables:

```
salloc -C cpu --qos debug -N 1 -t 30 -c 4  -A m3363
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
srun -n 3 ./ex3 -nox -pc_type asm -mat_type mpiaij -snes_monitor_cancel -snes_monitor_short -ksp_gmres_cgs_refinement_type refine_always
```
Output is:
```
  0 SNES Function norm 5.41468
  1 SNES Function norm 0.295258
  2 SNES Function norm 0.000450229
  3 SNES Function norm 1.38967e-09
Number of SNES iterations = 3
Norm of error 1.49751e-10 Iterations 3
```
### Test global arrays
```
cd /global/common/software/m3363/gpbuildshare/ga/build_ts_so
make checkprogs
(cannot run the tests because it's a read-only file system on the compute nodes)
```
### Test gridpack
```
cd $GRIDPACK_DIR/../build/applications/powerflow
srun -n 3 pf.x input_118.xml
(exarlpm) nid005003:/global/common/software/m3363/gpbuildshare/GridPACK-feature-init-comm/src/build/applications/powerflow (feature/init-comm)*> srun -n 3 pf.x input_118.xml

GridPACK math module configured on 3 processors

Maximum number of iterations: 50

Convergence tolerance: 0.000001
0: I have 49 buses and 63 branches
2: I have 42 buses and 59 branches
1: I have 53 buses and 70 branches
 repeat time = 1

----------test Iteration 0, before PF solve, Tol: 9.638903e-02
  Residual norms for nrs_ solve.
  0 KSP Residual norm 7.190970950247e-03
  1 KSP Residual norm 1.347853257515e-03
  2 KSP Residual norm 4.532559877150e-04
  3 KSP Residual norm 2.913746016136e-04
  4 KSP Residual norm 1.634291034444e-04
...
```
### Test python wrapper
```
cd $GRIDPACK_DIR/../../python/src
srun -n 3 python hello.py

hello.py: hello from process 0 of 3
hello.py: hello from process 1 of 3
hello.py: hello from process 2 of 3

GridPACK math module configured on 3 processors
```
Further python wrapper tests:
```
 srun python hello_comm.py 
hello_comm.py: hello from process 13 of 32, color 1
hello_comm.py: hello from process 23 of 32, color 0
hello_comm.py: hello from process 24 of 32, color 0
hello_comm.py: hello from process 27 of 32, color 0
...
```

```
cp  $GRIDPACK_DIR/../../python/src/tests ~
cd ~/tests
srun -n 1 python  $GRIDPACK_DIR/../../python/src/hadrec.py input_tamu500_step005.xml &> test2.txt


GridPACK math module configured on 1 processors
UEL=1.000000,VOS=1.000000,Tr=0.000000,Vimax=999.000000,Vimin=-999.000000,Tc=0.510000,Tb=2.010000,Tc1=0.000000,Tb1=0.000000,Ka=178.900000,Ta=0.029000,Vamax=999.000000,Vamin=-999.000000,Vrmax=4.480000,Vrmin=-1.790000,Kc=0.110000,Kf=0.000000,Tf=1.000000,Klr=0.000000,Ilr=2.800000
...
[]
[]
[7, 262, 265, 232, 9, 82, 127, 389, 438, 497]
----------gridpack test finished-----------------
```
The above doesn't work with 2 tasks:
```
 srun -n 2 python  $GRIDPACK_DIR/../../python/src/hadrec.py input_tamu500_step005.xml &> test2.txt
[0]PETSC ERROR: --------------------- Error Message --------------------------------------------------------------
[0]PETSC ERROR: See https://petsc.org/release/overview/linear_solve_table/ for possible LU and Cholesky solvers
[0]PETSC ERROR: MatSolverType petsc does not support matrix type mpiaij
[0]PETSC ERROR: See https://petsc.org/release/faq/ for trouble shooting.
[0]PETSC ERROR: Petsc Release Version 3.18.1, Oct 26, 2022
[0]PETSC ERROR: Unknown Name on a pm named nid004823 by tflynn Tue Sep  5 12:02:25 2023
[0]PETSC ERROR: Configure options PETSC_ARCH=pm --with-prefix=./ --with-mpi=1 --with-batch --known-mpi-shared-libraries --with-cc=cc --with-fc=ftn --with-cxx=CC --with-c++-support=1 --with-c-support=0 --with-c-language=C++--with-fortran=0 --with-scalar-type=complex --with-fortran-kernels=1 --with-precision=double --download-superlu_dist --download-suitesparse --download-superlu --download-parmetis --download-metis --download-f2cblaslapack=1 --with-clanguage=c++ --with-shared-libraries=1 --with-x=0 --with-mpirun=srun --with-mpiexec=srun --with-debugging=0
[0]PETSC ERROR: #1 MatGetFactor() at /global/common/software/m3363/gpbuildshare/petsc-3.18.1/src/mat/interface/matrix.c:4727
[0]PETSC ERROR: #2 PCSetUp_LU() at /global/common/software/m3363/gpbuildshare/petsc-3.18.1/src/ksp/pc/impls/factor/lu/lu.c:80
[0]PETSC ERROR: #3 PCSetUp() at /global/common/software/m3363/gpbuildshare/petsc-3.18.1/src/ksp/pc/interface/precon.c:994
[0]PETSC ERROR: #4 KSPSetUp() at /global/common/software/m3363/gpbuildshare/petsc-3.18.1/src/ksp/ksp/interface/itfunc.c:406
[0]PETSC ERROR: #5 KSPSolve_Private() at /global/common/software/m3363/gpbuildshare/petsc-3.18.1/src/ksp/ksp/interface/itfunc.c:825
[0]PETSC ERROR: #6 KSPSolve() at /global/common/software/m3363/gpbuildshare/petsc-3.18.1/src/ksp/ksp/interface/itfunc.c:1071
[0]PETSC ERROR: #7 p_resolveImpl() at /global/common/software/m3363/gpbuildshare/GridPACK-feature-init-comm/src/math/petsc/petsc_linear_solver_implementation.hpp:150
```
### Test powergrid environment (no RL):
```
cd  /global/common/software/m3363/gpbuildshare/powerGridEnv/src/
python test_gridpack_env_39bus.py
```

Output:
```
[(0, 0, 1.0, 0.1), (0, 1, 1.0, 0.1), (0, 2, 1.0, 0.1), (0, 3, 1.0, 0.1), (0, 4, 1.0, 0.1), (0, 5, 1.0, 0.1), (0, 6, 1.0, 0.1), (0, 7, 1.0, 0.1), (0, 8, 1.0, 0.1)]
-----------------root path of the rlgc: /global/common/software/m3363/gpbuildshare/powerGridEnv
!!!!!!!!!-----------------start the env

GridPACK math module configured on 1 processors
** PETSc DEPRECATION WARNING ** : the option -pc_factor_mat_solver_package is deprecated as of version 3.9 and will be removed in a future release. Please use the option -pc_factor_mat_solver_type instead. (Silence this warning with -options_suppress_deprecated_warnings)
** PETSc DEPRECATION WARNING ** : the option -pc_factor_mat_solver_package is deprecated as of version 3.9 and will be removed in a future release. Please use the option -pc_factor_mat_solver_type instead. (Silence this warning with -options_suppress_deprecated_warnings)
(7,)
/global/homes/t/tflynn/.local/perlmutter/tensorflow2.9.0/lib/python3.9/site-packages/gym/spaces/box.py:227: UserWarning: WARN: Casting input x to numpy array.
  logger.warn("Casting input x to numpy array.")
------------------- Total steps: 50, Episode total reward without any load shedding actions:  -6436.898122330249
```
300 bus example:
```
cd  /global/common/software/m3363/gpbuildshare/powerGridEnv/src/
python test_gridpack_env_300bus.py
```
Output:
```
/global/common/software/m3363/gpbuildshare/powerGridEnv/src/test_gridpack_env_300bus.py:7: DeprecationWarning: The parser module is deprecated and will be removed in future versions of Python
  import sys, os, time, parser, math
[(0, 0, 1.0, 0.1), (0, 1, 1.0, 0.1), (0, 2, 1.0, 0.1), (0, 3, 1.0, 0.1), (0, 4, 1.0, 0.1), (0, 5, 1.0, 0.1), (0, 6, 1.0, 0.1), (0, 7, 1.0, 0.1), (0, 8, 1.0, 0.1)]
-----------------root path of the rlgc: /global/common/software/m3363/gpbuildshare/powerGridEnv
!!!!!!!!!-----------------start the env
 in THISS cond
 in THISS cond
 in THISS cond
 in THISS cond
 in THISS cond
 in THISS cond
 in THISS cond
finished loading npz file
ob_dim:  142 ac_dim:  34
finished loading the weights to the policy network
Fault tuple is  (0, 0, 1.0, 0.08)
 in THISS cond
 in THISS cond
 in THISS cond
 in THISS cond
 in THISS cond
 in THISS cond
 in THISS cond
-----one episode testing finished without AI-provided actions, total steps: 61 total reward:  -60786.18944545361
------------------- Episode total reward with AI provided actions:  -60786.18944545361
Fault tuple is  (0, 0, 1.0, 0.08)
 in THISS cond
 in THISS cond
 in THISS cond
 in THISS cond
 in THISS cond
 in THISS cond
 in THISS cond
/global/homes/t/tflynn/.local/perlmutter/tensorflow2.9.0/lib/python3.9/site-packages/gym/spaces/box.py:227: UserWarning: WARN: Casting input x to numpy array.
  logger.warn("Casting input x to numpy array.")
-----one episode testing finished without any load shedding, total steps: 61 total reward:  -63293.90820762723
------------------- Episode total reward without any action:  -63293.90820762723
--------- GridPACK HADREC APP MODULE deallocated ----------
!!!!!!!!!-----------------finished gridpack env testing
```

### Test ARS (39 bus)
```
cd ~ # We cannot run from `gpbuildshare` on the node, as the filesystem is mounted read-only on compute nodes.
# note that in the below command, it is important that the default number of cores is more than 5.
srun --ntasks-per-node 1 python /global/common/software/m3363/gpbuildshare/powerGridEnv/src/ars_rand_faultandpf_cases_LSTM_gridpack_general.py --cores 8 --n_iter 40 
```
Output:
```
/global/common/software/m3363/gpbuildshare/powerGridEnv/src/ars_rand_faultandpf_cases_LSTM_gridpack_general.py:17: DeprecationWarning: The parser module is deprecated and will be removed in future versions of Python
  import sys, os, time, parser, math
2023-09-14 08:33:12,484 INFO worker.py:1538 -- Started a local Ray instance.
-----------------root path of the rlgc: /global/u2/t/tflynn
Logging data to outputs_training/ars_39_bussys_1_pf_5_faultbus_1_dur_lstm_gridpack_v2/log.txt
Creating deltas table.
Created deltas table.
Initializing multidirection workers.

------------!!!! workers allocation: 

------------!!!! total cores: 8  , total directions: 32 ,  onedirection_numofcasestorun:  5
------------!!!! num_workers: 1 ,  repeat:  32 , remain: 0

------------!!!!  

Initializing policy.
Initializing optimizer.
Initialization of ARS complete.
Total Time Initialize ARS: 5.36170220375061
select_faultbuses_id:   [4 2 3 1 0]
select_pfcases_id:   [0]
select_fault_cases_tuples:   [(0, 4, 1.0, 0.08), (0, 2, 1.0, 0.08), (0, 3, 1.0, 0.08), (0, 1, 1.0, 0.08), (0, 0, 1.0, 0.08)]
(SingleRolloutSlaver pid=1801399) 
(SingleRolloutSlaver pid=1801399) GridPACK math module configured on 1 processors
(SingleRolloutSlaver pid=1801399) ** PETSc DEPRECATION WARNING ** : the option -pc_factor_mat_solver_package is deprecated as of version 3.9 and will be removed in a future release. Please use the option -pc_factor_mat_solver_type instead. (Silence this warning with -options_suppress_deprecated_warnings)
(SingleRolloutSlaver pid=1801489) 
(SingleRolloutSlaver pid=1801489) GridPACK math module configured on 1 processors
(SingleRolloutSlaver pid=1801489) ** PETSc DEPRECATION WARNING ** : the option -pc_factor_mat_solver_package is deprecated as of version 3.9 and will be removed in a future release. Please use the option -pc_factor_mat_solver_type instead. (Silence this warning with -options_suppress_deprecated_warnings)
(SingleRolloutSlaver pid=1801552) 
(SingleRolloutSlaver pid=1801552) GridPACK math module configured on 1 processors
(SingleRolloutSlaver pid=1801552) ** PETSc DEPRECATION WARNING ** : the option -pc_factor_mat_solver_package is deprecated as of version 3.9 and will be removed in a future release. Please use the option -pc_factor_mat_solver_type instead. (Silence this warning with -options_suppress_deprecated_warnings)
(SingleRolloutSlaver pid=1801489) IN this cond
(SingleRolloutSlaver pid=1801489) IN this cond
(SingleRolloutSlaver pid=1801489) IN this cond
(SingleRolloutSlaver pid=1801489) IN this cond
(SingleRolloutSlaver pid=1801489) IN this cond
(SingleRolloutSlaver pid=1801489) IN this cond
...
```


### Test ARS (300 bus)
```
cd ~ # We cannot run from `gpbuildshare` on the node, as the filesystem is mounted read-only on compute nodes.
# note that in the below command, it is important that the default number of cores is more than 5.
srun --ntasks-per-node 1 python /global/common/software/m3363/gpbuildshare/powerGridEnv/src/ars_rand_faultandpf_cases_LSTM_gridpack_general_300.py --cores 8 --n_iter 40 
```
Output:
```

```
