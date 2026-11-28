# Scheduling

Scheduling is the process of determining when a background job or task should execute.

Backend applications often need to perform operations at specific times or intervals without requiring a user to trigger them manually.

Examples include:

* Sending daily reports.
* Cleaning expired sessions.
* Generating invoices.
* Synchronizing external data.
* Publishing scheduled content.
* Processing subscription renewals.
* Sending appointment reminders.
* Archiving old records.
* Running database maintenance tasks.

A scheduling system allows applications to execute these operations automatically according to defined time-based rules.

# 🗁 What Is Job Scheduling?

Job scheduling is the practice of defining when a task should run and ensuring that an execution mechanism triggers it at the appropriate time.

Example:

```text
                    Scheduler
                        |
                        v
                 Check Scheduled Jobs
                        |
                        v
                  Job Due Now?
                        |
                  +-----+-----+
                  |           |
                  v           v
                 Yes          No
                  |           |
                  v           v
             Enqueue Job   Wait
                  |
                  v
                Worker
                  |
                  v
            Execute Job
                  |
                  v
             Save Result
```

A scheduler determines when a job should execute, while a worker performs the actual work.

These responsibilities should generally remain separate.

# 🗁 Scheduling vs Cron Jobs

Scheduling and cron jobs are closely related, but they are not identical concepts.

**Scheduling**

A broad concept that includes any mechanism for determining when tasks should execute.

**Cron Jobs**

A specific scheduling mechanism that uses time-based expressions to trigger recurring tasks.

Examples of scheduling mechanisms:

* Linux cron.
* Node.js scheduling libraries.
* BullMQ job schedulers.
* Cloud scheduler services.
* Database-backed scheduling systems.
* Event-driven delayed jobs.

Cron is useful for recurring time-based tasks, while scheduling systems can also support one-time, delayed, recurring, and event-triggered execution.

# 🗁 Types of Job Scheduling

**One-Time Scheduling**

A job is scheduled to execute once at a specific date and time.

Example:

```text
Job: Send Appointment Reminder
Execution: 2026-12-01 09:00
Frequency: Once
```

Common use cases:

* Appointment reminders.
* Scheduled notifications.
* One-time reports.
* Delayed account activation.
* Scheduled content publication.

**Recurring Scheduling**

A job executes repeatedly according to a defined schedule.

Example:

```text
Job: Generate Daily Report

Every day at 08:00
```

Common use cases:

* Daily reports.
* Regular database cleanup.
* Periodic synchronization.
* Recurring billing.
* Monitoring tasks.

**Interval-Based Scheduling**

A job executes after a fixed interval.

Example:

```text
Every 5 minutes
Every 30 minutes
Every 24 hours
```

This is useful when the requirement is based on elapsed time rather than a particular calendar time.

**Delayed Scheduling**

A job is scheduled to execute after a specified delay.

Example:

```text
User Registers
      |
      v
Schedule Welcome Email
      |
      v
Wait 10 Minutes
      |
      v
Send Email
```

Common use cases:

* Delayed notifications.
* Follow-up emails.
* Temporary resource cleanup.
* Deferred processing.

**Event-Driven Scheduling**

A job is scheduled in response to a business event.

Example:

```text
Order Created
      |
      v
Schedule Order Expiration
      |
      v
Wait Until Expiration
      |
      v
Check Payment Status
      |
      v
Update Order
```

This approach is useful when the schedule depends on an application event rather than a fixed calendar rule.

# 🗁 Scheduling Architecture

A production scheduling system may contain several components.

```text
              Application
                   |
                   v
             Scheduling API
                   |
                   v
            Schedule Storage
                   |
                   v
                Scheduler
                   |
                   v
               Job Queue
                   |
                   v
                Workers
                   |
                   v
             Business Logic
                   |
                   v
               Database
```

**Application**

Creates, updates, or cancels scheduled jobs.

**Scheduling API**

Provides operations for managing schedules.

**Schedule Storage**

Stores scheduling information such as execution time, recurrence rules, timezone, and job status.

**Scheduler**

Determines which jobs are due for execution.

**Job Queue**

Stores jobs waiting for processing.

**Workers**

Execute the actual operations.

**Database**

