##### Running a Workload using a Database Connector

```
usage: java -cp core-VERSION.jar com.ldbc.driver.Client [-db <classname>] [-del <duration>] [-gctd <duration>]
       [-oc <count>] [-P <file1:file2>] [-p <key=value>] [-pids <peerId1:peerId2>] [-rf <path>] [-s]
       [-spinwait <duration>] [-stats] [-tc <count>] [-tcr <ratio>] [-tu <unit>] [-vdb] [-vw] [-w <classname>]
   -db,--database <classname>                     classname of the DB to use (e.g.
                                                  com.ldbc.driver.workloads.simple.db.BasicDb)
   -del,--toleratedexecutiondelay <duration>      duration (ms) an operation handler may miss its scheduled
                                                  start time by
   -gctd,--gctdeltaduration <duration>            safe duration (ms) between dependent operations
   -oc,--operationcount <count>                   number of operations to execute
   -P <file1:file2>                               load properties from file(s) - files will be loaded in the
                                                  order provided
                                                  first files are highest priority; later values will not
                                                  override earlier values
   -p <key=value>                                 properties to be passed to DB and Workload - these will
                                                  override properties loaded from files
   -pids,--peeridentifiers <peerId1:peerId2>      identifiers/addresses of other driver workers (for
                                                  distributed mode)
   -rf,--resultfile <path>                        where benchmark results JSON file will be written. default =
                                                  results.json (null = file will not be created)
   -s,--status                                    show status during run
   -spinwait,--spinnerwaitduration <duration>     sleep duration (ms) injected into busy wait loops (to reduce
                                                  CPU consumption)
   -stats,--workloadstatistics                    calculate & display workload statistics (operation mix,
                                                  etc.)
   -tc,--threadcount <count>                      number of worker threads to execute with (default: 2)
   -tcr,--timecompressionratio <ratio>            change duration between operations of workload
   -tu,--timeunit <unit>                          time unit to use when gathering metrics.
                                                  default:MILLISECONDS, valid:[NANOSECONDS, MICROSECONDS,
                                                  MILLISECONDS, SECONDS, MINUTES]
   -vdb,--validatedatabase                        validate that provided database implementation is correct
   -vw,--validateworkload                         validate that provided workload implementation is correct
   -w,--workload <classname>                      classname of the Workload to use (e.g.
                                                  com.ldbc.driver.workloads.simple.SimpleWorkload)
```
##### Reading Results
