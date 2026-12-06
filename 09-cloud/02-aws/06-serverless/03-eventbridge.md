# Amazon EventBridge

Amazon EventBridge is a serverless event bus service that enables applications, AWS services, and SaaS platforms to communicate through events.

It provides event-driven integration by receiving events, matching them against rules, and routing matching events to configured targets. Producers and consumers remain loosely coupled because they do not need direct knowledge of one another.

EventBridge is useful for building event-driven architectures, automating operational workflows, integrating distributed services, and reacting to changes across AWS environments.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* What event-driven architecture is and how EventBridge supports it.
* The difference between event buses, rules, events, and targets.
* How to create custom events and event buses.
* How event patterns filter incoming events.
* How to connect AWS services using EventBridge.
* How scheduled and event-based rules work.
* How to configure retries, dead-letter queues, and permissions.
* How to troubleshoot and secure EventBridge integrations.

# 🗁 Event-Driven Architecture Fundamentals

### 🖆 What Is Event-Driven Architecture?

Event-driven architecture (EDA) is a software architecture in which components communicate by producing and consuming events.

An event represents something that has happened in a system.

Examples include:

* An order was created.
* A payment was completed.
* A user registered.
* An EC2 instance changed state.
* A file was uploaded to an S3 bucket.
* A deployment completed.

Instead of directly invoking another service, a producer publishes an event. Interested consumers receive the event and perform their own operations.

### 🖆 Traditional Request-Response Architecture

In a tightly coupled request-response design, one service directly calls another service.

```mermaid
flowchart LR
    A[Order Service] -->|HTTP Request| B[Inventory Service]
    B -->|HTTP Response| A
    A -->|HTTP Request| C[Notification Service]
    C -->|HTTP Response| A
```

This design is appropriate for synchronous operations, but it can introduce dependencies.

Potential problems include:

* The producer must know the consumer's endpoint.
* Consumer downtime can affect the producer.
* Adding consumers requires changing integration logic.
* Long-running operations can increase request latency.
* Failure handling becomes more complicated.

### 🖆 Event-Driven Architecture

An event-driven design introduces an event broker between producers and consumers.

```mermaid
flowchart TD
    A[Order Service] -->|OrderCreated Event| B[EventBridge]
    B --> C[Inventory Handler]
    B --> D[Notification Handler]
    B --> E[Analytics Handler]
    B --> F[Audit Handler]
```

The producer publishes an event without needing to know which consumers will process it.

Benefits include:

* Loose coupling between services.
* Independent scaling of consumers.
* Easier integration of new capabilities.
* Asynchronous processing.
* Centralized event routing.
* Improved support for distributed systems.

### 🖆 Event Producers and Consumers

An event producer creates and publishes an event.

Examples:

* An application publishing an `OrderCreated` event.
* Amazon S3 publishing an object-created event.
* Amazon EC2 publishing an instance-state-change event.
* A custom application publishing a user-registration event.

An event consumer receives an event and performs an operation.

Examples:

* An AWS Lambda function updating inventory.
* A Step Functions state machine processing an order.
* An SQS queue buffering work.
* A notification service sending an email.

# 🗁 Amazon EventBridge Overview

### 🖆 What Is Amazon EventBridge?

Amazon EventBridge is a managed serverless event routing service.

It receives events from event sources, evaluates event patterns, and forwards matching events to one or more targets.

The service supports integration with:

* AWS services.
* Custom applications.
* SaaS applications.
* Other event buses.
* Scheduled event sources.
* Event-driven workflows.

### 🖆 EventBridge Architecture

```mermaid
flowchart TD
    A[AWS Services] --> D[Event Bus]
    B[Custom Applications] --> D
    C[SaaS Applications] --> D
    D --> E[Event Rules]
    E --> F[Event Pattern Matching]
    F --> G[Lambda]
    F --> H[SQS]
    F --> I[Step Functions]
    F --> J[SNS]
    F --> K[Other Targets]
```

The main processing stages are:

1. An event source generates an event.
2. The event is delivered to an event bus.
3. EventBridge evaluates configured rules.
4. Matching rules identify the appropriate targets.
5. EventBridge attempts to deliver the event to those targets.
6. Targets process the event independently.

### 🖆 Core EventBridge Components

| Component | Responsibility |
|---|---|
| Event | Represents something that happened |
| Event source | Produces an event |
| Event bus | Receives and distributes events |
| Rule | Defines which events should be processed |
| Event pattern | Filters events based on their content |
| Target | Receives matching events |
| Archive | Stores events for later replay |
| Replay | Reprocesses archived events |
| Schema registry | Helps discover and manage event structures |
| Connection | Stores authorization configuration for supported API destinations |

# 🗁 EventBridge Event Buses

### 🖆 What Is an Event Bus?

An event bus is a logical endpoint that receives events and distributes them according to configured rules.

Different applications and environments can use separate event buses to organize event traffic.

For example:

* An application event bus for business events.
* An infrastructure event bus for AWS resource events.
* A development event bus for testing.
* A production event bus for live application events.

### 🖆 Default Event Bus

Every AWS account has a default event bus.

It receives events from supported AWS services and can also receive custom application events.

The default bus is commonly used for AWS service integration and account-level event processing.

Example event source:

```json
{
  "source": "aws.ec2",
  "detail-type": "EC2 Instance State-change Notification"
}
```

