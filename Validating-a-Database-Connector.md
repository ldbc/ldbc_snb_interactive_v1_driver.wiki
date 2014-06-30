After a database connector (i.e., implementations of `Db`, `OperationHandler`, `DbConnectionState`) has been created, it needs to be tested for correctness. In addition to whatever tests you have (hopefully) performed yourself, the driver provides a mechanism for testing your database connector against a given workload and dataset.

It is the responsibility of the workload developer to also provide a _validation dataset_ and _validation operation set_, which others can then use to test their database connector implementations.

Logically, the _validation operation set_ is a stream of _operation-result_ pairs, and in practice it could be realized with a _something-separated file_, e.g.:

```
serializedOperation|serializedOperationResult
```

The general process is as follows:
1. Implement database connector
2. Load validation dataset into database under test
3. Run validation operation set against database, using database connector

This is explained in a little more detail below, using the example database and workload that were introduced in [Implementing a Database Connector](Implementing a Database Connector).

### Imaginary Example

You'll recall, our example workload contained two operations: `ReadOperation` and `UpdateOperation`.
As only `ReadOperation` returns a value, this is the only operation type that will appear in the validation operation set for this workload.

Remember also that `ReadOperation` has three parameters (`String table`, `String key`, and `List<String> fields`) and returned an `Integer`. 
Given this information, the validation operation set file could have the following format:

```
[operationType,table,key,fields]|result
```

And the following content:

```
["com.workloads.imaginary.ReadOperation","tableX","key1",["fieldA","fieldB"]]|1
["com.workloads.imaginary.ReadOperation","tableY","key2",["fieldC","fieldD"]]|2
["com.workloads.imaginary.ReadOperation","tableZ","key3",["fieldE","fieldF"]]|42
...
...
...
```

Running Validation

``` console
java -cp target/core-0.2-SNAPSHOT.jar com.ldbc.driver.Client 
-db com.mythical.BasicDb
-vdb workloads/imaginary/validation_parameters.csv
-P workloads/imaginary/imaginary_workload.properties 
-P workloads/ldbc_driver_default.properties
```

Results

``` console
Database Validation Successful
```

``` console
Database validation failed
Invalid operation result
Operation: ReadOperation{table="tableX", key="key1", fields=["fieldA","fieldB"]}
Expected Result: 1
Actual Result: 2
```