# Kubernetes Jobs and CronJobs

Kubernetes provides Jobs and CronJobs to manage workloads that execute tasks and eventually complete.

Unlike Deployments and DaemonSets, which maintain continuously running Pods, Jobs are designed for finite workloads.

A Job creates one or more Pods and tracks their successful completion. A CronJob creates Jobs according to a defined schedule.

These resources are commonly used for:

* Database backups.
* Data processing.
* Database migrations.
* Batch processing.
* Report generation.
* Scheduled cleanup tasks.
* Periodic synchronization.
* Automated maintenance operations.

# 🗁 What Is a Kubernetes Job?

A Job is a Kubernetes workload resource that manages Pods until a specified task completes successfully.

A Job can run one or multiple Pods depending on its configuration.

The Job controller monitors execution and creates replacement Pods when necessary, subject to its retry policy and completion requirements.

Example workflow:

```mermaid
flowchart TD
    A["Create Job"] --> B["Job Controller Creates Pod"]
    B --> C["Pod Executes Task"]
    C --> D{"Task Successful?"}
    D -->|Yes| E["Job Complete"]
    D -->|No| F["Retry According to Policy"]
    F --> B
```

A completed Job remains available for inspection until it is deleted or cleaned up.

# 🗁 Job vs Deployment

Jobs and Deployments serve different workload requirements.

| Feature | Job | Deployment |
|---|---|---|
| Primary purpose | Execute finite tasks | Run continuously available applications |
| Completion | Tracks successful completion | Maintains desired replicas |
| Pod lifecycle | Pods terminate after completion | Pods normally remain running |
| Restart behavior | Controlled by Job policies | Managed by ReplicaSet |
| Common use cases | Backups and batch processing | APIs and web applications |
| Scaling | Parallel task execution | Application replica count |

Use a Job for a task that should finish.

Use a Deployment for an application that should remain available.

# 🗁 Creating a Basic Job

A Job uses the `batch/v1` API.

Example:

```yaml
apiVersion: batch/v1
kind: Job

metadata:
  name: hello-job

spec:
  template:
    spec:
      containers:
        - name: hello
          image: busybox:1.36

          command:
            - sh
            - -c
            - "echo Hello from Kubernetes Job"

      restartPolicy: Never
```

Save the configuration as `job.yaml`.

Create the Job:

```bash
kubectl apply -f job.yaml
```

Inspect Jobs:

```bash
kubectl get jobs
```

Inspect Pods:

```bash
kubectl get pods
```

View logs:

```bash
kubectl logs job/hello-job
```

Inspect Job details:

```bash
kubectl describe job hello-job
```

After successful execution, the Job reports completion.

# 🗁 Job Pod Restart Policy

Job Pods support two restart policies:

* `Never`
* `OnFailure`

Example:

```yaml
spec:
  template:
    spec:
      restartPolicy: OnFailure

      containers:
        - name: task
          image: busybox:1.36
          command:
            - sh
            - -c
            - "echo Processing task"
```

**Never**

A failed container is not restarted inside the same Pod. The Job controller can create another Pod according to its retry policy.

**OnFailure**

A failed container can be restarted within the same Pod.

`Always` is not supported for Job Pod templates.

# 🗁 Job Completions

The `completions` field specifies how many successful Pod completions are required for a Job to finish.

Example:

```yaml
apiVersion: batch/v1
kind: Job

metadata:
  name: batch-job

spec:
  completions: 5

  template:
    spec:
      restartPolicy: Never

      containers:
        - name: worker
          image: busybox:1.36

          command:
            - sh
            - -c
            - "echo Task completed"
```

The Job requires five successful completions.

Inspect its progress:

```bash
kubectl get jobs
```

A Job with five required completions becomes complete after five successful Pod executions.

# 🗁 Job Parallelism

The `parallelism` field controls how many Pods can run concurrently for a Job.

Example:

```yaml
apiVersion: batch/v1
kind: Job

metadata:
  name: parallel-job

spec:
  completions: 10
  parallelism: 3

  template:
    spec:
      restartPolicy: Never

      containers:
        - name: worker
          image: busybox:1.36

          command:
            - sh
            - -c
            - "echo Processing item; sleep 10"
```

Configuration:

| Field | Value | Meaning |
|---|---:|---|
| completions | 10 | Ten successful executions are required |
| parallelism | 3 | Up to three Pods can run concurrently |