### 🖆 Custom Event Bus

A custom event bus is created for application-specific event processing.

For example, an e-commerce application might publish:

```json
{
  "source": "com.example.orders",
  "detail-type": "Order Created"
}
```

A custom bus provides a dedicated boundary for application events.

### 🖆 Partner Event Bus

Partner event buses are used to receive events from supported SaaS partners integrated with EventBridge.

Examples of integrations can include monitoring, security, customer relationship management, and development platforms.

The partner integration process typically requires configuring the partner source and associating it with an event bus.

### 🖆 Event Bus Comparison

| Event Bus | Primary Use |
|---|---|
| Default | AWS service events and custom events |
| Custom | Application-specific events |
| Partner | Events from supported SaaS partners |

### 🖆 Creating a Custom Event Bus

Create an event bus using the AWS CLI:

```bash
aws events create-event-bus \
  --name application-events
```

List event buses:

```bash
aws events list-event-buses
```

Describe an event bus:

```bash
aws events describe-event-bus \
  --name application-events
```

Delete an event bus:

```bash
aws events delete-event-bus \
  --name application-events
```

The event bus must not have rules associated with it when deleting it.

# 🗁 Event Structure

### 🖆 Event Envelope

EventBridge events use a structured JSON envelope.

A typical event contains:

* `version`: Event structure version.
* `id`: Unique event identifier.
* `detail-type`: Type of event.
* `source`: Application or service that produced the event.
* `account`: AWS account associated with the event.
* `time`: Event timestamp.
* `region`: AWS Region associated with the event.
* `resources`: Related resource identifiers.
* `detail`: Event-specific information.

Example:

```json
{
  "version": "0",
  "id": "12345678-1234-1234-1234-123456789012",
  "detail-type": "Order Created",
  "source": "com.example.orders",
  "account": "123456789012",
  "time": "2026-11-30T10:30:00Z",
  "region": "ap-southeast-1",
  "resources": [],
  "detail": {
    "orderId": "ORD-1001",
    "customerId": "CUS-2001",
    "amount": 250.00,
    "currency": "USD",
    "status": "created"
  }
}
```

### 🖆 Event Source

The `source` field identifies the system that generated the event.

Examples:

```text
aws.ec2
aws.s3
aws.rds
com.example.orders
com.example.identity
```

Custom applications should use a consistent source naming convention, typically based on a reverse-domain identifier.

### 🖆 Detail Type

The `detail-type` field identifies the specific event category.

Examples:

```text
Order Created
Order Cancelled
Payment Completed
User Registered
Inventory Updated
```

Use stable event names so that consumers can reliably identify the events they process.

### 🖆 Detail Payload

The `detail` object contains application-specific event data.

For an order event:

```json
{
  "orderId": "ORD-1001",
  "customerId": "CUS-2001",
  "amount": 250.00,
  "status": "created"
}
```

Design event payloads carefully. Include the information consumers need without unnecessarily exposing sensitive data.

# 🗁 Publishing Custom Events

### 🖆 PutEvents API

The `PutEvents` API publishes custom events to an event bus.

Example:

```bash
aws events put-events \
  --entries '[
    {
      "EventBusName": "application-events",
      "Source": "com.example.orders",
      "DetailType": "Order Created",
      "Detail": "{\"orderId\":\"ORD-1001\",\"customerId\":\"CUS-2001\",\"amount\":250,\"status\":\"created\"}"
    }
  ]'
```

A successful request can return an event identifier.

Example response:

```json
{
  "FailedEntryCount": 0,
  "Entries": [
    {
      "EventId": "01234567-89ab-cdef-0123-456789abcdef"
    }
  ]
}
```

`FailedEntryCount` indicates how many submitted entries failed. Always inspect the response rather than assuming every entry was accepted.

### 🖆 Publishing Multiple Events

The API supports publishing multiple event entries in a single request, subject to service limits.

Example:

```bash
aws events put-events \
  --entries '[
    {
      "EventBusName": "application-events",
      "Source": "com.example.orders",
      "DetailType": "Order Created",
      "Detail": "{\"orderId\":\"ORD-1001\",\"amount\":250}"
    },
    {
      "EventBusName": "application-events",
      "Source": "com.example.orders",
      "DetailType": "Order Created",
      "Detail": "{\"orderId\":\"ORD-1002\",\"amount\":450}"
    }
  ]'
```

For production publishing, inspect each entry result and handle partial failures.

### 🖆 Publishing Events from Python

Install the AWS SDK for Python:

```bash
pip install boto3
```

Example:

```python
import json
import boto3

events = boto3.client("events", region_name="ap-southeast-1")

response = events.put_events(
    Entries=[
        {
            "EventBusName": "application-events",
            "Source": "com.example.orders",
            "DetailType": "Order Created",
            "Detail": json.dumps({
                "orderId": "ORD-1001",
                "customerId": "CUS-2001",
                "amount": 250,
                "status": "created"
            })
        }
    ]
)

if response["FailedEntryCount"] > 0:
    raise RuntimeError(
        f"Event publishing failed: {response['Entries']}"
    )

print("Event published successfully")
```

The application should use an IAM role or another supported credential mechanism rather than embedding long-term AWS credentials.

### 🖆 Event Publishing Flow

