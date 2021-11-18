## Load modules
> module purge \
 module load gcc \
 module load boost \
 module load ga/5.7 \
 module load petsc-real-64/3.11.2 \
 module load parmetis/4.0.3

## Clone GridPack
> git clone https://github.com/GridOPTICS/GridPACK.git

## Build using cmake
> cd GridPACK \
 mkdir build && cd build \
 cmake -D BUILD_GA:BOOL=ON ../src/


