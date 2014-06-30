After a database connector (i.e., implementations of `Db`, `OperationHandler`, `DbConnectionState`) has been created, it needs to be tested for correctness. In addition to whatever tests you have (hopefully) performed yourself, the driver provides a mechanism for testing your database connector against a given workload and dataset.

It is the responsibility of the workload developer to also provide a _validation dataset_ and _validation operation set_, which others can then use to test their database connector implementations.

asdf


Validation File Format

```
serializedOperation|serializedOperationResult
```

From Our Example

Operation `ReadOperation` has parameters `String table`, `String key`, and `List<String> fields`, 
and has result type `Integer`.

Example Validation File

```
["com.workloads.imaginary.ReadOperation","tableX","key1",["fieldA","fieldB"]]|1]
["com.workloads.imaginary.ReadOperation","tableY","key2",["fieldC","fieldD"]]|2]
["com.workloads.imaginary.ReadOperation","tableZ","key3",["fieldE","fieldF"]]|42]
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