#Principles
Assuming you have [implemented a database connection](Implementing a Database Connector), you can now implement a workload by:
1. Providing operation handlers for all its operations. 
2. Registering these handlers within the `onInit` method of the connector you implemented. 

##Creating an operation handler
Operation handlers extend the `OperationHandler` class and should override its a single method `executeOperation`.
An operation handler performs three tasks:
1. Unpack operation parameters from the given operators. 
2. Construct and perform a query / operational plan to enact the required operation given the supplied parameters.
3. Reports the results of the operation (records for a read operation, status code for a write / update operation). 

Consider the following simplified example extracted from a dummy implementation for the interactive workload supplied with the driver ([full source code here]()):

```java
    public static class LdbcQuery1Handler implements OperationHandler<LdbcQuery1, DummyDbConnectionState> {
        @Override
        public void executeOperation(LdbcQuery1 operation, DummyDbConnectionState dbConnectionState, ResultReporter resultReporter) throws DbException {
            sleep(sleepDurationAsNano);
            resultReporter.report(0, DummyLdbcSnbInteractiveOperationResultSets.read1Results(), operation);
        }
    }
```
#Reference Implementations