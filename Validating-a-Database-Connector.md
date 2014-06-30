To validate 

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