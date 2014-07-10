There are two groups of configuration parameters:
* **Core parameters**: 
These parameters have special meaning for the driver itself, they have reserved names and explained individually below.
* **User-defined parameters**: 
These parameters have no special meaning to, nor are they recognized by, the driver.
Their names and expected values/formats are defined by the authors of `Workload` and `Db` implementations.
During driver initialization they are passed to `Workload` implementations via `Workload.onInit(Map<String, String> params)` (for more details refer to [Implementing a Workload](Implementing a Workload)) and to `Db` implementations via `Db.onInit(Map<String, String> params)` (for more details refer to [Implementing a Database Connector](Implementing a Database Connector)).

### Parameter meanings

First of all, some parameters control complex internal mechanisms within the driver, and therefore should not be changed without a solid understanding of why these mechanisms exist and how they operate. 
Although all parameters will be listed below, a discussion of the more complex settings is out of scope here. 
More thorough explanations will be added later, in pages like [Maintaining Ordering Guarantees During Parallel Execution](Maintaining Ordering Guarantees During Parallel Execution).

#### Common

* `status`: **integer**. Interval (in seconds) between each time status is printed. If `0`, status printouts will be disabled
* `threadcount`: **integer**. Size of thread pool to use for execution `OperationHandler` instances
* `resultfile`: **string**. Path to where the benchmark results will be written
* `timeunit`: **enum**. The time unit performance metrics will be measured and reported in. Possible values are: NANOSECONDS, MICROSECONDS, MILLISECONDS, SECONDS, MINUTES
* `validatedatabase`: **string**. Path that specifies where to find the validation parameters file (see [Validating a Database Connector](Validating a Database Connector)).
If parameter is set database validation is enabled, i.e., driver will check if the provided database implementation is correct: a series of tests will be executed against the provided `Db` implementation. Useful when developing a database connector.
* `validateworkload`: **boolean**. If `true` the driver will execute a series of tests against the provided `Workload` implementation, to verify that it fulfills all requirements. Useful when implementing a workload (see [Implementing a Workload](Implementing a Workload)).
* `workloadstatistics`: **boolean**. If `true` the driver will calculate things like operation mix, operation count, target throughput, the time intervals between `Operation` instances of different types, and more. It will then print those statistics to the console. Generally useful for gaining a better understanding of the behavior of a given `Workload` implementation, and especially useful when developing your own `Workload` implementation (see [Implementing a Workload](Implementing a Workload)).
* `operationcount`: **long**. Specifies the number of operations to generate during benchmark execution
* `workload`: **string**. Specifies the `Workload` implementation to use. The value of this parameter should be the fully qualified class name of the `Workload` subclass, e.g., `com.workloads.imaginary.BasicWorkload`
* `database`: **string**. Specifies the `Db` implementation to use. Fully qualified class name of the 'Db' subclass, e.g., `com.mythical.BasicDb`
* `spinnerwaitduration`: **long** (milliseconds). The driver is designed in such a way that it blocks as little as possible. For example, when waiting for the scheduled start time of the next operation to execute it will repeatedly poll the current time, rather than sleeping. The rational for this is discussed in [Importance of Adhering to the Workload Definition](Importance of Adhering to the Workload Definition). A side-effect of this approach is high CPU load, which can be an issue if (for some reason) you choose to run the driver on the same machine as the database under test. To address this issue (i.e., reduce CPU consumption), `spinnerwaitduration` allows for a sleep (`Thread.sleep(milliseconds)`) duration to be injected into the busy-wait loops. Note, if `spinnerwaitduration=0` no sleep will be injected.

#### Advanced

