<div align="center">

# Developer Guide

**Build, run, and monitor async jobs with the Async Job Load Balancer Framework.**

[← Back to README](README.md) · [API Reference](API_Reference.md) · [Report an Issue](https://github.com/akohan91/libak-salesforce-async-job-load-balancer/issues)

</div>

---

This guide shows you how to implement asynchronous job processing with the framework. You'll learn how to create batch and queueable jobs, pass parameters to them, monitor their execution, and chain them together.

## Table of Contents

- [Introduction](#introduction)
- [Prerequisites](#prerequisites)
- [Understanding Core Components](#understanding-core-components)
- [Tutorial 1: Building Your First Batch Job](#tutorial-1-building-your-first-batch-job)
- [Tutorial 2: Building Your First Queueable Job](#tutorial-2-building-your-first-queueable-job)
- [Tutorial 3: Working with Payloads](#tutorial-3-working-with-payloads)
- [Best Practices](#best-practices)
- [Advanced Topics](#advanced-topics)
- [Next Steps](#next-steps)

---

## Introduction

The framework simplifies asynchronous job management in Salesforce by providing:

| | Capability | Description |
|---|---|---|
| 🧱 | **Abstract base classes** | `BatchableJob` and `QueueableJob` publish lifecycle events for you |
| ⚖️ | **Automatic load balancing** | Batch jobs start only while flex queue slots are available |
| 👀 | **Built-in monitoring** | Track job status and timestamps from request to completion |
| 🛡️ | **Error handling** | Exception messages and stack traces are saved on the job request |

By the end of this guide, you'll be able to create production-ready async jobs that scale efficiently.

---

## Prerequisites

### Required Environment

- A Salesforce Developer Edition org, scratch org, or sandbox (API version 62.0 or higher)
- [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli) (`sf`), optional, for deployment
- Basic understanding of Apex
- Familiarity with Batch Apex and Queueable Apex

### Installation Steps

If you haven't installed the framework yet:

1. **Clone the repository:**

   ```bash
   git clone https://github.com/akohan91/libak-salesforce-async-job-load-balancer.git
   cd libak-salesforce-async-job-load-balancer
   ```

2. **Deploy to your org:**

   ```bash
   sf project deploy start --source-dir force-app --target-org YourOrgAlias
   ```

3. **Assign the permission set** (if needed):

   ```bash
   sf org assign permset --name AsyncLoadBalancer --target-org YourOrgAlias
   ```

4. **Verify the installation** in Setup:
   - **Platform Events**: check for `AsyncJob__e`
   - **Object Manager**: check for `AsyncJobRequest__c`

---

## Understanding Core Components

### AsyncJobRequest__c

The custom object that stores job requests. Key fields:

| Field | Description |
|---|---|
| `JobName__c` | Name of your Apex job class (required) |
| `JobStatus__c` | Current status: `Waiting` (default), `Pending`, `Processing`, `Completed`, `Failed` |
| `RecordTypeId` | `Batchable` or `Queueable` |
| `BatchSize__c` | Records per batch (batch jobs only) |
| `Payload__c` | String passed to your job, typically JSON |
| `JobId__c` | Id of the `AsyncApexJob` the framework started |
| `ErrorMessage__c` | Error details, appended each time an error is reported |

### AsyncJob__e

The Platform Event that components use to communicate. Actions:

| Action | Purpose |
|---|---|
| `QUEUE_JOB` | Start the next waiting job of a given type |
| `CHANGE_STATUS` | Update a job request's status |
| `ADD_ERROR` | Append an error message to a job request |

### Base Classes

| Class | Description |
|---|---|
| `BatchableJob` | Extend for batch jobs |
| `QueueableJob` | Extend for queueable jobs |
| `AsyncJob` | Parent of both; holds the payload and builds lifecycle events |

### Service Classes

| Class | Description |
|---|---|
| `AsyncJobEventService` | Routes events to the right handler |
| `AsyncJobRequestService` | Publishes `QUEUE_JOB` events for new job requests |
| `BatchableJobProcessor` | Starts the next waiting batch job |
| `QueueableJobProcessor` | Enqueues the next waiting queueable job |

---

## Tutorial 1: Building Your First Batch Job

In this tutorial, you'll create a batch job that processes Account records and updates their descriptions.

**Goal:** a batch job that

- Queries all Account records
- Appends a timestamp to each Account's description
- Processes records in batches of 200
- Tracks its execution status automatically

### Step 1: Create the Batch Job Class

Create an Apex class that extends `BatchableJob`:

```apex
public with sharing class UpdateAccountDescriptionBatch extends BatchableJob {

    protected override Database.QueryLocator doStart(Database.BatchableContext bc) {
        // Return query locator - this method is called once at the start
        return Database.getQueryLocator([
            SELECT Id, Name, Description
            FROM Account
        ]);
    }

    protected override void doExecute(Database.BatchableContext bc, List<SObject> scope) {
        // Process each batch - this method is called for each batch
        List<Account> accountsToUpdate = new List<Account>();

        for (Account acc : (List<Account>) scope) {
            String timestamp = String.valueOf(Datetime.now());
            acc.Description = (acc.Description != null ? acc.Description + '\n' : '')
                            + 'Updated on: ' + timestamp;
            accountsToUpdate.add(acc);
        }

        if (!accountsToUpdate.isEmpty()) {
            update accountsToUpdate;
        }
    }

    protected override void doFinish(Database.BatchableContext bc) {
        // Optional: Cleanup or post-processing logic
        System.debug('Batch job completed successfully');
    }
}
```

**What's happening:**

| Method | Role |
|---|---|
| `doStart()` | Returns a `QueryLocator` for all Accounts. The framework publishes the `Processing` status first. |
| `doExecute()` | Processes each batch of records. This is where your business logic lives. |
| `doFinish()` | Runs after all batches complete. Use it for cleanup or follow-up actions. |

> [!NOTE]
> You don't need to publish status events yourself. `BatchableJob` publishes `Processing`, `Completed`, and `Failed` for you.

> [!WARNING]
> An exception in `doExecute()` is logged to `ErrorMessage__c`, but it fails only that batch. Salesforce keeps running the remaining batches and `finish()`, so the request still ends as `Completed`. Only exceptions in `doStart()` or `doFinish()` set the status to `Failed`.

### Step 2: Create a Job Request

Start the batch job by inserting an `AsyncJobRequest__c` record:

```apex
AsyncJobRequest__c jobRequest = new AsyncJobRequest__c(
    JobName__c = 'UpdateAccountDescriptionBatch',
    RecordTypeId = AsyncJobRequestConstants.recordType.BatchableId,
    BatchSize__c = 200
);
insert jobRequest;
```

**What's happening:**

| Field | Value |
|---|---|
| `JobName__c` | The name of your class. If no class with this name exists, the request is set to `Failed` with an error message. |
| `RecordTypeId` | The Batchable record type Id from `AsyncJobRequestConstants` |
| `BatchSize__c` | Records per batch (1–2000), passed to `Database.executeBatch`. Always set it for batch jobs. |

### Step 3: Monitor Execution

Open the job request record to follow your job:

| Field | Meaning |
|---|---|
| **Job Status** | Progresses `Waiting` → `Pending` → `Processing` → `Completed` (or `Failed`) |
| **Requested Time** | When the job was enqueued (status `Pending`) |
| **Processed Time** | When execution started (status `Processing`) |
| **Finished Time** | When the job completed (status `Completed`) |
| **Job Id** | The `AsyncApexJob` Id; find it in **Setup → Apex Jobs** |

> [!TIP]
> The framework doesn't ship a custom tab for `AsyncJobRequest__c`. Create one in **Setup → Tabs** to browse requests with list views, or query them with SOQL.

---

## Tutorial 2: Building Your First Queueable Job

In this tutorial, you'll create a queueable job that sends email notifications.

**Goal:** a queueable job that

- Retrieves high-value opportunities closing soon
- Sends email notifications to their owners
- Can be followed by another job (see [Job Chaining](#job-chaining))

### Step 1: Create the Queueable Job Class

```apex
public with sharing class OpportunityNotificationQueueable extends QueueableJob {

    protected override void doExecute(QueueableContext context) {
        // Query opportunities closing in the next 7 days
        List<Opportunity> opportunities = [
            SELECT Id, Name, Amount, CloseDate, Owner.Email, Account.Name
            FROM Opportunity
            WHERE CloseDate = NEXT_N_DAYS:7
            AND Amount > 100000
            AND IsClosed = false
            LIMIT 100
        ];

        if (opportunities.isEmpty()) {
            return;
        }

        // Send email notifications
        List<Messaging.SingleEmailMessage> emails = new List<Messaging.SingleEmailMessage>();

        for (Opportunity opp : opportunities) {
            Messaging.SingleEmailMessage email = new Messaging.SingleEmailMessage();
            email.setToAddresses(new List<String>{ opp.Owner.Email });
            email.setSubject('High-Value Opportunity Closing Soon: ' + opp.Name);
            email.setPlainTextBody(
                'The opportunity "' + opp.Name + '" for account "' + opp.Account.Name +
                '" is closing on ' + opp.CloseDate.format() +
                ' with amount $' + opp.Amount.format() + '.\n\n' +
                'Please ensure all follow-up activities are completed.'
            );
            emails.add(email);
        }

        if (!emails.isEmpty()) {
            Messaging.sendEmail(emails);
        }
    }
}
```

**What's happening:**

1. **`doExecute()`** contains all the queueable logic. There are no start or finish methods.
2. **Callouts** are allowed: the base class implements `Database.AllowsCallouts`.
3. **Error handling**: the base class attaches a Finalizer that captures any unhandled exception.

> [!NOTE]
> Queueable jobs use the `Finalizer` interface for error handling. If an unhandled exception occurs, the framework logs the error and sets the job status to `Failed`. Otherwise it sets `Completed`.

### Step 2: Create a Job Request

```apex
AsyncJobRequest__c jobRequest = new AsyncJobRequest__c(
    JobName__c = 'OpportunityNotificationQueueable',
    RecordTypeId = AsyncJobRequestConstants.recordType.QueueableId
);
insert jobRequest;
```

**What's happening:**

1. Queueable jobs don't need `BatchSize__c`.
2. The framework enqueues the job as soon as its `QUEUE_JOB` event is handled. Unlike batch jobs, queueable requests have no capacity check.

### Step 3: Verify Execution

Open the job request record to check:

- Status changes
- Execution timestamps
- Error messages, if the job fails

---

## Tutorial 3: Working with Payloads

Often you need to pass parameters to your jobs. The framework has built-in payload support.

**Goal:** a batch job that accepts parameters:

- A record type developer name to filter Accounts
- A custom message to add to descriptions

### Step 1: Create a Batch Job with Payload Handling

```apex
public with sharing class ParameterizedAccountBatch extends BatchableJob {

    private String recordTypeName;
    private String customMessage;

    protected override Database.QueryLocator doStart(Database.BatchableContext bc) {
        // Parse the payload in doStart
        if (String.isNotBlank(this.jobPayload)) {
            Map<String, Object> payloadMap = (Map<String, Object>) JSON.deserializeUntyped(this.jobPayload);
            this.recordTypeName = (String) payloadMap.get('recordTypeName');
            this.customMessage = (String) payloadMap.get('customMessage');
        }

        // Build dynamic query based on payload
        String query = 'SELECT Id, Name, Description FROM Account';

        if (String.isNotBlank(this.recordTypeName)) {
            Id recordTypeId = Schema.SObjectType.Account.getRecordTypeInfosByDeveloperName()
                .get(this.recordTypeName)
                .getRecordTypeId();
            query += ' WHERE RecordTypeId = \'' + recordTypeId + '\'';
        }

        return Database.getQueryLocator(query);
    }

    protected override void doExecute(Database.BatchableContext bc, List<SObject> scope) {
        List<Account> accountsToUpdate = new List<Account>();

        for (Account acc : (List<Account>) scope) {
            acc.Description = (acc.Description != null ? acc.Description + '\n' : '')
                            + this.customMessage;
            accountsToUpdate.add(acc);
        }

        if (!accountsToUpdate.isEmpty()) {
            update accountsToUpdate;
        }
    }

    protected override void doFinish(Database.BatchableContext bc) {
        System.debug('Parameterized batch completed: ' + this.recordTypeName);
    }
}
```

**What's happening:**

1. The protected `jobPayload` property is inherited from the `AsyncJob` base class.
2. You parse the JSON payload in `doStart()`. Because `BatchableJob` implements `Database.Stateful`, the parsed values stay available in `doExecute()` and `doFinish()`.
3. The parameters customize the job's behavior.

### Step 2: Create a Job Request with Payload

```apex
// Prepare payload as JSON
Map<String, Object> payloadMap = new Map<String, Object>{
    'recordTypeName' => 'PersonAccount',
    'customMessage' => 'Processed by automated batch job - High Priority'
};

AsyncJobRequest__c jobRequest = new AsyncJobRequest__c(
    JobName__c = 'ParameterizedAccountBatch',
    RecordTypeId = AsyncJobRequestConstants.recordType.BatchableId,
    BatchSize__c = 200,
    Payload__c = JSON.serialize(payloadMap)
);
insert jobRequest;
```

**What's happening:**

1. Create a map with your parameters.
2. Serialize it to a JSON string.
3. Set the `Payload__c` field.
4. The framework passes it to your job through `withPayload()` before starting it.

> [!NOTE]
> `Payload__c` is a Long Text Area with a 131,072-character limit. For complex payloads, store references (Ids, names) instead of large data structures.

---

## Best Practices

### 1. Job Design

**Keep jobs focused**

- Give each job a single, well-defined purpose
- Avoid mixing unrelated business logic in one job
- Break complex operations into multiple smaller jobs

**Bulkify your code**

- Always process collections, not individual records
- Avoid SOQL and DML inside loops
- Use maps for efficient lookups

**Handle large data volumes**

- For batch jobs, use appropriate batch sizes (typically 200–500)
- Consider data volume when setting the batch size
- Test with realistic data volumes

### 2. Error Handling

**Fail gracefully**

- Use `Database.update(records, false)` for partial-success scenarios
- Log detailed error information for troubleshooting
- Implement retry logic for transient errors; the framework doesn't retry failed jobs

**Monitor job health**

- Check regularly for failed jobs
- Set up alerts for critical job failures
- Review error messages and patterns

---

## Advanced Topics

### Job Chaining

Run jobs in sequence by creating the next job request when the current job finishes:

```apex
public class Step1Batch extends BatchableJob {
    // doStart() and doExecute() omitted for brevity

    protected override void doFinish(Database.BatchableContext bc) {
        // Start next job in the chain
        AsyncJobRequest__c nextJob = new AsyncJobRequest__c(
            JobName__c = 'Step2Batch',
            RecordTypeId = AsyncJobRequestConstants.recordType.BatchableId,
            BatchSize__c = 200
        );
        insert nextJob;
    }
}
```

### Try the Demo App

The `demo-app` directory contains a load test for the framework:

| Component | Description |
|---|---|
| `TestBatch` | A `BatchableJob` that fails at random (~50% of runs) |
| `TestQueueable` | A `QueueableJob` that fails at random (50% of runs) |
| `AsyncJobRequestScheduler` | Inserts 100 `TestBatch` and 100 `TestQueueable` requests, then reschedules itself every 2 minutes |
| `eventSubscriber` (LWC) | Logs every `AsyncJob__e` event to the browser console |

Deploy it and start the scheduler:

```bash
sf project deploy start --source-dir demo-app --target-org YourOrgAlias
```

```apex
// Execute Anonymous: start the first run in 1 minute
AsyncJobRequestScheduler.scheduleJob(1);
```

> [!WARNING]
> The scheduler keeps rescheduling itself. Delete its scheduled job in **Setup → Scheduled Jobs** to stop it, and use it only in a scratch or developer org.

---

## Next Steps

Now that you've completed the tutorials, you're ready to:

1. **Explore the [API Reference](API_Reference.md)** for all classes and methods
2. **Review the demo app** in the `demo-app` directory for more examples
3. **Build your own jobs** by applying these patterns to your use cases
4. **Contribute** your improvements back to the project

For questions or issues, please [open a GitHub issue](https://github.com/akohan91/libak-salesforce-async-job-load-balancer/issues).

Happy coding!