The Job controller coordinates execution until the required successful completions are reached.

Parallelism is a concurrency target, not a guarantee that all requested Pods can start immediately. Cluster capacity and scheduling constraints still apply.

# 🗁 Job Backoff Limit

The `backoffLimit` field controls how many Pod failures a Job tolerates before being marked failed.

Example:

```yaml
apiVersion: batch/v1
kind: Job

metadata:
  name: retry-job

spec:
  backoffLimit: 3

  template:
    spec:
      restartPolicy: Never

      containers:
        - name: worker
          image: busybox:1.36

          command:
            - sh
            - -c
            - "exit 1"
```

The Job fails after exceeding its permitted retry budget.

The default `backoffLimit` is six when not specified.

The precise number of Pods created can depend on restart policy, failure accounting, and execution timing.

# 🗁 Job Active Deadline

The `activeDeadlineSeconds` field limits how long a Job can remain active.

Example:

```yaml
apiVersion: batch/v1
kind: Job

metadata:
  name: timed-job

spec:
  activeDeadlineSeconds: 120

  template:
    spec:
      restartPolicy: Never

      containers:
        - name: worker
          image: busybox:1.36

          command:
            - sh
            - -c
            - "sleep 300"
```

This Job has a maximum active duration of 120 seconds.

If the deadline is exceeded, Kubernetes terminates the Job and marks it failed.

The active deadline takes precedence over retry limits.

# 🗁 Job Completion Mode

Jobs support two completion modes:

**NonIndexed**

The default mode. Successful Pod executions contribute toward the total completion count without assigning a specific completion index to each execution.

**Indexed**

Each completion receives a unique index, allowing workloads to process distinct partitions or work items.

Example:

```yaml
apiVersion: batch/v1
kind: Job

metadata:
  name: indexed-job

spec:
  completions: 5
  parallelism: 2
  completionMode: Indexed

  template:
    spec:
      restartPolicy: Never

      containers:
        - name: worker
          image: busybox:1.36

          command:
            - sh
            - -c
            - "echo Processing completion index: $JOB_COMPLETION_INDEX"
```

Kubernetes exposes the completion index through the `JOB_COMPLETION_INDEX` environment variable for indexed Job Pods.

This is useful when parallel workers need to process separate partitions.

# 🗁 Job TTL and Cleanup

Completed Jobs and their Pods can remain in the cluster for inspection.

The `ttlSecondsAfterFinished` field allows automatic cleanup after a Job finishes.

Example:

```yaml
apiVersion: batch/v1
kind: Job

metadata:
  name: cleanup-job

spec:
  ttlSecondsAfterFinished: 60

  template:
    spec:
      restartPolicy: Never

      containers:
        - name: task
          image: busybox:1.36

          command:
            - sh
            - -c
            - "echo Task finished"
```

The Job becomes eligible for deletion 60 seconds after completion.

The TTL controller performs cleanup of the Job and its dependent Pods.

Choose retention periods that allow sufficient time for debugging and auditing.

# 🗁 What Is a Kubernetes CronJob?

A CronJob is a Kubernetes resource that creates Jobs on a recurring schedule.

It uses the `batch/v1` API.

CronJobs are useful for tasks that must run at specific times or intervals.

Examples:

* Daily database backups.
* Hourly data synchronization.
* Weekly report generation.
* Scheduled log cleanup.
* Periodic database maintenance.

Architecture:

```mermaid
flowchart TD
    A["CronJob"] --> B["Schedule Trigger"]
    B --> C["Create Job"]
    C --> D["Create Pod"]
    D --> E["Execute Task"]
    E --> F["Job Completes"]
    F --> G["Wait for Next Schedule"]
    G --> B
```

A CronJob creates Jobs; Jobs manage the Pods that execute the tasks.

# 🗁 Creating a Basic CronJob

Example:

```yaml
apiVersion: batch/v1
kind: CronJob

metadata:
  name: hello-cronjob

spec:
  schedule: "*/5 * * * *"

  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure

          containers:
            - name: hello
              image: busybox:1.36

              command:
                - sh
                - -c
                - "date; echo Scheduled task executed"
```

Save the configuration as `cronjob.yaml`.

Create the CronJob:

```bash
kubectl apply -f cronjob.yaml
```

Inspect CronJobs:

```bash
kubectl get cronjobs
```

Inspect generated Jobs:

```bash
kubectl get jobs
```

Inspect Pods:

```bash
kubectl get pods
```

View logs:

```bash
kubectl logs <pod-name>
```

The example runs every five minutes.

# 🗁 Cron Schedule Syntax

CronJob schedules use standard five-field cron expressions.

```text
* * * * *
│ │ │ │ │
│ │ │ │ └── Day of week
│ │ │ └──── Month
│ │ └────── Day of month
│ └──────── Hour
└────────── Minute
```

Common schedule expressions:

| Expression | Meaning |
|---|---|
| `* * * * *` | Every minute |
| `*/5 * * * *` | Every five minutes |
| `*/15 * * * *` | Every fifteen minutes |
| `0 * * * *` | Every hour |
| `0 0 * * *` | Every day at midnight |
| `0 2 * * *` | Every day at 2:00 AM |
| `0 0 * * 0` | Every Sunday at midnight |
| `0 0 1 * *` | First day of every month |
| `30 8 * * 1-5` | Weekdays at 8:30 AM |

The schedule determines when Kubernetes attempts to create a Job.

# 🗁 CronJob Time Zones

CronJobs support the `timeZone` field to define the time zone used to interpret the schedule.

Example:

```yaml
apiVersion: batch/v1
kind: CronJob

metadata:
  name: daily-backup

spec:
  schedule: "0 2 * * *"
  timeZone: "Asia/Dhaka"

  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure

          containers:
            - name: backup
              image: busybox:1.36

              command:
                - sh
                - -c
                - "echo Running daily backup"
```

This schedule targets 2:00 AM in the Asia/Dhaka time zone.

If `timeZone` is omitted, the schedule is interpreted using the Kubernetes controller manager's local time zone.

Use an explicit time zone when scheduled execution must follow a particular regional clock.

# 🗁 CronJob Concurrency Policy

The `concurrencyPolicy` field controls what happens when a new scheduled execution occurs while an earlier Job is still running.

Kubernetes supports three policies:

**Allow**

Allows multiple Jobs to run concurrently.

**Forbid**

Skips a new scheduled execution when a previous Job from the same CronJob is still running.

**Replace**

Replaces the currently running Job with a new Job when another scheduled execution occurs.

Example:

```yaml
apiVersion: batch/v1
kind: CronJob

metadata:
  name: backup-cronjob

spec:
  schedule: "0 * * * *"
  concurrencyPolicy: Forbid

  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: Never

          containers:
            - name: backup
              image: busybox:1.36

              command:
                - sh
                - -c
                - "echo Performing backup; sleep 120"
```

The default policy is `Allow`.

Concurrency policies apply to Jobs created by the same CronJob, not to unrelated Jobs.

# 🗁 CronJob Starting Deadline

The `startingDeadlineSeconds` field defines how late a scheduled execution may start before Kubernetes considers that execution missed.

Example:

```yaml
apiVersion: batch/v1
kind: CronJob

metadata:
  name: scheduled-task

spec:
  schedule: "*/10 * * * *"
  startingDeadlineSeconds: 60

  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: Never

          containers:
            - name: task
              image: busybox:1.36

              command:
                - sh
                - -c
                - "echo Scheduled task"
```

If a scheduled execution is more than 60 seconds late, Kubernetes does not start that missed execution.

This is useful when late execution is no longer meaningful.

# 🗁 CronJob Suspension

The `suspend` field controls whether a CronJob creates new Jobs.

Example:

```yaml
spec:
  suspend: true
```

Suspend a CronJob:

```bash
kubectl patch cronjob hello-cronjob \
  -p '{"spec":{"suspend":true}}'
```

Resume it:

```bash
kubectl patch cronjob hello-cronjob \
  -p '{"spec":{"suspend":false}}'
```

Suspending a CronJob prevents future scheduled Job creation.

It does not automatically stop Jobs that have already started.

# 🗁 CronJob History Limits

CronJobs can retain a limited number of successful and failed Jobs.

Example:

```yaml
spec:
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 2
```

| Field | Purpose |
|---|---|
| successfulJobsHistoryLimit | Maximum retained successful Jobs |
| failedJobsHistoryLimit | Maximum retained failed Jobs |

By default, Kubernetes retains three successful Jobs and one failed Job for a CronJob.

Set a history limit of zero to prevent retaining Jobs in that category.

History limits help control resource accumulation while preserving useful execution history.