Stores application data and execution results.

Separating scheduling from execution improves scalability and makes the system easier to maintain.

# 🗁 Scheduling Data Model

A scheduling system needs to persist enough information to determine when a job should run.

Example database table:

```sql
CREATE TABLE scheduled_jobs (
    id UUID PRIMARY KEY,
    job_name VARCHAR(255) NOT NULL,
    payload JSONB NOT NULL,
    schedule_type VARCHAR(50) NOT NULL,
    scheduled_at TIMESTAMPTZ,
    cron_expression VARCHAR(100),
    timezone VARCHAR(100),
    status VARCHAR(30) NOT NULL DEFAULT 'pending',
    last_run_at TIMESTAMPTZ,
    next_run_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Possible schedule types:

```text
once
recurring
interval
delayed
```

Possible statuses:

```text
pending
scheduled
processing
completed
failed
cancelled
```

The exact schema depends on the scheduling requirements.

For recurring schedules, storing the next execution time is useful because the scheduler can efficiently query due jobs.

# 🗁 Scheduling with Cron Expressions

Cron expressions define recurring execution times.

A common five-field expression follows this structure:

```text
* * * * *
| | | | |
| | | | +---- Day of week
| | | +------ Month
| | +-------- Day of month
| +---------- Hour
+------------ Minute
```

Examples:

| Cron Expression | Meaning |
| --- | --- |
| `* * * * *` | Every minute |
| `0 * * * *` | Every hour |
| `0 8 * * *` | Every day at 08:00 |
| `0 0 * * *` | Every day at midnight |
| `0 9 * * 1` | Every Monday at 09:00 |
| `0 9 1 * *` | First day of every month at 09:00 |
| `*/5 * * * *` | Every five minutes |
| `0 8-17 * * 1-5` | Every hour from 08:00 through 17:00, Monday to Friday |

Cron syntax varies between scheduling libraries and platforms.

Some implementations support additional fields, such as seconds.

Always check the expression format supported by the scheduler being used.

# 🗁 Scheduling with Node.js

Node.js applications can implement scheduling using libraries such as `node-cron`.

Install:

```bash
npm install node-cron
```

Example:

```typescript
import cron from "node-cron";

cron.schedule("0 8 * * *", async () => {
  console.log("Generating daily report");

  await generateDailyReport();
});
```

This schedules the report task every day at 08:00 according to the configured timezone behavior.

A timezone can be specified explicitly:

```typescript
cron.schedule(
  "0 8 * * *",
  async () => {
    await generateDailyReport();
  },
  {
    timezone: "Asia/Dhaka",
  }
);
```

Explicit timezone configuration is important when business schedules depend on local calendar time.

**Important:** An in-process scheduler runs inside the application process. If the process stops, the scheduled callback does not execute while the process is unavailable.

For critical production jobs, use persistent scheduling and reliable execution infrastructure.

# 🗁 Scheduling with BullMQ

BullMQ provides scheduling capabilities integrated with Redis-backed job queues.

It supports delayed jobs and recurring job scheduling.

**Delayed Jobs**

A delayed job executes after a configured delay.

```typescript
await emailQueue.add(
  "send-reminder",
  {
    userId: "user-123",
  },
  {
    delay: 10 * 60 * 1000,
  }
);
```

This schedules the job approximately ten minutes later.

**Recurring Jobs**

BullMQ supports recurring scheduling through its Job Scheduler functionality.

Example:

```typescript
await queue.upsertJobScheduler(
  "daily-report",
  {
    pattern: "0 8 * * *",
  },
  {
    name: "generate-report",
    data: {
      reportType: "daily",
    },
    opts: {
      attempts: 3,
      backoff: {
        type: "exponential",
        delay: 1000,
      },
    },
  }
);
```

The scheduler creates recurring jobs according to the configured pattern.

For production use, consult the BullMQ version-specific documentation because scheduling APIs and supported options can vary between versions.

# 🗁 One-Time Job Scheduling

One-time jobs are useful when an operation must execute at a specific future date and time.

Example:

A user schedules an article to be published at a particular time.

```typescript
const scheduledAt = new Date(
  "2026-12-01T09:00:00+06:00"
);

const delay = scheduledAt.getTime() - Date.now();