```mermaid
sequenceDiagram
    participant App as Order Service
    participant EB as EventBridge
    participant Rule as Event Rule
    participant Lambda as Lambda Consumer

    App->>EB: PutEvents(OrderCreated)
    EB-->>App: EventId
    EB->>Rule: Evaluate event
    Rule->>Lambda: Deliver matching event
    Lambda->>Lambda: Process order
```

# 🗁 Event Rules and Event Patterns

### 🖆 What Is an Event Rule?

An EventBridge rule determines which events should be routed to configured targets.

A rule can use an event pattern to match event properties.

For example, a rule can match:

* Events from a specific source.
* A particular event type.
* A specific AWS resource.
* Events containing particular detail values.
* Events satisfying multiple conditions.

### 🖆 Event Pattern

An event pattern is a JSON structure describing the events that should match a rule.

Example:

```json
{
  "source": ["com.example.orders"],
  "detail-type": ["Order Created"]
}
```

This pattern matches events whose source is `com.example.orders` and whose detail type is `Order Created`.

### 🖆 Matching a Detail Field

Suppose an order event contains:

```json
{
  "source": "com.example.orders",
  "detail-type": "Order Created",
  "detail": {
    "amount": 500,
    "status": "created"
  }
}
```

A rule can match orders with an amount of 500:

```json
{
  "source": ["com.example.orders"],
  "detail-type": ["Order Created"],
  "detail": {
    "amount": [500]
  }
}
```

### 🖆 Matching Multiple Values

An event pattern can match any value in an array.

```json
{
  "source": ["com.example.orders"],
  "detail-type": [
    "Order Created",
    "Order Updated"
  ]
}
```

The pattern matches either event type.

### 🖆 Numeric Matching

EventBridge supports numeric comparison operators.

Example:

```json
{
  "source": ["com.example.orders"],
  "detail": {
    "amount": [
      {
        "numeric": [">", 100]
      }
    ]
  }
}
```

This pattern matches events where the numeric `amount` value is greater than 100.

### 🖆 Prefix Matching

Prefix matching can be used to match strings that begin with a specified value.

```json
{
  "source": [
    {
      "prefix": "com.example."
    }
  ]
}
```

### 🖆 Exists Matching

The `exists` operator can match events based on whether a field exists.

```json
{
  "detail": {
    "customerId": [
      {
        "exists": true
      }
    ]
  }
}
```

### 🖆 Negation Matching

The `anything-but` operator excludes specified values.

```json
{
  "detail": {
    "status": [
      {
        "anything-but": "cancelled"
      }
    ]
  }
}
```

### 🖆 Event Pattern Matching Logic

Conditions on separate fields are combined as logical AND conditions. Multiple values for a field generally provide alternatives.

```mermaid
flowchart TD
    A[Incoming Event] --> B{Source Matches?}
    B -->|No| X[Rule Does Not Match]
    B -->|Yes| C{Detail Type Matches?}
    C -->|No| X
    C -->|Yes| D{Amount Condition Matches?}
    D -->|No| X
    D -->|Yes| E[Deliver to Target]
```

### 🖆 Creating an Event Rule

Create an event pattern file named `order-created-pattern.json`:

```json
{
  "source": ["com.example.orders"],
  "detail-type": ["Order Created"]
}
```

Create the rule:

```bash
aws events put-rule \
  --name order-created-rule \
  --event-bus-name application-events \
  --event-pattern file://order-created-pattern.json \
  --state ENABLED \
  --description "Processes newly created orders"
```

List rules:

```bash
aws events list-rules \
  --event-bus-name application-events
```

Describe a rule:

```bash
aws events describe-rule \
  --name order-created-rule \
  --event-bus-name application-events
```

Disable a rule:

```bash
aws events disable-rule \
  --name order-created-rule \
  --event-bus-name application-events
```

Enable it again:

```bash
aws events enable-rule \
  --name order-created-rule \
  --event-bus-name application-events
```

# 🗁 EventBridge Targets

### 🖆 What Is a Target?

A target is the destination that receives events matching an EventBridge rule.

A rule can have multiple targets, allowing one event to trigger multiple independent actions.

Common targets include:

* AWS Lambda.
* Amazon SQS.
* Amazon SNS.
* AWS Step Functions.
* Amazon Kinesis Data Streams.
* API destinations.
* Other EventBridge event buses.

### 🖆 Multiple Targets

Consider an order-created event.

The same event can trigger:

* An inventory update.
* A customer notification.
* An analytics pipeline.
* An audit record.

```mermaid
flowchart TD
    A[Order Created Event] --> B[EventBridge Rule]
    B --> C[Inventory Lambda]
    B --> D[Notification SQS]
    B --> E[Analytics Stream]
    B --> F[Audit Lambda]
```

Each target can process the event independently.

### 🖆 Adding a Lambda Target

First, create a Lambda function and obtain its ARN.

Set the Lambda function's resource-based policy to allow EventBridge to invoke it:

```bash
aws lambda add-permission \
  --function-name order-processor \
  --statement-id allow-eventbridge-order-rule \
  --action lambda:InvokeFunction \
  --principal events.amazonaws.com \
  --source-arn arn:aws:events:ap-southeast-1:123456789012:rule/application-events/order-created-rule
```

Then attach the Lambda function to the rule:

```bash
aws events put-targets \
  --rule order-created-rule \
  --event-bus-name application-events \
  --targets '[
    {
      "Id": "OrderProcessor",
      "Arn": "arn:aws:lambda:ap-southeast-1:123456789012:function:order-processor"
    }
  ]'
```

