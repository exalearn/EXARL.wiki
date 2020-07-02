### 1. To setup the proper conda environment for ExaRL
   Follow the instructions on [Running ExaRL on Summit](https://github.com/exalearn/ExaRL/wiki/Running-ExaRL-on-Summit) <br/>
   >`source /ccs/proj/ast153/ExaLearn/set_summit_env.sh`<br/>
   >`conda activate exarl_summit`<br/>

### 2. Clone the ExaRL repo with the submodules:<br/>
   >`git clone --recursive https://github.com/exalearn/ExaRL.git`

   If you already have the ExaRL repo and need to update the submodules, please use:<br/>
   >`cd ExaRL`<br/>
   >`git submodule update --init --recursive`

### 3. Compile the TDLG simulator:<br/>
   CPU version:
   >`vi ./envs/env_vault/LibTDLG/TDLG_CPU/Makefile`<br/>

   Make sure the following setting is used. Explicitly point the linker to use the system libgopenmp.so.1 (`module list` will show you the specific version) in CFLAGS setting:<br/>
   >`CFLAGS = -std=c++17 -I./ -DPREC_FP32 -DOMP -fopenmp -fvisibility=default -O2 -Wl,-rpath,/sw/summit/gcc/8.1.1-cuda10.1.168/lib64/`<br/>

   Save the above Makefile settings and compile:<br/>
   **CPU version:**
   >`vi ./envs/env_vault/LibTDLG/TDLG_CPU/Makefile`<br/>

   make sure the following settings are used.<br/>
   >`CFLAGS = -std=c++17 -I./ -DPREC_FP32 -DOMP -fvisibility=default -O2`<br/>
   >`LFLAGS = -lm -lgomp`

   save the above Makefile, and compile:<br/>
   >`cd ./envs/env_vault/LibTDLG/TDLG_CPU/`<br/>
   >`make`

   **GPU version:**
   >`vi ./envs/env_vault/LibTDLG/TDLG_GPU/Makefile`<br/>

   make sure the following two settings are used. change the cuda version accordingly in LFLAGS setting: (below setting examples use cuda version 10.1.243. `module list` will show the specific version currently used.) <br/>
   > `LFLAGS = -lm -L/sw/summit/cuda/10.1.243/lib64 -lcudart -lcuda`<br/>
   >`CUDA_FLAGS = -arch=sm_70`
   
   Save the above Makefile settings and compile:<br/>
   >`cd ./envs/env_vault/LibTDLG/TDLG_GPU/`<br/>
   >`make`

   Detailed instruction could be found [here](https://github.com/exalearn/LibTDLG/tree/06c1e7428c65e2332f46a91bc7fbf78b8655e937)

### 4. Update the TDLG configuration:<br/>
   > `vim ./envs/env_vault/env_cfg/ExaLearnBlockCoPolymerTDLG-v3.json` <br/>
   Modify `app_core` to either "cpu" (in that case, you may update the `app_threads` value accordingly) or "gpu".

### 5. Try a testing run:<br/>
   >`cd ../../../../`<br/>
   >`python driver/driver_example.py  --env 'ExaLearnBlockCoPolymerTDLG-v0' --n_episodes 10`