if (delay <= 0) {
  throw new Error("Scheduled time must be in the future");
}

await publishingQueue.add(
  "publish-article",
  {
    articleId: "article-123",
  },
  {
    delay,
  }
);
```

This is convenient for short or moderate delays.

For long-term scheduling, persist the schedule independently and use a reliable scheduler to enqueue the job when it becomes due.

A delayed queue job alone should not be treated as the only durable business record of a scheduled event.

# 🗁 Timezones and UTC

Timezones are among the most important considerations in scheduling systems.

Consider a business that sends reports every day at 08:00 in Bangladesh.

Bangladesh uses the `Asia/Dhaka` timezone.

A server operating in UTC has a different local clock.

The scheduler must understand which timezone defines the intended execution time.

**Store Absolute Timestamps in UTC**

A common practice is to store actual execution timestamps as UTC.

Example:

```text
Local Time:
2026-12-01 08:00 Asia/Dhaka

UTC Time:
2026-12-01 02:00 UTC
```

**Store the Intended Timezone**

For recurring schedules, storing the timezone is equally important.

Example:

```json
{
  "cron": "0 8 * * *",
  "timezone": "Asia/Dhaka"
}
```

A recurring schedule defined as 08:00 local time should continue following that local time even when the corresponding UTC offset changes in regions that observe daylight saving time.

**Daylight Saving Time**

Some regions adjust their clocks during the year.

This can create:

* Nonexistent local times.
* Repeated local times.
* Unexpected UTC offsets.

A scheduling system must define how it handles these cases.

For example, a job scheduled at 02:30 may encounter a day when local clocks jump directly from 02:00 to 03:00.

The system should have an explicit policy for skipped and repeated times.

# 🗁 Preventing Duplicate Scheduled Jobs

Distributed scheduling systems may accidentally enqueue the same logical job more than once.

Example:

```text
Scheduler Instance A
        |
        v
Find Due Job
        |
        v
Enqueue Job

Scheduler Instance B
        |
        v
Find Same Due Job
        |
        v
Enqueue Duplicate Job
```

Duplicate execution can cause problems such as:

* Duplicate emails.
* Duplicate payments.
* Repeated reports.
* Multiple database updates.
* Duplicate notifications.

Several techniques can prevent or reduce duplicate scheduling.

**Unique Job Identifiers**

Use stable identifiers for logical scheduled executions.

Example:

```text
daily-report:2026-12-01
```

The identifier represents one report for one specific date.

**Database Constraints**

A unique constraint can prevent multiple records representing the same scheduled execution.

```sql
CREATE UNIQUE INDEX unique_scheduled_execution
ON scheduled_executions (
    schedule_id,
    scheduled_for
);
```

**Atomic Job Claiming**

Use a database transaction or atomic update to claim a due job before enqueueing it.

Example:

```sql
UPDATE scheduled_jobs
SET status = 'processing'
WHERE id = $1
  AND status = 'pending'
