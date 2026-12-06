# Serverless Characteristics

Serverless computing is built around a set of architectural and operational characteristics that distinguish it from traditional server-based infrastructure.

These characteristics influence how applications are developed, deployed, scaled, secured, monitored, and billed.

Understanding them is essential when deciding whether serverless is appropriate for a particular workload.

The most important characteristics include:

* Infrastructure abstraction.
* Automatic scaling.
* Event-driven execution.
* Stateless processing.
* Managed runtime environments.
* Usage-based billing.
* Elastic resource allocation.
* Distributed architecture.
* Built-in service integration.
* Platform-managed availability.

# 🗁 Infrastructure Abstraction

Infrastructure abstraction means developers interact with managed cloud services without directly managing the underlying server infrastructure.

The cloud provider handles responsibilities such as:

* Physical server management.
* Hardware maintenance.
* Infrastructure provisioning.
* Operating system maintenance for the managed execution environment.
* Runtime infrastructure management.
* Resource allocation.
* Infrastructure-level availability mechanisms.

Developers focus on application code, configuration, permissions, and service integration.

**Example**

In traditional VM-based deployment, a developer may need to:

1. Create a virtual machine.
2. Install an operating system.
3. Configure the runtime.
4. Install application dependencies.
5. Deploy application code.
6. Configure process management.
7. Configure monitoring and scaling.

With a managed serverless function, the developer generally packages the function and configures its runtime, trigger, permissions, and resources.

```mermaid
flowchart TD
    subgraph Traditional["Traditional Infrastructure"]
        A["Developer"] --> B["Virtual Machine"]
        B --> C["Operating System"]
        C --> D["Runtime"]
        D --> E["Application"]
        E --> F["Infrastructure Maintenance"]
    end

    subgraph Serverless["Serverless Infrastructure"]
        G["Developer"] --> H["Function Code"]
        H --> I["Serverless Platform"]
        I --> J["Provider-Managed Infrastructure"]
    end
```

Infrastructure abstraction reduces operational work but also reduces direct control over the execution environment.

# 🗁 Automatic Scaling

Automatic scaling allows a serverless platform to adjust execution capacity according to workload demand.

When incoming requests increase, the platform can create additional execution environments or allocate additional resources.

When demand decreases, unnecessary execution capacity can be reduced.

**Scaling behavior**

```mermaid
flowchart TD
    A["Incoming Requests"] --> B{"Traffic Level"}
    B -->|"Low"| C["Small Execution Capacity"]
    B -->|"Increasing"| D["Scale Out"]
    B -->|"High"| E["More Concurrent Executions"]
    E --> F["Process Requests"]
    C --> F
    D --> F
    F --> G{"Traffic Decreases?"}
    G -->|"Yes"| H["Scale In"]
    G -->|"No"| E
```

**Important scaling concepts**

* **Scale out:** Increase the number of execution instances or environments.
* **Scale in:** Reduce execution capacity when demand decreases.
* **Concurrency:** Number of executions running simultaneously.
* **Scaling limit:** Maximum capacity permitted by service quotas or configuration.
* **Throttling:** Rejection or delay of requests when capacity or concurrency limits are reached.

Automatic scaling does not mean unlimited scaling.

Applications may encounter:

* Account-level concurrency limits.
* Regional service quotas.
* Function-specific concurrency settings.
* Database connection limits.
* API rate limits.
* Downstream service capacity restrictions.

**Example**

Suppose an application receives:

| Traffic Condition | Incoming Requests | Required Behavior |
|---|---:|---|
| Low | 10 per minute | Small execution capacity |
| Normal | 500 per minute | Increase execution capacity |
| High | 5,000 per minute | Scale within platform limits |
| Peak | 20,000 per minute | Apply capacity controls and downstream protection |
| Idle | 0 per minute | Reduce unnecessary execution capacity |

The actual number of execution environments depends on request duration, concurrency, platform configuration, and service limits.

# 🗁 Event-Driven Execution

Event-driven execution means application code is triggered by events rather than requiring a continuously running application process to poll for every task.

