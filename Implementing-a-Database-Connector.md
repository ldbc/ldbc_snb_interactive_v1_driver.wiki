Consider a fictional workload the generates a stream of operations containing only two different operation types: `ReadOperation` and `UpdateOperation`. The definitions for these two operations would look as follows:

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
A quick look at these classes tells us two things: (1) the parameters they contain (2) the result type they expect. From the generic type parameter we can see the expected result type, and the getter methods tell us what parameters the operation contains. 

For example, from `ReadOperation extends Operation<Map<String, ByteIterator>>` we know the expected result type is `Map<String, ByteIterator>`, and from the getters we know the parameters are `String table`, `String key`, and `List<String> fields`.