# 🗁 Running a Job Manually from a CronJob

A Job can be created immediately from an existing CronJob without waiting for its next scheduled execution.

Command:

```bash
kubectl create job manual-backup \
  --from=cronjob/daily-backup
```

Inspect the manually created Job:

```bash
kubectl get job manual-backup
```

Inspect its Pods:

```bash
kubectl get pods
```

This is useful for testing scheduled task configurations or performing an immediate execution.

# 🗁 Managing Jobs

Common Job commands:

| Command | Purpose |
|---|---|
| `kubectl get jobs` | List Jobs |
| `kubectl describe job NAME` | Inspect Job details |
| `kubectl logs job/NAME` | Read Job Pod logs |
| `kubectl create job NAME --image=IMAGE -- COMMAND` | Create a Job imperatively |
| `kubectl delete job NAME` | Delete a Job |
| `kubectl get pods -l job-name=NAME` | List Pods belonging to a Job |

Example:

```bash
kubectl create job test-job \
  --image=busybox:1.36 \
  -- echo "Hello Kubernetes"
```

Check completion:

```bash
kubectl get job test-job
```

# 🗁 Managing CronJobs

Common CronJob commands:

| Command | Purpose |
|---|---|
| `kubectl get cronjobs` | List CronJobs |
| `kubectl describe cronjob NAME` | Inspect CronJob details |
| `kubectl create cronjob NAME --schedule=EXPR --image=IMAGE -- COMMAND` | Create a CronJob imperatively |
| `kubectl suspend cronjob NAME` | Suspend a CronJob |
| `kubectl delete cronjob NAME` | Delete a CronJob |
| `kubectl create job NAME --from=cronjob/CRONJOB` | Create an immediate Job from a CronJob |

Inspect all scheduled workloads:

```bash
kubectl get cronjobs,jobs
```

# 🗁 Job and CronJob Troubleshooting

Common problems include:

| Problem | Possible Cause |
|---|---|
| Job remains Active | Task is still running or waiting |
| Job fails repeatedly | Application error or incorrect command |
| Job exceeds backoff limit | Too many Pod failures |
| CronJob does not create Jobs | Invalid schedule, suspension, or scheduling issue |
| CronJob execution is skipped | Concurrency policy or missed starting deadline |
| Pod remains Pending | Insufficient resources or scheduling constraints |
| ImagePullBackOff | Container image cannot be retrieved |
| Job exceeds active deadline | Execution takes too long |
| Duplicate task execution | Overlapping Jobs or external retries |

**Inspect Jobs**

```bash
kubectl get jobs
```

**Inspect CronJobs**

```bash
kubectl get cronjobs
```

**Inspect Job details**

```bash
kubectl describe job <job-name>
```

**Inspect CronJob details**

```bash
kubectl describe cronjob <cronjob-name>
```

**Inspect Pods**

```bash
kubectl get pods -o wide
```

**Inspect logs**

```bash
kubectl logs <pod-name>
```

**Inspect events**

```bash
kubectl get events \
  --sort-by=.metadata.creationTimestamp
```

When troubleshooting scheduled workloads, compare the CronJob's schedule, time zone, suspension state, concurrency policy, and generated Job history.

# 🗁 Reliability and Idempotency

Kubernetes Jobs and CronJobs should be designed with failure and retry behavior in mind.

A task may execute more than once because of retries, controller recovery, missed schedules, or application-level behavior.

For this reason, scheduled operations should ideally be idempotent.

An idempotent operation can be repeated without producing unintended additional effects.

Examples:

* Use database transactions for critical updates.
* Check whether a backup already exists before creating another.
* Use unique execution identifiers.
* Avoid processing the same record multiple times.
* Make cleanup tasks safe to repeat.
* Use external locking when multiple independent workers must coordinate.

Do not assume that a CronJob provides exactly-once execution.

Applications must handle retries and duplicate execution safely.

# 🗁 Job and CronJob Best Practices

* Use Jobs for finite workloads.
* Use CronJobs for recurring tasks.
* Define resource requests and limits.
* Configure appropriate backoff limits.
* Use active deadlines for tasks with maximum execution times.
* Select a suitable restart policy.
* Use parallelism carefully.
* Use Indexed Jobs for partitioned workloads.
* Configure TTL cleanup when appropriate.
* Set explicit time zones for regional schedules.
* Choose concurrency policies based on task behavior.
* Configure starting deadlines for time-sensitive operations.
* Monitor failed and delayed executions.
* Keep enough Job history for troubleshooting.
* Design tasks to be idempotent.
* Store credentials in Kubernetes Secrets or an external secret manager.
* Avoid embedding sensitive information in command arguments.
* Test scheduled workloads before production deployment.