Replace the account, Region, and function identifiers with actual values.

### 🖆 Listing Rule Targets

```bash
aws events list-targets-by-rule \
  --rule order-created-rule \
  --event-bus-name application-events
```

### 🖆 Removing a Target

```bash
aws events remove-targets \
  --rule order-created-rule \
  --event-bus-name application-events \
  --ids OrderProcessor
```

### 🖆 Target Input Transformation

EventBridge can transform the event payload before sending it to a target.

Three common input configuration options are:

| Option | Purpose |
|---|---|
| `Input` | Sends a constant JSON value |
| `InputPath` | Extracts a portion of the original event |
| `InputTransformer` | Builds a new payload using selected event fields |

Example target configuration using `InputTransformer`:

```json
{
  "Id": "OrderProcessor",
  "Arn": "arn:aws:lambda:ap-southeast-1:123456789012:function:order-processor",
  "InputTransformer": {
    "InputPathsMap": {
      "orderId": "$.detail.orderId",
      "amount": "$.detail.amount"
    },
    "InputTemplate": "{\"orderId\": <orderId>, \"amount\": <amount>}"
  }
}
```

Input transformation is useful when a target requires a smaller or differently structured payload.

# 🗁 Scheduled Events

### 🖆 What Are Scheduled Rules?

EventBridge supports scheduled rules that invoke targets at specified times.

Common use cases include:

* Running periodic maintenance jobs.
* Generating daily reports.
* Triggering scheduled data processing.
* Starting automated cleanup operations.
* Performing regular synchronization.

Scheduled rules use cron or rate expressions.

For newer scheduling workloads, Amazon EventBridge Scheduler is generally the preferred service because it provides dedicated scheduling capabilities, flexible time windows, time zones, and one-time schedules.

### 🖆 Rate Expressions

A rate expression defines a recurring interval.

Examples:

```text
rate(5 minutes)
rate(1 hour)
rate(1 day)
rate(7 days)
```

### 🖆 Cron Expressions

Cron expressions define a calendar-based schedule.

Example:

```text
cron(0 12 * * ? *)
```

This represents a schedule at 12:00 UTC every day.

The EventBridge cron format contains six fields:

```text
cron(minutes hours day-of-month month day-of-week year)
```

Important rules:

* Specify either day-of-month or day-of-week using `?` when the other field is constrained.
* Use UTC for scheduled rules.
* Confirm the intended schedule against the service's cron expression rules.

### 🖆 Creating a Scheduled Rule

```bash
aws events put-rule \
  --name daily-maintenance \
  --schedule-expression "rate(1 day)" \
  --state ENABLED \
  --description "Runs daily maintenance"
```

A target must be attached to the rule for it to trigger an action.

### 🖆 EventBridge Scheduler vs Scheduled Rules

| Capability | Scheduled Rules | EventBridge Scheduler |
|---|---|---|
| Recurring schedules | Yes | Yes |
| One-time schedules | Not designed for this | Yes |
| Time zones | UTC-based expressions | Time-zone support |
| Flexible time windows | Limited | Supported |
| Dedicated schedule management | No | Yes |
| Common use | Basic recurring event rules | Application and operational scheduling |

# 🗁 EventBridge Integration with AWS Services

### 🖆 AWS Service Events

Many AWS services publish events automatically.

Examples include:

* EC2 instance state changes.
* S3 object creation events through supported EventBridge integration.
* ECS task state changes.
* CodePipeline execution state changes.
* CloudFormation stack changes.
* AWS Health events.

Applications can subscribe to these events using event patterns.

### 🖆 EC2 Instance State Changes

An EC2 instance can generate events when its state changes.

Example pattern:

```json
{
  "source": ["aws.ec2"],
  "detail-type": [
    "EC2 Instance State-change Notification"
  ],
  "detail": {
    "state": ["stopped", "terminated"]
  }
}
```

This rule can be connected to a notification or remediation workflow.

### 🖆 S3 Object Events

Amazon S3 can publish object-level events to EventBridge when EventBridge notifications are enabled for the bucket.

Example pattern:

```json
{
  "source": ["aws.s3"],
  "detail-type": ["Object Created"],
  "detail": {
    "bucket": {
      "name": ["application-uploads"]
    }
  }
}
```

Possible processing flow:

```mermaid
flowchart TD
    A[User Uploads File] --> B[Amazon S3]
    B --> C[EventBridge]
    C --> D[Object Created Rule]
    D --> E[Lambda Processor]
    E --> F[Validate and Process File]
    F --> G[Store Processing Result]
```

### 🖆 AWS Service Integration Example

A deployment pipeline can publish state-change events that trigger additional automation.

```mermaid
flowchart TD
    A[CodePipeline] --> B[Deployment State Event]
    B --> C[EventBridge]
    C --> D{Deployment Result}
    D -->|Succeeded| E[Notify Team]
    D -->|Failed| F[Create Incident]
```

This allows operational workflows to respond to deployment outcomes without tightly coupling the pipeline to every downstream system.

# 🗁 EventBridge Archives and Replay

### 🖆 What Is an Event Archive?

An EventBridge archive stores incoming events for a configured event bus.

Archives are useful when an application needs to recover or reprocess previously received events.

Use cases include:

