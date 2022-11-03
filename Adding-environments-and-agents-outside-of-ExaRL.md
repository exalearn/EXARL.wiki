The objective of this entry is to present how to add new environments and agents to ExaRL _without_ having to add them directly to the repository.  But first, the following is a quick reminder of how we currently add a new agent.

## Adding to the repository
The current process is to add the new env/agent python file to the the appropriate env/agent vault.
```
📦exarl
 ┣ 📂agents
 ┃ ┣ 📂agent_vault
 ┃ ┃ ┣ 📜ddpg.py
 ┃ ┃ ┣ 📜dqn.py
 ┃ ┃ ┗ 📜__init__.py
 ┃ ┣ 📜__init__.py
 ┃ ┗ 📜registration.py
 ┣ 📂config
 ┃ ┣ 📂agent_cfg
 ┃ ┃ ┣ 📜DDPG-v0.json
 ┃ ┃ ┣ 📜DQN-v0.json
 ┃ ┃ ┗ 📜default_agent_cfg.json
 ┃ ┣ 📂env_cfg
 ┃ ┃ ┣ 📜ExaCartPoleStatic-v0.json
 ┃ ┃ ┣ 📜ExaParabola-v0.json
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
 ┣ 📂envs
 ┃ ┣ 📂env_vault
 ┃ ┃ ┣ 📜ExaCartpoleStatic.py
 ┃ ┃ ┣ 📜ExaParabola.py
 ┃ ┃ ┗ 📜__init__.py
 ┃ ┗ 📜__init__.py
 ┣ 📂...
 ┗ 📜__init__.py
```