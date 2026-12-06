# Priority Queues

A priority queue is a queue data structure or messaging mechanism that processes elements according to their assigned priority rather than strictly following their arrival order.

In a traditional FIFO (First-In, First-Out) queue, the earliest message is processed first. In a priority queue, messages with higher priority can be processed before messages with lower priority, even if they arrived later.

Priority queues are useful when applications handle workloads with different levels of urgency or importance.

Examples include:

* Processing critical orders before routine orders.
* Handling urgent support tickets before general inquiries.
* Scheduling high-priority background jobs.
* Processing emergency notifications before ordinary notifications.
* Allocating computing resources to important tasks.

# 🗁 What Is a Priority Queue?

A priority queue is a collection in which each element has an associated priority.

The element selected for processing is determined by its priority according to the configured ordering rule.

For example:

| Message | Priority |
|---|---:|
| Generate monthly report | 3 |
| Process payment | 1 |
| Send promotional email | 4 |
| Confirm customer order | 2 |

If a lower numeric value represents higher priority, the processing order becomes:

1. Process payment.
2. Confirm customer order.
3. Generate monthly report.
4. Send promotional email.

The priority convention depends on the implementation. Some systems use larger numbers for higher priority.

# 🗁 FIFO Queue vs Priority Queue

A FIFO queue processes messages according to arrival order.

A priority queue processes messages according to priority.

**FIFO queue example:**

```mermaid
flowchart LR
    A[Message A] --> B[Message B]
    B --> C[Message C]
    C --> D[Consumer]
```

**Priority queue example:**

```mermaid
flowchart TD
    A[Message A - Priority 3]
    B[Message B - Priority 1]
    C[Message C - Priority 2]
    B --> D[Consumer]
    C --> D
    A --> D
```

| Feature | FIFO Queue | Priority Queue |
|---|---|---|
| Processing order | Arrival order | Priority order |
| Main objective | Preserve sequence | Process important work first |
| Ordering guarantee | FIFO | Priority-based |
| Complexity | Usually simpler | Requires priority management |
| Typical use | General task processing | Urgent and nonurgent workloads |

A priority queue may preserve FIFO ordering among messages with equal priority, but this behavior must be explicitly supported or implemented.

# 🗁 How Priority Queues Work

A producer assigns a priority to each message before publishing it.

The queue stores or organizes messages according to their priority.

When a consumer requests work, the queue selects an eligible message based on its priority policy.

```mermaid
flowchart TD
    A[Producer] --> B[Create Message]
    B --> C[Assign Priority]
    C --> D[Priority Queue]
    D --> E[Select Highest-Priority Message]
    E --> F[Consumer]
    F --> G[Process Message]
```

The general workflow is:

* A producer creates a task.
* The task receives a priority value.
* The queue stores the task.
* The queue determines which task should be delivered next.
* A consumer processes the selected task.
* The task is acknowledged or removed according to the queue's delivery semantics.

# 🗁 Priority Levels

Applications commonly define a fixed set of priority levels.

For example:

| Priority | Level | Description |
|---:|---|---|
| 1 | Critical | Must be handled immediately |
| 2 | High | Important and time-sensitive |
| 3 | Normal | Standard processing |
| 4 | Low | Can wait |
| 5 | Background | Nonurgent processing |

These levels make priority decisions easier to understand and maintain.

The application should define a consistent convention and avoid assigning arbitrary priority values throughout the codebase.

# 🗁 Assigning Message Priority

Priority can be assigned using business rules, application configuration, or message metadata.

Example:

```javascript
function assignPriority(task) {
  if (task.type === "payment") {
    return 1;
  }

  if (task.type === "order-confirmation") {
    return 2;
  }

  if (task.type === "report") {
    return 3;
  }

  return 5;
}

const task = {
  id: 101,
  type: "payment",
  priority: assignPriority({
    type: "payment"
  })
};

console.log(task);
```

A more flexible implementation can define priority rules centrally:

```javascript
const PRIORITY = {
  CRITICAL: 1,
  HIGH: 2,
  NORMAL: 3,
  LOW: 4,
  BACKGROUND: 5
};

function createTask(type, payload, priority) {
  return {
    id: crypto.randomUUID(),
    type,
    payload,
    priority,
    createdAt: new Date()
  };
}

const paymentTask = createTask(
  "payment",
  { orderId: 5001 },
  PRIORITY.CRITICAL
);
```

Priority assignment should be based on legitimate business requirements rather than arbitrary producer preferences.

# 🗁 Implementing a Priority Queue

A simple priority queue can be implemented using an array.

The following example uses a lower numeric value for higher priority.