An event represents something that has happened in a system.

Common event sources include:

* HTTP requests.
* File uploads.
* Database changes.
* Message queues.
* Scheduled events.
* Object storage notifications.
* IoT device messages.
* Streaming data.
* Application events.

**Event-driven execution flow**

```mermaid
flowchart TD
    A["Event Source"] --> B["Event Delivery Service"]
    B --> C["Serverless Function"]
    C --> D["Process Event"]
    D --> E["Perform Action"]
    E --> F["Store Result or Publish Event"]
```

**Example: File upload processing**

1. A user uploads a document.
2. Object storage records the new object.
3. An event notification is generated.
4. A serverless function receives the event.
5. The function validates the document.
6. The function stores processing results.

This approach allows individual components to respond independently to business events.

# 🗁 Stateless Execution

Stateless execution means a function should not depend on local in-memory data or temporary execution state being preserved between separate invocations.

A serverless platform may reuse an execution environment, but it can also terminate or replace that environment.

Therefore, an application must not rely on a previous invocation having initialized its local state.

**Stateless architecture**

```mermaid
flowchart TD
    A["Invocation 1"] --> B["Function Instance"]
    C["Invocation 2"] --> D["Function Instance"]
    E["Invocation 3"] --> F["Function Instance"]

    B --> G["External Database"]
    D --> G
    F --> G
```

Each invocation obtains required persistent information from an external service.

Common state-management services include:

* Relational databases.
* NoSQL databases.
* Object storage.
* Managed caches.
* Durable workflow services.
* Message queues.

**Stateless function example**

```python
def handler(event, context):
    user_id = event.get("user_id")

    if not user_id:
        return {
            "statusCode": 400,
            "body": "user_id is required"
        }

    return {
        "statusCode": 200,
        "body": {
            "user_id": user_id,
            "message": "Request processed"
        }
    }
```

The function processes each request using its input instead of depending on a previous request.

**Important distinction**

Stateless does not mean that an application cannot maintain state.

It means persistent state should be stored in an appropriate external system rather than relying on the lifetime of a particular function instance.

# 🗁 Managed Runtime Environment

A runtime environment provides the execution environment required to run application code.

Serverless platforms commonly support managed runtimes for languages such as:

* Python.
* JavaScript.
* TypeScript through supported runtimes or build processes.
* Java.
* .NET.
* Go.
* Ruby.

Runtime support varies by provider and service.

Developers generally configure:

* Runtime version.
* Handler or entry point.
* Dependencies.
* Environment variables.
* Memory allocation.
* Timeout.
* Execution permissions.

Some platforms also support custom runtimes or container images.

**Runtime execution flow**

```mermaid
flowchart TD
    A["Function Deployment"] --> B["Runtime Selection"]
    B --> C["Execution Environment"]
    C --> D["Load Dependencies"]
    D --> E["Initialize Application"]
    E --> F["Execute Handler"]
    F --> G["Return Result"]
```

Runtime management reduces infrastructure responsibilities, but developers must still maintain application dependencies and address unsupported or outdated runtime versions.

# 🗁 Usage-Based Billing

Usage-based billing means costs are calculated according to the resources or service consumption associated with a workload.

Depending on the platform, billing may include:

* Number of function invocations.
* Execution duration.
* Memory or compute allocation.
* Provisioned concurrency.
* Requests handled.
* Storage consumption.
* Database operations.
* Network data transfer.
* Logging and monitoring usage.

**Example**

Consider a hypothetical function with these measurements:

* Invocations: 100,000.
* Average execution duration: 200 milliseconds.
* Allocated memory: 256 MB.

Total execution time:

\[
100000 \times 0.2 = 20000 \text{ seconds}
\]

Convert seconds to hours:

\[
\frac{20000}{3600} \approx 5.56 \text{ hours}
\]

This represents the aggregate execution duration, not necessarily the wall-clock time of the application.

Actual billing depends on the provider's measurement rules, pricing dimensions, free allowances, and additional services.

**Billing considerations**

