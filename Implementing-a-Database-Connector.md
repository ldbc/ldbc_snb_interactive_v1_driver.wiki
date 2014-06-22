Imagine we are implementing a database connector for some fictional workload. 
We will begin with a brief summary of the workload, then move on to how a database connector would be implemented for that workload.

#### Workload
Consider a fictional workload that generates an operation stream consisting of only two different operation types: `ReadOperation` and `UpdateOperation`.

```java
public class ReadOperation extends Operation<Integer> {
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

For example, from `ReadOperation extends Operation<Integer>` we know the expected result type is `Integer`, and from the getters we know the parameters are `String table`, `String key`, and `List<String> fields`.

#### Database Connector
To implement a database connector for this workload we will need to extend all three classes: `Db`, `OperationHandler`, and `DbConnectionState`.
We'll explain each of these shortly, in more or less detail, but first please refer to the complete code for this fictional database connector, below.

```java
public class BasicDb extends Db {
    static class BasicClient {
        BasicClient(String connectionUrl) {
            // TODO add actual initialization
        }
        Object execute(String queryString, Map<String, Object> queryParams) {
            // TODO add actual logic
            return null;
        }
    }

    static class BasicDbConnectionState extends DbConnectionState {
        private final BasicClient basicClient;
        private BasicDbConnectionState(String connectionUrl) {
            basicClient = new BasicClient(connectionUrl);
        }
        BasicClient client() {
            return basicClient;
        }
    }

    private BasicDbConnectionState connectionState = null;

    @Override
    public void onInit(Map<String, String> properties) throws DbException {
        String connectionUrl = properties.get("url");
        connectionState = new BasicDbConnectionState(connectionUrl);
        registerOperationHandler(ReadOperation.class, ReadOperationHandler.class);
        registerOperationHandler(UpdateOperation.class, UpdateOperationHandler.class);
    }

    @Override
    public void onCleanup() throws DbException {
        // perform any necessary cleaning up
    }

    public static class ReadOperationHandler extends OperationHandler<ReadOperation> {
        @Override
        public OperationResult executeOperation(ReadOperation operation) {
            Map<String, Object> queryParams = new HashMap<>();
            queryParams.put("table", operation.getTable());
            queryParams.put("key", operation.getKey());
            queryParams.put("fields", operation.getFields());

            // TODO replace with actual query string
            String queryString = null;

            BasicClient client = ((BasicDbConnectionState) dbConnectionState()).client();
            Integer result = (Integer) client.execute(queryString, queryParams);

            return operation.buildResult(0, result);
        }
    }

    public static class UpdateOperationHandler extends OperationHandler<UpdateOperation> {
        @Override
        public OperationResult executeOperation(UpdateOperation operation) {
            Map<String, Object> queryParams = new HashMap<>();
            queryParams.put("table", operation.getTable());
            queryParams.put("key", operation.getKey());
            queryParams.put("values", operation.getValues());

            // TODO replace with actual query string
            String queryString = null;

            BasicClient client = ((BasicDbConnectionState) dbConnectionState()).client();
            Object result = client.execute(queryString, queryParams);

            return operation.buildResult(0, result);
        }
    }

    @Override
    protected DbConnectionState getConnectionState() throws DbException {
        return connectionState;
    }
}
```

more words