```javascript
class PriorityQueue {
  constructor() {
    this.items = [];
  }

  enqueue(value, priority) {
    this.items.push({
      value,
      priority
    });

    this.items.sort(
      (a, b) => a.priority - b.priority
    );
  }

  dequeue() {
    return this.items.shift() ?? null;
  }

  peek() {
    return this.items[0] ?? null;
  }

  get size() {
    return this.items.length;
  }

  isEmpty() {
    return this.items.length === 0;
  }
}

const queue = new PriorityQueue();

queue.enqueue("Send report", 3);
queue.enqueue("Process payment", 1);
queue.enqueue("Send notification", 2);

console.log(queue.dequeue());
// Process payment

console.log(queue.dequeue());
// Send notification
```

This implementation is useful for understanding the concept.

However, sorting the entire array after every insertion is inefficient for large queues.

A heap-based implementation provides better insertion and removal performance.

# 🗁 Heap-Based Priority Queue

A binary heap is a common data structure used to implement priority queues efficiently.

A binary heap is a complete binary tree that satisfies the heap property.

Two common types are:

* **Min-heap:** The smallest value has the highest priority.
* **Max-heap:** The largest value has the highest priority.

For a min-heap:

```mermaid
flowchart TD
    A["1"] --> B["3"]
    A --> C["2"]
    B --> D["7"]
    B --> E["5"]
    C --> F["4"]
```

The root always contains the smallest priority value.

For a max-heap, the root contains the largest value.

The typical time complexity of a binary heap is:

| Operation | Time Complexity |
|---|---|
| Peek | \(O(1)\) |
| Insert | \(O(\log n)\) |
| Remove highest-priority element | \(O(\log n)\) |
| Build heap | \(O(n)\) |

A heap is appropriate when a system frequently inserts tasks and retrieves the next highest-priority task.

# 🗁 Stable Priority Queues

A stable priority queue preserves the arrival order of elements that have equal priority.

Consider these messages:

| Message | Priority | Arrival |
|---|---:|---:|
| Task A | 2 | First |
| Task B | 1 | Second |
| Task C | 2 | Third |
| Task D | 2 | Fourth |

The expected processing order for a stable priority queue is:

1. Task B.
2. Task A.
3. Task C.
4. Task D.

Task B has the highest priority. Among the remaining messages, the original arrival order is preserved.

One way to achieve stability is to use a sequence number.

```javascript
class StablePriorityQueue {
  constructor() {
    this.items = [];
    this.sequence = 0;
  }

  enqueue(value, priority) {
    this.items.push({
      value,
      priority,
      sequence: this.sequence++
    });

    this.items.sort((a, b) => {
      return (
        a.priority - b.priority ||
        a.sequence - b.sequence
      );
    });
  }

  dequeue() {
    return this.items.shift() ?? null;
  }
}

const queue = new StablePriorityQueue();

queue.enqueue("Task A", 2);
queue.enqueue("Task B", 1);
queue.enqueue("Task C", 2);

console.log(queue.dequeue().value);
// Task B

console.log(queue.dequeue().value);
// Task A
```

Stable ordering is useful when tasks have equal urgency but must still preserve their relative submission order.

# 🗁 Multiple Priority Queues

Another approach is to maintain separate queues for different priority levels.

For example:

* Critical queue.
* High-priority queue.
* Normal queue.
* Low-priority queue.

```mermaid
flowchart TD
    A[Task Producer] --> B{Assign Priority}
    B -->|Critical| C[Critical Queue]
    B -->|High| D[High Queue]
    B -->|Normal| E[Normal Queue]
    B -->|Low| F[Low Queue]
    C --> G[Consumer]
    D --> G
    E --> G
    F --> G
```

The consumer checks queues according to a configured selection policy.

A simple strict-priority policy checks the critical queue first, followed by high, normal, and low.

Advantages:

* Easier to isolate workloads.
* Independent capacity limits can be configured.
* Different consumer groups can process different classes of work.
* Monitoring becomes more specific.

Disadvantages:

* More queues require more operational management.
* Consumers need a scheduling policy.
* Strict priority can starve lower-priority queues.
* Workload distribution becomes more complex.

# 🗁 Strict Priority Scheduling

Strict priority scheduling always selects a message from the highest-priority nonempty queue.

For example:

```text
Critical Queue:   [A, B]
High Queue:       [C, D]
Normal Queue:     [E, F]
Low Queue:        [G, H]
```

The processing sequence is:

```text
A -> B -> C -> D -> E -> F -> G -> H
```

This assumes no new higher-priority messages arrive during processing.

Strict priority is useful when critical tasks must be handled before less important work.

However, it creates a risk of starvation.

# 🗁 Priority Starvation

Priority starvation occurs when lower-priority tasks are continuously delayed because higher-priority tasks keep arriving.

For example:

* Critical tasks arrive continuously.
* The consumer always selects critical tasks first.
* Normal and low-priority queues receive little or no processing time.
* Their messages remain pending indefinitely.