* Rebuilding a downstream data store.
* Reprocessing events after a bug fix.
* Recovering from consumer application failures.
* Testing new event-processing logic.
* Investigating historical event sequences.

An archive can use an event pattern to determine which events should be retained.

### 🖆 Creating an Archive

```bash
aws events create-archive \
  --archive-name order-events-archive \
  --event-source-arn arn:aws:events:ap-southeast-1:123456789012:event-bus/application-events \
  --retention-days 30
```

The retention period should reflect the application's recovery and compliance requirements.

### 🖆 Starting an Event Replay

An archive can be replayed to an event bus.

Example:

```bash
aws events start-replay \
  --replay-name replay-order-events \
  --event-source-arn arn:aws:events:ap-southeast-1:123456789012:archive/order-events-archive \
  --destination '{
    "Arn": "arn:aws:events:ap-southeast-1:123456789012:event-bus/application-events"
  }' \
  --event-start-time "2026-11-01T00:00:00Z" \
  --event-end-time "2026-11-02T00:00:00Z"
```

The replay operation reintroduces archived events to the destination event bus, where matching rules can process them again.

### 🖆 Replay Architecture

```mermaid
flowchart TD
    A[Original Events] --> B[EventBridge Event Bus]
    B --> C[Archive]
    C --> D[Replay Request]
    D --> E[Destination Event Bus]
    E --> F[Matching Rules]
    F --> G[Targets]
```

### 🖆 Designing Consumers for Replay

Replayed events may cause the same logical business operation to be processed again.

Consumers should therefore be idempotent.

For example, an order processor should not charge a customer twice when the same order event is delivered again.

A common strategy is to maintain a processed-event record keyed by a stable event or business identifier.

# 🗁 EventBridge Schema Registry

### 🖆 What Is a Schema Registry?

A schema registry helps developers discover and understand event structures.

It can store schemas for events from supported AWS services, custom applications, and supported integrations.

Schemas describe the structure and data types of event fields.

### 🖆 Why Schemas Matter

Without a consistent event contract, producers and consumers can develop incompatible assumptions.

A schema provides:

* A documented event structure.
* Field names and data types.
* A contract for event producers.
* A reference for consumer development.
* Support for generating code bindings in supported workflows.

### 🖆 Schema Evolution

When an event schema changes, consider compatibility.

For example, adding an optional field is usually less disruptive than renaming an existing required field.

A versioned event contract can help consumers migrate safely.

Example:

```json
{
  "schemaVersion": "2",
  "orderId": "ORD-1001",
  "customerId": "CUS-2001",
  "amount": 250,
  "currency": "USD",
  "status": "created"
}
```

Avoid changing the meaning of an existing field without a coordinated migration.

# 🗁 EventBridge API Destinations

### 🖆 What Is an API Destination?

An API destination allows EventBridge to send events to an HTTP endpoint.

This enables integration with external applications and services that expose APIs.

Examples include:

* Third-party ticketing systems.
* External monitoring platforms.
* SaaS business applications.
* Custom webhook endpoints.

### 🖆 API Destination Architecture

```mermaid
flowchart TD
    A[Application Event] --> B[EventBridge]
    B --> C[Matching Rule]
    C --> D[API Destination]
    D --> E[External HTTP Endpoint]
```

### 🖆 Connections

A connection stores authorization configuration used by supported API destinations.

Supported authorization options include:

* Basic authentication.
* API key authentication.
* OAuth client credentials.

Credentials should be managed through the supported connection and secret-management mechanisms rather than embedded in event payloads.

### 🖆 API Destination Considerations

When integrating an external API, consider:

* Authentication and authorization.
* Endpoint availability.
* HTTP response codes.
* Request throttling.
* Connection and invocation limits.
* Retry behavior.
* Dead-letter queue configuration.
* Payload transformation.

An API destination is not a replacement for a durable message queue when the integration requires custom consumer-side buffering and acknowledgement semantics.

# 🗁 EventBridge Reliability and Error Handling

### 🖆 Delivery Attempts

EventBridge attempts to deliver matching events to configured targets.

Target invocation can fail because of:

* Temporary service outages.
* Permission errors.
* Throttling.
* Network or endpoint failures.
* Invalid target configuration.
* Target-side processing problems.

The exact delivery and retry behavior depends on the target type and its configuration.

### 🖆 Retry Policy

EventBridge rules support target retry policies.

Important settings include:

* Maximum event age.
* Maximum retry attempts.

Example target configuration:

```json
{
  "Id": "OrderProcessor",
  "Arn": "arn:aws:lambda:ap-southeast-1:123456789012:function:order-processor",
  "RetryPolicy": {
    "MaximumEventAgeInSeconds": 3600,
    "MaximumRetryAttempts": 5
  }
}
```

Retry settings should be chosen according to the target's recovery characteristics and business requirements.

### 🖆 Dead-Letter Queues

A dead-letter queue (DLQ) stores events that could not be successfully delivered after retry processing.

Amazon SQS is commonly used as a DLQ for EventBridge rule targets.

```mermaid
flowchart TD
    A[EventBridge Rule] --> B[Target Invocation]
    B --> C{Delivery Successful?}
    C -->|Yes| D[Target Processes Event]
    C -->|No| E[Retry Policy]
    E --> F{Retry Exhausted?}
    F -->|No| B
    F -->|Yes| G[Dead-Letter Queue]
    G --> H[Investigate and Recover]
```

