<div align="center">

# API Reference

**Technical reference for the public classes, interfaces, constants, and objects of the Async Job Load Balancer Framework.**

[← Back to README](README.md) · [Developer Guide](Developer_Guide.md) · [Report an Issue](https://github.com/akohan91/libak-salesforce-async-job-load-balancer/issues)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Constants](#constants)
  - [AsyncJobRequestConstants](#asyncjobrequestconstants)
  - [AsyncJobEventConstants](#asyncjobeventconstants)
- [Interfaces](#interfaces)
  - [IAsyncJobExecutor](#iasyncjobexecutor)
  - [IAsyncJobEventHandler](#iasyncjobeventhandler)
- [Core Classes](#core-classes)
  - [AsyncJob](#asyncjob)
  - [BatchableJob](#batchablejob)
  - [QueueableJob](#queueablejob)
  - [AsyncJobRequest](#asyncjobrequest)
- [Service Classes](#service-classes)
  - [AsyncJobEventService](#asyncjobeventservice)
  - [AsyncJobRequestService](#asyncjobrequestservice)
  - [BatchableFlexQueueService](#batchableflexqueueservice)
- [Processor Classes](#processor-classes)
  - [BatchableJobProcessor](#batchablejobprocessor)
  - [QueueableJobProcessor](#queueablejobprocessor)
- [Event Handler Classes](#event-handler-classes)
  - [QueueJobEventHandler](#queuejobeventhandler)
  - [ChangeStatusJobEventHandler](#changestatusjobeventhandler)
  - [ErrorJobEventHandler](#errorjobeventhandler)
- [Utility Classes](#utility-classes)
  - [AsyncJobRequestSelector](#asyncjobrequestselector)
  - [AsyncJobRequestDistributor](#asyncjobrequestdistributor)
- [Triggers](#triggers)
- [Custom Objects](#custom-objects)
  - [AsyncJobRequest__c](#asyncjobrequest__c)
  - [AsyncJob__e](#asyncjob__e)
- [Extension Examples](#extension-examples)

---

## Overview

Use this reference when you:

- Extend the framework with custom implementations
- Need exact method signatures and parameters
- Implement custom event handlers or executors
- Troubleshoot integration issues

---

## Constants

### AsyncJobRequestConstants

`public with sharing class`

Constants related to async job requests.

| Constant | Type | Value |
|---|---|---|
| `ERROR_TMPL` | `String` | `'\rError Message:\r{0}\rStack Trace:\r{1}'` |

`ERROR_TMPL` formats error messages: `{0}` is the exception message and `{1}` is the stack trace.

#### `enum JobStatus`

Status values for async job requests:

| Value | Description |
|---|---|
| `Waiting` | Request created, waiting to be picked up (picklist default) |
| `Pending` | Job enqueued in Salesforce |
| `Processing` | Job currently executing |
| `Completed` | Job finished successfully |
| `Failed` | Job encountered an error |

#### `enum RecordTypeName`

Developer names of the `AsyncJobRequest__c` record types:

| Value | Description |
|---|---|
| `Batchable` | For Batch Apex jobs |
| `Queueable` | For Queueable Apex jobs |

#### `public static RecordType recordType`

Lazily initialized singleton of the inner class `AsyncJobRequestConstants.RecordType`, which exposes the record type Ids:

| Property | Type | Description |
|---|---|---|
| `BatchableId` | `Id` | Record type Id for Batchable jobs (`null` if the record type is missing) |
| `QueueableId` | `Id` | Record type Id for Queueable jobs (`null` if the record type is missing) |

Both properties are `{ get; private set; }`.

---

### AsyncJobEventConstants

`public with sharing class`

Constants for async job events.

#### `enum Action`

Platform Event action types:

| Value | Description |
|---|---|
| `ADD_ERROR` | Append an error message to a job request |
| `QUEUE_JOB` | Start the next waiting job of a given type |
| `CHANGE_STATUS` | Update a job request's status |

---

## Interfaces

### IAsyncJobExecutor

`public interface`

Interface for job executor implementations.

```apex
public interface IAsyncJobExecutor {
    void executeJob();
}
```

#### `void executeJob()`

Picks the next job from the queue and starts it.

- **Returns:** `void`

Implement this interface to create executors for new job types:

```apex
public class CustomJobExecutor implements IAsyncJobExecutor {
    public void executeJob() {
        // Custom execution logic
    }
}
```

---

### IAsyncJobEventHandler

`public interface`

Interface for event handler implementations.

```apex
public interface IAsyncJobEventHandler {
    void handleEvent(AsyncJob__e event);
}
```

#### `void handleEvent(AsyncJob__e event)`

Handles a platform event.

| Parameter | Type | Description |
|---|---|---|
| `event` | `AsyncJob__e` | The platform event to process |

- **Returns:** `void`

Implement this interface to create handlers for new event action types:

```apex
public class CustomEventHandler implements IAsyncJobEventHandler {
    public void handleEvent(AsyncJob__e event) {
        // Custom event handling logic
    }
}
```

---

## Core Classes

### AsyncJob

`public with sharing virtual class`

Base class for all async jobs. Holds the payload and builds lifecycle events.

#### Properties

| Property | Type | Description |
|---|---|---|
| `jobPayload` | `protected String` | The payload string with job parameters (typically JSON). Set by `withPayload()`. |

#### `public AsyncJob withPayload(String payload)`

Sets the job payload. The processors call it with `AsyncJobRequest__c.Payload__c` before starting your job.

| Parameter | Type | Description |
|---|---|---|
| `payload` | `String` | JSON string or other serialized parameters |

- **Returns:** `AsyncJob`, the current instance for method chaining

> [!NOTE]
> The return type is `AsyncJob`, not your subclass. Cast the result if you chain subclass methods.

```apex
MyBatchJob job = new MyBatchJob();
job.withPayload('{"recordTypeName": "PersonAccount"}');
```

#### `public AsyncJob__e createJobErrorEvent(Exception exc, Id asyncJobId)`

Creates an `ADD_ERROR` event whose payload is the exception message and stack trace, formatted with `ERROR_TMPL`.

| Parameter | Type | Description |
|---|---|---|
| `exc` | `Exception` | The exception that occurred |
| `asyncJobId` | `Id` | The `AsyncApexJob` Id |

- **Returns:** `AsyncJob__e`, ready to publish

The framework calls it for you, but you can use it in your own job:

```apex
try {
    // risky operation
} catch (Exception e) {
    EventBus.publish(this.createJobErrorEvent(e, bc.getJobId()));
}
```

#### `public AsyncJob__e createJobChangeStatusEvent(AsyncJobRequestConstants.JobStatus newStatus, Id asyncJobId)`

Creates a `CHANGE_STATUS` event whose payload is a serialized `ChangeStatusPayload` stamped with `Datetime.now()`.

| Parameter | Type | Description |
|---|---|---|
| `newStatus` | `AsyncJobRequestConstants.JobStatus` | The new status |
| `asyncJobId` | `Id` | The `AsyncApexJob` Id |

- **Returns:** `AsyncJob__e`, ready to publish

#### `AsyncJob.ChangeStatusPayload`

`public class` (inner)

Wrapper for status change information.

| Property | Type | Description |
|---|---|---|
| `status` | `AsyncJobRequestConstants.JobStatus` | The new status (`{ get; private set; }`) |
| `changedDatetime` | `Datetime` | When the status changed (`{ get; private set; }`) |

##### `public ChangeStatusPayload(AsyncJobRequestConstants.JobStatus status, Datetime changedDatetime)`

| Parameter | Type | Description |
|---|---|---|
| `status` | `AsyncJobRequestConstants.JobStatus` | The new status |
| `changedDatetime` | `Datetime` | When the status changed |

##### `public String json()`

Serializes the payload to JSON.

- **Returns:** `String`, the JSON representation

---

### BatchableJob

`public with sharing abstract class` · extends `AsyncJob` · implements `Database.Batchable<SObject>`, `Database.Stateful`, `Database.AllowsCallouts`

Abstract base class for Batch Apex jobs with automatic lifecycle management.

| Feature | Description |
|---|---|
| `Database.Stateful` | Instance variables persist across batch executions |
| `Database.AllowsCallouts` | Jobs can make HTTP callouts |
| Automatic error handling | Exceptions are logged to the job request |
| Status tracking | Status events are published automatically |

#### `abstract protected Database.QueryLocator doStart(Database.BatchableContext batchContext)`

Defines the query for the records to process.

| Parameter | Type | Description |
|---|---|---|
| `batchContext` | `Database.BatchableContext` | Batch context provided by Salesforce |

- **Returns:** `Database.QueryLocator` for batch processing

```apex
protected override Database.QueryLocator doStart(Database.BatchableContext bc) {
    return Database.getQueryLocator([SELECT Id FROM Account]);
}
```

#### `abstract protected void doExecute(Database.BatchableContext batchContext, List<SObject> scope)`

Processes each batch of records.

| Parameter | Type | Description |
|---|---|---|
| `batchContext` | `Database.BatchableContext` | Batch context provided by Salesforce |
| `scope` | `List<SObject>` | Records in the current batch |

- **Returns:** `void`

```apex
protected override void doExecute(Database.BatchableContext bc, List<SObject> scope) {
    // Process records in scope
}
```

#### `abstract protected void doFinish(Database.BatchableContext batchContext)`

Runs post-processing logic after all batches complete. It's abstract, so you must implement it, even with an empty body.

| Parameter | Type | Description |
|---|---|---|
| `batchContext` | `Database.BatchableContext` | Batch context provided by Salesforce |

- **Returns:** `void`

```apex
protected override void doFinish(Database.BatchableContext bc) {
    // Optional cleanup logic
}
```

#### `public Database.QueryLocator start(Database.BatchableContext batchContext)`

`Database.Batchable` implementation. Publishes the `Processing` status, then delegates to `doStart()`.

- **Returns:** the `Database.QueryLocator` from `doStart()`
- **Throws:** rethrows any exception from `doStart()` after publishing an `ADD_ERROR` event and the `Failed` status

#### `public void execute(Database.BatchableContext batchContext, List<SObject> scope)`

`Database.Batchable` implementation. Delegates to `doExecute()`.

- **Throws:** rethrows any exception from `doExecute()` after publishing an `ADD_ERROR` event

> [!WARNING]
> `execute()` doesn't publish the `Failed` status. Salesforce continues with the remaining batches and `finish()`, so the request ends as `Completed` with the error recorded in `ErrorMessage__c`.

#### `public void finish(Database.BatchableContext batchContext)`

`Database.Batchable` implementation. Delegates to `doFinish()`, then publishes the `Completed` status.

- **Throws:** rethrows any exception from `doFinish()` after publishing an `ADD_ERROR` event and the `Failed` status

`start()`, `execute()`, and `finish()` aren't virtual, so subclasses can't override them.

#### `BatchableJob.BatchJobException`

`public class` (inner) · extends `Exception`

Custom exception type available to batch jobs.

---

### QueueableJob

`public with sharing abstract class` · extends `AsyncJob` · implements `Queueable`, `Finalizer`, `Database.AllowsCallouts`

Abstract base class for Queueable Apex jobs with automatic lifecycle management.

| Feature | Description |
|---|---|
| Finalizer pattern | Captures errors even for unhandled exceptions |
| `Database.AllowsCallouts` | Jobs can make HTTP callouts |
| Status tracking | Status events are published automatically |

#### `abstract protected void doExecute(QueueableContext context)`

Runs the queueable job logic.

| Parameter | Type | Description |
|---|---|---|
| `context` | `QueueableContext` | Queueable context provided by Salesforce |

- **Returns:** `void`

```apex
protected override void doExecute(QueueableContext context) {
    // Your queueable logic here
}
```

#### `public void execute(QueueableContext context)`

`Queueable` implementation. Attaches the finalizer, publishes the `Processing` status, then calls `doExecute()`.

#### `public void execute(System.FinalizerContext context)`

`Finalizer` implementation.

- On `UNHANDLED_EXCEPTION`: publishes an `ADD_ERROR` event and the `Failed` status
- Otherwise: publishes the `Completed` status

Neither `execute()` method is virtual, so subclasses can't override them.

#### `virtual protected void attachFinalizer()`

Attaches this instance as the job's finalizer with `System.attachFinalizer()`.

- Exists so unit tests can override it
- Don't override it in production code

---

### AsyncJobRequest

`public with sharing class`

Wrapper for `AsyncJobRequest__c` records with a fluent API.

#### `public AsyncJobRequest(AsyncJobRequest__c jobRequestRecord)`

Creates a wrapper for a job request record.

| Parameter | Type | Description |
|---|---|---|
| `jobRequestRecord` | `AsyncJobRequest__c` | The record to wrap |

#### `public AsyncJobRequest__c record()`

- **Returns:** `AsyncJobRequest__c`, the wrapped record

#### `public AsyncJobRequest setJobId(Id jobId)`

Sets `JobId__c`.

| Parameter | Type | Description |
|---|---|---|
| `jobId` | `Id` | The `AsyncApexJob` Id |

- **Returns:** `AsyncJobRequest`, the current instance for method chaining

#### `public AsyncJobRequest setJobStatus(AsyncJob.ChangeStatusPayload statusPayload)`

Sets `JobStatus__c` and the timestamp field that matches the status.

| Parameter | Type | Description |
|---|---|---|
| `statusPayload` | `AsyncJob.ChangeStatusPayload` | Status change information |

- **Returns:** `AsyncJobRequest`, the current instance for method chaining

| Status | Timestamp field set to `changedDatetime` |
|---|---|
| `Pending` | `RequestedTime__c` |
| `Processing` | `ProcessedTime__c` |
| `Completed` | `FinishedTime__c` |
| `Waiting`, `Failed` | none |

#### `public AsyncJobRequest addErrorMessage(Exception exc)`

Formats the exception's message and stack trace with `ERROR_TMPL` and appends it to `ErrorMessage__c`.

| Parameter | Type | Description |
|---|---|---|
| `exc` | `Exception` | The exception that occurred |

- **Returns:** `AsyncJobRequest`, the current instance for method chaining

#### `public AsyncJobRequest addErrorMessage(String errorMessage)`

Appends a message to `ErrorMessage__c`, or sets it if the field is empty.

| Parameter | Type | Description |
|---|---|---|
| `errorMessage` | `String` | The error message to add |

- **Returns:** `AsyncJobRequest`, the current instance for method chaining

#### `public AsyncJobRequest updateRecord()`

Saves the wrapped record with `update`.

- **Returns:** `AsyncJobRequest`, the current instance for method chaining
- **Throws:** `DmlException` if the update fails

```apex
AsyncJobRequest jobRequest = new AsyncJobRequest(jobRequestRecord);
jobRequest.setJobId(jobId)
          .setJobStatus(new AsyncJob.ChangeStatusPayload(AsyncJobRequestConstants.JobStatus.Pending, Datetime.now()))
          .updateRecord();
```

---

## Service Classes

### AsyncJobEventService

`public with sharing class`

Routes platform events to the handler for their action.

| Property | Type | Description |
|---|---|---|
| `instance` | `public static AsyncJobEventService` | Lazily initialized singleton |

#### `public void handleEvent(AsyncJob__e event)`

Routes an event to its handler based on `Action__c`.

| Parameter | Type | Description |
|---|---|---|
| `event` | `AsyncJob__e` | The platform event to handle |

- **Returns:** `void`

| Action | Handler |
|---|---|
| `ADD_ERROR` | `ErrorJobEventHandler` |
| `CHANGE_STATUS` | `ChangeStatusJobEventHandler` |
| `QUEUE_JOB` | `QueueJobEventHandler` |

#### `@TestVisible private void setEventHandler(AsyncJobEventConstants.Action action, IAsyncJobEventHandler handler)`

Replaces the handler for an action. Test use only.

| Parameter | Type | Description |
|---|---|---|
| `action` | `AsyncJobEventConstants.Action` | The action type |
| `handler` | `IAsyncJobEventHandler` | The handler to use |

- **Returns:** `void`

---

### AsyncJobRequestService

`public class`

Publishes `QUEUE_JOB` events for new job requests. Called by `AsyncJobRequestTrigger`.

| Property | Type | Description |
|---|---|---|
| `instance` | `@TestVisible public static AsyncJobRequestService` | Lazily initialized singleton (`private set`) |

#### `public List<Database.SaveResult> publishQueueJobEvents(List<AsyncJobRequest__c> asyncJobRequests)`

Publishes one `QUEUE_JOB` event per job request, with `JobRequestTypeId__c` set to the request's record type Id.

| Parameter | Type | Description |
|---|---|---|
| `asyncJobRequests` | `List<AsyncJobRequest__c>` | Job requests to process |

- **Returns:** `List<Database.SaveResult>` from `EventBus.publish`, or an empty list when the input is empty or bypass is on

#### `@TestVisible private AsyncJobRequestService setBypass()`

Turns on bypass mode, which skips event publishing. Test use only.

- **Returns:** `AsyncJobRequestService`, the current instance

#### `@TestVisible private AsyncJobRequestService unsetBypass()`

Turns off bypass mode. Test use only.

- **Returns:** `AsyncJobRequestService`, the current instance

---

### BatchableFlexQueueService

`public with sharing class`

Checks the Apex flex queue capacity.

| Property | Type | Description |
|---|---|---|
| `instance` | `public static BatchableFlexQueueService` | Lazily initialized singleton |

#### `public Integer getAvailableFlexQueueSlots()`

Returns the number of free flex queue slots: 100 minus the number of `AsyncApexJob` records with `JobType = 'BatchApex'` and `Status = 'Holding'`.

- **Returns:** `Integer`, from 0 to 100

```apex
Integer availableSlots = BatchableFlexQueueService.instance.getAvailableFlexQueueSlots();
if (availableSlots > 0) {
    // Enqueue batch job
}
```

---

## Processor Classes

### BatchableJobProcessor

`public with sharing class` · implements `IAsyncJobExecutor`

Starts the next waiting batch job.

#### `public void executeJob()`

1. Returns if no flex queue slots are available.
2. Gets the oldest `Waiting` batchable request; returns if there is none.
3. Instantiates the class named in `JobName__c` and casts it to `BatchableJob`.
4. Sets the payload from `Payload__c`.
5. Calls `Database.executeBatch` with `BatchSize__c`.
6. Saves the job Id and the `Pending` status.

- **Returns:** `void`

If an exception occurs after the request is loaded (for example, an unknown class name or a class that doesn't extend `BatchableJob`), the request is set to `Failed` and the error is appended to `ErrorMessage__c`.

---

### QueueableJobProcessor

`public with sharing class` · implements `IAsyncJobExecutor`

Enqueues the next waiting queueable job.

#### `public void executeJob()`

1. Gets the oldest `Waiting` queueable request; returns if there is none.
2. Instantiates the class named in `JobName__c` and casts it to `QueueableJob`.
3. Sets the payload from `Payload__c`.
4. Calls `System.enqueueJob`.
5. Saves the job Id and the `Pending` status.

- **Returns:** `void`

Error handling works the same way as in `BatchableJobProcessor`. There is no capacity check for queueable jobs.

---

## Event Handler Classes

### QueueJobEventHandler

`public with sharing class` · implements `IAsyncJobEventHandler`

Handles `QUEUE_JOB` events.

#### `public void handleEvent(AsyncJob__e event)`

Calls `executeJob()` on `BatchableJobProcessor` or `QueueableJobProcessor`, chosen by the event's `JobRequestTypeId__c`.

| Parameter | Type | Description |
|---|---|---|
| `event` | `AsyncJob__e` | The queue job event |

- **Returns:** `void`

---

### ChangeStatusJobEventHandler

`public with sharing class` · implements `IAsyncJobEventHandler`

Handles `CHANGE_STATUS` events.

#### `public void handleEvent(AsyncJob__e event)`

1. Gets the job request by `AsyncJobId__c`.
2. Deserializes `Payload__c` into an `AsyncJob.ChangeStatusPayload`.
3. Updates the status and timestamp and saves the record.
4. If the new status is `Completed` or `Failed`, publishes a `QUEUE_JOB` event for the same record type so the next waiting job can start.

| Parameter | Type | Description |
|---|---|---|
| `event` | `AsyncJob__e` | The status change event |

- **Returns:** `void`

---

### ErrorJobEventHandler

`public with sharing class` · implements `IAsyncJobEventHandler`

Handles `ADD_ERROR` events.

#### `public void handleEvent(AsyncJob__e event)`

1. Gets the job request by `AsyncJobId__c`.
2. Appends `Payload__c` to `ErrorMessage__c`.
3. Saves the record.

| Parameter | Type | Description |
|---|---|---|
| `event` | `AsyncJob__e` | The error event |

- **Returns:** `void`

---

## Utility Classes

### AsyncJobRequestSelector

`public with sharing class`

Selector for `AsyncJobRequest__c` queries.

| Property | Type | Description |
|---|---|---|
| `instance` | `public static AsyncJobRequestSelector` | Lazily initialized singleton |

#### `public AsyncJobRequest__c getById(Id asyncJobRequestId)`

| Parameter | Type | Description |
|---|---|---|
| `asyncJobRequestId` | `Id` | The job request Id |

- **Returns:** `AsyncJobRequest__c`, the job request record
- **Throws:** `QueryException` if no record is found

#### `public AsyncJobRequest__c getByJobId(Id jobId)`

Gets a job request by its `AsyncApexJob` Id (`JobId__c`).

| Parameter | Type | Description |
|---|---|---|
| `jobId` | `Id` | The `AsyncApexJob` Id |

- **Returns:** `AsyncJobRequest__c`, the job request record
- **Throws:** `QueryException` if no record is found

#### `public AsyncJobRequest__c getFirstBatchQueueItem()`

Gets the oldest `Waiting` request with the `Batchable` record type, ordered by `CreatedDate`.

- **Returns:** `AsyncJobRequest__c`, or `null` if none exist

#### `public AsyncJobRequest__c getFirstQueueableQueueItem()`

Gets the oldest `Waiting` request with the `Queueable` record type, ordered by `CreatedDate`.

- **Returns:** `AsyncJobRequest__c`, or `null` if none exist

#### `public List<AsyncJobRequest__c> getByJobStatus(String jobStatus)`

| Parameter | Type | Description |
|---|---|---|
| `jobStatus` | `String` | The job status to filter by |

- **Returns:** `List<AsyncJobRequest__c>`, matching requests ordered by `CreatedDate`

---

### AsyncJobRequestDistributor

`public with sharing class`

Groups job requests by record type.

#### Constructors

| Signature | Description |
|---|---|
| `AsyncJobRequestDistributor(List<AsyncJobRequest__c> newJobRequestRecords)` | Distributor for new job requests |
| `AsyncJobRequestDistributor(List<AsyncJobRequest__c> newJobRequestRecords, Map<Id, AsyncJobRequest__c> idToOldJobRequestRecord)` | Distributor with old and new values, for trigger contexts |

#### `public List<AsyncJobRequest__c> getNewAsyncJobRequests()`

- **Returns:** `List<AsyncJobRequest__c>`, all new records

#### `public List<AsyncJobRequest__c> getBatchableAsyncJobRequests()`

- **Returns:** `List<AsyncJobRequest__c>`, batchable requests only

#### `public List<AsyncJobRequest__c> getQueueableAsyncJobRequests()`

- **Returns:** `List<AsyncJobRequest__c>`, queueable requests only

#### `public List<AsyncJobRequest__c> getAsyncJobRequestsByRecordTypeId(Id recordTypeId)`

| Parameter | Type | Description |
|---|---|---|
| `recordTypeId` | `Id` | The record type Id to filter by |

- **Returns:** `List<AsyncJobRequest__c>`, matching requests, or an empty list

---

## Triggers

| Trigger | Object | Event | Action |
|---|---|---|---|
| `AsyncJobRequestTrigger` | `AsyncJobRequest__c` | `after insert` | `AsyncJobRequestService.instance.publishQueueJobEvents(Trigger.new)` |
| `AsyncJobEventTrigger` | `AsyncJob__e` | `after insert` | `AsyncJobEventService.instance.handleEvent(Trigger.new.get(0))` |

> [!NOTE]
> `AsyncJobEventTrigger` handles only the first event of each trigger batch. It relies on the subscriber configuration's batch size of 1 (see [AsyncJob__e](#asyncjob__e)).

---

## Custom Objects

### AsyncJobRequest__c

Custom object that stores async job requests. Record names are auto-numbered (`BJR-{000000}`).

#### Fields

| Field | Type | Description |
|---|---|---|
| `JobName__c` | Text(255), required | Name of the Apex class to run |
| `JobStatus__c` | Picklist, required, restricted | `Waiting` (default), `Pending`, `Processing`, `Completed`, `Failed` |
| `BatchSize__c` | Number(18, 0) | Batch size for batch jobs (1–2000 for a `QueryLocator`) |
| `Payload__c` | Long Text Area(131072) | Serialized job parameters (typically JSON) |
| `JobId__c` | Text(18), unique, external Id | `AsyncApexJob` Id |
| `RequestedTime__c` | Date/Time | When the job was enqueued (`Pending`) |
| `ProcessedTime__c` | Date/Time | When the job started executing (`Processing`) |
| `FinishedTime__c` | Date/Time | When the job completed (`Completed`) |
| `ErrorMessage__c` | Long Text Area(131072) | Error details; each error is appended |

#### Record Types

| Record Type | Description |
|---|---|
| `Batchable` | For Batch Apex jobs |
| `Queueable` | For Queueable Apex jobs |

---

### AsyncJob__e

High-volume Platform Event (publish immediately) for job lifecycle communication.

#### Fields

| Field | Type | Description |
|---|---|---|
| `Action__c` | Text(255), required | Event action: `ADD_ERROR`, `QUEUE_JOB`, `CHANGE_STATUS` |
| `AsyncJobId__c` | Text(18) | `AsyncApexJob` Id (used by `ADD_ERROR` and `CHANGE_STATUS`) |
| `JobRequestId__c` | Text(18) | Related `AsyncJobRequest__c` Id (not set by the framework) |
| `JobRequestTypeId__c` | Text(18) | Record type Id of the job request (used by `QUEUE_JOB`) |
| `Payload__c` | Long Text Area(131072) | Event-specific payload: error text or `ChangeStatusPayload` JSON |

#### Event Subscriber Configuration

| Setting | Value |
|---|---|
| Configuration name | `AsyncJobEvent` |
| Platform Event | `AsyncJob__e` |
| Batch size | 1 |
| Trigger | `AsyncJobEventTrigger` |

---

## Extension Examples

### Custom Event Handler

```apex
public class CustomActionHandler implements IAsyncJobEventHandler {
    public void handleEvent(AsyncJob__e event) {
        // Custom logic
        System.debug('Custom action triggered: ' + event.Payload__c);
    }
}
```

To register a handler for a new action:

1. Add the value (for example, `CUSTOM_ACTION`) to `AsyncJobEventConstants.Action`.
2. Add `AsyncJobEventConstants.Action.CUSTOM_ACTION => new CustomActionHandler()` to the handler map in `AsyncJobEventService`.

> [!NOTE]
> `AsyncJobEventService.setEventHandler()` is `private` and `@TestVisible`, so it works only in unit tests.

### Custom Job Executor

```apex
public class CustomJobExecutor implements IAsyncJobExecutor {
    public void executeJob() {
        // Retrieve job from custom source
        CustomJobRequest__c jobRequest = getNextCustomJob();

        // Execute custom logic
        processCustomJob(jobRequest);
    }
}
```

`CustomJobRequest__c`, `getNextCustomJob()`, and `processCustomJob()` are placeholders for your own code. To run the executor, map a record type Id to it in `QueueJobEventHandler`.

---

For implementation examples and tutorials, see the [Developer Guide](Developer_Guide.md).
