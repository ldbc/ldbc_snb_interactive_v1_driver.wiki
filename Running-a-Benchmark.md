Once the necessary classes (`Workload`, `Db`, `OperationHandler`, `DbConnectionState`) have been implemented and configuration parameters have been selected the benchmark can be run.

As explained in [Driver configuration](Driver Configuration), the driver can be configured both via commandline arguments and from configuration files. 
When passing parameters in via configuration file all parameters are set using the same `parameter_name=parameter_value` notation.
However, when passing parameters in via commandline there is a distinction between core driver parameters and other, user-defined parameters.

All core driver parameters have their own commandline argument names, while any `Workload`-/`Db`-specific parameters must be passed in using the `-p parameter_name=parameter_value` notation.

The general pattern for running a benchmark using the driver is as follows:

```
usage: java -cp core-VERSION.jar com.ldbc.driver.Client [-cvp <path|count>] [-db <classname>] [-del
       <duration>] [-gctd <duration>] [-oc <count>] [-P <file1|file2>] [-p <key|value>] [-pids
       <peerId1|peerId2>] [-rf <path>] [-s] [-spinwait <duration>] [-stats] [-tc <count>] [-tcr <ratio>] [-tu
       <unit>] [-vdb <path>] [-vw] [-w <classname>]
   -cvp,--createvalidationparameters <path|count>     path to where validation parameters file should be
                                                      created, and size of validation set to create
   -db,--database <classname>                         classname of the DB to use (e.g.
                                                      com.ldbc.driver.workloads.simple.db.BasicDb)
   -del,--toleratedexecutiondelay <duration>          duration (ms) an operation handler may miss its
                                                      scheduled start time by
   -gctd,--gctdeltaduration <duration>                safe duration (ms) between dependent operations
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
   -s,--status                                        show status during run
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
```

For a concrete example using the `com.ldbc.driver.workloads.simple.SimpleWorkload` workload that is shipped with the driver:

``` console
java -cp target/core-0.2-SNAPSHOT.jar com.ldbc.driver.Client 
-db com.ldbc.driver.workloads.simple.db.BasicDb 
-P workloads/simple/simpleworkload.properties 
-P workloads/ldbc_driver_default.properties
```