A DLQ helps prevent failed deliveries from becoming invisible operational problems.

### 🖆 Configuring a DLQ

The target configuration can include an SQS queue ARN:

```json
{
  "Id": "OrderProcessor",
  "Arn": "arn:aws:lambda:ap-southeast-1:123456789012:function:order-processor",
  "DeadLetterConfig": {
    "Arn": "arn:aws:sqs:ap-southeast-1:123456789012:order-events-dlq"
  }
}
```

The queue policy must permit the required EventBridge service delivery. Configure the appropriate resource-based permissions for the queue.

### 🖆 Event Processing and Idempotency

Event-driven systems must account for duplicate processing.

A consumer may receive the same logical event more than once because of retries, replay, or upstream publishing behavior.

An idempotent operation produces the same intended result when repeated with the same input.

Example:

```python
def process_order(event, repository):
    order_id = event["detail"]["orderId"]
    event_id = event["id"]

    if repository.was_processed(event_id):
        return {
            "status": "already_processed",
            "eventId": event_id
        }

    repository.mark_processing(event_id)

    try:
        repository.update_order_status(order_id, "processed")
        repository.mark_processed(event_id)
    except Exception:
        repository.clear_processing(event_id)
        raise

    return {
        "status": "processed",
        "orderId": order_id
    }
```

In production, use an atomic persistence strategy for claiming and recording event processing. The simplified example illustrates the concept but does not provide concurrency-safe locking by itself.

# 🗁 EventBridge Security

### 🖆 IAM Permissions

EventBridge uses AWS Identity and Access Management (IAM) to control access to its resources.

Permissions should be scoped to the required actions and resources.

Examples of relevant actions include:

```text
events:PutEvents
events:PutRule
events:PutTargets
events:RemoveTargets
events:DeleteRule
events:DescribeRule
events:ListRules
events:StartReplay
```

A producer publishing to a custom event bus needs permission to call `events:PutEvents` on that bus.

### 🖆 Example Producer Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "events:PutEvents",
      "Resource": "arn:aws:events:ap-southeast-1:123456789012:event-bus/application-events"
    }
  ]
}
```

### 🖆 Target Permissions

EventBridge must be authorized to invoke or deliver to a target.

Depending on the target type, authorization can use:

* Resource-based policies.
* IAM roles assumed by EventBridge.
* Service-specific access policies.

For example, a Lambda target commonly requires a Lambda resource-based permission allowing `events.amazonaws.com` to invoke the function.

### 🖆 Cross-Account Event Buses

EventBridge supports event routing across AWS accounts.

A source account can publish events to a destination account's event bus when the destination bus policy allows the required access.

Cross-account architecture:

```mermaid
flowchart TD
    A[Account A Application] --> B[Account A Event Bus]
    B --> C[Cross-Account Event Routing]
    C --> D[Account B Event Bus]
    D --> E[Account B Rules]
    E --> F[Account B Lambda]
```

Cross-account permissions should identify the intended account and event bus rather than granting broad access.

### 🖆 Security Best Practices

* Apply least-privilege IAM permissions.
* Restrict event bus access using resource policies.
* Avoid putting passwords, tokens, or sensitive personal information in event payloads.
* Use encryption capabilities provided by the service and associated services.
* Secure external API destinations with supported authorization mechanisms.
* Monitor failed deliveries and unexpected event traffic.
* Use separate event buses where security boundaries require them.
* Validate event payloads before performing sensitive operations.
* Review cross-account permissions regularly.

# 🗁 EventBridge Monitoring

### 🖆 Amazon CloudWatch Metrics

EventBridge integrates with Amazon CloudWatch for operational monitoring.

Useful metrics include:

* `MatchedEvents`: Events that matched rules.
* `TriggeredRules`: Rules that were triggered.
* `Invocations`: Target invocation attempts.
* `FailedInvocations`: Failed target invocations.
* `ThrottledRules`: Rule processing throttling.
* `DeadLetterInvocations`: Events sent to configured dead-letter queues.

Metric availability and dimensions depend on the EventBridge feature and target configuration.

### 🖆 CloudWatch Alarms

CloudWatch alarms can notify operators when important metrics exceed defined thresholds.

Example monitoring conditions:

* Failed invocations increase above zero.
* Target invocation failures remain elevated.
* DLQ message count becomes nonzero.
* Event traffic unexpectedly drops.
* Rule throttling occurs.

### 🖆 Monitoring Architecture

```mermaid
flowchart TD
    A[EventBridge] --> B[CloudWatch Metrics]
    A --> C[CloudWatch Logs Where Configured]
    B --> D[CloudWatch Alarms]
    C --> E[Operational Investigation]
    D --> F[SNS Notification]
    F --> G[Operations Team]
