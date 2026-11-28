# Cron Jobs

Cron jobs are scheduled tasks that execute automatically at predefined times or intervals.

They are commonly used in backend applications to perform recurring operations without requiring manual execution.

Examples include:

* Generating daily reports.
* Sending scheduled emails.
* Cleaning expired sessions.
* Deleting temporary files.
* Synchronizing external data.
* Backing up databases.
* Processing subscription renewals.
* Updating analytics.
* Checking service health.
* Archiving old records.

Cron jobs are an important part of backend automation and scheduled task management.

# 🗁 What Is a Cron Job?

A cron job is a task configured to execute according to a schedule.

The term comes from `cron`, a time-based job scheduler commonly available on Unix-like operating systems.

For example, a cron job can execute a database cleanup task every day at midnight.

```text
             Cron Scheduler
                    |
                    v
             Check Schedule
                    |
                    v
             Scheduled Time?
                    |
                    v
              Execute Task
                    |
                    v
             Complete Execution
```

A cron scheduler determines when a task should run.

The task itself contains the logic to execute.

Example:

```text
Task: Generate Daily Report

Schedule: Every day at 00:00

Execution:
  1. Retrieve previous day's data.
  2. Generate report.
  3. Store report.
  4. Notify administrators.
```

# 🗁 Why Cron Jobs Are Important

Cron jobs automate operations that should happen repeatedly or at specific times.

**Automation**

Tasks execute without manual intervention.

**Consistency**

Recurring operations follow a predictable schedule.

**Resource Management**

Expensive operations can execute during periods of lower application activity.

**Maintenance**

Cron jobs can automate database cleanup, log rotation, temporary file deletion, and other maintenance tasks.

**Business Workflows**

They support recurring billing, subscription reminders, report generation, and scheduled notifications.

**Operational Efficiency**

Developers do not need to manually trigger routine administrative operations.

# 🗁 Cron vs Background Jobs

Cron jobs and background jobs are related but solve different problems.

A cron scheduler determines when a task should execute.

A background job queue manages tasks waiting for worker execution.

| Cron Jobs | Background Jobs |
| --- | --- |
| Time-based execution | Asynchronous task execution |
| Triggered by a schedule | Triggered by application events or producers |
| Suitable for recurring operations | Suitable for independent tasks |
| Executes at configured times | Executes when workers process jobs |
| Scheduling is the primary concern | Processing and delivery are primary concerns |

They can also work together.

Example:

```text
              Cron Scheduler
                     |
                     v
             Generate Monthly
               Billing Jobs
                     |
                     v
                  Job Queue
                     |
             +-------+-------+
             |               |
             v               v
          Worker 1        Worker 2
             |               |
             v               v
         Process          Process
         Billing          Billing
```

The scheduler creates jobs at the appropriate time, while workers process those jobs.

This is often preferable to performing a large amount of work directly inside the scheduler.

# 🗁 Understanding Cron Expressions

A cron expression defines when a scheduled task should execute.

The traditional five-field format is:

```text
* * * * *
| | | | |
| | | | +---- Day of week
| | | +------ Month
| | +-------- Day of month
| +---------- Hour
+------------ Minute
```

The fields are:

| Field | Allowed Values | Meaning |
| --- | --- | --- |
| Minute | 0–59 | Minute of the hour |
| Hour | 0–23 | Hour of the day |
| Day of Month | 1–31 | Day of the month |
| Month | 1–12 | Month of the year |
| Day of Week | 0–7 | Day of the week; Sunday is commonly 0 or 7 |

Some cron implementations support additional fields or different syntax.

# 🗁 Common Cron Operators

Cron expressions use special characters to define scheduling rules.

**Asterisk (`*`)**

Matches every permitted value.

```text
* * * * *
```

Runs every minute.

**Comma (`,`)**

Specifies multiple individual values.

```text
0 9,15,21 * * *
```

Runs at 09:00, 15:00, and 21:00 every day.

**Hyphen (`-`)**

Defines a range of values.

```text
0 9-17 * * *
```

Runs every hour from 09:00 through 17:00.

**Slash (`/`)**

Defines an interval or step.

```text
*/5 * * * *
```

Runs every five minutes.

**Question Mark (`?`)**

Some cron implementations use `?` to represent an unspecified day-of-month or day-of-week field.

It is not supported by traditional Unix cron.

# 🗁 Common Cron Expressions