| Resource | Possible Billing Dimension |
|---|---|
| Functions | Invocations and execution resources |
| API Gateway | Requests and data processing |
| Object Storage | Storage, requests, and transfer |
| Database | Operations, capacity, and storage |
| Logging | Ingestion, retention, and queries |
| Network | Data transfer and related services |

Usage-based pricing can be economical for irregular workloads, but poorly controlled traffic and excessive downstream operations can produce unexpected costs.

# 🗁 Elastic Resource Allocation

Elastic resource allocation means resources can adapt to changing application demand.

Unlike fixed-capacity infrastructure, serverless platforms can allocate execution capacity dynamically according to workload requirements.

Elasticity is related to automatic scaling but is broader than simply increasing the number of instances.

It can involve:

* Allocating additional execution environments.
* Adjusting compute capacity.
* Releasing unused capacity.
* Supporting changing concurrency.
* Managing service-level resource allocation.

**Example**

A ticket-booking application may receive normal traffic during most of the day but experience a large traffic increase when ticket sales open.

An elastic serverless architecture can increase execution capacity as demand rises, subject to platform and downstream limits.

# 🗁 Short-Lived and Bounded Execution

Many serverless function platforms are designed for individual invocations that complete within a configured execution timeout.

This model works well for:

* API request processing.
* File transformations.
* Notifications.
* Data validation.
* Queue message processing.
* Scheduled tasks.

However, some workloads require continuous execution or long-running processes.

Examples include:

* Persistent WebSocket connections.
* Long-running data processing.
* Continuous background workers.
* Stateful application servers.

These workloads may be better suited to managed container platforms, workflow orchestration, or other compute services.

Serverless platforms do not all share the same execution limits. Always evaluate the limits of the selected service.

# 🗁 Asynchronous Processing

Asynchronous processing allows an application to submit work without waiting for the complete operation to finish.

This improves responsiveness and separates the request-handling path from background processing.

**Example**

An e-commerce application receives an order.

Instead of completing every operation in one HTTP request, the application can:

1. Accept the order.
2. Store the order record.
3. Publish an order-created event.
4. Return a response to the client.
5. Process inventory updates asynchronously.
6. Trigger payment and notification workflows.

```mermaid
flowchart TD
    A["Customer Places Order"] --> B["Order API"]
    B --> C["Save Order"]
    C --> D["Publish Order Event"]
    D --> E["Return API Response"]
    D --> F["Inventory Function"]
    D --> G["Notification Function"]
    D --> H["Payment Workflow"]
```

Asynchronous execution introduces additional considerations:

* Duplicate message delivery.
* Retry policies.
* Message ordering.
* Dead-letter queues.
* Eventual consistency.
* Failure recovery.

Applications should use idempotent processing where duplicate execution is possible.

# 🗁 Distributed Architecture

Serverless applications commonly consist of multiple independently deployed functions and managed services.

Each component performs a focused responsibility.

For example:

* Authentication function.
* User management function.
* Order processing function.
* Payment integration function.
* Notification function.
* Reporting function.

```mermaid
flowchart TD
    A["Client Application"] --> B["API Gateway"]

    B --> C["Authentication Function"]
    B --> D["User Function"]
    B --> E["Order Function"]

    E --> F["Event Bus"]
    F --> G["Payment Function"]
    F --> H["Inventory Function"]
    F --> I["Notification Function"]

    C --> J["Managed Database"]
    D --> J
    E --> J
```

This architecture supports independent development and scaling.

However, distributed applications introduce challenges such as:

* Network latency.
* Partial failures.
* Service dependencies.
* Distributed tracing.
* Data consistency.
* Retry behavior.
* Operational complexity.

# 🗁 Managed Service Integration

Serverless platforms integrate with managed cloud services through event sources, APIs, triggers, connectors, and service identities.

Examples include:

| Integration | Purpose |
|---|---|
| Object Storage | Trigger file-processing functions |
| Message Queue | Process background tasks |
| Event Bus | Route application events |
| Database | Read and write persistent data |
| API Gateway | Expose HTTP endpoints |
| Identity Service | Authenticate and authorize access |
| Monitoring Service | Collect logs and metrics |
| Workflow Service | Coordinate multi-step processes |

