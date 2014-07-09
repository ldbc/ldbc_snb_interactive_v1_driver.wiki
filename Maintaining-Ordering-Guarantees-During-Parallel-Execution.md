### Background

The driver generates a stream of operations (e.g. create user, create post, create comment, etc.) and then executes them using the provided database connector.
To be capable of generating heavier loads, it executes the operations from this stream in parallel.
If there were no dependencies between operations (e.g., reads that depend on the completion of writes) this would be trivial.
However, some operations within the stream do depend on others, others are depended on, some both depend on others and are depended on, and some neither depend on others nor are they depended on.
In general, all operations are time-stamped, giving a partial ordering (partial because some operations may have equal time stamps), and as long as the time stamps of dependent operations are never equal this partial ordering captures the dependencies between operations.

Even with a known ordering, executing dependent operations in a parallel (and distributed) context, in a way that is scalable (i.e., with more resources the driver can generate higher throughput) is not trivial.
Furthermore, it is equally important that no unwanted bursty behavior introduced by the driver. To maintain a deterministic execution order in distributed environments requires communication and synchronization between remote processes. This synchronization takes time and, especially if the duration between start times of dependent operations is short, can lead to the driver processes behaving in a bursty manner, i.e., blocking for periods, executing for periods, blocking again, etc.

The following sections summarize the approaches used in the driver to deal with these challenges.

### Definitions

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

### Tracking dependencies

Consider that every operation in a workload belongs to none, one, or both of the following sets: 

* `Dependencies`: operations in this set introduce dependencies in the workload. That is, for every operation in this set there exists at least one other operation (in `Dependents`) that can not be executed until this operation has been processed
* `Dependents` : operations in this set are dependent on at least one other operation (in `Dependencies`) in the workload

As mentioned, the driver uses operation time stamps (`Due Times`) to ensure that dependencies are maintained.
Basically, it keeps track of the latest point in time (for a given workload) behind which every operation has completed. 
That is, every operation (i.e., dependency) with a `Due Time` lower than this time is guaranteed to have completed execution.
It does this by maintaining a distributed, monotonically increasing variable called `Global Completion Time` (`GCT`).

Logically, every time the driver (via a database connector) begins execution of an operation from `Dependencies` that operation is added to `Initiated Operations`: the set of operations that have started executing but not yet finished.
Then, upon completion, the operation is removed from `Initiated Operations` and added to `Completed Operations`: the set of operations that have started and finished executing.
Using these sets, each driver process maintains its own view of `GCT` in the following way.
Local progress is monitored and managed using a variable called `Local Completion Time` (`LCT`): the point in time behind which there are no uncompleted operations, i.e., no operation in `Initiated Operations` has a lower `Due Time` and no operation in `Completed Operations` has a higher `Due Time`  (see **Definitions** section for specifics). `LCT` is periodically sent to all other driver processes, which all then (locally) set their view of `GCT` to the minimum `LCT` of all driver processes.

At this point the driver has two, of the necessary three (third covered shortly), pieces of information required for knowing when to execute an operation:

* `Due Time`: point in time at which an operation should be executed, assuming all preconditions (e.g., dependencies) have been fulfilled
* `GCT`: every operation (from `Dependencies`) with a `Due Time` before this point in time has completed execution 

However, with only `GCT` to track dependencies the driver has no way of knowing when it is safe to execute any particular dependent operation.
Essentially, what `GCT` communicates is that _all_ dependencies/operations up to a given point in time have completed, but whether or not the dependencies for any particular operation are within these completed operations is unknown.
This means the driver would have to wait until `GCT` has passed the `Due Time` of an operation before that operation could be safely executed, which would result in the undesirable outcome of every operation missing its `Due Time`.

The required information is which particular operation in `Dependencies` does any given operation in `Dependents` depend on. More specifically, the `Due Time` of this dependency/operation. This is referred to as `Dependent Time`:

* `Dependent Time`: in addition to `Due Time`, every operation in `Dependents` also has (read: must have) a `Dependent Time`, which corresponds to the `Due Time` of the operation that it depends on. Once `GCT` has advanced to the `Dependent Time` of some operation that operation is safe to execute, i.e., the operations it depends on have all completed executing

Using these three mechanisms (`Due Time`, `GCT`, and `Dependent Time`) the driver is able to track dependencies and execute operations while ensuring that their dependencies have been satisfied beforehand. 

### Scalability in the presence of dependencies

The mechanisms introduced in **Tracking dependencies** guaranty that dependency constraints are not violated, but in doing so they introduce (unavoidable) communication/synchronization between driver processes.
To minimize the negative effects, that driver synchronization could have on performance and scalability, an additional operation `Execution Mode` was introduced (for more on `Execution Modes` see **Workload Execution - Putting it all together**): `Windowed Execution`, more formally referred to as `Partially Synchronous Execution`.

_Windowed Execution_ has two design goals: (a) make the generated load less 'bursty' (2) allow the driver to 'scale', when the driver is given more resources (CPUs, servers, etc.) it is able to generate more load.

