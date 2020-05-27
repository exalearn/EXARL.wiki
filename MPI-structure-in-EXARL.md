![EXARL_MPI](https://github.com/exalearn/ExaRL/blob/develop/EXARL_MPI.png)
* The above figure indicates the current MPI process structure in EXARL (static run)
* Total environment groups = total processes / (mpi_children_per_parent + 1)
* Agent processes (shown in green) are same as rank 0 processes in each environment group
* Have the results in process 0 of each environment communicator at the end of environment simulation (step)
  * This results in agent processes having access to the data (next_state, reward)