# 🗁 Practical Job Exercise

Create a Job that executes a finite task and verifies successful completion.

**Step 1: Create a namespace**

```bash
kubectl create namespace jobs-lab
```

**Step 2: Create a Job manifest**

Save this as `batch-job.yaml`.

```yaml
apiVersion: batch/v1
kind: Job

metadata:
  name: batch-task
  namespace: jobs-lab

spec:
  completions: 5
  parallelism: 2
  backoffLimit: 3
  ttlSecondsAfterFinished: 300

  template:
    spec:
      restartPolicy: Never

      containers:
        - name: worker
          image: busybox:1.36

          command:
            - sh
            - -c
            - "echo Processing task; sleep 5"

          resources:
            requests:
              cpu: "50m"
              memory: "32Mi"

            limits:
              cpu: "200m"
              memory: "64Mi"
```

**Step 3: Apply the Job**

```bash
kubectl apply -f batch-job.yaml
```

**Step 4: Inspect execution**

```bash
kubectl get jobs -n jobs-lab
```

**Step 5: Inspect Pods**

```bash
kubectl get pods -n jobs-lab
```

**Step 6: Monitor completion**

```bash
kubectl wait \
  --for=condition=complete \
  job/batch-task \
  -n jobs-lab \
  --timeout=120s
```

**Step 7: Inspect logs**

```bash
kubectl logs job/batch-task -n jobs-lab
```

**Step 8: Inspect the final Job state**

```bash
kubectl describe job batch-task -n jobs-lab
```

# 🗁 Practical CronJob Exercise

Create a CronJob that runs a simple task every minute.

**Step 1: Create a CronJob manifest**

Save this as `scheduled-job.yaml`.

```yaml
apiVersion: batch/v1
kind: CronJob

metadata:
  name: scheduled-task
  namespace: jobs-lab

spec:
  schedule: "*/1 * * * *"
  timeZone: "Asia/Dhaka"

  concurrencyPolicy: Forbid

  startingDeadlineSeconds: 60

  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 2

  jobTemplate:
    spec:
      backoffLimit: 2
      ttlSecondsAfterFinished: 300

      template:
        spec:
          restartPolicy: Never

          containers:
            - name: task
              image: busybox:1.36

              command:
                - sh
                - -c
                - "date; echo Scheduled task executed"
```

**Step 2: Apply the manifest**

```bash
kubectl apply -f scheduled-job.yaml
```

**Step 3: Inspect the CronJob**

```bash
kubectl get cronjobs -n jobs-lab
```

**Step 4: Wait for scheduled execution**

```bash
kubectl get jobs -n jobs-lab -w
```

**Step 5: Inspect generated Pods**

```bash
kubectl get pods -n jobs-lab
```

**Step 6: Read execution logs**

```bash
kubectl logs <pod-name> -n jobs-lab
```

**Step 7: Create an immediate execution**

```bash
kubectl create job manual-task \
  --from=cronjob/scheduled-task \
  -n jobs-lab
```

**Step 8: Suspend the CronJob**

```bash
kubectl patch cronjob scheduled-task \
  -n jobs-lab \
  -p '{"spec":{"suspend":true}}'
```

**Step 9: Resume the CronJob**

```bash
kubectl patch cronjob scheduled-task \
  -n jobs-lab \
  -p '{"spec":{"suspend":false}}'
```

**Step 10: Clean up**

```bash
kubectl delete namespace jobs-lab
```

# 🗁 Summary

Kubernetes Jobs and CronJobs manage finite and scheduled workloads.

Important concepts include:

* Job creation and completion.
* Pod restart policies.
* Completions and parallelism.
* Retry limits and active deadlines.
* Indexed Jobs.
* Job TTL cleanup.
* Cron expressions and time zones.
* CronJob concurrency policies.
* Starting deadlines and suspension.
* Execution history and manual Job creation.
* Reliability, idempotency, and troubleshooting.

Jobs are suitable for tasks that must complete, while CronJobs automate the recurring execution of those tasks.
