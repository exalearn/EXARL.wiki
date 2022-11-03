The objective of this entry is to present how to add new environments and agents to ExaRL _without_ having to add them directly to the repository.  But first, the following is a quick reminder of how we currently add a new agent.

## Adding to the repository
The current process is to add the new env/agent python file to the the appropriate env/agent vault.  In this case, we will demonstrate with new_agent in my_new_agent.py and new_env in my_new_env.py.  The following shows the file tree.
```
📦exarl
 ┣ 📂agents
 ┃ ┣ 📂agent_vault
 ┃ ┃ ┣ 📜ddpg.py
 ┃ ┃ ┣ 📜dqn.py
 ┃ ┃ ┣ 📜my_new_agent.py
 ┃ ┃ ┗ 📜__init__.py
 ┃ ┣ 📜__init__.py
 ┃ ┗ 📜registration.py
 ┣ 📂envs
 ┃ ┣ 📂env_vault
 ┃ ┃ ┣ 📜ExaCartpoleStatic.py
 ┃ ┃ ┣ 📜ExaParabola.py
 ┃ ┃ ┣ 📜my_new_env.py
 ┃ ┃ ┗ 📜__init__.py
 ┃ ┗ 📜__init__.py
 ┣ 📂...
 ┗ 📜__init__.py
```
A new agent will typically start like the following:
```python
# exarl/agents/agent_vault/my_new_agent.py
import exarl
from exarl.utils.globals import ExaGlobals

logger = ExaGlobals.setup_logger(__name__)

class new_agent(exarl.ExaAgent):
...
```
Or a new environment:
```python
# exarl/envs/env_vault/my_new_env.py
import gym
import exarl as erl
from exarl.utils.globals import ExaGlobals

class new_env(gym.Env):
...
```
Once this is complete, we add the appropriate entries to the __init__.py files in both the agents/envs and vault dirs.  The following is an example for adding an agent:
```python
# exarl/agents/__init__.py
from exarl.agents.registration import register, make
from exarl.utils.globals import ExaGlobals
try:
    agent = ExaGlobals.lookup_params('agent')
except:
    agent = None

# MY_NEW_AGENT-v0 is the name used on command line and in the config files
# new_agent is the name of the agent class
if agent == 'MY_NEW_AGENT-v0':
    register(
        id=agent,
        entry_point='exarl.agents.agent_vault:new_agent'
    )
...
```
```python
# exarl/agents/agent_vault/__init__.py
from exarl.utils.globals import ExaGlobals
try:
    agent = ExaGlobals.lookup_params('agent')
except:
    agent = None

# MY_NEW_AGENT-v0 matches exarl/agents/__init__.py
# exarl.agents.agent_vault.my_new_agent is the path to the file
# new_agent is the name of the class
if agent == 'MY_NEW_AGENT-v0':
    from exarl.agents.agent_vault.my_new_agent import new_agent
...
```
To add a new agent, we essentially add the new agent to the agents_vault module and then add an entry in the exarl agent registry.  The name given in the registry is then used to find the appropriate configuration file and to instantiate the agent.

Envs are similar with the exception being we add them to the gym registry rather than an exarl one.

