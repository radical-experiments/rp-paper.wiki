Micro benchmark measure the time taken by a transition between two events. We plan to measure the transition between:
* all the 4 modules of an agent: Stager, Scheduler, Executer, ...
* the communication over ZeroMQ
* the reading/writing to the local filesystem

These benchmarks separate the performance of each module (e.g., how much time does it take to schedule a task on an executer?) from the performance of the machine on which the agent is executed (e.g., how much time it takes to write the state of an agent to disk). This will enable comparison between different implementations of the same type of module (e.g., scheduling on aprun or openmpi executers) and the isolation of RP agent performance from those of the underlying platform. 