RETURNING *;
```

Only the process that successfully claims the record should proceed.

**Distributed Locks**

A distributed lock can coordinate scheduler instances.

However, locks should have expiration, ownership, and failure-recovery rules.

**Idempotent Workers**

Even when duplicate jobs are enqueued, workers should protect business operations from duplicate side effects.

Preventing duplicate scheduling and making execution idempotent are complementary techniques.

# 🗁 Scheduler Reliability

A scheduler is infrastructure and should be designed to recover from failures.

Important scenarios include:

**Scheduler Restart**

The scheduler process stops and restarts.

Persisted schedules allow it to discover missed or upcoming executions.

**Worker Failure**

A scheduled job is created but a worker fails during execution.

The queue should support retries and recovery.

**Redis or Database Failure**

The scheduler temporarily loses access to its storage or queue.

It should recover without silently losing critical schedules.

**Missed Executions**

The scheduler may be unavailable when a job becomes due.

Define a policy for missed executions:

* Execute immediately after recovery.
* Skip the missed execution.
* Execute only the most recent missed occurrence.
* Execute all missed occurrences, subject to limits.

The correct policy depends on the business operation.

For example, missing a report may be acceptable, while missing a subscription billing event may not be.

# 🗁 Scheduling and Idempotency

A scheduled job can execute more than once because of retries, duplicate enqueueing, or recovery after a crash.

Idempotency ensures that repeating an operation does not produce unintended duplicate effects.

Example:

A monthly invoice should be generated once per customer per billing period.

A unique constraint can enforce this requirement.

```sql
CREATE UNIQUE INDEX unique_customer_invoice_period
ON invoices (
    customer_id,
    billing_period
);
```

The invoice creation operation should also use transactional logic to handle concurrent attempts safely.

Do not assume that a schedule executes exactly once.

Design scheduled work to tolerate repeated execution.

# 🗁 Scheduling vs Background Job Queues

Scheduling and queues solve different problems.

| Scheduling | Job Queue |
| --- | --- |
| Determines when work should execute | Manages pending work |
| Handles time-based rules | Handles job delivery |
| Creates jobs when they become due | Delivers jobs to workers |
| Supports recurring and delayed execution | Supports retries and concurrency |
| Tracks schedule definitions | Tracks job processing state |

They are often used together.

Example:

```text
             Scheduler
                 |
                 v
          Scheduled Time Reached
                 |
                 v
              Job Queue
                 |
                 v
               Worker
                 |
                 v
          Execute Business Logic
```

# 🗁 Monitoring Scheduled Jobs

A production scheduling system should expose useful operational metrics.

| Metric | Purpose |
| --- | --- |
| Scheduled Job Count | Number of active schedules |
| Due Job Count | Jobs waiting to be scheduled |
| Execution Count | Number of executions |
| Missed Job Count | Jobs that missed their expected execution |
| Execution Duration | Time required to complete jobs |
| Schedule Lag | Difference between expected and actual start time |
| Failure Count | Number of unsuccessful executions |
| Duplicate Execution Count | Number of detected duplicate operations |

**Schedule Lag**

Schedule lag measures how late a job starts compared with its intended execution time.

\[
\text{Schedule Lag} =
\text{Actual Start Time} -
\text{Scheduled Time}
\]

For example:

```text
Scheduled Time: 08:00:00
Actual Start:   08:00:12