```python
# exarl/envs/__init__.py
from gym.envs import registration
from gym.envs.registration import register
from exarl.utils.globals import ExaGlobals
try:
    env = ExaGlobals.lookup_params('env')
except:
    env = None

# MY_NEW_ENV-v0 is the name used on command line and in the config files
# new_env is the name of the env class
if env == 'MY_NEW_ENV-v0':
    register(
        id=env,
        entry_point='exarl.envs.env_vault:new_env',
    )
...
```
And the __init__.py file in the env vault:
```python
# exarl/envs/env_vault/__init__.py
from exarl.utils.globals import ExaGlobals
try:
    env = ExaGlobals.lookup_params('env')
except:
    env = None

# MY_NEW_ENV-v0 matches exarl/envs/__init__.py
# exarl.envs.env_vault.my_new_env is the path to the file
# new_env is the name of the class
if env == 'MY_NEW_ENV-v0':
    from exarl.envs.env_vault.my_new_env import new_env
...
```
With this complete, the next step is to add a configuration file to the config folder with a corresponding registry name as follows:
```
📦exarl
 ┣ 📂...
 ┣ 📂config
 ┃ ┣ 📂agent_cfg
 ┃ ┃ ┣ 📜DDPG-v0.json
 ┃ ┃ ┣ 📜DQN-v0.json
 ┃ ┃ ┣ 📜MY_NEW_AGENT-v0.json
 ┃ ┃ ┗ 📜default_agent_cfg.json
 ┃ ┣ 📂env_cfg
 ┃ ┃ ┣ 📜ExaCartPoleStatic-v0.json
 ┃ ┃ ┣ 📜ExaParabola-v0.json
 ┃ ┃ ┣ 📜MY_NEW_ENV-v0.json
 ┃ ┃ ┗ 📜default_env_cfg.json
 ┃ ┣ 📂model_cfg
 ┃ ┃ ┣ 📜AC.json
 ┃ ┃ ┣ 📜LSTM.json
 ┃ ┃ ┣ 📜MLP.json
 ┃ ┃ ┗ 📜default_model_cfg.json
 ┃ ┣ 📂workflow_cfg
 ┃ ┃ ┣ 📜async.json
 ┃ ┃ ┣ 📜default_workflow_cfg.json
 ┃ ┃ ┗ 📜sync.json
 ┃ ┗ 📜learner_cfg.json
 ┣ 📂...
```
## Using agents and envs outside of the repository
To use agents and envs that are not part of the exarl repository, we will need to add them to the appropriate registries and make their configurations files available.  To do this we need a python module like the following:
```
📦outer_agent_module
 ┣ 📂agent_cfg
 ┃ ┗ 📜OUTER_AGENT-v0.json
 ┣ 📜__init__.py
 ┗ 📜outer_agent.py
```
The outer agent are constructed the same way as the agents within the repository importing exarl.  In the __init__.py file we register the agent as follows:
```python
# outer_agent_module/__init__.py
try:
    from exarl.agents.registration import register
    register(id='OUTER_AGENT-v0', entry_point='outer_agent_module.outer_agent:new_agent')
    print("Registered External Agent!")
except:
    print("Could not register external agent with ExaRL!")
```
The configuration file can reside in the module directory in a file tree as if it were in exarl/config.  That is, exarl will look for an agent configuration file in _module-path_/agent_cfg and model configuration in _model-path_/model_cfg.

To create external envs follows similarly:
```
📦outer_env_module
 ┣ 📂env_cfg
 ┃ ┗ 📜OUTER_ENV-v0.json
 ┣ 📜__init__.py
 ┗ 📜outer_env.py
```
The __init__.py file follows.  Notice how we add to the gym registry as opposed to the exarl agent register.
```python
# outer_env_module/__init__.py
try:
    from gym.envs.registration import register
    register(id='OUTER_ENV-v0', entry_point='outer_env_module.outer_env:new_env')
    print("Registered External Env!")
except:
    print("Could not register external env with gym!")
```

## Running your new agent/env
We have added new flags to enable running external agents/envs:

* load_agent_module - this will have exarl import an agent calling the agent's __init__.py file adding it to the exarl registry
* load_agent_path - this path is added to the path to search for python agent modules
* load_env_module - this will have exarl import an env calling the env's __init__.py file adding it to the gym registry
* load_env_path - this path is added to the path to search for python env modules

There are three options to run a new agent/env that is outside the repository using these flags:
1. Install new module - when the module is installed only load_agent/env_module is required since the module is installed.
2. Put new module in the same directory as exarl and run from this dir - in this case only load_agent/env_module is required since python will pick up modules in the current dir.
3. Specify both the module and the path - this case allows the most flexibility as the module doesn't have to be installed or in any particular dir.

The following is an example command line using option 3:
```
srun -N 1 -n 1 python exarl/driver --load_agent_path ../outer_agent_module --load_agent_module outer_agent_module --agent OUTER-AGENT-v0 --n_episodes 100 --n_steps 100

srun -N 1 -n 1 python exarl/driver --load_env_path ../outer_env_module --load_env_module outer_env_module --env OUTER-ENV-v0 --n_episodes 100 --n_steps 100
```

## Configuration Path
Exarl looks for configuration paths in several places.  We list priority of where exarl looks.  This includes a new flag (i.e. --config_path).
1. --config_path - This is a command line option that points to a dir replacing exarl/config.  To find agent, env, or model configs they must have the same directory path as if they were in exarl/config.  This is the same as the outer_agent/env examples above.
2. --load_agent/env_paths - This path is only searched when looking for the corresponding agent/env configs.  That is this path be searched for learner_cfg.json.
3. <current working directory>/exarl/config - This is why many run the driver from this directory.
4. ~/.exarl/config - If exarl is in the home path.
5. <site-packages dir>/exarl/config - If exarl is installed as a package.

It is worthwhile to note this is the order in which we search for all configuration file individually, meaning if the config_path is used and the configurations in that dir tree will take precedence over the rest.