### Introduction
The driver is a load testing tool. It generates a [workload](#workload), executes that workload against the system under test (e.g. a DBMS) while measuring performance and (optionally) validating its correctness, then reports results upon completion.

### Workload
When the driver runs it generates a workload: a stream of _operations_ to be executed against some system.
The contents of that operation stream is defined by a workload definition, which can be created by extending the `com.ldbc.driver.Workload` class.
Every operation in the generated stream has: a type, parameters, a scheduled start time (when they are scheduled to be executed), and an expected result (both expected format and expected content, for use during validation).
Finally, a workload definition must result in a deterministic workload. That is, given the same workload definition the driver will generate the same stream of operations.

The driver ships with a number of workload definitions. At present it ships with one official LDBC workload (`LdbcSnbInteractiveWorkload`) and one example workload definition (`SimpleWorkload`) - more are in development. In addition, the driver includes a library of tools to assist others in defining their own workloads.

### Database Connector
### Implementing a Database Connector
### Validating a Database Connector
### Running a Workload using a Database Connector
### Reading Results