| Expression | Description |
| --- | --- |
| `* * * * *` | Every minute |
| `*/5 * * * *` | Every five minutes |
| `*/15 * * * *` | Every fifteen minutes |
| `0 * * * *` | Every hour |
| `0 0 * * *` | Every day at midnight |
| `0 9 * * *` | Every day at 09:00 |
| `30 18 * * *` | Every day at 18:30 |
| `0 9 * * 1` | Every Monday at 09:00 |
| `0 9 * * 1-5` | Weekdays at 09:00 |
| `0 0 1 * *` | First day of every month at midnight |
| `0 0 1 1 *` | January 1 at midnight |
| `0 */2 * * *` | Every two hours |
| `0 8,20 * * *` | Every day at 08:00 and 20:00 |

Always verify expressions against the scheduler being used because implementations can differ.

# 🗁 Cron Scheduling Examples

**Every Minute**

```text
* * * * *
```

**Every Ten Minutes**

```text
*/10 * * * *
```

**Every Day at Midnight**

```text
0 0 * * *
```

**Every Day at 02:30**

```text
30 2 * * *
```

**Every Sunday at 03:00**

```text
0 3 * * 0
```

**Every Weekday at 09:00**

```text
0 9 * * 1-5
```

**First Day of Every Month**

```text
0 0 1 * *
```

# 🗁 Linux Cron

Linux and other Unix-like systems commonly provide a cron service.

The `crontab` command manages scheduled tasks for a user.

View the current user's cron jobs:

```bash
crontab -l
```

Edit the current user's cron jobs:

```bash
crontab -e
```

Remove the current user's cron jobs:

```bash
crontab -r
```

Install a cron job using:

```bash
crontab -e
```

Add the following expression:

```cron
0 2 * * * /usr/bin/node /opt/app/scripts/cleanup.js
```

This runs the cleanup script every day at 02:00.

The full Node.js executable path is used to avoid problems caused by differences in environment variables.

**Redirecting Output**

Cron jobs may need their output redirected to a log file.

```cron
0 2 * * * /usr/bin/node /opt/app/scripts/cleanup.js >> /var/log/app-cleanup.log 2>&1
```

This redirects standard output and standard error to the same log file.

**Environment Variables**

Cron environments are usually more limited than interactive shell environments.

Do not assume that environment variables, working directories, or executable paths are identical to those in your terminal.

Set the required environment explicitly or load configuration safely.

Example:

```cron
APP_ENV=production
PATH=/usr/local/bin:/usr/bin:/bin

0 2 * * * cd /opt/app && /usr/bin/node scripts/cleanup.js
```

# 🗁 Cron Jobs in Node.js

Node.js applications can implement scheduled tasks using libraries such as:

* `node-cron`
* `cron`
* BullMQ Job Schedulers
* Bree

These libraries allow applications to schedule tasks without depending exclusively on the operating system's cron service.

# 🗁 Using node-cron

`node-cron` is a lightweight Node.js scheduling library.

Install it:

```bash
npm install node-cron
```

Basic example:

```typescript
import cron from "node-cron";

cron.schedule("* * * * *", () => {
  console.log("Task executed every minute");
});
```

The callback executes every minute while the Node.js process is running.

**Daily Scheduled Task**

```typescript
import cron from "node-cron";

cron.schedule("0 0 * * *", async () => {
  console.log("Generating daily report");

  await generateDailyReport();
});
```

**Weekday Task**

```typescript
import cron from "node-cron";

cron.schedule("0 9 * * 1-5", async () => {
  await sendDailySummary();
});
```

**Using a Timezone**

```typescript
import cron from "node-cron";

cron.schedule(
  "0 9 * * *",
  async () => {
    await sendDailyReminder();
  },
  {
    timezone: "Asia/Dhaka",
  }
);
```

The timezone option ensures that the schedule is interpreted using the specified timezone rather than relying on the server's local timezone.

# 🗁 Timezones and Scheduling

Timezone handling is one of the most important aspects of reliable scheduling.

A cron expression does not necessarily represent the same local time on every server.

Consider:

```text
Schedule: Every day at 09:00

Server A: UTC
Server B: Asia/Dhaka
```

The two servers execute the task at different actual times.

For business operations, define the intended timezone explicitly.

Common timezone identifiers include:

```text
UTC
Asia/Dhaka
Asia/Kolkata
Europe/London
America/New_York
Asia/Tokyo
```