Managed integrations reduce the need to build and operate custom infrastructure for every application capability.

However, integration permissions, event delivery behavior, service quotas, and network connectivity still require careful configuration.

# 🗁 Concurrency Management

Concurrency describes the number of function invocations executing simultaneously.

For example, if 100 function invocations are running at the same time, the workload has 100 concurrent executions.

Concurrency affects:

* Application throughput.
* Resource consumption.
* Database connection usage.
* External API request volume.
* Cost.
* Service stability.

**Concurrency flow**

```mermaid
flowchart TD
    A["Incoming Events"] --> B["Concurrency Controller"]
    B --> C["Execution 1"]
    B --> D["Execution 2"]
    B --> E["Execution 3"]
    B --> F["Execution N"]
    C --> G["Downstream Service"]
    D --> G
    E --> G
    F --> G
```

Excessive concurrency can overwhelm a database or external API even when the function platform itself can scale successfully.

Common controls include:

* Reserved concurrency.
* Maximum instance limits.
* Queue-based buffering.
* Rate limiting.
* Connection pooling.
* Backpressure.
* Retry policies.

# 🗁 Fault Isolation

Serverless architectures can isolate individual application components.

For example, a notification function may fail without necessarily preventing the order database from storing an order.

However, fault isolation depends on the architecture and dependency design.

A shared database, synchronous dependency, or overloaded event service can still cause failures across multiple components.

Recommended techniques include:

* Independent service boundaries.
* Timeouts.
* Retry limits.
* Circuit breakers.
* Dead-letter queues.
* Idempotent operations.
* Failure monitoring.

# 🗁 Platform-Managed Availability

Cloud providers operate the underlying infrastructure and offer availability mechanisms for their managed services.

Depending on the service, these mechanisms may include:

* Infrastructure redundancy.
* Automatic replacement of failed execution environments.
* Multi-zone service architecture.
* Managed failover.
* Replication options.
* Health monitoring.

Provider-managed infrastructure does not automatically make an application highly available.

Application availability still depends on:

* Service dependencies.
* Regional architecture.
* Data replication.
* Deployment configuration.
* Recovery procedures.
* Application-level error handling.

# 🗁 Configuration and Environment Variables

Serverless functions commonly use environment variables to provide deployment-specific configuration.

Examples include:

```text
APP_ENV=production
LOG_LEVEL=INFO
DATABASE_NAME=application
API_VERSION=v1
```

Environment variables are useful for configuration that differs between environments.

They should not be treated as a secure secret-management system by default.

Sensitive values should be stored in an appropriate managed secrets service or protected configuration mechanism.

# 🗁 Observability

Observability is the ability to understand application behavior using telemetry data.

Serverless applications need observability because execution environments are temporary and workloads are distributed across multiple services.

The main observability pillars are:

**Logs**

Logs record application events and execution details.

Examples:

* Function invocation started.
* Request validation failed.
* Database query completed.
* Payment processing failed.

**Metrics**

Metrics provide numerical measurements.

Examples:

* Invocation count.
* Error count.
* Execution duration.
* Concurrent executions.
* Throttled requests.
* Queue depth.

**Traces**

Distributed traces show how a request moves across multiple functions and services.

```mermaid
flowchart TD
    A["API Request"] --> B["API Gateway"]
    B --> C["Authentication Function"]
    C --> D["Order Function"]
    D --> E["Database"]
    D --> F["Payment Service"]
    F --> G["Notification Function"]
```

Correlation identifiers and distributed tracing help connect events and logs belonging to the same request.

# 🗁 Security Characteristics

Serverless platforms provide managed security capabilities, but application security remains a shared responsibility.

Important security characteristics include:

* IAM-based execution permissions.
* Service identities.
* Encryption in transit.
* Encryption at rest.
* Secrets management.
* Network access controls.
* Input validation.
* Dependency management.
* Audit logging.
* Least-privilege access.

Every function should have only the permissions required for its specific responsibility.