```mermaid
flowchart TD
    A[Consumer] --> B{Critical Queue Empty?}
    B -->|No| C[Process Critical Task]
    C --> A
    B -->|Yes| D{High Queue Empty?}
    D -->|No| E[Process High Task]
    E --> A
    D -->|Yes| F[Process Normal Task]
    F --> A
```

The problem is particularly serious in systems where lower-priority work has deadlines or retention limits.

# 🗁 Preventing Priority Starvation

Several scheduling strategies can prevent lower-priority work from waiting indefinitely.

**Aging**

Increase the effective priority of a task as it waits.

For example, a normal task that has waited for a long time may eventually receive high priority.

**Weighted scheduling**

Allocate a defined percentage of processing capacity to each priority level.

Example:

| Queue | Processing Allocation |
|---|---:|
| Critical | 40% |
| High | 30% |
| Normal | 20% |
| Low | 10% |

**Round-robin scheduling**

Rotate between eligible priority queues rather than continuously selecting only the highest-priority queue.

**Maximum waiting time**

Define a maximum acceptable waiting time for each priority level and promote tasks that exceed it.

The appropriate strategy depends on the application's urgency and fairness requirements.

# 🗁 Priority Aging

Priority aging gradually increases a task's priority according to its waiting time.

One simplified model is:

\[
P_{effective} = P_{base} - \alpha T
\]

Where:

* \(P_{effective}\) = Effective priority.
* \(P_{base}\) = Original priority value.
* \(\alpha\) = Aging rate.
* \(T\) = Time spent waiting.

This formula assumes lower numeric values represent higher priority.

For example, if a task has an original priority of 5, an aging rate of 0.5, and has waited for 4 time units:

\[
P_{effective} = 5 - (0.5 \times 4)
\]

\[
P_{effective} = 3
\]

Its effective priority improves from 5 to 3.

Aging should be bounded and implemented consistently to prevent unpredictable scheduling behavior.

# 🗁 Weighted Fair Scheduling

Weighted scheduling allocates processing opportunities according to predefined weights.

For example:

* Critical: weight 4.
* High: weight 3.
* Normal: weight 2.
* Low: weight 1.

The scheduler uses these weights to distribute processing opportunities.

A weighted policy provides more service to important workloads while still allowing lower-priority tasks to make progress.

It is useful when a system must balance urgency and fairness.

# 🗁 Message Priority in RabbitMQ

RabbitMQ supports message priorities through priority-enabled queues.

A queue must be declared with a maximum priority configuration.

Example using Node.js and `amqplib`:

```javascript
const amqp = require("amqplib");

async function publishMessages() {
  const connection = await amqp.connect(
    "amqp://localhost"
  );

  const channel = await connection.createChannel();

  const queue = "priority_tasks";

  await channel.assertQueue(queue, {
    durable: true,
    maxPriority: 10
  });

  channel.sendToQueue(
    queue,
    Buffer.from("Low priority task"),
    {
      persistent: true,
      priority: 2
    }
  );

  channel.sendToQueue(
    queue,
    Buffer.from("Critical task"),
    {
      persistent: true,
      priority: 10
    }
  );

  await channel.close();
  await connection.close();
}

publishMessages().catch(console.error);
```

RabbitMQ supports message priorities in queues configured with `x-max-priority` (also shown as `maxPriority` in `amqplib` queue options).

Higher priority values take precedence over lower priority values.

Important considerations:

* Priority support must be configured when declaring the queue.
* Priority levels should be limited to avoid unnecessary overhead.
* Messages already delivered to consumers cannot be reordered by the broker.
* Prefetched messages may affect when priority changes become visible.
* Priority does not replace message acknowledgment or delivery guarantees.

# 🗁 Priority in Other Message Brokers

Not every messaging system provides the same priority semantics.

| Technology | Priority Handling |
|---|---|
| RabbitMQ | Native message priorities in appropriately configured queues |
| Apache Kafka | No native per-record priority scheduling in standard partition consumption |
| Amazon SQS | Standard queues do not provide native message priority ordering |
| Redis | Priority can be implemented using sorted sets or separate streams/queues |
| BullMQ | Supports job priorities |
| Celery | Supports task routing and broker-dependent priority behavior |

When a broker does not provide native priority support, applications can implement priority through separate queues, consumer scheduling, or an external job scheduler.

Do not assume that a priority field in a message automatically changes the broker's delivery order.

# 🗁 Priority Queues with Kafka

Kafka organizes records into partitions and provides ordering within each partition.

Standard Kafka consumption follows partition log order rather than selecting individual records by application-defined priority.

A common priority design uses separate topics:

```text
orders-critical
orders-high
orders-normal
orders-low
```

