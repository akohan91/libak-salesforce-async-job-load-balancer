<div align="center">

# Async Job Load Balancer Framework

**Event-driven queueing, load balancing, and lifecycle tracking for Batch and Queueable Apex.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Language: Apex](https://img.shields.io/badge/Language-Apex-00A1E0?logo=salesforce&logoColor=white)](https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-akohan-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/akohan)

[Developer Guide](Developer_Guide.md) · [API Reference](API_Reference.md) · [Report an Issue](https://github.com/akohan91/libak-salesforce-async-job-load-balancer/issues)

<a href="https://githubsfdeploy.herokuapp.com?owner=akohan91&repo=libak-salesforce-async-job-load-balancer&ref=main">
  <img alt="Deploy to Salesforce" src="https://raw.githubusercontent.com/afawcett/githubsfdeploy/master/deploy.png">
</a>

</div>

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Quick Example](#quick-example)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

---

## Overview

The **Async Job Load Balancer Framework** is an event-driven solution for managing and orchestrating asynchronous Apex jobs in Salesforce. It's built for developers who need load balancing, automatic error capture, and job lifecycle tracking for both Batch and Queueable Apex.

Use it when you need to:

- Execute hundreds or thousands of async jobs efficiently
- Stay within the Apex flex queue limit (100 holding batch jobs) automatically
- Track job execution with a full audit trail
- Capture job failures with built-in error logging
- Scale asynchronous processing without manual intervention

---

## Features

| | Feature | Description |
|---|---|---|
| ✨ | **Event-Driven Architecture** | Uses the `AsyncJob__e` Platform Event to decouple job creation from execution |
| 🚀 | **Automatic Load Balancing** | Starts batch jobs only while flex queue slots are available |
| 🔄 | **Job Lifecycle Management** | Tracks every request from `Waiting` to `Completed` or `Failed`, with timestamps |
| ⚡ | **Dual Job Support** | Handles both Batchable and Queueable Apex jobs |
| 🛡️ | **Built-in Error Handling** | Captures exception messages and stack traces on the job request record |
| 📊 | **Full Audit Trail** | Request, processing, and finish times plus the Apex job Id for every request |
| 🔧 | **Extensible Design** | Built on small interfaces (`IAsyncJobEventHandler`, `IAsyncJobExecutor`) |
| 💡 | **Declarative Job Creation** | Create job requests from the UI, the API, or Apex: just insert a record |

---

## Quick Example

**1. Extend a base job class:**

```apex
public class MyBatchJob extends BatchableJob {
    protected override Database.QueryLocator doStart(Database.BatchableContext bc) {
        return Database.getQueryLocator([SELECT Id FROM Account]);
    }
    protected override void doExecute(Database.BatchableContext bc, List<SObject> scope) {
        // Your processing logic here
    }
    protected override void doFinish(Database.BatchableContext bc) {
        // Optional cleanup logic
    }
}
```

**2. Create a job request:**

```apex
insert new AsyncJobRequest__c(
    JobName__c = 'MyBatchJob',
    RecordTypeId = AsyncJobRequestConstants.recordType.BatchableId,
    BatchSize__c = 200
);
```

**3. Watch it run.** The framework queues, executes, and tracks your job. Follow its progress on the `AsyncJobRequest__c` record.

---

## Architecture

The framework uses an event-driven design to decouple job creation from execution.

### Core Components

| Component | Description |
|---|---|
| `AsyncJobRequest__c` | Custom object that stores job requests with status, payload, and timestamps |
| `AsyncJob__e` | Platform Event that carries messages between components |
| **Job Processors** | `BatchableJobProcessor` and `QueueableJobProcessor` start the next waiting job |
| **Event Handlers** | Route and process job events (queue, status change, error) |
| **Base Job Classes** | Abstract classes (`BatchableJob`, `QueueableJob`) that publish lifecycle events for you |

### How It Works

```mermaid
flowchart LR
    A[Insert AsyncJobRequest__c<br/>status: Waiting] -->|AsyncJobRequestTrigger| B([QUEUE_JOB event])
    B --> C[AsyncJobEventService]
    C --> D[QueueJobEventHandler]
    D --> E[Batchable / Queueable<br/>JobProcessor]
    E -->|enqueue, status: Pending| F[Your BatchableJob /<br/>QueueableJob]
    F -->|CHANGE_STATUS / ADD_ERROR events| C
    C --> G[ChangeStatusJobEventHandler]
    G -->|Completed or Failed| B
```

1. **Job request created**: you insert an `AsyncJobRequest__c` record. Its status defaults to `Waiting`.
2. **Event published**: `AsyncJobRequestTrigger` publishes a `QUEUE_JOB` event for each new record.
3. **Event routed**: `AsyncJobEventService` routes each event to the handler for its action.
4. **Job started**: the processor picks the oldest `Waiting` request of that type, instantiates your class, enqueues it, and sets the status to `Pending`.
5. **Status updates**: your job publishes events as it runs (`Processing` → `Completed` or `Failed`).
6. **Next job queued**: when a job reaches `Completed` or `Failed`, another `QUEUE_JOB` event is published so the next waiting request can start.

---

## Getting Started

### Prerequisites

- A Salesforce org (Developer Edition, scratch org, or sandbox) on API version 62.0 or higher
- [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli) (`sf`) for CLI deployment

### Installation

#### Option 1: Deploy to Salesforce button

Click the **Deploy to Salesforce** button at the top of this README.

#### Option 2: Salesforce CLI

```bash
# Clone the repository
git clone https://github.com/akohan91/libak-salesforce-async-job-load-balancer.git
cd libak-salesforce-async-job-load-balancer

# Deploy the framework to your org
sf project deploy start --source-dir force-app --target-org YourOrgAlias

# Assign the permission set
sf org assign permset --name AsyncLoadBalancer --target-org YourOrgAlias
```

#### Option 3: Other deployment tools

1. Download the source code.
2. Deploy the `force-app` directory to your target org with your preferred tool.

### Project Structure

```text
├── force-app/main/default/      # The framework
│   ├── classes/                 # Base jobs, processors, services, handlers, selector
│   │   └── test/                # Unit tests and mocks
│   ├── objects/                 # AsyncJobRequest__c and AsyncJob__e
│   ├── triggers/                # AsyncJobRequestTrigger, AsyncJobEventTrigger
│   ├── PlatformEventSubscriberConfigs/
│   └── permissionSets/          # AsyncLoadBalancer
├── demo-app/main/default/       # Sample jobs, a load-generating scheduler, an event-logging LWC
├── API_Reference.md
└── Developer_Guide.md
```

---

## Documentation

| Document | Description |
|---|---|
| 📚 [Developer Guide](Developer_Guide.md) | Step-by-step tutorials and implementation examples |
| 📖 [API Reference](API_Reference.md) | Technical reference for all classes, methods, and objects |

---

## Contributing

Contributions are welcome! Whether you're fixing bugs, improving documentation, or adding features, your help makes this framework better for everyone.

1. **Fork** the repository on GitHub, then clone your fork:

   ```bash
   git clone https://github.com/<your-username>/libak-salesforce-async-job-load-balancer.git
   ```

2. **Create a branch** using the naming convention below:

   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make your changes.** Write tests and update the documentation if needed.

4. **Commit your changes:**

   ```bash
   git commit -m "Add: Brief description of your changes"
   ```

5. **Push and open a pull request** against `main` with a clear description of your changes:

   ```bash
   git push origin feature/your-feature-name
   ```

   Every pull request runs the **Deployment Verification** and **PMD Verification** workflows.

### Branch Naming

| Prefix | Purpose |
|---|---|
| `feature/` | New features |
| `bugfix/` | Bug fixes |
| `docs/` | Documentation updates |

### Code Standards

- Follow SOLID principles and design patterns
- Bulkify all code for collections
- Use selector classes for SOQL queries
- Add tests with meaningful assertions
- Document public APIs with clear ApexDoc comments

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## Contact

**Andrei Kakhanouski**

For questions, suggestions, or collaboration opportunities, feel free to reach out:

- 🐛 [GitHub Issues](https://github.com/akohan91/libak-salesforce-async-job-load-balancer/issues) for bugs and feature requests
- 💼 [LinkedIn](https://www.linkedin.com/in/akohan)
