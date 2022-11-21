
First, copy the gpbuild folder into the home directory:  
```rsync -rl --info=progress2 /global/common/software/m3363/gpbuild ~```  
There shouldn't be any need to edit any of the files in ~/gpbuild after copying, as they should be setup to install into $HOME/gpbuild.
## Build process

### 0. Boost with MPI
### 1. GA build
TODO
### 2. PETSc
TODO
#### Modify build_csh script in Gridpack directory to update the library paths
TODO

### 3. GridPACK
TODO
This will install GridPACK to `$HOME/gpbuild/GridPACK/src/gridpack-install`

### 3. GridPACK Python Wrapper
TODO
## Tests

### PETSc (seems to be working)
TODO
Output of `srun -n 1 ./ex1 -ksp_gmres_cgs_refinement_type refine_always -snes_monitor_short`
TODO
Output of `srun -n 3 ./ex3 -nox -pc_type asm -mat_type mpiaij -snes_monitor_cancel -snes_monitor_short -ksp_gmres_cgs_refinement_type refine_always`:
TODO
### GridPACK (seems to be working)
TODO
Output:
TODO
### GridPACK Python Wrapper (seems to be working)
TODO
Output of `srun -n 3 python src/hello.py`: (seems to be working)
TODO
Output of `srun -n 3 python src/task_manager.py`: (seems to be working)
TODO

Output of `srun python setup.py test` (seems to be working)
TODO
### powerGridEnv
TODO
Output of `srun python test_gridpack_env_39bus.py`: (seems to be working)
TODO
#### Running the RL code on one node
TODO

#### Running the RL code on multiple nodes
TODO

## References
1. Official GridPACK docs: https://www.gridpack.org/wiki/index.php/How_to_Build_GridPACK
2. Software Dependencies: https://www.gridpack.org/wiki/index.php/Software_Required_to_Build_GridPACK
