# Computing Environment Instructions for Summit

## Method 1:
### Source the script to load modules and set environment variables
`source /ccs/proj/ast153/ExaLearn/set_summit_env.sh`
### Clone the conda environment from project directory (you have to clone it only once!)
`conda create --name exarl_summit --clone /ccs/proj/ast153/ExaLearn/.conda/envs`
### If you have already cloned the environment, activate it
`conda activate exarl_summit` \
\
Now you should have the basic dependencies installed to run EXARL. 
If you need to install additional dependencies, install them in your local copy of the environment. \
[[Please do not modify the shared environment unless you exactly know what you are doing!]]

## Method 2:
### module loading
module purge \
module load cuda/10.1.168 \
module load gcc/.8.1.1-cuda10 spectrum-mpi \
module load ibm-wml-ce 

### clone the IBM CE environment
conda create --name exarl_summit --clone ibm-wml-ce-1.7.0-1 \
(NB: Please use the default version of ibm-wml-ce-<version>, check \
`module avail ibm-wml-ce`)
conda activate exarl_summit 

### install python libraries (can be moved into setup?)
python -m pip install plotly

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
when multiple processes and GPUs are involved): \
`bsub -Is -alloc_flags "gpumps" -P ast153 -nnodes 1 -W 2:00 $SHELL`

2. Set environment, for example, after activating the conda environment, \
I set the two variables (additionally, you may also have to set PYTHONPATH again): \
`conda activate exarl_summit`\
`export OMP_NUM_THREADS=1`\
`export CUDA_VISIBLE_DEVICES=0 (single GPU is used at present)` \
If you want to use CPU for training, don't set CUDA_VISIBLE_DEVICES and pass \
`--gpu_per_rs` as 0 in the following jsrun command (to avoid incurring any GPU \
startup overhead if GPU is not used).

3. Run the job after getting an allocation: \
​`jsrun --nrs 1 --tasks_per_rs 32 --cpu_per_rs 32 --gpu_per_rs 1 --rs_per_host 1 --latency_priority CPU-CPU --launch_distribution packed --bind packed:1 python <...>`
​
Check the impact of some important jsrun arguments from: https://jsrunvisualizer.olcf.ornl.gov
or use https://jobstepviewer.olcf.ornl.gov \
If the GPU is used, then after your job completes, there will be some messages \
from TensorFlow (assuming device logging is enabled when TF is configured), like the \
following (note the `GPU:0`, in case CPU is used, it would be `CPU:0`):

`...
Placeholder: (Placeholder): /job:localhost/replica:0/task:0/device:GPU:0
Placeholder_1: (Placeholder): /job:localhost/replica:0/task:0/device:GPU:0
Placeholder_2: (Placeholder): /job:localhost/replica:0/task:0/device:GPU:0
Placeholder_3: (Placeholder): /job:localhost/replica:0/task:0/device:GPU:0
Placeholder_4: (Placeholder): /job:localhost/replica:0/task:0/device:GPU:0
Placeholder_5: (Placeholder): /job:localhost/replica:0/task:0/device:GPU:0
...`

Summit user-guide: https://docs.olcf.ornl.gov/systems/summit_user_guide.html

### Known issues
1. The Python logging module can cause heavy slowdowns due to I/O overhead.

2. [[[Needs confirmation]]] When exclusively using CPU(s) for training, you may not be able \
to assign all possible processor threads of a node (for e.g., an IBM AC922 node in Summit has \
42 cores over two sockets, and each core can have up to 4 active threads) to MPI, as \
the underlying Keras platform may use multiprocessing module to spawn extra threads. 