In the context of _Windowed Execution_, operations are executed in groups (`Windows`), where operations are grouped according to their `Due Time`.
Every `Window` has a `Start Time`, a `Duration`, and an `End Time` (i.e., `Window.startTime + Window.duration = window.endTime`), and `Windows` contain only those operations that have a `Due Time` between `Window.startTime` and `Window.endTime`.

Logically, all operations within a `Window` are executed at the same time, some time within the `Window`. No guaranty is made regarding exactly when, or in what order, an operation will execute within its `Window`.

The reasons this approach is possible, and correct, are listed below:
* Operations belonging to the `Dependencies` set are never executed in this manner - the `Due Times` of `Dependencies` operations are never modified as this would affect how dependencies are tracked
* The minimum time between any two consecutive `Dependencies` operations is known (e.g., can be calculated by scanning through the workload once), therefore the maximum safe window duration is known (safe in the sense that no dependency-altering operations will occur during this period). This 'safe' duration is referred to as `Safe Time` (`SafeT`)
* The interval between the `GCT` protocol messages that driver processes exchange is a fraction (e.g., 1/3) of `SafeT`
* At the time of executing a `Window`, it is guaranteed that only those operations that are safe to execute will appear in the execution window, i.e., due to the frequency at which `GCT` protocol messages are communicated and because `Window.duration` never exceeds `SafeT`, it is guaranteed that no dependency-altering operations will take place during the execution of a window

The advantages of such an execution mode are as follows:
* Because no guarantees are made regarding time or order of operation execution (within `Window` bounds), there is no need or benefit to communicating `GCT` protocol message more frequency than approximately `Window.duration`, the side effect of this is reduced network traffic
* By making no guarantees regarding the order of execution the driver is free to reschedule operations (within `Window` bounds). The advantage of this is operations can be rearranged in such a way as to reduce unwanted bursts of load during execution, which could otherwise occur during `GCT` synchronization during demanding workloads. For example, a uniform scheduler may modify operation `Due Times` to be uniformly distributed across the `Window` timespan, to 'smoothen' the load within a `Window`

As with any system, there are tradeoffs to this design, particularly regarding Window.duration:
* This design trades a small amount of repeatability (bounded repeatability) for performance and scalability. The diagram below illustrates this tradeoff
* Another tradeoff is that between 'resolution' and performance and scalability. Increasing * Window.duration reduces communication and synchronization but also reduces the 'resolution' at which the workload definition is followed. That is, the generated workload becomes less like the workload definition. However, as this is both bounded and configurable, it is not a major concern. Again, refer to for an illustration
* Despite sacrificing some repeatability, the results of operations do not change. That is, because no dependency-altering operations occur during the execution of a `Window`, the results for all queries should be equivalent between two executions of the same workload, there is no effect on the expected result for any given operation

