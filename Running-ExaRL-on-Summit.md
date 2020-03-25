## Computing Environment Instructions for Summit

### module loading
module purge \
module load cuda/10.1.168 \
module load gcc/.8.1.1-cuda10 spectrum-mpi \
module load ibm-wml-ce 

### clone the IBM CE environment
conda create --name exarl_summit --clone ibm-wml-ce-1.6.2-0 \
conda activate exarl_summit 

### install python libraries (can be moved into setup?)
python -m pip install mpi4py plotly

### customize gym library for Summit
cd .. \
git clone https://github.com/openai/gym.git \
cd gym \
vi setup.py ==> delete everything about opencv-python (2 places) \
pip install -e ./ --prefix /ccs/home/$USER/.conda/envs/exarl_summit \
​\
cd ../ExaRL \
vi setup.py ==> delete gym (otherwise the unedited gym version will be pulled …)(could skip) \
pip install -e ./ --prefix /ccs/home/$USER/.conda/envs/exarl_summit \
​\
export PYTHONPATH=/ccs/home/<user>/path/to/ExaRL/gym:$PYTHONPATH \
pip install -e ./ --prefix /ccs/home/$USER/.conda/envs/exarl_summit

### running a job
1. Get an interactive allocation (using "gpumps" option is important \ 
when multiple processes are used): \
bsub -Is -alloc_flags "gpumps" -P ast153 -nnodes 1 -W 2:00 $SHELL \

2. Set environment, for example, after activating the conda environment, \
I set the two variables (additionally, you may also have to set PYTHONPATH again): \
conda activate exarl_summit \
export OMP_NUM_THREADS=1 \
export CUDA_SET_DEVICES=0 (single GPU is used at present) \

3. Run the job after getting an allocation: \
​\
jsrun --nrs 1 --tasks_per_rs 32 --cpu_per_rs 32 --gpu_per_rs 1 --rs_per_host 1 --latency_priority CPU-CPU --launch_distribution packed --bind packed:1 python <...>
​\
Check the impact of some important jsrun arguments from: https://jsrunvisualizer.olcf.ornl.gov \
If the GPU is used, then after your job completes, there will be some messages \
like the following: \

​\
...
Placeholder: (Placeholder): /job:localhost/replica:0/task:0/device:GPU:0
Placeholder_1: (Placeholder): /job:localhost/replica:0/task:0/device:GPU:0
Placeholder_2: (Placeholder): /job:localhost/replica:0/task:0/device:GPU:0
Placeholder_3: (Placeholder): /job:localhost/replica:0/task:0/device:GPU:0
Placeholder_4: (Placeholder): /job:localhost/replica:0/task:0/device:GPU:0
Placeholder_5: (Placeholder): /job:localhost/replica:0/task:0/device:GPU:0
...
​\

Summit user-guide: https://docs.olcf.ornl.gov/systems/summit_user_guide.html

### Known issues
1. The Python logging module can cause heavy slowdowns due to I/O overhead.