**UTC vs Local Time**

UTC is useful for consistent infrastructure scheduling.

Local time is useful when business operations must follow a specific region's clock.

For example:

* Daily billing may follow UTC.
* Local customer reminders may follow the customer's timezone.
* Regional reports may follow the organization's business timezone.

**Daylight Saving Time**

Some timezones observe daylight saving time.

When a clock moves forward, a scheduled local time may not exist.

When a clock moves backward, a local time may occur twice.

Scheduling systems differ in how they handle these situations.

Define explicit policies for important scheduled operations.

# 🗁 Building a Cron Service

In a production backend, it is useful to isolate scheduled tasks from HTTP request handlers.

Example project structure:

```text
src/
├── config/
│   └── database.ts
├── jobs/
│   ├── daily-report.job.ts
│   ├── cleanup.job.ts
│   └── subscription.job.ts
├── schedulers/
│   └── index.ts
├── services/
│   ├── report.service.ts
│   └── subscription.service.ts
└── server.ts
```

Create a scheduled task:

```typescript
// jobs/cleanup.job.ts

export async function cleanupExpiredSessions() {
  console.log("Cleaning expired sessions");

  // Retrieve and delete expired sessions.
}
```

Create another task:

```typescript
// jobs/daily-report.job.ts

export async function generateDailyReport() {
  console.log("Generating daily report");

  // Retrieve data and generate the report.
}
```

Register schedules:

```typescript
// schedulers/index.ts

import cron from "node-cron";

import {
  cleanupExpiredSessions,
} from "../jobs/cleanup.job";

import {
  generateDailyReport,
} from "../jobs/daily-report.job";

export function registerSchedulers() {
  cron.schedule(
    "0 2 * * *",
    async () => {
      try {
        await cleanupExpiredSessions();
      } catch (error) {
        console.error("Session cleanup failed:", error);
      }
    },
    {
      timezone: "UTC",
    }
  );

  cron.schedule(
    "0 0 * * *",
    async () => {
      try {
        await generateDailyReport();
      } catch (error) {
        console.error("Daily report failed:", error);
      }
    },
    {
      timezone: "UTC",
    }
  );
}
```

Initialize the scheduler:

```typescript
// server.ts

import { registerSchedulers } from "./schedulers";

registerSchedulers();

// Start the HTTP server.
```

This structure separates scheduling configuration from individual task implementations.

# 🗁 Preventing Overlapping Executions

A common scheduling problem occurs when a task takes longer to complete than the interval between executions.

Example:

```text
Task Schedule: Every 5 Minutes

10:00 - Task A Starts
10:05 - Task B Starts
10:10 - Task C Starts

Task A is still running.
Task B is still running.
Task C starts.
```

Multiple executions may overlap and compete for resources.

This can create:

* Duplicate processing.
* Database contention.
* Resource exhaustion.
* Inconsistent business operations.

**Preventive Techniques**

* Use scheduler-level overlap prevention where supported.
* Track active execution state.
* Use distributed locks when multiple instances share a schedule.
* Make task operations idempotent.
* Design tasks to process bounded batches.
* Monitor execution duration.

Some scheduling libraries provide an overlap-prevention option for a single running process.

Example:

```typescript
cron.schedule(
  "*/5 * * * *",
  async () => {
    await synchronizeData();
  },
  {
    noOverlap: true,
  }
);
```

This prevents overlapping executions within the relevant scheduler instance.

It does not provide distributed coordination across multiple application instances.

# 🗁 Distributed Cron Jobs

Running the same scheduler on multiple application instances can cause duplicate execution.

Consider three API instances:

```text
             Load Balancer
                   |
        +----------+----------+
        |          |          |
        v          v          v
      API 1      API 2      API 3
        |          |          |
        v          v          v
     Scheduler Scheduler Scheduler
        |          |          |
        v          v          v
     Same Task  Same Task  Same Task
```

All three instances may execute the same scheduled operation.

This can result in duplicate emails, reports, or billing operations.

**Distributed Locking**

A distributed lock allows one instance to acquire exclusive execution rights for a particular scheduled task.

Conceptually:

```text
             Scheduler Instances
                |     |     |
                v     v     v
              Lock Service
                   |
                   v
             One Instance Wins
                   |
                   v
             Execute Scheduled Task
```

Redis and database-based locking mechanisms can be used for coordination.

A reliable distributed lock must account for:

* Lock expiration.
* Process crashes.
* Network failures.
* Ownership verification.
* Safe lock release.
* Execution exceeding the lock lease.

A lock alone does not guarantee exactly-once business effects. Scheduled operations should still be idempotent.

**Dedicated Scheduler**

Another approach is to run scheduling in a dedicated process.

```text
             Backend System
                   |
          +--------+--------+
          |                 |
          v                 v
       API Servers      Scheduler
                            |
                            v
                         Job Queue
                            |
                    +-------+-------+
                    |               |
                    v               v
                 Worker 1        Worker 2
```

This avoids registering the same schedules in every API instance.

For critical workloads, a dedicated scheduler combined with a persistent queue and idempotent workers is a robust design.

# 🗁 Cron Jobs with BullMQ

BullMQ supports scheduled and recurring job execution.

Install dependencies:

```bash
npm install bullmq ioredis
```

Create a queue:

```typescript
import { Queue } from "bullmq";
import IORedis from "ioredis";

const connection = new IORedis({
  host: "127.0.0.1",
  port: 6379,
  maxRetriesPerRequest: null,
});

export const reportQueue = new Queue("reports", {
  connection,
});
```

Create a recurring job:

```typescript
await reportQueue.upsertJobScheduler(
  "daily-report",
  {
    pattern: "0 0 * * *",
  },
  {
    name: "generate-report",
    data: {
      reportType: "daily",
    },
  }
);
```

The scheduler configuration defines a recurring job using a cron pattern.

Create a worker:

```typescript
import { Worker } from "bullmq";

const worker = new Worker(
  "reports",
  async (job) => {
    if (job.name === "generate-report") {
      console.log("Generating daily report");

      await generateDailyReport(job.data);
    }
  },
  {
    connection,
  }
);
```

BullMQ's scheduler and worker responsibilities are separate.

The scheduler creates jobs, while workers process them.

The scheduler must be registered as part of the application infrastructure, and the worker must remain available to process generated jobs.

# 🗁 Cron Job Error Handling

Scheduled tasks should not silently fail.

Common failure causes include:

* Database connection failures.
* External API timeouts.
* Invalid configuration.
* Unexpected data.
* Insufficient permissions.
* Application crashes.

A basic error-handling pattern:

```typescript
cron.schedule("0 1 * * *", async () => {
  try {
    await performDailyCleanup();

    console.log("Cleanup completed");
  } catch (error) {
    console.error("Cleanup failed:", error);

    throw error;
  }
});
```

Error propagation behavior depends on the scheduler and its runtime integration.

For production systems, also implement:

* Structured logging.
* Failure metrics.
* Alerting.
* Execution history.
* Retry policies where appropriate.
* Recovery procedures.

A scheduler should not automatically retry every failed operation without considering whether repeating the operation is safe.

# 🗁 Monitoring Scheduled Tasks

Scheduled tasks need operational visibility.

Track the following information:

| Metric | Description |
| --- | --- |
| Last Execution | Most recent execution time |
| Next Execution | Expected next execution time |
| Execution Duration | Time required to finish |
| Success Count | Number of successful runs |
| Failure Count | Number of failed runs |
| Last Error | Most recent failure information |
| Missed Runs | Scheduled executions that did not occur |
| Overlapping Runs | Concurrent executions of the same task |

Example:

```text
Task: Daily Report

Last Execution: 2026-11-21 00:00 UTC
Next Execution: 2026-11-22 00:00 UTC
Duration:       12.5 seconds
Status:         Success
Failures:       0
```

For important jobs, persist execution history in a database or monitoring system.

Useful alerts include:

* A scheduled task did not execute.
* A task exceeded its expected duration.
* A task failed repeatedly.
* A task executed more than once unexpectedly.
* A task's next execution is overdue.

# 🗁 Security Considerations

Scheduled jobs often have access to sensitive infrastructure and data.

Follow these practices:

* Run scheduled tasks with least-privilege permissions.
* Protect scheduler configuration.
* Store credentials in secure configuration systems.
* Validate task inputs.
* Avoid logging secrets.
* Restrict administrative access.
* Monitor unexpected execution.
* Protect distributed lock services.
* Keep dependencies updated.
* Record important administrative operations.

# 🗁 Best Practices