```

### 🖆 Operational Monitoring Practices

Monitor both the event-routing layer and the target application.

For example, successful EventBridge invocation does not necessarily mean that the consumer completed its business operation successfully.

Use target-level metrics and logs to verify processing outcomes.

# 🗁 EventBridge Troubleshooting

### 🖆 Events Are Not Reaching the Target

Possible causes:

* The event was published to the wrong event bus.
* The event pattern does not match.
* The rule is disabled.
* The target is incorrectly configured.
* EventBridge lacks target invocation permissions.

Troubleshooting steps:

1. Confirm the event bus name.
2. Inspect the event's `source` and `detail-type`.
3. Validate the event pattern.
4. Confirm that the rule is enabled.
5. Inspect configured targets.
6. Verify IAM and resource-based permissions.
7. Review CloudWatch metrics and target logs.

### 🖆 Event Pattern Does Not Match

Check the following:

* JSON property names are correct.
* String values match exactly.
* Nested fields use the correct structure.
* Numeric fields are represented as numbers rather than strings.
* The expected `source` and `detail-type` are present.

Example mismatch:

```json
{
  "detail": {
    "amount": ["500"]
  }
}
```

This pattern expects a string value.

If the actual event contains a numeric amount, use:

```json
{
  "detail": {
    "amount": [500]
  }
}
```

### 🖆 Lambda Invocation Is Denied

Possible causes:

* Missing Lambda resource-based permission.
* Incorrect source ARN.
* Incorrect AWS account or Region.
* A mismatched rule ARN.

Inspect the function policy:

```bash
aws lambda get-policy \
  --function-name order-processor
```

Add the required permission when appropriate:

```bash
aws lambda add-permission \
  --function-name order-processor \
  --statement-id allow-eventbridge-order-rule \
  --action lambda:InvokeFunction \
  --principal events.amazonaws.com \
  --source-arn arn:aws:events:ap-southeast-1:123456789012:rule/application-events/order-created-rule
```

### 🖆 Events Are Reaching the DLQ

Investigate:

* Target permissions.
* Target availability.
* Throttling and service limits.
* Invalid target configuration.
* Retry policy.
* Target-specific delivery requirements.

Do not simply delete failed messages. Identify the failure reason and establish a safe recovery procedure.

### 🖆 Duplicate Business Operations

Duplicate events can produce repeated side effects.

Solutions include:

* Idempotency keys.
* Processed-event tracking.
* Conditional database writes.
* Unique business constraints.
* Transactional processing.
* Controlled replay procedures.

# 🗁 Practical Project: Event-Driven Order Processing

### 🖆 Project Objective

Build an event-driven order processing workflow using:

* A custom EventBridge event bus.
* An event rule.
* An AWS Lambda function.
* A custom order-created event.
* An optional SQS dead-letter queue.

The workflow will process order events without directly coupling the order producer to the processing function.

### 🖆 Architecture

```mermaid
flowchart TD
    A[Order Application] -->|PutEvents| B[Application Event Bus]
    B --> C[Order Created Rule]
    C --> D[Order Processor Lambda]
    D --> E[Order Processing Logic]
    C --> F[SQS DLQ]
```

### 🖆 Step 1: Create an Event Bus

```bash
aws events create-event-bus \
  --name application-events
```

### 🖆 Step 2: Create an Event Pattern

Create `order-pattern.json`:

```json
{
  "source": ["com.example.orders"],
  "detail-type": ["Order Created"]
}
```

### 🖆 Step 3: Create the Rule

```bash
aws events put-rule \
  --name order-created-rule \
  --event-bus-name application-events \
  --event-pattern file://order-pattern.json \
  --state ENABLED
```

### 🖆 Step 4: Create the Lambda Function

Example Python handler:

```python
def lambda_handler(event, context):
    detail = event.get("detail", {})

    order_id = detail.get("orderId")
    customer_id = detail.get("customerId")
    amount = detail.get("amount")

    if not order_id:
        raise ValueError("Missing orderId")

    print({
        "message": "Processing order",
        "orderId": order_id,
        "customerId": customer_id,
        "amount": amount
    })

    return {
        "statusCode": 200,
        "body": {
            "message": "Order processed",
            "orderId": order_id
        }
    }
```

Package and deploy the function using the normal Lambda deployment workflow.

### 🖆 Step 5: Allow EventBridge to Invoke Lambda

```bash
aws lambda add-permission \
  --function-name order-processor \
  --statement-id allow-eventbridge-order-rule \
  --action lambda:InvokeFunction \
  --principal events.amazonaws.com \
  --source-arn arn:aws:events:ap-southeast-1:123456789012:rule/application-events/order-created-rule
```

### 🖆 Step 6: Add the Lambda Target

```bash
aws events put-targets \
  --rule order-created-rule \
  --event-bus-name application-events \
  --targets '[
    {
      "Id": "OrderProcessor",
      "Arn": "arn:aws:lambda:ap-southeast-1:123456789012:function:order-processor"
    }
  ]'
```

### 🖆 Step 7: Publish an Order Event

```bash
aws events put-events \
  --entries '[
    {
      "EventBusName": "application-events",
      "Source": "com.example.orders",
      "DetailType": "Order Created",
      "Detail": "{\"orderId\":\"ORD-1001\",\"customerId\":\"CUS-2001\",\"amount\":250,\"status\":\"created\"}"
    }
  ]'
```

### 🖆 Step 8: Verify Processing

Inspect the Lambda function's CloudWatch log group.

Confirm that:

* The event was accepted by EventBridge.
* The event matched the rule.
* The target invocation succeeded.
* The Lambda function received the expected event.
* The order identifier was processed correctly.

### 🖆 Step 9: Test a Non-Matching Event

Publish an event with a different source:

```bash
aws events put-events \
  --entries '[
    {
      "EventBusName": "application-events",
      "Source": "com.example.users",
      "DetailType": "User Registered",
      "Detail": "{\"userId\":\"USR-1001\"}"
    }
  ]'
