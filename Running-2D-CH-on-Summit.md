# Load Modules
module purge \
module load gcc \
module load cmake \
module load boost \
module load cuda 

# Conda install
conda install numpy scipy matplotlib pyyaml setuptools cmake cffi typing pandas 

# install PyTorch and mpi4py

# Build 

cd [/PATH/TO]/cahnhilliard_2d/cpp \
mkdir build/ \
cd build/  \

cc=gcc \
cxx=g++ \
cflags="-O3 -fopenmp" \
cxxflags="-std=gnu++11 -O3 -fopenmp"  \
cmake -DCMAKE_C_FLAGS="${cflags}" \
      -DCMAKE_CXX_FLAGS="${cxxflags}" \
      -DCMAKE_CXX_COMPILER=${cxx} \
      -DCMAKE_C_COMPILER=${cc} \
      -DCMAKE_INSTALL_PREFIX=${PWD}/../install \
      .. \
make