* Use explicit timezones for business-critical schedules.
* Keep scheduling definitions separate from task logic.
* Use a dedicated scheduler for distributed applications when appropriate.
* Prevent overlapping executions.
* Use distributed coordination when multiple instances can trigger the same task.
* Make scheduled operations idempotent.
* Keep tasks small and focused.
* Move expensive work into persistent job queues.
* Monitor execution duration and failure rates.
* Record execution history.
* Handle missed schedules and recovery scenarios.
* Use structured logging and alerting.
* Test timezone and daylight saving behavior.
* Avoid assuming that a task will execute at an exact millisecond.
* Define clear retry and failure policies.

# 🗁 Practical Exercise

Build a scheduled task management system for an e-commerce backend using Node.js, TypeScript, PostgreSQL, Redis, and BullMQ.

**Scheduling Requirements**

Create schedules for:

* Daily sales reports.
* Expired session cleanup.
* Subscription renewal checks.
* Inventory synchronization.
* Weekly analytics generation.

**Task Requirements**

Each scheduled task should:

* Execute according to its schedule.
* Validate its input.
* Record its execution status.
* Handle failures.
* Record execution duration.

**Timezone Requirements**

Configure:

* Infrastructure maintenance schedules using UTC.
* Customer notifications using the customer's configured timezone.
* Business reports using the organization's timezone.

**Reliability Requirements**

Implement:

* Overlap prevention.
* Distributed execution coordination.
* Idempotent operations.
* Retry handling.
* Missed execution recovery.

**Queue Integration**

Use a scheduler to submit jobs to BullMQ rather than executing expensive processing directly inside the scheduler.

**Monitoring Requirements**

Track:

* Last execution.
* Next execution.
* Execution duration.
* Success and failure counts.
* Missed executions.
* Duplicate execution attempts.

**Failure Testing**

Simulate:

* Database unavailability.
* Redis disconnection.
* Scheduler process crashes.
* Multiple scheduler instances.
* Long-running tasks.
* Timezone changes.
* Duplicate scheduled triggers.

The goal is to build a reliable scheduling system that can operate safely across multiple backend instances.

# 🗁 Knowledge Check

* What is a cron job?
* What is the purpose of a cron scheduler?
* What are common use cases for cron jobs?
* What is the difference between cron jobs and background jobs?
* What is a cron expression?
* What are the five traditional cron fields?
* What does the asterisk operator mean?
* What are comma, hyphen, and slash operators used for?
* What does `*/5 * * * *` mean?
* How do you list existing Linux cron jobs?
* How do you edit a user's crontab?
* What is node-cron?
* How can Node.js execute scheduled tasks?
* Why should timezones be configured explicitly?
* What problems can daylight saving time introduce?
* What is an overlapping execution?
* How can overlapping tasks be prevented?
* Why can multiple application instances execute the same scheduled task?
* What is a distributed lock?
* Why should scheduled operations be idempotent?
* How can BullMQ support recurring job execution?
* Why should expensive scheduled tasks be submitted to a queue?
* What information should be monitored for scheduled jobs?
* How should missed executions be handled?
* Why is execution history important?

# 🗁 Key Takeaways

* Cron jobs automate tasks that execute at specific times or recurring intervals.
* Cron expressions define scheduling rules.
* Traditional cron expressions use five fields: minute, hour, day of month, month, and day of week.
* Linux provides the `crontab` command for managing scheduled tasks.
* Node.js applications can use libraries such as node-cron.
* Timezone configuration is essential for predictable business scheduling.
* Long-running tasks can overlap when execution exceeds the scheduling interval.
* Multiple application instances can accidentally execute the same scheduled task.
* Distributed locks and dedicated scheduler processes help coordinate execution.
* BullMQ can create recurring jobs that workers process independently.
* Idempotency, monitoring, and failure recovery are essential for production scheduling.

# 🗁 Further Reading

* [Cron Manual](https://man7.org/linux/man-pages/man5/crontab.5.html)
* [Crontab Command](https://man7.org/linux/man-pages/man1/crontab.1.html)
* [node-cron Documentation](https://nodecron.com/)
* [node-cron API Reference](https://nodecron.com/api-reference.html)
* [BullMQ Job Schedulers](https://docs.bullmq.io/guide/job-schedulers)
* [BullMQ Documentation](https://docs.bullmq.io/)
* [Node.js Documentation](https://nodejs.org/docs/latest/api/)
* [IANA Time Zone Database](https://www.iana.org/time-zones)
* [Temporal Documentation](https://tc39.es/proposal-temporal/)
