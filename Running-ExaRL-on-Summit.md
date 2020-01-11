## **Computing Environment Instructions for Summit**


module purge
module load cuda/10.1.168
module load gcc/.8.1.1-cuda10 spectrum-mpi
module load ibm-wml-ce
 
#Clone the IBM CE environment:
conda create --name exarl_summit --clone ibm-wml-ce-1.6.2-0
conda activate exarl_summit
 
python -m pip install mpi4py plotly
 
cd ..
git clone https://github.com/openai/gym.git
cd gym
vi setup.py ==> delete everything about opencv-python (2 places)
pip install -e ./ --prefix /ccs/home/<user>/.conda/envs/exarl_summit
​
cd ../ExaRL
vi setup.py ==> delete gym (otherwise the unedited gym version will be pulled …)(could skip)
pip install -e ./ --prefix /ccs/home/<user>/.conda/envs/exarl_summit
​
export PYTHONPATH=/ccs/home/<user>/path/to/ExaRL/gym:$PYTHONPATH
pip install -e ./ --prefix /ccs/home/<user>/.conda/envs/exarl_summit
`