```

The order-created rule should not invoke the order-processing Lambda for this event.

# 🗁 EventBridge Best Practices

### 🖆 Event Design

* Use descriptive and stable event names.
* Define consistent event schemas.
* Include identifiers needed by consumers.
* Avoid unnecessary payload data.
* Version event contracts when breaking changes are required.
* Do not expose sensitive information unnecessarily.

### 🖆 Architecture

* Use separate event buses for meaningful application boundaries.
* Keep producers independent of consumers.
* Avoid creating unnecessary rules for identical workloads.
* Use SQS when consumers need durable buffering and independent polling.
* Use Step Functions for complex multi-step orchestration.
* Use EventBridge Scheduler for dedicated scheduling requirements.

### 🖆 Reliability

* Configure retry policies appropriately.
* Configure DLQs for supported target integrations.
* Build idempotent consumers.
* Monitor failed invocations.
* Test replay and recovery procedures.
* Consider downstream service throttling.

### 🖆 Security

* Apply least-privilege IAM policies.
* Restrict event bus resource policies.
* Secure cross-account event routing.
* Protect API destination credentials.
* Avoid sensitive information in events.
* Monitor unusual event publishing activity.

# 🗁 EventBridge vs Related AWS Services

### 🖆 EventBridge vs Amazon SNS

| Feature | EventBridge | SNS |
|---|---|---|
| Primary purpose | Event routing | Pub/sub messaging |
| Filtering | Advanced event patterns | Subscription filter policies |
| AWS service events | Strong native integration | Can receive published messages |
| Event transformation | Supported | Different message delivery capabilities |
| SaaS integrations | Supported partner integrations | Not its primary focus |
| Scheduling | Supported through related scheduling features | Not its primary purpose |

Choose EventBridge when routing structured events based on event content is central to the architecture.

Choose SNS when straightforward pub/sub fan-out and notification delivery are the primary requirements.

### 🖆 EventBridge vs Amazon SQS

| Feature | EventBridge | SQS |
|---|---|---|
| Primary purpose | Event routing | Message queueing |
| Consumer model | Push-oriented target delivery | Consumer polling |
| Message retention | Archives are optional | Queue retention |
| Ordering | No general ordering guarantee | FIFO queues support ordering |
| Buffering | Not a general-purpose queue | Core capability |
| Event filtering | Event patterns | Queue and consumer-side filtering approaches |

EventBridge and SQS can work together. EventBridge routes matching events to an SQS queue, and consumers process them independently.

### 🖆 EventBridge vs AWS Step Functions

| Feature | EventBridge | Step Functions |
|---|---|---|
| Primary purpose | Event routing | Workflow orchestration |
| Execution model | Event-driven routing | State-machine execution |
| Conditional routing | Event patterns and rules | Workflow choice states |
| Long-running workflows | Not its primary purpose | Supported |
| Workflow state | Not a workflow engine | Maintains workflow execution state |
| Integration | Triggers workflows | Coordinates service integrations |

A common architecture uses EventBridge to detect an event and Step Functions to orchestrate the resulting workflow.

# 🗁 Knowledge Check

### 🖆 Conceptual Questions

1. What problem does event-driven architecture solve?
2. What is the responsibility of an EventBridge event bus?
3. What is the difference between an event source and a target?
4. What is the purpose of an event pattern?
5. What is the difference between a default and custom event bus?
6. Why should event consumers be idempotent?
7. What is the purpose of an EventBridge archive?
8. When should an SQS queue be used with EventBridge?
9. What is the purpose of a dead-letter queue?
10. How does EventBridge integrate with AWS Lambda?

### 🖆 Practical Exercises

1. Create a custom event bus named `application-events`.
2. Publish an `Order Created` event using the AWS CLI.
3. Create an event rule that matches only order-created events.
4. Add a Lambda function as the rule's target.
5. Publish a non-matching event and verify that the Lambda function is not invoked by the rule.
6. Configure a retry policy for a target.
7. Configure an SQS dead-letter queue.
8. Create an archive for selected application events.
9. Replay archived events into an event bus.
10. Build a consumer that safely handles duplicate events.

### 🖆 Architecture Challenge

Design an event-driven e-commerce architecture with these requirements:

* The order service publishes an order-created event.
* Inventory processing runs independently.
* Payment processing runs independently.
* Customers receive order notifications.
* Failed target deliveries are captured for investigation.
* Historical events can be replayed.
* Duplicate events must not cause duplicate payments.

Use EventBridge, Lambda, SQS, and an appropriate workflow or persistence service.

# 🗁 Summary

Amazon EventBridge is a serverless event routing service for building loosely coupled, event-driven applications.

Its main capabilities include:

* Receiving events from AWS services, custom applications, and supported SaaS partners.
* Routing events through default, custom, and partner event buses.
* Filtering events using JSON event patterns.
* Delivering matching events to Lambda, SQS, SNS, Step Functions, and other supported targets.
* Supporting scheduled rules and integration with EventBridge Scheduler.
* Archiving and replaying events.
* Integrating with external APIs through API destinations.
* Supporting reliable delivery through retry policies and dead-letter queues.
* Integrating with IAM and CloudWatch for security and monitoring.

The central architectural principle is simple: producers publish meaningful events, and consumers independently react to the events they understand.