Consumers subscribe to the relevant topics and implement a scheduling policy.

This design introduces additional considerations:

* Partition ordering.
* Consumer group assignment.
* Polling behavior.
* Fairness across topics.
* Processing capacity allocation.

Separate topics can isolate critical workloads, but the application must define how consumers balance work across them.

# 🗁 Priority Queues in Redis

Redis can implement priority scheduling using sorted sets.

A sorted set stores unique members with numeric scores.

For a priority queue, the score can represent the priority value.

Example:

```redis
ZADD task-priority 1 "payment"
ZADD task-priority 3 "report"
ZADD task-priority 2 "notification"
```

Retrieve the lowest-score task:

```redis
ZRANGE task-priority 0 0
```

Remove and retrieve the lowest-score task atomically:

```redis
ZPOPMIN task-priority 1
```

This example uses lower scores for higher priority.

For production workloads, consider atomic scheduling, concurrency, persistence, failure recovery, and how task processing is acknowledged.

# 🗁 Use Cases of Priority Queues

**E-commerce order processing**

Payment and inventory tasks can receive higher priority than promotional email generation.

**Customer support**

Urgent incidents can be processed before general support requests.

**Background jobs**

Time-sensitive tasks can be prioritized over routine report generation.

**Notification systems**

Security alerts can receive higher priority than marketing notifications.

**Operating systems**

CPU scheduling algorithms can assign different priorities to processes and threads.

**Cloud infrastructure**

Resource schedulers can prioritize critical workloads over best-effort workloads.

**Media processing**

Time-sensitive video processing tasks can receive priority over archival jobs.

# 🗁 Priority Queue Design Considerations

Before introducing priority scheduling, define the following:

* What determines message priority?
* Does a smaller or larger number represent higher priority?
* Should equal-priority messages preserve FIFO order?
* Can low-priority messages wait indefinitely?
* Should waiting tasks receive priority aging?
* Are separate queues required?
* Should priority be assigned by producers or validated by the application?
* How will consumers balance multiple priority levels?
* Are priority levels supported by the selected broker?
* What happens when the highest-priority queue is overloaded?
* How will priority decisions be monitored?

Priority should represent business importance, not simply the preference of whichever producer publishes a message.

# 🗁 Monitoring Priority Queues

Monitor each priority level independently.

Important metrics include:

| Metric | Purpose |
|---|---|
| Queue depth by priority | Shows pending workload distribution |
| Processing rate by priority | Measures throughput for each class |
| Message waiting time | Detects excessive delays |
| Oldest message age | Identifies potentially starved tasks |
| Consumer utilization | Measures processing capacity |
| Priority distribution | Shows how work is classified |
| Rejected messages | Identifies overload and capacity issues |
| Retry count by priority | Reveals failures affecting important work |

A queue may appear healthy overall while low-priority messages remain unprocessed for an unacceptable period.

Monitoring must therefore include fairness and waiting-time measurements.

# 🗁 Common Mistakes

**Using too many priority levels**

Excessive priority levels make scheduling harder to understand and maintain.

**Allowing every producer to assign critical priority**

Uncontrolled priority assignment can make every message appear urgent.

**Ignoring starvation**

Strict priority can indefinitely delay lower-priority work.

**Assuming priority guarantees immediate processing**

A high-priority message may still wait when all consumers are busy.

**Expecting FIFO ordering across priorities**

Priority scheduling intentionally changes normal arrival-order processing.

**Ignoring broker-specific behavior**

Different brokers implement ordering and priority differently.

**Not monitoring individual priority queues**

An aggregate queue metric can hide starvation in a particular workload.

# 🗁 Priority Queue Design Checklist

* [ ] Priority levels are clearly defined.
* [ ] Priority assignment follows business rules.
* [ ] Numeric priority conventions are consistent.
* [ ] Equal-priority ordering behavior is defined.
* [ ] Starvation prevention is considered.
* [ ] Queue capacity is configured for each workload.
* [ ] Consumer scheduling policy is documented.
* [ ] Broker priority capabilities are verified.
* [ ] Critical messages have appropriate delivery guarantees.
* [ ] Priority-specific metrics are monitored.
* [ ] Overload and failure scenarios have been tested.

# 🗁 Summary

A priority queue processes messages according to importance rather than strictly following arrival order.

It is useful when a system handles workloads with different urgency levels.

Important concepts include:

* Priority assignment.
* Min-heaps and max-heaps.
* Stable priority queues.
* Multiple priority queues.
* Strict priority scheduling.
* Priority starvation.
* Priority aging.
* Weighted fair scheduling.
* Broker-specific priority support.

Priority queues improve responsiveness for important workloads, but they introduce scheduling complexity and fairness concerns.

A well-designed priority system balances urgency with predictable processing for every workload.
