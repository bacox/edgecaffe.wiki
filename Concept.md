The concept of edgecaffe is partial execution of an Deep Neural Network (DNN). By splitting the network in smaller parts, swapping can be prevented and will improve inference time in resource constrained environments. Each layer has to be loaded before is can be executed. Also, the previous layer(N-1) has to be executed before the current layer can be executed. This means we can create a dependency graph of the tasks that are required to be run before the current task can be run. 
![split-2-dependencies](uploads/a0cc651f83afa94b565ecaccb3ee720d/split-2-dependencies.png)

### Tasks
Tasks are the basic blocks of EdgeCaffe. The system executes a set of tasks in a particular order. The order will be determined by the availability of workers, the scheduling policy, the arrival distribution and other factors. EdgeCaffe basically does organize and keeps track of the tasks to be executed a any given time. 
The tasks are stored in sets (`Task pools`). EdgeCaffe has 3 types of task pool:
* Pool of waiting tasks: there are dependencies for these tasks that need to be executed before these tasks can be executed.
* Pool of ready tasks: these tasks have no dependencies and could be executed right now.
* Pool of finished tasks: when a task is executed it end up in this pool.

![taskpools](uploads/5b7aea1ce0c86907ebfeb25801f47703/taskpools.png)

The tasks in the waiting pool are checked by the `Orchestrator` and moved from the waiting pool to the ready pool if possible. The `workers` pick a task from the ready pool and execute it. The task selection policy of the workers at the moment is First Come First Serve. After execution the task is moved to the finished pool. The all the tasks of network are in the finished pool, the inference is finished, the network is cleaned up and the inference result (most of the times the data of the last layer) is stored.

#### Types of tasks
Currently there are 3 types of tasks: `LoadingTask`, `ExecutionTask`, and `DummyTask`
* `LoadingTask`: The loading task loads the parameters of the current layer from disk into memory.
* `ExecutionTask`: The execution task calculates the values for the next layer using the parameters that a `LoadingTask` stored in memory.
* `DummyTask`: This task is used to simulate networks. This is not used within normal networks. AgeNet, FaceNet and other trained networks only used `LoadingTasks` and `ExecutionTasks`. The `DummyTask` simulates the estimated execution time of a task by keeping the worker busy. When networks are generated randomly, `DummyTasks` can be used to simulate the execution time of a task. Note: it only stalls the execution time, it does not actually consume memory.

### Orchestrator
The `Orchestrator` keeps track of all the elements. It checks if new inference-requests have arrived. It check if it needs to move tasks to the ready pool. It checks if networks are finished and can be cleaned up. It organizes all the elements. If desired one can run without the `Orchestrator` but you have to keep track of everything by yourself.