Schedule Lag:   12 seconds
```

This metric helps identify overloaded schedulers and delayed queues.

# 🗁 Security Considerations

Scheduling systems can execute operations that affect important business data.

Consider the following:

* Validate cron expressions and schedule input.
* Restrict who can create or modify schedules.
* Prevent users from scheduling unauthorized job types.
* Validate job payloads before execution.
* Protect schedule storage and queue credentials.
* Avoid placing secrets in job payloads.
* Record schedule creation, updates, and cancellation.
* Limit the number of active schedules per user.
* Prevent excessively frequent schedules.
* Validate timezone identifiers.
* Use idempotency for important business operations.
* Apply resource limits to scheduled workloads.

Never allow arbitrary user-provided code to execute through a scheduling endpoint.

# 🗁 Common Scheduling Problems

**Application Restarts**

An in-process scheduler loses its active execution context when the process stops.

Solution:

Use persistent scheduling infrastructure for critical tasks.

**Duplicate Execution**

Multiple scheduler instances enqueue the same logical job.

Solution:

Use unique execution identifiers, atomic claiming, and idempotent processing.

**Timezone Errors**

Jobs execute at unexpected local times.

Solution:

Store timezone information explicitly and define timezone conversion rules.

**Overlapping Executions**

A recurring job starts again before the previous execution finishes.

Solution:

Use distributed coordination, execution locks, or an overlap policy.

**Missed Executions**

A scheduler is unavailable when a job becomes due.

Solution:

Persist schedules and define missed-execution recovery behavior.

**Excessive Scheduling Frequency**

Users create schedules that execute too frequently.

Solution:

Apply minimum intervals, quotas, and validation rules.

**Long-Term Delayed Jobs**

A queue is used as the only storage for jobs scheduled far into the future.

Solution:

Persist business schedules separately and enqueue jobs closer to their execution time.

# 🗁 Best Practices

* Separate schedule management from job execution.
* Persist critical schedule definitions.
* Use a queue to distribute scheduled work to workers.
* Store absolute execution timestamps in UTC.
* Preserve the intended timezone for recurring schedules.
* Define policies for daylight saving time.
* Use unique identifiers for logical scheduled executions.
* Make scheduled operations idempotent.
* Prevent duplicate scheduling through atomic operations.
* Define an overlap policy for recurring jobs.
* Handle missed executions explicitly.
* Monitor schedule lag and execution failures.
* Apply authorization and input validation.
* Avoid using in-process timers as the only mechanism for critical production schedules.
* Keep job payloads small and reference application records where appropriate.
* Test scheduler restarts, delayed execution, and duplicate processing.

# 🗁 Practical Exercise

Build a scheduled task management system using Node.js, TypeScript, PostgreSQL, Redis, and BullMQ.

**Application Requirements**

Users should be able to:

* Create a one-time scheduled task.
* Create a recurring task.
* Update an existing schedule.
* Cancel a schedule.
* View upcoming executions.
* View execution history.

**Scheduling Requirements**

Implement:

* Cron-based scheduling.
* Delayed jobs.
* One-time scheduling.
* Timezone-aware recurring schedules.
* Missed-execution handling.
* Schedule expiration.

**Reliability Requirements**

Implement:

* Persistent schedule storage.
* Unique execution identifiers.
* Atomic job claiming.
* Distributed scheduler coordination.
* Idempotent workers.
* Retry configuration.

**Monitoring Requirements**

Track:

* Upcoming scheduled jobs.
* Successful executions.
* Failed executions.
* Schedule lag.
* Missed executions.
* Duplicate execution attempts.

**Failure Testing**

Simulate:

* Scheduler process restarts.
* Worker crashes.
* Redis disconnections.
* Database outages.
* Duplicate scheduler instances.
* Overlapping recurring jobs.
* Daylight saving time transitions.

The goal is to build a scheduling system that reliably triggers background work while remaining recoverable and observable.

# 🗁 Knowledge Check

* What is job scheduling?
* How does scheduling differ from cron?
* What is one-time scheduling?
* What is recurring scheduling?
* What is interval-based scheduling?
* What is delayed scheduling?
* What is event-driven scheduling?
* What responsibilities belong to a scheduler?
* Why should scheduling and job execution be separated?
* What information should a scheduled job record contain?
* What is a cron expression?
* How does `node-cron` work?
* How does BullMQ support recurring jobs?
* When should a job use persistent scheduling?
* Why are timezones important?
* Why should actual execution timestamps generally be stored in UTC?
* How should daylight saving time affect recurring schedules?
* What causes duplicate scheduled jobs?
* How can atomic database operations prevent duplicate scheduling?
* What is a distributed lock?
* Why should scheduled jobs be idempotent?
* How should a system handle missed executions?
* What is schedule lag?
* How can overlapping executions be prevented?
* Why should scheduling endpoints validate user input?

# 🗁 Key Takeaways

* Scheduling determines when background tasks should execute.
* Cron is one scheduling mechanism, not the entire concept of scheduling.
* Schedules can be one-time, recurring, interval-based, delayed, or event-driven.
* A scheduler determines when jobs are due, while workers perform the actual work.
* Persistent scheduling is important for critical production operations.
* BullMQ can combine recurring and delayed scheduling with queue-based execution.
* Timezone-aware scheduling prevents unexpected execution times.
* Unique execution identifiers and atomic operations help prevent duplicate scheduling.
* Idempotency protects scheduled operations from duplicate side effects.
* Missed executions and overlapping jobs require explicit handling policies.
* Monitoring schedule lag and execution failures improves operational reliability.

# 🗁 Further Reading

* [BullMQ Documentation](https://docs.bullmq.io/)
* [BullMQ Job Schedulers](https://docs.bullmq.io/guide/job-schedulers)
* [BullMQ Delayed Jobs](https://docs.bullmq.io/guide/jobs/delayed)
* [node-cron Documentation](https://nodecron.com/)
* [Cron Wikipedia](https://en.wikipedia.org/wiki/Cron)
* [IANA Time Zone Database](https://www.iana.org/time-zones)
* [PostgreSQL Date/Time Types](https://www.postgresql.org/docs/current/datatype-datetime.html)
* [Temporal Documentation](https://tc39.es/proposal-temporal/)
