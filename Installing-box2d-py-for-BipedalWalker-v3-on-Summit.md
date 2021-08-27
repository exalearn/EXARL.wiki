List of system modules:
```
Currently Loaded Modules:
  1) gcc/10.2.0   2) spectrum-mpi/10.4.0.3-20210112   3) cuda/10.2.89   4) open-ce/1.1.3-py38-0 (H)   5) git-lfs/2.11.0
```
Installation instructions:

```
git clone https://github.com/pybox2d/pybox2d -b 2.3.1
cd pybox2d/
CXX=`which g++` CC=`which gcc` python setup.py build
CXX=`which g++` CC=`which gcc` python setup.py install
```