* `toleratedexecutiondelay`: **long** (milliseconds). As mentioned in [Core concepts](Core Concepts), every `Operation` instance has a scheduled start time, the time at which the driver will schedule its corresponding `OperationHandler` instance for execution. However, if the driver is not able to schedule an `Operation` within some duration after the scheduled start time it will terminate the benchmark run. This duration is specified by `toleratedexecutiondelay`, in milliseconds. See [Importance of Adhering to the Workload Definition](Importance of Adhering to the Workload Definition) for a more thorough discussion
* `timecompressionratio`: **double**. As covered in various sections (including [Introduction](Introduction)), the driver executes a stream of _operations_, and schedules those executions according to the scheduled start times of those operations. As will be made clear in [Importance of Adhering to the Workload Definition](Importance of Adhering to the Workload Definition), the generated load is not a function of the environment used to run the driver, nor is it controlled by the system under test. Therefore, to generate a more or less demanding workload from the same workload definition (same operation mix, same operation parameters, same ordering, etc.) the driver provides a mechanism for _compressing_/_stretching_ an operation stream such that the intervals between operations is increased or decreased, proportionately for the entire stream.
For example, a value of 2.0 means the benchmark will run 2x slower/longer, 0.1 will run 10x faster/shorter, and 1.0 (default) will leave the benchmark unchanged.
IMPORTANT: this compression ratio will also be applied to `gctdeltaduration` (see [Maintaining Ordering Guarantees During Parallel Execution](Maintaining Ordering Guarantees During Parallel Execution)).
* `gctdeltaduration`: **long** (milliseconds). Minimum duration that separates any two dependent operations in the workload. For example, if a workload definition guarantees that the minimum duration between any pair of dependent operations is 100ms, `gctdeltaduration` can be at most 100. This parameter is used by a number of runtime components, enabling the driver to schedule operations in parallel while maintaining their ordering constraints.
IMPORTANT: The value set here assumes `timecompressionratio=1.0`.
See [Maintaining Ordering Guarantees During Parallel Execution](Maintaining Ordering Guarantees During Parallel Execution) and [Implementing a Workload](Implementing a Workload) for more details.
* `peeridentifiers`: **string[]**. NOT USED AT PRESENT - reserved for distributed driver mode.
Specifies the addresses of other driver processes.
* `createvalidationparameters`: **(string,integer)**. Controls the generation of validation parameters for validating the correctness of database connector implementations. The parameter value is a 2-tuple, where the first entry specifies where to create the validation parameters file and the second specifies how many validation parameters to generate, e.g., `workloads/imaginary/basicworkload/validation_parameters.csv|1000`

### Passing parameters to the driver

Regardless of the meaning of a configuration parameter, all parameters are passed to the driver in one of two ways: 
* **Configuration files**: 
Configuration parameters can be passed to the driver by setting them in `.properties` files and then specifying (via commandline, using `-P file1|file2|...`) where those files can be found.
Note, configuration files will be applied in the order they are entered. 
That is, if multiple configuration files contain values for the same parameters, parameter values from configuration files appearing earlier in the commandline will have precedence over (overwrite) parameter values from configuration files appearing later.
See also [Running a benchmark](Running a Benchmark). 
* **Commandline**: 
Configuration parameters can be passed to the driver via commandline arguments.
Every _core_ parameter has a predefined name and is set using a specific notation, see below.
To pass in _user-defined_ parameters use the `-p name|value` notation.
Note, any parameter values set via commandline will have precedence over (overwrite) values set via configuration file.

#### Setting Parameters via Commandline

See below for instructions (generated using `--help` parameter) regarding how to set driver parameters from the commandline. 

``` console
usage: java -cp core-VERSION.jar com.ldbc.driver.Client [-cvp <path|count>] [-db <classname>] [-del
       <duration>] [-gctd <duration>] [-help] [-oc <count>] [-P <file1|file2>] [-p <key|value>] [-pids
       <peerId1|peerId2>] [-rf <path>] [-s <seconds>] [-spinwait <duration>] [-stats] [-tc <count>] [-tcr
       <ratio>] [-tu <unit>] [-vdb <path>] [-vw] [-w <classname>] [-wd <duration>]
   -cvp,--createvalidationparameters <path|count>     path to where validation parameters file should be
                                                      created, and size of validation set to create
   -db,--database <classname>                         classname of the DB to use (e.g.
                                                      com.ldbc.driver.workloads.simple.db.BasicDb)
   -del,--toleratedexecutiondelay <duration>          duration (ms) an operation handler may miss its
                                                      scheduled start time by
   -gctd,--gctdeltaduration <duration>                safe duration (ms) between dependent operations
   -help                                              print usage instruction
   -oc,--operationcount <count>                       number of operations to execute
   -P <file1|file2>                                   load properties from file(s) - files will be loaded in
                                                      the order provided
                                                      first files are highest priority; later values will not
                                                      override earlier values
   -p <key|value>                                     properties to be passed to DB and Workload - these will
                                                      override properties loaded from files
   -pids,--peeridentifiers <peerId1|peerId2>          identifiers/addresses of other driver workers (for
                                                      distributed mode)
   -rf,--resultfile <path>                            where benchmark results JSON file will be written.
                                                      default = results.json (null = file will not be created)
   -s,--status <seconds>                              interval between status printouts during benchmark
                                                      execution (0 = disable)
   -spinwait,--spinnerwaitduration <duration>         sleep duration (ms) injected into busy wait loops (to
                                                      reduce CPU consumption)
   -stats,--workloadstatistics                        calculate & display workload statistics (operation mix,
                                                      etc.)
   -tc,--threadcount <count>                          number of worker threads to execute with (default: 2)
   -tcr,--timecompressionratio <ratio>                change duration between operations of workload
   -tu,--timeunit <unit>                              time unit to use when gathering metrics.
                                                      default:MILLISECONDS, valid:[NANOSECONDS, MICROSECONDS,
                                                      MILLISECONDS, SECONDS, MINUTES]
   -vdb,--validatedatabase <path>                     path to validation parameters file, if provided database
                                                      connector will be validated
   -vw,--validateworkload                             validate that provided workload implementation is
                                                      correct
   -w,--workload <classname>                          classname of the Workload to use (e.g.
                                                      com.ldbc.driver.workloads.simple.SimpleWorkload)
   -wd,--windowduraiton <duration>                    duration (ms) an operation handler may miss its
                                                      scheduled start time by
```