For example, a thumbnail-generation function should not automatically receive unrestricted access to every database and storage bucket in an account.

# 🗁 Serverless Characteristics Comparison

| Characteristic | Meaning | Architectural Impact |
|---|---|---|
| Infrastructure abstraction | Provider manages underlying infrastructure | Reduced server administration |
| Automatic scaling | Capacity adjusts to demand | Handles variable workloads |
| Event-driven execution | Events trigger application logic | Supports asynchronous architecture |
| Stateless execution | Persistent state is externalized | Supports flexible execution environments |
| Managed runtime | Provider manages runtime infrastructure | Less runtime administration |
| Usage-based billing | Charges follow consumption dimensions | Cost depends on workload behavior |
| Elasticity | Capacity adapts to demand | Better resource utilization |
| Concurrency | Multiple executions run simultaneously | Requires downstream capacity management |
| Distributed architecture | Application uses independent services | Requires distributed observability |
| Managed integration | Cloud services connect through platform features | Faster application development |

# 🗁 Best Practices

* Design functions around focused responsibilities.
* Keep execution handlers lightweight.
* Store persistent state externally.
* Use asynchronous processing for independent background tasks.
* Implement idempotency for retryable operations.
* Configure realistic timeouts.
* Set concurrency limits where necessary.
* Protect databases from connection spikes.
* Use managed secrets services for sensitive values.
* Apply least-privilege IAM policies.
* Monitor latency, errors, throttling, and cost.
* Use structured logs and distributed tracing.
* Configure dead-letter handling for failed asynchronous processing.
* Test failure scenarios and duplicate event delivery.
* Review platform quotas and execution limits before production deployment.

# 🗁 Hands-On Lab: Explore Stateless Execution

This lab demonstrates why persistent state should not depend on a function's local execution memory.

**Create a function**

```python
def handler(event, context):
    counter = 0

    counter += 1

    return {
        "counter": counter
    }
```

Each invocation initializes its own local counter.

**Invoke the function repeatedly**

```python
first = handler({}, None)
second = handler({}, None)
third = handler({}, None)

print(first)
print(second)
print(third)
```

Expected output:

```python
{'counter': 1}
{'counter': 1}
{'counter': 1}
```

The function does not preserve its local counter between these independent invocations.

**Create a persistent-state example**

A real application can store its counter in a database.

The following example uses an in-memory dictionary only to demonstrate the interface; it is not durable storage and should not be used as persistent state in a serverless deployment.

```python
def handler(event, context, database):
    current = database.get("counter", 0)

    current += 1

    database["counter"] = current

    return {
        "counter": current
    }


database = {}

print(handler({}, None, database))
print(handler({}, None, database))
print(handler({}, None, database))
```

Expected output:

```python
{'counter': 1}
{'counter': 2}
{'counter': 3}
```

In production, replace the dictionary with a durable database or another suitable persistent storage service.

**Lab exercises**

* Add input validation.
* Return an error for invalid input.
* Add structured logging.
* Simulate repeated event delivery.
* Make the operation idempotent.
* Add a timeout strategy.
* Identify which metrics should be monitored.

# 🗁 Knowledge Check

1. What does infrastructure abstraction mean?
2. How does automatic scaling work?
3. What is the difference between scaling out and scaling in?
4. Why are serverless functions commonly designed to be stateless?
5. What is event-driven execution?
6. What is the difference between concurrency and throughput?
7. How can excessive concurrency affect a database?
8. What is usage-based billing?
9. Why is observability important in distributed serverless applications?
10. Does provider-managed availability guarantee application availability?
11. Why should asynchronous processing support idempotency?
12. What is the purpose of a dead-letter queue?

# 🗁 Summary

Serverless computing combines infrastructure abstraction, managed execution, automatic scaling, event-driven processing, and consumption-based resource allocation.

Its characteristics allow developers to build applications without directly managing most underlying server infrastructure.

However, serverless applications still require thoughtful architecture, external state management, concurrency controls, security, observability, and cost optimization.

Understanding these characteristics helps determine which workloads benefit from serverless computing and how to design reliable serverless systems.
