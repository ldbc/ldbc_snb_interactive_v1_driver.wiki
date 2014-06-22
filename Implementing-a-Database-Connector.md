Imagine we are implementing a database connector for some fictional workload. 
We will begin with a brief summary of the workload, then move on to how a database connector would be implemented for that workload.

#### Workload
Consider a fictional workload the generates a stream of operations containing only two different operation types: `ReadOperation` and `UpdateOperation`.

```java
public class ReadOperation extends Operation<Map<String, ByteIterator>> {
    private final String table;
    private final String key;
    private final List<String> fields;
    public ReadOperation(String table, String key, List<String> fields) {
        this.table = table;
        this.key = key;
        this.fields = fields;
    }
    public String getTable() {
        return table;
    }
    public String getKey() {
        return key;
    }
    public List<String> getFields() {
        return fields;
    }
}
```
```java
public class UpdateOperation extends Operation<Object> {
    private final String table;
    private final String key;
    private final Map<String, ByteIterator> values;
    public UpdateOperation(String table, String key, Map<String, ByteIterator> values) {
        this.table = table;
        this.key = key;
        this.values = values;
    }
    public String getTable() {
        return table;
    }
    public String getKey() {
        return key;
    }
    public Map<String, ByteIterator> getValues() {
        return values;
    }
}
```
These class definitions tell us two things about these operations: (1) their parameters (2) their expected result types. The generic type parameter tells us the expected result type, and the getter methods tell us what parameters the operations contain.

For example, from `ReadOperation extends Operation<Map<String, ByteIterator>>` we know the expected result type is `Map<String, ByteIterator>`, and from the getters we know the parameters are `String table`, `String key`, and `List<String> fields`.