![](https://raw.githubusercontent.com/ldbc/ldbc_driver/master/docs/window_scheduling.png)

### Workload Execution - Putting it all together

Using the information and mechanisms introduced in previous sections, in addition to a little additional context where necessary, we can now explain precisely how operations are executed.
Based on the dependencies certain operations have, and on the granularity of parallelism we wish to achieve while executing them, we assign a `Dependency Mode` and an `Execution Mode` to every operation type.
Using these classifications the driver runtime then knows how each operation should be executed. These modes, as well as what they mean to the driver runtime, are described below.

#### Dependency Modes

While executing a workload the driver treats operations differently, depending on their `Dependency Mode`.
In the previous section operations were categorized by whether or not they are in the sets `Dependencies` and/or `Dependents`. 
Another way of communicating the same categorization is by assigning a `Dependency Mode` to operations - every operation type generated by a workload definition must be assigned to exactly one `Dependency Mode`.
`Dependency Modes` define dependencies, constraints on operation execution order.
The driver supports a number of different `Dependency Modes`: `None`, `Read Only`, `Write Only`, `Read Write`. 
During workload execution, operations of each type are treated as follows. 

* **None** 
 * **Depended On** (_NO_): operations do not introduce dependencies with other operations (i.e., the correct execution of no other operation depends on these operations to have completed executing)
 * **Dependent On** (_NO_): operation execution does not depend on GCT to have advanced sufficiently (i.e., correct execution of these operations does not depend on any other operations to have completed execution)
 * **Before Execution**
    * -
 * **After Execution**
    * -
* **Read Only** 
 * **Depended On** (_NO_): operations do not introduce dependencies with other operations (i.e., the correct execution of no other operation depends on these operations to have completed executing)
 * **Dependent On** (_YES_): operation execution does depend on GCT to have advanced sufficiently (i.e., correct execution of these operations requires that certain operations have completed execution)
 * **Before Execution**
    * wait for GCT >= operation.DepT
 * **After Execution**
    * -
* **Write Only** 
 * **Depended On** (_YES_): operations do introduce dependencies with other operations (i.e., the correct execution of certain other operations requires that these operations to have completed executing, i.e., to advance GCT)
 * **Dependent On** (_NO_): operation execution does not depend on GCT to have advanced sufficiently (i.e., correct execution of these operations does not depend on any other operations to have completed execution)
 * **Before Execution**
    * add operation to Initiated Operations
 * **After Execution**
    * remove operation from Initiated Operations
    * add operation to Completed Operations
* **Read Write**
 * **Depended On** (_YES_): operations do introduce dependencies with other operations (i.e., the correct execution of certain other operations requires that these operations to have completed executing, i.e., to advance GCT)
 * **Dependent On** (_YES_): operation execution does depend on GCT to have advanced sufficiently (i.e., correct execution of these operations requires that certain operations have completed execution)
 * **Before Execution**
    * add operation to Initiated Operations
    * wait for GCT < operation.DepT
 * **After Execution**
    * remove operation from Initiated Operations
    * add operation to Completed Operations

#### Execution Modes

`Execution Modes` relate to how operations are scheduled (if and how their `Due Time` is modified, see **Scaling: Execution Windows** for more details), when they are executed, and what their failure conditions are.
Each operation type in a workload definition must be assigned to exactly one `Execution Mode`.

The driver supports a number of different `Execution Modes`: `Asynchronous`, `Synchronous`, `Partially Synchronous`.
It splits the single operation stream generated by a workload into multiple streams, one per `Execution Mode`.
During workload execution, operations from each of these streams are treated as follows.

* **Asynchronous**: operations are executed individually, when their `Due Time` arrives
 * **Motivation**: This is the default execution mode, it executes operations as true to the workload definition as possible.
 * **Re-scheduling Before Execution**
     * None: `operation.DueT` not modified by scheduler
 * **Execute When**
     * `time >= operation.DueT (&& GCT >= operation.DepT)`
 * **Max Concurrent Executions**
     * unbounded
 * **Max Execution Time**
     * unbounded
 * **Failure**
     * operation execution starts later than: `operation.DueT + ToleratedDelay`
* **Synchronous**: operations are executed individually, sequentially, in blocking manner
 * **Motivation**: Some dependencies are difficult to capture efficiently with `SafeT` and `GCT` alone. 
For example, social applications often support conversations via posts and likes, where likes depend on the existence of posts. 
Furthermore, posts and likes also depend on the existence of the users that make them.
However, users are created at a lower frequency than posts and likes, and it can be assumed they do not immediately start creating content.
As such, a reasonably long `SafeT` can be used between the creation of a user and the first time that user creates posts or likes.
Conversely, posts are often replied to and/or liked soon after their creation, meaning a short `SafeT` would be necessary to maintain the ordering dependency.
Consequently, maintaining the dependencies related to conversations would require a short `SafeT`, and hence a small window.
This results in windows containing fewer operations, leading to less potential for parallelism within windows, less freedom in scheduling, more synchronization, and greater likelihood of bursty behavior - all negative things.

        The alternative offered by `Synchronous Execution` is that, when practical, operations of certain types can be partitioned (e.g. posts and likes could be partitioned by the forum/wall in which they appear), and partitions assigned to driver processes.
Using the social application example from above, if all posts and likes were partitioned by forum the driver process that executes the operations from any partition could simply execute them sequentially. Then the only dependency to maintain would be on user operations, reducing synchronization dramatically, and parallelism could still be achieve as each partition would be executed independently, in parallel, by a different driver process.
 * **Re-scheduling Before Execution**
    * **None**: operation.DueT not modified by scheduler
 * **Execute When**
    * `time >= operation.DueT && previousOperation.completed == true (&& GCT >= operation.DepT)`
 * **Max Concurrent Execution**
    * 1
 * **Max Execution Time**
    * `nextOperation.DueT - operation.DueT`
 * **Failure**
    * operation execution starts later than: `operation.DueT + ToleratedDelay`
    * E.g., if previousOperation did not complete in time, forcing current operation to wait for longer than `ToleratedDelay`
* **Partially Synchronous**: a.k.a _Windowed Execution_ (see **Scalability in the presence of dependencies** for more details), groups of operations from the same time window are executed together
 * **Motivation**: see **Scalability in the presence of dependencies**
 * **Re-scheduling Before Execution**
     * Yes, as long as the following still holds: `window.startTime <= operation.DueT < window.startTime + window.size` 
     * Operations within a window may be scheduled in any way, as long as they remain in the window from which they originated: `Due Times`, and therefore ordering, may be modified
 * **Execute When**
     * `time >= operation.DueT (&& GCT >= operation.DepT)`
 * **Max Concurrent Execution**
     * number of operations within window
 * **Max Execution Time**
     * `(window.startTime + window.size) - operation.DueT `
 * **Failure**
     * operation execution starts later than: `window.startTime + window.duration`
     * operation execution does not finish by: `window.startTime + window.duration`