**Computing Environment Intructions**

ExaRL is configured for the [Cori GPU](https://docs-dev.nersc.gov/cgpu) cluster
at NERSC. It is built as Docker container, which is executed using
[Shifter](https://www.nersc.gov/research-and-development/user-defined-images/).
The image is uploaded to the [NERSC private
registry](https://docs.nersc.gov/development/shifter/how-to-use/#using-nerscs-private-registry)
under the name `registry.services.nersc.gov/friesen/exarl:0.1`. (The `0.1` is a
meainingless version number, and the image itself is often updated with the
latest version of the code built from the GitHub repository.)

The image contains the ExaRL code in the directory `/ExaRL.git`. To run the
code with 4 MPI processes, and 1 GPU per process (4 GPUs total) on Cori GPU:

```
#!/bin/bash
#SBATCH -C gpu
#SBATCH -n 4
#SBATCH -c 10
#SBATCH --gpus-per-task=1
#SBATCH -N 1
#SBATCH -t 10
#SBATCH -J ExaRL-benchmark-devel_v0.4_40c4g
#SBATCH -o ExaRL-benchmark-devel_v0.4_40c4g.%j.out
#SBATCH -L cfs
#SBATCH -A m1759
#SBATCH -q special
#SBATCH --image=registry.services.nersc.gov/friesen/exarl:0.1

export SLURM_CPU_BIND="cores"

srun shifter /bin/bash -c \
  "cd /ExaRL.git && \
  python3 \
    driver/driver_example.py \
    --output_dir /global/cfs/cdirs/m3363/exarl-profiling/devel_v0.4/corigpu \
    --env ExaLearnBlockCoPolymerTDLG-v3 \
    --n_episodes 10 \
    --n_steps 100 \
    --learner_type impala \
    --agent DQN-v0 \
    --model_type LSTM"
```

Note that the argument of `--output_dir` must be specified, and must be a NERSC
file system location, otherwise the code will fail because it will attempt to
write the output to the PWD which will be `/ExaRL.git` in the image, which is
read-only (along with the rest of the contents of the image).

One can determine which git commit version of the ExaRL code is in the image by
running

```
shifter /bin/bash -c "cd /ExaRL.git && git rev-parse --short HEAD"
```
