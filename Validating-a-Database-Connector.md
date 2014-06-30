**TODO**

asdf

```
serializedOperation|serializedOperationResult
```

operation `ReadOperation` has parameters `String table`, `String key`, and `List<String> fields`, 
and has result type `Integer`.

```
["com.workloads.imaginary.ReadOperation","tableX","key1",["fieldA","fieldB"]]|1]
["com.workloads.imaginary.ReadOperation","tableY","key2",["fieldC","fieldD"]]|2]
["com.workloads.imaginary.ReadOperation","tableZ","key3",["fieldE","fieldF"]]|42]
```