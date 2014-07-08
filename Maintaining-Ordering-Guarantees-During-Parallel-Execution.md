## Background

The driver generates a stream of operations (e.g. create user, create post, create comment, etc.) and then executes them using the provided database connector.
To be capable of generating heavier loads, it executes the operations from this stream in parallel.
If there were no dependencies between operations (e.g., reads that depend on the completion of writes) this would be trivial.
However, some operations within the stream do depend on others, others are depended on, some both depend on others and are depended on, and some neither depend on others nor are they depended on.
In general, all operations are time-stamped, giving a partial ordering (partial because some operations may have equal time stamps), and as long as the time stamps of dependent operations are never equal this partial ordering captures the dependencies between operations.

Even with a known ordering, executing dependent operations in a parallel (and distributed) context, in a way that is scalable (i.e., with more resources the driver can generate higher throughput) is not trivial.
Furthermore, it is equally important that no unwanted bursty behavior introduced by the driver. To maintain a deterministic execution order in distributed environments requires communication and synchronization between remote processes. This synchronization takes time and, especially if the duration between start times of dependent operations is short, can lead to the driver processes behaving in a bursty manner, i.e., blocking for periods, executing for periods, blocking again, etc.

The following sections summarize the approaches used in the driver to deal with these challenges.

## Definitions

As various terms will be introduced throughout the following sections, having one place that contains definitions for these terms is beneficial. That is the purpose of this section. Note, it is not necessary to understand them all at this stage, simply refer back to the list below when necessary.

* **Driver**: distributed, parallel workload generating software
 * **Driver Coordinator**: single, centralized, coordinating driver process. Responsible for coordinating the, potentially multiple, driver workers
 * **Driver Worker**: many distributed driver worker processes may exist. Responsible for executing the benchmark workload, i.e., sending queries to the System Under Test (SUT)
* **Operation**: read and/or write 
* **Due Time** (**DueT**): point in simulation time at which an operation should be executed
* **Dependent Time** (**DepT**): in addition to `Due Time`, every operation in `Dependents` also has a `Dependent Time`, which corresponds to the `Due Time` of the operation that it depends on. Once `GCT` has advanced to the `Dependent Time` of some operation that operation is safe to execute, i.e., the operations it depends on have all completed executing
* **Operation Stream**: sequence of operations ordered by `Due Time` (dependent operations must separated by at least `SafeT`)
* **Initiated Operations**: operations that have started executing but not yet finished
* **Completed Operations**: operations that have finished executing
* **Local Completion Time** (**LCT**): (per driver process) point in simulation time behind which there are no uncompleted operations
 * `Completion Time = min( min(Initiated Operations), max(Completed Operations) )`
* **Global Completion Time** (**GCT**): minimum completion time of all drivers
 * `Global Completion Time = min(Completion Time)`
* **Safe Time** (**SafeT**): time duration used in _Windowed Execution_
 * when two operations have a necessary order in time (i.e., dependency) there is at least a _SafeT_ interval between them
 * the minimum time between any two consecutive `Dependencies` operations
* **Execution Window** (**Window**): a timespan within which all operations can be safely executed
 * All operations satisfying `window.startTime <= operation.DueT <= window.endTime` may be executed
 * Within a window no restrictions on operation ordering or operation execution time are enforced, scheduling is non-deterministic within a window
 * To ensure that execution order respects dependencies between operations, window duration is bounded by `SafeT`, such that: `0 <= window.duration <= SafeT`
 * Window duration is fixed, per operation stream; this is to simplify scheduling and make benchmark runs repeatable
 * All operations within a window must initiate and complete between window start and end times: 
`window.startTime <= operation.initiate <= window.endTime && window.startTime <= operation.complete <= window.endTime`
* **Dependencies**: operations in this set introduce dependencies in the workload. That is, for every operation in this set there exists at least one other operation (in `Dependents`) that can not be executed until this operation has been processed
* **Dependents**: operations in this set are dependent on at least one other operation (in `Dependencies`) in the workload
* **Dependency Mode**: defines dependencies, constraints on operation execution order
* **Execution Mode**: defines how the runtime should execute operations of a given type

## Tracking dependencies

## Scalability in the presence of dependencies

## Workload Execution - Putting it all together

#### Dependency Modes

#### Execution Modes