#### Setting Parameters via Configuration File

Below is an example configuration file containing all core driver parameters, and their default values. 
This file is automatically generated during compilation, and is packaged with the driver. It can be found at `workloads/ldbc_driver_default.properties`

```properties
# -------------------------------------
# -------------------------------------
# ----- LDBC Driver Configuration -----
# -------------------------------------
# -------------------------------------

# ***********************
# *** driver defaults ***
# ***********************

# status display interval (intermittently show status during benchmark execution)
# INTEGER (seconds)
status=2

# thread pool size to use for executing operation handlers
# INTEGER
threadcount=2

# path specifying where to write the benchmark results file
# STRING
resultfile=results.json

# time unit to use for measuring performance metrics (e.g., query response time)
# ENUM ([NANOSECONDS, MICROSECONDS, MILLISECONDS, SECONDS, MINUTES])
timeunit=MILLISECONDS

# used to 'compress'/'stretch' durations between operation start times to increase/decrease benchmark load
# e.g. 2.0 = run benchmark 2x slower, 0.1 = run benchmark 10x faster
# IMPORTANT: also applied to gctdeltaduration, i.e., gctdeltaduration value will be compressed/stretched too
# DOUBLE
timecompressionratio=1.0

# minimum duration that separates any two dependent operations in the workload
# e.g. if minimum duration between any pair of dependent operations is 100ms, gctdeltaduration can be at most 100
# IMPORTANT: the value set here assumes a timecompressionratio of '1.0'
#            timecompressionratio will be applied to this configured value
#            e.g. if config has gctdeltaduration=100 & timecompressionratio=2.0, driver will set gctdeltaduration to 200
#            if you change timecompressionratio change gctdeltaduration proportionately
# LONG (milliseconds)
gctdeltaduration=1800000

# size (i.e., duration) of execution window used by the WINDOWED scheduling mode
# LONG (milliseconds)
windowduraiton=1000

# NOT USED AT PRESENT - reserved for distributed driver mode
# specifies the addresses of other driver processes, so they can find each other
# LIST (e.g., peer1|peer2|peer3)
peeridentifiers=

# tolerated duration (in milliseconds) that operation execution may be late by
# if driver can not execute an operation within toleratedexecutiondelay of its scheduled start time it will terminate
# LONG (milliseconds)
toleratedexecutiondelay=1800000

# enable validation that will check if the provided database implementation is correct
# parameter value specifies where to find the validation parameters file
# STRING
# validatedatabase=

# generate validation parameters file for validating correctness of database implementations
# parameter values specify: (1) where to create the validation parameters file (2) how many validation parameters to generate
# STRING|INTEGER (e.g., validation_parameters.csv|1000)
# createvalidationparameters=

# enable validation that will check if the provided workload implementation is correct
# BOOLEAN
validateworkload=false

# calculate & display workload statistics (operation mix, etc.)
# BOOLEAN
workloadstatistics=false

# sleep duration (ms) injected into busy wait loops (to reduce CPU consumption)
# LONG (milliseconds)
spinnerwaitduration=10

# print help string - usage instructions
# BOOLEAN
help=false

# ***************************************************************
# *** the following should be set by workload implementations ***
# ***************************************************************

# fully qualified class name of the Workload (class) implementation to execute
# STRING (e.g., com.ldbc.driver.workloads.ldbc.snb.interactive.LdbcSnbInteractiveWorkload)
# workload=

# number of operations to generate during benchmark execution
# LONG
# operationcount=

# ************************************************************************************
# *** the following should be set by vendor implementations for specific workloads ***
# ************************************************************************************

# fully qualified class name of the Db (class) implementation to execute
# STRING (e.g., com.ldbc.driver.workloads.ldbc.snb.interactive.db.DummyDb)
# database=
```