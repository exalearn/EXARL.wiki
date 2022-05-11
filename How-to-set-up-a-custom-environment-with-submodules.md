When you make a custom environment using another repository, you can use a submodule.

1. Create a repository for `<your_app>` at `https://github.com/exalearn`. (If you want to keep this repository to be private, you can.)
   
2. Add the repository as a submodule in EXARL repository.
  `git submodule add git@github.com:exalearn/<your_app>.git exarl/envs/env_vault/<your_app>`

* After adding your submodule, you should see the following texts in the `.gitmodules` file

```
[submodule "envs/env_vault/<your_app>"]
  path = envs/env_vault/<your_app>
  url = git@github.com:exalearn/<your_app>.git
  branch = <branch_of_your_app>
```

3. Make an OpenAI gym environment for your application (i.e. `Exa<your_app>.py`) at `EXARL/exarl/envs/env_vault/`
   Reference: [Creating custom environments](https://github.com/exalearn/EXARL#creating-custom-environments)